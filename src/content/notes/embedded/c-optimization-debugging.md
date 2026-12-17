---
title: '嵌入式C优化、调试与常见坑'
description: ''
pubDate: '2026-12-17 16:00:00'
category: 'embedded'
tags: ['C语言', '优化', '调试', 'HardFault', 'MISRA', '静态分析']
---

## 引言

嵌入式 C 有两个方向相反的约束：Flash 和 RAM 有限、控制环路有硬实时周期，代码要尽量小、尽量快；同时固件要在现场连续运行数月，任何未定义行为、越界或竞态都可能在特定时序下暴露。优化和调试应当贯穿编码、编译和测试，留到开发末尾再处理往往已经来不及。

编译器会按 C 标准做各种假设并积极优化；当代码里存在未定义行为时，优化后的结果可能和 `-O0` 完全不同。调试手段也不只有单步：周期计数器、GPIO 打点、ITM/SWO、HardFault 状态寄存器、静态分析和主机端单元测试，各自解决不同层次的问题。

## 一、未定义行为：优化与调试的共同敌人

C 标准把程序行为分为几类：

| 类别 | 含义 | 例子 |
| --- | --- | --- |
| 定义良好 | 标准明确规定结果 | 无符号整数溢出按模回绕 |
| 实现定义 | 标准给出可选行为，由编译器决定并记录 | `char` 是否有符号、有符号负数右移 |
| 未指定 | 标准不规定是哪一个合法结果 | 函数参数求值顺序 |
| 未定义行为（UB） | 标准不规定任何结果，编译器可以假设它永远不会发生 | 有符号溢出、空指针解引用、越界访问、移位越界、违反严格别名 |

编译器的优化建立在"程序不会执行 UB"的前提上，所以 UB 不只是"结果可能错"，还可能让整段逻辑被删掉：

```c
/* 有符号溢出是 UB；编译器有权假设不会发生 */
static int32_t midpoint(int32_t a, int32_t b)
{
    return (a + b) / 2;        /* a + b 超过 INT32_MAX 时 UB */
}
```

改为避免溢出的写法，或者换成更宽的类型：

```c
static int32_t midpoint_safe(int32_t a, int32_t b)
{
    return a + (b - a) / 2;    /* 仍然要注意 b - a 是否溢出，按数值范围选择 */
}

static int64_t midpoint_wide(int32_t a, int32_t b)
{
    return ((int64_t)a + (int64_t)b) / 2;
}
```

常见的嵌入式 UB 清单：

| 写法 | 问题 | 正确做法 |
| --- | --- | --- |
| `int32_t x = INT32_MAX; x++;` | 有符号溢出 UB | 用无符号计数器或先检查边界 |
| `1u << 32` / `x >> 32` | 移位位数等于或超过类型宽度 UB | 移位前限制 `n < 32`，或使用 `uint64_t` |
| `x << -1` | 负数移位计数 UB | 检查计数非负且小于宽度 |
| `*(uint32_t *)buf`（buf 未对齐） | 非对齐访问、严格别名违规 | `memcpy` 到局部变量，或逐字节组装 |
| `uint8_t *p = malloc(n); p[0]` 未检查 `NULL` | 空指针解引用 | 检查返回值并处理失败路径 |
| 取消引用的指针已越过对象末尾 | 越界访问 UB | 数组传入长度，边界检查用 `size_t` |
| 使用未初始化局部变量 | 读取不确定值（可能 UB） | 初始化；`memset`/`= {0}` |
| `volatile` 标志的两个 `++` 并发 | 数据竞争（C11） | 临界区或 `_Atomic` |
| `memcpy(dst, src, n)` 源和目标重叠 | UB | `memmove` |
| `assert(x++ > 0)` | `NDEBUG` 下副作用消失 | 副作用单独执行，断言只放纯检查 |

`-fwrapv`、`-fno-strict-aliasing` 这类编译选项能临时改变某些 UB 的处理方式，但它们不是修复代码的方法：换编译器、换优化等级后问题仍会出现。正确方式是修改源码，或者把依赖的实现定义行为通过静态断言/平台封装固定下来。

## 二、优化选项：速度、体积与调试的取舍

GCC 的常见优化级别：

| 选项 | 特点 | 适用场景 |
| --- | --- | --- |
| `-O0` | 不做优化，变量都在栈上，便于单步 | 刚上手调试；不能代表最终时序 |
| `-O1` | 基础优化，控制代码体积 | 低速 MCU 或调试与性能折中 |
| `-O2` | 较为完整的优化，通常性能与体积平衡 | 多数项目发布配置的起点 |
| `-O3` | 更激进的内联、循环优化，代码可能变大 | 确认 Flash 足够、计算热点明确时 |
| `-Os` | 面向代码体积 | Flash 紧张的项目，性能略低于 `-O2` |
| `-Og` | 保留调试体验的优化级别 | 需要单步调试又不想完全关优化 |
| `-Ofast` | 在 `-O3` 基础上放宽浮点规则 | 仅在数值验证通过且不依赖 NaN/Inf 时使用 |
| `-flto` | 跨编译单元优化，能内联跨文件调用 | 发布构建；需保证链接阶段也带对应选项 |

与体积和诊断相关的常用选项：

```text
-ffunction-sections -fdata-sections   # 每个函数/变量独立成段
-Wl,--gc-sections                     # 删除未被引用的段
-fstack-usage                         # 生成 .su 文件，列出每个函数栈用量
-Wstack-usage=1024                    # 超过阈值的函数发出警告
-fno-omit-frame-pointer               # 保留帧指针，便于回溯（会增加周期和栈）
-g3                                   # 完整调试信息
-Wl,--print-memory-usage              # 链接后打印 Flash/RAM 占用
```

几个实际判断：

- 不要默认 `-O3` 更快。`-O3` 的激进内联和循环展开可能让代码超过 Flash，或者增加指令缓存压力；在 MCU 上先用 `-Os` 或 `-O2`，对热点函数单独优化。
- `-O3` 下调试信息可能让断点跳到意想不到的行，变量显示 `<optimized out>`；调试阶段用 `-Og` 或 `-O0`，发布前再切回目标优化等级验证。
- `-Ofast` 和 `-ffast-math` 会改变浮点语义（不保证 IEEE 行为、假设无 NaN/Inf），控制、保护、传感器融合算法不要未经数值验证就开启。
- 中断服务函数、DMA 回调和时间测量代码不要依赖某个优化等级下的"恰好行为"。代码正确性必须对所有优化等级成立。

代码层面的体积/速度取舍：

| 手段 | 收益 | 代价 |
| --- | --- | --- |
| 内联小函数 | 减少调用开销，便于常量传播 | 代码体积增加；调试栈回溯变难 |
| 查表替代复杂计算 | 确定性耗时，避免除法/三角函数 | 占用 Flash；表可能 cache 不友好 |
| 定点运算替代浮点 | 无 FPU 的芯片上快很多 | 范围/精度需要设计，见 [[mcu-q-format]] |
| `switch` 转函数指针表 | 结构清晰，易于扩展 | 间接调用和表查寻开销，见 [[c-function-pointers-callbacks]] |
| 汇编手写热点 | 能压榨最后几个周期 | 可维护性和可移植性差，只在测量证明必要时使用 |

## 三、测量：先量化，再优化

没有测量就优化通常会把时间花在不重要的地方。MCU 上最简单的两个测量手段是 DWT 周期计数器和 GPIO 打点。

### DWT 周期计数器

Cortex-M3/M4/M7 通常带有 DWT（Data Watchpoint and Trace）单元，其中的 `CYCCNT` 每个核心时钟周期加一。使用 CMSIS 头文件（如 `core_cm4.h`）时：

```c
#include "core_cm4.h"

static void dwt_cycles_init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;  /* 使能跟踪与调试 */
    DWT->CYCCNT = 0u;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;             /* 使能周期计数器 */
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

    volatile uint32_t elapsed = end - start;   /* volatile 防止结果被优化掉 */
    (void)elapsed;
}
```

注意：

- `CYCCNT` 是 32 位，按 168 MHz 计约 25.5 秒回绕一次，测量区间要远小于回绕周期；无符号减法 `end - start` 能正确处理一次回绕。
- 测量期间如果发生中断，结果包含中断开销。测纯函数性能时可在测量区间关中断，但最终还要测带真实中断负载的最坏情况。
- 某些 Cortex-M0/M0+ 型号不实现 DWT，使用前查芯片/内核手册；没有 DWT 时用 SysTick、定时器或 GPIO 加示波器。
- 带 cache 的 Cortex-M7 首次执行和后续执行的周期可能不同，测量要区分冷/热路径。

### GPIO 打点与逻辑分析仪

在函数入口把 GPIO 置高、出口拉低，用示波器或逻辑分析仪看脉宽，可以测中断延迟、ISR 长度、任务切换时间，也能在无法连接调试器时观察实时行为：

```c
GPIOA->BSRR = (1UL << DEBUG_PIN);       /* 入口拉高 */
/* ... 被测代码 ... */
GPIOA->BSRR = (1UL << (DEBUG_PIN + 16u)); /* 出口拉低 */
```

选一个不用的引脚并确保初始化成推挽输出。GPIO 写操作本身会占几个周期，测量极短函数时要扣除；对于微秒级的中断和毫秒级的任务，这个开销可以忽略。示波器还能发现"偶发长中断"这类均值指标看不出的问题。

### ITM 与 SWO 跟踪

Cortex-M3/M4 的调试支持框图展示了可用于跟踪的硬件单元：

![[c-debug-block-diagram.webp|STM32F4 调试支持框图（RM0090 Figure 485）：SWJ-DP 经 AHB-AP 访问内部私有外设总线（PPB），连接 NVIC、DWT、FPB、ITM 和 TPIU，TPIU 可把跟踪数据从 TRACESWO 等引脚输出]]

*图：STM32F4 与 Cortex-M4F 的调试架构：SWJ-DP 经 AHB-AP 接入内部私有外设总线（PPB），可访问内核调试寄存器、NVIC、DWT、FPB、ITM 和 TPIU；ITM 的跟踪数据经 TPIU 从 TRACESWO（或并行跟踪端口）输出。图源：STMicroelectronics RM0090 Rev 23，Figure 485。*

ITM（Instrumentation Trace Macrocell）提供 32 个激励端口，固件可以往某个端口写字符或数据，通过单线 SWO 引脚或并行跟踪端口输出到调试器，不占用 UART、不需要停下来：

```c
/* 在调试器里配置好 SWO 波特率和 ITM 端口后，下面这行把 'A' 发到端口 0 */
ITM_SendChar('A');
```

ITM 输出也有代价：端口 FIFO 满时会阻塞，打印大量日志会拖慢实时任务；中断里只建议发少量状态字节，而不是格式化字符串。生产固件里要能用编译开关整体关闭跟踪代码。

## 四、HardFault 定位

Cortex-M 的故障分为 HardFault 以及可单独使能的 MemManage、BusFault、UsageFault。默认配置下后三者触发时会升级为 HardFault；在 `SCB->SHCSR` 中使能 `MEMFAULTENA`、`BUSFAULTENA`、`USGFAULTENA` 后，可以得到更精确的故障类型和地址。无论哪种，`HardFault` 兜底时需要保存现场，否则只能看到"程序死了"。

### 故障状态寄存器

可配置故障状态寄存器 `CFSR` 由三个子寄存器拼成：

![[c-cfsr-subregisters.webp|可配置故障状态寄存器 CFSR 的三个子寄存器（PM0214 Figure 20）：UFSR 占 bits 31:16，BFSR 占 bits 15:8，MMFSR 占 bits 7:0，各位对应未定义指令、非对齐、除零、总线错误、取指错误等具体原因]]

*图：CFSR 由 UFSR（用法故障）、BFSR（总线故障）、MMFSR（存储管理故障）三个 8 位子寄存器组成。图源：STMicroelectronics PM0214 Rev 10，Figure 20。*

常用寄存器与典型位：

| 寄存器 | 位 | 含义 |
| --- | --- | --- |
| `CFSR.UFSR` | `UNDEFINSTR` | 执行了未定义指令 |
| | `INVSTATE` | 非法的 EPSR/T 状态（常见于跳到 Thumb 位为 0 的地址） |
| | `INVPC` | 异常返回时的非法 PC 值 |
| | `NOCP` | 访问不存在的协处理器（FPU 没使能时执行浮点指令） |
| | `UNALIGNED` | 非对齐访问（开启了 `UNALIGN_TRP` 时） |
| | `DIVBYZERO` | 除零（开启了 `TRAPDIVZERO` 时） |
| | `STKOF` | 异常入口/返回时栈溢出到非法地址 |
| `CFSR.BFSR` | `IBUSERR` / `PRECISERR` / `IMPRECISERR` | 取指/精确数据/非精确总线错误 |
| | `UNSTKERR` / `STKERR` | 异常返回/入口时压栈/出栈出错 |
| | `BFARVALID` | `BFAR` 中的故障地址有效 |
| `CFSR.MMFSR` | `IACCVIOL` / `DACCVIOL` | 取指/数据访问被 MPU 拒绝 |
| | `MSTKERR` / `MUNSTKERR` | MPU 相关的压栈/出栈错误 |
| | `MMARVALID` | `MMFAR` 中的故障地址有效 |
| `HFSR` | `FORCED` | 由其它故障升级而来，需看 CFSR 找原因 |
| | `VECTTBL` | 取向量表时发生总线错误（向量表地址/内容不对） |
| `DFSR` | `HALTED` / `BKPT` 等 | 调试事件相关 |
| `MMFAR` / `BFAR` | 地址值 | 仅在对应 `VALID` 位为 1 时有效 |

### 保存现场的最小 HardFault 处理函数

异常入口压入的栈帧里包含被打断代码的 `R0`–`R3`、`R12`、`LR`、`PC`、`xPSR`。栈帧布局（带浮点扩展帧和无浮点基本帧）见 [[c-interrupts-concurrency]] 中的图。下面是一个在调试器里常用的实现：

```c
#include <stdint.h>
#include "core_cm4.h"

void hard_fault_handler_c(uint32_t *stack, uint32_t exc_return);

__attribute__((naked)) void HardFault_Handler(void)
{
    __asm volatile(
        "tst lr, #4\n"            /* EXC_RETURN bit2：0 用 MSP，1 用 PSP */
        "ite eq\n"
        "mrseq r0, msp\n"
        "mrsne r0, psp\n"
        "mov r1, lr\n"
        "b hard_fault_handler_c\n"
    );
}

void hard_fault_handler_c(uint32_t *stack, uint32_t exc_return)
{
    volatile uint32_t stacked_r0   = stack[0];
    volatile uint32_t stacked_lr   = stack[5];
    volatile uint32_t stacked_pc   = stack[6];
    volatile uint32_t stacked_xpsr = stack[7];
    volatile uint32_t cfsr  = SCB->CFSR;
    volatile uint32_t hfsr  = SCB->HFSR;
    volatile uint32_t mmfar = SCB->MMFAR;
    volatile uint32_t bfar  = SCB->BFAR;

    (void)exc_return;
    (void)stacked_r0;
    (void)stacked_lr;
    (void)stacked_xpsr;

    /* 用调试器查看这些值；也可以写入备份 RAM 后复位上报 */
    __asm volatile("bkpt #0");
    for (;;) {
    }
}
```

定位步骤：

1. 连上调试器，触发后查看 `stacked_pc`（出问题指令地址）、`stacked_lr`（调用返回到哪里）和 `stacked_xpsr`。
2. 用 `arm-none-eabi-addr2line -e firmware.elf <pc>` 或反汇编 `objdump -d` 找到具体指令和源码行。
3. 读取 `CFSR`：`NOCP` 多半是 FPU 没使能或 ABI 不对；`INVSTATE` 多半是函数指针/合法地址跳错；`PRECISERR`/`DACCVIOL` 配合 `BFAR`/`MMFAR` 看访问了什么地址；`STKERR`/`UNSTKERR` 指向栈溢出或栈指针损坏；`UNDEFINSTR` 检查是否跳进了数据区。
4. 若 `HFSR.FORCED` 置位，说明故障是由其它可配置故障升级来的，关注 `CFSR` 中对应位；如果 `VECTTBL` 置位，检查向量表内容与 `VTOR`。
5. 如果没有连接调试器，把关键寄存器写入备份 RAM（.noinit 段或 RTC 备份寄存器）并在下次启动上报，比只留一个死循环更有用。

Cortex-M 上 HardFault 的典型来源：

| 原因 | 线索 |
| --- | --- |
| 空指针、野指针、函数指针地址无效 | `INVSTATE`/`IBUSERR`，PC 或访问地址异常 |
| 栈溢出 | `STKERR`/`MSTKERR`，SP 指向非法区域；中断多、回调深、局部大数组 |
| 非对齐访问 | `UNALIGNED` 或 `PRECISERR`（M0/M0+ 上更常见） |
| FPU 未使能 / ABI 混用 | `NOCP`，异常发生在第一条浮点指令 |
| 除零（启用陷阱时） | `DIVBYZERO` |
| 访问未使能时钟的外设 | `PRECISERR`，`BFAR` 指向外设地址（如未开 RCC 时钟就访问） |
| 向量表地址错误或未重定位 | `VECTTBL`，检查 `SCB->VTOR` 与链接地址 |
| 在只读 Flash 上写 / MPU 拦截 | `DACCVIOL`，`MMFAR` 有效 |

## 五、静态分析、规范与断言

### 编译器与静态分析工具

把警告当作必须处理的问题，比事后用调试器找 bug 便宜得多：

- GCC/Clang 警告：`-Wall -Wextra -Wconversion -Wsign-conversion -Wshadow -Wcast-align -Wformat=2 -Wundef -Wdouble-promotion`，在 CI 中配合 `-Werror`。
- GCC `-fanalyzer`：做过程内和部分跨过程缺陷路径分析，能发现空指针解引用、资源泄漏、未初始化使用等，编译时间会增加，适合本地或夜间构建。
- `cppcheck --enable=all --inconclusive`、`clang-tidy`：检查越界、未使用变量、可移植性问题；注意根据项目配置抑制误报并保留理由。
- MISRA C:2012 / C:2023 与 SEI CERT C：面向汽车、工业、医疗等安全相关项目的编码规范。MISRA 规则多，项目通常按安全等级裁剪；不要为了"过规则"写抑制注释，先判断规则背后的风险是否在本项目成立。

### 断言与运行期检查

`assert()` 来自 `<assert.h>`，在定义 `NDEBUG` 后会被编译掉。嵌入式项目常自定义断言宏，把文件名、行号和错误码保存下来再复位或进入安全状态：

```c
#define CONFIG_ASSERT(cond)                                      \
    do {                                                         \
        if (!(cond)) {                                           \
            assert_failed((uint8_t *)__FILE__, __LINE__);        \
        }                                                        \
    } while (0)
```

使用注意：

- 断言表达式里不要放副作用，如 `CONFIG_ASSERT(uart_write(...) == 0)`；断言可能被编译掉，状态也会变。
- 对外部输入、通信长度、数组下标和状态机非法转移这些"运行时可能真的发生"的情况，用显式错误处理而不是断言。断言适合检查"绝不应该发生"的内部不变式。
- 错误处理统一出口：记录错误码、关闭危险输出（PWM、继电器）、进入安全状态或复位，避免 `while (1)` 死循环让看门狗也无法恢复（除非故意等待看门狗复位）。

## 六、测试：把逻辑从硬件里剥出来

### 主机端单元测试

把不依赖寄存器的纯逻辑（协议解析、CRC、状态机、滤波器、控制算法）抽成不访问硬件的函数，在 PC 上用普通 GCC 编译测试。运行时可以打开地址和未定义行为消毒器：

```bash
gcc -std=c11 -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer \
    tests/test_parser.c src/parser.c -o build/test_parser
./build/test_parser
```

在主机测试里：

- 用假的数据结构模拟寄存器块，或者用函数指针/HAL 接口把硬件访问替换成测试桩。
- 测试边界值：长度 0、最大长度、`NULL`、非法枚举、超时重试上限。
- 解析外部报文的模块可以用 libFuzzer/AFL 做模糊测试，在主机上找越界和死循环，比在 MCU 上跑几天有效得多。

常用的嵌入式 C 测试框架有 Unity、CMock、Ceedling、CMocka 等，选择一种并在 CI 中固定版本即可。

### 板级验证

- 栈水位检测：启动时把栈区填成固定魔数（如 `0xA5`），运行一段典型负载后检查从栈底往上有多少字节被改写，估算最坏栈用量；`-fstack-usage` 的静态分析结果与水位互相印证。
- 看门狗：确认主循环和关键任务都能按时喂狗，避免在中断里喂狗导致主循环卡死也复位不了（详见 [[mcu-watchdog-lowpower]]）。
- 故障注入：给 Flash 擦写、I2C 超时、队列满、内存分配失败设计可触发的测试钩子，验证错误路径而不是只测正常路径。
- 用逻辑分析仪/示波器观察关键引脚和通信波形，用 ITM 输出轻量事件日志，与主机日志时间戳对齐。

## 七、常见问题速查

| 现象 | 可能原因 | 排查方向 |
| --- | --- | --- |
| `-O0` 正常，`-O2`/`-Os` 异常 | 未定义行为、缺少 `volatile`、依赖求值顺序 | 检查别名、溢出、未初始化变量、共享数据；用 UBSan 在主机复现 |
| 优化后变量在调试器里显示 `<optimized out>` | 变量被优化进寄存器或删除 | 用 `-Og` 调试；`volatile` 仅用于确实需要的共享/寄存器对象 |
| 加了 `printf` 后时序变差甚至丢中断 | 格式化输出耗时、阻塞、不可重入 | 中断里只入队；跟踪用 ITM 少量输出 |
| HardFault 只看到死循环 | 没有保存栈帧和 CFSR | 用 naked 处理函数保存现场，或使能各自的 fault handler |
| 偶发 HardFault，复现困难 | 栈溢出、野指针、竞态、cache 一致性 | 检查栈水位、CFSR/MMFAR/BFAR、共享变量保护、DMA cache 维护 |
| 单元测试通过，硬件上偶发失败 | 主机测试没有模拟并发、外设超时和未对齐访问 | 补充并发/超时用例，边界和错误路径做板级注入测试 |
| MISRA 检查大量报错 | 规则集未裁剪、旧代码遗留 | 先处理高严重度规则，记录偏差和理由，不要全局套抑制 |
| 优化后 Flash 突然溢出 | `-O3` 内联展开、`printf %f`、大查找表进 RAM | 看 map 文件贡献者，改用 `-Os`、`const`、分离调试日志 |

## 参考

- cppreference：未定义行为、实现定义行为 — https://en.cppreference.com/w/c/language/behavior
- GCC 官方手册：优化选项、警告选项、开发者选项 — https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html 、https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
- STMicroelectronics：PM0214 Cortex-M4 编程手册（故障处理、CFSR、调试） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- STMicroelectronics：RM0090 STM32F4 参考手册（调试支持 Figure 485） — https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- Arm：CMSIS 内核头文件（`CoreDebug`、`DWT`、`SCB`、`ITM_SendChar`） — https://github.com/ARM-software/CMSIS_5
- Memfault Interrupt：A Practical Guide to ARM Cortex-M Exception Handling — https://interrupt.memfault.com/blog/arm-cortex-m-exceptions-and-nvic
- SEI CERT C Coding Standard — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
- MISRA C 官方规范说明 — https://www.misra.org.uk/
