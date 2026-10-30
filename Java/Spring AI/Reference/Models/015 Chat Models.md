---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chatmodel.html
status: 已完成
---

# 聊天模型 API (Chat Model API)

> 原文：https://docs.spring.io/spring-ai/reference/api/chatmodel.html（Spring AI 2.0.2 Reference）

聊天模型 API（Chat Model API）使开发者能够将 AI 驱动的聊天补全（chat completion）能力集成到自己的应用中。它利用预训练语言模型（例如 GPT（Generative Pre-trained Transformer，生成式预训练 Transformer）），针对用户的自然语言输入生成类人化的响应。

该 API 的典型工作方式是：将提示词（prompt）或部分对话发送给 AI 模型，模型基于其训练数据和对自然语言模式的理解，生成对话的补全或延续。补全后的响应随后返回给应用，应用可以将其展示给用户，或用于进一步处理。

`Spring AI Chat Model API` 被设计为一个简单且可移植的接口，用于与各种 [[Java/Spring AI/002 AI Concepts|AI 模型#_models]] 交互，让开发者只需极少的代码改动即可在不同模型之间切换。这一设计与 Spring 强调模块化（modularity）和可互换性（interchangeability）的理念相一致。

同时，借助 `Prompt` 等输入封装类和 `ChatResponse` 等输出处理类，聊天模型 API 统一了与 AI 模型的通信。它管理请求准备和响应解析的复杂性，提供直接且简化的 API 交互。

有关可用实现的更多信息，请参阅 [可用实现 (Available Implementations)](#_available_implementations) 部分；各模型之间的详细对比见 [[Java/Spring AI/Reference/Models/chat/016 Chat Models Comparison|Chat Models Comparison]] 部分。

## API 概览 (API Overview)

本节介绍 Spring AI 聊天模型 API 的接口及相关类。

### ChatModel

下面是 [ChatModel](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/model/ChatModel.java) 接口的定义：

```java
public interface ChatModel extends Model<Prompt, ChatResponse>, StreamingChatModel {

	default String call(String message) {...}

    @Override
	ChatResponse call(Prompt prompt);
}
```

带 `String` 参数的 `call()` 方法简化了初始使用，避免接触功能更完善的 `Prompt` 和 `ChatResponse` 类带来的复杂性。在实际应用中，更常见的做法是使用接收 `Prompt` 实例并返回 `ChatResponse` 的 `call()` 方法。

### StreamingChatModel

下面是 [StreamingChatModel](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/model/StreamingChatModel.java) 接口的定义：

```java
public interface StreamingChatModel extends StreamingModel<Prompt, ChatResponse> {

    default Flux<String> stream(String message) {...}

    @Override
	Flux<ChatResponse> stream(Prompt prompt);
}
```

`stream()` 方法与 `ChatModel` 类似，接受 `String` 或 `Prompt` 参数，但它使用响应式（reactive）Flux API 以流式方式返回响应。

### Prompt

[Prompt](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/prompt/Prompt.java) 是一个 `ModelRequest`，封装了一个 [Message](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/messages/Message.java) 对象列表和可选的模型请求选项。以下代码展示了 `Prompt` 类的精简版本，省略了构造函数和其他工具方法：

```java
public class Prompt implements ModelRequest<List<Message>> {

    private final List<Message> messages;

    private ChatOptions modelOptions;

	@Override
	public ChatOptions getOptions() {...}

	@Override
	public List<Message> getInstructions() {...}

    // constructors and utility methods omitted
}
```

#### Message

`Message` 接口封装了 `Prompt` 的文本内容、一组元数据（metadata）属性，以及一种称为 `MessageType` 的分类。

接口定义如下：

```java
public interface Content {

	String getText();

	Map<String, Object> getMetadata();
}

public interface Message extends Content {

	MessageType getMessageType();
}
```

多模态（multimodal）消息类型还实现了 `MediaContent` 接口，提供 `Media` 内容对象列表。

```java
public interface MediaContent extends Content {

	Collection<Media> getMedia();

}
```

`Message` 接口有多种实现，对应 AI 模型能够处理的各种消息类别：

![Spring AI Message API](https://docs.spring.io/spring-ai/_images/spring-ai-message-api.jpg)

聊天补全端点会基于对话角色（conversational roles）区分消息类别，这些类别实际上由 `MessageType` 映射。

例如，OpenAI 识别针对不同对话角色的消息类别，如 `system`、`user`、`function` 或 `assistant`。

尽管 `MessageType` 一词可能让人联想到特定的消息格式，但在此上下文中，它实际上表示的是消息在对话中所扮演的角色。

对于不使用特定角色的 AI 模型，`UserMessage` 实现充当标准类别，通常代表用户生成的查询或指令。要了解 `Prompt` 与 `Message` 之间的实际用途和关系——尤其是在这些角色或消息类别的上下文中——请参阅 [[Java/Spring AI/Reference/007 Prompts|Prompts]] 部分中的详细说明。

#### Chat 选项 (Chat Options)

表示可以传递给 AI 模型的选项。`ChatOptions` 类是 `ModelOptions` 的子类，用于定义少量可传递给 AI 模型的可移植（portable）选项。`ChatOptions` 类的定义如下：

```java
public interface ChatOptions extends ModelOptions {

	String getModel();
	Double getFrequencyPenalty();
	Integer getMaxTokens();
	Double getPresencePenalty();
	List<String> getStopSequences();
	Double getTemperature();
	Integer getTopK();
	Double getTopP();
	ChatOptions.Builder<?> mutate();

}
```

此外，每种特定模型的 ChatModel/StreamingChatModel 实现都可以拥有自己的、可传递给 AI 模型的选项。例如，OpenAI Chat Completion 模型就有自己的选项，如 `logitBias`、`seed` 和 `user`。

Spring AI 提供了一套精细的聊天模型配置与使用机制。它允许在启动时设置默认配置，同时提供按请求（per-request）覆盖这些设置的灵活性。这种方式使开发者能够轻松使用不同的 AI 模型并按需调整参数，且全部在 Spring AI 框架提供的一致接口之内完成。

使用 `ChatModel.call()` / `ChatModel/stream()` 时，传入的 prompt 需要包含一组完整的选项，这些选项将完全优先于在模型中设置的选项（或者在 `Prompt` 中使用 `null` 选项，以采用模型的默认值）。

[[Java/Spring AI/Reference/004 Chat Client API|ChatClient]] 抽象支持一种增量式的做法：用户可以提供"差量（delta）"定制器，按请求覆盖默认选项。

下面的流程图展示了 Spring AI 如何处理聊天模型的配置与执行：

![chat model conversions](https://docs.spring.io/spring-ai/_images/chat-model-conversions.png)

1. **启动配置 (Start-up Configuration)** - ChatModel/StreamingChatModel 使用"启动 (Start-Up)"聊天选项初始化。这些选项在 ChatModel 初始化期间设置，用于提供默认配置。
2. **运行时配置 (Runtime Configuration)** - 对于每个请求，Prompt 可以包含运行时 (Runtime) 聊天选项：这些选项完全覆盖启动选项。
3. **输入处理 (Input Processing)** - "转换输入 (Convert Input)" 步骤将输入指令转换为模型原生的、特定于模型的格式。
4. **输出处理 (Output Processing)** - "转换输出 (Convert Output)" 步骤将模型的响应转换为标准化的 `ChatResponse` 格式。

### ChatResponse

`ChatResponse` 类的结构如下：

```java
public class ChatResponse implements ModelResponse<Generation> {

    private final ChatResponseMetadata chatResponseMetadata;
	private final List<Generation> generations;

	@Override
	public ChatResponseMetadata getMetadata() {...}

    @Override
	public List<Generation> getResults() {...}

    // other methods omitted
}
```

[ChatResponse](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/model/ChatResponse.java) 类保存 AI 模型的输出，每个 `Generation` 实例包含由单个 prompt 产生的（可能多个）输出之一。

`ChatResponse` 类还携带了描述 AI 模型响应的 `ChatResponseMetadata` 元数据。

### Generation

最后，[Generation](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/model/Generation.java) 类继承自 `ModelResult`，用于表示模型输出（助手消息，assistant message）及相关元数据：

```java
public class Generation implements ModelResult<AssistantMessage> {

	private final AssistantMessage assistantMessage;
	private ChatGenerationMetadata chatGenerationMetadata;

	@Override
	public AssistantMessage getOutput() {...}

	@Override
	public ChatGenerationMetadata getMetadata() {...}

    // other methods omitted
}
```

## 可用实现 (Available Implementations)

下图展示了统一的接口 `ChatModel` 和 `StreamingChatModel` 如何用于与来自不同提供方的各种 AI 聊天模型交互：客户端应用可以保持 API 一致性的同时，轻松集成和切换不同的 AI 服务。

![spring ai chat completions clients](https://docs.spring.io/spring-ai/_images/spring-ai-chat-completions-clients.jpg)

- [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI Chat Completion]]（支持流式、多模态和函数调用）
- [[Java/Spring AI/Reference/Models/chat/027 Ollama|Ollama Chat Completion]]（支持流式、多模态和函数调用）
- [[Java/Spring AI/Reference/Models/embeddings/033 Amazon Bedrock|Amazon Bedrock]]
- [[Java/Spring AI/Reference/Models/chat/024 Mistral AI|Mistral AI Chat Completion]]（支持流式和函数调用）
- [[Java/Spring AI/Reference/Models/chat/018 Anthropic|Anthropic Chat Completion]]（支持流式和函数调用）
- [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|Qxotic jinfer Chat]]（JVM 内本地推理；支持流式、多模态和函数调用）

| | 有关可用 Chat Model 的详细对比，请参阅 [[Java/Spring AI/Reference/Models/chat/016 Chat Models Comparison|Chat Models Comparison]] 部分。 |

## 聊天模型 API (Chat Model API)

Spring AI 聊天模型 API 构建于 Spring AI `Generic Model API` 之上，提供了针对聊天（Chat）的特定抽象与实现。这使得客户端应用在保持 API 一致性的同时，能够轻松集成和切换不同的 AI 服务。下面的类图展示了 Spring AI 聊天模型 API 的主要类和接口。

![spring ai chat api](https://docs.spring.io/spring-ai/_images/spring-ai-chat-api.jpg)

## 相关笔记

- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Reference/Models/chat/016 Chat Models Comparison]]
- [[Java/Spring AI/Reference/007 Prompts]]
- [[Java/Spring AI/Reference/Models/014 Models]]
