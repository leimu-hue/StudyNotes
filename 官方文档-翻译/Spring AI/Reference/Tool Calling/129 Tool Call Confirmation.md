---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/tools/tool-call-confirmation.html
status: 已完成
---

# 工具调用确认 (Tool Call Confirmation)

> 原文：https://docs.spring.io/spring-ai/reference/api/tools/tool-call-confirmation.html（Spring AI 2.1.0 Reference）

有些工具不应该只因模型要求就运行。订机票、删文件、发邮件都是人可能想先批准的操作。Spring AI 允许你把这类工具标记为需要确认。当模型调用其中一个时，工具调用循环**暂停**：该回复的任何工具调用都不运行，回复带着等待决策的调用回到你的应用。你的应用把它们展示给人，按人的决定运行该回复的调用，并带着结果继续对话。

循环在等待期间不保留任何东西。暂停是一次普通响应，恢复是一次普通请求。这让该特性在框架侧保持无状态，并且只要你的应用保留对话就能在重启后存活。

> 注意：工具调用确认自 Spring AI 2.1.0 起可用。

## 工作原理 (How It Works)

确认检查位于 `ToolCallingManager`——执行工具调用的组件。管理器的每个调用方都会获得它，包括 `ToolCallingAdvisor` 循环、自定义循环和[[065 Tool Calling|用户控制的工具执行 (user-controlled execution)]]。

1. 模型回复一个或多个工具调用。
2. 在该回复的任何调用运行之前，管理器询问其 `ToolCallConfirmationPolicy` 哪些调用需要确认。
3. 只要有任何一个需要，管理器抛出 `ToolCallConfirmationRequiredException`，该回复什么都不运行。
4. `ToolCallingAdvisor` 捕获异常并把回复返回给调用方，在响应元数据中列出等待决策的调用的键（key）。键通常是调用的 id。
5. 你的应用为该回复的每个工具调用收集一个 `ToolCallDecision`：允许，或附带消息拒绝。
6. 你的应用通过 `ToolCallingManager.executeToolCalls(prompt, reply, decisions)` 带着这些决策运行该回复的调用。被允许的调用运行，被拒绝的调用以决策的消息作为结果回答模型而不运行。
7. 你的应用把工具结果作为下一条请求发给模型，对话继续。

## 标记需要确认的工具 (Marking Tools That Need Confirmation)

默认策略下，工具的元数据说需要确认就需要确认。对 `@Tool` 方法，设置 `requiresConfirmation`：

```java
class BookingTools {

    @Tool(description = "Book a flight", requiresConfirmation = true)
    String bookFlight(String flightNumber) {
        return bookingService.book(flightNumber);
    }

    @Tool(description = "Get the status of a flight")
    String flightStatus(String flightNumber) {
        return bookingService.status(flightNumber);
    }

}
```

对编程式工具，在 `ToolMetadata` 上设置：

```java
ToolCallback bookFlight = FunctionToolCallback.builder("bookFlight", bookingService::book)
    .description("Book a flight")
    .inputType(BookingRequest.class)
    .toolMetadata(ToolMetadata.builder().requiresConfirmation(true).build())
    .build();
```

`flightStatus` 的调用照常运行。同时要求 `flightStatus` 和 `bookFlight` 的回复整体暂停，让人在该回复的任何部分运行之前对它做出决定。

## 确认策略 (Confirmation Policy)

`ToolCallConfirmationPolicy` 决定哪些调用需要确认。它能看到工具调用（含名称和参数）以及该调用将使用的工具的元数据。

| 策略 | 需要确认的调用 |
| --- | --- |
| `ToolCallConfirmationPolicy.fromToolMetadata()` | 标记了 `requiresConfirmation` 的工具的调用。这是默认值。 |
| `ToolCallConfirmationPolicy.forTools("bookFlight", "cancelBooking")` | 指定名称工具的调用，无论其元数据如何。适用于你不拥有的工具（如 MCP 工具）。 |
| `ToolCallConfirmationPolicy.none()` | 没有调用。 |
| `policy.or(other)` | 任一策略指名的调用。 |

策略是函数式接口，因此也可以看参数：

```java
ToolCallConfirmationPolicy expensiveTransfers = (toolCall, toolMetadata) ->
        toolCall.name().equals("transferMoney") && amountOf(toolCall.arguments()) > 1_000;
```

在 `ToolCallingManager` 上配置策略，并把该管理器传给工具调用 advisor：

```java
ToolCallingManager toolCallingManager = ToolCallingManager.builder()
    .toolCallConfirmationPolicy(ToolCallConfirmationPolicy.fromToolMetadata()
        .or(ToolCallConfirmationPolicy.forTools("deleteFile")))
    .build();

ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(ToolCallingAdvisor.builder().toolCallingManager(toolCallingManager).build())
    .defaultTools(new BookingTools())
    .build();
```

恢复时用同一个管理器运行决策。

### Spring Boot

自动配置的 `ToolCallingManager` 默认遵守 `requiresConfirmation` 标志。`ChatClient` 和工具搜索（Tool Search Tool）自动配置使用该管理器，你的应用恢复时也可以通过注入使用它。

用属性指名更多工具，例如无法加注解的工具（如 MCP 工具）：

```properties
spring.ai.tools.confirmation.tools=deleteFile,transferMoney
```

请使用模型看到的名称（含任何前缀），因为匹配不到工具的名称不起作用。

对于查看调用本身的规则，声明 `ToolCallConfirmationPolicy` Bean：

```java
@Bean
ToolCallConfirmationPolicy largeTransfers() {
    return (toolCall, toolMetadata) -> toolCall.name().equals("transferMoney")
            && amountOf(toolCall.arguments()) > 1_000;
}
```

自动配置用 `or` 组合标志、属性和每个策略 Bean：任何一方说需要确认就需要确认。因此属性和 Bean 只能增加需要确认的调用，绝不能减少。停止遵守 `requiresConfirmation` 标志的唯一方法是显式禁用它，启动时会记录警告：

```properties
spring.ai.tools.confirmation.enabled=false
```

只在无人可确认的场合这样做（测试、批处理）。列出的工具和策略 Bean 仍然生效。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.tools.confirmation.enabled` | 标记 `requiresConfirmation` 的工具的调用是否需要人工确认。 | `true` |
| `spring.ai.tools.confirmation.tools` | 无论元数据如何都需要确认的工具名称。 | — |

要完全掌控策略，请声明自己的 `ToolCallingManager` Bean，它会替换自动配置的那个。

## 识别暂停的回复 (Recognizing a Paused Reply)

暂停的回复是一个普通的 `ChatResponse`，其助手消息持有工具调用。`ToolCallDecisions.awaitingDecision(response)` 返回等待决策的调用的键，对任何其他响应返回空列表。键通常是调用的 id，见下文“工具调用键”。

```java
ChatResponse reply = chatClient.prompt()
    .user("Book flight VX205 for tomorrow")
    .call()
    .chatResponse();

List<String> awaiting = ToolCallDecisions.awaitingDecision(reply);
if (!awaiting.isEmpty()) {
    List<AssistantMessage.ToolCall> toolCalls = reply.getResult().getOutput().getToolCalls();
    // Show the calls, with their names and arguments, to the person
}
```

> 重要：用 `chatResponse()` 或 `chatClientResponse()` 读取回复。`content()` 返回暂停回复的文本（通常为空），不会给出循环已暂停的任何迹象。流式的 `content()` 只是结束。

这些键指名需要确认的调用。决策仍必须覆盖该回复的**每一个**调用，见下文“决策”。

流式时，回复的文本照常流出，最后一个分片携带工具调用和 awaiting 键。请检查最后一个分片，因为聚合后的响应不携带这些键：

```java
List<ChatResponse> chunks = chatClient.prompt()
    .user("Book flight VX205 for tomorrow")
    .stream()
    .chatResponse()
    .collectList()
    .block();

ChatResponse last = chunks.get(chunks.size() - 1);
List<String> awaiting = ToolCallDecisions.awaitingDecision(last);
```

最后一个分片保留回复的 finish reason，因此循环之外的 advisor 照常看到轮次结束。

### 工具调用键 (Tool Call Keys)

决策按键指名回复的调用。调用的键就是它的 id。有些模型提供商返回不带 id 的工具调用，且一条回复可能给两个调用相同的 id。这类调用改按其在回复中的位置指名：第一个调用为 `#0`，第二个为 `#1`，依此类推。

`ToolCallDecisions.toolCallKeys(message)` 按 `message.getToolCalls()` 的顺序返回回复各调用的键，因此你可以把每个调用展示在它的键旁边：

```java
AssistantMessage message = reply.getResult().getOutput();
List<String> keys = ToolCallDecisions.toolCallKeys(message);
for (int i = 0; i < keys.size(); i++) {
    AssistantMessage.ToolCall toolCall = message.getToolCalls().get(i);
    // Show toolCall.name() and toolCall.arguments() for keys.get(i)
}
```

回复本身从不被修改：暂停的回复和工具结果携带模型给出的原样 id。位置键取决于回复工具调用的顺序，因此请以存储时的原样（调用保持原顺序）恢复。

## 决策 (Decisions)

`ToolCallDecisions` 为暂停回复的每个工具调用持有一个 `ToolCallDecision`：

```java
ToolCallDecisions decisions = ToolCallDecisions.of(
        ToolCallDecision.allow("call_1"),
        ToolCallDecision.deny("call_2"),
        ToolCallDecision.deny("call_3", "The user wants an aisle seat, ask again."));
```

- `allow(key)`：让该调用运行。
- `deny(key)`：以 `ToolCallDecision.DEFAULT_DENY_MESSAGE` 作为该调用的结果回答模型。
- `deny(key, message)`：以你的消息回答模型，让它可以反应，例如向用户提问。

管理器在任何东西运行前强制三条规则，违反时抛 `IllegalArgumentException`：

- **回复的每个调用都需要决策**，包括策略没标记的调用。恢复时不再询问策略，因此调用不会因为期间工具或策略变化而溜过去。
- **决策必须指名回复中的一个调用。**
- **被允许的调用只能用提示词携带的工具运行**。恢复绝不回退到按名称解析工具。

## 恢复对话 (Resuming the Conversation)

用模型作答时所用的提示词（携带工具）、暂停的回复，通过管理器运行决策。结果的对话历史以该回复和一条 `ToolResponseMessage` 结尾，后者按模型要求的顺序为每个调用持有一个结果。

如何继续取决于谁保留对话。

### 你的应用保留对话

把对话作为提示词传入并继续发送完整历史：

```java
ToolCallingChatOptions options = ToolCallingChatOptions.builder()
    .toolCallbacks(ToolCallbacks.from(new BookingTools()))
    .build();

// The conversation the model answered with the paused reply
Prompt prompt = new Prompt(conversation, options);

ToolExecutionResult result = toolCallingManager.executeToolCalls(prompt, reply, decisions);

String answer = chatClient.prompt()
    .messages(result.conversationHistory())
    .call()
    .content();
```

提示词可以以暂停回复本身结尾，此时历史中只持有它一次。

### 聊天记忆 Advisor 保留对话

> 注意：`MessageChatMemoryAdvisor` 与 `ChatMemory` API 自 2.1.0 起弃用、3.0.0 移除，改用[[116 Session Memory|会话记忆 (session memory)]]；参见 [[064 Chat Memory#迁移到会话记忆-migrating-to-session-memory|迁移到会话记忆]]。

记忆已持有用户消息和暂停的回复。只发送工具结果——历史的最后一条消息：

```java
ToolExecutionResult result = toolCallingManager.executeToolCalls(
        new Prompt(List.of(), options), reply, decisions);

List<Message> history = result.conversationHistory();

String answer = chatClient.prompt()
    .messages(history.get(history.size() - 1))
    .advisors(a -> a.param(MemoryAdvisor.CONVERSATION_ID, conversationId))
    .call()
    .content();
```

这对记忆 advisor 在[[065 Tool Calling|循环之外]]（默认）和[[065 Tool Calling|循环之内]]都成立。两种情况下记忆最终都拥有：用户消息、带工具调用的回复、工具结果、最终回答——这正是模型提供商期望的顺序。

### 带多个回合的轮次 (Turns With Several Rounds)

一轮可以在暂停前先运行工具。例如模型先用不设门禁的工具查航班，再用设门禁的工具要求订票。暂停的响应只携带暂停的那条回复，不带该轮更早的回合：它们的工具调用和工具结果留在循环内部。

这些回合最终去哪取决于记忆 advisor 的位置：

- **循环之外**（默认）：记忆永远看不到它们。恢复后的请求到达模型时缺少早期结果，因此模型可能缺少它据以发起暂停调用的信息。自己保留对话的应用有同样的缺口，因为它只收到暂停的回复。
- **循环之内**：记忆在每个回合发生时存储它。恢复后的请求携带整轮，包括早期的工具调用和结果。

如果你应用的轮次可能在设门禁的工具之前运行工具，请把记忆 advisor 放在循环之内：

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory)
        .order(ToolCallingAdvisor.DEFAULT_ORDER + 100)
        .build())
    .defaultTools(new BookingTools())
    .build();
```

自动注册的 `ToolCallingAdvisor` 随后只转发每轮最新的消息，历史交给记忆。如果你自行注册 `ToolCallingAdvisor`，在其 builder 上调用 `disableInternalConversationHistory()`。恢复方式如“聊天记忆 Advisor 保留对话”所示。循环之内，记忆会存储工具调用和工具结果，请确认你的 `ChatMemoryRepository` 支持它们。参见 [[065 Tool Calling|工具调用：循环之内 (Tool Calling: Inside the Loop)]]。

### 直接返回 (Return Direct)

当回复的每个调用都被允许、且被调用的每个工具都是 `returnDirect = true` 时，`result.returnDirect()` 为 `true`。此时工具结果就是答案，模型无需看到它们。用 `ToolExecutionResult.buildGenerations(result)` 把它们转成给调用方的 generation。被拒绝的调用总是把结果发回模型。

### 工具调用次数限制 (Tool Call Limits)

[[065 Tool Calling|工具调用次数限制 (tool call limits)]]作用于被允许的调用。恢复时管理器统计它在提示词中找到的当前轮次的调用，因此不含该轮早期回合的提示词统计到的调用更少。超出限制时管理器向你的应用抛出 `ToolCallLimitExceededException`，因为没有循环可以把它变成回复。

## 安全考量 (Security Considerations)

管理器会带着参数运行你给它的回复中的工具调用。**从终端用户无法更改的存储中读取暂停的回复**：你自己的对话存储、聊天记忆或会话日志。绝不要从客户端请求里取。能编辑回复的客户端可以用任意参数运行任意工具，还能批准调用本身。

框架不会：

- **认证批准者**：检查做决定的人是否有权批准该调用是你应用的职责。
- **防重放**：同一组决策运行两次就是运行工具两次。请让恢复具有幂等性，或记录某个暂停已被处理。
- **净化拒绝消息**：拒绝消息作为工具结果发给模型。把提供决策者的输入当作模型输入对待。

## 被放弃的暂停 (Abandoned Pauses)

如果人始终不做决定，聊天记忆会持有带工具调用却没有工具结果的回复。大多数模型提供商在下一次请求时拒绝这样的对话。在接受有未决暂停的对话的新输入之前，请先处理该暂停，例如以“The user moved on.”之类的消息拒绝它的所有调用。

使用[[122 Session ChatClient Integration#工具调用完整性-tool-call-integrity|会话记忆]]时，`SessionTurnAdvisor` 会在下一轮开始时以中性的“No result was recorded for this tool call.”补答未决暂停的调用，因此即使你不处理暂停，对话也保持有效。当模型应该知道“人拒绝了”时，请自行拒绝这些调用。接受新输入之后，不要再恢复那个暂停。

## 工具搜索 (Tool Search Tool)

工具调用确认与[[067 Tool Search Tool|工具搜索工具 (Tool Search Tool)]]协同工作。搜索披露的工具携带其元数据，因此披露出的、标记 `requiresConfirmation` 的工具像其他工具一样暂停循环。恢复时携带你的完整工具集——与你在 `ChatClient` 上配置的相同。

循环只返回暂停的回复，不带其之前的搜索回合，与任何“带多个回合的轮次”相同。记忆 advisor 在循环之内时，记忆保留那些回合，恢复后披露的工具会再次提供。否则模型只再次看到搜索工具，需要别的工具时重新搜索。

## 自定义工具调用管理器 (Custom Tool Calling Managers)

`ToolCallingManager.executeToolCalls(Prompt, ChatResponse, ToolCallDecisions)` 是会抛 `UnsupportedOperationException` 的默认方法。委托给 `DefaultToolCallingManager` 的自定义管理器也应委托该方法，如 `GoogleGenAiToolCallingManager` 所做。

## 另见 (See Also)

- [[065 Tool Calling|工具调用：用户控制的工具执行 (User-Controlled Tool Execution)]] —— 自己驱动整个循环
- [[066 ToolCallingAdvisor|ToolCallingAdvisor]] —— 会暂停的循环
- [[065 Tool Calling|工具调用：记忆与工具循环 (Memory and the Tool Loop)]] —— 记忆 advisor 位置
- [[067 Tool Search Tool|工具搜索工具 (Tool Search Tool)]] —— 渐进式工具披露

## 相关笔记

- [[065 Tool Calling]]
- [[066 ToolCallingAdvisor]]
- [[116 Session Memory]]
- [[114 Upgrade Notes]]
