---
title: SubmissionPublisher 源码分析
date: 2026-09-17
tags:
  - java
  - jdk-source
  - reactive
aliases:
  - SubmissionPublisher
---

# SubmissionPublisher 源码分析

`java.util.concurrent.SubmissionPublisher` 是 JDK 提供的 `Flow.Publisher` 实现，支持多个订阅者，每个订阅者独立维护 demand 和缓冲区。

---

## 一、成员变量

### 类级别变量

```java
public class SubmissionPublisher<T> implements Publisher<T>, AutoCloseable {
    // 缓冲区相关
    static final int BUFFER_CAPACITY_LIMIT = 1 << 30;  // 最大缓冲区容量（1GB）
    static final int INITIAL_CAPACITY = 32;             // 初始缓冲区大小

    // 订阅者链表
    BufferedSubscription<T> clients;          // 链表头，串所有订阅者

    // 锁和状态
    final ReentrantLock lock;                 // 多线程发布时的锁
    volatile boolean closed;                 // 是否已关闭
    boolean subscribed;                       // 是否有过订阅者
    Thread owner;                             // 第一个订阅者的线程（用于优化）
    volatile Throwable closedException;       // closeExceptionally 的异常

    // 订阅者创建参数
    final Executor executor;                  // 异步执行器
    final BiConsumer<? super Subscriber<? super T>, ? super Throwable> onNextHandler;  // onNext 异常处理器
    final int maxBufferCapacity;              // 每个订阅者的最大缓冲区
}
```

### 变量说明

| 变量 | 类型 | 说明 |
|------|------|------|
| `clients` | `BufferedSubscription<T>` | 订阅者链表头。每个订阅者是一个节点，通过 `next` 字段串联 |
| `lock` | `ReentrantLock` | 多线程发布时的互斥锁，保证同一时刻只有一个线程在发布 |
| `closed` | `volatile boolean` | 是否已关闭。关闭后不再接受新订阅和新数据 |
| `owner` | `Thread` | 第一个调用 `subscribe()` 的线程。单线程发布时可以跳过一些 CAS 操作 |
| `executor` | `Executor` | 异步执行器，用于异步通知订阅者。默认是 `ForkJoinPool.asyncCommonPool()` |
| `onNextHandler` | `BiConsumer` | 订阅者的 `onNext` 抛异常时的处理器。可为 null |
| `maxBufferCapacity` | `int` | 每个订阅者的最大缓冲区容量，会向上取 2 的幂 |

---

## 二、方法

### 构造方法

```java
// 完整构造
public SubmissionPublisher(Executor executor, int maxBufferCapacity,
                           BiConsumer<? super Subscriber<? super T>, ? super Throwable> handler)

// 省略 handler
public SubmissionPublisher(Executor executor, int maxBufferCapacity)

// 默认构造：ForkJoinPool + 默认缓冲区大小
public SubmissionPublisher()
```

| 参数 | 说明 |
|------|------|
| `executor` | 异步通知订阅者的线程池 |
| `maxBufferCapacity` | 每个订阅者的缓冲区上限，向上取 2 的幂 |
| `handler` | `onNext` 异常处理器，可为 null |

### 核心发布方法

```java
// 推送数据，阻塞直到有空间
public int submit(T item)

// 推送数据，满了就丢弃，调用 onDrop 处理
public int offer(T item, BiPredicate<Subscriber<? super T>, ? super T> onDrop)

// 推送数据，满了等指定时间，超时再丢弃
public int offer(T item, long timeout, TimeUnit unit,
                 BiPredicate<Subscriber<? super T>, ? super T> onDrop)
```

| 方法 | 阻塞行为 | 返回值 |
|------|----------|--------|
| `submit` | 阻塞直到所有订阅者都有空间 | 最大 lag（未消费数） |
| `offer` (无超时) | 不阻塞，满了直接丢 | 负数 = 丢弃数量，正数 = lag |
| `offer` (有超时) | 等待指定时间 | 负数 = 丢弃数量，正数 = lag |

### 便捷消费方法

```java
// 简化订阅：用 Consumer 处理所有数据，返回 CompletableFuture
public CompletableFuture<Void> consume(Consumer<? super T> consumer)
```

内部创建 `ConsumerSubscriber`，自动 request(Long.MAX_VALUE)，处理完所有数据后 completes。

### 生命周期方法

```java
// 关闭，通知所有订阅者 onComplete
public void close()

// 异常关闭，通知所有订阅者 onError
public void closeExceptionally(Throwable error)

// 是否已关闭
public boolean isClosed()

// 获取关闭异常
public Throwable getClosedException()
```

### 状态查询

```java
// 是否有订阅者
public boolean hasSubscribers()

// 获取所有订阅者列表
public List<Subscriber<? super T>> getSubscribers()

// 估计最小 demand（所有订阅者中最小的 demand - lag）
public long estimateMinimumDemand()

// 估计最大 lag（所有订阅者中最大的已推送未消费数）
public int estimateMaximumLag()
```

| 方法 | 返回值 | 说明 |
|------|--------|------|
| `hasSubscribers()` | `boolean` | 是否有活跃订阅者 |
| `getSubscribers()` | `List` | 当前所有订阅者的列表副本 |
| `estimateMinimumDemand()` | `long` | 所有订阅者中最小的 `demand - lag`，即最慢的那个还要多少。0 表示没有订阅者 |
| `estimateMaximumLag()` | `int` | 所有订阅者中最大的 lag，即最快的生产者比最慢的消费者快多少 |

**注意：** 这些估算值用于监控，不适合同步控制，可能反映过时或不准确的状态。

---

## 三、内部类

### 3.1 BufferedSubscription

每个订阅者对应一个 `BufferedSubscription` 实例，维护独立的 demand 和缓冲区。

```java
@jdk.internal.vm.annotation.Contended  // 避免 false sharing
static final class BufferedSubscription<T>
    implements Subscription, ForkJoinPool.ManagedBlocker {
```

#### 成员变量

```java
// 缓冲区
int head;                          // 下一个读取位置（消费者用）
int tail;                          // 下一个写入位置（生产者用）
final int maxCapacity;             // 缓冲区最大容量
Object[] array;                    // 环形缓冲区

// 状态控制
volatile int ctl;                  // 原子状态标志位
volatile long demand;              // 未满足的请求数（背压核心）
volatile int waiting;              // 是否有生产者在等待

// 关联对象
final Subscriber<? super T> subscriber;  // 对应的订阅者
final BiConsumer<? super Subscriber<? super T>, ? super Throwable> onNextHandler;
Executor executor;                 // 执行器（出错后置 null）
volatile Thread waiter;            // 阻塞的生产者线程
Throwable pendingError;            // 待处理的异常

// 链表指针
BufferedSubscription<T> next;      // 下一个订阅者（publisher 维护）
BufferedSubscription<T> nextRetry; // 重试链表（publisher 维护）
```

#### ctl 状态位

```java
static final int CLOSED   = 0x01;  // 已关闭
static final int ACTIVE   = 0x02;  // 消费者任务保活标志
static final int REQS     = 0x04;  // 有未满足的 demand
static final int ERROR    = 0x08;  // 有待处理的 onError
static final int COMPLETE = 0x10;  // 有待处理的 onComplete
static final int RUN      = 0x20;  // 消费者任务正在运行或即将运行
static final int OPEN     = 0x40;  // 已调用过 onSubscribe
```

| 位 | 值 | 含义 |
|----|----|----|
| CLOSED | 0x01 | 已关闭，其他位忽略 |
| ACTIVE | 0x02 | 消费者任务保活，防止被回收 |
| REQS | 0x04 | demand > 0，有数据可消费 |
| ERROR | 0x08 | 有异常，触发 onError |
| COMPLETE | 0x10 | 流结束，触发 onComplete |
| RUN | 0x20 | 消费者任务正在运行 |
| OPEN | 0x40 | 已调用过 onSubscribe |

#### 核心方法

**offer：往缓冲区塞数据**

```java
final int offer(T item, boolean unowned) {
    Object[] a;
    int stat = 0, cap = ((a = array) == null) ? 0 : a.length;
    int t = tail, i = t & (cap - 1), n = t + 1 - head;
    if (cap > 0) {
        boolean added;
        if (n >= cap && cap < maxCapacity)  // 缓冲区满但还能扩容
            added = growAndOffer(item, a, t);
        else if (n >= cap || unowned)       // 缓冲区满或非所有者线程，用 CAS
            added = QA.compareAndSet(a, i, null, item);
        else {                              // 单线程，用 release 写
            QA.setRelease(a, i, item);
            added = true;
        }
        if (added) {
            tail = t + 1;
            stat = n;  // 返回当前 lag
        }
    }
    return startOnOffer(stat);  // 尝试启动消费者任务
}
```

**request：增加 demand**

```java
public final void request(long n) {
    if (n > 0L) {
        for (;;) {
            long p = demand, d = p + n;  // 饱和加法，防止溢出
            if (casDemand(p, d < p ? Long.MAX_VALUE : d))
                break;
        }
        startOnSignal(RUN | ACTIVE | REQS);  // 启动消费者任务
    }
    else
        onError(new IllegalArgumentException("non-positive subscription request"));
}
```

**consume：消费者循环**

```java
final void consume() {
    Subscriber<? super T> s;
    if ((s = subscriber) != null) {
        subscribeOnOpen(s);       // 首次调用 onSubscribe
        long d = demand;
        for (int h = head, t = tail;;) {
            int c, taken; boolean empty;
            if (((c = ctl) & ERROR) != 0) {
                closeOnError(s, null);  // 有异常，终止
                break;
            }
            else if ((taken = takeItems(s, d, h)) > 0) {
                head = h += taken;      // 消费了 taken 个
                d = subtractDemand(taken);  // demand 减去已消费的
            }
            else if ((d = demand) == 0L && (c & REQS) != 0)
                weakCasCtl(c, c & ~REQS);    // demand 耗尽，清除 REQS 标志
            else if (d != 0L && (c & REQS) == 0)
                weakCasCtl(c, c | REQS);     // 新 demand，设置 REQS 标志
            else if (t == (t = tail)) {      // 稳定性检查
                if ((empty = (t == h)) && (c & COMPLETE) != 0) {
                    closeOnComplete(s);      // 流结束
                    break;
                }
                else if (empty || d == 0L) {
                    int bit = ((c & ACTIVE) != 0) ? ACTIVE : RUN;
                    if (weakCasCtl(c, c & ~bit) && bit == RUN)
                        break;               // 退出消费者循环
                }
            }
        }
    }
}
```

**takeItems：批量消费**

```java
final int takeItems(Subscriber<? super T> s, long d, int h) {
    Object[] a;
    int k = 0, cap;
    if ((a = array) != null && (cap = a.length) > 0) {
        int m = cap - 1, b = (m >>> 3) + 1; // min(1, cap/8)，每次最多消费 1/8
        int n = (d < (long)b) ? (int)d : b;  // 取 demand 和 1/8 的较小值
        for (; k < n; ++h, ++k) {
            Object x = QA.getAndSet(a, h & m, null);  // 原子读取并置空
            if (waiting != 0)
                signalWaiter();  // 唤醒等待的生产者
            if (x == null)
                break;           // 缓冲区空了
            else if (!consumeNext(s, x))
                break;           // onNext 出错
        }
    }
    return k;
}
```

### 3.2 ConsumerTask

消费者任务，封装 `BufferedSubscription.consume()`，提交给 `Executor` 执行。

```java
static final class ConsumerTask<T> extends ForkJoinTask<Void>
    implements Runnable, CompletableFuture.AsynchronousCompletionTask {
    
    final BufferedSubscription<T> consumer;

    ConsumerTask(BufferedSubscription<T> consumer) {
        this.consumer = consumer;
    }

    public final Void getRawResult() { return null; }
    public final void setRawResult(Void v) {}
    public final boolean exec() { consumer.consume(); return false; }
    public final void run() { consumer.consume(); }
}
```

| 方法 | 说明 |
|------|------|
| `exec()` | ForkJoinTask 入口，调用 `consume()`，返回 false 表示未完成 |
| `run()` | Runnable 入口，调用 `consume()` |

---

## 四、整体流程

```
subscribe(subscriber)
    │
    ▼
创建 BufferedSubscription
    │
    ▼
subscriber.onSubscribe(subscription)
    │
    ▼
subscription.request(n)  ──────►  demand += n
    │
    ▼
publisher.submit(item)
    │
    ▼
遍历所有 BufferedSubscription
    │
    ▼
b.offer(item)  ──────►  写入缓冲区
    │
    ▼
启动 ConsumerTask
    │
    ▼
consume()  ──────►  takeItems()  ──────►  subscriber.onNext(item)
    │                                           │
    │                                           ▼
    │                                      demand -= 1
    │
    ▼
demand == 0 ?  ─── 是 ──►  退出循环，等下次 request
    │
   否
    │
    ▼
继续消费
```
