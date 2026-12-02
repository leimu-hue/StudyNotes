---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/session/system-messages.html
status: 已完成
---

# 系统消息 (System Messages)

> 原文：https://docs.spring.io/spring-ai/reference/api/session/system-messages.html（Spring AI 2.1.0 Reference）

系统消息告诉模型如何表现：人设、规则、输出格式。会话把它视为**配置（configuration）**而非对话的一部分，本页说明各项工作分别属于谁。

简而言之：

- **把系统消息挡在会话之外**：每次请求都由你的代码提供系统提示词，把会话级设置放在 `Session.metadata` 中。这样会话只持有对话。
- **库默认强制这一点**：除非启用 `allowSystemMessages`，否则 `DefaultSessionService` 拒绝已存储的 `SystemMessage`。若启用，则**最新的已存储系统消息胜出**：它是会话的系统提示词，更早的被取代，并在之后某次压缩切分时离开视图。
- **集成层**只使用最新的已存储系统消息、把系统消息放在最前、丢弃完全重复的条目，并且不在工具循环内重发历史。`SessionMemoryAdvisor` 为 `ChatClient` 做这些事；任何其他集成必须自己做。

## 对话还是配置？ (Conversation or configuration?)

对话是参与者之间交流的记录：用户、助手，以及助手调用的工具。每条记录都是某个参与者在某个时间点说过或做过的事，其位置很重要。会话存储、过滤和压缩的正是这份记录。

系统消息通常由别人撰写：部署智能体的开发者。有几点把它标记为配置：

- **作者不同**：没有参与者说过它；它来自代码或模板。
- **生命周期不同**：它随应用一起版本化和部署，一次性适用于所有会话；对话条目属于单个会话且永不改变。
- **没有有意义的位置**：“始终用法语回答”在第 1 轮和第 50 轮含义相同。
- **模型 API 把它当作独立输入**：Anthropic 的 `system` 参数、Gemini 的 `system_instruction` 和 OpenAI 的 `instructions` 都在消息列表之外。

把配置当作对话存储会在记忆框架中引发众所周知的问题：应用修改后提示词变得陈旧、同时按请求发送时会重复、会被裁剪或摘要掉、在历史中重写它会破坏提示词缓存（prompt caching）。因此大多数对话记忆框架都在每次请求时重发系统提示词并把它排除在存储的历史之外，会话也是为同样的方式设计的。

但并非每条指令都是配置。有些发生在特定时间点，其位置很重要：“用户刚刚升级到 premium”“现在把你交接给计费智能体”。这些是对话：把它们作为用户消息、或应用自定义事件发送，让它们随其轮次一起被压缩。

## 库做什么 (What the library does)

以下规则对所有集成都成立，因为 `SessionService`、各存储库和压缩策略实现了它们。

**只存储你追加的内容，默认不存系统消息。** 库从不创建或注入系统消息：日志持有的恰好是集成传给 `appendEvent` 或 `appendMessage` 的消息。`DefaultSessionService` 会以 `IllegalArgumentException` 拒绝包装 `SystemMessage` 的事件，并在异常中说明替代方案。这能捕获自定义集成中的常见错误：每轮都把整个提示词（含系统提示词）追加进去。只有 `DefaultSessionService` 强制该规则；自定义 `SessionService` 或直接访问 `SessionRepository` 不受检查。

**返回视图，而不是日志。** `getActiveMessages(id)` 和 `getEvents(id, EventFilter.active())` 在第一次压缩前按日志顺序返回视图；压缩之后，视图以被固定的最新系统消息开始，然后是摘要，然后是保留和后续事件。读取不对系统消息去重；那留给集成层。

**压缩：最新的已存储系统消息胜出。** 如果存储了系统消息，最新的那条就是会话的系统提示词；存新的会替换旧的，因此它必须携带完整的预期内容。压缩把它固定在视图最前，绝不覆盖或摘要它，也不占用事件窗口或轮次窗口的名额；token 预算会扣除它的 token，因为它随对话一起发送。更早的被取代：下一次真正切分的压缩会覆盖它们——无论在哪，哪怕在保留窗口内——且绝不摘要它们。任何时刻最多只有一条已存储系统消息处于活动状态，因此每轮存一条的集成无法让视图膨胀。

## 集成层做什么 (What the integration does)

构建发送给模型的提示词的一方负责这些步骤：

1. **每次请求都提供系统提示词**，来自代码或由 `Session.metadata` 渲染；不要把它追加到会话。
2. **只加载活动视图**：`getActiveMessages(id)` 或 `getEvents(id, EventFilter.active())`。
3. **只使用已加载历史中最新的已存储系统消息**，并把系统消息放在最前：许多模型会拒绝或忽略不在开头的系统消息。
4. **丢弃完全重复的条目**，例如既被存储又随请求提供的系统消息；不要合并或改写文本，这样提示词对提示词缓存保持字节级稳定。
5. **只持久化对话**：用户消息、模型回复、工具调用与结果。
6. **在工具调用循环中**，不要把已存储历史加到已经携带它的提示词上。
7. **一轮结束后触发器触发时执行压缩**。

`SessionMemoryAdvisor` 为 `ChatClient` 实现了以上全部。

> 🖼️ 原文配图：记忆 advisor 如何构建提示词（`session/session-prompt-assembly-activity.svg`）。

系统提示词来自 `defaultSystem` 或 `.system(...)`，永不被持久化；在已存储的系统消息中，advisor 只发送最新的那条，把每个 `SystemMessage` 放在最前，完全重复的只发一次，并在工具循环内只前置本轮提示词尚未携带的历史。

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultSystem("You are a helpful travel assistant. Answer concisely in {language}.")
    .defaultAdvisors(SessionAdvisors.builder(sessionService).build())
    .build();

// Session setup rendered from Session.metadata on each request; a per-request
// .system(s -> s.text(...)) would replace the default system text, so pass only the parameter
String answer = chatClient.prompt()
    .system(s -> s.param("language", session.metadata().get("language")))
    .user(question)
    .advisors(SessionAdvisors.session(session.id()))
    .call()
    .content();
```

直接基于会话服务构建的智能体（用自己的循环或别的框架）要自己实现这些步骤：读 `getEvents(id, EventFilter.active())`，若有则取最新的非合成 `SYSTEM` 事件作为已存储提示词，把系统消息放最前并按文本去重，追加对话消息，调用模型，最后只持久化用户消息和回复。

## 何时可以存储系统消息 (When storing a system message is acceptable)

当指令无法在每次请求时由代码提供时，支持存储，例如会话由一个服务创建、由另一个不了解其配置的服务继续。先启用它，因为默认关闭：

```java
SessionService sessionService = DefaultSessionService.builder()
    .sessionRepository(sessionRepository)
    .allowSystemMessages(true)
    .build();
```

或使用自动配置属性 `spring.ai.session.allow-system-messages=true`。然后存储会话的系统提示词；它保持活动并受压缩保护，直到存入新的：

```java
sessionService.appendMessage(session.id(), new SystemMessage("Answer in French."));
// later: the latest one wins, the previous one is superseded
sessionService.appendMessage(session.id(), new SystemMessage("Answer in German."));
```

请牢记权衡：它不会随你的代码变化而变化，它的 token 每次请求都会发送并计入 token 预算，自定义循环仍需选取最新一条、放最前并去重。

## 相关笔记

- [[116 Session Memory]]
- [[117 Session Concepts]]
- [[119 Session Compaction]]
- [[122 Session ChatClient Integration]]
