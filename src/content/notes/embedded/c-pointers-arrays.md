---
title: '嵌入式C指针、数组与内存操作'
description: ''
pubDate: '2026-12-17 10:00:00'
category: 'embedded'
tags: ['C语言', '指针', '数组', '内存操作', '缓冲区']
---

## 引言

指针和数组是嵌入式里最常写错的两样东西：协议解析要按偏移取字段，串口/SPI 收发要传缓冲区，DMA 要交出连续内存地址，采样数据要按块处理。现代 HAL/RTOS 能省掉大量底层代码，但缓冲区长度、越界和生命周期仍然由调用者负责。

本文聚焦实际会出问题的部分：数组退化和长度传递、内存函数的安全用法、指针强转的对齐问题、栈和堆的使用边界。

## 一、数组退化与长度传递

数组名在大多数表达式里会转换成指向首元素的指针，`sizeof(arr)` 和 `&arr` 是例外：

```c
uint8_t buf[32];

size_t n = sizeof buf;          /* 32 */
void fill(uint8_t *p, size_t len);
fill(buf, sizeof buf);          /* 数组长度必须显式传进去 */
```

函数参数里的 `uint8_t buf[32]` 实际类型是 `uint8_t *`，在函数内部 `sizeof(buf)` 得到的是指针大小。接口设计遵循一条规则：**长度不随指针自动传递**，要么额外传 `len`，要么用带长度的数组指针 `uint8_t (*p)[32]`。

> **简单说**：数组传给函数时，只把首元素地址传过去，长度信息丢了；所以函数里的 `sizeof` 拿到的是指针大小（4 或 8），不是数组长度。

指针算术只在同一个数组对象内有定义；越界解引用是未定义行为。倒序循环用 `size_t` 时注意下溢：

```c
/* 错误：i 减到 0 后再减会回绕成最大值 */
for (size_t i = len - 1; i >= 0; --i) { }

/* 正确 */
for (size_t i = len; i > 0; --i) {
    use(buf[i - 1]);
}
```

## 二、指针与数组的实际内存关系

数组是一段连续内存，`buf[i]` 等价于 `*(buf + i)`，指针 `++` 前进 `sizeof(*p)` 字节：

> **简单说**：`p + 1` 不是地址加 1 字节，而是跳到下一个元素；`uint32_t *` 的 `p + 1` 前进 4 字节。

![[c-pointer-concept.webp|指针变量保存另一个对象的地址：变量 a 的存储单元里放的是地址 1008，箭头指向该地址处的数据内容]]

*图：指针变量本身也是内存里的一个对象，存的是目标对象的地址。图源：Wikimedia Commons，Sven，CC BY-SA 3.0。*

二维数组 `uint8_t m[2][3]` 在内存中是连续的 6 字节，按行排列：

| 偏移 | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| 元素 | `m[0][0]` | `m[0][1]` | `m[0][2]` | `m[1][0]` | `m[1][1]` | `m[1][2]` |

需要整块拷贝或交给 DMA 的数据，优先用一维数组加索引函数：

```c
#define ROWS 4u
#define COLS 8u
static uint16_t samples[ROWS * COLS];

static inline uint16_t *sample_at(size_t row, size_t col)
{
    return &samples[row * COLS + col];
}
```

这样内存连续、长度统一，不用处理"指针的数组"的多层间接，也没有动态分配每行的释放问题。

`const` 的位置要分清：`const uint8_t *p` 不能通过 p 改目标值；`uint8_t *const p` 指针本身不能改指向。接口接收只读数据时加 `const`，具体见 [[c-keywords-storage]]。

## 三、字符串与内存函数

C 字符串以 `'\0'` 结尾。`char *s = "abc"; s[0] = 'A';` 是未定义行为，字符串字面量应声明为 `const char *`。嵌入式工程常用的内存函数：

| 函数 | 用途 | 注意 |
| --- | --- | --- |
| `memcpy(dst, src, n)` | 复制 n 字节 | 源和目标重叠是未定义行为 |
| `memmove(dst, src, n)` | 允许重叠的复制 | 移动同一缓冲区内数据时用 |
| `memset(dst, c, n)` | 按字节填充 | 只适合字节填充，不要用来初始化浮点或指针结构体 |
| `memcmp(a, b, n)` | 按字节比较 | 返回值只保证符号，不要写 `== 1` |
| `strlen` / `strcpy` / `strcat` | 字符串操作 | 没有长度检查，MCU 上容易写穿缓冲区 |
| `snprintf` | 带容量的格式化 | 检查返回值和是否截断 |

> **简单说**：`memcpy` 是照搬字节，如果源和目标区域重叠，搬着搬着会把还没搬的数据覆盖掉；`memmove` 会先判断方向，所以重叠也能用。

```c
char line[64];
int n = snprintf(line, sizeof line, "id=%u value=%d", id, value);
if (n < 0 || (size_t)n >= sizeof line) {
    /* 格式化失败或输出被截断 */
}
```

越界最常见的三个来源：长度差一（忘了结尾 `'\0'` 或元素字节数）、外部输入的下标未检查、无符号减法下溢（`len - 1` 在 `len == 0` 时变成很大值）。写之前检查边界，长度用 `size_t`。

![[c-buffer-overflow.webp|字符串 excessive 超过缓冲区容量 A，覆盖了紧邻的变量 B 的内容]]

*图：向缓冲区写入超长字符串后覆盖相邻变量。图源：Wikimedia Commons，CC BY-SA 2.0。*

局部数组不会自动初始化，`uint8_t buf[16];` 的内容不确定；需要零初值写 `= {0}` 或 `memset`。

## 四、强制转换、对齐与别名

把字节缓冲区强转成整数指针再访问：

```c
uint32_t v = *(uint32_t *)buf;   /* 不推荐 */
```

同时存在三个风险：地址可能未对齐（Cortex-M0/M0+ 直接异常，M3/M4/M7 也并非所有访问都支持）；编译器按严格别名规则可能重排访问；字节序还可能和协议相反。用 `memcpy` 到对齐的局部变量，再按协议字节序转换：

```c
uint32_t read_u32_le(const uint8_t *p)
{
    uint32_t v;
    memcpy(&v, p, sizeof v);   /* 编译器通常会优化成一条加载指令 */
    return v;
}
```

`memcpy` 到变量后仍要处理主机字节序，跨设备协议用 [[c-data-types-memory]] 里的显式字节组装函数。`restrict` 只在能保证两个指针不重叠时使用，`memcpy` 重叠请改用 `memmove`。

> **简单说**：把 `uint8_t` 缓冲区硬当成 `uint32_t` 读，相当于要求 CPU 从不一定对齐的地址一次读 4 字节；`memcpy` 是先按字节复制到一个对齐的整数变量里，编译器通常会优化成一条加载指令。

## 五、动态内存与栈

ESP-IDF、FreeRTOS 等现代环境提供了可用的堆，应用层用 `malloc` 或 `pvPortMalloc` 很常见。嵌入式里需要限制的是使用场景：

- **中断、控制环、实时关键路径**：不要分配/释放，耗时不确定，且多数堆实现不可在 ISR 中重入。
- **长期运行且反复分配不同大小的块**：会产生碎片；固定大小对象用内存池或静态数组。
- **分配后必须检查 `NULL`**：失败路径要有降级或复位策略，不能直接解引用。
- 如果用了堆，`_sbrk` 或堆配置必须有足够空间，并和栈保持距离。

栈溢出比堆更容易被忽略。大数组不要放局部变量，避免递归，中断和回调会叠加栈帧：

```c
void handler(void)
{
    uint8_t frame[2048];      /* 一次调用吃掉 2KB 栈，在 8KB 栈的 MCU 上很危险 */
    recv(frame, sizeof frame);
}

static uint8_t s_frame[2048]; /* 改成静态缓冲区或由调用者提供 */
```

> **简单说**：栈是函数调用用的临时空间，函数返回就回收；堆是手动申请释放的空间。MCU 的栈通常只有几 KB，大数组放局部变量很容易把栈撑爆。

用 `-fstack-usage` 查看每个函数的栈占用，运行时可以在栈底填魔数定期检查水位。中断与主循环的数据交接用环形缓冲区，见 [[c-interrupts-concurrency]]。

## 六、常见问题

| 现象 | 根因 | 修正 |
| --- | --- | --- |
| 函数里 `sizeof(buf)` 变成 4 | 数组参数退化成指针 | 传长度参数或用 `T (*)[N]` |
| 倒序循环崩溃 | 无符号下标下溢 | 用 `i > 0` 加 `p[i-1]` |
| `memcpy` 后数据偶尔错 | 源和目标重叠 | 改用 `memmove` |
| 协议缓冲区读出的整数不对 | 指针强转 + 对齐/字节序问题 | `memcpy` + 显式字节重组 |
| 偶发 HardFault 在函数返回处 | 栈溢出或返回地址被越界写坏 | 缩小栈上缓冲，检查写边界 |
| `strcpy` 后相邻变量被改 | 源字符串超长且未检查长度 | 用带容量的接口并检查返回值 |
| 长时间运行后分配失败 | 堆碎片 | 固定大小对象改用静态分配或内存池 |

## 参考

- cppreference：指针、数组、对象与未定义行为 — https://en.cppreference.com/w/c/language/pointer 、https://en.cppreference.com/w/c/language/array 、https://en.cppreference.com/w/c/language/object
- cppreference：`memcpy`、`memmove`、`memset` — https://en.cppreference.com/w/c/string/byte/memcpy 、https://en.cppreference.com/w/c/string/byte/memmove
- SEI CERT C Coding Standard（ARR、STR、MEM 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
- FreeRTOS 内存管理文档 — https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/09-Memory-management/01-Memory-management
