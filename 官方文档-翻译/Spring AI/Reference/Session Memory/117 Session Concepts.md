---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/session/concepts.html
status: 已完成
---

# 会话概念 (Session Concepts)

> 原文：https://docs.spring.io/spring-ai/reference/api/session/concepts.html（Spring AI 2.1.0 Reference）

四个概念描述了对话如何被存储和读取：会话（session）、它的事件（events）、事件构成的轮次（turns），以及模型看到的日志视图（view）。

> 🖼️ 原文配图：核心会话类型（`session/session-core-classes.svg`）。

## 会话 (Session)

`Session` 是一段连续对话的身份标识。它是一个只持有元数据的不可变值；事件单独存储、按需读取。

| 字段 | 说明 |
| --- | --- |
| `id` | 会话标识符：请求提供的，或随机 UUID。 |
| `createdAt` | 会话创建时间。 |
| `expiresAt` | 会话过期时间。服务创建的会话总是有值：请求的 `timeToLive`，或服务默认的 60 天。直接构建的 `Session` 没有该值，因此永不过期，除非 builder 显式设置。 |
| `metadata` | 任意元数据：所有者、智能体属性、标签，以及应用添加的任何内容。 |

会话没有所有者字段。它属于谁是其元数据的一个属性，采用 Spring Session 的 principal-name 索引形式：每个存储都为 `SessionAttributes.PRINCIPAL_NAME` 建立索引，因此 `findByMetadata(SessionAttributes.PRINCIPAL_NAME, "alice")` 可以列出某个用户的会话。`SessionAttributes.AGENT_NAME`、`AGENT_VERSION` 和 `AGENT_MODEL` 标记会话运行的智能体，便于列表和 UI 展示；`SessionAttributes.agentName(session)` 可读回它们。

```java
Session session = sessionService.create(CreateSessionRequest.builder()
    .id("session-abc")                       // optional: a random UUID otherwise
    .timeToLive(Duration.ofDays(7))          // optional: the service's default otherwise
    .metadata(SessionAttributes.PRINCIPAL_NAME, "alice")
    .metadata(SessionAttributes.AGENT_NAME, "support")
    .build());
```

对已被占用的 id 执行 `create` 会抛出 `SessionAlreadyExistsException`，已有会话不受影响：两个并发创建同一 id 的调用方会得到一个会话和一个异常，因此后者可以读取前者创建的内容。

## SessionEvent

`SessionEvent` 是带有 `EventType` 的不可变值。`MESSAGE` 事件包装一条 Spring AI `Message`，只补充消息有意省略的东西：身份、归属、顺序和框架标志。其他所有事件类型在同一日志中记录运行时状态，其数据放在 `payload` map 中而不是消息中。

| 字段 | 说明 |
| --- | --- |
| `id` | 事件身份，默认是随机 UUID。事件 id 跨会话唯一。 |
| `sessionId` | 事件所属的会话。 |
| `timestamp` | 事件记录时间，默认 `Instant.now()`。 |
| `type` | 事件记录的内容；`MESSAGE`（默认）表示对话消息。 |
| `message` | `MESSAGE` 事件的 Spring AI 消息。对没有消息的事件 `getMessage()` 会抛异常；请先用 `hasMessage()` 判断。 |
| `payload` | 非消息事件的可 JSON 序列化数据；消息事件为空。 |
| `metadata` | 框架标志（如 `METADATA_SYNTHETIC`、`METADATA_COMPACTION_SOURCE`、`METADATA_COMPACTION_ID`），以及应用添加的任何内容。 |

事件只追加一次、永不修改。压缩不会给它打标记或移动它：压缩追加一个 `COMPACTION` 事件，定义从那时起的视图（见下文“活动视图”）。

```java
// A message event, timestamped now
SessionEvent event = SessionEvent.builder()
    .sessionId(sessionId)
    .message(new UserMessage("Hello"))
    .build();

// With metadata and a deterministic timestamp
SessionEvent custom = SessionEvent.builder()
    .sessionId(sessionId)
    .timestamp(Instant.parse("2026-06-01T12:00:00Z"))
    .message(new AssistantMessage("Response"))
    .metadata("model", "gpt-5")
    .build();

// An event of the application's own: no message, a payload instead
SessionEvent progress = SessionEvent.builder()
    .sessionId(sessionId)
    .type(EventType.of("MY_APP.PROGRESS"))
    .payload("step", "research")
    .build();
```

### 事件类型 (Event types)

`EventType` 是开放的：类型即其名称。已知类型有 `MESSAGE`（对话消息）和 `COMPACTION`（压缩边界，其 payload 是 `CompactionBoundary`）。应用可以用 `EventType.of("MY_APP.PROGRESS")` 定义自己的类型：大写字母、数字、下划线和点，最多 64 个字符。每个存储都保留类型名，按类型过滤对任何类型都有效；只有 `MESSAGE` 事件参与提示词组装和压缩。

`EventType.canCarryMessage()` 表示该类型的事件是否持有消息。`SessionService.getMessages()` 和 `getActiveMessages()` 会跳过不持有消息的事件。

### 消息类型 (Message types)

| 消息 | 合成 (Synthetic) | 含义 | 压缩 (Compaction) |
| --- | --- | --- | --- |
| `UserMessage` | 否 | 真实用户输入；开启一轮 | 与其轮次一起被覆盖 |
| `AssistantMessage` | 否 | 智能体的回复，可带工具调用 | 与其轮次一起被覆盖，绝不与其工具结果分离 |
| `ToolResponseMessage` | 否 | 工具的输出 | 与其轮次一起被覆盖 |
| `SystemMessage` | 否 | 存储的系统提示词：是配置而非对话；存储需显式开启 | 最新一条被固定（pinned）在视图最前，更早的被覆盖；绝不被摘要。参见 [[121 Session System Messages\|系统消息 (System Messages)]] |
| `UserMessage` | 是 | 开启摘要轮次的影子提示（shadow prompt） | 被普通窗口固定；被下一个摘要替换并覆盖 |
| `AssistantMessage` | 是 | 结束摘要轮次的摘要 | 同上；其文本作为“前一个摘要”喂给下一个摘要 |

`SessionEvent.isSynthetic()` 对压缩写入的事件为 `true`；`EventFilter.excludeSynthetic(true)` 在读取时隐藏它们。

## 轮次 (Turn)

一轮（turn）是对话的原子单元：一条用户消息，加上直到下一条用户消息之前的一切，即助手回复、工具调用和工具结果。它也是 [[064 Chat Memory|对话记忆 (chat memory)]] 逐出的单位，对应一次带工具轮次的 `ChatClient` 调用；其中一次模型调用是一个回合（round）。

```
Turn 1: [USER "What is Spring AI?"]  [ASSISTANT "Spring AI is..."]
Turn 2: [USER "Can it use tools?"]   [ASSISTANT (tool call)]  [TOOL result]  [ASSISTANT "Yes, ..."]
Turn 3: [USER "Show me an example"]  [ASSISTANT "Here is..."]
```

按轮次而非消息条数处理，可以避免压缩把工具调用和它的结果拆开，或覆盖回答却保留引发它的问题。读取遵循同样的规则：`lastN` 窗口会向前扩展到它所落入轮次的开头（`SessionEvent.isTurnStart()` 标记用户消息），因此由窗口构建的提示词也绝不会从轮次中间开始。`CompactionRequest.currentTurnCount()` 统计非合成的用户消息，因此摘要轮次的影子提示不会虚增 `TurnCountTrigger` 看到的计数。

## 活动视图 (The active view)

日志是只追加的：事件只追加一次，绝不编辑、移动或打标记。随时间变化的是**视图**——日志中被发送给模型的部分。压缩追加一个 `COMPACTION` 边界事件，按 id 指明视图起始的事件：被固定事件（最新的已存储系统消息，以及普通窗口下的更早摘要）、代替被覆盖内容的摘要事件、以及保留的近期事件。边界之后追加的一切也都在视图中；边界之前的其余事件被**覆盖（covered）**。

> 🖼️ 原文配图：事件生命周期（`session/session-event-lifecycle.svg`）。

- **在视图中（In the view）**：上下文窗口的一部分。
- **被覆盖（Covered）**：最新边界未指明它：一轮旧对话、被更新版本取代的已存储系统消息、或被更新摘要替换的摘要。后续边界只会在其压缩的视图内指明事件，因此被覆盖的事件一直保持被覆盖。它仍在日志中，`EventFilter.all()` 仍可读到。
- **消失（Gone）**：只在整个会话被删除时发生，即 `delete` 或 `deleteExpiredSessions`。压缩从不删除。

视图是一个投影（projection）。用 `EventFilter.active()` 读取，返回最新边界指明的事件（按其顺序），加上此后追加的一切；`CompactionBoundary.project(log)` 是参考实现。视图即是对话：边界指明的是消息事件，因此在它之前记录的其他类型事件不在视图中，之后记录的则在。要读取运行时状态，请用 `eventTypes` 直接读日志，而不走视图。

## SessionService

`SessionService` 是应用和各 advisor 使用的 API；`DefaultSessionService` 基于 `SessionRepository` 实现它。会话从创建到清理的生命周期（由任意集成、你自己的循环或 `ChatClient` advisor 驱动）：

> 🖼️ 原文配图：会话从创建到清理（`session/session-lifecycle-sequence.svg`）。

```java
SessionService sessionService = DefaultSessionService.builder()
    .sessionRepository(InMemorySessionRepository.builder().build())
    .defaultTimeToLive(Duration.ofDays(30))    // 60 days by default
    .allowSystemMessages(false)                // the default; see System Messages
    .build();

// 1. Create
Session session = sessionService.create(CreateSessionRequest.builder().build());

// 2. Append events; the shorthand wraps a Message in a SessionEvent
sessionService.appendMessage(session.id(), new UserMessage("What is Spring AI?"));
sessionService.appendMessage(session.id(), new AssistantMessage("Spring AI is..."));

// 3. The active view, as messages for a prompt
List<Message> history = sessionService.getActiveMessages(session.id());

// 4. The whole log, as events
List<SessionEvent> log = sessionService.getEvents(session.id(), EventFilter.all());

// 5. Compact when a trigger fires
sessionService.compact(session.id(), new TurnCountTrigger(20),
        WindowCompactionStrategy.builder().lastTurns(10).build());

// 6. Delete one session, or every expired one from a scheduler
sessionService.delete(session.id());
int removed = sessionService.deleteExpiredSessions(Instant.now());
```

| 方法 | 说明 |
| --- | --- |
| `create(CreateSessionRequest)` | 以请求的 id、存活时间和元数据创建会话。id 被占用时抛 `SessionAlreadyExistsException`。 |
| `findOrCreate(CreateSessionRequest)` | 返回请求 id 的会话；不存在时由请求创建。并发首次使用是安全的：已存储的会话胜出。 |
| `findById(id)` | 返回会话，或 `null`。 |
| `findByMetadata(name, value)` | 返回元数据在索引键下持有该值的会话，最早的在前。 |
| `appendEvent(event)`、`appendMessage(id, message)` | 向日志追加事件。除非设置 `allowSystemMessages(true)`，否则拒绝 `SystemMessage`。 |
| `appendEvents(id, events, expectedVersion)`、`getEventVersion(id)` | 仅当日志版本仍是读取时的版本才批量追加事件；版本变化时返回 `false`。版本在每次追加新事件时推进，批量成功时推进一次。见下文“乐观并发”。 |
| `getEvents(id, filter)`、`getEvents(id)` | [[118 Session Event Filtering\|过滤器 (filter)]] 选出的事件，按日志顺序；不带过滤器则返回整个日志。 |
| `getMessages(id)`、`getActiveMessages(id)` | 整个日志的消息，或活动视图的消息。 |
| `searchEvents(id, query)` | 在整个日志中做关键词搜索找到的消息事件，分页返回；参见 [[120 Session Recall\|回忆 (Recall)]]。 |
| `compact(id, trigger, strategy)` | 在活动视图上评估触发器，触发时运行策略并记录结果。参见 [[119 Session Compaction\|压缩 (Compaction)]]。 |
| `delete(id)` | 删除会话及其事件。没有墓碑（tombstone）。 |
| `deleteExpiredSessions(before)` | 删除在该时刻前过期的所有会话及其事件，返回数量。会话不会自动清理：请从调度器调用它。 |

### 幂等追加 (Idempotent appends)

对已提交 id 重试 `appendEvent` 是空操作（no-op），不是错误也不是重复，且不推进日志版本。`InMemorySessionRepository` 在会话事件中检查该 id；`JdbcSessionRepository` 在插入前查询它。在 JDBC 存储中，事件 id 是整个事件表的主键，因此复用属于其他会话的 id 会抛出 `IllegalStateException`，而不会被当作重放（replay）。默认 id 是随机 UUID，因此只有调用方自定义 id 时才需要注意。

### 乐观并发 (Optimistic concurrency)

`SessionRepository.getEventVersion(sessionId)` 是一个计数器，在每次追加新事件和每次成功的 `appendEvents` 调用时推进。两者在 `SessionService` 上也有，语义相同，因此任何基于日志构建的东西都可以像压缩那样写入：读版本、读写入所依赖的内容，然后 `appendEvents(sessionId, events, expectedVersion)`，返回 `false` 时重新读取。`DefaultSessionService.compact` 读版本，再读最新边界，再读视图，由策略结果构建边界和摘要事件，并把版本传给 `appendEvents(sessionId, events, expectedVersion)`。当其他写入者在此期间修改了日志，比较并交换（compare-and-swap）返回 `false`。如果落下了更新的边界，本次结果被丢弃：它立足的视图已不复存在。如果是一次追加，结果会被变基（rebase）：自读取视图以来追加的事件原样并入保留的尾部，摘要不变，写入重试（最多两次）。因此追加不会浪费摘要，压缩永远不会覆盖模型即将看到的内容，只有持续赶超写入的会话会让它让步到下一轮。

### 顺序 (Ordering)

事件按插入顺序返回，而不是按墙上时钟时间戳。JDBC 存储库为此维护单调递增的 `seq` 列，因此压缩写入的摘要事件（盖的是压缩时间）位于边界放置它们的位置。

## 相关笔记

- [[116 Session Memory]]
- [[118 Session Event Filtering]]
- [[119 Session Compaction]]
- [[064 Chat Memory]]
