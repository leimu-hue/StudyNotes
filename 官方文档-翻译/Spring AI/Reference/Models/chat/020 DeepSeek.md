---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/deepseek-chat.html
status: 已完成
---

# DeepSeek 对话模型 (DeepSeek Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/deepseek-chat.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **`DeepSeekChatModel` 基于消息部件构建消息**：`reasoning_content` → `ReasoningPart`，content → `TextPart`，工具调用 → `ToolCallPart`；聊天前缀补全标志改为元数据条目 `DeepSeekChatModel.PREFIX_METADATA_KEY`（`deepseek.prefix`），只在提示的最后一条消息上生效。
> - 流式响应现在保留推理：聚合后的消息持有 `ReasoningPart` 并以 `reasoning_content` 回放（思考模式下 DeepSeek 要求携带工具的请求每条助手消息都如此）。
> - **已弃用**：`DeepSeekAssistantMessage`（仍返回以兼容强制类型转换）；`reasoningContent(...)`/`prefix(...)` 等访问器改为视图。**已移除**：`prefixAssistantMessage(...)` 工厂方法。
> - **流式改经 `DeepSeekApi.chatCompletionStreamRaw`**：覆盖/打桩 `chatCompletionStream` 的子类或测试 mock 不再生效，需改为 `chatCompletionStreamRaw`，否则流式会 NPE。

Spring AI 支持 DeepSeek 提供的多种 AI 语言模型。你可以与 DeepSeek 语言模型交互，并基于 DeepSeek 模型构建多语言对话助手。

## 前置条件 (Prerequisites)

你需要先在 DeepSeek 创建 API key 才能访问 DeepSeek 语言模型。

在 [DeepSeek 注册页面 (DeepSeek registration page)](https://platform.deepseek.com/sign_up) 创建账户，并在 [API Keys 页面 (API Keys page)](https://platform.deepseek.com/api_keys) 生成 token。

Spring AI 项目定义了一个名为 `spring.ai.deepseek.api-key` 的配置属性，你应将其设置为从 API Keys 页面获取的 `API Key` 值。

你可以在 `application.properties` 文件中设置该配置属性：

```properties
spring.ai.deepseek.api-key=<your-deepseek-api-key>
```

在处理 API key 等敏感信息时，为增强安全性，你可以使用 Spring Expression Language（SpEL）引用自定义环境变量：

```yaml
# In application.yml
spring:
  ai:
    deepseek:
      api-key: ${DEEPSEEK_API_KEY}
```

```bash
# In your environment or .env file
export DEEPSEEK_API_KEY=<your-deepseek-api-key>
```

你也可以在应用代码中以编程方式设置该配置：

```java
// Retrieve API key from a secure source or environment variable
String apiKey = System.getenv("DEEPSEEK_API_KEY");
```

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 的构件（artifact）发布在 Spring Milestone 与 Snapshot 仓库中。请参阅 [[003 Getting Started|构件仓库 (Artifact Repositories)]] 章节，把这些仓库添加到你的构建系统。

为便于依赖管理，Spring AI 提供了 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参阅 [[003 Getting Started|依赖管理 (Dependency Management)]] 章节，把 Spring AI BOM 添加到你的构建系统。

## 自动配置 (Auto-configuration)

Spring AI 为 DeepSeek 对话模型提供了 Spring Boot 自动配置。要启用它，请将以下依赖添加到项目 Maven 的 `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-deepseek</artifactId>
</dependency>
```

或添加到 Gradle 的 `build.gradle` 文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-deepseek'
}
```

> **提示**：请参阅 [[003 Getting Started|依赖管理 (Dependency Management)]] 章节，将 Spring AI BOM 添加到你的构建文件中。

### 对话属性 (Chat Properties)

#### 重试属性 (Retry Properties)

前缀 `spring.ai.retry` 是属性前缀，用于配置 DeepSeek 对话模型的重试机制。

| 属性 (Property) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `spring.ai.retry.max-attempts` | 最大重试次数。 | `10` |
| `spring.ai.retry.backoff.initial-interval` | 指数退避策略的初始休眠时长。 | `2 sec.` |
| `spring.ai.retry.backoff.multiplier` | 退避间隔乘数。 | `5` |
| `spring.ai.retry.backoff.max-interval` | 最大退避时长。 | `3 min.` |
| `spring.ai.retry.on-client-errors` | 如果为 false，则抛出 `NonTransientAiException`，并且不会对 `4xx` 客户端错误码进行重试 | `false` |
| `spring.ai.retry.exclude-on-http-codes` | 不应触发重试的 HTTP 状态码列表（例如抛出 `NonTransientAiException`）。 | 空 |
| `spring.ai.retry.on-http-codes` | 应触发重试的 HTTP 状态码列表（例如抛出 `TransientAiException`）。 | 空 |

#### 连接属性 (Connection Properties)

前缀 `spring.ai.deepseek` 是属性前缀，用于连接 DeepSeek。

| 属性 (Property) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `spring.ai.deepseek.base-url` | 要连接的 URL | `https://api.deepseek.com` |
| `spring.ai.deepseek.api-key` | API Key | `-` |

#### 配置属性 (Configuration Properties)

> **注意**：对话自动配置的启用与禁用现在通过以 `spring.ai.model.chat` 为前缀的顶层属性进行配置。
>
> 启用方式：`spring.ai.model.chat=deepseek`（默认即为启用状态）
>
> 禁用方式：`spring.ai.model.chat=none`（或任何与 `deepseek` 不匹配的值）
>
> 做出这一变更，是为了支持同时配置多个模型。

前缀 `spring.ai.deepseek.chat` 是属性前缀，用于配置 DeepSeek 的对话模型实现。

| 属性 (Property) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `spring.ai.deepseek.chat.enabled`（已移除，不再有效） | 启用 DeepSeek 对话模型。 | `true` |
| `spring.ai.model.chat` | 启用 DeepSeek 对话模型。 | `deepseek` |
| `spring.ai.deepseek.chat.base-url` | 可选地覆盖 `spring.ai.deepseek.base-url`，以提供对话专用的 URL | `https://api.deepseek.com/` |
| `spring.ai.deepseek.chat.api-key` | 可选地覆盖 `spring.ai.deepseek.api-key`，以提供对话专用的 API key | `-` |
| `spring.ai.deepseek.chat.completions-path` | 对话补全（chat completions）端点的路径 | `/chat/completions` |
| `spring.ai.deepseek.chat.beta-prefix-path` | beta 特性端点的前缀路径 | `/beta` |
| `spring.ai.deepseek.chat.model` | 要使用的模型 ID。你可以使用 `deepseek-v4-flash`、`deepseek-v4-pro`、`deepseek-chat` 或 `deepseek-reasoner`。 | `deepseek-v4-flash` |
| `spring.ai.deepseek.chat.frequency-penalty` | 介于 -2.0 与 2.0 之间的数字。正值会根据新 token 到目前为止在文本中出现的频率对其进行惩罚，从而降低模型逐字重复同一行的可能性。 | `0.0f` |
| `spring.ai.deepseek.chat.max-tokens` | 对话补全中可生成的最大 token 数量。输入 token 与生成 token 的总长度受模型上下文长度限制。 | `-` |
| `spring.ai.deepseek.chat.presence-penalty` | 介于 -2.0 与 2.0 之间的数字。正值会根据新 token 是否已出现在文本中对其进行惩罚，从而提高模型谈论新话题的可能性。 | `0.0f` |
| `spring.ai.deepseek.chat.stop` | 最多 4 个序列，API 在这些序列处停止生成后续 token。 | `-` |
| `spring.ai.deepseek.chat.temperature` | 使用的采样温度，介于 0 与 2 之间。较高的值（如 0.8）会让输出更随机，较低的值（如 0.2）会让输出更聚焦、更确定。我们通常建议调整该参数或 `top_p`，但不要同时调整两者。 | `1.0F` |
| `spring.ai.deepseek.chat.top-p` | 温度采样的一种替代方案，称为核采样（nucleus sampling），模型只考虑累计概率质量达到 top_p 的 token 结果。因此 0.1 表示只考虑累计概率质量前 10% 的 token。我们通常建议调整该参数或 `temperature`，但不要同时调整两者。 | `1.0F` |
| `spring.ai.deepseek.chat.logprobs` | 是否返回输出 token 的对数概率。如果为 true，则返回消息内容中每个输出 token 的对数概率。 | `-` |
| `spring.ai.deepseek.chat.top-logprobs` | 介于 0 与 20 之间的整数，指定每个 token 位置上要返回的最可能 token 数量，每个都带有对应的对数概率。使用该参数时必须把 `logprobs` 设为 true。 | `-` |
| `spring.ai.deepseek.chat.thinking.type` | 控制思考模式与非思考模式之间的切换。设为 `enabled` 时使用思考模式；设为 `disabled` 时使用非思考模式。 | `-` |
| `spring.ai.deepseek.chat.reasoning-effort` | 控制 DeepSeek 模型的推理强度级别。普通请求默认 `high`；复杂的 Agent 风格请求（如 Claude Code、OpenCode）会自动使用 `max`。 | `-` |
| `spring.ai.deepseek.chat.tool-callbacks` | 要向 ChatModel 注册的工具回调（Tool Callbacks）。 | `-` |

> **注意**：你可以为 `ChatModel` 实现覆盖公共的 `spring.ai.deepseek.base-url` 与 `spring.ai.deepseek.api-key`。`spring.ai.deepseek.chat.base-url` 与 `spring.ai.deepseek.chat.api-key` 属性若已设置，则优先于公共属性。当你想为不同模型、不同模型端点使用不同的 DeepSeek 账户时，这很有用。

> **提示**：所有以 `spring.ai.deepseek.chat` 为前缀的属性都可以在运行时通过向 `Prompt` 调用添加请求特定的选项来覆盖。

## 运行时选项 (Runtime Options)

[DeepSeekChatOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-deepseek/src/main/java/org/springframework/ai/deepseek/DeepSeekChatOptions.java) 提供了模型配置，例如要使用的模型、temperature、frequency penalty 等。

在启动时，可以通过 `DeepSeekChatModel(api, options)` 构造函数或 `spring.ai.deepseek.chat.*` 属性配置默认选项。

在运行时，你可以向 `Prompt` 调用添加新的、请求特定的选项来覆盖默认选项。例如，为某次特定请求覆盖默认模型与 temperature：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Generate the names of 5 famous pirates. Please provide the JSON response without any code block markers such as ```json```.",
        DeepSeekChatOptions.builder()
            .withModel(DeepSeekApi.ChatModel.DEEPSEEK_V4_PRO.getValue())
            .withTemperature(0.8f)
        .build()
    ));
```

> **提示**：除了模型特定的 [DeepSeekChatOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-deepseek/src/main/java/org/springframework/ai/deepseek/DeepSeekChatOptions.java)，你也可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 示例控制器（自动配置）(Sample Controller (Auto-configuration))

[创建一个 (Create)](https://start.spring.io/) 新的 Spring Boot 项目，并把 `spring-ai-starter-model-deepseek` 添加到 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，以启用并配置 DeepSeek 对话模型：

```properties
spring.ai.deepseek.api-key=YOUR_API_KEY
spring.ai.deepseek.chat.model=deepseek-v4-pro
spring.ai.deepseek.chat.temperature=0.8
```

> **提示**：请把 `api-key` 替换为你自己的 DeepSeek 凭证。

这会创建一个 `DeepSeekChatModel` 实现，你可以把它注入到类中。下面是一个简单的 `@Controller` 类示例，它使用对话模型进行文本生成。

```java
@RestController
public class ChatController {

    private final DeepSeekChatModel chatModel;

    @Autowired
    public ChatController(DeepSeekChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/ai/generate")
    public Map generate(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        return Map.of("generation", chatModel.call(message));
    }

    @GetMapping("/ai/generateStream")
	public Flux<ChatResponse> generateStream(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        var prompt = new Prompt(new UserMessage(message));
        return chatModel.stream(prompt);
    }
}
```

## 工具调用 (Tool Calling)

`DeepSeekChatModel` 支持工具调用。模型可以请求执行工具，但不会自行运行工具——由 Spring AI 负责执行。

对大多数应用而言，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor`——参见 [[065 Tool Calling|工具调用 (Tool Calling)]]。如果需要底层控制、由你自己驱动循环，请参见 [[068 ChatModel Tool Calling|ChatModel 工具调用 (ChatModel Tool Calling)]]。

## 对话前缀补全 (Chat Prefix Completion)

对话前缀补全遵循 Chat Completion API 的做法，即由用户提供 assistant 的前缀消息，让模型补全消息的剩余部分。

使用前缀补全时，用户必须确保消息列表中的最后一条消息是 `DeepSeekAssistantMessage`。

下面是一个完整的 Java 代码示例，演示对话前缀补全。在该示例中，我们把 assistant 的前缀消息设为 `"```python\n"` 以强制模型输出 Python 代码，并把 stop 参数设为 `['```']` 以防止模型输出额外解释。

```java
@RestController
public class CodeGenerateController {

    private final DeepSeekChatModel chatModel;

    @Autowired
    public ChatController(DeepSeekChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/ai/generatePythonCode")
    public String generate(@RequestParam(value = "message", defaultValue = "Please write quick sort code") String message) {
		UserMessage userMessage = new UserMessage(message);
		Message assistantMessage = DeepSeekAssistantMessage.builder().content("```python\\n").prefix(true).build();
		Prompt prompt = new Prompt(List.of(userMessage, assistantMessage), ChatOptions.builder().stopSequences(List.of("```")).build());
		ChatResponse response = chatModel.call(prompt);
		return response.getResult().getOutput().getText();
    }
}
```

## 推理支持 (Reasoning support)

你可以使用 `DeepSeekAssistantMessage` 获取支持该特性的模型所生成的思维链（CoT）内容。

```java
public void deepSeekReasoningExample() {
    DeepSeekChatOptions promptOptions = DeepSeekChatOptions.builder()
            .build();
    Prompt prompt = new Prompt("9.11 and 9.8, which is greater?", promptOptions);
    ChatResponse response = chatModel.call(prompt);

    // Get the CoT content generated by the model
    DeepSeekAssistantMessage deepSeekAssistantMessage = (DeepSeekAssistantMessage) response.getResult().getOutput();
    String reasoningContent = deepSeekAssistantMessage.getReasoningContent();
    String text = deepSeekAssistantMessage.getText();
}
```

### 思考模式 (Thinking Mode)

DeepSeek 模型支持在思考模式与非思考模式之间切换。思考模式可通过 `Thinking` 选项控制，它接受 `Thinking.ENABLED`（思考模式）或 `Thinking.DISABLED`（非思考模式）。当思考被禁用时，模型不会生成任何推理内容。

```java
public void deepSeekThinkingExample() {
    DeepSeekChatOptions promptOptions = DeepSeekChatOptions.builder()
            .thinking(Thinking.DISABLED)
            .build();
    Prompt prompt = new Prompt("9.11 and 9.8, which is greater?", promptOptions);
    ChatResponse response = chatModel.call(prompt);

    DeepSeekAssistantMessage deepSeekAssistantMessage = (DeepSeekAssistantMessage) response.getResult().getOutput();
    // No reasoning content is produced when thinking is disabled
    String reasoningContent = deepSeekAssistantMessage.getReasoningContent();
    String text = deepSeekAssistantMessage.getText();
}
```

思考模式也可以通过 `enableThinking()` 与 `disableThinking()` 构建器便捷方法切换，或通过 `spring.ai.deepseek.chat.thinking.type` 属性进行全局配置。

### 推理强度 (Reasoning Effort)

DeepSeek 模型允许你通过 `ReasoningEffort` 选项控制推理强度级别。普通请求默认使用 `ReasoningEffort.HIGH`，而复杂的 Agent 风格请求（如 Claude Code、OpenCode）会自动使用 `ReasoningEffort.MAX`。

```java
public void deepSeekReasoningEffortExample() {
    DeepSeekChatOptions promptOptions = DeepSeekChatOptions.builder()
            .reasoningEffort(ReasoningEffort.MAX)
            .build();
    Prompt prompt = new Prompt("9.11 and 9.8, which is greater?", promptOptions);
    ChatResponse response = chatModel.call(prompt);

    DeepSeekAssistantMessage deepSeekAssistantMessage = (DeepSeekAssistantMessage) response.getResult().getOutput();
    String reasoningContent = deepSeekAssistantMessage.getReasoningContent();
    String text = deepSeekAssistantMessage.getText();
}
```

推理强度也可以通过 `reasoningEffortHigh()` 与 `reasoningEffortMax()` 构建器便捷方法设置，或通过 `spring.ai.deepseek.chat.reasoning-effort` 属性进行全局配置。

## 推理模型多轮对话 (Reasoning Model Multi-round Conversation)

在对话的每一轮中，模型都会输出思维链（`reasoning_content`）与最终答案（`content`）。在下一轮对话中，前几轮的思维链不会被拼接到上下文中，如下图所示：

![推理模型多轮对话示例 (Multimodal Test Image)](https://docs.spring.io/spring-ai/reference/_images/deepseek_r1_multiround_example.png)

## 手动配置 (Manual Configuration)

[DeepSeekChatModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-deepseek/src/main/java/org/springframework/ai/deepseek/DeepSeekChatModel.java) 实现了 `ChatModel` 与 `StreamingChatModel`，并使用底层 API 连接 DeepSeek 服务。

将 `spring-ai-deepseek` 依赖添加到项目 Maven 的 `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-deepseek</artifactId>
</dependency>
```

或添加到 Gradle 的 `build.gradle` 文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-deepseek'
}
```

> **提示**：请参阅 [[003 Getting Started|依赖管理 (Dependency Management)]] 章节，将 Spring AI BOM 添加到你的构建文件中。

接下来，创建一个 `DeepSeekChatModel` 并将其用于文本生成：

```java
DeepSeekApi deepSeekApi = DeepSeekApi.builder()
        .apiKey(System.getenv("DEEPSEEK_API_KEY"))
        .build();
DeepSeekChatOptions options = DeepSeekChatOptions.builder()
        .model(DeepSeekApi.ChatModel.DEEPSEEK_V4_PRO.getValue())
        .temperature(0.4)
        .maxTokens(200)
        .build();
DeepSeekChatModel chatModel = DeepSeekChatModel.builder()
        .deepSeekApi(deepSeekApi)
        .options(options)
        .build();
ChatResponse response = chatModel.call(
    new Prompt("Generate the names of 5 famous pirates."));

// Or with streaming responses
Flux<ChatResponse> streamResponse = chatModel.stream(
    new Prompt("Generate the names of 5 famous pirates."));
```

`DeepSeekChatOptions` 提供对话请求的配置信息。`DeepSeekChatOptions.Builder` 是一个流畅式选项构建器。

### 底层 DeepSeekApi 客户端 (Low-level DeepSeekApi Client)

[DeepSeekApi](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-deepseek/src/main/java/org/springframework/ai/deepseek/api/DeepSeekApi.java) 是 [DeepSeek API](https://platform.deepseek.com/api-docs/) 的轻量级 Java 客户端。

下面是一段简单代码，展示如何以编程方式使用该 API：

```java
DeepSeekApi deepSeekApi =
    new DeepSeekApi(System.getenv("DEEPSEEK_API_KEY"));

ChatCompletionMessage chatCompletionMessage =
    new ChatCompletionMessage("Hello world", Role.USER);

// Sync request
ResponseEntity<ChatCompletion> response = deepSeekApi.chatCompletionEntity(
    new ChatCompletionRequest(List.of(chatCompletionMessage), DeepSeekApi.ChatModel.DEEPSEEK_V4_FLASH.getValue(), 0.7, false));

// Streaming request
Flux<ChatCompletionChunk> streamResponse = deepSeekApi.chatCompletionStream(
    new ChatCompletionRequest(List.of(chatCompletionMessage), DeepSeekApi.ChatModel.DEEPSEEK_V4_FLASH.getValue(), 0.7, true));
```

更多信息请参阅 [DeepSeekApi.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-deepseek/src/main/java/org/springframework/ai/deepseek/api/DeepSeekApi.java) 的 JavaDoc。

#### DeepSeekApi 示例 (DeepSeekApi Samples)

* [DeepSeekApiIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-deepseek/src/test/java/org/springframework/ai/deepseek/api/DeepSeekApiIT.java) 测试提供了一些关于如何使用这个轻量级库的通用示例。

## 相关笔记

- [[015 Chat Models]]
- [[004 Chat Client API]]
- [[065 Tool Calling]]
- [[068 ChatModel Tool Calling]]
- [[014 Models]]
