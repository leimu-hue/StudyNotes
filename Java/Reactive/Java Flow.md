---
title: Java Flow
date: 2026-09-17
tags:
  - java
  - concurrency
  - reactive
aliases:
  - java.util.concurrent.Flow
  - Flow API
---

# Java Flow

Java 9 加入的响应式编程接口，四个接口定义了发布-订阅的契约。

## 核心接口

| 接口 | 说明 |
|------|------|
| `Flow.Publisher<T>` | 发布者，接受订阅 |
| `Flow.Subscriber<T>` | 订阅者，接收数据 |
| `Flow.Subscription` | 订阅连接，控制背压 |
| `Flow.Processor<T,R>` | 中间站，既是订阅者也是发布者 |

## Publisher

数据源头。只有一个 `subscribe()` 方法，**没有推送数据的方法**。推送是实现类的责任——你得自己维护订阅者列表，在合适时机遍历调用 `onNext()`。

```java
public interface Publisher<T> {
    void subscribe(Subscriber<? super T> subscriber);
}
```

## Subscriber

数据终点。四个回调按顺序触发：

1. `onSubscribe(Subscription)` — 连接建立，拿到 Subscription
2. `onNext(T)` — 收到一个数据
3. `onError(Throwable)` — 出错，流终止
4. `onComplete()` — 正常结束

```java
public interface Subscriber<T> {
    void onSubscribe(Subscription s);
    void onNext(T item);
    void onError(Throwable t);
    void onComplete();
}
```

## Subscription

连接发布者和订阅者的管道。两个方法：

- `request(long n)` — 告诉发布者"我能处理 n 个"
- `cancel()` — 断开连接

每个订阅者有自己的 Subscription 实例，`demand` 是实例变量，互不影响。

```java
public interface Subscription {
    void request(long n);
    void cancel();
}
```

## Processor

继承 Subscriber 又实现 Publisher，是流的中间站。数据从上游流入，转换后往下游推。

```java
public interface Processor<T, R> extends Subscriber<T>, Publisher<R> {
}
```

---

## 自定义实现

### MyPublisher：手动管理订阅者和推送

```java
class MyPublisher<T> implements Flow.Publisher<T> {
    private final List<MySubscription<T>> subscriptions = new CopyOnWriteArrayList<>();

    @Override
    public void subscribe(Flow.Subscriber<? super T> subscriber) {
        MySubscription<T> sub = new MySubscription<>(subscriber, this);
        subscriptions.add(sub);
        subscriber.onSubscribe(sub);
    }

    // 自定义方法
    public void push(T item) {
        for (MySubscription<T> sub : subscriptions) {
            if (sub.isActive() && sub.demand > 0) {
                sub.demand--;
                sub.subscriber.onNext(item);
            }
        }
    }

    // 每个订阅者一个 Subscription，独立跟踪 demand
    static class MySubscription<T> implements Flow.Subscription {
        private final Flow.Subscriber<? super T> subscriber;
        private final MyPublisher<T> publisher;
        private long demand = 0;
        private volatile boolean cancelled = false;

        MySubscription(Flow.Subscriber<? super T> subscriber, MyPublisher<T> publisher) {
            this.subscriber = subscriber;
            this.publisher = publisher;
        }

        boolean isActive() { return !cancelled; }

        @Override
        public void request(long n) {
            if (n <= 0) {
                subscriber.onError(new IllegalArgumentException("n must be > 0"));
                return;
            }
            demand += n;
        }

        @Override
        public void cancel() {
            cancelled = true;
            publisher.subscriptions.remove(this);
        }
    }
}
```

### MyProcessor：过滤 + 转换

```java
class LogFilterProcessor implements Flow.Processor<LogEntry, String> {
    private Flow.Subscription upstream;
    private Flow.Subscriber<? super String> downstream;
    private long demand = 0;

    @Override
    public void onSubscribe(Flow.Subscription s) {
        this.upstream = s;
        s.request(Long.MAX_VALUE);  // 上游无限推，我自己控制往下推的节奏
    }

    @Override
    public void onNext(LogEntry entry) {
        if (!"DEBUG".equals(entry.level()) && demand > 0) {
            demand--;
            downstream.onNext(entry.message().toUpperCase());
        }
    }

    @Override
    public void onError(Throwable t) { downstream.onError(t); }

    @Override
    public void onComplete() { downstream.onComplete(); }

    @Override
    public void subscribe(Flow.Subscriber<? super String> s) {
        this.downstream = s;
        DownstreamSubscription sub = new DownstreamSubscription();
        s.onSubscribe(sub);
    }

    // 给下游的 Subscription，存 demand
    private class DownstreamSubscription implements Flow.Subscription {
        @Override
        public void request(long n) {
            if (n <= 0) {
                downstream.onError(new IllegalArgumentException("n must be > 0"));
                return;
            }
            demand += n;
        }

        @Override
        public void cancel() { upstream.cancel(); }
    }
}
```

### MapProcessor：通用转换

```java
class MapProcessor<T, R> implements Flow.Processor<T, R> {
    private Flow.Subscription upstream;
    private Flow.Subscriber<? super R> downstream;
    private final java.util.function.Function<T, R> mapper;
    private long demand = 0;

    MapProcessor(java.util.function.Function<T, R> mapper) {
        this.mapper = mapper;
    }

    @Override
    public void onSubscribe(Flow.Subscription s) {
        this.upstream = s;
        s.request(Long.MAX_VALUE);
    }

    @Override
    public void onNext(T item) {
        if (demand > 0) {
            demand--;
            downstream.onNext(mapper.apply(item));
        }
    }

    @Override
    public void onError(Throwable t) { downstream.onError(t); }

    @Override
    public void onComplete() { downstream.onComplete(); }

    @Override
    public void subscribe(Flow.Subscriber<? super R> s) {
        this.downstream = s;
        DownstreamSubscription sub = new DownstreamSubscription();
        s.onSubscribe(sub);
    }

    private class DownstreamSubscription implements Flow.Subscription {
        @Override
        public void request(long n) {
            if (n <= 0) {
                downstream.onError(new IllegalArgumentException("n must be > 0"));
                return;
            }
            demand += n;
        }

        @Override
        public void cancel() { upstream.cancel(); }
    }
}
```

---

## JDK 实现：SubmissionPublisher

`SubmissionPublisher` 是 JDK 提供的开箱即用的 Publisher。内部给每个订阅者创建独立的 `BufferedSubscription`，各自维护 `demand` 和缓冲区。源码分析见 [[SubmissionPublisher]]。

### 基本用法

```java
SubmissionPublisher<String> publisher = new SubmissionPublisher<>();

Flow.Subscriber<String> subscriber = new Flow.Subscriber<>() {
    private Flow.Subscription subscription;

    @Override
    public void onSubscribe(Flow.Subscription s) {
        this.subscription = s;
        s.request(Long.MAX_VALUE);
    }

    @Override
    public void onNext(String item) {
        System.out.println("收到: " + item);
    }

    @Override
    public void onError(Throwable t) { t.printStackTrace(); }

    @Override
    public void onComplete() { System.out.println("结束"); }
};

publisher.subscribe(subscriber);
publisher.submit("hello");
publisher.submit("world");
publisher.close();
```

### 多订阅者，不同 request 数量

每个订阅者的 `demand` 完全独立：

```java
SubmissionPublisher<String> publisher = new SubmissionPublisher<>();

// 订阅者 A：要 3 个
Flow.Subscriber<String> subscriberA = new Flow.Subscriber<>() {
    private Flow.Subscription sub;
    @Override
    public void onSubscribe(Flow.Subscription s) {
        this.sub = s;
        s.request(3);
    }
    @Override
    public void onNext(String item) { System.out.println("A 收到: " + item); }
    @Override public void onError(Throwable t) {}
    @Override public void onComplete() { System.out.println("A 结束"); }
};

// 订阅者 B：要 100 个
Flow.Subscriber<String> subscriberB = new Flow.Subscriber<>() {
    private Flow.Subscription sub;
    @Override
    public void onSubscribe(Flow.Subscription s) {
        this.sub = s;
        s.request(100);
    }
    @Override
    public void onNext(String item) { System.out.println("B 收到: " + item); }
    @Override public void onError(Throwable t) {}
    @Override public void onComplete() { System.out.println("B 结束"); }
};

publisher.subscribe(subscriberA);
publisher.subscribe(subscriberB);

for (int i = 0; i < 5; i++) {
    publisher.submit("item-" + i);
}
publisher.close();

// 输出：
// A 收到: item-0
// A 收到: item-1
// A 收到: item-2
// A 结束                    ← A 只要了 3 个
// B 收到: item-0
// B 收到: item-1
// B 收到: item-2
// B 收到: item-3
// B 收到: item-4
// B 结束                    ← B 要了 100 个，但只有 5 个
```

**关键：** Publisher 不管谁要多少，往每个订阅者的 buffer 塞数据。每个订阅者根据自己的 `request(n)` 消费，demand 用完就停。

---

## 背压

背压通过 `Subscription.request(n)` 实现，方向是 **下游 → 上游**：

```
下游 Subscriber  →  request(n)  →  Processor  →  request(n)  →  上游 Publisher
                   "我要 n 个"                   "我也要 n 个"
```

1. 下游调 `request(n)`，告诉 Processor "我能处理 n 个"
2. Processor 收到后，向上游调 `request(n)`，告诉 Publisher "推 n 个给我"
3. Publisher 收到请求，推送 n 个数据
4. Processor 处理后推给下游

**缓冲在哪？** 主要在 Publisher 端。`SubmissionPublisher` 内部维护队列，`submit()` 时数据先入队，订阅者 `request` 了才推。Processor 不一定需要缓冲，可以直接透传 request。

**Processor 的 request 怎么实现？** 看场景：

```java
// 简单透传：下游要多少，就向上游要多少
@Override
public void request(long n) {
    upstream.request(n);
}

// 带转换的：下游要 n 个，但转换后可能变少/变多，需要自己算
// 比如 filter 掉一半，下游要 10 个，你得向上游要 20 个
@Override
public void request(long n) {
    upstream.request(n * 2); // 粗暴估算，实际要更精细
}

// 完全不透传：自己控制节奏，上游无限推，下游按自己速度消费
@Override
public void request(long n) {
    // 不调 upstream.request，靠 Publisher 自己决定推多少
}
```

`SubmissionPublisher` 构造时可以传 `maxBufferCapacity` 控制队列上限。

## 相关笔记

- [[Reactive Streams]] - 规范本身
