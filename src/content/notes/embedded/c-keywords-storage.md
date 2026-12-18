---
title: '嵌入式C关键字与存储类'
description: ''
pubDate: '2026-12-17 12:00:00'
category: 'embedded'
tags: ['C语言', 'volatile', 'const', 'static', '存储类']
---

## 引言

`static`、`extern`、`volatile`、`const` 这几个关键字在嵌入式代码里出现频率极高，但常见说法往往只说对了一半：`volatile` 不等于线程安全，`const` 不保证一定在 Flash，`static` 局部变量只在首次进入前初始化一次，`extern` 只是声明不分配存储。

本文按实际开发中会用到的程度整理：变量放在哪里、`volatile` 的边界、`static`/`extern` 的模块化用法，以及少量现代工具链里常用的属性。

> **简单说**：`static` 管"活多久、谁能看见"；`volatile` 管"每次都必须真的去内存读写"；`const` 管"通过这个名字不许改"；`extern` 只是告诉编译器"这个东西在别的文件里定义了"。

## 一、作用域、链接性与存储期

| 属性 | 含义 |
| --- | --- |
| 作用域 | 名字在源码的哪些位置可见（块作用域、文件作用域） |
| 链接性 | 多个 `.c` 文件能否引用同一个名字（外部链接、内部链接、无链接） |
| 存储期 | 对象何时创建销毁（自动、静态、动态分配） |

常用组合：

| 写法 | 含义 |
| --- | --- |
| 文件顶层 `static int x;` | 仅当前 `.c` 可见（内部链接），静态存储期 |
| 文件顶层 `int x;` | 外部链接，其他 `.c` 用 `extern int x;` 引用 |
| 函数内 `static int x;` | 仅本函数可见，但整个程序生命周期存在，只初始化一次 |
| 函数内 `int x;` | 自动存储期，每次进入重新创建，不自动清零 |
| `extern int x;` | 声明别处定义的对象，不分配空间 |

`auto`、`register` 这类说明符现代编译器会自动处理，不必手写；`_Thread_local` 在裸机或多数 FreeRTOS 配置下并不等同于"任务局部变量"，需要项目专门支持。

## 二、变量放在哪里

![[c-program-memory-layout.webp|程序内存布局：高地址为栈（向下增长），低地址为可执行代码段 .text，向上依次是已初始化数据段 .data、未初始化数据段 .bss，以及向上增长的堆]]

*图：典型的程序内存布局：栈向低地址增长，堆向高地址增长，中间是 `.bss`、`.data`、`.text`。在 MCU 上 `.data` 的初值镜像保存在 Flash 中，启动时拷贝到 RAM。图源：Wikimedia Commons，Giovanni Alfredo Garciliano Díaz / Dougct，CC BY-SA 3.0。*

| 段 | 内容 | 位置 |
| --- | --- | --- |
| `.text` | 代码 | Flash |
| `.rodata` | 字符串字面量、`static const` 常量表 | Flash（通常） |
| `.data` | 有非零初值的全局/静态变量 | RAM，初值镜像存 Flash |
| `.bss` | 零初始化/未初始化的全局/静态变量 | RAM |
| 栈 | 局部变量、调用帧、中断栈帧 | RAM |
| 堆 | `malloc` 等动态分配 | RAM |

启动代码如何把 `.data` 从 Flash 拷贝到 RAM、把 `.bss` 清零，见 [[c-build-link-startup]]。

> **简单说**：`.data` 是"写了初值的全局变量"，初值存在 Flash 里，启动时搬进 RAM；`.bss` 是"没写初值的全局变量"，启动时统一清零；大常量表加 `const` 放 Flash，才不占 RAM。

实际开发中：

- 查找表、字体、波形等大常量声明为 `static const`，确认在 `.rodata`（看 map 文件或符号地址），不要复制进 RAM。
- 大缓冲区放静态区或由调用者提供，不要放在栈上，见 [[c-pointers-arrays]]。
- C 里文件作用域的 `const int N = 8;` 默认是外部链接，且**不是整数常量表达式**，不能用于数组长度或 `case`；这类常量用 `#define` 或 `enum`。需要文件私有时写 `static const`。

## 三、volatile：保证什么，不保证什么

`volatile` 告诉编译器：对这个对象的每次读写都是可观察副作用，不能省略、合并或长期缓存在寄存器里。典型用法有两种：

**1. 内存映射寄存器**（外设状态会被硬件改变）：

```c
#define UART1_SR (*(volatile uint32_t *)0x40011000UL)

while ((UART1_SR & UART_SR_RXNE) == 0u) {
    /* 每次循环都必须重新读寄存器 */
}
```

**2. 中断与主循环共享的变量**：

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
    while (!g_rx_done) { }
    process_rx();
}
```

`volatile` 不保证：

- **原子性**：`volatile uint32_t g_ticks;` 上的 `g_ticks++` 是读-加-写三步，中断和主循环都写时会丢更新。
- **多字节一致性**：`volatile` 结构体复制可能读到"一半新一半旧"。
- **内存序/互斥**：它不替代临界区、C11 原子类型或 RTOS 的同步原语。

因此不要给所有变量都加 `volatile`（会阻止优化、掩盖真正的并发问题），只给寄存器、ISR 共享变量和确实需要每次访问硬件/DMA 的对象加。去掉 `volatile` 强转访问、对 `volatile` 对象用 `memcpy` 拷贝，都会破坏这些保证。中断并发和原子操作见 [[c-interrupts-concurrency]]。

> **简单说**：`volatile` 只保证"每次都读/写内存"，不保证"读和写之间不被打断"。比如 `g_ticks++` 要读、加、写三步，`volatile` 挡不住中断在中间插一脚；要保证整步完成，得用临界区或原子操作。

## 四、static 与 extern 的模块化用法

头文件只放声明，定义放一个 `.c` 文件：

```c
/* uart_driver.h */
#ifndef UART_DRIVER_H
#define UART_DRIVER_H

extern uint8_t g_uart_status;   /* 声明，不分配存储 */
void uart_init(void);

#endif
```

```c
/* uart_driver.c */
#include "uart_driver.h"

uint8_t g_uart_status;          /* 唯一一份定义，默认零初始化，放 .bss */
static uint8_t s_rx_buf[128];   /* 仅本文件可见，放 .bss */

static void uart_reset_state(void)
{
    s_rx_buf[0] = 0;
}

void uart_init(void)
{
    uart_reset_state();
}
```

常见错误：

- 在头文件里写变量定义（没有 `extern`），每个包含它的 `.c` 都定义一次，链接时报 `multiple definition`。现代 GCC 默认 `-fno-common`，会直接报错。
- 在头文件里写 `static uint8_t buf[128];`，每个包含它的编译单元各生成一份副本，RAM 悄悄变大；头文件里的工具函数用 `static inline`。
- 函数内的 `static` 局部变量不是可重入的：如果函数既被主循环调用又被中断调用，状态会互相干扰；要么加保护，要么把状态改为上下文参数（见 [[c-interrupts-concurrency]]）。

> **简单说**：`static` 局部变量像函数自带的一个小抽屉，第一次调用前准备好，以后每次调用都用同一个抽屉；所以两个执行流同时用它就会互相踩。

## 五、const、restrict、inline 与 _Static_assert

- **`const`**：表示通过这个名字不能修改对象，是接口契约。`void send(const uint8_t *data, size_t len);` 让调用者知道数据不会被改。`const` 变量不保证一定在 Flash（局部 `const` 通常仍在栈/寄存器），大常量表要声明为 `static const` 并检查 map。
- **`restrict`**：只用于指针，承诺同一对象不会通过其它指针被修改。`memcpy` 就带这个语义，重叠拷贝必须用 `memmove`。没有把握时不要加。
- **`inline`**：内联只是提示。头文件里的工具函数写 `static inline`，避免 C99 单独 `inline` 的链接规则问题；是否展开由优化器决定。
- **`_Static_assert`**：编译期检查常量和类型大小，不产生运行时代码：

```c
#include <stdint.h>
_Static_assert(sizeof(uint32_t) == 4, "uint32_t must be 4 bytes");
```

> **简单说**：`const` 是"只读承诺"，`restrict` 是"这两个指针保证不重叠"的承诺，`static inline` 是"只在当前文件里内联的小函数"。

## 六、现代工具链常用属性

裸机或需要精细控制时，GCC/Clang/ARM 工具链常用以下扩展（ESP-IDF、STM32 等 SDK 都提供对应宏）：

| 属性 | 作用 | 场景 |
| --- | --- | --- |
| `__attribute__((section(".ramfunc")))` | 把函数放到指定段 | 擦写 Flash 期间在 RAM 运行，如 [[mcu-bootloader-iap]] |
| `__attribute__((aligned(32)))` | 指定对齐 | DMA 缓冲按 cache line 对齐 |
| `__attribute__((weak))` | 弱符号，可被同名强符号覆盖 | 默认中断处理函数 |
| `__attribute__((used))` | 防止编译器删除 | 中断向量表、初始化表 |
| `__attribute__((noreturn))` | 函数不返回 | 错误停机函数 |

自定义段必须在链接脚本里有对应规则，否则可能被链接器报错或 `--gc-sections` 回收，相关配置见 [[c-build-link-startup]]。

## 七、常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 轮询标志永远不结束 | 共享变量/寄存器没有 `volatile` | 加 `volatile`；同时确认原子性 |
| 共享计数偶尔少一次 | `volatile` 不保证 `++` 原子 | 临界区或 C11 `_Atomic` |
| 头文件里变量导致 multiple definition | 头文件放了定义 | 头文件只放 `extern` 声明 |
| 每个包含头文件的文件都多占 RAM | 头文件里写了 `static` 数组 | 声明放头文件，定义放 `.c` |
| 常量表占用 SRAM | 没加 `const` 或没放到只读段 | `static const`，看 map 确认 |
| 用 `const` 做数组长度报错 | C 的 `const` 不是整数常量表达式 | 改用 `#define` 或 `enum` |
| 改 `volatile`/`const` 后行为异常 | 强转去掉限定符导致未定义行为 | 保留限定符，先拷贝到局部变量 |

## 参考

- cppreference：存储类、存储期、链接性、`volatile`、`const` — https://en.cppreference.com/w/c/language/storage_class_specifiers 、https://en.cppreference.com/w/c/language/storage_duration 、https://en.cppreference.com/w/c/language/volatile 、https://en.cppreference.com/w/c/language/const
- GCC 文档：变量与函数属性 — https://gcc.gnu.org/onlinedocs/gcc/Variable-Attributes.html 、https://gcc.gnu.org/onlinedocs/gcc/Function-Attributes.html
- SEI CERT C Coding Standard（DCL、CON、MSC 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
