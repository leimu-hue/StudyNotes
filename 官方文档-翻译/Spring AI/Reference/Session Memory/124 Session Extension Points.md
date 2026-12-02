---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/session/extending.html
status: 已完成
---

# 扩展点 (Extension Points)

> 原文：https://docs.spring.io/spring-ai/reference/api/session/extending.html（Spring AI 2.1.0 Reference）

会话是一份日志加若干关于它的规则。本页列出在不修改 Spring AI 的前提下你可以在这些规则之上构建什么：自定义事件类型、由日志派生的状态、围绕会话 advisor 的 advisor、被装饰的服务，以及自己的存储。

## 自定义事件类型 (Your own event types)

事件类型就是一个名字。`EventType.of(name)` 给你一个，任何存储都会保留它。

```java
static final EventType AUDIT = EventType.of("ACME.AUDIT");

sessionService.appendEvent(SessionEvent.builder()
    .sessionId(sessionId)
    .type(AUDIT)
    .payload("action", "exported")
    .build());

// Every event of the type, oldest first
List<SessionEvent> audits = sessionService.getEvents(sessionId,
    EventFilter.builder().eventTypes(Set.of(AUDIT)).build());
```

- 名字由大写字母、数字、`_` 和 `.` 组成，以字母开头，最多 64 个字符。
- 用自己的前缀开头，如上例的 `ACME.`。Spring AI 可能在后续版本中添加事件类型，前缀让你的类型与它们保持距离。
- 数据放在 payload 中，一个按 JSON 存储的 map。
- 自定义类型的事件不是对话的一部分。`EventFilter.active()`（会话 advisor 和压缩的读取方式）只选择消息事件，因此这种事件绝不会发送给模型，压缩既不读取也不覆盖它。
- 如上例那样从整个日志读取你的事件。活动视图不是找它们的地方：带 `activeView(true)` 的过滤器只返回最新压缩之后追加的事件。
- 与任何事件一样，会话存在期间它绝不被修改或删除。

## 状态即最新事件 (State as the newest event)

日志是只追加的，因此变化的状态不是一个被更新的字段，而是某个类型的最新事件：谁持有会话、它在等什么、它用了多少。读取它是一次按类型的读：

```java
List<SessionEvent> newest = sessionService.getEvents(sessionId,
    EventFilter.builder().eventTypes(Set.of(CLAIM)).lastN(1).build());
```

写入它必须对“同时读取同一状态的第二个写入者”是安全的。带版本的 `appendEvents` 做到这一点：仅当自读取版本以来日志未变才追加，如 [[117 Session Concepts#乐观并发-optimistic-concurrency|乐观并发]]所述。

```java
for (int attempt = 0; attempt < 3; attempt++) {
    long version = sessionService.getEventVersion(sessionId);       // <1>
    Optional<SessionEvent> current = newestClaim(sessionId);        // <2>
    if (current.isPresent() && !isFree(current.get())) {
        throw new IllegalStateException("The session is taken");
    }
    SessionEvent claim = SessionEvent.builder().sessionId(sessionId).type(CLAIM).payload("owner", me).build();
    if (sessionService.appendEvents(sessionId, List.of(claim), version)) {   // <3>
        return;
    }
}
throw new IllegalStateException("The session kept changing");       // <4>
```

1. 先读版本。
2. 再读决策所依赖的内容。
3. 返回 `false` 表示期间有其他写入者追加：重新读取、重新决策。
4. 限制重试次数：持续变动的日志绝不能永远拖住调用方。

三条规则保证其安全性：

- **写状态事件只用带版本校验的 `appendEvents`**：以相同版本追加的多个写入者中恰好一个成功。每个存储都保证这一点，存储库契约测试会检查它。普通的 `appendEvent` 没有校验、总是成功，因此有一个写入者用它写状态事件就会破坏所有人的规则。
- **在周边事务之外运行它**：自动配置的 `JdbcSessionRepository` 在应用的事务管理器与 `DataSource` 同源时运行于其中，因此调用方的事务包含其内部的会话调用。在隔离级别为 repeatable read 或更高的事务中（MySQL 和 MariaDB 的默认值），读到的版本看不到其他写入者在此期间提交的内容。每次尝试都会读到同一个旧版本并失败，且在某些数据库上失败的写入会抛异常而不是返回 `false`。
- **预期任何追加都会推进版本**，而不只是另一个状态事件：记忆 advisor 存储的消息、或一次压缩都会。这就是循环要重新读取状态、不在第一个 `false` 时放弃的原因。

## 围绕会话 advisor 的 advisor (Advisors around the session advisors)

你自己的 advisor 由其他 advisor 的 order 决定位置。order 越小越靠外。

| Advisor | Order | 运行时机 |
| --- | --- | --- |
| `SessionTurnAdvisor.DEFAULT_ORDER` | `HIGHEST_PRECEDENCE + 200` | 每次 `ChatClient` 调用一次，位于工具调用循环外。 |
| `ToolCallingAdvisor.DEFAULT_ORDER` | `HIGHEST_PRECEDENCE + 300` | 循环本身。 |
| `SessionMemoryAdvisor.DEFAULT_ORDER` | `HIGHEST_PRECEDENCE + 1000` | 循环的每轮一次。 |

因此 order 小于 `SessionTurnAdvisor.DEFAULT_ORDER` 的 advisor 能看到整轮（包括会话 advisor），order 大于循环的 advisor 在每轮内运行。表中是默认值。你以其他 order 注册的工具调用循环会带动那条分界线一起移动，而没有循环的 `ChatClient` 也就没有“轮”。

`SessionContexts` 从 advisor 上下文读取会话 advisor 读取的内容，让你的 advisor 像它们一样定位和创建会话：

```java
public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
    String sessionId = SessionContexts.sessionId(request.context());                          // <1>
    sessionService.findOrCreate(SessionContexts.createRequest(sessionId, request.context())); // <2>
    // ... before the turn
    ChatClientResponse response = chain.nextCall(request);
    // ... after the turn
    return response;
}
```

1. 调用的会话 id；调用没有时抛 `IllegalStateException`。
2. 在 `SessionTurnAdvisor` 之前运行的 advisor 自己创建会话，使用相同的元数据。

以上是阻塞路径。在 `adviseStream` 中，轮次之后的工作应放在返回的 flux 中（例如 `doOnComplete`）：放在 `chain.nextStream(request)` 之后的代码在 flux 组装时运行，仍在轮次之前。

上下文键是 `SessionMemoryAdvisor` 的常量：会话 id、会话元数据，以及记忆 advisor 为请求和回复存储的事件 id，如 [[122 Session ChatClient Integration#上下文键-context-keys|上下文键]]所列。

## 装饰服务 (Decorating the service)

`SessionService` 是接口，会话 advisor 接受它的一个实例。装饰器为每次读写添加横切关注点，例如授权。使用 Spring Boot 时，声明一个 `SessionServiceDecorator` Bean：

```java
@Bean
SessionServiceDecorator authorizingSessionService() {
    return sessionService -> new AuthorizingSessionService(sessionService);
}
```

- **装饰器只作用于自动配置的服务**：Spring AI 在上下文恰有一个 `SessionRepository` Bean（由 JDBC starter 提供）时创建它。你自己的 `SessionService` Bean 会取代它，你基于 `InMemorySessionRepository` 手工构建的服务同样如此：装饰器都不会作用于它们，请自行包装这类服务。
- **最后一个装饰器在最外层**：装饰器按 Bean 顺序应用：第一个包装服务本身，之后每个包装前一个的结果。因此调用最先经过最后一个装饰器。需要先于他人检查的装饰器应给最小的优先级（precedence）。

## 自己的存储 (A store of your own)

[[123 Session JDBC Repository#实现自己的存储库-implementing-a-repository|实现存储库]]描述了 `SessionRepository` 的契约。`spring-ai-test` 中的 `AbstractSessionRepositoryContractTests` 检查它：继承并返回你的存储库。其测试包含本页中存储必须遵守的规则：自定义事件类型能穿过存储（包括最长长度的名字）；按类型读取返回该类型的事件；以相同版本追加的多个写入者中恰好一个成功。

## 相关笔记

- [[116 Session Memory]]
- [[117 Session Concepts]]
- [[123 Session JDBC Repository]]
- [[005 Advisors]]
