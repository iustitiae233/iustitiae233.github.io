---
title: '嵌入式C指针、数组与内存操作'
description: ''
pubDate: '2026-12-17 10:00:00'
category: 'embedded'
tags: ['C语言', '指针', '数组', '内存操作', '缓冲区']
---

## 引言

单片机上所有外设操作最终都落到地址上：读写一个 `volatile uint32_t *` 指向的寄存器、把缓冲区地址交给 DMA、从 Flash 常量表里取波形数据。指针是把这些地址带进 C 语言的机制，数组则是这些地址背后连续内存的抽象。

桌面程序里指针越界可能只是崩溃退出，MCU 里越界会改写相邻变量、踩坏栈上的返回地址、把 DMA 描述符写乱，现象可能在几小时后才出现。这类问题通常源于对数组退化、指针算术边界、对象表示和内存生命周期缺少明确规则。

## 一、指针的类型与声明

指针保存一个地址，同时带着被指对象的类型。`uint8_t *p` 表示 p 指向一个字节，`++p` 前进 1 字节；`uint32_t *q` 的 `++q` 前进 4 字节。指针算术的单位是 `sizeof(*p)`，不是 1 字节。

```c
uint8_t  *p8;   /* 声明一个指向 uint8_t 的指针，名字是 p8 */
uint8_t *p8b, x; /* p8b 是指针，x 是 uint8_t。* 只修饰紧跟它的声明符 */
```

指针的 `const` 修饰位置需要分清：

| 写法 | 含义 |
| --- | --- |
| `const uint8_t *p` | 不能通过 p 改目标值，p 本身可以改指向 |
| `uint8_t *const p` | p 本身不能改指向，目标值可以改 |
| `const uint8_t *const p` | 两者都不能改 |
| `volatile uint32_t *p` | 目标寄存器每次访问都必须真实读写，见 [[c-keywords-storage]] |
| `uint8_t * volatile p` | 指针变量本身可能被异步修改（如 ISR），每次取指针值都要重新读 |

> 工程里的常见做法：把只读字符串和查找表声明为 `const`，把局部变量指针尽量指向 `const`，只有接收端需要写入时才去掉 `const`。编译器能因此把常量放进 Flash，也能在误写常量时直接报错。

指针的实测和声明可以写成：

![[c-pointer-concept.webp|指针变量保存另一个对象的地址：变量 a 的存储单元里放的是地址 1008，箭头指向该地址处的数据内容]]

*图：指针变量本身也是内存里的一个对象，它存的是目标对象的地址。图源：Wikimedia Commons，Sven，CC BY-SA 3.0。*

## 二、数组退化与传参

数组名在大多数表达式里会转换成指向首元素的指针，这叫**数组退化**。`sizeof(arr)` 和 `&arr` 是例外，它们保留整个数组的类型。

```c
uint8_t buf[32];

void fill(uint8_t *p, size_t len);
fill(buf, sizeof buf);          /* 正确：把长度一起传进去 */

size_t n = sizeof buf;          /* 32，buf 是完整的数组 */
```

函数参数里的数组声明等价于指针：

```c
void bad_fill(uint8_t buf[32])  /* 这里 buf 实际是 uint8_t *，sizeof(buf) == 指针大小 */
{
    /* sizeof(buf) 得到 4 或 8，不是 32 */
}
```

因此接口设计要遵守一条规则：**数组长度不随指针传递**，要么额外传 `len`，要么用带有数组长度的指针类型 `uint8_t (*p)[32]`。在函数内部用 `sizeof` 计算参数数组长度是典型错误。

函数参数里的多维数组需要写出除第一维外的所有维度：

```c
void process_rows(uint8_t rows[][3], size_t count);  /* 等价于 uint8_t (*rows)[3] */
```

### 指针运算的合法边界

C 标准只保证在同一个数组对象（或数组元素的对象）内部的指针算术有意义：

- 指针可以与整数加减，结果指向同一数组的某个元素，或指向末尾后一个位置（one-past-the-end）。超出这个范围的行为是未定义的。
- 两个指向同一数组的指针可以相减，结果是 `ptrdiff_t` 类型的元素距离；指向不同对象的指针相减是未定义行为。
- 指向不同对象的指针用 `<`、`>` 比较没有定义，只有 `==` 和 `!=` 可以判断是否指向同一地址。
- 对 `NULL` 解引用、对已释放对象解引用、对越界指针解引用都是未定义行为；越界指针参与运算时算出的地址本身也可能无效。

```c
static int sum_array(const uint8_t *p, size_t len)
{
    int sum = 0;
    for (size_t i = 0; i < len; ++i) {
        sum += p[i];               /* p[i] 等价于 *(p + i) */
    }
    return sum;
}
```

循环变量用 `size_t` 与长度类型一致，避免有符号和无符号混比。若确实需要从后往前扫描，写成 `for (size_t i = len; i > 0; --i) { p[i - 1] ... }`，不要在 `i--` 后判断 `i >= 0`，无符号变量减到 0 再减会回绕成最大值。

## 三、一维数组与多维数组的内存布局

数组是连续分配的一组同类型元素。`uint8_t data[4]` 的 `data[i]` 与 `*(data + i)` 完全等价，地址依次递增 1 字节。

二维数组 `uint8_t m[2][3]` 是"2 个元素，每个元素是含 3 个 `uint8_t` 的数组"，内存中按行连续存放，共 6 字节，行优先顺序：

| 偏移 | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| 元素 | `m[0][0]` | `m[0][1]` | `m[0][2]` | `m[1][0]` | `m[1][1]` | `m[1][2]` |

![[c-array-2d-storage.webp|二维数组的存储：外层数组的每个元素指向一行，三行分别为 1–3、4–6、7–9]]

*图："数组的数组"结构：外层数组的每个元素指向一行，三行分别为 1–3、4–6、7–9。C 的内置二维数组 `m[R][C]` 会把各行紧挨着连续存放；图中单独画出的指向关系对应"指针的数组"写法。图源：Wikimedia Commons，Dcoetzee，公有领域。*

二维数组作为参数时，第一维会退化，所以行宽必须写在类型里：

```c
static uint8_t get_cell(uint8_t (*m)[3], size_t row, size_t col)
{
    return m[row][col];            /* 等价于 *(*(m + row) + col) */
}
```

这与"指针的数组"不同，两个声明的类型不要混淆：

```c
uint8_t *ptrs[3];      /* 3 个指针，各指向别处；sizeof = 3 * 指针大小 */
uint8_t (*pa)[3];      /* 1 个指针，指向含 3 个元素的数组；sizeof = 指针大小 */
```

`ptrs[3]` 常用来存三块彼此独立的缓冲区地址（例如 3 个串口的接收缓冲），行与行可以不在连续内存里。而 `m[2][3]` 的数据本身连续，适合直接交给 DMA 或整体 `memcpy`。

### 连续缓冲区优先

如果数据既要按行列访问又要整块拷贝，优先用一维数组加索引函数：

```c
#define SENSOR_ROWS 4u
#define SENSOR_COLS 8u
static uint16_t samples[SENSOR_ROWS * SENSOR_COLS];

static inline uint16_t *sample_at(size_t row, size_t col)
{
    return &samples[row * SENSOR_COLS + col];
}
```

这样内存布局、长度和 DMA 传输长度都是同一块连续区域，不需要处理指针数组的多层间接。索引计算乘法和范围检查集中在一个函数里，后续改尺寸也只需要改宏。相反，动态分配每行的"锯齿数组"对 MCU 不友好：布局分散、释放容易遗漏、无法整块交给 DMA。

结构体数组也要注意每个元素之间可能夹着填充字节，具体规则见 [[c-data-types-memory]]。

## 四、字符串、缓冲区与内存函数

C 字符串是以 `'\0'` 结尾的 `char` 序列。`char s[] = "abc"` 是 4 字节数组（包含结尾零），`const char *s = "abc"` 是常量区里 4 字节的字符串字面量，后者不能写：

```c
char *s = "abc";
s[0] = 'A';                 /* 未定义行为：字面量可能位于只读段 */
const char *s = "abc";      /* 正确：只读 */
```

### 标准内存函数的规则

| 函数 | 行为 | 注意 |
| --- | --- | --- |
| `memcpy(dst, src, n)` | 复制 n 字节 | `src` 和 `dst` 重叠是未定义行为 |
| `memmove(dst, src, n)` | 复制 n 字节，允许重叠 | 环形缓冲移动数据时用它 |
| `memset(dst, c, n)` | 每个字节写入 `(unsigned char)c` | 只适合按字节填 0 或统一字节；填 `0xFF` 得到全 0xFF |
| `memcmp(a, b, n)` | 按字节比较 | 返回值不一定是 -1/0/1，只保证符号 |
| `strlen(s)` | 到 `'\0'` 的长度 | 缓冲区没有 `'\0'` 会越界扫描 |
| `strcpy` / `strcat` / `sprintf` | 不检查目标容量 | MCU 上容易写穿缓冲区；C11 已移除 `gets` |

`memcpy` 传入 `NULL` 指针即使长度为 0 在历史上也属于未定义行为，调用前要检查指针。对结构体清零可以写 `memset(&s, 0, sizeof s)`；但对指针结构体清零前要确认里面的指针不会在后面被误用。把 `memset` 当成通用初始化函数也不行：

```c
float f = 1.0f;
memset(&f, 0, sizeof f);   /* 不要这样初始化浮点：C 不保证全零位模式就是 0.0f，直接赋值 */
```

安全地拼接字符串可以用 `snprintf` 并检查返回值：

```c
char line[64];
int n = snprintf(line, sizeof line, "id=%u value=%d", id, value);
if (n < 0 || (size_t)n >= sizeof line) {
    /* 输出被截断或格式化失败 */
}
```

嵌入式工程通常再封装一层带长度参数的发送/拷贝接口，所有目标容量都在参数里显式出现，外部输入在进入协议解析前先做长度检查。格式化函数的返回值和输出长度也要一并校验。

![[c-buffer-overflow.webp|字符串"excessive"超过缓冲区容量 A，覆盖了紧邻的变量 B 的内容，把 'e' 写进了 B 的存储区]]

*图：经典缓冲区越界：向 `char bufferA[...]` 写入过长的字符串后，相邻的 `bufferB` 被覆盖。图源：Wikimedia Commons，CC BY-SA 2.0。*

### 越界与未初始化

三种最常见的越界来源：

1. 长度差一：`len` 表示元素数，分配却只给了 `len` 字节，或者结尾 `'\0'` 没算进去。
2. 未检查下标：`buf[i] = val` 之前没有 `i < sizeof buf` 判断，尤其是下标来自外部协议或传感器。
3. 无符号减法下溢：`len - 1` 在 `len == 0` 时变成很大的无符号数，随后被用来计算拷贝长度。

把边界检查放在写之前，使用 `size_t` 长度参数，避免对输入长度做减法。未初始化的局部数组（`uint8_t buf[16];`）内容是不确定的，局部变量不会自动清零；需要初值就写 `= {0}`，或者用 `memset` 显式清零。

## 五、类型双关、严格别名与对齐

通过 `(uint32_t *)buf` 把 `uint8_t` 缓冲区当成 32 位整数访问，同时有三个问题：

- **对齐**：`uint32_t *` 指向的地址必须是 4 的倍数。Cortex-M0/M0+ 对非对齐访问直接产生异常，M3/M4 虽然支持部分非对齐访问，非对齐指针仍不是可移植写法。
- **严格别名**：C 标准允许编译器假设不同类型指针指向的内存不会重叠，通过 `uint32_t *` 写、通过 `uint8_t *` 读，编译器可能重排访问顺序或复用旧值。例外是 `char`、`signed char`、`unsigned char` 可以查看任何对象的字节表示。
- **字节序**：直接读整数得到的字节顺序和线上协议可能相反，见 [[c-data-types-memory]]。

标准允许的"对象表示"访问方式是 `memcpy` 或 `unsigned char` 指针：

```c
uint32_t read_u32_le(const uint8_t *p)
{
    uint32_t v;
    memcpy(&v, p, sizeof v);   /* 用 memcpy 避开对齐和别名问题 */
    return v;
}
```

`memcpy` 到对齐的局部变量后，编译器通常会优化成一条加载指令（目标允许非对齐时除外），但要接受主机字节序，跨协议时仍需要上一节的字节重组函数。反过来，把一个对齐的 `uint32_t` 写进字节缓冲区也用 `memcpy`。

`restrict` 可以用来告诉编译器两个指针不会指向同一对象，例如自己写的拷贝函数：

```c
void copy_bytes(uint8_t *restrict dst, const uint8_t *restrict src, size_t n);
```

这是优化提示，不是运行时检查：调用者传了重叠指针就是未定义行为。除非能证明不重叠，否则不要加。`volatile`、`const`、`restrict` 的细节在 [[c-keywords-storage]]。

## 六、动态内存为何在 MCU 上少用

`malloc` / `free` 在 PC 上很常见，在资源受限的嵌入式工程里通常被限制或禁止：

| 问题 | 表现 |
| --- | --- |
| 碎片 | 反复分配不同大小的块后，总空闲空间够但拼不出连续大块 |
| 时间不确定 | 分配耗时随堆状态变化，不适合控制环和中断 |
| 失败处理 | 返回值可能为 `NULL`，失败时系统没有降级路径 |
| 链接与配置 | `malloc` 依赖 `_sbrk` 和堆区配置，堆太小或与栈相撞都会变成 HardFault |
| 规范限制 | MISRA C 限制动态分配，很多安全相关项目直接禁用 |

可替代的方案按场景选择：

- **静态分配**：对象数量固定时用全局/静态数组或结构体，链接期就能确定 RAM 占用。
- **固定大小内存池**：初始化时把一块静态内存切成等宽块，用空闲链表管理。分配释放都是 O(1)，也没有碎片。
- **环形缓冲区**：中断和主循环之间传递固定格式事件，见 [[c-interrupts-concurrency]]。
- **重置式分配器**：一个周期内分配多次，周期结束整块重置（bump allocator），适合解析一帧报文这种生命周期一致的数据。
- **栈分配**：小对象和固定尺寸临时缓冲可以用局部变量；大缓冲区不要放栈上。

如果确实要用标准堆，至少保证：只在初始化阶段分配、检查返回值、长期存活不做大量 `free`、给堆区和栈预留足够空间并用链接脚本或运行时水位监测验证。

## 七、栈与递归的边界

局部变量和函数调用帧都在栈上，Cortex-M 的栈从高地址向低地址增长，异常入口要求 8 字节对齐。栈大小由链接脚本和启动文件决定，溢出不会由编译器提醒，常见症状是调用链深处突然 HardFault，或者某个全局变量值被莫名改写。

```c
void bad_handler(void)
{
    uint8_t frame[2048];      /* 一次调用就吃掉 2KB 栈 —— 在 8KB 栈的 MCU 上很危险 */
    uint8_t rx[256];
    recv(rx, sizeof rx);
}

static uint8_t s_frame[2048]; /* 改成静态缓冲区，或调用者提供缓冲区 */
```

减少栈占用的办法：

- 大数组和长字符串缓冲区改为静态或由调用者传入，函数只保留指针。
- 避免递归，尤其避免由协议或回调触发的递归；用显式状态机或迭代代替（[[mcu-state-machine]]）。
- 回调链也要计入栈：中断里调用库回调、回调里再调格式化函数，栈底会叠加好几层。
- 用 `-fstack-usage` 生成每个函数的栈用量，估算最坏路径；运行时可用栈填充魔数定期检查水位。

## 八、常见错误速查

| 现象 | 根因 | 修正 |
| --- | --- | --- |
| 函数里 `sizeof(buf)` 变成 4 | 数组参数退化成指针 | 传长度参数或使用 `T (*)[N]` |
| 循环从后往前遍历大数组崩溃 | 无符号下标下溢 | 用 `i > 0` 加 `p[i-1]` 访问 |
| `memcpy` 后数据偶尔错 | 源和目标重叠 | 改用 `memmove` |
| 协议缓冲区读出的整数不对 | 直接指针强转 + 对齐/字节序问题 | `memcpy` + 显式字节重组 |
| DMA 收到的数据 CPU 看不到 | 缓冲区未声明为 `volatile` 或缺少内存屏障 | 见 [[c-interrupts-concurrency]] 与 [[mcu-dma]] |
| 偶发 HardFault 在函数返回处 | 栈溢出或返回地址被越界写坏 | 缩小栈上缓冲，检查写边界，启用栈水位检测 |
| `strcpy` 后相邻变量被改 | 源字符串超长且未检查长度 | 用带容量的接口并检查返回值 |
| `free` 后又被中断访问 | 生命周期竞争 | 静态池所有权明确，或用临界区保护 |

## 参考

- cppreference：指针、数组、对象与未定义行为 — https://en.cppreference.com/w/c/language/pointer 、https://en.cppreference.com/w/c/language/array 、https://en.cppreference.com/w/c/language/object 、https://en.cppreference.com/w/c/language/behavior
- cppreference：`memcpy`、`memmove`、`memset`、`memcmp` — https://en.cppreference.com/w/c/string/byte/memcpy 、https://en.cppreference.com/w/c/string/byte/memmove
- SEI CERT C Coding Standard：ARR、STR、MEM、EXP 系列规则 — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
- Arm：AAPCS32 过程调用标准 — https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst
- STMicroelectronics：PM0214 Cortex-M4 编程手册（对齐、内存模型） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
