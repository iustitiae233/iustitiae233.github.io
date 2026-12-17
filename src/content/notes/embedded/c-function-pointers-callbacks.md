---
title: '嵌入式C函数指针与表驱动'
description: ''
pubDate: '2026-12-17 13:00:00'
category: 'embedded'
tags: ['C语言', '函数指针', '回调', '表驱动', '状态机']
---

## 引言

C 语言没有类和虚函数，但嵌入式代码里到处需要"运行时决定调哪个函数"：按键事件到来时调用哪个处理函数、收到某条命令后执行哪个命令、中断向量表里的第 17 项指向哪里、同一套传感器接口如何适配两种不同型号的芯片。这些问题的答案都是函数指针。

函数指针在 Cortex-M 上就是一个 32 位地址，调用它的开销是一次间接跳转。它同时把两种东西接到了一起：Flash 里的函数地址和运行时选中的处理逻辑。理解函数指针的声明语法、回调的生命周期、向量表在 Flash 中的布局，以及表驱动如何替代长 `switch`，是阅读和编写固件驱动的基础。

## 一、函数指针的声明与使用

函数指针的声明把 `*` 和名字用括号括起来：

```c
/* 指向"接收两个 int、返回 int"的函数的指针 */
int (*fp)(int a, int b);

/* 对比：这是一个名为 fp2、接收 int 返回 int* 的函数声明 */
int *fp2(int a);

/* 指向"无参数、无返回值"函数的指针 */
void (*handler)(void);
```

每次写这种声明容易看错，工程里用 `typedef` 定义回调类型：

```c
typedef void (*event_cb_t)(uint32_t event, void *ctx);
typedef int  (*compare_fn_t)(const void *a, const void *b);
```

取函数地址有两种等价写法：函数名在表达式中自动转换成函数指针（函数到指针转换，`sizeof` 和 `&` 除外），所以 `fp = my_handler;` 和 `fp = &my_handler;` 都可以。调用时可以写 `fp(1, 2)` 或 `(*fp)(1, 2)`，两种写法完全等价。

函数指针本身也可以加 `const`：

```c
void (*const fixed_handler)(void) = default_handler; /* 指针不能改指向，目标函数可以调用 */
```

几个使用原则：

- 调用前检查是否为 `NULL`，或者注册接口提供一个默认空操作函数，避免每个调用点都判断。
- 不要把函数指针转换成 `void *` 再转回来。C 标准只保证函数指针与函数指针之间互转，转成对象指针并不可移植；在 Cortex-M 上函数指针恰好是 32 位地址，但写成通用代码时不要依赖这一点。
- 函数指针不能指向局部嵌套函数（C 不支持嵌套函数），也不能指向在调用的那一刻已经被卸载的代码（Bootloader 跳转后旧镜像的函数地址失效，见 [[mcu-bootloader-iap]]）。

## 二、回调：把控制权交出去

回调是"调用方把函数地址传给库，由库在合适的时机调用它"。C 标准库的 `qsort` 接收一个比较函数指针；UART 驱动接收一个接收完成回调；定时器模块接收超时处理函数，都是同一个模式。

![[c-callback.webp|回调机制：应用程序的主程序调用库函数并传入回调函数，库函数在合适时机调用该回调函数，把控制流交还给应用程序的代码]]

*图：应用代码调用库函数并指定回调函数，库函数在事件发生时调用回调，控制权回到应用代码。图源：Wikimedia Commons，TuukkaH，公有领域。*

一个带上下文指针的回调接口通常长这样：

```c
typedef void (*uart_rx_cb_t)(const uint8_t *data, size_t len, void *ctx);

void uart_register_rx_callback(uart_port_t port, uart_rx_cb_t cb, void *ctx);
```

`ctx` 是一个不透明指针，让调用者把自己的设备对象、缓冲区或上下文传回来。有了 `ctx`，同一个回调函数可以服务多个串口实例，不必依赖全局变量：

```c
typedef struct {
    uint8_t  buffer[64];
    size_t   length;
    bool     ready;
} rx_context_t;

static void on_uart_rx(const uint8_t *data, size_t len, void *ctx)
{
    rx_context_t *rx = ctx;
    if (len > sizeof rx->buffer) {
        return;                     /* 或者设置错误标志 */
    }
    memcpy(rx->buffer, data, len);
    rx->length = len;
    rx->ready = true;
}

void uart_start(uart_port_t port, rx_context_t *rx)
{
    uart_register_rx_callback(port, on_uart_rx, rx);
}
```

这里 `rx_context_t` 的生命周期必须覆盖回调可能触发的所有时刻。把函数内的局部变量地址注册出去，函数返回后该地址就失效了，主循环里回调写进去的数据会落到已经不存在的栈帧上。常见做法是把上下文放在设备对象或静态区，由模块管理器持有。

### 回调运行在哪个上下文

这是嵌入式回调最容易忽略的问题。库可能在主循环中调用回调，也可能在中断服务函数里直接调用回调：

- 回调在 **中断上下文** 执行时，必须很短，不能阻塞、不能调用可能睡眠的 RTOS API、不能做耗时格式化或长循环。
- 中断回调里只把数据搬进环形缓冲区并置标志，把解析、显示、写 Flash 等工作留给主循环（见 [[c-interrupts-concurrency]]）。
- 回调执行期间可能会被更高优先级中断抢占，设计回调时要考虑可重入性，避免引用共享的 `static` 状态而没有保护。

注册和更新回调本身也有竞态：如果中断已经使能，而主循环在运行期修改回调指针，指针写到一半就可能被中断读取。通常在初始化阶段、使能外设中断之前完成注册；需要动态更换时，用临界区保护或使用"先写新指针、再发布标志"的原子交换。

## 三、中断向量表就是函数指针表

Cortex-M 的向量表按异常编号排列，是一组由链接脚本或启动文件放在固定地址的 32 位表项。第 0 项是初始主栈指针（MSP）的数值，从第 1 项开始才是异常和中断处理函数的入口地址。

用 C 定义向量表的一段示例如下（具体异常名、中断数量和初始栈符号随芯片不同）：

```c
typedef void (*vector_t)(void);

extern uint32_t _estack;            /* 链接脚本定义的 RAM 栈顶地址 */
extern void Reset_Handler(void);
extern void NMI_Handler(void);
extern void HardFault_Handler(void);
/* 更多异常和 IRQ 声明省略 */

__attribute__((section(".isr_vector"), used))
const vector_t g_vector_table[] = {
    (vector_t)&_estack,             /* 0: 初始主栈指针，是数值不是函数地址 */
    Reset_Handler,                  /* 1: Reset */
    NMI_Handler,                    /* 2: NMI */
    HardFault_Handler,              /* 3: HardFault */
    /* ... */
};
```

`const` 把表放进 Flash 的 `.isr_vector` 段；`used` 防止编译器因为看不出引用而删掉它；链接脚本还需要用 `KEEP(*(.isr_vector))` 保留，具体链接与启动流程见 [[c-build-link-startup]]。表中的弱符号默认处理函数（`__attribute__((weak))`）让用户可以在应用代码里定义同名强符号覆盖它们。

向量表在 Flash 中其实就是一张函数指针数组，所以 CPU 在异常入口读取表项并跳到对应地址，和调用函数指针的机制相同。Bootloader 把应用放在非零偏移地址时，应用需要把自己的向量表地址写入 `SCB->VTOR`，否则中断会跳到 Bootloader 的向量表。

## 四、用分派表替代长 switch

命令处理、协议解析这类"一个字节/一个操作码对应一个处理函数"的场景，最直接的是 `switch`。命令多了之后，`switch` 会越来越长，每增加一个命令都改主函数，也容易漏掉错误处理。分派表把命令号和函数指针放在一起：

```c
typedef void (*cmd_handler_t)(const uint8_t *payload, size_t len);

typedef struct {
    uint8_t       cmd;
    cmd_handler_t handler;
} cmd_entry_t;

static void handle_ping(const uint8_t *payload, size_t len) { (void)payload; (void)len; }
static void handle_set_mode(const uint8_t *payload, size_t len) { /* ... */ }
static void handle_read_status(const uint8_t *payload, size_t len) { /* ... */ }

static const cmd_entry_t s_commands[] = {
    { 0x01u, handle_ping },
    { 0x02u, handle_set_mode },
    { 0x03u, handle_read_status },
};

static void dispatch_command(uint8_t cmd, const uint8_t *payload, size_t len)
{
    for (size_t i = 0; i < sizeof s_commands / sizeof s_commands[0]; ++i) {
        if (s_commands[i].cmd == cmd) {
            s_commands[i].handler(payload, len);
            return;
        }
    }
    handle_unknown_command(cmd);
}
```

几点细节：

- 表本身声明为 `static const`，放在 Flash 的 `.rodata` 段，不占 SRAM；每个表项是函数地址，链接器会在最终镜像里解析成实际地址。
- 表项数量用 `sizeof s_commands / sizeof s_commands[0]` 自动计算，加命令只需在表里追加一项，不需要改循环。
- 查找用线性扫描适合十几项以内；命令号密集且连续时可以直接用 `s_commands[cmd]` 下标访问，但必须先检查 `cmd` 是否在表长范围内；命令号稀疏时可以按 `cmd` 排序做二分查找。
- 未匹配的命令必须走默认分支，不要静默忽略。若表中有 `NULL` 处理函数，调用前还要判空。

把表定义为 `const` 还带来一个可测试性的好处：主机端单元测试可以替换一张测试用表，或者直接调用同一批 `static` 处理函数（把它们暴露给测试编译单元），不必通过硬件命令号进入。

## 五、表驱动状态机

状态机常用"当前状态 + 事件"决定下一步动作。状态数量少的时候 `switch (state)` 里再 `switch (event)` 就能工作；状态和事件增多后，双层 `switch` 的每个分支容易写漏。函数指针表可以按状态分派：

![[c-turnstile-fsm.webp|旋转闸机（turnstile）状态机：Locked 状态收到 Coin 转到 Unlocked，收到 Push 保持 Locked；Unlocked 状态收到 Push 转到 Locked，收到 Coin 保持 Unlocked]]

*图：一个两状态、两事件的状态机例子。每个状态的转移规则可以写成一个函数，事件作为参数传入。图源：Wikimedia Commons，Chetvorno，CC0。*

```c
typedef enum {
    ST_LOCKED = 0,
    ST_UNLOCKED,
    ST_COUNT
} door_state_t;

typedef enum {
    EV_PUSH = 0,
    EV_COIN,
    EV_COUNT
} door_event_t;

typedef struct door_fsm door_fsm_t;
typedef void (*state_handler_t)(door_fsm_t *fsm, door_event_t event);

struct door_fsm {
    door_state_t state;
    uint32_t     unlock_count;
    void       (*on_change)(door_fsm_t *fsm, door_state_t next);
};

static void state_locked(door_fsm_t *fsm, door_event_t event)
{
    if (event == EV_COIN) {
        fsm->state = ST_UNLOCKED;
        if (fsm->on_change != NULL) {
            fsm->on_change(fsm, ST_UNLOCKED);
        }
    }
}

static void state_unlocked(door_fsm_t *fsm, door_event_t event)
{
    if (event == EV_PUSH) {
        fsm->state = ST_LOCKED;
        if (fsm->on_change != NULL) {
            fsm->on_change(fsm, ST_LOCKED);
        }
    }
}

static const state_handler_t s_state_handlers[ST_COUNT] = {
    [ST_LOCKED]   = state_locked,
    [ST_UNLOCKED] = state_unlocked,
};

void door_fsm_dispatch(door_fsm_t *fsm, door_event_t event)
{
    if ((unsigned)fsm->state >= ST_COUNT || (unsigned)event >= EV_COUNT) {
        return;                         /* 非法状态或事件，按项目约定记录错误 */
    }
    s_state_handlers[fsm->state](fsm, event);
}
```

这里用指定初始化器 `[ST_LOCKED] = ...` 把枚举值和表项对应起来，表大小由 `ST_COUNT` 给出，增加状态时如果忘了加表项，编译器会用 `-Woverride-init`/空项提示，运行时通过范围检查兜底。更复杂的表驱动状态机（转移表、进入/退出动作、层次状态）见 [[mcu-state-machine]]。注意不要在状态处理函数里递归调用 `door_fsm_dispatch`，事件应先入队，由外层循环按顺序分发，避免递归和重入把状态改乱。

## 六、结构体 ops：用函数指针做接口

多个实现共享同一组接口时，可以把函数指针放进一个 `const` 结构体，模拟"虚函数表"：

```c
typedef struct {
    int (*init)(void *ctx);
    int (*read)(void *ctx, int32_t *out);
    int (*sleep)(void *ctx, bool enable);
} sensor_ops_t;

typedef struct {
    const sensor_ops_t *ops;
    void               *ctx;
} sensor_t;

static int sensor_read(sensor_t *s, int32_t *out)
{
    if (s == NULL || s->ops == NULL || s->ops->read == NULL) {
        return -1;
    }
    return s->ops->read(s->ctx, out);
}
```

`sensor_ops_t` 是 `const`，通常放在 Flash；每个具体驱动定义自己的 ops 表，实例只需要持有指向表的指针和私有上下文。多个同型号传感器实例可以共享同一张 ops 表，各自有独立的 `ctx`。

这种写法适合两种场景：同一接口有多种硬件实现（I2C Flash 和 SPI Flash 的读写函数不同），或者需要在主机端单元测试中用假实现替换硬件驱动。只有一种实现、只有一个实例时，直接调用具体函数更简单，强加一层 ops 间接调用只会增加阅读和调试成本。

## 七、调用约定与栈开销

函数指针调用和普通函数调用在机器层面走同一套调用约定。ARM Cortex-M 遵循 AAPCS32：前四个参数放 `R0`–`R3`，超出部分通过栈传递，返回值在 `R0`；`R4`–`R11`、`LR` 由被调用函数保存，栈指针在公共接口处保持 8 字节对齐。

![[c-call-stack-frames.webp|函数调用栈：每个活动函数占一个栈帧，帧内保存返回地址和局部数据，栈指针指向当前活动帧的栈顶，调用越深栈帧越多]]

*图：函数调用时栈帧逐个叠加，每一帧包含返回链接和局部数据；栈从高地址向低地址增长。图源：Wikimedia Commons，Alhadis / Agateller，公有领域。*

间接调用本身不会改变栈帧大小，但回调会改变调用深度：

- 中断入口已经压入一个异常栈帧（硬件自动保存 `R0`–`R3`、`R12`、`LR`、`PC`、`xPSR`，带 FPU 时还保存浮点寄存器），如果 ISR 再调用回调、回调又调用库函数，栈上会叠加多层。中断栈帧的具体布局见 [[c-interrupts-concurrency]]。
- 通过函数指针递归调用非常容易绕过编译器的递归检测，最坏情况下栈溢出表现为 HardFault。状态机处理里不要通过表项递归回到分发函数。
- 用 `-fstack-usage` 和栈填充检查估算最坏路径，尤其是 "中断 → 回调 → 日志/格式化" 这样的调用链。

## 八、常见问题速查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 调用函数指针直接 HardFault | 指针为 `NULL`、指向已失效地址、函数原型不匹配 | 判空；确认签名一致；Bootloader 跳转后检查地址有效性 |
| 回调写坏的变量位置莫名其妙 | 注册了局部变量地址作为 `ctx`，函数返回后地址失效 | `ctx` 用静态/堆对象或调用者拥有的生命周期 |
| 回调偶尔读到一半新一半旧的数据 | ISR 写、主循环读，缺少同步 | 环形缓冲、临界区或原子发布（[[c-interrupts-concurrency]]） |
| 中断里调用回调后系统卡死 | 回调在中断上下文调用了阻塞/睡眠 API | 中断只入队，主循环或任务里处理 |
| 换芯片后向量表跳飞 | 第 0 项当函数指针处理，或 `VTOR` 没设置 | 第 0 项是初始 MSP 数值；重定位向量表时更新 `VTOR` |
| `--gc-sections` 后中断处理没执行 | 向量表段没 `KEEP` 或处理函数未被引用 | 链接脚本 `KEEP(*(.isr_vector))`，表加 `used` |
| 分派表增加命令后无效 | 数组长度用错或表项在运行时生成 | 用 `sizeof` 算表长，表放在 `static const` 并检查返回值 |
| 状态处理函数递归导致栈溢出 | 在状态函数里再次调用分发函数 | 事件入队，外层统一分发；限制最大递归深度 |

## 参考

- cppreference：指针（指向函数的指针）与函数声明 — https://en.cppreference.com/w/c/language/pointer#Pointers_to_functions 、https://en.cppreference.com/w/c/language/function
- Arm：AAPCS32 过程调用标准（参数寄存器、栈对齐、被调用者保存寄存器） — https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst
- STMicroelectronics：PM0214 Cortex-M4 编程手册（异常与向量表） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- GCC 文档：函数属性（`used`、`weak`、`section` 等） — https://gcc.gnu.org/onlinedocs/gcc/Function-Attributes.html
- SEI CERT C Coding Standard（EXP、MSC 系列中关于函数指针转换与调用的规则） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
