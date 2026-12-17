---
title: '嵌入式C位操作与寄存器访问'
description: ''
pubDate: '2026-12-17 11:00:00'
category: 'embedded'
tags: ['C语言', '位运算', '寄存器', '内存映射IO', '原子操作']
---

## 引言

点亮一个 LED、切换 PWM 通道、读取 ADC 状态位、判断串口是否有数据，最后都落实成某条语句：改变一个 32 位寄存器中的某一位，或者根据某一位决定分支。位操作看起来只是 `&`、`|`、`^`、`<<`、`>>` 几个符号，但在嵌入式里，它和另外两件事绑在一起：寄存器位于特定的内存地址，并且会被中断、DMA 或硬件异步修改。

这三件事——位运算、内存映射 I/O、并发访问——构成本文的主线。语法层面的位运算任何 C 教材都有，真正导致现场问题的是：位运算的符号性和优先级、读-改-写不是原子操作、寄存器访问宽度不匹配、以及误用位域。

## 一、位运算符与常用惯用法

C 提供六个位运算符：

| 运算符 | 含义 | 示例 |
| --- | --- | --- |
| `&` | 按位与，清零/取位 | `reg & 0x0F` 保留低 4 位 |
| `\|` | 按位或，置位 | `reg \| 0x80` 把第 7 位置 1 |
| `^` | 按位异或，翻转 | `reg ^ 0x01` 翻转第 0 位 |
| `~` | 按位取反 | `~0x0F` 低位全 1、高位全 0 |
| `<<` | 左移 | `1UL << 5` 生成第 5 位掩码 |
| `>>` | 右移 | `(reg >> 4) & 0x0F` 取高 4 位 |

位运算的优先级容易写错：`==`、`!=` 的优先级**高于** `&`、`^`、`|`，所以：

```c
if (reg & 1 == 0)      /* 实际解析成 reg & (1 == 0) */
if ((reg & 1u) == 0u)  /* 正确写法：用括号把位测试括起来 */
```

建议所有位运算组合都加括号。移位运算符的优先级低于加减，但高于关系运算；`a + b << 2` 是 `(a + b) << 2`，同样以显式括号为准。

四类基本操作写成宏或内联函数：

```c
#define BIT(n)              ((uint32_t)1u << (n))
#define BIT_SET(reg, n)     ((reg) |= BIT(n))
#define BIT_CLR(reg, n)     ((reg) &= ~BIT(n))
#define BIT_TOGGLE(reg, n)  ((reg) ^= BIT(n))
#define BIT_GET(reg, n)     (((reg) & BIT(n)) != 0u)
```

实际工程里用 `static inline` 函数比宏更可控，因为参数有类型检查，也不会出现 `BIT_SET(reg++, n)` 这类副作用被求值两次的问题：

```c
static inline void bit_set(volatile uint32_t *reg, unsigned n)
{
    *reg |= (uint32_t)1u << n;
}

static inline void bit_clear(volatile uint32_t *reg, unsigned n)
{
    *reg &= ~((uint32_t)1u << n);
}

static inline bool bit_test(uint32_t reg, unsigned n)
{
    return (reg & ((uint32_t)1u << n)) != 0u;
}
```

### 移位与符号

- 用无符号常量做移位基元：`1u << n` 或 `UINT32_C(1) << n`。`1 << 31` 在 32 位 `int` 上移入符号位，左移结果是未定义行为；`1u << 31` 合法。
- 移位位数必须小于类型宽度。`x << 32`（`x` 是 32 位）是未定义行为，`n` 是运行时变量时要限制范围 `n &= 31u` 或在调用处检查。
- 有符号负数右移是实现定义（大多数编译器是算术右移），左移负数是未定义行为。位操作只对无符号类型做。
- 多比特字段的插入与提取统一用掩码：

```c
#define FIELD_POS    4u
#define FIELD_WIDTH  3u
#define FIELD_MASK   (((uint32_t)1u << FIELD_WIDTH) - 1u)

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

掩码先移位再取反、写入值先与掩码相与，这两步保证不会把字段外的位改掉，也不会因为传入值越界而污染相邻字段。

### 常见位技巧

```c
/* 清除最低位的 1 */
x &= x - 1u;

/* 判断 x 是否为 2 的幂（x != 0） */
bool is_pow2 = (x != 0u) && ((x & (x - 1u)) == 0u);

/* 提取最低置位的位置，仅用于非零 x */
unsigned lowest = (unsigned)__builtin_ctz(x);

/* 统计置位个数 */
unsigned ones = (unsigned)__builtin_popcount(x);
```

`__builtin_ctz`、`__builtin_clz`、`__builtin_popcount` 是 GCC/Clang 内建函数，不用手写循环。Cortex-M3/M4 有 `CLZ` 指令，`__builtin_clz` 可映射到单指令；`popcount` 在 ARMv7-M 上没有单指令，编译器会生成位运算序列或调用运行时辅助函数，具体在 map 里确认。MCU 上清晰的 SWAR 或查表有时比"炫技式位运算"更易读，也更容易通过代码审查。

## 二、内存映射 I/O 与寄存器类型

微控制器把外设寄存器映射到固定地址。访问一个寄存器，本质是通过一个指向该地址的 `volatile` 指针做读写。以 STM32F4 的 GPIOA 为例：

```c
#define GPIOA_BASE  0x40020000UL

/* 直接宏写法：地址转型成 volatile uint32_t 指针后解引用 */
#define GPIOA_MODER (*(volatile uint32_t *)(GPIOA_BASE + 0x00UL))
#define GPIOA_ODR   (*(volatile uint32_t *)(GPIOA_BASE + 0x14UL))
#define GPIOA_BSRR  (*(volatile uint32_t *)(GPIOA_BASE + 0x18UL))
```

`volatile` 告诉编译器：每次访问都必须生成真实的读或写指令，不能把值缓存在寄存器里，也不能删除"看起来重复"的读。去掉 `volatile`，编译器在 `while (!(GPIOA_IDR & BIT(0)))` 这类轮询里只读一次寄存器，循环永远不结束。`volatile` 不保证原子性，这一点下面单独说。

CMSIS 设备和内核头文件用结构体封装寄存器组，配合 `__IO`（即 `volatile`）、`__I`、`__O` 宏，写法更接近数据手册：

```c
typedef struct {
    __IO uint32_t MODER;    /* GPIO 端口模式寄存器，偏移 0x00 */
    __IO uint32_t OTYPER;   /* 输出类型，偏移 0x04 */
    __IO uint32_t OSPEEDR;  /* 输出速度，偏移 0x08 */
    __IO uint32_t PUPDR;    /* 上下拉，偏移 0x0C */
    __IO uint32_t IDR;      /* 输入数据，偏移 0x10 */
    __IO uint32_t ODR;      /* 输出数据，偏移 0x14 */
    __IO uint32_t BSRR;     /* 位设置/复位，偏移 0x18 */
    __IO uint32_t LCKR;     /* 配置锁，偏移 0x1C */
    __IO uint32_t AFR[2];   /* 复用功能，偏移 0x20 和 0x24 */
} GPIO_TypeDef;

#define GPIOA ((GPIO_TypeDef *)GPIOA_BASE)
```

结构体布局必须与手册中的偏移逐一对应，用编译期断言锁住：

```c
#include <stddef.h>
_Static_assert(offsetof(GPIO_TypeDef, IDR) == 0x10, "IDR offset");
_Static_assert(offsetof(GPIO_TypeDef, BSRR) == 0x18, "BSRR offset");
```

寄存器组里的保留偏移不要省略成空白：用 `uint32_t RESERVED[n]` 占位，计算好数组长度。不要给寄存器结构体加 `__attribute__((packed))`，32 位寄存器天然对齐，打包只会让编译器生成逐字节访问，甚至把一次 32 位写拆成多次总线事务。外设手册明确要求某些寄存器必须按 16 位或 8 位访问时，成员类型也要跟着改，不能一律 `uint32_t`。

用结构体访问时要注意 `volatile struct` 的整体拷贝不是一次原子操作：

```c
/* 逐成员读，还是整体读？整体赋值会按成员复制，可能混入两次采样 */
GPIO_TypeDef snapshot = *GPIOA;
```

需要一致性快照时应逐个读取，或在读取期间防止相关中断/外设变化。

## 三、读-改-写不是原子操作

形如 `reg |= BIT(n)` 的语句在 C 语言里是一个复合赋值，但生成机器码通常是三条：

```text
load    r0, [reg]        ; 读
orr     r0, r0, #mask    ; 改
str     r0, [reg]        ; 写
```

如果主循环执行到 load 和 str 之间时被中断打断，ISR 也对同一个寄存器设置了另一个位，那么 ISR 写入的位会在主循环的 str 时被旧值覆盖，造成更新丢失。两个执行上下文（主循环/中断、两个任务、两个核）并发写同一个寄存器，都会出现这个问题。

解决方案按硬件能力从优到劣排列：

1. **硬件置位/复位寄存器**。STM32 的 `GPIOx_BSRR` 是一个典型：低 16 位写 1 置位对应引脚，高 16 位写 1 复位对应引脚，一次写操作完成，没有读-改-写窗口：

```c
static inline void gpio_write_pin(unsigned pin, bool high)
{
    if (high) {
        GPIOA->BSRR = (uint32_t)1u << pin;          /* 低 16 位：置位 */
    } else {
        GPIOA->BSRR = (uint32_t)1u << (pin + 16u);  /* 高 16 位：复位 */
    }
}
```

> 具体位的含义和同时置位/复位的优先级以对应芯片参考手册为准。STM32 部分外设还提供专用的 SET/CLR/TOGGLE 寄存器或写 1 清零的状态寄存器，本质上都是把置位、清零做成单次写。

2. **位带别名区（Cortex-M3/M4 常见）**。位带把 SRAM 或外设区的每一位映射到别名区的一个 32 位字：写别名区这个字的最低位，硬件自动对目标位做一次原子读-改-写。PM0214 的图说明了 SRAM 位带区和 32MB 别名区的对应关系：

![[c-bitband-mapping.webp|Cortex-M4 位带映射（PM0214 Figure 9）：SRAM 位带区 0x20000000 起的 1MB 映射到 0x22000000 起的 32MB 别名区，每个位对应别名区一个 32 位字，例如 0x22000000 对应 0x20000000 的第 0 位]]

*图：Cortex-M4 位带区与别名区映射。写别名区的字最低位即原子写入目标位，读别名区字即读出目标位。图源：STMicroelectronics PM0214 Rev 10，Figure 9。*

地址换算公式：`alias_addr = alias_base + (byte_offset * 32) + (bit_number * 4)`，其中 `byte_offset = target_addr - bit_band_base`。注意并非所有 Cortex-M 都支持位带，M0/M0+ 没有该功能，M7 及后续型号是否保留要以芯片手册为准，实际项目更多使用厂商提供的置位/复位寄存器或临界区。

3. **独占访问指令**。Cortex-M3/M4/M7 提供 `LDREX`/`STREX` 指令对，加载时标记独占监视器，存储时只有监视器未被破坏才写成功并返回 0。这是 C11 原子操作的硬件基础，也适合实现自旋锁或无锁队列。要正确使用循环重试并处理对齐、异常清除独占标记等情况，一般交给编译器原子内建函数或 RTOS 原子 API，不建议手写。

4. **临界区**。如果硬件没有原子位操作接口，或者要更新多个相关联的寄存器，就用一小段关中断的临界区：

```c
uint32_t primask = __get_PRIMASK();
__disable_irq();
REG_A |= BIT_A;
REG_B |= BIT_B;
__set_PRIMASK(primask);    /* 恢复之前状态，支持嵌套调用 */
```

临界区只覆盖那几条语句，内部不要调用可能阻塞或耗时长的函数。中断延迟会增加，因此能用硬件原子操作就不要关全局中断。FreeRTOS 任务代码用 `taskENTER_CRITICAL()`/`taskEXIT_CRITICAL()`，中断里用 `portSET_INTERRUPT_MASK_FROM_ISR()` 系列，和裸机写法不要混用。相关原理见 [[c-interrupts-concurrency]]。

### 带副作用的寄存器

并非所有寄存器都适合读后写回：

- **写 1 清零（W1C）** 的状态寄存器：正确写法通常是 `REG = mask;` 直接写 1 清除指定位。若写成 `REG |= mask`，读回的值可能包含其它挂起位，再写回会把它们也清掉，或者读操作本身已经清除了状态。
- **读清** 的接收/状态寄存器：调试时在表达式里多读一次（例如在 `assert` 或日志里打印寄存器）就可能把数据读走，导致真实逻辑读不到。查看外设寄存器用调试器的外设视图，在代码里只读一次。
- **只写** 寄存器：不要对它做 `|=`，因为读回值可能是 0 或未定义，OR 之后写回去丢失原有配置。

总结成一句话：`|=`、`&=` 只对"可读回原值、读写无副作用"的寄存器合法；其余按手册规定的访问序列操作。

## 四、大小端与寄存器位序

芯片手册的寄存器图一般从右到左标 bit0 到 bit31，bit0 是最低有效位（LSB）。这只描述数值位序，不描述内存中的字节顺序。小端模式下，一个 32 位寄存器在内存里的四个字节从低地址到高地址依次是 bit[7:0]、bit[15:8]、bit[23:16]、bit[31:24]：

![[c-little-endian-bytes.webp|Cortex-M4 小端示例（PM0214 Figure 10）：32 位寄存器值 B3 B2 B1 B0 存入内存后，最低地址 A 放 lsbyte B0，A+1 放 B1，A+2 放 B2，A+3 放 msbyte B3]]

*图：小端存储下寄存器值与内存字节的对应：低地址存低字节。图源：STMicroelectronics PM0214 Rev 10，Figure 10。*

只要通过 `volatile uint32_t *` 按 32 位访问寄存器，处理器会按小端规则把内存四字节组装成数值，C 代码里的位号与手册一致，不需要自己做字节交换。需要留意的是：

- 按 8 位数组访问寄存器、把寄存器内容交给 DMA 搬运、或者把结构体直接通过网络发送时，字节顺序才会显露出来。向外发送多字节字段时显式按协议字节序组装，方法见 [[c-data-types-memory]]。
- 用结构体位域映射寄存器时，位域的分配方向、对齐、跨越存储单元的行为都是实现定义的，还可能生成不符合硬件要求的访问宽度。不要用位域定义寄存器，用移位和掩码写访问函数。
- 不同外设同一个名字的位位置可能不同，宏名要带外设前缀（`GPIO_MODER_MASK`、`USART_CR1_TE`），避免头文件里重定义。

## 五、一个完整的 GPIO 封装例子

把前面的规则合起来，给 STM32F4 的 GPIO 写一个最小可用的头文件片段（时钟使能见 [[mcu-rcc]]，GPIO 模式说明见 [[mcu-gpio]]）：

```c
#include <stdbool.h>
#include <stdint.h>

#define GPIOA_BASE 0x40020000UL

typedef struct {
    volatile uint32_t MODER;
    volatile uint32_t OTYPER;
    volatile uint32_t OSPEEDR;
    volatile uint32_t PUPDR;
    volatile uint32_t IDR;
    volatile uint32_t ODR;
    volatile uint32_t BSRR;
    volatile uint32_t LCKR;
    volatile uint32_t AFR[2];
} GPIO_TypeDef;

#define GPIOA ((GPIO_TypeDef *)GPIOA_BASE)

/* 把 PA5 配置为通用推挽输出（假设时钟已使能） */
void gpio_init_pa5_output(void)
{
    uint32_t moder = GPIOA->MODER;
    moder &= ~(3UL << (5u * 2u));   /* 清除 MODER5 字段 */
    moder |=  (1UL << (5u * 2u));   /* 01：通用输出 */
    GPIOA->MODER = moder;

    GPIOA->OTYPER &= ~(1UL << 5u);  /* 推挽输出 */
    GPIOA->OSPEEDR &= ~(3UL << (5u * 2u));
    GPIOA->OSPEEDR |=  (2UL << (5u * 2u)); /* 高速 */
}

static inline void pa5_set(bool high)
{
    GPIOA->BSRR = high ? (1UL << 5u) : (1UL << (5u + 16u));
}
```

`gpio_init_pa5_output` 里的读-改-写发生在初始化阶段，通常还未开启相关中断，因此可以直接写；如果初始化后运行期还要修改模式寄存器，而其它中断或任务也可能配置同一端口的不同引脚，就需要用临界区或确认没有并发写 `MODER` 的路径。复位后引脚默认状态和时钟门控状态以参考手册为准，不要跳过时钟使能直接写寄存器。

## 六、常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 轮询标志位死循环 | 状态变量未加 `volatile`，被优化成只读一次 | 寄存器访问一律 `volatile` 指针 |
| 条件判断结果离奇 | `reg & 1 == 0` 优先级错误 | 括号 `((reg & 1u) == 0u)` |
| 某一位时好时坏丢失 | `|=` 读-改-写被中断打断 | 用 BSRR、位带别名或临界区 |
| 清除中断标志后其它中断也丢了 | 对 W1C 寄存器用了 `\|=` 或读-改-写 | 直接写目标位掩码，避免读回全部状态 |
| `1 << 31` 结果异常 | 有符号 1 左移进符号位是未定义行为 | 用 `1u`/`uint32_t` 常量 |
| 结构体偏移和手册不一致 | 少了保留字段或编译器填充不同 | 补 `RESERVED[]`，用 `offsetof` + `_Static_assert` |
| 32 位寄存器被拆成多次字节访问 | 结构体加了 packed 或成员宽度写错 | 保证成员是 `uint32_t`、4 字节对齐，移除 packed |
| 换到 M0 后位带代码不工作 | M0/M0+ 不支持位带 | 改用厂商置位/复位寄存器或临界区 |
| 读寄存器偶尔读到 0 或异常值 | 读操作本身有清标志副作用或访问宽度错误 | 对照手册确定读写宽度和访问序列 |

## 参考

- cppreference：位运算符与位移 — https://en.cppreference.com/w/c/language/operator_arithmetic#Bitwise_operators
- cppreference：`volatile` 限定符、`offsetof`、`_Static_assert` — https://en.cppreference.com/w/c/language/volatile 、https://en.cppreference.com/w/c/types/offsetof
- STMicroelectronics：PM0214 Cortex-M4 编程手册（bit-band、内存模型、访问对齐） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- STMicroelectronics：RM0090 STM32F4 参考手册（GPIO 寄存器、BSRR、外设寄存器映射） — https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- Arm CMSIS：设备头文件与 `__IO`/`__I`/`__O` 定义 — https://github.com/ARM-software/CMSIS_5
- SEI CERT C Coding Standard（INT、EXP 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
