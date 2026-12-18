---
title: '嵌入式C优化、调试与常见坑'
description: ''
pubDate: '2026-12-17 16:00:00'
category: 'embedded'
tags: ['C语言', '优化', '调试', 'HardFault', '静态分析']
---

## 引言

嵌入式 C 同时受两头约束：Flash/RAM 有限、控制环有实时周期，代码要尽量小、尽量快；固件又要连续运行数月，未定义行为、越界或竞态可能在特定时序下暴露。现代芯片 Flash/RAM 宽裕了不少，但优化后行为变化、HardFault 定位、栈溢出和中断时序问题依然常见。

> **简单说**：未定义行为就是"标准没规定会发生什么"，编译器可以按"这种情况永远不会出现"来优化代码。所以 UB 不只是结果错，有时整段判断都会被删掉。

## 一、未定义行为与优化

编译器优化建立在"程序不会执行未定义行为（UB）"的前提上。UB 不只是结果可能错，还可能让整段逻辑被优化掉：

```c
/* 有符号溢出是 UB，编译器有权假设不会发生 */
static int32_t midpoint(int32_t a, int32_t b)
{
    return (a + b) / 2;
}

/* 避免溢出：用更宽的类型，或按范围安全计算 */
static int64_t midpoint_wide(int32_t a, int32_t b)
{
    return ((int64_t)a + (int64_t)b) / 2;
}
```

实际项目里常见 UB：

| 写法 | 问题 | 正确做法 |
| --- | --- | --- |
| 有符号整数溢出 | UB，`-O2` 下可能被优化掉 | 用无符号计数器或先检查边界 |
| 移位位数 ≥ 类型宽度 / 负移位 | UB | 限制 `n < 32`，用 `uint32_t` |
| 未对齐指针强转（`*(uint32_t *)buf`） | 非对齐访问 / 严格别名 | `memcpy` 到局部变量 |
| 空指针/野指针解引用、数组越界 | UB | 检查边界与返回值 |
| 读取未初始化局部变量 | 不确定值 | 初始化或 `= {0}` |
| `assert(x++ > 0)` | `NDEBUG` 下副作用消失 | 副作用单独执行 |
| 中断和主循环都 `counter++` | 数据竞争 | 临界区或原子类型 |

`-fwrapv`、`-fno-strict-aliasing` 只是临时缓解，不是修复；正确做法是改源码。

## 二、优化选项与体积/速度取舍

| 选项 | 特点 | 适用 |
| --- | --- | --- |
| `-O0` | 不优化，便于单步，不能代表最终时序 | 刚上手调试 |
| `-Og` | 保留调试体验的优化 | 需要单步又要接近真实行为 |
| `-O2` | 性能与体积较平衡 | 多数项目发布起点 |
| `-Os` | 面向代码体积 | Flash 紧张 |
| `-O3` | 激进内联/循环优化，代码可能变大 | 确认 Flash 足够且热点明确 |
| `-flto` | 跨编译单元优化 | 发布构建 |
| `-Ofast` | 放宽浮点规则 | 仅数值验证通过且不依赖 NaN/Inf 时 |

> **简单说**：`-O0` 方便单步调试，但跑得慢、不能代表最终性能；`-Os` 优先省 Flash；`-O2` 通常性能和体积比较平衡。发布前要用最终选项再测一遍。

实用判断：

- 不要默认 `-O3` 更快；MCU 上代码超过 Flash 或增大指令获取压力反而变慢。
- `-Ofast`/`-ffast-math` 会改变浮点语义，控制/保护/传感器算法不要未经数值验证开启。
- 发布前用目标优化等级跑一遍功能测试，不要只在 `-O0` 下验证。
- 体积相关：`-ffunction-sections -fdata-sections` + `-Wl,--gc-sections`；`-fstack-usage` 看栈；`-Wl,--print-memory-usage` 看 Flash/RAM。
- 调试时变量显示 `<optimized out>` 是正常现象，用 `-Og` 或把关键变量声明为 `volatile`（仅限调试用）。

## 三、先测量，再优化

### DWT 周期计数器

Cortex-M3/M4/M7 通常有 DWT 周期计数器（M0/M0+ 是否实现看芯片手册），配合 CMSIS 头文件：

```c
#include "core_cm4.h"

static void dwt_cycles_init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
    DWT->CYCCNT = 0u;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
}

static inline uint32_t dwt_cycles(void)
{
    return DWT->CYCCNT;
}

static void measure_once(void)
{
    dwt_cycles_init();
    uint32_t start = dwt_cycles();
    critical_function();
    uint32_t end = dwt_cycles();
    volatile uint32_t elapsed = end - start;   /* 防止结果被优化掉 */
    (void)elapsed;
}
```

`CYCCNT` 是 32 位，168 MHz 下约 25.5 秒回绕一次；无符号减法能正确处理一次回绕。测量带中断负载的最坏情况，不要只看关中断后的最好值。

> **简单说**：`CYCCNT` 就是一个每个 CPU 时钟加 1 的计数器，测开始和结束两个数相减，再除以主频就是耗时。

### GPIO 打点与跟踪

在函数入口/出口翻转一个空闲 GPIO，用示波器或逻辑分析仪测脉宽，能观察中断延迟、ISR 长度和任务切换：

```c
GPIOA->BSRR = (1UL << DEBUG_PIN);         /* 入口拉高 */
/* ... 被测代码 ... */
GPIOA->BSRR = (1UL << (DEBUG_PIN + 16u)); /* 出口拉低 */
```

ITM/SWO 可以在不占用 UART 的情况下输出少量跟踪字符（`ITM_SendChar`），但端口 FIFO 满时会阻塞，中断里只建议发状态字节，不要格式化长日志。

## 四、HardFault 定位

Cortex-M 的故障包括 HardFault 以及可单独使能的 MemManage、BusFault、UsageFault。默认情况下后三者会升级为 HardFault；在 `SCB->SHCSR` 中使能各自 handler 后能拿到更精确的故障原因和地址。

### 先看栈帧

异常入口时硬件自动压入栈帧，包含被打断代码的 `R0`–`R3`、`R12`、`LR`、`PC`、`xPSR`：

![[c-exception-stack-frame.webp|Cortex-M4 异常栈帧布局（PM0214 Figure 12）：左侧为带浮点存储的扩展帧（额外保存 S0–S15、FPSCR），右侧为不带浮点存储的基本帧，栈指针指向最低地址处的 R0]]

*图：异常入口自动压入的栈帧：基本帧 8 个字（R0–R3、R12、LR、PC、xPSR）；FPU 被使用时扩展帧还会保存 S0–S15、FPSCR 等。栈指针指向栈帧最低地址（R0 处）。图源：STMicroelectronics PM0214 Rev 10，Figure 12。*

`EXC_RETURN` 在异常入口写入 `LR`：bit 2 表示使用 MSP（0）还是 PSP（1）返回；bit 4 表示基本帧（1）还是带浮点的扩展帧（0）。

> **简单说**：发生异常时，CPU 会自动把被打断代码的几个寄存器（包括下一条指令地址 PC）压到栈上，像"事故现场快照"。HardFault 处理函数把这个快照取出来，就能知道出错前程序执行到哪。

### 再看故障状态寄存器

![[c-cfsr-subregisters.webp|可配置故障状态寄存器 CFSR 的三个子寄存器（PM0214 Figure 20）：UFSR 占 bits 31:16，BFSR 占 bits 15:8，MMFSR 占 bits 7:0，各位对应未定义指令、非对齐、除零、总线错误、取指错误等具体原因]]

*图：CFSR 由 UFSR（用法故障）、BFSR（总线故障）、MMFSR（存储管理故障）三个 8 位子寄存器组成。图源：STMicroelectronics PM0214 Rev 10，Figure 20。*

常用线索：

| 寄存器/位 | 含义 | 常见原因 |
| --- | --- | --- |
| `CFSR.UFSR.NOCP` | 访问不存在的协处理器 | FPU 没使能，或硬/软浮点 ABI 混用 |
| `CFSR.UFSR.INVSTATE` | 非法 EPSR/T 状态 | 函数指针/跳转地址错误，Thumb 位为 0 |
| `CFSR.UFSR.UNDEFINSTR` | 未定义指令 | 跳到数据区或错误镜像 |
| `CFSR.UFSR.UNALIGNED` | 非对齐访问（开启陷阱时） | M0/M0+ 未对齐访问、packed 成员取地址 |
| `CFSR.UFSR.DIVBYZERO` | 除零（开启陷阱时） | 算法缺少除零检查 |
| `CFSR.UFSR.STKOF` | 异常入口/返回栈溢出 | 栈太小、局部大数组、中断嵌套过深 |
| `CFSR.BFSR.PRECISERR` + `BFAR` | 精确总线错误及地址 | 访问未使能时钟的外设、非法地址 |
| `CFSR.MMFSR.DACCVIOL` + `MMFAR` | MPU 数据访问违规 | 缓冲区越界、权限配置错误 |
| `HFSR.VECTTBL` | 取向量表时总线错误 | 向量表地址/内容错误、VTOR 未重定位 |
| `HFSR.FORCED` | 由其它故障升级而来 | 看 CFSR 找原始原因 |

> **简单说**：`CFSR` 是"故障原因清单"，哪一位置 1 就说明发生了哪种错误；`BFAR`/`MMFAR` 在对应 `VALID` 位置 1 时告诉你出错访问的地址。

### 保存现场的最小处理函数

```c
#include <stdint.h>
#include "core_cm4.h"

void hard_fault_handler_c(uint32_t *stack, uint32_t exc_return);

__attribute__((naked)) void HardFault_Handler(void)
{
    __asm volatile(
        "tst lr, #4\n"
        "ite eq\n"
        "mrseq r0, msp\n"
        "mrsne r0, psp\n"
        "mov r1, lr\n"
        "b hard_fault_handler_c\n"
    );
}

void hard_fault_handler_c(uint32_t *stack, uint32_t exc_return)
{
    volatile uint32_t stacked_pc   = stack[6];
    volatile uint32_t stacked_lr   = stack[5];
    volatile uint32_t stacked_xpsr = stack[7];
    volatile uint32_t cfsr  = SCB->CFSR;
    volatile uint32_t hfsr  = SCB->HFSR;
    volatile uint32_t mmfar = SCB->MMFAR;
    volatile uint32_t bfar  = SCB->BFAR;

    (void)exc_return; (void)stacked_lr; (void)stacked_xpsr;
    (void)cfsr; (void)hfsr; (void)mmfar; (void)bfar;

    __asm volatile("bkpt #0");   /* 连调试器时停在这里查看变量 */
    for (;;) { }
}
```

> **简单说**：`naked` 表示这个函数不生成常规的函数开头/结尾代码，只执行我们写的汇编；这几行汇编先判断出错时用的是主栈还是任务栈，把栈帧指针和 `EXC_RETURN` 传给 C 函数去分析。

定位步骤：

1. 连调试器，查看 `stacked_pc`（出错指令地址）和 `stacked_lr`（返回地址）。
2. 用 `arm-none-eabi-addr2line -e firmware.elf <pc>` 或 `objdump -d` 找到源码行和指令。
3. 对照 CFSR/BFAR/MMFAR 定位原因；没有调试器时把关键值写入备份 RAM（不初始化段或 RTC 备份寄存器），下次启动上报。
4. 栈相关故障优先检查栈水位、局部大数组和中断嵌套深度。

常见 HardFault 来源：空/野指针、栈溢出、非对齐访问、FPU 未使能、跳转到非法地址、访问未使能时钟的外设、向量表/VTOR 错误、除零陷阱、MPU 违规。

## 五、静态分析与断言

- CI 中开启 `-Wall -Wextra -Werror -Wconversion -Wsign-conversion -Wshadow -Wcast-align -Wformat=2 -Wdouble-promotion`。
- 用 `cppcheck --enable=all`、`clang-tidy` 或 GCC `-fanalyzer` 检查空指针、越界、未初始化等问题；按项目配置抑制误报并写明理由。
- 安全相关项目按等级采用 MISRA C / CERT C，先处理高风险规则，不要全局套抑制注释。
- 断言表达式不要放副作用；外部输入、通信长度、非法状态等运行时可能发生的情况用显式错误处理，断言用于内部不变式。错误处理要进入安全状态或复位，而不是无条件死循环（除非配合看门狗复位）。

## 六、测试

- **主机端单元测试**：把协议解析、CRC、状态机、滤波等纯逻辑抽成不访问寄存器的函数，在 PC 上用 GCC 编译，并开启 `-fsanitize=address,undefined` 找越界和 UB：

```bash
gcc -std=c11 -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer \
    tests/test_parser.c src/parser.c -o build/test_parser
```

- 用函数指针/HAL 接口替换硬件访问，测试时传入假驱动；解析外部报文的模块可以在主机上做模糊测试。
- 常用框架有 Unity、CMock、Ceedling、CMocka，选一种固定版本接入 CI。

> **简单说**：把不依赖硬件的逻辑抽出来，在电脑上编译运行并打开地址/UB 检查，比在板子上跑几天更容易复现越界和非法访问。
- 板级验证：栈底填魔数检查水位；看门狗确认主循环和关键任务按时喂狗（见 [[mcu-watchdog-lowpower]]）；给 I2C 超时、队列满、Flash 擦写失败设计可触发的故障注入路径。

## 七、常见问题

| 现象 | 可能原因 | 排查方向 |
| --- | --- | --- |
| `-O0` 正常，`-O2`/`-Os` 异常 | 未定义行为、缺少 `volatile`、依赖求值顺序 | 查溢出、别名、未初始化、共享数据；主机 UBSan 复现 |
| 优化后变量显示 `<optimized out>` | 被优化进寄存器或删除 | 用 `-Og` 调试；仅对必要对象用 `volatile` |
| 加 `printf` 后时序变差 | 格式化耗时、阻塞、不可重入 | 中断只入队；跟踪用 ITM 少量输出 |
| HardFault 只看到死循环 | 没保存栈帧和 CFSR | 用 naked 处理函数保存现场或使能各自 fault handler |
| 偶发 HardFault | 栈溢出、野指针、竞态、cache 一致性 | 查栈水位、CFSR/BFAR/MMFAR、共享变量保护、DMA cache 维护 |
| 主机测试过，硬件偶发失败 | 未模拟并发、外设超时和未对齐访问 | 补充边界/错误路径测试和板级故障注入 |
| 优化后 Flash 溢出 | `-O3` 内联、`printf %f`、大表进 RAM | 看 map 文件，改 `-Os`、加 `const`、关闭浮点格式化 |

## 参考

- cppreference：未定义行为与实现定义行为 — https://en.cppreference.com/w/c/language/behavior
- GCC 官方手册：优化选项、警告选项 — https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html 、https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
- STMicroelectronics：PM0214 Cortex-M4 编程手册（故障处理、CFSR） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- Arm CMSIS 内核头文件（`CoreDebug`、`DWT`、`SCB`、`ITM_SendChar`） — https://github.com/ARM-software/CMSIS_5
- SEI CERT C Coding Standard — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
