---
created: 2026-10-28
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/advisors.html
status: 已完成
---

# Advisor API (Advisors API)

> 原文：https://docs.spring.io/spring-ai/reference/api/advisors.html (Spring AI 2.1.0 Reference)

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **Guardrail 拒答会被标记**：`SafeGuardAdvisor` 的失败响应现在带 `GuardrailRefusal.FINISH_REASON`（`guardrailRefusal`）finish reason；`GuardrailRefusal.isRefusal(chatResponse)` 区分拒答与模型回答，`GuardrailRefusal.generation(text)` 用于自建 guardrail advisor。
> - 拒答场景下 `ChatClient.entity(...)` 抛出 `GuardrailRefusalException`，`responseEntity(...)` 返回 null 实体；`StructuredOutputValidationAdvisor` 原样返回拒答（不校验、不重试）；`SemanticCacheAdvisor` 不缓存拒答。
> - **对话记忆弃用**：`MessageChatMemoryAdvisor` 与 `ChatMemory` API 自 2.1 起弃用（3.0.0 移除），改用会话记忆（Session Memory）；对话键移至 `MemoryAdvisor.CONVERSATION_ID`；`getConversationId(context)` 从 `BaseChatMemoryAdvisor` 上移到 `MemoryAdvisor`；`VectorStoreChatMemoryAdvisor` 不被弃用。

Spring AI 的 Advisors API 提供了一种灵活而强大的方式，用于拦截、修改和增强 Spring 应用中的 AI 交互。借助 Advisors API，开发者可以构建更复杂、可复用且可维护的 AI 组件。

主要优势包括：封装重复出现的生成式 AI 模式、转换发送到大型语言模型（LLM，Large Language Models）以及从 LLM 接收的数据，并在各类模型和用例之间提供可移植性。

你可以使用 [[004 Chat Client API|ChatClient API#_advisor_configuration_in_chatclient]] 配置现有的 advisor，示例如下：

```java
ChatMemory chatMemory = ... // Initialize your chat memory store
VectorStore vectorStore = ... // Initialize your vector store

var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(
        MessageChatMemoryAdvisor.builder(chatMemory).build(), // chat-memory advisor
        QuestionAnswerAdvisor.builder(vectorStore).build()    // RAG advisor
    )
    .build();

var conversationId = "678";

String response = this.chatClient.prompt()
    // Set advisor parameters at runtime
    .advisors(advisor -> advisor.param(ChatMemory.CONVERSATION_ID, conversationId))
    .user(userText)
    .call()
	.content();
```

建议使用 builder 的 `defaultAdvisors()` 方法在构建时（build time）注册 advisor。

Advisor 也参与可观测性（Observability）栈，因此你可以查看与其执行相关的指标（metrics）和链路追踪（traces）。

- [[081 Retrieval Augmented Generation (RAG)|了解 Question Answer Advisor（问答顾问）#_questionansweradvisor]]
- [[064 Chat Memory|了解 Chat Memory Advisor（聊天记忆顾问）#_memory_in_chat_client]]

## 核心组件 (Core Components)

该 API 由用于非流式场景的 `CallAdvisor` 和 `CallAdvisorChain`，以及用于流式场景的 `StreamAdvisor` 和 `StreamAdvisorChain` 组成。它还包含表示未封装（unsealed）Prompt 请求的 `ChatClientRequest`，以及表示 Chat Completion 响应的 `ChatClientResponse`。两者都持有一个 `advise-context`，用于在 advisor 链中共享状态。

![Advisors API 类](https://docs.spring.io/spring-ai/reference/_images/advisors-api-classes.jpg)

`adviseCall()` 和 `adviseStream()` 是关键 advisor 方法，通常执行如下操作：检查未封装的 Prompt 数据、自定义并增强 Prompt 数据、调用 advisor 链中的下一个实体、可选地拦截请求、检查聊天完成（chat completion）响应，以及抛出异常以指示处理错误。

此外，`getOrder()` 方法决定 advisor 在链中的顺序，而 `getName()` 提供唯一的 advisor 名称。

由 Spring AI 框架创建的 Advisor 链，允许按 `getOrder()` 值排序依次调用多个 advisor，数值越小越先执行。最后一个 advisor 由框架自动添加，负责将请求发送给 LLM。

下图展示了 advisor 链与 Chat Model 之间的交互流程：

![Advisors API 流程](https://docs.spring.io/spring-ai/reference/_images/advisors-flow.jpg)

1. Spring AI 框架根据用户的 `Prompt` 创建一个 `ChatClientRequest`，并附带一个空的 advisor `context` 对象。
2. 链中的每个 advisor 处理该请求，可能会对其进行修改；也可以选择通过不调用下一个实体来拦截请求。在后一种情况下，该 advisor 负责填充响应。
3. 由框架提供的最后一个 advisor 将请求发送给 `Chat Model`。
4. Chat Model 的响应随后沿 advisor 链返回，并被转换为 `ChatClientResponse`，其中包含共享的 advisor `context` 实例。
5. 每个 advisor 都可以处理或修改响应。
6. 最终的 `ChatClientResponse` 通过提取 `ChatCompletion` 返回给客户端。

### Advisor 顺序 (Advisor Order)

链中 advisor 的执行顺序由 `getOrder()` 方法决定。需要理解的关键点：

- 顺序值越低的 advisor 越先执行。
- advisor 链按栈（stack）方式工作：
  - 链中的第一个 advisor 最先处理请求。
  - 它也是最晚处理响应的。
- 若要控制执行顺序：
  - 将 order 设置为接近 `Ordered.HIGHEST_PRECEDENCE` 的值，可确保该 advisor 在链中最先执行（请求处理最先、响应处理最后）。
  - 将 order 设置为接近 `Ordered.LOWEST_PRECEDENCE` 的值，可确保该 advisor 在链中最后执行（请求处理最后、响应处理最先）。
- 较高的值表示较低的优先级。
- 如果多个 advisor 的 order 值相同，它们的执行顺序没有保证。

> **Note**
>
> 顺序与执行序列之间看似矛盾，源于 advisor 链的栈式特性：
>
> - 优先级最高（order 值最小）的 advisor 被压入栈顶。
> - 随着栈展开（unwind），它最先处理请求。
> - 随着栈回退（rewind），它最后处理响应。

作为提醒，以下是 Spring `Ordered` 接口的语义：

```java
public interface Ordered {

    /**
     * Constant for the highest precedence value.
     * @see java.lang.Integer#MIN_VALUE
     */
    int HIGHEST_PRECEDENCE = Integer.MIN_VALUE;

    /**
     * Constant for the lowest precedence value.
     * @see java.lang.Integer#MAX_VALUE
     */
    int LOWEST_PRECEDENCE = Integer.MAX_VALUE;

    /**
     * Get the order value of this object.
     * <p>Higher values are interpreted as lower priority. As a consequence,
     * the object with the lowest value has the highest priority (somewhat
     * analogous to Servlet {@code load-on-startup} values).
     * <p>Same order values will result in arbitrary sort positions for the
     * affected objects.
     * @return the order value
     * @see #HIGHEST_PRECEDENCE
     * @see #LOWEST_PRECEDENCE
     */
    int getOrder();
}
```

> **Tip**
>
> 对于需要同时在输入侧和输出侧都位于链首的用例：
>
> 1. 为每一侧使用单独的 advisor。
> 2. 为它们配置不同的 order 值。
> 3. 使用 advisor context 在它们之间共享状态。

## API 概览 (API Overview)

主要的 Advisor 接口位于包 `org.springframework.ai.chat.client.advisor.api` 中。以下是创建自定义 advisor 时会遇到的关键接口：

```java
public interface Advisor extends Ordered {

	String getName();

}
```

用于同步（synchronous）和响应式（reactive）Advisor 的两个子接口分别是：

```java
public interface CallAdvisor extends Advisor {

	ChatClientResponse adviseCall(
		ChatClientRequest chatClientRequest, CallAdvisorChain callAdvisorChain);

}
```

以及：

```java
public interface StreamAdvisor extends Advisor {

	Flux<ChatClientResponse> adviseStream(
		ChatClientRequest chatClientRequest, StreamAdvisorChain streamAdvisorChain);

}
```

要继续 Advice 链，请在 Advice 实现中使用 `CallAdvisorChain` 和 `StreamAdvisorChain`。接口如下：

```java
public interface CallAdvisorChain extends AdvisorChain {

	/**
	 * Invokes the next {@link CallAdvisor} in the {@link CallAdvisorChain} with the given
	 * request.
	 */
	ChatClientResponse nextCall(ChatClientRequest chatClientRequest);

	/**
	 * Returns the list of all the {@link CallAdvisor} instances included in this chain at
	 * the time of its creation.
	 */
	List<CallAdvisor> getCallAdvisors();

}
```

以及：

```java
public interface StreamAdvisorChain extends AdvisorChain {

	/**
	 * Invokes the next {@link StreamAdvisor} in the {@link StreamAdvisorChain} with the
	 * given request.
	 */
	Flux<ChatClientResponse> nextStream(ChatClientRequest chatClientRequest);

	/**
	 * Returns the list of all the {@link StreamAdvisor} instances included in this chain
	 * at the time of its creation.
	 */
	List<StreamAdvisor> getStreamAdvisors();

}
```

## 实现 Advisor (Implementing an Advisor)

要创建 advisor，请实现 `CallAdvisor` 或 `StreamAdvisor`（或两者都实现）。需要实现的关键方法是：非流式 advisor 的 `nextCall()`，或流式 advisor 的 `nextStream()`。

### 示例 (Examples)

下面提供几个实战示例，演示如何实现用于观察（observing）和增强（augmenting）场景的 advisor。

#### 日志 Advisor (Logging Advisor)

我们可以实现一个简单的日志 advisor，在调用链中下一个 advisor 之前记录 `ChatClientRequest`，之后记录 `ChatClientResponse`。注意，该 advisor 只观察请求和响应，不会修改它们。此实现同时支持非流式和流式场景。

```java
public class SimpleLoggerAdvisor implements CallAdvisor, StreamAdvisor {

	private static final Logger logger = LoggerFactory.getLogger(SimpleLoggerAdvisor.class);

	@Override
	public String getName() { (1)
		return this.getClass().getSimpleName();
	}

	@Override
	public int getOrder() { (2)
		return 0;
	}


	@Override
	public ChatClientResponse adviseCall(ChatClientRequest chatClientRequest, CallAdvisorChain callAdvisorChain) {
		logRequest(chatClientRequest);

		ChatClientResponse chatClientResponse = callAdvisorChain.nextCall(chatClientRequest);

		logResponse(chatClientResponse);

		return chatClientResponse;
	}

	@Override
	public Flux<ChatClientResponse> adviseStream(ChatClientRequest chatClientRequest,
			StreamAdvisorChain streamAdvisorChain) {
		logRequest(chatClientRequest);

		Flux<ChatClientResponse> chatClientResponses = streamAdvisorChain.nextStream(chatClientRequest);

		return new ChatClientMessageAggregator().aggregateChatClientResponse(chatClientResponses, this::logResponse); (3)
	}

	private void logRequest(ChatClientRequest request) {
		logger.debug("request: {}", request);
	}

	private void logResponse(ChatClientResponse chatClientResponse) {
		logger.debug("response: {}", chatClientResponse);
	}

}
```

|     |     |
| --- | --- |
| **1** | 为 advisor 提供唯一名称。 |
| **2** | 通过设置 order 值可以控制执行顺序，值越小越先执行。 |
| **3** | `MessageAggregator` 是一个工具类，将 Flux 响应聚合为单个 `ChatClientResponse`。这对于日志记录或其他需要观察整个响应、而非流中单个元素的处理非常有用。注意，由于这是只读操作，不能在 `MessageAggregator` 中修改响应。 |

#### 重读（Re2）Advisor (Re-Reading (Re2) Advisor)

文章 [Re-Reading Improves Reasoning in Large Language Models](https://arxiv.org/pdf/2309.06275) 介绍了一种称为 Re-Reading（Re2，重读）的技术，用于提升大型语言模型的推理能力。Re2 技术需要像这样增强输入 prompt：

{Input_Query}
Read the question again: {Input_Query}

实现一个将 Re2 技术应用于用户输入查询的 advisor 可以这样做：

```java
public class ReReadingAdvisor implements BaseAdvisor {

	private static final String DEFAULT_RE2_ADVISE_TEMPLATE = """
			{re2_input_query}
			Read the question again: {re2_input_query}
			""";

	private final String re2AdviseTemplate;

	private int order = 0;

	public ReReadingAdvisor() {
		this(DEFAULT_RE2_ADVISE_TEMPLATE);
	}

	public ReReadingAdvisor(String re2AdviseTemplate) {
		this.re2AdviseTemplate = re2AdviseTemplate;
	}

	@Override
	public ChatClientRequest before(ChatClientRequest chatClientRequest, AdvisorChain advisorChain) { (1)
		String augmentedUserText = PromptTemplate.builder()
			.template(this.re2AdviseTemplate)
			.variables(Map.of("re2_input_query", chatClientRequest.prompt().getUserMessage().getText()))
			.build()
			.render();

		return chatClientRequest.mutate()
			.prompt(chatClientRequest.prompt().augmentUserMessage(augmentedUserText))
			.build();
	}

	@Override
	public ChatClientResponse after(ChatClientResponse chatClientResponse, AdvisorChain advisorChain) {
		return chatClientResponse;
	}

	@Override
	public int getOrder() { (2)
		return this.order;
	}

	public ReReadingAdvisor withOrder(int order) {
		this.order = order;
		return this;
	}

}
```

|     |     |
| --- | --- |
| **1** | `before` 方法通过应用重读（Re-Reading）技术来增强用户的输入查询。 |
| **2** | 通过设置 order 值可以控制执行顺序，值越小越先执行。 |

#### Spring AI 内置 Advisors (Spring AI Built-in Advisors)

Spring AI 框架提供了若干内置 advisor，用于增强你的 AI 交互。以下是可用 advisor 的概览：

##### 聊天记忆 Advisors (Chat Memory Advisors)

这些 advisor 在聊天记忆存储（chat memory store）中管理对话历史：

- `MessageChatMemoryAdvisor`
  检索记忆并将其作为一组消息添加到 prompt 中。这种方式保留了对话历史的结构。注意，并非所有 AI 模型都支持这种方式。
- `VectorStoreChatMemoryAdvisor`
  从 VectorStore 检索记忆，并将其添加到 prompt 的系统文本（system text）中。该 advisor 适用于从大规模数据集中高效检索相关信息。

##### 问答 Advisor (Question Answering Advisor)

- `QuestionAnswerAdvisor`
  该 advisor 使用向量存储（vector store）提供问答能力，实现了 Naive RAG（Retrieval-Augmented Generation，检索增强生成）模式。
- `RetrievalAugmentationAdvisor`
  该 advisor 使用 `org.springframework.ai.rag` 包中定义的建筑模块（building blocks），遵循模块化 RAG 架构（Modular RAG Architecture），实现常见的检索增强生成（RAG）流程。

##### 推理 Advisor (Reasoning Advisor)

- `ReReadingAdvisor`
  为 LLM 推理实现了名为 RE2 的重读策略，以增强输入阶段的理解能力。基于文章：[Re-Reading Improves Reasoning in LLMs](https://arxiv.org/pdf/2309.06275)。

##### 工具调用 Advisor (Tool Calling Advisor)

- `ToolCallingAdvisor`
  作为 advisor 链的一部分处理工具调用循环。该 advisor 始终由 `ChatClient` 自动注册（除非显式禁用），因此即使没有配置静态工具，也支持由其他 advisor 在运行时注入的工具。它执行模型请求的工具调用并将结果返回，不断迭代，直到不再需要工具调用为止。它实现了 `ToolAdvisor`——一个标记接口（marker interface），用于防止自动注册第二个 `ToolCallingAdvisor`。

  完整文档参见 [[006 Recursive Advisors|Recursive Advisors - ToolCallingAdvisor#_toolcallingadvisor]] 和 [[004 Chat Client API|ChatClient - Tool Calling#_tool_calling]]。

##### 内容安全 Advisor (Content Safety Advisor)

- `SafeGuardAdvisor`
  一个简单的 advisor，旨在防止模型生成有害或不恰当的内容。

### 流式与非流式 (Streaming vs Non-Streaming)

![Advisors 流式与非流式流程](https://docs.spring.io/spring-ai/reference/_images/advisors-non-stream-vs-stream.jpg)

- 非流式 advisor 处理完整的请求和响应。
- 流式 advisor 将请求和响应作为连续的流处理，使用响应式编程（reactive programming）概念（例如响应使用 `Flux`）。

```java
@Override
public Flux<ChatClientResponse> adviseStream(ChatClientRequest chatClientRequest, StreamAdvisorChain chain) {

    return  Mono.just(chatClientRequest)
            .publishOn(Schedulers.boundedElastic())
            .map(request -> {
                // This can be executed by blocking and non-blocking Threads.
                // Advisor before next section
            })
            .flatMapMany(request -> chain.nextStream(request))
            .map(response -> {
                // Advisor after next section
            });
}
```

### 最佳实践 (Best Practices)

1. 让每个 advisor 专注于特定任务，以获得更好的模块化。
2. 必要时使用 `adviseContext` 在 advisor 之间共享状态。
3. 为你的 advisor 同时实现流式和非流式版本，以获得最大灵活性。
4. 仔细考虑链中 advisor 的顺序，以确保正确（proper）的数据流。

## 破坏性 API 变更 (Breaking API Changes)

### Advisor 接口 (Advisor Interfaces)

- 在 1.0 M2 中，存在单独的 `RequestAdvisor` 和 `ResponseAdvisor` 接口。
  - `RequestAdvisor` 在 `ChatModel.call` 和 `ChatModel.stream` 方法之前被调用。
  - `ResponseAdvisor` 在这些方法之后被调用。
- 在 1.0 M3 中，这些接口被以下接口取代：
  - `CallAroundAdvisor`
  - `StreamAroundAdvisor`
- `StreamResponseMode`（之前是 `ResponseAdvisor` 的一部分）已被移除。
- 在 1.0.0 中，这些接口被替换为：
  - `CallAroundAdvisor` → `CallAdvisor`，`StreamAroundAdvisor` → `StreamAdvisor`，`CallAroundAdvisorChain` → `CallAdvisorChain`，`StreamAroundAdvisorChain` → `StreamAdvisorChain`。
  - `AdvisedRequest` → `ChatClientRequest`，`AdivsedResponse` → `ChatClientResponse`。

### 上下文 Map 处理 (Context Map Handling)

- 在 1.0 M2 中：
  - 上下文 map 是一个单独的方法参数。
  - 该 map 是可变的（mutable），并沿 advisor 链传递。
- 在 1.0 M3 中：
  - 上下文 map 现在是 `AdvisedRequest` 和 `AdvisedResponse` record 的一部分。
  - 该 map 是不可变的（immutable）。
  - 要更新上下文，请使用 `updateContext` 方法，它会创建一个包含更新内容的新的不可修改（unmodifiable）map。

## 相关笔记

- [[004 Chat Client API]]
- [[006 Recursive Advisors]]
- [[064 Chat Memory]]
- [[081 Retrieval Augmented Generation (RAG)]]
