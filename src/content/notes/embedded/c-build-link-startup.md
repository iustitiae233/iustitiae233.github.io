---
title: '嵌入式C预处理、编译链接与启动'
description: ''
pubDate: '2026-12-17 15:00:00'
category: 'embedded'
tags: ['C语言', '编译器', '链接脚本', '启动代码', '向量表', 'ELF']
---

## 引言

写好的 `.c` 文件要变成能烧进芯片的二进制，中间经过四道工序：预处理把宏展开、头文件包含进去；编译器把 C 源码翻译成目标架构的汇编；汇编器把汇编变成可重定位目标文件；链接器把多个目标文件、库和链接脚本合在一起，确定每个函数和变量的最终地址，再生成 ELF，最后用 `objcopy` 转出 `.bin` 或 `.hex`。

桌面程序通常不用关心后面几步：编译器默认知道操作系统怎么加载程序、栈在哪里、全局变量谁初始化。裸机没有操作系统，链接脚本要自己写，向量表要自己放，`.data` 和 `.bss` 要由启动代码初始化。理解这条流水线，才能看懂 `undefined reference`、`.data will not fit in region RAM`、程序上电跑飞这类问题。

## 一、从源文件到可执行文件

以 `arm-none-eabi-gcc` 为例，一个 `.c` 文件的完整路径：

| 阶段 | 输入 → 输出 | 工具/选项 | 主要工作 |
| --- | --- | --- | --- |
| 预处理 | `.c` → `.i` | `gcc -E` | 展开宏、包含头文件、处理条件编译 |
| 编译 | `.i` → `.s` | `gcc -S` | 语法语义分析、优化、生成汇编 |
| 汇编 | `.s` → `.o` | `as`（`gcc -c` 调用） | 生成机器码、符号表和重定位信息 |
| 链接 | `.o` + `.a` + `.ld` → `.elf` | 链接器 `ld`（`gcc` 调用） | 合并段、解析符号、按链接脚本分配地址 |
| 格式转换 | `.elf` → `.bin`/`.hex` | `objcopy` | 提取可烧录的段 |

`-c` 会做预处理、编译、汇编，停在 `.o`；`gcc` 不带 `-c` 会继续调用链接器。GCC 编译器本身的内部阶段是前端、中端优化和后端代码生成：

![[c-compiler-pipeline.webp|编译器结构：C、C++、Ada、Java 等源语言经过前端、中端优化和后端代码生成，输出 ARM、SPARC、x86_32、PowerPC 等目标架构的代码]]

*图：编译器前中后三段结构：前端负责语言相关的语法语义检查，中端做目标无关优化，后端生成目标架构代码。图源：Wikimedia Commons，Pronesto，CC BY-SA 3.0。*

一个 `.c` 文件叫一个**翻译单元**（translation unit）。每个翻译单元独立编译，互相之间只需要看到声明；链接阶段才把符号引用和定义对上。

## 二、预处理：宏与条件编译

预处理是文本级替换，理解这一点就能理解所有宏陷阱。

### 宏展开的规则与坑

```c
#define SQUARE(x) ((x) * (x))
int a = SQUARE(i++);      /* 展开成 ((i++) * (i++))，i 自增两次，未定义行为 */
```

带参数的宏按文本替换，参数出现几次就求值几次。能用内联函数替代的宏尽量用 `static inline` 函数：

```c
static inline int square_int(int x)
{
    return x * x;
}
```

需要定义"多条语句组成的一个宏"时，用 `do { ... } while (0)` 包起来：

```c
#define LOG_ERROR(msg)                    \
    do {                                  \
        log_write(LOG_LEVEL_ERROR, msg);  \
        error_count++;                    \
    } while (0)

if (ready)
    LOG_ERROR("not ready");   /* 展开后是完整的一条语句，不会让 else 悬空 */
```

`#` 把宏参数转成字符串字面量，`##` 拼接记号：

```c
#define STRINGIFY(x)  #x
#define JOIN(a, b)    a##b

STRINGIFY(hello);             /* "hello" */
JOIN(uart_, 1)                /* uart_1 */
```

注意 `#x` 不会先展开 `x` 里的宏；需要先展开再字符串化时套一层：

```c
#define STRINGIFY_RAW(x)  #x
#define STRINGIFY(x)      STRINGIFY_RAW(x)
#define VERSION 3
STRINGIFY(VERSION);           /* "3"，而不是 "VERSION" */
```

其他要点：

- 头文件用包含保护（`#ifndef FILE_H` / `#define FILE_H` / `#endif`）；`#pragma once` 在常见工具链上可用但不是标准，跨工具链项目优先用包含保护。
- `#include <...>` 在系统/工具链头文件路径里查找，`#include "..."` 先找当前文件目录再找包含路径。头文件路径顺序会影响同名头文件被谁包含到，构建日志里保留 `-H`/`-MD` 依赖信息方便排查。
- `#if` 只能使用编译期整数常量表达式；`defined(X)` 是预处理运算符。`#ifdef` 只判断宏是否定义，不判断值是否为 0。
- 预定义宏 `__FILE__`、`__LINE__`、`__DATE__`、`__TIME__` 常用于日志和断言。`__DATE__`/`__TIME__` 会让每次编译的产物不同，破坏可复现构建，发布固件里避免使用。
- `#error` 在配置不满足时中止编译，`#warning` 谨慎使用。
- 宏没有作用域，定义后会污染后续所有包含链；私有宏在使用后可以 `#undef`，头文件导出宏时统一加项目前缀。

### 常量定义

嵌入式代码里常量优先用 `enum` 或 `static const` 变量。宏定义整数常量不会带来额外开销，但没有类型检查，调试器里看不到符号；`static const` 有类型，但如前所述在 C 里不能当数组长度或 `case` 常量，见 [[c-keywords-storage]]。常量表（字体、波形、状态表）应声明为 `static const` 数组并放在 Flash，而不是运行时赋值给全局数组。

## 三、编译与汇编：选项会改变结果

### 目标架构与 ABI 选项

Cortex-M 常用选项：

```text
-mcpu=cortex-m4
-mthumb
-mfloat-abi=hard          # 使用 FPU 寄存器传参，需要硬件 FPU 和配套库
-mfpu=fpv4-sp-d16         # 单精度 FPU
-std=c11
```

`-mcpu`、`-mthumb`、`-mfloat-abi`、`-mfpu` 共同决定指令集和调用约定。同一个工程里所有 `.c`、启动文件、静态库都必须用一致的选项编译。把用 `soft` 浮点编译的库链接进 `hard` 浮点工程，代码可能直接 HardFault 或参数错位，链接器只会在 ABI 标记不一致时给出部分警告。Cortex-M0/M0+ 没有 FPU，只能用软件浮点，选项里不要加 `-mfloat-abi=hard`。

### 警告与优化

一组适合嵌入式工程的 GCC 警告：

```text
-Wall -Wextra -Werror
-Wconversion -Wsign-conversion
-Wshadow -Wformat=2 -Wundef
-Wpointer-arith -Wcast-align
-Wdouble-promotion
```

`-Wdouble-promotion` 能发现把 `float` 提升成 `double` 的运算（M0/M3 上代价很高），`-Wcast-align` 提醒可能产生非对齐访问的强制转换。`-Werror` 把警告当错误，适合 CI；本地开发可以临时去掉，但不要长期允许警告堆积。

优化等级、未定义行为和测量方法见 [[c-optimization-debugging]]。本节只强调与链接相关的两个选项：

```text
-ffunction-sections -fdata-sections
```

它们让每个函数和每个数据对象单独成段，链接器配合 `--gc-sections` 可以删除未被引用的函数/变量，减少 Flash 占用。代价是段数量变多，需要启动/链接脚本用通配符收集，并且向量表、初始化表等必须用 `KEEP()` 保留。

`-g3` 生成完整调试信息（包括宏定义），调试器里查看变量和宏会方便很多；调试信息不进入 `.bin`，但会增大 `.elf`。

## 四、链接：段、符号与链接脚本

链接器做的事情可以概括为三类：

1. 合并输入目标文件中的同名段（`.text`、`.data`、`.bss` 等）。
2. 解析所有未定义符号，给出最终地址（重定位）。
3. 按链接脚本的 `MEMORY` 和 `SECTIONS` 规则决定每一段放在哪个地址区域。

链接器把多个目标文件和库合成为可执行文件：

![[c-linker.webp|链接：多个目标文件和库经过链接器处理后生成库、动态库或可执行文件]]

*图：链接器接收多个目标文件与库、解析符号并合并输出单个目标。裸机工程中链接器还要按链接脚本把各段放到 Flash 和 SRAM 的固定地址。图源：Wikimedia Commons，Qef，公有领域。*

### ELF 段与 VMA/LMA

| 段 | 内容 | 运行地址（VMA） | 加载地址（LMA） |
| --- | --- | --- | --- |
| `.isr_vector` | 向量表 | Flash | Flash |
| `.text` | 代码 | Flash | Flash |
| `.rodata` | 常量、字符串字面量 | Flash | Flash |
| `.data` | 有非零初值的全局/静态变量 | RAM | Flash |
| `.bss` | 零初始化/未初始化全局/静态变量 | RAM | 无加载映像 |
| `.init_array` | 构造函数指针表 | Flash | Flash |

关键区别是 `.data` 的 VMA 和 LMA 不同：程序运行时变量在 RAM 中（VMA），但其初值镜像存放在 Flash 中（LMA）。启动代码必须把初值从 `_sidata` 指向的 Flash 拷贝到 `_sdata`–`_edata` 指向的 RAM 区域；`.bss` 没有加载映像，启动代码把它从 `_sbss` 到 `_ebss` 清零。链接脚本里的 `AT> FLASH` 就是指定 LMA 的写法。

### 一个最小链接脚本

以 STM32F4 为例（512KB Flash 从 `0x08000000` 开始，128KB SRAM 从 `0x20000000` 开始，实际容量按具体芯片修改）：

```ld
ENTRY(Reset_Handler)

MEMORY
{
  FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
  RAM   (xrw) : ORIGIN = 0x20000000, LENGTH = 128K
}

_estack = ORIGIN(RAM) + LENGTH(RAM);   /* 主栈从 RAM 顶端向下增长，需保持 8 字节对齐 */

SECTIONS
{
  .isr_vector :
  {
    . = ALIGN(4);
    KEEP(*(.isr_vector))
    . = ALIGN(4);
  } > FLASH

  .text :
  {
    . = ALIGN(4);
    *(.text*)
    *(.rodata*)
    . = ALIGN(4);
  } > FLASH

  _sidata = LOADADDR(.data);            /* .data 在 Flash 中的初值起始地址 */

  .data :
  {
    . = ALIGN(4);
    _sdata = .;
    *(.data*)
    . = ALIGN(4);
    _edata = .;
  } > RAM AT > FLASH

  .bss (NOLOAD) :
  {
    . = ALIGN(4);
    _sbss = .;
    *(.bss*)
    *(COMMON)
    . = ALIGN(4);
    _ebss = .;
  } > RAM
}
```

逐条解释：

- `ENTRY(Reset_Handler)` 指定 ELF 入口符号；复位后 CPU 从向量表取出的仍然是 `Reset_Handler` 的地址，二者一致。
- `MEMORY` 定义 Flash 和 RAM 的地址与长度；容量写错会导致链接器把代码放到不存在的地址，或者把变量挤出 RAM。
- `KEEP(*(.isr_vector))` 防止 `--gc-sections` 删除向量表；`.isr_vector` 必须放在 Flash 最前面，否则复位后取的"初始 MSP"和 "Reset 地址"就是错的。
- `.data > RAM AT > FLASH` 表示运行在 RAM、加载镜像在 Flash；`_sidata = LOADADDR(.data);` 取得 Flash 中的加载地址。
- `.bss (NOLOAD)` 告诉链接器不需要为 `.bss` 在二进制镜像里生成数据，只预留 RAM 地址。
- 链接脚本符号（`_estack`、`_sidata` 等）在 C 里声明为 `extern uint32_t _sidata;`，使用 `&_sidata` 取地址；它们本身不是变量值，不要写 `_sidata` 当数值用。
- 栈、堆位置需要单独规划：很多工程在链接脚本里保留 `.heap` 或 `_user_heap_stack` 段，并在启动代码里给 `_sbrk` 提供边界；如果链接脚本只定义了 `_estack`，堆就会向栈方向增长，冲突时没有保护。

### 链接器选项与检查

```bash
arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb \
  -T STM32F407VGTx_FLASH.ld \
  -Wl,--gc-sections \
  -Wl,-Map=build/firmware.map \
  -Wl,--print-memory-usage \
  -o build/firmware.elf build/main.o ... \
  -lc -lm -lnosys

arm-none-eabi-objcopy -O binary build/firmware.elf build/firmware.bin
```

常用检查工具：

| 命令 | 用途 |
| --- | --- |
| `arm-none-eabi-size firmware.elf` | 查看 text/data/bss 大小 |
| `arm-none-eabi-nm -n firmware.elf` | 按地址列出符号，确认按预期顺序和位置放置 |
| `arm-none-eabi-objdump -h firmware.elf` | 查看各段地址、大小、加载地址 |
| `arm-none-eabi-readelf -S -l -s firmware.elf` | 查看 ELF 节、段、符号表 |
| `firmware.map` | 每个符号来自哪个文件、各段占用多少字节、被丢弃的段 |
| `arm-none-eabi-objcopy -O ihex/binary` | 生成烧录文件 |

链接完成后先看 `--print-memory-usage` 的 RAM/Flash 百分比，再看 map 里 `.data` 和 `.bss` 的贡献者。如果 `.data` 异常大，很可能是某个大数组没加 `const`，或者没有用 `static`/局部化导致每个编译单元都生成一份。

## 五、启动代码与向量表

Cortex-M 复位后的硬件行为：

1. 从向量表偏移 `0x00` 读出主栈指针初始值，写入 `MSP`；
2. 从偏移 `0x04` 读出 `Reset_Handler` 地址，跳到那里开始执行。

向量表的结构固定：

![[c-vector-table.webp|Cortex-M4 向量表（PM0214 Figure 11）：偏移 0x0000 存初始栈指针值，0x0004 是 Reset，之后是 NMI、HardFault、MemManage、BusFault、UsageFault、SVCall、DebugMonitor、PendSV、SysTick，0x0040 开始是外部 IRQ0 到 IRQ239]]

*图：Cortex-M4 向量表：第 0 项是初始 MSP 数值，第 1 项是 Reset 处理函数地址，第 4–15 项是系统异常，偏移 0x40 起是外部中断 IRQ0…。表项共 4 字节，最多 240 个外部中断。图源：STMicroelectronics PM0214 Rev 10，Figure 11。*

表中前 16 项（异常号 1–15 加上第 0 项初始 SP）是内核使用的，从偏移 `0x40` 开始才是芯片外设中断。用 C 定义向量表的写法见 [[c-function-pointers-callbacks]]。

### 启动代码做的事

`Reset_Handler` 是用 C 或汇编写的启动函数，位于 `.text` 中。一个最小 C 版本：

```c
#include <stdint.h>

extern uint32_t _sidata;
extern uint32_t _sdata;
extern uint32_t _edata;
extern uint32_t _sbss;
extern uint32_t _ebss;

extern void SystemInit(void);
extern void __libc_init_array(void);

void Reset_Handler(void)
{
    /* 1. 把 .data 的初值从 Flash 拷贝到 RAM */
    uint32_t *src = &_sidata;
    uint32_t *dst = &_sdata;
    while (dst < &_edata) {
        *dst++ = *src++;
    }

    /* 2. 把 .bss 清零 */
    for (dst = &_sbss; dst < &_ebss; ++dst) {
        *dst = 0u;
    }

    /* 3. 时钟、FPU 等系统初始化 */
    SystemInit();

    /* 4. 调用 C 库初始化（C++ 构造函数、__attribute__((constructor)) 函数） */
    __libc_init_array();

    /* 5. 进入应用入口 */
    main();

    /* main 不应返回；万一返回，停在这里方便调试 */
    for (;;) {
    }
}
```

`SystemInit()` 通常由芯片厂商提供，负责打开 FPU、配置时钟等（时钟树配置见 [[mcu-rcc]]）。如果工程使用硬浮点，必须在任何可能生成浮点指令的代码之前使能 FPU 控制位（CPACR），否则第一条浮点指令就会触发 UsageFault；STM32 的 `SystemInit` 会做这件事，如果自己替换启动文件，别漏掉。

`__libc_init_array()` 会遍历 `.init_array` 和 `.preinit_array` 里的函数指针，执行 C++ 全局对象构造函数和带 `__attribute__((constructor))` 的初始化函数。使用 `--gc-sections` 时，链接脚本要保留这些数组段并定义 `__init_array_start`/`__init_array_end` 等符号，具体由 C 库/启动文件约定。

启动顺序中的常见依赖：`.data`/`.bss` 初始化必须在调用 C 函数之前完成，因为 C 函数会使用全局变量；`SystemInit` 如果需要访问时钟寄存器，寄存器属于内存映射 I/O，不依赖 `.data` 中的普通全局变量（但它的代码可能在初始化时用到常量）；一旦进入 `main`，所有有初值的全局变量都应当是正确值。

### 启动文件、内存布局与 Bootloader

- 启动文件（汇编或 C）里通常给所有中断处理函数提供弱定义 `Default_Handler`，用户在应用里定义同名强符号即可覆盖。链接后可以在 `nm` 里看到被覆盖的符号从 `W`（weak）变成 `T`（text）。
- Bootloader 和应用分区时，应用链接地址不再是 `0x08000000`，例如从 `0x08008000` 开始。应用启动时要将向量表地址写入 `SCB->VTOR`（ARMv7-M 要求向量表按表大小对齐，至少 128 字节），否则中断入口会指向 Bootloader 的向量表；跳转前还需要关闭中断和外设、恢复主栈指针，具体见 [[mcu-bootloader-iap]] 与 [[flash-partition-ota]]。
- 有的芯片把向量表放在 RAM 或允许重映射到别的启动区，链接脚本里 `.isr_vector` 的位置和 `VTOR` 要同步调整。

## 六、C 运行时库与输出重定向

裸机工程通常使用 `newlib-nano` 或厂商提供的精简 C 库，通过链接选项选择：

```text
-specs=nano.specs        # 使用 newlib-nano，减小代码体积
-specs=nosys.specs       # 提供空系统调用占位实现，避免找不到 _write/_sbrk 等
```

系统调用重定向是让 `printf`、`malloc`、`assert` 在 MCU 上工作的关键。newlib 的 `printf` 最终调用 `_write`，需要把它实现为向 UART 或 ITM 发送字符：

```c
int _write(int fd, char *buf, int len)
{
    (void)fd;
    for (int i = 0; i < len; ++i) {
        uart_send_byte((uint8_t)buf[i]);
    }
    return len;
}
```

需要注意：

- `newlib-nano` 默认不启用浮点格式化，需要在链接时加 `-u _printf_float` 才会输出 `%f`/`%g`；这会把相关库代码拉进来，增大固件。嵌入式日志更常用整数格式或自己写轻量格式化。
- `_sbrk` 决定 `malloc` 的堆边界；没有实现或边界写错会让 `malloc` 返回无效地址。除非确实需要，不要在裸机上使用动态分配（[[c-pointers-arrays]]）。
- semihosting（通过调试器宿主完成 I/O）会执行 `BKPT` 指令，依赖调试器连接，退出调试器后程序会停在断点；生产固件不要用 semihosting 做日志。
- 链接时用 `-Wl,--wrap=printf` 可以拦截库函数调用做自己的实现，但会改变行为，按项目需要选择。

## 七、常见构建与启动错误

| 现象 | 原因 | 排查 |
| --- | --- | --- |
| `undefined reference to foo` | 缺少源文件/库、函数名拼写错误、C/C++ 名称修饰不一致 | 检查链接命令的 `.o` 和库顺序，C++ 调用 C 函数用 `extern "C"` |
| `multiple definition of foo` | 头文件里放了变量定义；同一源文件被链接两次；GCC 10+ 默认 `-fno-common` | 头文件只放 `extern` 声明，定义只留一处 |
| 编译链接通过但上电就跑飞 | 向量表没放最前、初始栈指针错误、`Reset_Handler` 地址不对 | 检查 `.map` 中 `g_vector_table` 地址、向量表前两项、启动文件 |
| `.data` 里的大数组凭空出现 | 大数组没有加 `const`，或有初值的全局数组被放进 RAM | 加 `static const`/移到 Flash；检查 map 中 `.data` 贡献者 |
| `region RAM overflowed` | 链接脚本容量写错，或 `.bss` 过大 | 检查芯片实际 RAM 大小；看 map 中最大几个 `.bss` 符号 |
| 局部变量值每次编译不同 / 未初始化 | 启动代码没清 `.bss` 或 `.data` 没拷贝 | 用调试器看 `_sbss`/`_edata` 地址和内存内容 |
| `--gc-sections` 后中断不响应 | 向量表或处理函数被回收 | `KEEP(*(.isr_vector))`、`__attribute__((used))`，必要时 `-u` 保留符号 |
| 一调用浮点函数就 HardFault | FPU 没使能，或硬浮点/软浮点 ABI 混用 | 检查 CPACR 初值和所有库的编译选项 |
| 程序在 `printf` 里卡住或崩溃 | 没有重定向 `_write`、用了 semihosting、栈不够、在中断里调用 | 实现 `_write`，生产关闭 semihosting，中断里只用环形缓冲 |
| `main` 之前就崩在 `Reset_Handler` | `_sidata`/`_sdata` 符号地址错了，或 `.data` 段 LMA 没设对 | 对照链接脚本和反汇编检查拷贝循环的源/目的地址 |

## 参考

- GNU ld 官方手册：脚本、`MEMORY`/`SECTIONS`、`LOADADDR`、`KEEP` — https://sourceware.org/binutils/docs/ld/Scripts.html
- GCC 官方手册：预处理选项、目标选项、警告选项、链接选项 — https://gcc.gnu.org/onlinedocs/gcc/
- cppreference：预处理指令与宏 — https://en.cppreference.com/w/c/preprocessor
- STMicroelectronics：PM0214 Cortex-M4 编程手册（向量表、异常入口、系统控制寄存器） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- STMicroelectronics：STM32CubeF4 启动文件与链接脚本参考 — https://github.com/STMicroelectronics/STM32CubeF4
- newlib / newlib-nano 文档（系统调用重定向、`_write`、`_sbrk`） — https://sourceware.org/newlib/
- Arm：AAPCS32 过程调用标准 — https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst
