---
title: '嵌入式C函数指针与表驱动'
description: ''
pubDate: '2026-12-17 13:00:00'
category: 'embedded'
tags: ['C语言', '函数指针', '回调', '表驱动', '状态机']
---

## 引言

C 没有类和虚函数，但驱动抽象、事件回调、命令分派、状态机和中断向量表都依赖"运行时决定调用哪个函数"。函数指针在 Cortex-M 上就是一个 32 位地址，调用开销是一次间接跳转。实际项目里用到的模式集中在四种：回调、分派表、函数指针状态机、驱动 ops 结构体。

> **简单说**：函数在内存里也有地址，函数指针就是"保存函数地址的变量"。调用 `fp()` 就是"跳到 fp 保存的地址去执行"。

## 一、函数指针与 typedef

声明函数指针时把 `*` 和名字用括号括起来：

```c
int (*fp)(int a, int b);   /* 指向"接收两个 int、返回 int"的函数 */

typedef void (*event_cb_t)(uint32_t event, void *ctx);
typedef int  (*compare_fn_t)(const void *a, const void *b);
```

函数名在表达式中会自动转换成函数指针，`fp = handler;` 和 `fp = &handler;` 等价；调用 `fp(a, b)` 与 `(*fp)(a, b)` 等价。

> **简单说**：`int (*fp)(int, int)` 这行要读成"fp 是一个指针，指向一个接收两个 int、返回 int 的函数"；括号不能省，否则 `int *fp(int, int)` 就变成"返回 int 指针的函数声明"了。

使用原则：

- 调用前判断 `NULL`，或者注册时提供默认空操作函数。
- 不要把函数指针转成 `void *` 再转回来，标准不保证可移植（Cortex-M 上恰好是 32 位，但换架构/编译器可能出问题）。
- 不要保存指向局部变量或即将卸载代码的函数指针。

## 二、回调与上下文指针

回调是库在事件发生时反过来调用应用提供的函数。串口接收完成、定时器超时、I2C 传输结束、DMA 完成都常用回调。

![[c-callback.webp|回调机制：应用程序的主程序调用库函数并传入回调函数，库函数在合适时机调用该回调函数，把控制流交还给应用程序的代码]]

*图：应用代码调用库函数并指定回调函数，库函数在事件发生时调用回调。图源：Wikimedia Commons，TuukkaH，公有领域。*

回调接口通常带一个 `void *ctx`，让同一个回调函数服务多个实例，避免依赖全局变量：

```c
typedef void (*uart_rx_cb_t)(const uint8_t *data, size_t len, void *ctx);

typedef struct {
    uint8_t buffer[64];
    size_t  length;
    bool    ready;
} rx_context_t;

static void on_uart_rx(const uint8_t *data, size_t len, void *ctx)
{
    rx_context_t *rx = ctx;
    if (len > sizeof rx->buffer) {
        return;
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

> **简单说**：库只知道"事件发生时该调哪个函数"，不知道你的数据在哪，所以额外给一个 `ctx` 指针，相当于把你的对象地址塞给库，回调时再还给你。

实际开发要注意：

- **上下文生命周期**：`rx` 必须活得比回调久。把局部变量地址注册出去，函数返回后回调就会写进已经失效的栈帧。
- **回调运行上下文**：如果库在中断里直接调用回调，回调必须短、不能阻塞、不能调用非 ISR-safe 的 API；耗时处理留给主循环或任务（见 [[c-interrupts-concurrency]]）。
- **注册竞态**：中断已使能时不要在运行期裸改回调指针；初始化阶段完成注册，动态更换时用临界区或原子交换。

## 三、分派表与表驱动状态机

命令处理、协议操作码这类"一个值对应一个处理函数"的逻辑，用表代替越来越长的 `switch`：

```c
typedef void (*cmd_handler_t)(const uint8_t *payload, size_t len);

typedef struct {
    uint8_t       cmd;
    cmd_handler_t handler;
} cmd_entry_t;

static void handle_ping(const uint8_t *payload, size_t len) { (void)payload; (void)len; }
static void handle_read_status(const uint8_t *payload, size_t len) { /* ... */ }

static const cmd_entry_t s_commands[] = {
    { 0x01u, handle_ping },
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

- 表声明为 `static const`，放在 Flash，不占 RAM。
- 表项数量用 `sizeof` 自动算，加命令只追加一项。
- 小表线性查找足够；命令号连续且密集可以直接下标，稀疏可以排序后二分查找。
- 未匹配的命令必须走默认分支。

> **简单说**：分派表就是一张"编号 → 函数地址"的对照表，收到命令后查表找到对应函数再调用，比写一长串 `if/else` 或 `switch` 好维护。

状态机同样可以按状态放函数指针，每个状态函数处理一个事件：

```c
typedef enum { ST_LOCKED = 0, ST_UNLOCKED, ST_COUNT } door_state_t;
typedef enum { EV_PUSH = 0, EV_COIN, EV_COUNT } door_event_t;

typedef struct door_fsm door_fsm_t;
typedef void (*state_handler_t)(door_fsm_t *fsm, door_event_t event);

struct door_fsm {
    door_state_t state;
};

static void state_locked(door_fsm_t *fsm, door_event_t event)
{
    if (event == EV_COIN) {
        fsm->state = ST_UNLOCKED;
    }
}

static void state_unlocked(door_fsm_t *fsm, door_event_t event)
{
    if (event == EV_PUSH) {
        fsm->state = ST_LOCKED;
    }
}

static const state_handler_t s_state_handlers[ST_COUNT] = {
    [ST_LOCKED]   = state_locked,
    [ST_UNLOCKED] = state_unlocked,
};

void door_fsm_dispatch(door_fsm_t *fsm, door_event_t event)
{
    if ((unsigned)fsm->state >= ST_COUNT || (unsigned)event >= EV_COUNT) {
        return;
    }
    s_state_handlers[fsm->state](fsm, event);
}
```

不要在状态处理函数里递归调用分发函数，事件先入队再由外层统一分发。更完整的状态机写法见 [[mcu-state-machine]]。

## 四、驱动 ops 结构体

多个实现共享同一接口时，把函数指针放进 `const` 结构体，配合实例上下文：

```c
typedef struct {
    int (*init)(void *ctx);
    int (*read)(void *ctx, int32_t *out);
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

适合同一接口有 I2C/SPI 两种实现，或主机端测试需要假驱动替换真实硬件的场景。只有一种实现、一个实例时直接调用具体函数更简单。

> **简单说**：可以把 ops 结构体理解成 C 语言里的"接口"：每种传感器实现同一组函数，主程序只认这几个函数指针，不用关心背后是 I2C 还是 SPI。

## 五、调用栈与向量表

间接调用不会改变调用约定，但会改变调用深度。Cortex-M 的 AAPCS32 规定前四个参数放 `R0`–`R3`，超出部分走栈，栈在任何公共接口处保持 8 字节对齐：

![[c-call-stack-frames.webp|函数调用栈：每个活动函数占一个栈帧，帧内保存返回地址和局部数据，栈指针指向当前活动帧的栈顶，调用越深栈帧越多]]

*图：函数调用时栈帧逐个叠加；栈从高地址向低地址增长。图源：Wikimedia Commons，Alhadis / Agateller，公有领域。*

中断入口已经压入一个异常栈帧，ISR 再调用回调、回调再调库函数时，栈会继续叠加。用 `-fstack-usage` 估算最坏路径，状态机处理里不要通过函数指针递归。

> **简单说**：每次函数调用都会在栈上放一个"便签"，记着返回地址和局部变量；调用一层层嵌套，便签就一层层叠上去。中断里再调回调会额外叠几层，栈小的时候要格外小心。

Cortex-M 的向量表本身就是一个按异常编号排列的函数地址表：第 0 项是初始主栈指针（MSP）的数值，第 1 项起才是处理函数地址。启动流程和向量表布局见 [[c-build-link-startup]]。

## 六、常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 调用函数指针直接 HardFault | 指针为 `NULL`、指向失效地址、函数原型不匹配 | 判空；确认签名一致 |
| 回调写到已失效的变量 | 注册了局部变量地址作为 `ctx` | `ctx` 用静态对象或调用者持有的对象 |
| 回调偶尔读到一半新一半旧 | ISR 写、主循环读，缺少同步 | 环形缓冲、临界区或原子发布 |
| 中断里调回调后系统卡死 | 回调在中断上下文调用阻塞/睡眠 API | 中断只入队，主循环处理 |
| 加命令后不生效 | 表长算错或表在运行时生成 | `sizeof` 算表长，表放 `static const` |
| 状态处理递归导致栈溢出 | 在状态函数里再次调用分发函数 | 事件入队，外层统一分发 |

## 参考

- cppreference：指针（指向函数的指针）与函数声明 — https://en.cppreference.com/w/c/language/pointer#Pointers_to_functions 、https://en.cppreference.com/w/c/language/function
- Arm：AAPCS32 过程调用标准 — https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst
- GCC 文档：函数属性 — https://gcc.gnu.org/onlinedocs/gcc/Function-Attributes.html
- SEI CERT C Coding Standard（EXP、MSC 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
