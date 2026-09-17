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

Java 9 加入了 `java.util.concurrent.Flow`，四个接口搞定了响应式编程的骨架。

## 核心接口

| 接口 | 说明 |
|------|------|
| `Flow.Publisher<T>` | 发布者，往订阅者推数据 |
| `Flow.Subscriber<T>` | 订阅者，接收并处理数据 |
| `Flow.Subscription` | 发布者和订阅者之间的连接，控制背压 |
| `Flow.Processor<T,R>` | 既是订阅者也是发布者，做数据转换 |

## 工作流程

```mermaid
sequenceDiagram
    participant P as Publisher
    participant S as Subscriber
    participant Sub as Subscription
    
    S->>P: subscribe(subscriber)
    P->>S: onSubscribe(subscription)
    S->>Sub: request(n)
    Sub->>P: 请求 n 个元素
    P->>S: onNext(item) x n
    P->>S: onComplete() 或 onError(t)
```

## 背压机制

背压通过 `Subscription.request(n)` 实现。订阅者告诉发布者自己能处理多少，发布者按需推送，不把消费者撑爆。调 `request(Long.MAX_VALUE)` 就是不限制。

## 使用示例

```java
// 自定义 Publisher
Flow.Publisher<String> publisher = subscriber -> {
    subscriber.onSubscribe(new Flow.Subscription() {
        @Override
        public void request(long n) {
            for (long i = 0; i < n; i++) {
                subscriber.onNext("item-" + i);
            }
            subscriber.onComplete();
        }
        
        @Override
        public void cancel() {}
    });
};

// 自定义 Subscriber
Flow.Subscriber<String> subscriber = new Flow.Subscriber<>() {
    private Flow.Subscription subscription;
    
    @Override
    public void onSubscribe(Flow.Subscription s) {
        this.subscription = s;
        s.request(10); // 请求 10 条数据
    }
    
    @Override
    public void onNext(String item) {
        System.out.println("Received: " + item);
    }
    
    @Override
    public void onError(Throwable t) {
        t.printStackTrace();
    }
    
    @Override
    public void onComplete() {
        System.out.println("Done");
    }
};

publisher.subscribe(subscriber);
```

## 与 Reactive Streams 的关系

Java Flow 是 Reactive Streams 规范的 JDK 官方实现：

| Reactive Streams | Java Flow |
|------------------|-----------|
| `org.reactivestreams.Publisher` | `java.util.concurrent.Flow.Publisher` |
| `org.reactivestreams.Subscriber` | `java.util.concurrent.Flow.Subscriber` |
| `org.reactivestreams.Subscription` | `java.util.concurrent.Flow.Subscription` |
| `org.reactivestreams.Processor` | `java.util.concurrent.Flow.Processor` |

## 应用场景

非阻塞 I/O 里的异步数据流处理、生产者消费者速度不匹配时的背压控制、微服务间异步消息传递、流式数据管道。这几个场景是 Flow 最常出现的地方。

## 相关笔记

- [[Project Reactor]] - 基于 Flow 的上层框架
- [[Reactive Streams]] - 规范本身
- [[CompletableFuture]] - 另一条异步路线
