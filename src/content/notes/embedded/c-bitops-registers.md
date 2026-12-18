---
title: '嵌入式C位操作与寄存器访问'
description: ''
pubDate: '2026-12-17 11:00:00'
category: 'embedded'
tags: ['C语言', '位运算', '寄存器', '内存映射IO']
---

## 引言

配置外设寄存器、读写状态位、操作协议标志，嵌入式代码里每天都会遇到位操作。现代项目大多使用 HAL/LL、CMSIS 或厂商 SDK 提供的寄存器结构体，很少再手写整段寄存器地址，但理解位运算的规则、内存映射访问的写法和读-改-写竞态，仍然是看懂外设驱动和排查硬件异常的基础。

> **简单说**：外设寄存器就是内存里某个固定地址上的 32 位数，每一位对应一个硬件开关或状态。读写这个地址，等于直接和外设硬件对话。

## 一、位运算惯用法

| 操作 | 写法 | 说明 |
| --- | --- | --- |
| 置位 | `reg \|= (1u << n)` | 把第 n 位置 1 |
| 清位 | `reg &= ~(1u << n)` | 把第 n 位清 0 |
| 翻转 | `reg ^= (1u << n)` | 把第 n 位取反 |
| 测试 | `(reg & (1u << n)) != 0u` | 判断第 n 位 |
| 取字段 | `(reg >> pos) & mask` | 取出连续位段 |
| 写字段 | `reg = (reg & ~(mask << pos)) \| ((val & mask) << pos)` | 先清后写，不污染相邻位 |

> **简单说**：可以把寄存器每一位看成一个开关：`|=` 负责打开某个开关，`&=` 负责关掉，`^=` 负责翻转，`&` 用来查看开关状态。掩码就是一段二进制模板，1 的位置表示要保留或修改的位，0 的位置表示不要动。

几个必须记住的细节：

- `==`、`!=` 的优先级高于 `&`、`|`、`^`，所以 `reg & 1 == 0` 实际是 `reg & (1 == 0)`，位测试要加括号。
- 用无符号常量做移位：`1u << 31` 合法，`1 << 31` 在 32 位 `int` 上移进符号位是未定义行为。更可移植的写法是 `(uint32_t)1u << n`。
- 移位位数必须小于类型宽度，运行时变量移位前要限制范围。
- 多比特字段先写一个掩码宏，避免手算：

```c
#define FIELD_POS   4u
#define FIELD_WIDTH 3u
#define FIELD_MASK  (((uint32_t)1u << FIELD_WIDTH) - 1u)

static inline uint32_t field_get(uint32_t reg)
{
    return (reg >> FIELD_POS) & FIELD_MASK;
}

static inline uint32_t field_put(uint32_t reg, uint32_t value)
{
    reg &= ~(FIELD_MASK << FIELD_POS);
    reg |= (value & FIELD_MASK) << FIELD_POS;
    return reg;
}
```

## 二、内存映射寄存器

外设寄存器映射在固定地址，C 里用指向该地址的 `volatile` 指针访问：

```c
#define GPIOA_BASE 0x40020000UL
#define GPIOA_ODR  (*(volatile uint32_t *)(GPIOA_BASE + 0x14UL))
```

`volatile` 告诉编译器每次都必须真实读写，不能把值缓存在寄存器里，也不能删掉重复读。没有它，轮询状态位的 `while` 循环可能只读一次就永远不结束。

> **简单说**：`volatile` 是在提醒编译器"这个地址的值随时会被硬件改掉，每次用都要重新去读，别自作主张缓存起来"。

CMSIS 和大多数厂商 SDK 用结构体封装寄存器组，配合 `__IO`（`volatile`）、`__I`、`__O`：

```c
typedef struct {
    __IO uint32_t MODER;    /* 0x00 */
    __IO uint32_t OTYPER;   /* 0x04 */
    __IO uint32_t OSPEEDR;  /* 0x08 */
    __IO uint32_t PUPDR;    /* 0x0C */
    __IO uint32_t IDR;      /* 0x10 */
    __IO uint32_t ODR;      /* 0x14 */
    __IO uint32_t BSRR;     /* 0x18 */
    __IO uint32_t LCKR;     /* 0x1C */
    __IO uint32_t AFR[2];   /* 0x20..0x24 */
} GPIO_TypeDef;

#define GPIOA ((GPIO_TypeDef *)GPIOA_BASE)
```

用结构体时确认成员偏移和手册一致，可以加编译期断言：

```c
#include <stddef.h>
_Static_assert(offsetof(GPIO_TypeDef, BSRR) == 0x18, "BSRR offset");
```

注意：

- 访问宽度按手册要求来，有些寄存器必须 8/16 位访问，不能一律 `uint32_t`。
- 保留字段用 `RESERVED[n]` 占位，不要给寄存器结构体加 `packed`。
- 寄存器整体拷贝不是原子操作，需要一致快照时逐个读取或用临界区。

## 三、读-改-写竞态

`reg |= (1u << n)` 通常会编译成加载、或运算、写回三条指令。如果执行到一半被中断打断，而中断也修改了同一个寄存器，主循环写回旧值时会覆盖中断的设置：

> **简单说**：`reg |= bit` 不是一步完成的，而是"读出来 → 改一位 → 写回去"。如果中途被中断打断，中断也改了同一个寄存器，最后写回去的值会把中断的修改覆盖掉。`BSRR` 这类寄存器让你一次写入就完成置位/复位，中间没有可被打断的窗口。

```c
/* 主循环和 ISR 都执行类似语句时会丢更新 */
GPIOA->ODR |= (1UL << 5);
```

解决方式按场景选择：

1. **硬件置位/复位寄存器**。STM32 的 `BSRR` 低 16 位写 1 置位、高 16 位写 1 复位，单次写完成：

```c
static inline void pa5_set(bool high)
{
    GPIOA->BSRR = high ? (1UL << 5u) : (1UL << (5u + 16u));
}
```

2. **临界区**。没有专用寄存器或要同时更新多个寄存器时，用关中断包住几条语句，并保存/恢复中断状态：

```c
uint32_t primask = __get_PRIMASK();
__disable_irq();
REG_A |= BIT_A;
REG_B |= BIT_B;
__set_PRIMASK(primask);
```

临界区要短，内部不要调用阻塞函数或耗时操作。FreeRTOS 任务里用 `taskENTER_CRITICAL()`/`taskEXIT_CRITICAL()`，ISR 里用对应的 FromISR 版本，不要和裸机 `__disable_irq()` 混用。

3. **原子操作**。共享内存里的标志/计数器可用 C11 `<stdatomic.h>` 的 `atomic_fetch_or` 等；外设寄存器优先使用硬件提供的置位/清零接口。`volatile` 只保证可见性，不保证 `|=` 或 `++` 原子。

## 四、带副作用的寄存器

并非所有寄存器都能"读出来、改一改、写回去"：

- **写 1 清零（W1C）** 的状态寄存器：直接写目标位掩码清除，例如 `EXTI->PR = mask;`。用 `|=` 会把读回的其它挂起位一起清零，或者读操作本身已经清掉了状态。
- **读清零** 的接收寄存器：代码里只读一次，调试日志/断言里多读一次就可能把数据读走。
- **只写** 寄存器：不要对它做 `|=`，读回值可能是 0 或未定义。
- 修改配置字段前先读手册确认保留位要求；有些位要求写特定值而不是 0。

> **简单说**：有些状态寄存器的规矩是"往某位写 1 表示把它清零"，不是"写 1 表示置 1"。用 `|=` 先读再写，会把读到的其它标志也一起清掉。

## 五、常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 轮询标志位死循环 | 寄存器没加 `volatile`，被优化成只读一次 | 用 `volatile` 指针或 SDK 的 `__IO` 定义 |
| 条件判断结果异常 | `reg & 1 == 0` 优先级错误 | 加括号 |
| 某一位偶发丢失 | `\|=` 读-改-写被中断打断 | 用 BSRR/专用置位寄存器或临界区 |
| 清除一个标志却丢了其它中断 | 对 W1C 寄存器用了 `\|=` | 直接写目标位掩码 |
| `1 << 31` 结果异常 | 有符号左移进符号位是未定义行为 | 用 `1u` 或 `uint32_t` 常量 |
| 寄存器结构体偏移不对 | 少了保留字段或访问宽度错误 | 补 `RESERVED[]`，用 `offsetof` + `_Static_assert` 校验 |
| 改寄存器后偶发 HardFault | 外设时钟没使能或访问宽度/地址错误 | 检查 RCC 时钟（[[mcu-rcc]]）和参考手册 |

GPIO 的完整模式和电气配置见 [[mcu-gpio]]；中断并发与内存屏障见 [[c-interrupts-concurrency]]。

## 参考

- cppreference：位运算符与位移 — https://en.cppreference.com/w/c/language/operator_arithmetic#Bitwise_operators
- STMicroelectronics：RM0090 STM32F4 参考手册（GPIO 寄存器、BSRR） — https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- Arm CMSIS 设备头文件（`__IO`/`__I`/`__O`） — https://github.com/ARM-software/CMSIS_5
- SEI CERT C Coding Standard（INT、EXP 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
