---
title: '嵌入式C数据类型与内存布局'
description: ''
pubDate: '2026-12-17 09:00:00'
category: 'embedded'
tags: ['C语言', '数据类型', '内存布局', '字节序', '结构体对齐']
---

## 引言

同样一段 C 代码，在 PC 上编译运行正常，烧进单片机后可能读出的传感器值整体错位，或者结构体发给上位机后每个字段都差几个字节。问题通常不在算法，而在于程序对"一个类型占多少字节、在内存里怎么排、编译器补了多少洞"做了错误假设。

嵌入式 C 直接面对寄存器、DMA 缓冲区、Flash 与串行协议，这些地方字节数和地址偏移都是硬约束。C 标准只规定类型宽度的下界和一组实现相关的规则，具体结果由编译器和目标架构决定。把这些规则弄清楚，才能写出跨平台、能和硬件手册逐字节对上的代码。

## 一、标准类型与定宽类型

C 标准只规定最小宽度：`char` 至少 8 位，`short` 至少 16 位，`int` 至少 16 位，`long` 至少 32 位，`long long` 至少 64 位。具体多宽由实现决定。

常见目标上的实际宽度：

| 类型 | Cortex-M0/M3/M4/M7（32 位） | x86-64 Linux | 说明 |
| --- | --- | --- | --- |
| `char` | 8 位 | 8 位 | 是否带符号由实现定义，ARM GCC 默认无符号，x86 默认有符号 |
| `short` | 16 位 | 16 位 | 至少 16 位 |
| `int` | 32 位 | 32 位 | 在 8/16 位 MCU 上可能是 16 位 |
| `long` | 32 位 | 64 位 | 同一份代码在 PC 与 MCU 上宽度不同 |
| `long long` | 64 位 | 64 位 | 至少 64 位 |
| 指针 | 32 位 | 64 位 | 与地址空间宽度一致 |
| `float` | 32 位 | 32 位 | 通常为 IEEE-754 单精度 |
| `double` | 64 位 | 64 位 | M0/M3 无硬件双精度，靠软件库 |

寄存器、协议字段、Flash 布局这类有明确位宽的地方，不要用 `int` 或 `long`，统一用 `<stdint.h>` 里的定宽类型：

| 类型 | 含义 |
| --- | --- |
| `int8_t` / `uint8_t` | 8 位有符号 / 无符号 |
| `int16_t` / `uint16_t` | 16 位 |
| `int32_t` / `uint32_t` | 32 位 |
| `int64_t` / `uint64_t` | 64 位 |
| `intptr_t` / `uintptr_t` | 能容纳对象指针的整数类型，用于地址运算 |
| `size_t` | `sizeof` 的结果类型，无符号，宽度与地址空间一致 |
| `ptrdiff_t` | 指针相减的结果类型，有符号 |

两点容易忽略：

- `char` 的符号性是实现定义的。比较字节值时用 `uint8_t`，处理有符号小整数时用 `int8_t`，不要依赖裸 `char` 的符号。`uint8_t` 在标准中通常是 `unsigned char` 的 typedef，`printf("%u")` 前仍要提升为 `unsigned int`。
- 字符字面量 `'A'` 在 C 中是 `int` 类型，不是 `char`。判断 `c == 'A'` 没问题，但 `sizeof('A') == sizeof(int)` 在 C 里成立（C++ 中不同）。

`_Bool`（配合 `<stdbool.h>` 的 `bool`、`true`、`false`）也是独立类型，非零值转换后只保留 0 或 1，适合做状态标志。

## 二、整型提升与常用算术转换

比 `int` 窄的整型（`char`、`short`、`uint8_t`、`uint16_t` 等）参与运算前会先提升为 `int`，因为 `int` 能表示它们的所有值。这一步叫**整型提升**。当两个操作数宽度不同时，再按**常用算术转换**统一到能容纳两者的类型。

```c
uint8_t a = 200, b = 100;

/* a 和 b 先提升为 int，200 + 100 = 300，比较结果为真 */
if (a + b > 250) { /* ... */ }

/* 但结果存回 uint8_t 时被截断，300 变成 44 */
uint8_t sum = a + b;
```

更大的坑出现在有符号与无符号混合时：

```c
uint16_t x = 1;
/* x 提升为 int，1 - 2 = -1，条件为假 */
if (x - 2 > 0) { /* 不执行 */ }

uint32_t y = 1;
/* 同为 unsigned int，按模 2^32 回绕，结果为 0xFFFFFFFF，条件为真 */
if (y - 2 > 0) { /* 执行 */ }

/* sizeof 返回 size_t（无符号），-1 被转换成很大的无符号数，条件为假 */
if (-1 < sizeof(int)) { /* 不执行 */ }
```

规则本身不复杂，麻烦在于混合运算的中间类型取决于每个操作数的宽度和符号性。写嵌入式代码时可以按下面的习惯规避：

- 计数器、掩码、地址运算一律用无符号类型；无符号溢出在 C 中是定义良好的模运算，有符号溢出是未定义行为。
- 比较前把两边转到同一确定宽度，必要时显式转换；不要写 `i < sizeof(buf)` 这种有符号与 `size_t` 的比较，除非 `i` 也是无符号或有确定范围。
- 两个 8 位无符号数的乘法在提升后是 `int`，积可能超出 16 位；需要 16 位结果时显式写 `(uint16_t)((uint32_t)a * b)`。
- 打开 `-Wconversion -Wsign-conversion -Wshadow`，让编译器标出隐式截断和符号变化。这类警告在初始化阶段值得全开。

`enum` 的底层类型也是实现定义的：GCC/ARM 默认用 `int`（或能容纳枚举值的类型），加上 `-fshort-enums` 后可能缩成最小整数类型。枚举用于程序内部状态没问题，直接拿枚举的原始字节做通信协议或写入 Flash 就会因编译选项不同而变。

移位也有约束：左移有符号负数或移进符号位是未定义行为；负数右移是实现定义（通常算术右移）。移位计数大于等于类型宽度是未定义行为。位操作章节会集中展开，见 [[c-bitops-registers]]。

## 三、字节序

多字节对象在内存中的排列顺序叫字节序。Cortex-M 处理器支持小端和大端两种模式，常见微控制器板级配置都运行在小端模式；网络协议、部分传感器和外部 Flash 数据则可能按大端组织。

![[c-endianness.webp|32 位字 0x0A0B0C0D 的字节存储顺序：左侧小端最低地址存 0D，右侧大端最低地址存 0A]]

*图：0x0A0B0C0D 在小端机中按低地址到高地址存为 `0D 0C 0B 0A`，大端机存为 `0A 0B 0C 0D`。图源：Wikimedia Commons，Aeroid，CC BY-SA 4.0。*

查看本机字节序的可靠办法是用 `memcpy` 拷贝字节，而不是强制转换指针：

```c
#include <stdint.h>
#include <string.h>

uint32_t word = 0x0A0B0C0Du;
uint8_t bytes[sizeof word];
memcpy(bytes, &word, sizeof bytes);
/* 小端：bytes = {0x0D, 0x0C, 0x0B, 0x0A} */
```

跨设备传输或解析外部数据时，显式按字节组装和拆解，字节序由协议规定，与 CPU 无关：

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
    return ((uint32_t)p[0] << 24) |
           ((uint32_t)p[1] << 16) |
           ((uint32_t)p[2] << 8)  |
           (uint32_t)p[3];
}
```

反过来，把一段字节直接当成 `uint32_t` 访问（`*(uint32_t *)buf`）需要地址对齐，还违反严格别名规则，具体原因见 [[c-pointers-arrays]]。结构体位域的内存分配顺序同样受字节序和编译器影响，协议解析中用显式移位更可控。

## 四、对齐、填充与结构体布局

每个类型有对齐要求（alignment）。成员在结构体中的偏移必须是其对齐值的整数倍，结构体总大小也必须是其最大对齐值的整数倍，编译器在成员之间和结构体末尾插入**填充字节**。Cortex-M 上常见对齐值：

| 类型 | 对齐值 | 大小 |
| --- | --- | --- |
| `uint8_t` / `char` | 1 | 1 |
| `uint16_t` | 2 | 2 |
| `uint32_t` / `float` / 指针 | 4 | 4 |
| `uint64_t` / `double` | 4 或 8 | 8 |

对齐值取决于编译器、目标和 ABI。C11 提供了 `_Alignof(T)`、`alignas(n)` 和 `_Alignas`；GCC/Clang 还有 `__alignof__` 和 `__attribute__((aligned(n)))`。

一个典型例子：

```c
struct sensor_frame {
    uint8_t  id;    /* 偏移 0，占 1 字节 */
    uint32_t value; /* 偏移 4，前面补 3 字节 */
    uint8_t  flags; /* 偏移 8，占 1 字节 */
};                  /* 总大小 12，末尾补 3 字节，使大小是 4 的倍数 */
```

上面的结构体实际分布：

| 偏移 | 0 | 1–3 | 4–7 | 8 | 9–11 |
| --- | --- | --- | --- | --- | --- |
| 内容 | `id` | 填充 | `value` | `flags` | 末尾填充 |

按对齐值从大到小重排成员，可以减少填充：

```c
struct sensor_frame_packed_order {
    uint32_t value; /* 偏移 0 */
    uint8_t  id;    /* 偏移 4 */
    uint8_t  flags; /* 偏移 5 */
};                  /* sizeof = 8，末尾补 2 字节 */
```

用 `offsetof` 和 `_Static_assert` 在编译期锁定布局，尤其是需要和硬件、协议或持久化数据对应的结构体：

```c
#include <stddef.h>

_Static_assert(offsetof(struct sensor_frame, value) == 4, "layout changed");
_Static_assert(sizeof(struct sensor_frame) == 12, "layout changed");
```

结构体数组的每个元素都包含末尾填充，所以别假设 `(&arr[1] - (uint8_t *)&arr[0]) == 字段大小之和`。

### 紧凑结构体的代价

协议报文和硬件描述符常要求字段紧密排列，没有填充。可以用 `__attribute__((packed))`（GCC/Clang/ARMCC）或 `#pragma pack(push, 1)` 关闭填充：

```c
struct __attribute__((packed)) wire_header {
    uint8_t  version;
    uint16_t length;
    uint32_t seq;
};
_Static_assert(sizeof(struct wire_header) == 7, "packed layout");
```

代价是成员可能落在未对齐地址：

- Cortex-M0/M0+ 默认不支持非对齐访问，访问未对齐的 `uint32_t` 会触发 HardFault 或 UsageFault。Cortex-M3/M4/M7 对普通单次 Load/Store 支持非对齐访问，但多条加载/存储、独占访问（LDREX/STREX）以及部分外设访问仍要求对齐，不能依赖编译器总能把未对齐访问拆成字节操作。
- 取紧凑结构体成员的地址（`&hdr.length`）得到的是未对齐指针，传给其它函数后可能触发异常，也是 MISRA C 明确限制的写法。
- 访问紧凑结构体成员时，编译器会生成逐字节访问或未对齐访问指令，代码体积和周期都会增加。

实践做法是：**只在通信或存储的边界定义紧凑布局，并且通过访问函数读写**；读到数据后立即转成正常对齐的内存结构体：

```c
struct wire_header hdr;
memcpy(&hdr, buf, sizeof hdr);   /* 目标结构体同样是 packed 也没问题 */
uint16_t len = hdr.length;       /* 读成员时生成逐字节访问 */
```

更稳妥的是把 `wire_header` 的字段用显式 `get_u16_le` / `put_u32_le` 读写，根本不依赖紧凑结构体。

### 位域的布局问题

结构体位域（`uint32_t mode : 3;`）看起来像寄存器定义，但标准只规定了语法，没有规定位域从哪个方向分配、跨不跨存储单元、`int` 位域是否有符号。同一份位域结构体在 GCC、IAR、Keil 下可能布局不同，跨字节序时更不可控。硬件寄存器、协议字段一律用移位加掩码操作，相关写法见 [[c-bitops-registers]]。

## 五、浮点、定点与类型选择

`float` 在嵌入式里通常是 32 位 IEEE-754 单精度，带 FPU 的 Cortex-M4F/M7F 可以用单精度硬件指令；M0/M0+/M3 没有 FPU，浮点靠软件库，一次乘除要几十到上百个周期。`double` 在 M4F 上通常仍是软件实现，除非是带双精度 FPU 的型号。

使用 FPU 还有 ABI 约束：编译选项 `-mfloat-abi=hard`、`-mfloat-abi=softfp`、`-mfloat-abi=soft` 必须与链接进来的库（启动文件、RTOS、libm）一致，混用会出现链接错误或运行时把浮点参数传错寄存器。启用 FPU 要在启动代码里打开协处理器访问权限（CPACR），这一步通常在 `SystemInit` 或启动文件里完成。

浮点比较不要写 `a == b`，`<math.h>` 的 `fabsf(a - b) < eps` 更可靠。如果 MCU 没有硬件浮点，或者控制环要求确定周期数，优先考虑定点数，Q 格式的精度和运算规则见 [[mcu-q-format]]。

## 六、Cortex-M 的地址空间与内存分区

Cortex-M4 的 4 GB 地址空间划分是固定的：代码区、SRAM 区、外设区、外部 RAM/设备区和系统私有外设总线（PPB）。STMicroelectronics 的 Cortex-M4 编程手册 PM0214 中的内存映射图把每个区域的地址范围标了出来，图中还画出了 SRAM 和外设区的位带别名区间：

![[c-stm32-memory-map.webp|Cortex-M4 内存映射（PM0214 Figure 8）：代码区 0x00000000 起 0.5GB、SRAM 区 0x20000000 起 0.5GB、外设区 0x40000000 起 0.5GB、外部 RAM/设备及系统私有外设区，SRAM 和外设区各有 32MB 位带别名区间]]

*图：Cortex-M4 的 4GB 地址空间划分。低地址代码区可映射到 Flash 或启动别名区，SRAM 从 0x20000000 开始，外设寄存器从 0x40000000 开始，内核外设（NVIC、SysTick、SCB 等）位于 0xE0000000 起的私有外设总线。图源：STMicroelectronics PM0214 Rev 10，Figure 8。*

具体芯片的 Flash、SRAM 地址和大小以芯片参考手册为准。例如 STM32F4 主 Flash 从 `0x08000000` 开始，SRAM 从 `0x20000000` 开始，外设寄存器基地址在 `0x40000000` 附近。启动时地址 0x00000000 会被重映射到 Flash、系统存储器或 SRAM，由启动引脚决定。

内存中的变量按生命周期分布在几个段里：

| 段 | 内容 | 所在位置 | 谁负责初始化 |
| --- | --- | --- | --- |
| `.text` | 程序代码 | Flash | 链接器写入 |
| `.rodata` | `const` 常量、字符串字面量 | Flash（取决于工具链） | 链接器写入 |
| `.data` | 已初始化且初值非零的全局/静态变量 | RAM（初值镜像存 Flash） | 启动代码从 Flash 拷贝 |
| `.bss` | 未初始化或初值为零的全局/静态变量 | RAM | 启动代码清零 |
| 栈 | 局部变量、函数调用帧 | RAM，向低地址增长 | 运行时 |
| 堆 | 动态分配内存 | RAM | `malloc` 等运行时管理 |

启动代码如何搬运 `.data`、清零 `.bss`、设置栈顶和向量表，见 [[c-build-link-startup]]；变量放在哪个段、`static` 和 `const` 的作用域与链接属性，见 [[c-keywords-storage]]。

栈和堆的边界要提前规划：

- 栈向低地址增长，Cortex-M 要求异常入口时栈指针对齐到 8 字节（AAPCS 要求栈在任何时刻保持 8 字节对齐）。栈溢出通常表现为莫名的 HardFault 或变量被踩坏，而不是编译报错。
- 大缓冲区（几 KB 的采样数组、文件缓冲）不要放局部变量，放静态区或全局区，否则一次函数调用就要吃掉大段栈。
- MCU 通常不推荐频繁 `malloc/free`，碎片和不确定性比内存不足更难排查，替代方案见 [[c-pointers-arrays]]。

## 七、类型相关的常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 换颗芯片后寄存器值错位 | 用 `int`/`long` 假设宽度 | 寄存器与协议用 `uint32_t` 等定宽类型 |
| 字符串比较偶发失败 | 裸 `char` 的符号性随目标变化 | 字节用 `uint8_t`/`unsigned char`，显式转换 |
| `if (len < 0)` 永远为假 | `len` 是 `size_t` 无符号 | 检查减法下溢，或改用有符号中间变量 |
| 结构体数组拷贝后字段错位 | 成员顺序导致填充与预期不同 | 用 `offsetof`/`_Static_assert` 锁布局，重排成员或显式序列化 |
| 访问紧凑结构体时 HardFault | 未对齐访问（M0/M0+） | 用 `memcpy` 到对齐局部变量再读，或用字节重组函数 |
| 位域在换编译器后位序相反 | 位域布局实现定义 | 用移位和掩码 |
| 把 `uint8_t *` 转成 `uint32_t *` 读出乱值或崩溃 | 对齐与严格别名 | `memcpy` 到对齐变量，逐字节解析 |
| 协议两端同一结构体互通失败 | 两端字节序或填充不同 | 定义字节序和字节偏移，显式序列化 |
| M0 上浮点运算拖慢主循环 | 软件浮点 | 定点化（[[mcu-q-format]]）或减少双精度 |

## 参考

- cppreference：C 语言类型与整型转换 — https://en.cppreference.com/w/c/language/types 、https://en.cppreference.com/w/c/language/operator_arithmetic
- cppreference：结构体、位域与对象对齐 — https://en.cppreference.com/w/c/language/struct 、https://en.cppreference.com/w/c/language/bit_field 、https://en.cppreference.com/w/c/language/object
- STMicroelectronics：PM0214 STM32F4 系列 Cortex-M4 编程手册（Memory model、Memory map、Memory endianness） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- Arm：AAPCS32 过程调用标准（栈对齐与基本类型大小） — https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst
- SEI CERT C Coding Standard（INT30-C、INT31-C、INT32-C、EXP 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
