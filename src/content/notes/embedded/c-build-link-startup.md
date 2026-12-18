---
title: '嵌入式C预处理、编译链接与启动'
description: ''
pubDate: '2026-12-17 15:00:00'
category: 'embedded'
tags: ['C语言', '编译器', '链接脚本', '启动代码', '向量表']
---

## 引言

现代项目大多用 STM32CubeMX、ESP-IDF、Zephyr 或厂商模板生成启动文件和链接脚本，日常开发很少需要从零编写。但编译选项、宏展开、链接报错、RAM/Flash 占用、启动流程和 Bootloader 跳转仍然会碰到；看懂 `undefined reference`、`.data will not fit in region RAM`、上电跑飞这些问题的前提，是知道 C 代码从源文件到二进制经过了什么。

> **简单说**：编译器先把每个 `.c` 单独翻译成目标文件，链接器再把它们和库拼起来、安排到 Flash 和 RAM 的地址上；芯片上电后先执行启动代码把内存准备好，最后才进入 `main`。

## 一、编译流程与常用选项

一个 `.c` 文件经历：预处理（展开宏和头文件）→ 编译（生成汇编）→ 汇编（生成 `.o` 目标文件）→ 链接（合并目标文件、库和链接脚本，确定地址）→ `objcopy` 转出 `.bin`/`.hex`。每个 `.c` 是独立的**翻译单元**，通过声明互相引用，链接阶段才解析符号。

Cortex-M GCC 常用选项：

```text
-mcpu=cortex-m4 -mthumb
-mfloat-abi=hard -mfpu=fpv4-sp-d16   # 有硬件 FPU 时；M0/M0+ 不要用 hard
-std=c11
-O2 / -Os                            # 发布：平衡性能与体积，Flash 紧张用 -Os
-g3                                  # 调试信息（不进 .bin）
-Wall -Wextra -Werror
-Wconversion -Wsign-conversion
-ffunction-sections -fdata-sections
-Wl,--gc-sections                    # 删除未引用函数/数据
-Wl,-Map=firmware.map
-Wl,--print-memory-usage
-fstack-usage                        # 生成每个函数的栈用量文件
```

同一个工程里所有源文件、启动文件、静态库的架构和浮点 ABI 选项必须一致。把软浮点编译的库链接进硬浮点工程，可能直接 HardFault 或参数错位。

## 二、宏的实际坑

预处理是文本替换，下面几类问题在实际代码里最常见：

> **简单说**：预处理器不懂 C 语法，只是在编译前把宏原样替换成文本。所以 `SQUARE(i++)` 会被替换成两份 `i++`，副作用就执行两次。

```c
#define SQUARE(x) ((x) * (x))
int a = SQUARE(i++);        /* 展开成 ((i++) * (i++))，i 自增两次，未定义行为 */

/* 多条语句的宏用 do { } while (0) 包起来 */
#define LOG_ERROR(msg)                    \
    do {                                  \
        log_write(LOG_LEVEL_ERROR, msg);  \
        error_count++;                    \
    } while (0)

if (ready)
    LOG_ERROR("not ready"); /* 不会让 else 悬空 */
```

- 能写成 `static inline` 函数的就不要写成带参数宏。
- 头文件用包含保护（`#ifndef FILE_H` / `#define FILE_H` / `#endif`）。
- `#` 把参数变成字符串，`##` 拼接记号，主要给底层库/寄存器宏使用；应用代码用 `static inline` 更易读。
- `__DATE__`、`__TIME__` 会让每次编译产物不同，发布固件避免使用。
- 常量优先用 `enum` 或 `static const` 变量，但 C 的 `const` 变量不能当数组长度或 `case` 标签，见 [[c-keywords-storage]]。

## 三、链接、内存段与 map 文件

| 段 | 内容 | 运行位置 | 加载位置 |
| --- | --- | --- | --- |
| `.isr_vector` | 向量表 | Flash | Flash |
| `.text` | 代码 | Flash | Flash |
| `.rodata` | 常量、字符串字面量 | Flash | Flash |
| `.data` | 有非零初值的全局/静态变量 | RAM | Flash（启动时拷贝） |
| `.bss` | 零初始化/未初始化全局/静态变量 | RAM | 无 |
| `.init_array` | 构造函数指针表 | Flash | Flash |

`.data` 的运行时地址（VMA）在 RAM，初值镜像（LMA）在 Flash；启动代码把初值从 `_sidata` 拷贝到 `_sdata`–`_edata`，再把 `_sbss`–`_ebss` 清零。链接脚本决定各段地址和大小，以及栈顶 `_estack`。这些配置通常由 SDK 模板提供，你主要需要会看产物：

> **简单说**：`.data` 是"带初值的全局变量"，初值先存在 Flash 里，运行时要在 RAM 里用，所以启动代码先把它搬过去；`.bss` 是"没写初值的全局变量"，启动时统一清零。链接器负责按链接脚本给每段分配 Flash/RAM 地址。

| 命令/文件 | 用途 |
| --- | --- |
| `arm-none-eabi-size firmware.elf` | 查看 text/data/bss 大小 |
| `--print-memory-usage` | 链接后直接打印 Flash/RAM 占用百分比 |
| `firmware.map` | 查某个大变量/函数来自哪个文件、各段占多少 |
| `arm-none-eabi-nm -n` | 按地址列出符号，确认向量表和函数位置 |
| `arm-none-eabi-objdump -h` / `readelf -S` | 查看各段地址、大小、加载地址 |

`-ffunction-sections -fdata-sections` + `--gc-sections` 能删掉未引用代码，但向量表、初始化表必须用链接脚本的 `KEEP()` 保留，否则中断处理函数会被回收。使用 `__attribute__((section(...)))` 自定义段（如把函数放 RAM 运行）时，链接脚本里也要有对应规则，见 [[c-keywords-storage]] 和 [[mcu-bootloader-iap]]。

## 四、启动流程与向量表

Cortex-M 复位后的硬件行为：

1. 从向量表偏移 `0x00` 读出初始主栈指针（MSP）；
2. 从偏移 `0x04` 读出 `Reset_Handler` 地址并跳转。

> **简单说**：芯片上电后不知道你的 `main` 在哪，它先去向量表最前面两项取两个值：第 0 项是栈顶地址，第 1 项是复位处理函数地址。启动代码准备好内存后才跳到 `main`。

向量表结构固定：

![[c-vector-table.webp|Cortex-M4 向量表（PM0214 Figure 11）：偏移 0x0000 存初始栈指针值，0x0004 是 Reset，之后是 NMI、HardFault、MemManage、BusFault、UsageFault、SVCall、DebugMonitor、PendSV、SysTick，0x0040 开始是外部 IRQ0 到 IRQ239]]

*图：Cortex-M4 向量表：第 0 项是初始 MSP 数值，第 1 项是 Reset 处理函数地址，第 4–15 项是系统异常，偏移 0x40 起是外部中断 IRQ0…。表项共 4 字节。图源：STMicroelectronics PM0214 Rev 10，Figure 11。*

`Reset_Handler`（通常由 SDK 提供汇编或 C 实现）大致做这些事：

1. 把 `.data` 初值从 Flash 拷贝到 RAM；
2. 把 `.bss` 清零；
3. 调用 `SystemInit()`：配置时钟、使能 FPU（硬浮点工程必须在执行第一条浮点指令前完成）等，时钟配置见 [[mcu-rcc]]；
4. 调用 `__libc_init_array()` 执行 C++ 全局构造函数和 `__attribute__((constructor))` 初始化；
5. 调用 `main()`，返回后停在死循环。

```c
/* 典型启动顺序示意（符号由链接脚本定义） */
extern uint32_t _sidata, _sdata, _edata, _sbss, _ebss;

void Reset_Handler(void)
{
    uint32_t *src = &_sidata;
    for (uint32_t *dst = &_sdata; dst < &_edata; ) {
        *dst++ = *src++;
    }
    for (uint32_t *dst = &_sbss; dst < &_ebss; ) {
        *dst++ = 0u;
    }
    SystemInit();
    __libc_init_array();
    main();
    for (;;) { }
}
```

**Bootloader/IAP**：应用链接地址不再是 `0x08000000` 时，启动后要把应用向量表地址写入 `SCB->VTOR`（按表大小对齐，至少 128 字节），否则中断会跳到 Bootloader 的向量表。跳转前关闭中断和外设、恢复主栈指针等细节见 [[mcu-bootloader-iap]] 与 [[flash-partition-ota]]。用 C 定义向量表的方法见 [[c-function-pointers-callbacks]]。

> **简单说**：如果应用不在默认的 `0x08000000`，而是被 Bootloader 放在后面，中断发生时 CPU 仍会去旧地址找向量表；所以要告诉它"新的向量表在应用这里"，也就是写 `SCB->VTOR`。

## 五、C 库与输出重定向

使用 `newlib-nano` 或厂商精简 C 库时，常见链接选项：

```text
-specs=nano.specs      # newlib-nano，减小代码体积
-specs=nosys.specs     # 提供系统调用占位实现
```

`printf` 最终调用 `_write`，需要把它实现为向 UART 或 ITM 发送字符；`newlib-nano` 默认不启用浮点格式化，需要 `-u _printf_float`（会增大固件）。`_sbrk` 决定 `malloc` 的堆边界，没实现或配置错误会导致动态分配返回无效地址。semihosting 依赖调试器连接，生产固件不要用来输出日志。

## 六、常见构建与启动错误

| 现象 | 原因 | 排查 |
| --- | --- | --- |
| `undefined reference to foo` | 缺少源文件/库、名字拼写错误、C/C++ 名称修饰不一致 | 检查链接命令和库顺序，C++ 调用 C 函数用 `extern "C"` |
| `multiple definition of foo` | 头文件里放了变量定义、同一文件被链接两次 | 头文件只放 `extern` 声明，定义只留一处 |
| 编译通过但上电跑飞 | 向量表没放最前、初始栈指针错误、启动文件型号不匹配 | 查 map 中向量表地址和启动文件 |
| `.data` 里出现大数组 | 大数组没加 `const`，或全局数组在 RAM | 改 `static const`，查 map 中的贡献者 |
| `region RAM overflowed` / Flash 溢出 | 链接脚本容量写错或 `.bss` 过大 | 核对芯片容量，看 map 中最大的符号 |
| 局部变量初值不确定 | `.bss` 没清零或 `.data` 没拷贝 | 检查启动文件和链接脚本符号 |
| `--gc-sections` 后中断不响应 | 向量表或处理函数被回收 | 链接脚本 `KEEP(*(.isr_vector))`，或用 `used` |
| 一用浮点就 HardFault | FPU 没使能，或硬/软浮点 ABI 混用 | 检查 CPACR 初值和所有库的编译选项 |
| `printf` 卡住或崩溃 | 没重定向 `_write`、semihosting、栈不足、中断里调用 | 实现 `_write`，生产关闭 semihosting |

## 参考

- GNU ld 官方手册：脚本、`MEMORY`/`SECTIONS`、`LOADADDR`、`KEEP` — https://sourceware.org/binutils/docs/ld/Scripts.html
- GCC 官方手册：优化、警告、目标与链接选项 — https://gcc.gnu.org/onlinedocs/gcc/
- cppreference：预处理指令与宏 — https://en.cppreference.com/w/c/preprocessor
- STMicroelectronics：PM0214 Cortex-M4 编程手册（向量表、异常入口） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- newlib 文档（`_write`、`_sbrk` 重定向） — https://sourceware.org/newlib/
