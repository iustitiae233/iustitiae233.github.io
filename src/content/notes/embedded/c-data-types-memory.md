---
title: '嵌入式C数据类型与内存布局'
description: ''
pubDate: '2026-12-17 09:00:00'
category: 'embedded'
tags: ['C语言', '数据类型', '内存布局', '字节序', '结构体对齐']
---

## 引言

协议解析、DMA 缓冲、Flash 存储和跨芯片移植时，程序对"类型占多少字节、字段在哪个偏移、多字节值按什么顺序排列"的假设必须成立。日常业务代码可以交给 HAL/RTOS 封装，但一旦数据要离开当前函数或进入硬件，字节和地址就是硬约束。

本文只讲实际开发中会踩到的那部分：定宽类型、整型提升、字节序、结构体对齐和栈/堆的边界。

> **简单说**：写业务逻辑时这些细节大多被库藏起来了；一旦数据要按字节发给别的设备、存进 Flash，或者交给 DMA，就必须知道每个类型占几字节、字段在什么偏移、字节按什么顺序排。

## 一、有明确位宽的地方用定宽类型

C 标准只保证最小宽度：`int` 至少 16 位，`long` 至少 32 位。同一个 `long` 在 Cortex-M 上是 32 位，在 x86-64 主机上是 64 位。寄存器、协议字段、Flash 布局统一用 `<stdint.h>`：

```c
uint8_t  u8;    /* 8 位无符号 */
uint16_t u16;   /* 16 位 */
uint32_t u32;   /* 32 位 */
int32_t  i32;   /* 32 位有符号 */
size_t   len;   /* sizeof 的结果类型，无符号，宽度同地址空间 */
uintptr_t addr; /* 能容纳指针的整数类型 */
```

两个注意点：

- 裸 `char` 的符号性由实现决定（ARM GCC 默认无符号，x86 默认有符号）。比较字节用 `uint8_t`，处理有符号小整数用 `int8_t`。
- 字符字面量 `'A'` 在 C 里是 `int` 类型；做 `switch`/比较没问题，但不要假设 `sizeof('A') == 1`。

## 二、整型提升与有/无符号混算

比 `int` 窄的类型参与运算前会先提升为 `int`，然后按"能容纳两者的类型"转换。常见坑：

```c
uint16_t x = 1;
if (x - 2 > 0) { /* 不执行：x 提升为 int，结果是 -1 */ }

uint32_t y = 1;
if (y - 2 > 0) { /* 执行：无符号按模 2^32 回绕 */ }

if (-1 < sizeof(int)) { /* 不执行：-1 被转成无符号的巨大数 */ }
```

> **简单说**：C 在计算前会先把 `uint8_t`、`uint16_t` 这类小类型升级成 `int` 再算，所以 `uint16_t` 的 `1 - 2` 会得到 `-1`；但两个无符号 32 位数相减不会得到负数，而是绕回一个很大的数。

实用规则：

- 计数器、掩码、地址运算一律用无符号类型；无符号溢出是定义良好的回绕，有符号溢出是未定义行为。
- 长度和下标用 `size_t`，比较前把两边统一到同一类型。
- 打开 `-Wconversion -Wsign-conversion`，让编译器标出隐式截断和符号变化。

`enum` 的底层类型由实现决定，内部状态机用没问题，直接把枚举原始字节发到协议里就要先显式转成定宽整数。

## 三、字节序

Cortex-M 常见配置运行在小端模式；网络协议、部分传感器和外部 Flash 数据可能按大端组织。检查本机字节序不要强转指针，用 `memcpy`：

```c
uint32_t word = 0x0A0B0C0Du;
uint8_t bytes[sizeof word];
memcpy(bytes, &word, sizeof bytes);   /* 小端：0D 0C 0B 0A */
```

![[c-endianness.webp|32 位字 0x0A0B0C0D 的字节存储顺序：左侧小端最低地址存 0D，右侧大端最低地址存 0A]]

*图：0x0A0B0C0D 在小端机中按低地址到高地址存为 `0D 0C 0B 0A`，大端机存为 `0A 0B 0C 0D`。图源：Wikimedia Commons，Aeroid，CC BY-SA 4.0。*

> **简单说**：一个 32 位整数在内存里占 4 个格子，小端把最低有效字节放最前面的格子，大端把最高有效字节放最前面。发送和接收两端必须约定同一种顺序。

跨设备通信时显式按协议规定的字节序读写，不要依赖结构体内存布局：

```c
static inline void put_u32_be(uint8_t *p, uint32_t v)
{
    p[0] = (uint8_t)(v >> 24);
    p[1] = (uint8_t)(v >> 16);
    p[2] = (uint8_t)(v >> 8);
    p[3] = (uint8_t)v;
}

static inline uint32_t get_u32_be(const uint8_t *p)
{
    return ((uint32_t)p[0] << 24) | ((uint32_t)p[1] << 16) |
           ((uint32_t)p[2] << 8)  | (uint32_t)p[3];
}
```

## 四、结构体对齐、填充与 packed

成员偏移必须是其对齐值的整数倍，结构体总大小也必须是最大对齐值的整数倍，编译器会在成员之间和末尾补字节：

```c
struct sensor_frame {
    uint8_t  id;    /* 偏移 0 */
    uint32_t value; /* 偏移 4，前面补 3 字节 */
    uint8_t  flags; /* 偏移 8 */
};                  /* sizeof = 12，末尾补 3 字节 */
```

> **简单说**：CPU 读 4 字节整数时希望它从 4 的倍数地址开始，编译器就会在结构体里插入空白字节来满足这个要求，这就是"填充"。`packed` 是把这些空白删掉，省空间但成员可能落在不对齐的地址上，读起来可能变慢甚至触发异常。

按对齐值从大到小重排成员可以省空间（上面改成 `uint32_t; uint8_t; uint8_t;` 后是 8 字节）。需要和协议或 Flash 布局绑定时，用 `_Static_assert` 锁住：

```c
#include <stddef.h>
_Static_assert(offsetof(struct sensor_frame, value) == 4, "layout changed");
_Static_assert(sizeof(struct sensor_frame) == 12, "layout changed");
```

通信报文要求无填充时可以用 `__attribute__((packed))`，但成员可能落在未对齐地址：Cortex-M0/M0+ 会触发异常，M3/M4/M7 也并非所有访问都支持非对齐。**只把紧凑结构体放在通信/存储边界，并且通过 `memcpy` 到对齐的局部变量或字节读写函数访问**，不要取 packed 成员的地址传给别的函数。

位域（`uint32_t mode : 3;`）的布局、分配方向和符号性由实现决定，协议字段和硬件寄存器都不要用位域，用移位加掩码。

## 五、内存分区与栈/堆

| 区域 | 存放内容 | 位置 |
| --- | --- | --- |
| `.text` | 代码 | Flash |
| `.rodata` | `const` 常量、字符串字面量 | Flash（通常） |
| `.data` | 有非零初值的全局/静态变量 | RAM，初值镜像存 Flash |
| `.bss` | 零初始化/未初始化的全局/静态变量 | RAM |
| 栈 | 局部变量、函数调用帧 | RAM，向低地址增长 |
| 堆 | `malloc` 等动态分配 | RAM |

Cortex-M 芯片的 Flash 和 SRAM 地址范围以具体型号参考手册为准（例如 STM32F4 主 Flash 从 `0x08000000` 开始，SRAM 从 `0x20000000` 开始）。`.data` 的初值拷贝、`.bss` 清零和栈顶设置由启动代码完成，见 [[c-build-link-startup]]。

> **简单说**：带初值的全局变量（`.data`）初值先存在 Flash 里，运行时要在 RAM 里用，所以启动代码会把它搬过去；没写初值的全局变量（`.bss`）启动时统一清零。栈是函数调用临时用的空间，堆是 `malloc` 手动申请的空间。

实际注意：

- 大缓冲区不要放局部变量，放静态区或由调用者传入，否则一次函数调用就可能耗尽栈。
- 现代 MCU/RTOS 并非完全不能用堆，但中断、控制环和长期运行的关键路径优先静态分配或固定内存池，避免碎片和不确定耗时，详见 [[c-pointers-arrays]]。
- 变量放在哪个段、`const` 和 `static` 的作用，见 [[c-keywords-storage]]。

## 六、常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 换芯片或换编译器后寄存器值错位 | 用 `int`/`long` 假设宽度 | 寄存器与协议用 `uint32_t` 等定宽类型 |
| `if (len < 0)` 永远为假 | `len` 是无符号 `size_t` | 检查减法下溢，或改用有符号中间变量 |
| 结构体发给上位机字段错位 | 填充、对齐或字节序不同 | 显式序列化，或 `packed` + 字节访问 |
| 访问紧凑结构体成员崩溃 | 未对齐访问 | `memcpy` 到对齐局部变量再读 |
| 栈溢出导致 HardFault 或变量被踩 | 局部大数组、深递归、中断叠加 | 大缓冲静态化，`-fstack-usage` 估算最坏路径 |
| 大数组莫名占用 RAM | 没加 `const`，或没有放到只读段 | 加 `static const`，看 map 文件确认 |

## 参考

- cppreference：C 类型与整型转换 — https://en.cppreference.com/w/c/language/types 、https://en.cppreference.com/w/c/language/operator_arithmetic
- cppreference：结构体与对象对齐 — https://en.cppreference.com/w/c/language/struct 、https://en.cppreference.com/w/c/language/object
- Arm：AAPCS32 过程调用标准（基本类型大小与栈对齐） — https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst
- SEI CERT C Coding Standard（INT 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
