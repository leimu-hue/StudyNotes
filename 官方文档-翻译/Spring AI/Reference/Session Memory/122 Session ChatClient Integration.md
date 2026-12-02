---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/session/chat-client.html
status: 已完成
---

# ChatClient 集成 (ChatClient Integration)

> 原文：https://docs.spring.io/spring-ai/reference/api/session/chat-client.html（Spring AI 2.1.0 Reference）

`SessionAdvisors` 把会话接入 `ChatClient`，应用代码永远不需要手动加载或追加历史。`ChatClient` 是会话之上的一个 harness，其自身无状态：advisor 读取视图并追加事件，会话保存状态。`SessionAdvisors` 构建两个 advisor，对应一次 `ChatClient` 调用的两个位置：

- `SessionMemoryAdvisor` 工作在每次模型调用上，位于工具调用循环之内。它把活动视图加载进提示词，并存储请求的用户消息或工具结果、以及模型的回复。
- `SessionTurnAdvisor` 工作在每次 `ChatClient` 调用上，位于循环之外，因此无论循环如何结束它都能看到调用的最终响应。一次调用就是会话的一轮（[[117 Session Concepts#轮次 (Turn)|turn]]）：用户消息、工具回合和回复。它在首次使用时创建会话，存储以没有模型回合的方式结束的工具循环的结果，并在调用返回后执行压缩。

各自单独注册时提供的能力：

| 注册方式 | 你得到 |
| --- | --- |
| 两者都注册（通过 `SessionAdvisors`） | 完整会话能力：历史、压缩，以及无模型回合结束的循环的结果。 |
| 仅 `SessionMemoryAdvisor` | 历史，但没有压缩；`returnDirect` 工具的结果不会被存储。 |
| 仅 `SessionTurnAdvisor` | 没有对话内容：它不存储任何消息。 |

两者都位于 `spring-ai-session-advisor`；核心模块不依赖 `ChatClient`。

> 🖼️ 原文配图：围绕工具调用循环的会话 advisor（`session/spring-ai-session-advisors.png`）。

## 各 advisor 做什么 (What the advisors do)

> 🖼️ 原文配图：一次经由会话 advisor 的 `ChatClient` 调用时序（`session/session-chat-client-sequence.svg`）。

每次模型调用时，记忆 advisor：

1. 从 `SESSION_ID_CONTEXT_KEY` 解析会话 id（每次请求都必须存在），不存在则创建会话。advisor 创建的会话带上 `SESSION_METADATA_CONTEXT_KEY` 的元数据，例如[[117 Session Concepts#会话 (Session)|智能体属性]]。
2. 用配置的 `eventFilter`（与按请求过滤器合并）读取活动视图，并且始终限定在视图内：压缩覆盖的事件永远到不了提示词。
3. 构建提示词：先是最新的已存储系统消息（如有）和请求的系统消息，完全重复的只放一次；然后是请求尚未携带的历史；然后是请求的消息。从工具循环的第二轮起，循环的提示词已携带本轮到目前为止的内容，因此只前置它之前的历史。
4. 存储请求末尾的用户消息（受 `MessageFilter` 约束），或其工具结果——工具结果总是存储。
5. 模型响应后，存储回复（受 `MessageFilter` 约束）；带工具调用的回复总是存储。

每次 `ChatClient` 调用时，轮次 advisor 查找或创建会话，并补答早期轮次遗留的、没有结果的工具调用；调用返回后，它存储以没有模型回合的方式结束的工具循环的结果（`returnDirect` 工具，或触发工具调用上限），并运行压缩触发器。

## 配置 (Setup)

`SessionAdvisors` 以默认顺序在 `ChatClient` 自行注册的工具调用循环两侧构建两个 advisor：轮次 advisor 在循环外（`Ordered.HIGHEST_PRECEDENCE + 200`），记忆 advisor 在循环内（`HIGHEST_PRECEDENCE + 1000`）。

> 🖼️ 原文配图：会话 advisor 类结构（`session/session-advisors-classes.svg`）。

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(SessionAdvisors.builder(sessionService)
        .compaction(new TurnCountTrigger(20), WindowCompactionStrategy.builder().lastTurns(10).build())
        .asyncCompaction(true)                                    // compact after the reply is returned
        .sessionIdInToolContext(true)                             // let the session tools find the session id
        .memory(memory -> memory.eventFilter(EventFilter.lastN(50)))  // customize the memory advisor
        .build())                                                 // a List<Advisor>: the turn, then the memory
    .build();

String answer = chatClient.prompt()
    .user("Hello")
    .advisors(SessionAdvisors.session(sessionId))
    .call()
    .content();
```

想自行安排位置时，可以逐个构建：

```java
SessionTurnAdvisor turn = SessionTurnAdvisor.builder(sessionService)
    .compactionTrigger(new TurnCountTrigger(20))
    .compactionStrategy(WindowCompactionStrategy.builder().lastTurns(10).build())
    .asyncCompaction(true)
    .build();

SessionMemoryAdvisor memory = SessionMemoryAdvisor.builder(sessionService)
    .eventFilter(EventFilter.lastN(50))
    .messageFilter(MessageFilter.skipEmptyMessages())
    .build();

ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(turn, memory)
    .build();
```

压缩触发器和策略必须一起设置：只设置一个会让 `build()` 抛异常。`asyncCompaction(true)` 下，压缩在回复返回后于 advisor 的 `Scheduler` 上运行，因此带摘要的策略不会给回复延迟增加模型调用；调用方的上下文（例如安全上下文）会随之前往：阻塞式调用方的线程本地变量，或响应式调用方在 Reactor context 中携带的内容。同一时刻每个会话从一个 advisor 只运行一次压缩；被新一轮写入赶超的压缩会把它们保留在视图中并落在同一个摘要上，只有另一个压缩的边界、或持续赶超它的轮次才会让它让步到下一轮。压缩是尽力而为（best-effort）的：失败只记录日志，回复照常返回。

`sessionIdInToolContext(true)` 下，轮次 advisor 把会话 id 放入每次调用的工具上下文，这样[[120 Session Recall#conversation_search-工具|会话回忆工具]]无需调用方传 `toolContext(..)` 就能找到它。它默认关闭：开启后本次调用的每个工具都会看到会话 id，MCP 服务端也会以请求元数据收到它。[[120 Session Recall#把会话-id-给工具-giving-the-tool-the-session-id|把会话 id 给工具]]列出了全部后果。

> 注意：记忆 advisor 的默认顺序把它放在 `ToolCallingAdvisor` 的循环之内，因此它每轮执行一次。这是有意为之：每轮的提示词都从会话重建，且只存储每轮末尾的消息和模型的回复。`SessionMemoryAdvisor` 是一个 `MemoryAdvisor`，因此 `ChatClient` 自行注册的循环会关闭自身历史运行，只发送系统提示词和最后一个工具结果；配置为携带历史的循环会发送本轮到目前为止的内容（加载的历史以它结尾），只前置重叠部分之前的历史。消息按内容而非身份比较，因此当存储库不保留消息元数据时该校验同样成立。空白系统消息（循环对“请求没有系统消息”的占位）不会被发送。

## 上下文键 (Context keys)

| 键 | 值 | 用途 |
| --- | --- | --- |
| `SessionMemoryAdvisor.SESSION_ID_CONTEXT_KEY` | `"chat_memory_conversation_id"`，等于 `MemoryAdvisor.CONVERSATION_ID` | 调用运行所在的会话。`SessionAdvisors.session(id)` 设置它。遗漏它会抛 `IllegalStateException`：共享的默认会话会静默合并不同用户的历史。 |
| `SessionMemoryAdvisor.SESSION_METADATA_CONTEXT_KEY` | `"chat_memory_session_metadata"` | 一个 `Map<String, Object>`，作为 advisor 首次创建会话时的元数据；对已存在的会话忽略。用 `.defaultAdvisors(a -> a.param(SESSION_METADATA_CONTEXT_KEY, Map.of(SessionAttributes.AGENT_NAME, "support")))` 一次性设置智能体属性；请求传入自己的 map 会整体替换该默认值。 |
| `SessionMemoryAdvisor.EVENT_FILTER_CONTEXT_KEY` | `"chat_memory_event_filter"` | 按请求的 `EventFilter`，合并到 advisor 的过滤器之上。 |
| `SessionMemoryAdvisor.REQUEST_EVENT_ID_CONTEXT_KEY` | `"chat_memory_request_event_id"` | 由 advisor 设置：存储请求末尾用户/工具消息的事件 id；未存储时不存在。可从转发的请求或 `call().chatClientResponse().context()` 读取。 |
| `SessionMemoryAdvisor.RESPONSE_EVENT_IDS_CONTEXT_KEY` | `"chat_memory_response_event_ids"` | 由 advisor 设置在响应上：存储回复助手消息的事件 id 列表（`List<String>`），未存储时为空。 |

## 按请求过滤器 (Per-request filter)

通过 `EVENT_FILTER_CONTEXT_KEY` 传入 `EventFilter`，可在不重新配置 advisor 的情况下收窄单次调用的历史：

```java
String answer = chatClient.prompt()
    .user("Quick summary please")
    .advisors(a -> a
        .param(SessionMemoryAdvisor.SESSION_ID_CONTEXT_KEY, sessionId)
        .param(SessionMemoryAdvisor.EVENT_FILTER_CONTEXT_KEY, EventFilter.lastN(5)))
    .call()
    .content();
```

请求的过滤器用 `EventFilter.merge` 合并到 advisor 的过滤器之上：其类型和窗口胜出，标志取 OR，视图总是被合并进来。参见 [[118 Session Event Filtering|事件过滤 (Event Filtering)]]。

## 存储什么 (What is stored)

`EventFilter` 控制哪些已存储事件被加载进提示词，而 `MessageFilter` 控制哪些消息会被存储。被过滤器拒绝的消息从不持久化；外发的提示词不受影响。

| | `EventFilter`（读取侧） | `MessageFilter`（写入侧） |
| --- | --- | --- |
| 作用时机 | 模型调用前加载历史 | 追加请求消息和回复时 |
| 操作对象 | 已存储的 `SessionEvent` | 即将被存储的 `Message` |
| 被拒条目 | 留在日志中，对提示词隐藏 | 从不写入 |
| 工具消息 | 缺少配对的工具调用或结果会从提示词中丢弃 | 无论过滤器如何都总是存储 |

```java
SessionMemoryAdvisor.builder(sessionService)
    // Never store messages containing "confidential", still skipping empty replies
    .messageFilter(MessageFilter.containsText("confidential").negate().and(MessageFilter.skipEmptyMessages()))
    .build();
```

| 工厂方法 | 行为 |
| --- | --- |
| `MessageFilter.all()` | 存储所有消息。 |
| `MessageFilter.skipEmptyMessages()` | 跳过没有文本、工具调用和媒体的助手消息；默认行为。有些模型会拒绝把空助手消息作为历史回放。 |
| `MessageFilter.byMessageType(types...)` | 只存储列出的消息类型。 |
| `MessageFilter.containsText(keyword)` | 只存储文本包含该关键词（忽略大小写）的消息。 |

`MessageFilter` 是函数式接口，过滤器可用 `and()`、`or()`、`negate()` 组合。自定义过滤器会替换默认值，因此请与 `skipEmptyMessages()` 组合以保留该保护。

无论过滤器如何，工具调用和工具结果总是存储：只有其中一半的提示词是每个提供商都会拒绝的。要让工具流量不出现在提示词中，请在读取侧隐藏它；此时 advisor 会丢弃缺少结果的工具调用：

```java
SessionMemoryAdvisor.builder(sessionService)
    .eventFilter(EventFilter.builder().messageTypes(Set.of(MessageType.USER, MessageType.ASSISTANT)).build())
    .build();
```

## 工具调用完整性 (Tool-call integrity)

每个提供商都会拒绝这样的提示词：带工具调用的助手消息之后没有回答它的工具消息。advisor 在两端防止这种情况发生，且不动日志：

- **窗口保持轮次完整**：`lastN` 窗口会被存储库扩展到它所落入轮次的起点，因此工具调用绝不会在没有结果的情况下被读取。
- **读取护栏（read guard）**：加载历史后，若某助手工具调用的调用项没有被紧随其后的工具消息全部回答，该助手消息会从提示词中丢弃；回答不了任何前置调用的工具消息同样被丢弃。advisor 记录 `WARN` 日志说明可能原因：`messageTypes` 过滤器隐藏了 `TOOL` 事件，或循环中途失败。
- **写入侧**：工具调用和工具结果总是存储。调用之后没有模型回合就结束的循环不存储自己的结果：`returnDirect` 工具，或触发工具调用上限。此时 `SessionTurnAdvisor` 存储它们：直接返回的结果，或（对于超限）已运行调用的结果、为突破上限那次调用记录超限信息、为之后的调用记录一条备注。
- **早期轮次遗留的未决调用**：一轮可能以存储了工具调用却没有结果而结束：循环停在[[129 Tool Call Confirmation|需要确认的工具调用]]上而用户发了新消息而非决策，或回复存储后循环失败。下一轮开始时，`SessionTurnAdvisor` 用 `SessionTurnAdvisor.UNANSWERED_TOOL_RESULT`（"No result was recorded for this tool call."）在日志中补答每个此类调用，这样模型能看到该调用，读取护栏也没有需要丢弃的内容。该文本只陈述日志所知：循环失败后工具可能已经运行过。为这些调用带来结果的请求（确认恢复正是这样进行的）不受影响。写入带版本校验：如果其他写入者先存了结果，则什么都不添加。

由日志记录的内容引出三个限制：

- **每个会话同时只运行一个调用**：日志不记录某轮是否仍在运行。对一个工具仍在运行的会话发起第二次调用，会像面对被放弃的暂停那样看到同一个未决工具调用并补答它；真实结果随后作为第二个答案到达，被读取护栏丢弃。对同一会话的两个并发调用也会交错其消息。请在应用中把同一会话的调用串行化。
- **新输入结束暂停**：一旦接受了新消息，被暂停的调用就会被补答。之后不要再恢复那个确认：它的工具结果会成为第二个答案。要记录“人拒绝了”，请在接受新消息前自行拒绝这些调用；参见[[122 Session ChatClient Integration|文档中的「被放弃的暂停 (Abandoned Pauses)」]]。
- **全有或全无**：为部分未决调用带来结果的请求整体不受影响；读取护栏随后会把回复和这些结果从提示词中丢弃。

## 流式与线程 (Streaming and threads)

两个 advisor 都在 `Scheduler`（默认 `BaseAdvisor.DEFAULT_SCHEDULER`）上执行会话读写，`call()` 和 `stream()` 均如此。在流中，回复的聚合和压缩会发布回该调度器，因此不会在模型的流式线程上运行任何东西。流式分片不携带 `RESPONSE_EVENT_IDS_CONTEXT_KEY`。

## 相关笔记

- [[116 Session Memory]]
- [[117 Session Concepts]]
- [[118 Session Event Filtering]]
- [[120 Session Recall]]
- [[121 Session System Messages]]
- [[004 Chat Client API]]
