---
title: Project Reactor
date: 2026-09-17
tags:
  - java
  - reactive
  - spring
aliases:
  - Reactor
  - Project Reactor
  - Spring WebFlux
---

# Project Reactor

Spring WebFlux 的底层。提供 `Mono`（0 或 1 个元素）和 `Flux`（0 到 N 个元素）两个核心类型，处理异步数据流。

## 核心类型

| 类型 | 说明 |
|------|------|
| `Mono<T>` | 0 或 1 个元素的异步序列 |
| `Flux<T>` | 0 到 N 个元素的异步序列 |
| `Subscriber<T>` | 数据消费者 |
| `Publisher<T>` | 数据生产者 |

## 基本操作

### 创建

```java
// 单个值
Mono<String> mono = Mono.just("hello");

// 空值
Mono<Object> empty = Mono.empty();

// 异常
Mono<Object> error = Mono.error(new RuntimeException());

// 多个值
Flux<String> flux = Flux.just("a", "b", "c");

// 从数组/集合
Flux<String> fromArray = Flux.fromArray(new String[]{"a", "b"});
Flux<String> fromList = Flux.fromIterable(List.of("a", "b"));

// 周期性发布
Flux<Long> interval = Flux.interval(Duration.ofSeconds(1));

// 范围
Flux<Integer> range = Flux.range(1, 10);
```

### 转换操作

```java
flux.map(x -> x.toUpperCase())          // 同步转换
    .flatMap(x -> fetchFromDb(x))       // 异步转换（返回 Mono/Flux）
    .filter(x -> x.length() > 3)        // 过滤
    .distinct()                         // 去重
    .take(5)                           // 取前 5 个
    .skip(2)                           // 跳过前 2 个
    .sort()                            // 排序
    .elementAt(3)                      // 取第 4 个元素
    .defaultIfEmpty("default")         // 空时默认值
    .switchIfEmpty(fallbackFlux)       // 空时切换到其他流
```

### 合并操作

```java
// 合并多个流
Flux.concat(flux1, flux2)              // 顺序合并
Flux.merge(flux1, flux2)              // 并行合并
Flux.zip(flux1, flux2, (a, b) -> a+b) // 配对合并
Flux.combineLatest(flux1, flux2, ...) // 最新值合并

// 去重/背压
Flux.distinctUntilChanged()           // 相邻去重
Flux.onBackpressureBuffer(100)        // 缓冲 100 个
Flux.onBackpressureDrop()             // 丢弃新值
Flux.onBackpressureLatest()           // 保留最新值
```

### 错误处理

```java
.flux.onErrorReturn("fallback")
    .onErrorResume(e -> Flux.just("recovered"))
    .onErrorMap(e -> new CustomException(e))
    .retry(3)
    .retryWhen(Retry.backoff(3, Duration.ofSeconds(1)))
    .doOnError(e -> log.error("Error", e))
```

## 背压策略

```java
// 有界队列
Schedulers.boundedElastic()

// 无限队列（危险）
Schedulers.parallel()

// 自定义调度器
Scheduler custom = Schedulers.newParallel("custom", 4);
```

## 调度器（Schedulers）

| 调度器 | 说明 |
|--------|------|
| `Schedulers.immediate()` | 当前线程执行 |
| `Schedulers.single()` | 单线程 |
| `Schedulers.parallel()` | 固定大小线程池 |
| `Schedulers.boundedElastic()` | 有界弹性线程池 |

## 响应式集合操作

```java
// 转 List
List<String> list = flux.collectList().block();

// 转 Map
Map<Integer, String> map = flux
    .collectMap(x -> x.length(), x -> x)
    .block();

// 归约
Mono<Integer> sum = Flux.range(1, 100)
    .reduce(0, Integer::sum);

// 分组
Map<Integer, List<String>> grouped = flux
    .collect(Collectors.groupingBy(String::length))
    .block();
```

## 测试

```java
StepVerifier.create(flux)
    .expectNext("a", "b", "c")
    .expectComplete()
    .verify();

// 带超时
StepVerifier.create(slowFlux)
    .thenConsumeWhile(x -> true)
    .expectComplete()
    .verify(Duration.ofSeconds(5));
```

## 与 Spring WebFlux 集成

```java
@RestController
public class UserController {
    
    @GetMapping("/users/{id}")
    public Mono<User> getUser(@PathVariable String id) {
        return userService.findById(id);
    }
    
    @GetMapping("/users")
    public Flux<User> getAllUsers() {
        return userService.findAll();
    }
    
    @PostMapping("/users")
    public Mono<ResponseEntity<User>> createUser(@RequestBody User user) {
        return userService.save(user)
            .map(u -> ResponseEntity.status(201).body(u));
    }
}
```

## 相关笔记

- [[Java Flow]] - JDK 原生的底层接口
- [[Reactive Streams]] - 规范
- [[Spring WebFlux]] - Web 层框架
- [[CompletableFuture]] - 不走响应式那条路
