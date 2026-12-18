---
title: '嵌入式C中断、并发与可重入'
description: ''
pubDate: '2026-12-17 14:00:00'
category: 'embedded'
tags: ['C语言', '中断', '并发', '可重入', 'Cortex-M', '原子操作']
---

## 引言

裸机程序看起来是单线程的，但 CPU 随时会被中断打断，跳到 ISR 执行再返回；RTOS 下还有多个任务共享同一颗核。它们共享全局变量、外设寄存器和缓冲区，没有同步就会出现"偶尔少计一个数"、"结构体一半新一半旧"、"测试正常、现场跑几天死机"这类问题。

现代 HAL 和 RTOS 封装了中断注册、队列和互斥锁，但 ISR 里能做什么、共享变量要不要加 `volatile`、什么时候需要临界区，仍然需要写代码的人判断。

> **简单说**：中断就是硬件突然按了一下"暂停键"，CPU 放下手头的事去执行 ISR，执行完再回到原处。ISR 要像处理前台事件一样快进快出，重活留给主循环或任务。

## 一、ISR 编写规则

中断服务函数的原则是短、快、可预测：

- 只做必要的硬件处理：清中断标志、读/写数据寄存器、把数据放入环形缓冲区或队列、通知任务。
- 不阻塞、不延时、不等待外设；耗时解析、Flash 写入、日志格式化放到主循环或任务里。
- 不调用不可重入函数：`printf`/`sprintf`、`malloc`/`free`、`strtok`、`rand`、`localtime` 等。
- RTOS 下只能调用带 `FromISR` 后缀的 API，并在退出中断前按需 `portYIELD_FROM_ISR`。中断优先级不能高于 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 对应的逻辑优先级，配置见 [[freertos-config-tasks]]。
- 清中断标志的写法以参考手册为准，有些是写 1 清零，有些是写 0 清零（见 [[c-bitops-registers]]）。

Cortex-M 的 NVIC 中，优先级数值越小，逻辑优先级越高；高优先级中断可以抢占低优先级 ISR。RTOS 中 PendSV 和 SysTick 的优先级安排、临界区实现都与这一点相关。定时器中断的配置见 [[mcu-timer-interrupt]]。

## 二、共享变量与 volatile

ISR 和主循环共享变量时，必须加 `volatile`，否则编译器可能把循环里的读取提到循环外：

```c
static volatile bool     g_rx_done;
static volatile uint32_t g_tick_count;

void EXTI0_IRQHandler(void)
{
    clear_exti_pending();
    g_rx_done = true;
}

int main(void)
{
    while (!g_rx_done) { }
    process_rx();
}
```

`volatile` 只保证"每次都真实访问内存"，不保证原子性和顺序性：

- `g_tick_count++` 是读-加-写三步，主循环和中断都写会丢更新。
- 多字节对象（64 位时间戳、结构体）可能被读到一半新一半旧。
- `volatile` 不阻止非 volatile 访问的重排，也不替代临界区或原子类型。

> **简单说**：`volatile` 让主循环每次都重新去看一眼变量，但它不能阻止中断在主循环"读-改-写"的中间插进来。只要两边都会改同一个数据，或者一次操作要分好几步，就需要临界区或原子操作。

实际判断：

| 场景 | 是否需要额外同步 |
| --- | --- |
| ISR 写、主循环只读一个对齐的 32 位或更窄整数 | 通常只需 `volatile`；Cortex-M 上单次对齐访问是原子的 |
| 两边都会写，或需要 `++`/`|=` 等读-改-写 | 需要临界区、C11 原子或硬件原子操作 |
| 对象大于一个字（结构体、64 位值） | 需要临界区、队列或双缓冲 |
| ISR 置位、主循环"检查并清除" | 检查与清除之间可能丢新事件，改用计数信号量/队列 |

## 三、临界区与原子操作

### 关中断临界区

最直接的互斥方式是短暂关闭中断，并保存/恢复进入前的状态：

```c
static inline uint32_t critical_enter(void)
{
    uint32_t primask = __get_PRIMASK();
    __disable_irq();
    return primask;
}

static inline void critical_exit(uint32_t primask)
{
    __set_PRIMASK(primask);   /* 恢复原状态，避免破坏嵌套 */
}
```

临界区只包住几条变量读写，不要把函数调用、循环等待或外设操作放进去。FreeRTOS 任务里用 `taskENTER_CRITICAL()` / `taskEXIT_CRITICAL()`，ISR 里用 `portSET_INTERRUPT_MASK_FROM_ISR()` / `portCLEAR_INTERRUPT_MASK_FROM_ISR()`。

> **简单说**：关中断就像暂时把门反锁，保证这段代码不被打断；进入前记住门原来是开是关，出来时恢复原样，避免把调用者本来关着的门又打开。

### C11 原子类型

单变量同步可以用 `<stdatomic.h>`，不必手动关中断：

```c
#include <stdatomic.h>

static atomic_bool g_ready;
static atomic_uint g_event_count;

void ISR(void)
{
    atomic_fetch_add_explicit(&g_event_count, 1u, memory_order_relaxed);
    atomic_store_explicit(&g_ready, true, memory_order_release);
}

void process(void)
{
    if (atomic_load_explicit(&g_ready, memory_order_acquire)) {
        unsigned n = atomic_load_explicit(&g_event_count, memory_order_relaxed);
        atomic_store_explicit(&g_ready, false, memory_order_release);
        (void)n;
    }
}
```

`memory_order_relaxed` 只保证原子性；`release`/`acquire` 成对使用，保证发布前的写对读取方可见。使用前确认目标平台对这些类型是无锁的（`atomic_is_lock_free`，或看 map/反汇编是否引入了库调用）；中断上下文不能调用可能阻塞的库实现。

> **简单说**：`relaxed` 只管"这一个变量操作不会被打断"；`release`/`acquire` 还额外保证"我在发布前写好的其它数据，对方看到标志后也能看到"。

### 内存屏障

涉及 DMA、cache 或多主设备时，编译器屏障和硬件屏障可能要用到：

| 屏障 | 作用 |
| --- | --- |
| `__asm__ volatile("" ::: "memory")` | 编译器屏障，只阻止编译重排 |
| `__DMB()` | 数据内存屏障，保证之前的内存访问先于之后的访问 |
| `__DSB()` | 等待之前的内存访问完成（写完外设配置、cache 维护后） |
| `__ISB()` | 清空流水线（修改 VTOR、MPU、cache 控制寄存器后） |

普通外设寄存器用 `volatile` 即可；DMA 缓冲区的 cache 一致性处理见 [[mcu-dma]]。

## 四、ISR 与主循环的数据交接

### 环形缓冲区

中断收一个字节就唤醒主循环处理，是典型的单生产者-单消费者场景。用定长环形缓冲区，不需要临界区：

![[c-circular-buffer.webp|环形缓冲区：数据从槽 5 的 START 位置开始依次写入，绕过物理末尾后继续写到槽 6–B，END 指向槽 B，表示逻辑队列跨越了数组末端]]

*图：环形缓冲区：逻辑顺序从 START 指向的槽 5 开始，依次经过 6、7、8、9、A、B 到 END，物理存储是定长数组，读写通过回绕下标完成。图源：Wikimedia Commons，Cburnett，CC BY-SA 3.0。*

```c
#include <stdbool.h>
#include <stdint.h>

#define RB_SIZE 64u
_Static_assert((RB_SIZE & (RB_SIZE - 1u)) == 0u, "RB_SIZE must be power of two");

static volatile uint8_t  s_rb[RB_SIZE];
static volatile uint32_t s_head;  /* ISR 写 */
static volatile uint32_t s_tail;  /* 主循环写 */

bool rb_push_from_isr(uint8_t byte)
{
    uint32_t head = s_head;
    if ((uint32_t)(head - s_tail) >= RB_SIZE) {
        return false;             /* 满：丢弃或置溢出标志 */
    }
    s_rb[head & (RB_SIZE - 1u)] = byte;
    __asm__ volatile("" ::: "memory");
    s_head = head + 1u;
    return true;
}

bool rb_pop(uint8_t *out)
{
    uint32_t tail = s_tail;
    if (tail == s_head) {
        return false;             /* 空 */
    }
    *out = s_rb[tail & (RB_SIZE - 1u)];
    s_tail = tail + 1u;
    return true;
}
```

要点：生产者只改 `s_head`、消费者只改 `s_tail`；缓冲区元素加 `volatile` 并在发布索引前插入编译器屏障；满队列要有明确策略。如果有多个生产者或涉及 DMA/cache，需要加锁或换用 RTOS 队列。

> **简单说**：`s_head` 是"写到哪了"，`s_tail` 是"读到哪了"，两个数字一直递增，用 `& (RB_SIZE - 1)` 取余让下标在数组里绕圈。ISR 只动 `s_head`，主循环只动 `s_tail`，各管各的所以不用加锁。

### RTOS 队列与信号量

FreeRTOS 的队列、任务通知和信号量已经处理了临界区和任务唤醒，中断里使用 `...FromISR` 版本即可，见 [[freertos-queue-notify]] 和 [[freertos-semaphore-callback]]。DMA 连续采样可用双缓冲（ping-pong），切换由半传输/传输完成中断触发。

## 五、可重入

**可重入**指函数执行到一半被再次调用（中断抢占、递归、任务切换）时两次调用都能正确完成；**线程安全**指多任务并发调用同一函数或共享数据时不损坏。

> **简单说**：可重入就是"函数执行到一半被再次调用也不会乱"。如果函数靠 `static` 变量记进度，两次调用会互相踩；把进度放到调用者传进来的结构体里，每次调用各用各的就不会乱。

不可重入的来源：

- 函数内部使用 `static` 局部变量或全局可变状态保存解析进度。
- 调用不可重入的库函数（`strtok`、`rand`、`localtime`、`strerror` 等）。
- 使用 `malloc/free` 或带锁的 `stdio` 函数。
- 操作共享外设，即使代码本身可重入，两个上下文同时配置同一个 SPI/I2C 外设也会冲突。

ISR 可调用的函数保持在明确的白名单内：纯计算函数、只读写参数和 `const` 数据的函数、简单的无锁缓冲区访问。消除不可重入最直接的办法是把状态改为调用者传入的上下文：

```c
typedef struct {
    size_t index;
} frame_parser_t;

size_t parse_frame(frame_parser_t *p, const uint8_t *buf, size_t len)
{
    /* 只修改 p->index，不使用 static 状态 */
    (void)buf; (void)len;
    return p->index;
}
```

## 六、常见竞态与修复

| 现象 | 竞态 | 修复 |
| --- | --- | --- |
| 计数偶尔少 1 | 主循环和 ISR 都 `counter++` | 临界区、`atomic_fetch_add` 或单写者 |
| 64 位时间戳前后不一致 | 两次 32 位加载之间被中断修改 | 关中断读取或确认无锁原子类型 |
| 标志刚清就丢新事件 | 检查与清除之间 ISR 再次置位 | 中断入队，主循环取队列；或计数信号量 |
| 缓冲区被 DMA 覆盖 | 缓冲区所有权没有交接 | 双缓冲 + 完成中断切换；cache 维护 |
| 外设状态偶发乱 | 多个上下文同时配置同一外设 | 外设访问集中到一个执行流或加互斥 |
| 中断里日志偶尔死机 | ISR 调用 `printf`/不可重入库函数 | 中断只存事件，主循环输出 |
| 临界区嵌套后中断全开 | 内层直接 `__enable_irq()` | 保存/恢复 `PRIMASK` 配对 |
| RTOS 中断里调用 API 异常 | 用了非 `FromISR` 版本或优先级过高 | 用 `...FromISR`，检查优先级配置 |

## 参考

- STMicroelectronics：PM0214 Cortex-M4 编程手册（异常、NVIC、优先级） — https://www.st.com/resource/en/programming_manual/pm0214-stm32f405415-stm32f407417-stm32f427437-stm32f429439-and-stm32f446xx-stm32f469xi-stm32f479xi-advanced-armbased-32bit-mcus-stmicroelectronics.pdf
- cppreference：`<stdatomic.h>` 与内存序 — https://en.cppreference.com/w/c/atomic 、https://en.cppreference.com/w/c/atomic/memory_order
- FreeRTOS 官方文档：队列、任务通知、信号量 — https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/02-Queues-mutexes-and-semaphores 、https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/03-Direct-to-task-notifications/00-Task-notifications
- Arm CMSIS 内核头文件（`__disable_irq`、`__DMB`、`__DSB`、`__ISB`） — https://github.com/ARM-software/CMSIS_5
- SEI CERT C Coding Standard（CON、SIG、MSC 系列） — https://wiki.sei.cmu.edu/confluence/display/c/SEI+CERT+C+Coding+Standard
