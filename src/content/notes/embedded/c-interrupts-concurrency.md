---
title: '嵌入式C中断、并发与可重入'
description: ''
pubDate: '2026-12-17 14:00:00'
category: 'embedded'
tags: ['C语言', '中断', '并发', '可重入', 'Cortex-M', '原子操作']
---

## 引言

裸机程序看起来是单线程的：`main` 里一个 `while (1)` 循环，顺序执行。实际上 CPU 随时可能被外设中断打断，跳到中断服务函数（ISR）执行一段代码再返回；RTOS 下还有多个任务在同一颗核上切换，每个任务都以为自己独占 CPU。这些执行流共享内存、全局变量和外设寄存器，没有协调就会互相踩数据。

嵌入式并发问题常表现为"偶尔少计一个数"、"结构体一半新一半旧"、"测试时正常，现场跑几天后死机"，很少直接以随机崩溃的形式出现。原因多在代码违反了 C 语言的内存规则，算法本身通常没有问题。本文从 Cortex-M 的异常硬件机制讲起，梳理 `volatile`、原子操作、临界区、内存屏障的正确用法，再落到中断与主循环之间的数据交接和可重入函数设计。

## 一、Cortex-M 的异常与中断机制

Cortex-M 把中断和系统异常统一编号。以 Cortex-M4 为例：

| 异常号 | 名称 | 说明 |
| --- | --- | --- |
| 1 | Reset | 上电/复位入口 |
| 2 | NMI | 不可屏蔽中断 |
| 3 | HardFault | 兜底的严重错误 |
| 4 | MemManage | MPU 访问违规 |
| 5 | BusFault | 总线错误 |
| 6 | UsageFault | 未定义指令、非对齐访问（未使能时）等 |
| 11 | SVCall | 系统服务调用，RTOS 常用 |
| 12 | DebugMonitor | 调试异常 |
| 14 | PendSV | 可挂起的系统调用，FreeRTOS 任务切换用 |
| 15 | SysTick | 系统节拍定时器，RTOS 时基 |
| 16 起 | 外部中断 IRQ0… | 外设中断，编号和数量随芯片不同 |

16 个系统异常在向量表中的位置固定，具体向量表布局与启动流程见 [[c-build-link-startup]]。

### 异常入口压栈

中断发生时硬件自动完成上下文保存：把被打断代码的 `R0`–`R3`、`R12`、`LR`、`PC`、`xPSR` 压入当前栈，然后从向量表取出处理函数地址跳转。Cortex-M4 带浮点单元时，如果当前上下文使用了浮点寄存器，还会把 `S0`–`S15`、`FPSCR` 等压栈，形成扩展栈帧：

![[c-exception-stack-frame.webp|Cortex-M4 异常栈帧布局（PM0214 Figure 12）：左侧为带浮点存储的扩展帧（额外保存 S0–S15、FPSCR），右侧为不带浮点存储的基本帧，栈指针指向最低地址处的 R0]]

*图：异常入口硬件自动压入的栈帧。基本帧包含 8 个字（R0–R3、R12、LR、PC、xPSR）；FPU 被使用时扩展帧还会保存 S0–S15、FPSCR 等。栈指针在压栈完成后指向栈帧的最低地址（R0 处）。图源：STMicroelectronics PM0214 Rev 10，Figure 12。*

异常入口时处理器把返回信息编码进 `LR`（称为 `EXC_RETURN`），其中：

- bit 2 表示使用哪个栈指针返回：0 为主栈 MSP，1 为进程栈 PSP；
- bit 4 表示栈帧类型：1 为基本帧，0 为带浮点的扩展帧。

调试 HardFault 时需要用这两个属性找到真正出错的栈帧，详见 [[c-optimization-debugging]]。

中断返回时，硬件自动出栈恢复现场。Cortex-M 还支持**尾链**（tail-chaining）：一个中断处理结束时如果有另一个挂起中断，跳过出栈再入栈，直接进入下一个处理函数；**晚到**（late-arriving）则允许更高优先级中断在压栈过程中插队。这些机制降低了连续中断的延迟，也意味着中断处理的耗时直接影响系统响应。

## 二、NVIC、优先级与嵌套

每个外部中断在 NVIC 中有一个优先级字段。PM0214 的 NVIC 优先级寄存器映射图说明了这些字段在 `NVIC_IPRx` 寄存器里的排布：

![[c-nvic-priority.webp|NVIC_IPRx 寄存器中的优先级字段映射（PM0214 Figure 19）：每个外部中断占一个 8 位 IP 字段，每个 32 位寄存器包含 4 个中断的优先级字段]]

*图：Cortex-M4 的 NVIC_IPRx 寄存器：每个外部中断有 8 位优先级字段 IP[N]，按字节可访问。芯片实际实现了高位中的几位（STM32 常见为 4 位，即 16 级优先级），具体见芯片手册。图源：STMicroelectronics PM0214 Rev 10，Figure 19。*

优先级数值越小，逻辑优先级越高。Cortex-M 把所有优先级位分为组优先级（preemption priority）和子优先级（subpriority）：

- 只有**组优先级更高**的中断才能抢占正在执行的 ISR，形成嵌套；
- 同组优先级之间不会互相抢占，子优先级只在多个中断同时挂起时决定谁先执行；
- 复位默认值、优先级分组通过 `NVIC_SetPriority`、`NVIC_SetPriorityGrouping` 等 CMSIS 接口或直接写 `SCB->AIRCR` 配置。

实际项目里把优先级规划成几档并写在文档里：故障处理最高，系统节拍/PendSV 高于普通外设，慢速通信外设最低；避免出现"高优先级中断里调用了依赖低优先级中断数据"的倒挂。NVIC 的更多基础配置（使能、挂起、清除）可参考 [[mcu-timer-interrupt]] 和 [[mcu-gpio]] 中的中断实例。

RTOS 下还有个额外约束：FreeRTOS 要求调用 `...FromISR` API 的中断优先级数值不能高于 `configMAX_SYSCALL_INTERRUPT_PRIORITY`（即逻辑优先级低于或等于该阈值），否则临界区无法屏蔽它，会破坏内核数据结构。这个配置在 [[freertos-config-tasks]] 中有说明。

## 三、共享变量与 volatile 的边界

ISR 和主循环共享变量时，第一个要求是 `volatile`：编译器不知道变量会被异步修改，没有 `volatile` 就可能把循环里的读提到循环外，或者把多次写合并。

```c
static volatile bool     g_rx_done;
static volatile uint32_t g_tick_count;

void EXTI0_IRQHandler(void)
{
    clear_exti_pending();
    g_rx_done = true;
}

void SysTick_Handler(void)
{
    g_tick_count++;
}

int main(void)
{
    while (!g_rx_done) {
        /* 等待外部事件 */
    }
    /* ... */
}
```

但 `volatile` 只解决"可见性"，不解决"原子性"和"顺序性"：

- `g_tick_count++` 是读、加、写三步。主循环如果也写 `g_tick_count`，两个执行流的更新会互相覆盖。
- 32 位对齐读写在 Cortex-M 上通常由单条 `LDR`/`STR` 完成，但 C 标准不保证 `volatile` 访问原子，编译器也不会阻止多字节对象的撕裂读。
- `volatile` 不保证多个变量之间的先后顺序，也不保证与外设/DMA 之间的可见性顺序。

### 何时其实不需要关中断

判断依据是数据宽度和访问模式：

- 只有 **ISR 写、主循环只读一个对齐的 32 位或更窄整数**，并且主循环不需要"读-改-写"，通常不需要临界区；`volatile` 保证每次都从内存读，单次对齐访问在 Cortex-M 上是原子的。
- **两边都会写**，或者需要 **读-改-写**（`++`、`|=`、掩码更新），或者对象 **大于一个字**（64 位时间戳、结构体、字符串），就必须使用临界区、原子操作或设计成单写者模型。

`volatile` 常见误用：

| 写法 | 问题 |
| --- | --- |
| `volatile uint32_t g_counter;` 两边都 `g_counter++` | 非原子读-改-写，会丢更新 |
| `volatile struct state g_state;` 主循环整体赋值 | 可能逐成员复制，读到混合状态 |
| `volatile bool g_flag;` 用 `if (g_flag) { g_flag = false; ... }` 交接所有权 | 检查和清除之间若被中断写入新事件，会丢失事件 |
| 在中断里用 `printf` 打印 `volatile` 数据 | `printf` 通常不可重入且可能阻塞，中断里不能用 |
| 认为 `volatile` 能替代锁或原子操作 | 它只禁止优化，不提供互斥与内存序 |

## 四、临界区与原子操作

### 关中断临界区

最简单的互斥方式是短暂关闭中断：

```c
static inline uint32_t critical_enter(void)
{
    uint32_t primask = __get_PRIMASK();
    __disable_irq();            /* 置位 PRIMASK，屏蔽可配置中断（NMI/HardFault 除外） */
    return primask;
}

static inline void critical_exit(uint32_t primask)
{
    __set_PRIMASK(primask);     /* 恢复进入前的状态，避免破坏嵌套 */
}
```

使用要点：

- 一定要保存并恢复 `PRIMASK`，不要直接 `__enable_irq()`；如果函数被调用时本来处于关中断状态，直接开中断会破坏调用者。
- 临界区要尽可能短：只包住几条变量读写，不要把函数调用、循环等待、外设操作放进去，否则中断延迟和抖动都会变大。
- 如果只需要屏蔽低于某个优先级的中断，可以用 `BASEPRI`（ARMv7-M 支持，Cortex-M0 不支持）；RTOS 内核正是用 `BASEPRI` 实现临界区，避免把整个中断延迟拉到最大。
- FreeRTOS 任务里用 `taskENTER_CRITICAL()` / `taskEXIT_CRITICAL()`，ISR 里用 `portSET_INTERRUPT_MASK_FROM_ISR()` / `portCLEAR_INTERRUPT_MASK_FROM_ISR()`，不要和裸机 `__disable_irq()` 混用后忘记恢复。

### C11 原子类型

`<stdatomic.h>` 提供原子整型、原子标志和内存序，适合单变量同步，不需要手动关中断：

```c
#include <stdatomic.h>
#include <stdbool.h>

static atomic_bool     g_ready;
static atomic_uint     g_event_count;

/* 在 ISR 中发布一个事件 */
void ISR(void)
{
    atomic_fetch_add_explicit(&g_event_count, 1u, memory_order_relaxed);
    atomic_store_explicit(&g_ready, true, memory_order_release);
}

/* 在主循环中等待并消费 */
void process(void)
{
    if (atomic_load_explicit(&g_ready, memory_order_acquire)) {
        unsigned n = atomic_load_explicit(&g_event_count, memory_order_relaxed);
        atomic_store_explicit(&g_ready, false, memory_order_release);
        /* 使用 n */
    }
}
```

`memory_order_relaxed` 只保证该操作的原子性，不建立跨变量的先后关系；`release` 保证它之前的写操作对之后做 `acquire` 读的执行流可见，`acquire` 与之配对。Cortex-M 上编译器会把原子读写映射到普通访问加必要的屏障，把原子读-改-写映射为独占访问序列或库函数。

需要注意：

- 不是所有类型在所有目标上都是无锁的。`atomic_is_lock_free(&obj)` 可以查询；64 位原子在 32 位 MCU 上可能需要库实现，库实现可能关中断或调用外部函数。
- 中断上下文不能调用可能阻塞的原子库函数。用之前检查生成的汇编或链接 map，确认没有意外引入库调用；如果平台不支持无锁原子，改用临界区。
- `volatile` 和 `_Atomic` 不要重复叠加；原子类型本身已包含防止某些优化的语义。

### 内存屏障

有些顺序关系编译器或 CPU 不会自动保证，需要显式屏障：

| 屏障 | 作用 | 典型场景 |
| --- | --- | --- |
| `__DMB()` | 数据内存屏障：保证屏障之前的内存访问对其它观察者先于之后的访问完成 | 多主设备共享内存、DMA 描述符发布 |
| `__DSB()` | 数据同步屏障：等待之前的内存访问实际完成 | 写完外设配置寄存器后、cache 维护后、修改系统控制寄存器前后 |
| `__ISB()` | 指令同步屏障：清空流水线，让后面的指令取到新状态 | 修改 `VTOR`、MPU、cache 控制寄存器后 |
| `__asm__ volatile("" ::: "memory")` | 编译器屏障：只阻止编译器跨越重排，不生成 CPU 指令 | 与 `volatile` 配合保护共享缓冲区顺序 |

普通外设寄存器在 Cortex-M 上属于 Device 内存类型，访问本身有序，编译器用 `volatile` 控制即可；涉及 DMA、多主设备、cache 或自修改代码时，按芯片手册插入对应屏障。

## 五、中断与主循环的数据交接

### 环形缓冲区

中断里收到一个字节就唤醒主循环处理，是最常见的生产者-消费者场景。用环形缓冲区可以避免轮询和全局大数组：

![[c-circular-buffer.webp|环形缓冲区：数据从槽 5 的 START 位置开始依次写入，绕过物理末尾后继续写到槽 6–B，END 指向槽 B，表示逻辑队列跨越了数组末端]]

*图：环形缓冲区：逻辑顺序从 START 指向的槽 5 开始，依次经过 6、7、8、9、A、B 到 END，物理存储是定长数组，读写都通过回绕的下标完成。图源：Wikimedia Commons，Cburnett，CC BY-SA 3.0。*

单生产者（ISR）、单消费者（主循环）的无锁实现只需要一对自由递增的索引：

```c
#include <stdbool.h>
#include <stdint.h>

#define RB_SIZE 64u

/* 缓冲区容量必须是 2 的幂，下标用 & (RB_SIZE - 1) 回绕 */
_Static_assert((RB_SIZE & (RB_SIZE - 1u)) == 0u, "RB_SIZE must be power of two");

static volatile uint8_t  s_rb[RB_SIZE];
static volatile uint32_t s_head;  /* 生产者（ISR）写，消费者读 */
static volatile uint32_t s_tail;  /* 消费者（主循环）写，生产者读 */

/* 只能在 ISR 中调用：写入一个字节 */
bool rb_push_from_isr(uint8_t byte)
{
    uint32_t head = s_head;
    uint32_t tail = s_tail;

    if ((uint32_t)(head - tail) >= RB_SIZE) {
        return false;               /* 满：丢弃或置溢出标志 */
    }
    s_rb[head & (RB_SIZE - 1u)] = byte;
    __asm__ volatile("" ::: "memory");   /* 确保数据先写入再发布 head */
    s_head = head + 1u;
    return true;
}

/* 只能在主循环中调用：取出一个字节 */
bool rb_pop(uint8_t *out)
{
    uint32_t tail = s_tail;
    uint32_t head = s_head;

    if (tail == head) {
        return false;               /* 空 */
    }
    *out = s_rb[tail & (RB_SIZE - 1u)];
    s_tail = tail + 1u;
    return true;
}
```

设计要点：

- 生产者只改 `s_head`，消费者只改 `s_tail`，不需要临界区；无符号递减差值 `head - tail` 在索引回绕时依然正确。
- 缓冲区元素用 `volatile` 声明，发布 `s_head` 前插入编译器屏障，避免数据写入被排到索引更新之后。
- 队列满时要有明确策略：丢弃新数据、丢弃旧数据（覆盖）或置溢出计数，不能悄悄吞掉。
- 如果芯片有数据 cache 或缓冲区交给 DMA，还要做 cache 维护和硬件内存屏障（见 [[mcu-dma]]）。

### 双缓冲与队列

- **双缓冲（ping-pong）**：两块等大缓冲区，DMA 在写其中一块时 CPU 处理另一块，适合 ADC 连续采样、音频/波形流。切换由半传输/传输完成中断触发。
- **RTOS 队列/信号量**：FreeRTOS 的 Queue、Task Notification、Stream Buffer 已经封装好临界区和任务唤醒；中断里必须用 `...FromISR` 版本，并在退出中断前按需 `portYIELD_FROM_ISR`。详见 [[freertos-queue-notify]] 与 [[freertos-semaphore-callback]]。

## 六、可重入与线程安全

两个相关但不同的概念：

- **可重入（reentrant）**：函数执行到一半被再次调用（更高优先级中断抢占、递归、任务切换），前后两次调用都能正确完成。
- **线程安全（thread-safe）**：多个线程/任务并发调用同一函数或共享数据时，不会产生数据竞争或损坏。

一个函数可以线程安全但不可重入（例如用互斥锁保护共享状态，递归调用同一锁会死锁），也可以可重入但线程不安全（只使用局部变量和参数，但访问的外设寄存器不是共享安全的）。

### 不可重入函数从哪来

判断一个函数能不能在中断里或递归中安全调用，看它是否：

1. 读写 `static` 局部变量或全局变量（例如保存解析状态的 `static` 缓冲）。
2. 调用不可重入的库函数：`strtok`、`rand`/`srand`、`localtime`、`asctime`、`strerror`、`getenv` 等。
3. 使用 `malloc`/`free`：堆管理器内部有全局状态；在 ISR 中调用可能和主循环正在进行的分配冲突，且耗时不可控。
4. 调用带锁或会睡眠的 `stdio` 函数：`printf`/`sprintf` 在 newlib 等库中可能依赖锁、locale 和堆；中断里调用既可能阻塞又可能重入。
5. 操作共享外设：即使代码可重入，同一时间两个执行流都配置同一个 SPI 寄存器也会互相破坏，需要锁或把请求集中到一个执行流。

### ISR 可调用的函数

给中断上下文写代码时，建立一个明确的"ISR-safe"白名单：

- 纯计算函数：只读写参数、局部变量和 `const` 数据，不碰全局可变状态。
- 简单访问函数：读一个对齐的 32 位状态变量、写一个环形缓冲区。
- 项目自己实现的轻量工具：无锁、无堆、无阻塞、无 `printf`。

反过来，解析协议、写 Flash、浮点格式化、调用 RTOS 任务 API 等操作放到主循环或任务里，由 ISR 发事件唤醒。这样中断延迟可预测，可重入范围也容易审查。

### 把状态装进上下文

消除不可重入最直接的办法是去掉 `static` 可变状态，把状态作为参数传进来：

```c
/* 不可重入：每次调用共享 s_index */
static size_t s_index;

size_t parse_frame(const uint8_t *buf, size_t len)
{
    /* ... 修改 s_index ... */
    return s_index;
}

/* 可重入：状态由调用者持有 */
typedef struct {
    size_t index;
} frame_parser_t;

size_t parse_frame_reentrant(frame_parser_t *p, const uint8_t *buf, size_t len)
{
    /* ... 只修改 p->index ... */
    return p->index;
}
```

同样的原则适用于驱动：把设备句柄/上下文显式传给每个 API，而不是依赖全局单例；如果确实只有一个实例，也便于主机端单元测试创建多个上下文并发测试。

## 七、常见竞态与修复

| 现象 | 发生的竞态 | 修复 |
| --- | --- | --- |
| 计数偶尔少 1 | 主循环和 ISR 都执行 `counter++` | 临界区、`atomic_fetch_add` 或只让一个执行流写 |
| 64 位时间戳前后不一致 | 两条 32 位加载之间被中断修改 | 关中断读两个半字，或用 `atomic_uint_least64_t`（确认无锁） |
| 唤醒标志刚清就丢失新事件 | 主循环 `if (flag) { flag = 0; ... }` 期间 ISR 置位 | 中断里只入队，主循环取队列；或使用计数信号量 |
| 主循环处理到一半的缓冲区被 DMA 覆盖 | 缓冲区所有权没有交接 | 双缓冲 + 完成中断切换；处理前 invalidate cache |
| 外设状态机偶发乱 | ISR 和主循环同时配置同一外设 | 外设访问集中到一个执行流，或用互斥 |
| 中断日志偶尔死机 | ISR 里调用 `printf`/不可重入库函数 | 中断只存事件，主循环输出 |
| 临界区嵌套后中断意外全开 | 内层直接 `__enable_irq()` | `PRIMASK` 保存/恢复配对 |
| 换到 RTOS 后中断里调用 API 异常 | 用了非 `FromISR` 版本或优先级过高 | 用 `...FromISR`，检查 `configMAX_SYSCALL_INTERRUPT_PRIORITY` |

## 八、参考

- STMicroelectronics：PM0214 Cortex-M4 编程手册（异常模型、NVIC、优先级分组、栈帧） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- Arm：Armv7-M Architecture Reference Manual（异常、独占访问、屏障指令） — https://developer.arm.com/documentation/ddi0403/latest/
- cppreference：`<stdatomic.h>` 与内存序 — https://en.cppreference.com/w/c/atomic 、https://en.cppreference.com/w/c/atomic/memory_order
- FreeRTOS 官方文档：中断管理、队列、任务通知、信号量 — https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/02-Queues-mutexes-and-semaphores 、https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/03-Direct-to-task-notifications/00-Task-notifications
- Arm：CMSIS 内核头文件（`__disable_irq`、`__DMB`、`__DSB`、`__ISB`、NVIC 接口） — https://github.com/ARM-software/CMSIS_5
- SEI CERT C Coding Standard（CON、SIG、MSC 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
