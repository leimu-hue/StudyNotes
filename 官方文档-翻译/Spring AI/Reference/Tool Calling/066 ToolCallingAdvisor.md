---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/tools/tool-calling-advisor.html
status: 已完成
---

# ToolCallingAdvisor (ToolCallingAdvisor)

> 原文：https://docs.spring.io/spring-ai/reference/api/tools/tool-calling-advisor.html（Spring AI 2.1.0 Reference）

`ToolCallingAdvisor` 是 Spring AI 2.0 中掌握工具执行生命周期的递归顾问器。它由 `DefaultChatClient` 自动注册，并驱动请求/响应循环，直到模型产生一个不含工具调用的响应。

本页是 builder API、配置选项、钩子方法与扩展模式的参考。关于循环的概念性概述，参见[[065 Tool Calling|工具调用循环（The Tool Calling Loop）]]；关于更宽泛的递归顾问器模式，参见[[006 Recursive Advisors|递归顾问器（Recursive Advisors）]]。

## 概览 (Overview)

`ToolCallingAdvisor` 同时实现了 `CallAdvisor` 与 `StreamAdvisor`，以及 `ToolAdvisor` 标记接口。该标记接口正是 `DefaultChatClient` 用来强制「链中恰好存在一个工具顾问器」的依据——参见[单一 ToolAdvisor 不变量](#单一-tooladvisor-不变量-single-tooladvisor-invariant)。

`ToolCallingAdvisor.DEFAULT_ORDER` 的默认值是 `Ordered.HIGHEST_PRECEDENCE + 300`。它高于 `MessageChatMemoryAdvisor` 的默认顺序（`HIGHEST_PRECEDENCE + 200`），这使得记忆顾问器默认位于工具循环**之外**。参见[[065 Tool Calling|对话记忆与工具循环]]。

## Builder

通过 `ToolCallingAdvisor.builder()` 构造 `ToolCallingAdvisor`：

```java
var toolCallingAdvisor = ToolCallingAdvisor.builder()
    .toolCallingManager(toolCallingManager)
    .advisorOrder(BaseAdvisor.HIGHEST_PRECEDENCE + 300)
    .build();

var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(toolCallingAdvisor)
    .build();
```

> **注意**：大多数应用不会直接构造 `ToolCallingAdvisor`——`DefaultChatClient` 会用合理的默认值自动注册一个。只有当你需要非默认设置，或要用自定义子类替换它时，才需要手动构造。

### Builder 选项 (Builder Options)

| 选项 | 说明 | 默认值 |
| --- | --- | --- |
| `toolCallingManager(ToolCallingManager)` | 用于执行工具调用的 `ToolCallingManager` 实例。 | 自动构建的实例 |
| `toolExecutionEligibilityChecker(ToolExecutionEligibilityChecker)` | 决定模型响应是否应触发下一轮工具调用迭代的谓词。默认检查 `chatResponse.hasToolCalls()`。可覆盖它以应用提供商特定的停止原因逻辑（例如除工具调用之外再检查 finish-reason 字段）。 | `chatResponse -> chatResponse != null && chatResponse.hasToolCalls()` |
| `advisorOrder(int)` | 该顾问器在链中应用的顺序。必须介于 `BaseAdvisor.HIGHEST_PRECEDENCE` 与 `BaseAdvisor.LOWEST_PRECEDENCE` 之间。它决定了哪些其他顾问器运行在循环内部或外部。 | `HIGHEST_PRECEDENCE + 300` |
| `conversationHistoryEnabled(boolean)` | 顾问器是否在内部跨迭代维护对话历史。为 `true`（默认）时，循环内的每次 LLM 调用都会收到此前工具调用与响应的完整历史，由顾问器自行管理。为 `false` 时，顾问器只转发最新消息——当循环内部的 `MemoryAdvisor` 接管历史管理时这很有用。 | `true` |
| `disableInternalConversationHistory()` | `conversationHistoryEnabled(false)` 的快捷方式。 | — |

### `ToolExecutionEligibilityChecker`

`ToolExecutionEligibilityChecker` 是一个函数式接口：

```java
@FunctionalInterface
public interface ToolExecutionEligibilityChecker {
    boolean isToolCallResponse(@Nullable ChatResponse chatResponse);
}
```

默认检查器只要响应携带工具调用就会触发下一轮迭代。可覆盖它以支持提供商特定行为：

```java
ToolExecutionEligibilityChecker strictChecker = response ->
    response != null
        && response.hasToolCalls()
        && "tool_calls".equals(response.getMetadata().getFinishReason());

var advisor = ToolCallingAdvisor.builder()
    .toolExecutionEligibilityChecker(strictChecker)
    .build();
```

### 对话历史行为 (Conversation History Behavior)

默认情况下，`ToolCallingAdvisor` 会在其循环内部保留完整的对话历史（用户消息、模型响应、工具调用请求、工具响应）。之后每一轮迭代都会把完整历史发送给模型。

当记忆位于循环**之外**时，这是正确的行为，因为外层记忆顾问器只能看到最终的 user/assistant 交换——按迭代的历史是 `ToolCallingAdvisor` 的私有事务。

在以下情况设置 `disableInternalConversationHistory()`：

- 你要把一个 `MemoryAdvisor` 放在循环**之内**（它会自行管理按迭代的历史）。
- 你自己驱动循环，并且只想转发最新消息。

```java
var toolCallingAdvisor = ToolCallingAdvisor.builder()
    .disableInternalConversationHistory()  // memory advisor inside the loop handles history
    .advisorOrder(BaseAdvisor.HIGHEST_PRECEDENCE + 300)
    .build();

var chatMemoryAdvisor = MessageChatMemoryAdvisor.builder(chatMemory)
    .order(BaseAdvisor.HIGHEST_PRECEDENCE + 400)  // inside the loop
    .build();

var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(chatMemoryAdvisor, toolCallingAdvisor)
    .build();
```

> **提示**：对于自动注册的 `ToolCallingAdvisor`，`DefaultChatClient` 会检测放在循环内的任何 `MemoryAdvisor` 并自动禁用内部历史——你无需自行调用 `disableInternalConversationHistory()`。只有直接构造 `ToolCallingAdvisor` 时才需要手动调用。参见[[065 Tool Calling|对话记忆：循环之内]]。

## 钩子方法 (Hook Methods)

`ToolCallingAdvisor` 在循环中明确定义的位置暴露了 protected 钩子方法。子类覆盖这些钩子即可自定义行为，而无需重新实现整个循环。

这里有两组并行的方法族——一组对应 call（阻塞）路径，一组对应 stream（响应式）路径。自定义子类应覆盖相应的一对方法，以同时处理两种模式。

### Call 路径钩子 (Call-Path Hooks)

```java
protected ChatClientRequest doInitializeLoop(
        ChatClientRequest chatClientRequest, CallAdvisorChain callAdvisorChain);

protected ChatClientRequest doBeforeCall(
        ChatClientRequest chatClientRequest, CallAdvisorChain callAdvisorChain);

protected ChatClientResponse doAfterCall(
        ChatClientResponse chatClientResponse, CallAdvisorChain callAdvisorChain);

protected ChatClientResponse doFinalizeLoop(
        ChatClientResponse chatClientResponse, CallAdvisorChain callAdvisorChain);

protected List<Message> doGetNextInstructionsForToolCall(
        ChatClientRequest chatClientRequest,
        ChatClientResponse chatClientResponse,
        ToolExecutionResult toolExecutionResult);
```

| 钩子 | 触发时机与用途 |
| --- | --- |
| `doInitializeLoop` | 仅一次，在第一轮迭代之前。用于初始化会话级状态（索引、缓存、增强后的提示词）。 |
| `doBeforeCall` | 每轮迭代之前。用于注入或移除工具、变更选项，或添加按迭代的上下文。返回的请求就是发送给模型的请求。 |
| `doAfterCall` | 每轮迭代的模型响应之后。用于记录按迭代的观测数据，或在循环判断是否继续之前转换响应。 |
| `doFinalizeLoop` | 仅一次，在循环结束之后。用于输出聚合指标、清理会话状态，或附加最终转换。 |
| `doGetNextInstructionsForToolCall` | 决定下一轮迭代发送给模型的消息。默认行为取决于 `conversationHistoryEnabled`：为 `true` 时返回完整对话历史；为 `false` 时只返回系统消息与最新的工具响应。这只影响转发给链其余部分的内容——[工具调用上限](https://docs.spring.io/spring-ai/reference/api/tools.html#tool-call-limits)始终针对当轮的完整历史进行评估，与此设置无关。 |

### Stream 路径钩子 (Stream-Path Hooks)

```java
protected ChatClientRequest doInitializeLoopStream(
        ChatClientRequest chatClientRequest, StreamAdvisorChain streamAdvisorChain);

protected ChatClientRequest doBeforeStream(
        ChatClientRequest chatClientRequest, StreamAdvisorChain streamAdvisorChain);

protected ChatClientResponse doAfterStream(
        ChatClientResponse chatClientResponse, StreamAdvisorChain streamAdvisorChain);

protected Flux<ChatClientResponse> doFinalizeLoopStream(
        Flux<ChatClientResponse> chatClientResponseFlux, StreamAdvisorChain streamAdvisorChain);

protected List<Message> doGetNextInstructionsForToolCallStream(
        ChatClientRequest chatClientRequest,
        ChatClientResponse chatClientResponse,
        ToolExecutionResult toolExecutionResult);
```

流式变体的语义与 call 变体相同。`doAfterStream` 作用于该轮迭代各 chunk 聚合后的响应；`doFinalizeLoopStream` 可以转换整个输出 `Flux`。

### 子类示例 (Subclass Example)

`ToolSearchToolCallingAdvisor` 是 `ToolCallingAdvisor` 子类的一个具体示例。它覆盖 `doInitializeLoop` 与 `doInitializeLoopStream`，在会话开始时为工具集建立索引并增强系统消息；覆盖 `doBeforeCall` 与 `doBeforeStream`，在每轮迭代中只注入目前已发现的工具。循环的其他部分则从基类继承。

```java
public class MyAuditingToolCallingAdvisor extends ToolCallingAdvisor {

    private final AuditService audit;

    @Override
    protected ChatClientResponse doAfterCall(
            ChatClientResponse response, CallAdvisorChain chain) {
        var toolCalls = response.chatResponse().getResult().getOutput().getToolCalls();
        for (var call : toolCalls) {
            audit.recordIntent(call.name(), call.arguments());
        }
        return response;
    }

    public static Builder<?> builder() {
        return new Builder<>();
    }

    public static class Builder<T extends Builder<T>> extends ToolCallingAdvisor.Builder<T> {

        private AuditService audit;

        public T audit(AuditService audit) {
            this.audit = audit;
            return self();
        }

        @Override
        public MyAuditingToolCallingAdvisor build() {
            // Use the inherited fields from ToolCallingAdvisor.Builder via the protected getters.
            return new MyAuditingToolCallingAdvisor(
                getToolCallingManager(),
                getToolExecutionEligibilityChecker(),
                getAdvisorOrder(),
                isConversationHistoryEnabled(),
                audit);
        }
    }
}
```

自引用泛型模式（`Builder<T extends Builder<T>>`）让子类 builder 在链式调用继承的 setter 时不会丢失子类类型。如果你需要支持 `DefaultChatClient` 用于按调用调整的复制语义，请覆盖 `newCopy()` 与 `copy()`。

## 单一 `ToolAdvisor` 不变量 (Single-`ToolAdvisor` Invariant)

`ToolAdvisor` 是一个标记接口。`DefaultChatClient` 用它来强制在任意给定的顾问器链中恰好存在一个工具顾问器。该不变量可防止叠加两个工具调用顾问器所导致的隐蔽重复执行缺陷。

具体来说：

- 自动注册的 `ToolCallingAdvisor` 就是那「一个」。
- 如果你注册了第二个实现 `ToolAdvisor` 的顾问器（例如一个自定义子类），`DefaultChatClient` 会跳过默认注册并改用你的——不变量得以保持。
- 如果你同时注册两个实现 `ToolAdvisor` 的自定义顾问器，链的构建会以明确的错误快速失败。

要在 Spring Boot 应用中替换默认实现，请通过自动配置注册你的子类——参见[[065 Tool Calling|自定义 ToolAdvisor：自动配置集成]]。

## 用户控制的流式处理 (User-Controlled Streaming)

[[065 Tool Calling|用户控制的工具执行]]一节覆盖的是阻塞变体；本节覆盖流式处理。

用 `.stream()` 手动驱动循环时，每轮迭代都会产生一个 chunk `Flux`。你可以用 `ChatClientMessageAggregator` 聚合这些 chunk 以检测工具调用，同时仍然把原始流转发给下游订阅者（例如一个 SSE 端点）：

```java
ChatClient chatClient = ...
ToolCallingManager toolCallingManager = ToolCallingManager.builder().build();

ToolCallback[] tools = ToolCallbacks.from(new WeatherTools());
ChatOptions chatOptions = ToolCallingChatOptions.builder().toolCallbacks(tools).build();

String question = "What is the weather in Amsterdam and Paris?";
Prompt prompt = new Prompt(List.of(new UserMessage(question)), chatOptions);

AtomicReference<ChatClientResponse> ref = new AtomicReference<>();

new ChatClientMessageAggregator().aggregateChatClientResponse(
    chatClient.prompt()
        .messages(prompt.getInstructions())
        .options(chatOptions)
        .advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))
        .stream()
        .chatClientResponse()
        .doOnNext(chunk -> forwardToSse(chunk)),  // side-channel emission
    ref::set
).blockLast();

ChatClientResponse response = ref.get();

while (response.chatResponse() != null && response.chatResponse().hasToolCalls()) {
    ToolExecutionResult result = toolCallingManager.executeToolCalls(prompt, response.chatResponse());
    prompt = new Prompt(result.conversationHistory(), chatOptions);

    AtomicReference<ChatClientResponse> nextRef = new AtomicReference<>();
    new ChatClientMessageAggregator().aggregateChatClientResponse(
        chatClient.prompt()
            .messages(result.conversationHistory())
            .options(chatOptions)
            .advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))
            .stream()
            .chatClientResponse()
            .doOnNext(chunk -> forwardToSse(chunk)),
        nextRef::set
    ).blockLast();

    response = nextRef.get();
}
```

这种模式很冗长。大多数情况下，你应当优先采用[把自定义顾问器放在循环之内](#观察工具调用循环-observing-the-tool-calling-loop)的方式——这样你保留了框架的循环，只拦截 chunk 流。

## 观察工具调用循环 (Observing the Tool-Calling Loop)

对于大多数观察类用例——把中间进度流式推送到 UI、把工具调用事件转发到审计日志、记录按迭代的指标——既不需要禁用自动注册，也不需要自己驱动循环。只要给自定义顾问器一个大于 `ToolCallingAdvisor.DEFAULT_ORDER` 的顺序，把它放在循环**之内**即可：

```java
public class ToolCallObservingAdvisor implements CallAdvisor, StreamAdvisor {

    private final Consumer<ChatClientResponse> observer;

    @Override
    public int getOrder() {
        return Ordered.HIGHEST_PRECEDENCE + 400;  // inside ToolCallingAdvisor (order 300)
    }

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {
        // Each iteration's request includes ToolResponseMessages from prior iterations
        request.prompt().getInstructions().forEach(msg -> log.debug("Message: {}", msg));
        ChatClientResponse response = chain.nextCall(request);
        observer.accept(response);
        return response;
    }

    @Override
    public Flux<ChatClientResponse> adviseStream(ChatClientRequest request, StreamAdvisorChain chain) {
        // Observe every chunk including tool-call request chunks
        return chain.nextStream(request).doOnNext(observer);
    }
}
```

把观察顾问器与自动注册的 `ToolCallingAdvisor` 一同注册：

```java
var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(new ToolCallObservingAdvisor(chunk -> forwardToSse(chunk)))
    .build();

String response = chatClient.prompt()
    .user("What is the weather in Amsterdam and Paris?")
    .tools(new WeatherTools())
    .call()
    .content();
```

`ToolCallObservingAdvisor` 会在每轮迭代中运行；主调用方仍然只会收到最终答案，因为 `ToolCallingAdvisor` 会把工具调用的 chunk 从它返回的流中过滤掉。

## 直接返回 (Return Direct)

当某个工具的 `ToolMetadata` 中 `returnDirect = true` 时，`ToolCallingAdvisor` 会：

1. 像往常一样执行工具调用。
2. 在 `ToolExecutionResult` 中检测到 `returnDirect` 标志。
3. 跳出循环。
4. 把工具执行结果作为 `ChatResponse` 直接返回给调用方，其 generation 内容就是工具的输出。

模型永远看不到工具结果——这次往返被跳过了。当工具的输出就是最终答案（例如一次 RAG 检索），或该工具应当终止智能体的推理循环时，这很有用。

> **注意**：如果模型在单轮迭代中请求多个工具调用，只有当**所有**被调用的工具都是 `returnDirect = true` 时，`returnDirect` 才会生效。否则结果会被送回模型，循环继续。关于如何在工具定义上声明该标志，参见[[065 Tool Calling|直接返回]]。

## 退出自动注册 (Opting Out of Auto-Registration)

要全局禁用 `ToolCallingAdvisor` 的自动注册（对自动配置的 `ChatClient` 的所有调用生效）：

```properties
spring.ai.chat.client.tool-calling.enabled=false
```

要仅对单次调用禁用：

```java
chatClient.prompt("What day is tomorrow?")
    .tools(new DateTimeTools())
    .advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))
    .call()
    .content();
```

关闭自动注册后，通过 `.tools(...)` 传入的工具会被发送给模型，但响应中的工具调用**不会**被自动执行。此时你就处于[[065 Tool Calling|用户控制模式]]。

## 参见 (See Also)

- [[065 Tool Calling|工具调用：工具调用循环]]——概念性概述
- [[065 Tool Calling|工具调用：对话记忆与工具循环]]——循环内/外的顺序
- [[065 Tool Calling|工具调用：扩展循环]]——自定义子类所用的自动配置扩展点
- [[067 Tool Search Tool|工具搜索工具]]——`ToolSearchToolCallingAdvisor`，一个实现渐进式工具披露的具体子类
- [[006 Recursive Advisors|递归顾问器]]——底层的递归顾问器模式
- [[005 Advisors|Advisors]]——更宽泛的顾问器体系

## 2.1 变更与新增

> 注意：`MessageChatMemoryAdvisor` 与 `ChatMemory` API 自 2.1.0 起弃用、3.0.0 移除，改用[[116 Session Memory|会话记忆 (session memory)]]；参见 [[064 Chat Memory#迁移到会话记忆-migrating-to-session-memory|迁移到会话记忆]]。

### 流式行为修正

`ToolCallObservingAdvisor` 每次迭代都运行；主调用方收不到工具调用分片，因为 `ToolCallingAdvisor` 会把它们从返回的流中过滤掉。但流式调用方仍会收到**工具调用参数增量**——它们不是工具调用（参见 [[065 Tool Calling|流式工具调用参数 (Streaming Tool Call Arguments)]]）。

### 为确认而暂停 (Pausing for Confirmation)

当 `ToolCallingManager` 通过抛出 `ToolCallConfirmationRequiredException` 报告某个工具调用需要人工确认时，`ToolCallingAdvisor` 停止循环、不运行该回复的任何调用。它把回复返回给调用方，并在响应元数据的 `ToolCallDecisions.AWAITING_DECISION_METADATA_KEY` 下携带等待决策的调用的键。流式时，最后一个分片携带工具调用和这些键，并保留回复的 finish reason。

循环暂停期间 advisor 不保留任何状态。应用通过 `ToolCallingManager` 运行决策，并把工具结果作为下一条请求发送，从而开启新的循环。哪些调用需要确认配置在管理器上，而不是 advisor 上。参见 [[129 Tool Call Confirmation|工具调用确认 (Tool Call Confirmation)]]。

## 相关笔记

- [[065 Tool Calling]]
- [[067 Tool Search Tool]]
- [[068 ChatModel Tool Calling]]
- [[006 Recursive Advisors]]
- [[005 Advisors]]
