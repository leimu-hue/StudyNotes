---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html
status: 已完成
---

# ChatModel 工具调用 (ChatModel Tool Calling)

> 原文：https://docs.spring.io/spring-ai/reference/api/tools/chatmodel-tool-calling.html（Spring AI 2.0.2 Reference）

`ChatModel` 是与对话提供商交互的底层请求/响应接口。它接受工具定义、把它们发送给模型，并返回模型的响应。该响应中的工具调用**不会**被自动执行——那是调用方的责任。

对大多数应用而言，推荐入口是 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|`ChatClient`]]：它通过 [[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor|`ToolCallingAdvisor`]] 处理工具调用循环，与记忆和可观测性顾问器组合，并支持自动配置扩展点。本页面向有意使用更底层路径的用户。

## 何时直接使用 `ChatModel` (When to Use `ChatModel` Directly)

以下情况适合直接用 `ChatModel`：

- 你不想要顾问器链（不要记忆顾问器、不要可观测性顾问器、不要 `ToolCallingAdvisor`）。
- 你要把工具调用集成进一个自己拥有循环的自定义编排器（领域专用的工作流引擎、非 Spring 的智能体框架）。
- 你在 Spring AI 之上构建基础设施——例如一个自定义的 `ChatClient` 实现，或一个暴露自己更高层 API 的库。

除此之外的一切场景——对话应用、RAG、智能体工作流、工具密集的助手——都请使用 `ChatClient`。

## 没有内部工具执行 (No Internal Tool Execution)

`ChatModel` 不执行工具调用。`ChatModel.call(prompt)` 与 `ChatModel.stream(prompt)` 返回模型的原始响应，其中包含任何工具调用请求，但不执行它们。执行所请求的工具并重新调用模型是调用方的责任——参见[手动驱动循环](#手动驱动循环-driving-the-loop-manually)。

> **注意**：如果你来自 Spring AI 1.x（那时每个 `ChatModel` 都运行自己的内部工具执行循环），请参见[[Java/Spring AI/114 Upgrade Notes|从 1.x 升级工具调用到 2.0（Upgrading Tool Calling from 1.x to 2.0）]]了解变更内容与迁移方式。

## 向 `ChatModel` 传递工具 (Passing Tools to `ChatModel`)

工具通过 `ToolCallingChatOptions.toolCallbacks(...)` 传入。该选项接受 `List<ToolCallback>` 或 `ToolCallback[]`。可以用 `ToolCallbacks.from(...)` 把带 `@Tool` 注解的对象转换为回调。

### 按请求的工具 (Per-Request Tools)

```java
ChatModel chatModel = ...
ToolCallback[] tools = ToolCallbacks.from(new DateTimeTools());

ChatOptions chatOptions = ToolCallingChatOptions.builder()
    .toolCallbacks(tools)
    .build();

Prompt prompt = new Prompt("What day is tomorrow?", chatOptions);
ChatResponse response = chatModel.call(prompt);
```

这会把工具定义发送给模型。如果模型决定调用某个工具，响应中会包含调用请求；由你自己执行它（参见[手动驱动循环](#手动驱动循环-driving-the-loop-manually)）。

### 默认工具（在模型上配置）(Default Tools (Configured on the Model))

某些 `ChatModel` builder 接受默认选项。在默认选项中设置的工具有效于每个请求，除非被覆盖：

```java
ToolCallback[] dateTimeTools = ToolCallbacks.from(new DateTimeTools());

ChatModel chatModel = OllamaChatModel.builder()
    .ollamaApi(OllamaApi.builder().build())
    .options(ToolCallingChatOptions.builder()
        .toolCallbacks(dateTimeTools)
        .build())
    .build();
```

> **警告**：默认工具会在通过该 `ChatModel` 实例发出的每个请求中被发送给模型。对于应当始终可用的工具来说这很方便，但也可能带来风险——风险较高与具有破坏性的工具通常应按请求添加，而不是作为默认值。

### 覆盖语义 (Override Semantics)

当工具既在 `ChatModel` 的默认选项中设置、又在按请求的选项中设置时，**按请求的工具列表会完全替换默认值**：

```java
ChatModel chatModel = OllamaChatModel.builder()
    .options(ToolCallingChatOptions.builder()
        .toolCallbacks(defaultTools)  // 5 default tools
        .build())
    .build();

ChatOptions runtimeOptions = ToolCallingChatOptions.builder()
    .toolCallbacks(otherTool)          // 1 tool
    .build();

ChatResponse response = chatModel.call(new Prompt("...", runtimeOptions));
// The model sees ONLY otherTool — defaultTools were replaced, not appended.
```

要在单次请求中同时使用默认工具与一个额外工具，请在运行时选项中显式包含默认工具：

```java
List<ToolCallback> combined = new ArrayList<>(Arrays.asList(defaultTools));
combined.add(otherTool);

ChatOptions runtimeOptions = ToolCallingChatOptions.builder()
    .toolCallbacks(combined)
    .build();
```

> **注意**：这种覆盖行为是 `ChatModel` API 特有的。使用 `ChatClient` 时，按调用的 `.tools(...)` 会**追加**到 `.defaultTools(...)`——这两层自然地组合在一起。参见[[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|向 ChatClient 传递工具]]。

## 手动驱动循环 (Driving the Loop Manually)

当模型返回含工具调用的响应时，你要执行这些工具，并带着结果再次调用模型。这就是 `ToolCallingAdvisor` 为 `ChatClient` 自动运行的循环。使用 `ChatModel` 时，你需要自己编写它。

### 阻塞式 (Blocking)

```java
ChatModel chatModel = ...
ToolCallingManager toolCallingManager = ToolCallingManager.builder().build();

ToolCallback[] tools = ToolCallbacks.from(new WeatherTools());
ChatOptions chatOptions = ToolCallingChatOptions.builder()
    .toolCallbacks(tools)
    .build();

Prompt prompt = new Prompt("What is the weather in Amsterdam and Paris?", chatOptions);
ChatResponse response = chatModel.call(prompt);

while (response.hasToolCalls()) {
    ToolExecutionResult result = toolCallingManager.executeToolCalls(prompt, response);

    if (result.returnDirect()) {
        // Tool's returnDirect=true — break out without sending back to the model
        return result.conversationHistory();
    }

    prompt = new Prompt(result.conversationHistory(), chatOptions);
    response = chatModel.call(prompt);
}

String finalAnswer = response.getResult().getOutput().getText();
```

关键组件：

- `ToolCallingManager` —— 执行工具调用。默认的 `DefaultToolCallingManager` 由 Spring Boot 自动配置。不使用自动配置时，可用 `ToolCallingManager.builder().build()` 手动构建一个。
- `response.hasToolCalls()` —— 如果模型请求了至少一个工具则为 `true`。
- `toolCallingManager.executeToolCalls(prompt, response)` —— 查找每个被请求的工具、执行它，并返回一个包含更新后对话历史的 `ToolExecutionResult`。
- `result.returnDirect()` —— 如果**所有**被调用的工具都是 `returnDirect = true` 则为 `true`。参见[直接返回](#直接返回-return-direct)。
- `result.conversationHistory()` —— 原始消息加上助手的工具调用请求与工具响应。将其作为下一个 prompt 的消息。

### 流式 (Streaming)

流式变体在检查工具调用之前，通过 `ChatClientMessageAggregator` 聚合每轮迭代的 chunk。你可以在聚合的同时把原始 chunk 流转发到下游订阅者（例如一个 SSE 端点）：

```java
ChatModel chatModel = ...
ToolCallingManager toolCallingManager = ToolCallingManager.builder().build();

ToolCallback[] tools = ToolCallbacks.from(new WeatherTools());
ChatOptions chatOptions = ToolCallingChatOptions.builder()
    .toolCallbacks(tools)
    .build();

Prompt prompt = new Prompt("What is the weather in Amsterdam and Paris?", chatOptions);

while (true) {
    AtomicReference<ChatResponse> aggregated = new AtomicReference<>();

    new MessageAggregator().aggregate(
        chatModel.stream(prompt).doOnNext(chunk -> forwardToSse(chunk)),
        aggregated::set
    ).blockLast();

    ChatResponse response = aggregated.get();
    if (!response.hasToolCalls()) {
        break;
    }

    ToolExecutionResult result = toolCallingManager.executeToolCalls(prompt, response);
    if (result.returnDirect()) {
        break;
    }
    prompt = new Prompt(result.conversationHistory(), chatOptions);
}
```

关于由 `ChatClient` 驱动、带完整顾问器组合的流式处理，参见[[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor|ToolCallingAdvisor：用户控制的流式处理]]。

## 工具上下文 (Tool Context)

工具上下文——传给工具方法的非模型数据——在 `ChatModel` 中的工作方式与在 `ChatClient` 中相同。通过 `ToolCallingChatOptions` 设置它：

```java
ChatOptions chatOptions = ToolCallingChatOptions.builder()
    .toolCallbacks(ToolCallbacks.from(new CustomerTools()))
    .toolContext(Map.of("tenantId", "acme"))
    .build();

Prompt prompt = new Prompt("Tell me about customer 42", chatOptions);
chatModel.call(prompt);
```

当默认的与运行时的 `toolContext` 都被设置时，最终上下文是两者的**合并**（与 `toolCallbacks` 不同，后者是被替换的）——对于相同的键，运行时条目优先于默认值。

工具侧的 API 参见[[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具上下文（Tool Context）]]。

## 直接返回 (Return Direct)

`returnDirect` 标志由 `ToolCallingManager.executeToolCalls(...)` 予以尊重。执行后请检查 `ToolExecutionResult.returnDirect()`：

```java
ToolExecutionResult result = toolCallingManager.executeToolCalls(prompt, response);

if (result.returnDirect()) {
    // Skip the next model call — return the tool result to the caller
    return result.conversationHistory();
}
```

如果模型在单轮迭代中请求了多个工具调用，只有当**所有**被调用的工具都是 `returnDirect = true` 时，`returnDirect()` 才为 `true`。关于如何在工具上声明该标志，参见[[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|直接返回]]。

## 参见 (See Also)

- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用]]——推荐的基于 `ChatClient` 的路径
- [[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor|`ToolCallingAdvisor`]]——为 `ChatClient` 运行循环的顾问器
- [[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor|使用 ChatClient 的用户控制流式处理]]——顾问器链仍然存在时的类似模式
- [[Java/Spring AI/114 Upgrade Notes|从 1.x 升级工具调用到 2.0]]

## 相关笔记

- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling]]
- [[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor]]
- [[Java/Spring AI/Reference/Tool Calling/067 Tool Search Tool]]
- [[Java/Spring AI/114 Upgrade Notes]]
