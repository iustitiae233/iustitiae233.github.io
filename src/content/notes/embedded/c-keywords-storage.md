---
title: '嵌入式C关键字与存储类'
description: ''
pubDate: '2026-12-17 12:00:00'
category: 'embedded'
tags: ['C语言', 'volatile', 'const', 'static', '存储类']
---

## 引言

同样的变量定义，放在函数里、放在文件顶层、加上 `static`、加上 `const`，最终可能落在栈上、SRAM 的 `.data`/`.bss` 段、也可能落到 Flash 的 `.rodata` 段；编译器对它的读写能否优化、被谁可见，也都不一样。嵌入式代码需要在有限 RAM 里安排缓冲区，在 Flash 里放常量表，还要让中断和主循环安全地共享标志。这些安排靠的是一组关键字：`static`、`extern`、`volatile`、`const`。

这些关键字的常见误解集中在一句话："`volatile` 就是多线程安全"、"`const` 就是放在 Flash"、"`static` 就是只初始化一次"、"`extern` 就是外部定义的变量"。每一条都只说对了一部分。下面按"存储期与链接性 → 内存段 → 各关键字语义 → 编译器扩展"的顺序梳理。

## 一、作用域、链接性与存储期

C 对象的属性可以拆成三个相互独立的维度：

| 属性 | 取值 | 含义 |
| --- | --- | --- |
| 作用域（scope） | 块作用域、函数作用域、文件作用域 | 名字在源码的哪些位置可见 |
| 链接性（linkage） | 外部链接、内部链接、无链接 | 多个编译单元（.c 文件）能否引用同一个名字 |
| 存储期（storage duration） | 自动、静态、线程、动态分配 | 对象何时创建、何时销毁、初值何时设置 |

五个存储类说明符的作用：

| 说明符 | 用在哪里 | 链接性 | 存储期 |
| --- | --- | --- | --- |
| `auto` | 块内局部变量（默认） | 无 | 自动 |
| `register` | 块内变量 | 无 | 自动，不能取地址 |
| `static` | 文件或块内 | 文件作用域：内部链接；块内：无链接 | 静态 |
| `extern` | 文件或块内 | 声明外部链接的名字，不定义对象 | 取决于实际定义 |
| `_Thread_local` | 文件或块内 | 与 static/extern 组合 | 线程（需要运行环境支持） |

`typedef` 在语法上也占存储类说明符的位置，但它定义的是类型别名，不创建对象。

裸机程序通常只有一个主线程，`_Thread_local` 没有实际意义；FreeRTOS 项目使用线程局部存储还要看 C 库与 RTOS 配置，不能默认它和任务本地变量等价。下面只讨论其余四个。

## 二、程序内存分段

编译器和链接器把程序分成几个段，每个段的初始化和运行位置不同：

![[c-program-memory-layout.webp|程序内存布局：高地址为栈（向下增长），低地址为可执行代码段 .text，向上依次是已初始化数据段 .data、未初始化数据段 .bss，以及向上增长的堆]]

*图：典型的程序内存布局：栈向低地址增长，堆向高地址增长，中间是 `.bss`、`.data`、`.text`。在 MCU 上 `.data` 的初值镜像保存在 Flash 中，启动时拷贝到 RAM。图源：Wikimedia Commons，Giovanni Alfredo Garciliano Díaz / Dougct，CC BY-SA 3.0。*

| 段 | 存放内容 | 位置 | 初值来源 |
| --- | --- | --- | --- |
| `.text` | 函数代码、启动代码 | Flash | 链接器写入 |
| `.rodata` | 字符串字面量、`const` 全局数据、常量表 | Flash | 链接器写入 |
| `.data` | 有非零初值的全局/静态变量 | RAM（初值镜像在 Flash） | 启动代码从 Flash 拷贝 |
| `.bss` | 零初始化或未初始化的全局/静态变量 | RAM | 启动代码清零 |
| 栈 | 局部变量、调用帧、中断压栈帧 | RAM（向下增长） | 运行时 |
| 堆 | `malloc` 等动态分配 | RAM（向上增长） | 运行时管理 |

在 Cortex-M 上，Flash 与 SRAM 通过总线矩阵连接到内核，取指、读常量、读写 SRAM 的路径不同。以 STM32F4 为例：

![[c-system-architecture.webp|STM32F4 系统架构（RM0090 Figure 1）：Cortex-M4 内核经 ICode、DCode 总线访问 Flash，经系统总线与 DMA 通过总线矩阵访问 SRAM 和外设]]

*图：STM32F4 系统架构：内核通过 ICode/DCode 总线读取 Flash，通过系统总线经过总线矩阵访问 SRAM 与外设，DMA 也作为主设备共享总线矩阵。图源：STMicroelectronics RM0090 Rev 23，Figure 1。*

这张图解释了两条常见选择：

- 常量表和字符串字面量应声明为 `const` 并放在 Flash（`.rodata`），避免占用本就宝贵的 SRAM。
- 高频执行的代码通常放 Flash，但在擦写 Flash（如 Bootloader 更新固件）期间，Flash 无法取指，需要把擦写函数搬到 RAM 运行，常见做法是 `__attribute__((section(".ramfunc")))`，具体链接配置见 [[c-build-link-startup]] 和 [[mcu-bootloader-iap]]。

`.data` 拷贝、`.bss` 清零、栈顶与向量表的设置由启动代码完成，过程是一段在 `main` 之前运行的汇编或 C 代码，详见 [[c-build-link-startup]]。

## 三、`static` 与 `extern` 的真实语义

### `static` 修饰文件作用域对象

文件顶层的 `static` 把名字的链接性从外部改为内部：只有当前编译单元能看到它。这对嵌入式项目有两个直接好处：

1. 模块私有函数和变量不会和别的 `.c` 文件里的同名符号冲突。
2. 链接器开启 `-ffunction-sections -fdata-sections --gc-sections` 后，没有被引用的 `static` 函数/数据可以安全回收。

```c
/* uart_driver.c */
static uint8_t s_rx_buf[128];    /* 仅本文件可见，放在 .bss */

static void uart_reset_state(void) /* 内部链接，其它文件无法调用 */
{
    s_rx_buf[0] = 0;
}

void uart_init(void)              /* 外部链接，声明在 uart_driver.h 中 */
{
    uart_reset_state();
}
```

头文件里放函数声明用 `extern`（可以省略关键字）或者直接写函数原型，**不要放有初值的变量定义**：

```c
/* uart_driver.h */
#ifndef UART_DRIVER_H
#define UART_DRIVER_H

extern uint8_t g_uart_status;    /* 声明，不分配存储 */
void uart_init(void);

#endif
```

在头文件里写 `uint8_t g_uart_status;` 会被每个包含它的 `.c` 各定义一次。旧版 GCC 的 `-fcommon` 会把这些暂定定义合并，GCC 10 起默认 `-fno-common`，直接报重复定义错误。第一次遇到"某个变量 multiple definition"时，先检查头文件里是不是放了定义。确实需要文件私有全局变量时用 `static`，不要放在头文件里——在头文件里写 `static uint8_t buf[128];` 会让每个包含它的编译单元各得到一份 128 字节副本，RAM 被悄悄吃掉。

### `static` 修饰块内对象

函数内的 `static` 局部变量没有链接性，但存储期变成静态：它在程序整个生命周期内存在，只初始化一次，初值必须是常量表达式。

```c
uint32_t next_sequence(void)
{
    static uint32_t seq = 0;    /* 只在首次进入前初始化一次 */
    return ++seq;
}
```

这个特性在裸机上很方便，也有一个常被忽略的副作用：**static 局部变量不是可重入的**。如果 `next_sequence` 既会被主循环调用，又会被中断调用，两个上下文会共享同一个 `seq`，`++seq` 本身也不是原子操作，结果不可预测。中断和主循环共享状态要么加临界区，要么改用传参/上下文结构，见 [[c-interrupts-concurrency]]。

### `extern` 与暂定定义

`extern int g_value;` 只是声明，告诉编译器这个名字别处有定义，不分配空间。定义只应出现一次，通常在一个 `.c` 里写 `int g_value = 0;` 或 `int g_value;`（文件作用域不带 `extern` 的 `int g_value;` 是暂定定义，最终由链接器决定放在 `.bss`）。头文件用 `extern` 声明，包含头文件的代码就能共享同一个对象。

`extern` 也能修饰函数和数组：

```c
extern const uint8_t font_table[];
extern size_t font_table_len;
```

数组声明不写长度时，`sizeof(font_table)` 在这个编译单元不可用（不完整类型），需要长度时把长度作为单独常量导出或通过函数接口获取。

### `static const` 与 C 的常量陷阱

C 语言里文件作用域的 `const int n = 8;` 默认具有**外部链接**（和 C++ 不同）。要让常量只在本文件可见，写 `static const`。即使写成 `static const int n = 8;`，在 C 中它也不是整数常量表达式，不能用于数组长度、`case` 标签或位域宽度：

```c
static const int BUF_SIZE = 32;
uint8_t buf[BUF_SIZE];          /* C99/C11 中不合法（变长数组或错误），取决于上下文 */

#define BUF_SIZE 32             /* 或 */
enum { BUF_SIZE = 32 };         /* 编译期常量，适合数组长度和 case */
_Static_assert(BUF_SIZE > 0, "BUF_SIZE must be positive");
```

常量表（波形表、字体、状态转移表）用 `static const` 数组并确认它落在 `.rodata`：查看 map 文件里的段名或符号地址是否在 Flash 地址范围。某些工具链或架构（如 AVR 的哈佛结构）不加特殊属性时 `const` 变量未必放 Flash，Cortex-M 上通常没问题，但最终仍以链接脚本和 map 为准。

## 四、`volatile`：保证什么、不保证什么

### 标准给了什么保证

`volatile` 告诉编译器：被限定对象的每次读、写都是程序可观察的副作用，不能省略、合并，也不能把值长期缓存在寄存器里。编译器对 volatile 访问的次序必须和源代码中的求值次序一致（相对其它 volatile 访问），每次访问必须真实发到总线上。

这正好对应两类场景：

1. **内存映射寄存器**：状态位会由硬件改变，写配置寄存器有副作用。例如轮询接收标志：

```c
#define UART1_SR   (*(volatile uint32_t *)0x40011000UL)

while ((UART1_SR & UART_SR_RXNE) == 0u) {
    /* 等待接收数据 —— 每次循环都必须重新读 UART1_SR */
}
```

2. **中断与主循环共享的变量**：ISR 在不可预测的时刻改变变量，主循环里的轮询不能把变量优化成常量：

```c
static volatile bool g_rx_done;

void USART1_IRQHandler(void)
{
    clear_uart_irq();
    g_rx_done = true;
}

int main(void)
{
    uart_start_rx();
    while (!g_rx_done) {
        /* 等待完成 */
    }
    process_rx();
}
```

`volatile const uint32_t *` 表示"只读但会变"的寄存器（如只读状态寄存器）：程序不能写它，但每次读都要重新访问。`const` 在左、`volatile` 在左且指针本身也 `const` 时，写法是 `const volatile uint32_t *const p`。

### 不保证什么

`volatile` 不提供原子性、互斥和内存序：

- `g_ticks++` 在 `volatile uint32_t g_ticks` 上是 load、add、store 三条指令。主循环和 SysTick 中断同时执行时，两个 `++` 会丢掉一次更新。
- `volatile` 结构体赋值可能是逐成员的多次读写，多字节状态会被读到"一半新一半旧"的组合。
- `volatile` 不阻止编译器和处理器在非 volatile 访问之间重排，也不阻止对非 volatile 共享数据的缓存。跨线程、跨核通信应该使用 C11 `<stdatomic.h>` 原子类型和明确的内存序；Cortex-M 上还可使用屏障指令 `__DMB()`、`__DSB()`、`__ISB()`（见 [[c-interrupts-concurrency]]）。
- 把普通变量都加上 `volatile` 不会让程序变得线程安全，只会阻止编译器优化、让代码更大更慢，还会掩盖真正的并发错误。

常见错误用法包括：

| 写法 | 问题 |
| --- | --- |
| `uint32_t *p = (uint32_t *)volatile_ptr;` 然后通过 `p` 读写 | 去掉 `volatile` 后访问可能被优化或重排；寄存器访问必须保留 `volatile` 限定 |
| `memcpy(buf, (const void *)volatile_buf, n)` | 去掉 `volatile` 做字节拷贝不是标准认可的方式，且无法保证访问次数；应逐次 volatile 读取到局部变量再处理 |
| 用 `volatile` 修饰 DMA 目标缓冲区，但没有处理 cache | CPU 在 Cortex-M7 上可能从 D-cache 读到旧数据；需要 cache invalidate/clean 或把缓冲区放不可缓存区，见 [[mcu-dma]] |
| 只用 `volatile` 保护多字节结构体 | 读到撕裂数据；用临界区或原子类型 |

### DMA 与共享缓冲区的边界

DMA 接收缓冲区是一个容易出错的场景：外设在后台写 RAM，CPU 要通过指针读取。C 标准层面 `volatile` 能防止编译器把循环里的读取移出循环，但它不改变 CPU cache 行为。Cortex-M0/M3/M4 没有数据 cache，通常用 `volatile` 或内存屏障就能保证读写顺序；Cortex-M7 有 cache，DMA 与 CPU 看到的内存可能不一致，需要在传输前后做 cache 维护，并把缓冲区按 cache line 对齐。具体做法和总线矩阵的关系见 [[mcu-dma]]。

## 五、`const`、`restrict`、`inline` 与 `_Static_assert`

### `const`

`const` 表示通过当前名字不能修改对象，属于接口契约：

```c
void send_bytes(const uint8_t *data, size_t len);   /* 承诺不修改 data 指向的内容 */

static const uint8_t crc_table[256] = { /* ... */ }; /* 只读查找表，放 Flash */
```

`const` 变量的值可以来自运行期初始化（例如 `const uint32_t measure = read_adc();`），但文件作用域的 `const` 对象必须在编译期初始化。C 语言不禁止强制转换去掉 `const`（`(uint8_t *)data`），但如果对象本身定义为 `const`，通过去掉 `const` 的指针写入是未定义行为；如果对象原本不是 `const`，只是通过 `const` 指针访问，去掉限定后写入可以工作，但接口设计上不应这么做。

不要依赖 `const` 保证数据一定在 Flash：查看链接脚本、段名和 map 文件才能确认。字符串字面量、`static const` 数组通常放 `.rodata`，局部 `const` 变量常常仍在栈或寄存器里。

### `restrict`

`restrict` 只用于指针类型，向编译器承诺：在这个指针所指向对象的访问范围内，凡是通过该指针访问的对象，都不会通过其它途径被修改。编译器可以据此消除冗余加载、合并写操作。违反承诺（两个指针有重叠）是未定义行为。

```c
void copy_bytes(uint8_t *restrict dst, const uint8_t *restrict src, size_t n);
```

标准库的 `memcpy` 就带 `restrict` 语义，所以重叠拷贝必须用 `memmove`。写新接口时，除非能明确保证调用方不传重叠缓冲区，否则不要加 `restrict`。

### `inline`

`inline` 是内联展开的提示，不是命令。头文件里的工具函数常规写法是：

```c
static inline uint32_t bit_mask(unsigned n)
{
    return (uint32_t)1u << n;
}
```

`static inline` 让每个编译单元都能内联，未内联时也在本单元生成一份本地副本，不会出现重复符号。单独写 `inline`（不带 `static`）会触发 C99 的内联链接规则：它可能只是一条内联定义，不提供外部定义，最终链接时反而找不到符号。需要强制内联时 GCC 才有 `__attribute__((always_inline))`，要配合 `inline` 使用。内联会增加代码体积，在 Flash 紧张的芯片上要用 `-Os` 和 map 文件核对。

### `register`

`register` 是给编译器的提示，表示变量尽量放寄存器，且不能取地址。现代编译器的寄存器分配器早已不依赖这个提示，嵌入式代码里不必使用它。

### `_Static_assert`

C11 的 `_Static_assert(expr, "message")` 在编译期检查常量表达式，不通过就编译失败。它不产生运行时代码，适合锁住寄存器结构体偏移、数组大小和协议字段宽度：

```c
#include <stdint.h>
_Static_assert(sizeof(uint32_t) == 4, "uint32_t must be 4 bytes");
_Static_assert(sizeof(struct wire_header) == 7, "wire header layout changed");
```

C11 需要包含 `<assert.h>` 或直接使用 `_Static_assert` 关键字；C23 起可直接写 `static_assert`。GCC/Clang 在 C11 前也提供 `_Static_assert` 作为扩展。

## 六、工具链扩展：段放置与符号修饰

裸机工程几乎都会用到 GCC/ARM 的工具链扩展，它们不属于标准 C，但决定了数据和函数放在哪一段：

| 属性 | 作用 | 典型用途 |
| --- | --- | --- |
| `__attribute__((section(".ramfunc")))` | 把函数放进指定段 | 擦写 Flash 期间在 RAM 运行的函数 |
| `__attribute__((section(".ccmram")))` | 放进 CCM RAM（STM32F4） | 数据或代码放 CCM，注意 CCM 不能被 DMA 访问 |
| `__attribute__((aligned(32)))` | 指定对齐 | DMA 缓冲区按 cache line 对齐（Cortex-M7） |
| `__attribute__((used))` | 即使未显式引用也保留 | 中断向量表、初始化表 |
| `__attribute__((weak))` | 弱符号，可被同名强符号覆盖 | 默认中断处理函数、可覆盖的钩子 |
| `__attribute__((constructor))` | 在 `main` 前由启动代码调用 | 模块自动初始化（需启动代码支持） |
| `__attribute__((noreturn))` | 告诉编译器函数不返回 | 错误停机函数、`main` 后的死循环封装 |
| `__attribute__((naked))` | 不生成函数入口/出口代码 | 只用汇编的异常处理入口（见 [[c-optimization-debugging]]） |

使用这些属性时注意：

- 自定义段必须在链接脚本里有对应规则，否则可能被链接器报错、被 `--gc-sections` 回收，或者放在意料之外的地址。例如 `.ramfunc` 段需要指定 VMA 在 RAM、LMA 在 Flash，并由启动代码拷贝，和 `.data` 类似。
- `__attribute__((used))` 只阻止编译器删除，不一定阻止链接器回收；链接器还需要 `KEEP()` 或 `-u` 保留符号，相关配置见 [[c-build-link-startup]]。
- `__weak` 在中断向量表里用于提供默认 `Default_Handler`，用户在同名函数里覆盖强定义；覆盖失败时程序跑到默认死循环，检查符号表里的 `W`/`T` 标记能定位。
- 链接器脚本定义的符号（如 `_estack`、`_sidata`）在 C 里要声明为 `extern uint32_t _estack;`，通过 `&_estack` 取地址使用，不能当普通变量赋值。

## 七、常见问题速查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 轮询标志位永远不结束 / 只进一次循环 | 寄存器或 ISR 共享变量没有 `volatile` | 加 `volatile`；确认不是原子性问题 |
| 共享计数偶尔少一次 | `volatile` 不保证 `++` 原子 | 临界区、C11 `_Atomic` 或硬件原子指令 |
| 结构体快照字段来自不同时刻 | `volatile` 结构体复制不是原子的 | 关中断复制或使用队列/双缓冲 |
| 改头文件里的变量后报 multiple definition | 头文件里放了变量定义（`-fno-common` 默认开启） | 头文件只放 `extern` 声明，定义放 `.c` |
| 每个包含头文件的文件都多占一份 RAM | 头文件里写了 `static` 数组/变量 | 头文件只放声明或 `static inline` 函数 |
| 常量表占用了 SRAM | 数组没有加 `const`，或工具链没有放到只读段 | 加 `static const`，检查 map 文件段地址 |
| 用了 `const` 做数组长度报错 | C 的 `const` 变量不是整数常量表达式 | 改用 `#define` 或 `enum` |
| 去掉 `const`/`volatile` 后行为改变 | 通过非限定指针访问导致 UB 或优化 | 保持限定符，拷贝到局部变量再处理 |
| `inline` 函数链接时报未定义符号 | C99 单独的 `inline` 不提供外部定义 | 头文件中用 `static inline` |
| 加了 `.ramfunc` 函数没在 RAM 运行 | 链接脚本缺少段映射或启动代码未拷贝 | 同时配置 VMA/LMA、拷贝循环和 map 检查 |

## 参考

- cppreference：存储类说明符、存储期、链接性 — https://en.cppreference.com/w/c/language/storage_class_specifiers 、https://en.cppreference.com/w/c/language/storage_duration 、https://en.cppreference.com/w/c/language/linkage
- cppreference：`volatile`、`const`、`restrict`、`inline`、`_Static_assert` — https://en.cppreference.com/w/c/language/volatile 、https://en.cppreference.com/w/c/language/const 、https://en.cppreference.com/w/c/language/restrict 、https://en.cppreference.com/w/c/language/inline
- GCC 文档：变量属性、函数属性与优化选项 — https://gcc.gnu.org/onlinedocs/gcc/Variable-Attributes.html 、https://gcc.gnu.org/onlinedocs/gcc/Function-Attributes.html
- STMicroelectronics：RM0090 STM32F4 参考手册（系统架构 Figure 1） — https://www.st.com/resource/en/reference_manual/rm0090-stm32f405415-stm32f407417-stm32f427437-and-stm32f429439-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- Arm：AAPCS32 过程调用标准 — https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst
- SEI CERT C Coding Standard（DCL、CON、MSC 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
