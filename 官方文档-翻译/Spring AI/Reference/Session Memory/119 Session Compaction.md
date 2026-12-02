---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/session/compaction.html
status: 已完成
---

# 压缩 (Compaction)

> 原文：https://docs.spring.io/spring-ai/reference/api/session/compaction.html（Spring AI 2.1.0 Reference）

随着对话增长，它会超出模型的上下文窗口。压缩（compaction）在保持对话连贯的同时把活动视图缩减到合适大小。两个抽象驱动它：**触发器（trigger）**决定何时，**策略（strategy）**决定什么离开视图。

## 入口 (Entry point)

`SessionService.compact(id, trigger, strategy)` 在活动视图上评估触发器，只在触发时运行策略。策略的结果被记录为一个 `COMPACTION` 边界事件，后跟摘要事件，通过一次带版本校验的追加完成；当没有内容需要离开视图时，什么都不写。日志绝不被修改：边界只是指明从那时起构成视图的事件。

```java
CompactionResult result = sessionService.compact(sessionId,
        new TurnCountTrigger(20),
        WindowCompactionStrategy.builder().lastTurns(10).build());

result.isUnchanged();           // nothing left the view, nothing was written
result.coveredEvents();         // the events that left the view; they stay in the log
result.pinnedEvents();          // kept first in the view: the system prompt, a preamble, a prior summary
result.preservedEvents();       // the recent events kept verbatim
result.summary();               // the summary turn, as messages; empty for a plain window
result.tokensEstimatedSaved();  // an estimate, net of the summary

// Compact unconditionally
sessionService.compact(sessionId, request -> true, strategy);
```

配合 `ChatClient` 时，[[122 Session ChatClient Integration|`SessionTurnAdvisor`]] 会在调用返回后调用一次 `compact`，因此应用很少需要自己调用。

> 🖼️ 原文配图：压缩相关类型（`session/session-compaction-classes.svg`）；一次压缩的端到端时序（`session/session-compaction-sequence.svg`）。

## 触发器 (Triggers)

`CompactionTrigger` 是一个函数式接口，基于 `CompactionRequest` 做决定：会话、其活动视图，以及视图的轮次计数。

```java
// More than 20 turns in the view: the non-synthetic user messages are counted
new TurnCountTrigger(20);

// The view's estimated tokens reach 4000
TokenCountTrigger.builder().threshold(4000).build();
TokenCountTrigger.builder().threshold(4000).tokenCountEstimator(myEstimator).build();

// Any of several
CompositeCompactionTrigger.anyOf(new TurnCountTrigger(20), TokenCountTrigger.builder().threshold(4000).build());
```

`TokenCountTrigger` 统计发送给模型的内容：最新的已存储系统消息、摘要和对话，使用 `TokenCountEstimator`（默认 JTokkit）——与 token 预算使用的度量相同，因此阈值和预算用同一单位表达。

## 窗口策略 (The window strategy)

`WindowCompactionStrategy` 把近期对话保留在视图中，覆盖其余部分。`CompactionWindow` 决定保留多少：最后若干事件、最后若干轮次，或在 token 预算内能容纳的部分。

```java
WindowCompactionStrategy.builder().lastEvents(20).build();     // the default window: the last 20 events
WindowCompactionStrategy.builder().lastTurns(10).build();      // the last 10 turns
WindowCompactionStrategy.builder().tokenBudget(4000).build();  // what fits in 4000 estimated tokens

WindowCompactionStrategy.builder()
    .window(CompactionWindow.lastTurns(10))
    .tokenCountEstimator(myEstimator)                           // for a token budget and the saved estimate
    .build();
```

| 窗口 | 保留 | 最适合 |
| --- | --- | --- |
| `lastEvents(n)` | 最后 `n` 个对话事件 | 可预测、零成本的窗口 |
| `lastTurns(n)` | 最后 `n` 个完整轮次，窗口跟随对话形态：十个短轮次和十个工具密集轮次都算十个 | 按轮次组织的对话 |
| `tokenBudget(maxTokens)` | 估算 token 能装进预算的最新事件，作为连续后缀（先扣除固定事件的 token） | 硬性上下文窗口限制 |

### 一次压缩 (One pass)

无论窗口是什么，一次压缩做的事情相同：

> 🖼️ 原文配图：窗口策略如何选择切分点（`session/session-compaction-activity.svg`）。

1. 最新的已存储系统消息被固定在视图最前，绝不被摘要。每个更早的已存储系统消息被取代，并在任何一次真正切分的压缩中离开视图——无论它在哪里，哪怕位于保留窗口之内。
2. 第一轮之前的事件（预置的前导内容）也被固定。
3. 没有摘要器时，上一次压缩留下的摘要被固定并结转；有摘要器时，它作为“前一个摘要”交给摘要器，并被新摘要覆盖。
4. 窗口给出轮次之间的粗略切分点。切分点向前移动到下一轮次起点，因此轮次绝不被拆分；当它会覆盖一切时回退到最新一轮，因此即使最新一轮单独超出窗口也会保留。
5. 切分点之前的轮次离开视图（被覆盖），其余保留（preserved）。

固定事件不占用事件窗口或轮次窗口的名额，且在 token 预算中被最先扣除。请把 token 预算设置得让固定事件为对话留出空间，或者把系统提示词放在会话之外。

无论窗口是什么，都有两个保证：

- **保留的窗口从轮次起点开始**：工具结果或助手回复绝不会在缺少开启其轮次的用户消息的情况下被保留。
- **最新一轮总是被保留**：当它单独超出窗口时（例如一个很长的工具调用循环），它照样保留，因此压缩绝不会覆盖正在进行的轮次。当没有可切分的轮次时，什么都不覆盖，也不调用摘要器。

```
Window of 3 events   [u1, a1, u2, a2a, | a2b, u3, a3]   the raw cut lands inside turn 2
Kept                 [u1, a1, u2, a2a, a2b, | u3, a3]   moved to the next turn start
```

### 棘手情形 (The tricky cases)

`S` 是已存储的系统消息，`U` 和 `A` 是用户和助手消息，`Σ` 是摘要轮次。

| 情形 | 压缩前视图 | 窗口 | 压缩后视图 | 被覆盖 |
| --- | --- | --- | --- | --- |
| 切分点落在轮次中间 | `U1 A1 U2 A2a A2b U3 A3` | `lastEvents(3)` | `U3 A3` | `U1 A1 U2 A2a A2b` |
| 最新一轮单独超出窗口 | `U1 A1 U2 A2 A3 A4` | `lastEvents(2)` | `U2 A2 A3 A4` | `U1 A1` |
| 整个历史就是一个超大轮次 | `U1 A1 A2 A3` | `lastEvents(2)` | 不变 | 无 |
| 会话中途更新系统消息，无需切分 | `S:v1 U1 A1 S:v2 U2 A2` | `lastEvents(20)` | 不变 | 无 |
| 系统提示词存储在旧轮次中 | `U1 S A1 U2 A2 U3 A3` | `lastEvents(2)` | `S U3 A3` | `U1 A1 U2 A2` |
| 含系统提示词的 token 预算（11 token，轮次 21） | `S U A U A` | `tokenBudget(45)` | `S U A` | 较旧的轮次 |
| 带前一个摘要的摘要器 | `Σold U1 A1 U2 A2 U3 A3` | `lastEvents(2)` + 摘要器 | `Σnew U3 A3` | `Σold U1 A1 U2 A2` |

第四种情形中 `S:v1` 会留在视图里直到某次切分覆盖它；反正 advisor 只使用最新的已存储系统消息。第六种情形中，系统提示词的 token 先从预算中扣除，剩下 34，因此只有最新一轮能装下；没有它时两轮（42）都能装下。

## 摘要离开视图的内容 (Summarizing what leaves the view)

`CompactionSummarizer` 把被覆盖的轮次浓缩为代替它们的摘要轮次：一条用户“影子提示（shadow prompt）”和一条助手摘要，因此模型仍然看到用户/助手交替。它是一个函数式接口，接收 `SummaryRequest`（会话、在其上构建的前一个摘要、被覆盖事件、以及为保持连续性而提供的保留事件），返回摘要轮次的消息。返回空消息的摘要器表示拒绝：视图保持原样、什么都不写，因此一次失败的模型调用绝不会丢失历史。

`ChatModelSummarizer` 请 `ChatModel` 生成滚动摘要，如果想用更小的模型来做，可以配置自己的 `ChatOptions`。前一个摘要作为上下文反馈回去，因此每个摘要都在前者基础上构建，前 `overlapSize` 个保留事件会被引用以保持连续性；已存储的系统消息绝不包含在内。

```java
CompactionStrategy strategy = WindowCompactionStrategy.builder()
    .lastTurns(10)
    .summarizer(ChatModelSummarizer.builder(chatModel)
        .chatOptions(ChatOptions.builder().model("small-model").build())  // optional: the summarizing call's options
        .overlapSize(2)                             // preserved events quoted for continuity; 2 by default
        .systemPrompt("...")                        // optional: the summarizing call's system prompt
        .shadowPrompt("Fasse unser Gespräch zusammen.")  // optional: the user message that opens the summary turn
        .eventFormatter(event -> ...)               // optional: how an event is rendered in the prompt
        .onSummarizationFailure(request -> ...)     // optional: called on a failed call or a blank reply
        .build())
    .build();
```

摘要调用直接发给 `ChatModel`：没有任何 advisor 看到它，它也绝不作为对话被存储。

模型调用失败、返回 null 或空白回复时记录 `WARN` 日志并调用失败回调，视图保持不变。模型调用抛出的异常会从 `SessionService.compact` 向外传播；`SessionTurnAdvisor` 捕获并记录它，因此用户的调用仍然成功。

`EventText.of(event)` 是事件的一行式渲染，token 估算和默认提示词都使用它：`User: ...`、`Assistant: ...`、`Assistant [tool calls: name(args)]`、`Tool [responses: name -> data]`。因此工具调用和工具结果按完整渲染计数，而不是按其 `getText()`（两者都是 `null`）。

## 一次压缩如何被记录 (How a pass is recorded)

策略回答一个问题：视图现在应该是什么样？存储被问的是另一个问题：我写什么？无论策略是什么，答案只有一种形态：一个 `COMPACTION` 事件（payload 是 `CompactionBoundary`），后跟每条摘要消息一个合成 `MESSAGE` 事件，通过 `appendEvents(sessionId, events, expectedVersion)` 追加。

- **视图按 id 指明，而不是按位置**：边界按视图顺序列出固定、摘要和保留事件的 id；在第一个边界之前就已存储的固定系统消息会被之后每个边界再次指明。
- **未被指明的即被覆盖**：被覆盖事件不被列出；`coveredEventCount` 和 `tokensEstimatedSaved` 保留用于报告。
- **视图在每次读取时投影**：`CompactionBoundary.project(log)` 用最新边界的 id 对照日志解析，然后追加边界之后的每个事件。边界自身和更旧的边界都不在视图中。

```
log before      U1 A1 ⊥1 Σold U2 A2 U3 A3
view before     Σold U2 A2 U3 A3                 (⊥1 names Σold; U2 A2 U3 A3 follow it)

a summarizing pass with lastEvents(2):
  covered   = [Σold U2 A2]      pinned = []      preserved = [U3 A3]      summary = [Σnew]

appended        ⊥2 {summary: [Σnew], preserved: [U3, A3]}   Σnew

log after       U1 A1 ⊥1 Σold U2 A2 U3 A3 ⊥2 Σnew
view after      Σnew U3 A3
```

每个已有事件保持其位置和内容。`Σold` 留在日志中，因此它仍然展示这次压缩之前模型被告知的内容。新摘要是被投影放到 `U3` 之前的，而不是靠写入：写入是纯追加，这既保持了廉价，也让日志成为忠实的记录。

## 相关笔记

- [[116 Session Memory]]
- [[117 Session Concepts]]
- [[118 Session Event Filtering]]
- [[120 Session Recall]]
