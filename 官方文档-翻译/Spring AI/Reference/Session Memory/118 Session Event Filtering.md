---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/session/event-filter.html
status: 已完成
---

# 事件过滤 (Event Filtering)

> 原文：https://docs.spring.io/spring-ai/reference/api/session/event-filter.html（Spring AI 2.1.0 Reference）

`EventFilter` 决定 `SessionService.getEvents(id, filter)` 返回什么：整个日志还是活动视图、哪些事件和消息类型、是否包含合成的摘要事件，以及一个窗口（window）。它是读取侧的过滤器：被它排除的事件仍留在日志中，只是不出现在结果里。

## 快捷方式 (Shortcuts)

```java
// Every event of the log, boundaries and covered events included
sessionService.getEvents(id, EventFilter.all());

// The message events of the active view: the context window
sessionService.getEvents(id, EventFilter.active());

// The newest 20 events, extended to the start of the turn the window lands in
sessionService.getEvents(id, EventFilter.lastN(20));
```

## Builder

```java
EventFilter filter = EventFilter.builder()
    .activeView(true)                                         // the view instead of the log
    .messageTypes(Set.of(MessageType.USER, MessageType.ASSISTANT))
    .eventTypes(Set.of(EventType.MESSAGE))                   // any type, your own included
    .excludeSynthetic(true)                                   // no summary events
    .lastN(50)                                                // window: the newest 50 matches, whole turns
    .build();

EventFilter again = filter.toBuilder().lastN(10).build();
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `activeView` | `boolean` | 为 `true` 时，过滤器作用于最新压缩边界定义的活动视图（固定事件、摘要和保留事件在前，加上此后追加的一切），而不是整个日志。`EventFilter.active()` 会设置它。 |
| `messageTypes` | `Set<MessageType>` | 只保留携带这些类型消息的事件。空集合表示不限制。 |
| `eventTypes` | `Set<EventType>` | 只保留这些类型的事件，包括应用自定义类型（`EventType.of("MY_APP.PROGRESS")`）。空集合表示所有类型。`EventFilter.active()` 会设置 `MESSAGE`。 |
| `excludeSynthetic` | `boolean` | 为 `true` 时不包含压缩写入的合成事件。 |
| `window` | `EventFilter.Window` | `Window.ALL`（默认），或 `Window.last(n)`（由 builder 的 `lastN(n)` 设置）；`n` 必须为正数。 |

各条件先生效，视图在其前，窗口最后作用于匹配到的事件。

> 🖼️ 原文配图：一次读取如何被回答（`session/session-event-filter-activity.svg`）。

## 窗口保持轮次完整 (Windows keep turns whole)

`lastN` 窗口是一个下界。当它最旧的事件不是[[117 Session Concepts#轮次 (Turn)|轮次起点]]时，窗口会向前扩展到最近的轮次起点，因此结果绝不会以下面这些开头：问题被裁掉的助手回复、没有工具调用的工具结果、没有影子提示的摘要。因此工具调用绝不会在没有结果的情况下被返回，由窗口构建的提示词也是每个提供商都能接受的。

```
log:          U1 A1 U2 A2[tool call] T2[result] A2'
lastN(2):     U2 A2[tool call] T2[result] A2'      extended from "T2 A2'" to the turn start
lastN(5):     U1 A1 U2 A2[tool call] T2[result] A2'
```

扩展以一轮为界，无法应用时跳过：窗口落在第一轮之前的事件前导中、或 `messageTypes` 过滤器隐藏了用户消息时，返回普通窗口。大于日志的窗口返回整个日志。

`EventFilter.apply(events)` 是整条读取路径的参考实现（针对以列表保存的日志）；JDBC 存储库把条件和窗口下推到 SQL，并在窗口落入轮次中间时用一次有界的附加查询完成扩展。

## 合并过滤器 (Merging filters)

`EventFilter.merge(other)` 组合两个过滤器：另一个过滤器的类型和窗口取代本过滤器的（`Window.ALL` 例外，它保持窗口不变），两个标志取 OR，因此任一方都可以开启。`SessionMemoryAdvisor` 以这种方式把[[122 Session ChatClient Integration#按请求过滤器 (Per-request filter)|按请求过滤器]]合并到它自己的过滤器之上，并且总是合并入 `EventFilter.active()`，因此提示词绝不会看到压缩覆盖的事件。

```java
EventFilter merged = EventFilter.lastN(50).merge(EventFilter.lastN(5));
// merged.window() == Window.last(5): the request-level window wins

EventFilter view = EventFilter.lastN(50).merge(EventFilter.active());
// the window stays, the view flag and the MESSAGE type come in
```

## 存储什么 (What is stored)

`EventFilter` 决定一次读取返回什么。而“存储什么”由写入侧决定：`SessionMemoryAdvisor` 上的 `MessageFilter` 决定哪些消息会被持久化；参见 [[122 Session ChatClient Integration#存储什么 (What is stored)|存储什么]]。

## 相关笔记

- [[116 Session Memory]]
- [[117 Session Concepts]]
- [[119 Session Compaction]]
- [[122 Session ChatClient Integration]]
