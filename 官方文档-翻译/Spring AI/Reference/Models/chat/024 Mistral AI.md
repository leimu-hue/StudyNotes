---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/mistralai-chat.html
status: 已完成
---

# Mistral AI 对话模型 (Mistral AI Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/mistralai-chat.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **`MistralAiChatModel` 基于消息部件构建消息**：thinking → `ReasoningPart`，文本 → `TextPart`，引用标记/图片块 → `UnknownPart`，工具调用 → `ToolCallPart`；带 Mistral 推理的助手消息按部件顺序回放为内容块（推理模型可拿回思考内容）；带媒体的 `UserMessage` 部件按序发送（文本与图片可交错）。
> - `getText()` 无分隔符拼接文本块（此前用平台行分隔符，会在引用处拆开文本）。
> - 流式分片总是携带响应 id 和模型（无 usage 时报告空 usage）。
> - 推理仅在 `ReasoningPart` 带 `provider=mistral_ai` 属性时回放；`MistralAiApi.ChatCompletionMessage.ThinkChunk` 新增 `signature` 组件（record 模式解构需同步）。
> - **已弃用**：`MistralAiChatModel.THINKING_CONTENT_METADATA`，改从 `getReasoning()` 读取。

Spring AI 支持 Mistral AI 的各种 AI 语言模型。你可以与 Mistral AI 语言模型交互，并基于 Mistral 模型创建多语言对话助手。

> **提示**：Mistral AI 也提供与 OpenAI API 兼容的端点。请查看 [OpenAI API 兼容性](#openai-api-兼容性-openai-api-compatibility) 一节，了解如何使用 [[030 OpenAI|Spring AI OpenAI]] 集成来访问 Mistral 端点。

## 前提条件 (Prerequisites)

你需要先在 Mistral AI 创建 API，才能访问 Mistral AI 语言模型。

在 [Mistral AI 注册页面](https://auth.mistral.ai/ui/registration)创建账号，并在 [API Keys 页面](https://console.mistral.ai/api-keys/)生成 token。

Spring AI 项目定义了名为 `spring.ai.mistralai.api-key` 的配置属性，你应当把它设置为从 console.mistral.ai 获取的 `API Key` 值。

你可以在 `application.properties` 文件中设置该配置属性：

```properties
spring.ai.mistralai.api-key=<your-mistralai-api-key>
```

为了在处理 API key 等敏感信息时增强安全性，你可以使用 Spring Expression Language（SpEL）引用自定义环境变量：

```yaml
# In application.yml
spring:
  ai:
    mistralai:
      api-key: ${MISTRALAI_API_KEY}
```

```bash
# In your environment or .env file
export MISTRALAI_API_KEY=<your-mistralai-api-key>
```

你也可以在应用代码中以编程方式设置该配置：

```java
// Retrieve API key from a secure source or environment variable
String apiKey = System.getenv("MISTRALAI_API_KEY");
```

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 的构件发布在 Maven Central 和 Spring Snapshot 仓库中。请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把这些仓库添加到你的构建系统。

为了便于依赖管理，Spring AI 提供了 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建系统。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Mistral AI Chat Client 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-mistral-ai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-mistral-ai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

### 对话属性 (Chat Properties)

#### 重试属性 (Retry Properties)

前缀 `spring.ai.retry` 用作属性前缀，让你可以针对 Mistral AI 对话模型配置重试机制。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.retry.max-attempts` | 最大重试次数。 | 10 |
| `spring.ai.retry.backoff.initial-interval` | 指数退避策略的初始休眠时长。 | 2 sec. |
| `spring.ai.retry.backoff.multiplier` | 退避间隔的乘数。 | 5 |
| `spring.ai.retry.backoff.max-interval` | 最大退避时长。 | 3 min. |
| `spring.ai.retry.on-client-errors` | 若为 false，则抛出 `NonTransientAiException`，并且对 `4xx` 客户端错误码不进行重试 | false |
| `spring.ai.retry.exclude-on-http-codes` | 不应触发重试的 HTTP 状态码列表（例如用于抛出 NonTransientAiException）。 | empty |
| `spring.ai.retry.on-http-codes` | 应触发重试的 HTTP 状态码列表（例如用于抛出 TransientAiException）。 | empty |

#### 连接属性 (Connection Properties)

前缀 `spring.ai.mistralai` 用作属性前缀，让你可以连接到 OpenAI。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.mistralai.base-url` | 要连接的 URL | https://api.mistral.ai |
| `spring.ai.mistralai.api-key` | API Key | - |

#### 配置属性 (Configuration Properties)

> **注意**：对话自动配置的启用与禁用现在通过前缀为 `spring.ai.model.chat` 的顶层属性配置。
>
> 要启用，设置 spring.ai.model.chat=mistral（默认即为启用状态）
>
> 要禁用，设置 spring.ai.model.chat=none（或任何与 mistral 不匹配的值）
>
> 这一变更是为了支持配置多个模型。

前缀 `spring.ai.mistralai.chat` 是用作属性前缀，让你可以配置 Mistral AI 的对话模型实现。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.mistralai.chat.enabled`（已移除，不再有效） | 启用 Mistral AI 对话模型。 | true |
| `spring.ai.model.chat` | 启用 Mistral AI 对话模型。 | mistral |
| `spring.ai.mistralai.chat.base-url` | 可选，覆盖 `spring.ai.mistralai.base-url` 属性，提供对话专用的 URL。 | - |
| `spring.ai.mistralai.chat.api-key` | 可选，覆盖 `spring.ai.mistralai.api-key`，提供对话专用的 API Key。 | - |
| `spring.ai.mistralai.chat.model` | 要使用的 Mistral AI 对话模型 | `open-mistral-7b`、`open-mixtral-8x7b`、`open-mixtral-8x22b`、`mistral-small-latest`、`mistral-large-latest` |
| `spring.ai.mistralai.chat.temperature` | 采样温度，用于控制生成补全结果表面上的创造性。值越高输出越随机，值越低结果越聚焦、越确定。不建议在同一次补全请求中同时修改 `temperature` 和 `top_p`，因为这两个设置的相互作用难以预测。 | 0.8 |
| `spring.ai.mistralai.chat.max-tokens` | 聊天补全中要生成的最大 token 数。输入 token 与生成 token 的总长度受模型上下文长度限制。 | - |
| `spring.ai.mistralai.chat.safe-prompt` | 表示是否在所有对话之前注入安全提示词。 | false |
| `spring.ai.mistralai.chat.random-seed` | 该特性处于 Beta 阶段。如果指定，系统将尽最大努力进行确定性采样，使得使用相同 seed 和参数重复请求应返回相同结果。 | - |
| `spring.ai.mistralai.chat.stop` | 检测到该 token 时停止生成。若提供数组，则检测到其中任意一个 token 时停止。 | - |
| `spring.ai.mistralai.chat.top-p` | 一种替代 temperature 采样的方式，称为 nucleus sampling（核采样），模型只考虑具有 top_p 概率质量的 token 的结果。因此 0.1 表示只考虑构成前 10% 概率质量的 token。我们通常建议只修改这个或 `temperature` 中的一个，而不要同时修改两者。 | - |
| `spring.ai.mistralai.chat.response-format` | 一个对象，指定模型必须输出的格式。设置为 `{ "type": "json_object" }` 会启用 JSON 模式，该模式保证模型生成的消息是合法的 JSON。设置为 `{ "type": "json_schema" }` 并提供 schema 会启用原生结构化输出，保证模型的输出与所提供的 JSON schema 匹配。更多细节参见[结构化输出](#结构化输出-structured-output)一节。 | - |
| `spring.ai.mistralai.chat.reasoning-effort` | 控制可调推理模型的推理强度级别。合法值包括 `high` 或 `none`。 | - |
| `spring.ai.mistralai.chat.tools` | 模型可以调用的工具列表。目前仅支持将函数作为工具。使用它可以提供一组函数，模型可以为这些函数生成 JSON 输入。 | - |
| `spring.ai.mistralai.chat.tool-choice` | 控制模型调用哪个（如果有）函数。`none` 表示模型不会调用函数，而是生成一条消息。`auto` 表示模型可以在生成消息或调用函数之间选择。通过 `{"type: "function", "function": {"name": "my_function"}}` 指定某个特定函数，会强制模型调用该函数。在没有任何函数时默认值为 `none`。在存在函数时默认值为 `auto`。 | - |
| `spring.ai.mistralai.chat.tool-callbacks` | 要在 ChatModel 中注册的工具回调（Tool Callbacks）。 | - |

> **注意**：你可以为 `ChatModel` 和 `EmbeddingModel` 实现覆盖通用的 `spring.ai.mistralai.base-url` 和 `spring.ai.mistralai.api-key`。`spring.ai.mistralai.chat.base-url` 和 `spring.ai.mistralai.chat.api-key` 属性如果被设置，会优先于通用属性。如果你想为不同模型和不同模型端点使用不同的 Mistral AI 账号，这会很有用。

> **提示**：所有以 `spring.ai.mistralai.chat` 为前缀的属性都可以在运行时通过向 `Prompt` 调用中添加请求专用的对话选项来覆盖。

## 运行时选项 (Runtime Options)

[MistralAiChatOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/main/java/org/springframework/ai/mistralai/MistralAiChatOptions.java) 提供模型配置，例如要使用的模型、温度、频率惩罚等。

在启动时，可以通过 `MistralAiChatModel(api, options)` 构造函数或 `spring.ai.mistralai.chat.*` 属性来配置默认选项。

在运行时，你可以通过向 `Prompt` 调用中添加新的、请求专用的选项来覆盖默认选项。例如，要为某个特定请求覆盖默认的模型和温度：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Generate the names of 5 famous pirates.",
        MistralAiChatOptions.builder()
            .model(MistralAiApi.ChatModel.MISTRAL_LARGE.getValue())
            .temperature(0.5)
        .build()
    ));
```

> **提示**：除了模型专用的 [MistralAiChatOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/main/java/org/springframework/ai/mistralai/MistralAiChatOptions.java)，你还可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，它通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 工具调用 (Tool Calling)

`MistralAiChatModel` 支持工具调用。模型可以请求执行工具，但自身并不运行工具——由 Spring AI 负责执行。

对大多数应用来说，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor`——参见[[065 Tool Calling|工具调用]]。若需要自行驱动循环这种低层次控制，请参见[[068 ChatModel Tool Calling|ChatModel 工具调用]]。

## 结构化输出 (Structured Output)

Mistral AI 通过 JSON Schema 支持原生结构化输出，确保模型生成的响应严格符合你指定的结构。该特性适用于 Mistral Small 及之后的模型。

### 使用 ChatClient 与原生结构化输出 (Using ChatClient with Native Structured Output)

使用结构化输出最简单的方式是借助 `ChatClient` 高层 API 和 `ENABLE_NATIVE_STRUCTURED_OUTPUT` 顾问器：

```java
record ActorsFilms(String actor, List<String> movies) {}

ActorsFilms actorsFilms = ChatClient.create(chatModel).prompt()
    .advisors(AdvisorParams.ENABLE_NATIVE_STRUCTURED_OUTPUT)
    .user("Generate the filmography of 5 movies for Tom Hanks.")
    .call()
    .entity(ActorsFilms.class);
```

这种方式会自动：

- 从你的 Java 类生成 JSON schema
- 配置模型使用原生结构化输出
- 把响应解析为你指定的类型

### 直接使用 ResponseFormat (Using ResponseFormat Directly)

若需要更多控制，你可以把 `ResponseFormat` 类与 `MistralAiChatOptions` 结合使用：

```java
record MovieRecommendation(String title, String director, int year, String plotSummary) {}

var options = MistralAiChatOptions.builder()
    .model(MistralAiApi.ChatModel.MISTRAL_SMALL.getValue())
    .responseFormat(ResponseFormat.jsonSchema(MovieRecommendation.class))
    .build();

ChatResponse response = chatModel.call(
    new Prompt("Recommend a classic science fiction movie.", options));
```

`ResponseFormat` 类提供若干工厂方法：

* `ResponseFormat.text()` - 返回纯文本输出（默认）
* `ResponseFormat.jsonObject()` - 返回合法 JSON（不强制 schema）
* `ResponseFormat.jsonSchema(Class<?>)` - 从 Java 类生成 schema
* `ResponseFormat.jsonSchema(String)` - 使用 JSON schema 字符串
* `ResponseFormat.jsonSchema(Map)` - 使用 JSON schema map

### JSON 模式 vs 结构化输出 (JSON Mode vs Structured Output)

Mistral AI 支持两种与 JSON 相关的模式：

* **JSON 模式**（`json_object`）：保证输出是合法 JSON，但不强制特定结构
* **结构化输出**（`json_schema`）：保证输出与你的 JSON schema 匹配

```java
// JSON Mode - any valid JSON
var jsonMode = MistralAiChatOptions.builder()
    .responseFormat(ResponseFormat.jsonObject())
    .build();

// Structured Output - specific schema enforced
var structuredOutput = MistralAiChatOptions.builder()
    .responseFormat(ResponseFormat.jsonSchema(MyClass.class))
    .build();
```

关于结构化输出的更多信息，请参见 [[009 Structured Output|结构化输出]] 文档。

## 推理模型 (Reasoning Models)

Mistral 提供两种推理方式：

* 可调式：通过 `reasoning_effort` 参数在 Mistral Small 4 和 Mistral Medium 3.5 上可用。让模型可以按不同强度进行思考。
* 原生式：适用于 Magistral 模型系列。这些模型总会生成推理轨迹，是专为深度推理任务构建的。

### 推理强度 (Reasoning Effort)

你可以通过 `MistralAiChatOptions` 中的 `reasoningEffort` 属性配置推理强度。这样就能调整模型在生成响应前用于推理的计算量。

```java
var options = MistralAiChatOptions.builder()
    .model(MistralAiApi.ChatModel.MISTRAL_SMALL.getValue()) // Or any adjustable reasoning model
    .reasoningEffort(MistralAiApi.ChatCompletionRequest.ReasoningEffort.HIGH)
    .build();

ChatResponse response = chatModel.call(
    new Prompt("Solve this complex math problem...", options));
```

### 推理内容 (Reasoning Content)

Mistral 推理模型会暴露其内部思维链（chain of thought）和引用信息。Spring AI 会把这些从 API 响应映射到消息元数据中。

你可以从 `AssistantMessage` 中访问以下元数据键：

* `reference_content`：把模型响应与其来源文档关联起来的唯一键，用于可追溯性和引用。
* `thinking_content`：模型得出最终答案所经历的逐步推理过程（仅推理模型可访问）。
* `reference_thinking_content`：把模型推理步骤与其来源文档关联起来的唯一键，用于可追溯性和引用（可能仅推理模型可访问）。

```java
ChatResponse response = chatModel.call(new Prompt("Solve this complex math problem..."));

AssistantMessage message = response.getResult().getOutput();

// Access the thinking content from metadata
String thinking = (String) message.getMetadata().get(MistralAiChatModel.THINKING_CONTENT_METADATA);
if (thinking != null && !thinking.isEmpty()) {
    System.out.println("Model's thinking process:");
    System.out.println(thinking);
}
```

## 多模态 (Multimodal)

多模态（Multimodality）指模型能够同时理解和处理来自多种来源的信息，包括文本、图像、音频以及其他数据格式。Mistral AI 支持文本与视觉模态。

### 视觉 (Vision)

Mistral AI 模型提供视觉多模态支持。更多信息请参阅 [Vision](https://docs.mistral.ai/capabilities/vision/) 指南。

Mistral AI 的 [User Message API](https://docs.mistral.ai/api/#tag/chat/operation/chat_completion_v1_chat_completions_post) 可以在消息中包含一组 base64 编码的图像或图像 URL。Spring AI 的 [Message](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-client-chat/src/main/java/org/springframework/ai/chat/messages/Message.java) 接口通过引入 [Media](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-commons/src/main/java/org/springframework/ai/content/Media.java) 类型来支持多模态 AI 模型。该类型涵盖消息中媒体附件的数据与详细信息，使用 Spring 的 `org.springframework.util.MimeType` 和 `org.springframework.core.io.Resource` 表示原始媒体数据。

下面是从 `MistralAiChatModelIT.java` 中摘取的一段代码示例，演示如何把用户文本与图像融合使用。

```java
var imageResource = new ClassPathResource("/multimodal.test.png");

var userMessage = new UserMessage("Explain what do you see on this picture?",
        new Media(MimeTypeUtils.IMAGE_PNG, this.imageResource));

ChatResponse response = chatModel.call(new Prompt(this.userMessage,
        ChatOptions.builder().model(MistralAiApi.ChatModel.MISTRAL_LARGE.getValue()).build()));
```

或者等价的图像 URL 写法：

```java
var userMessage = new UserMessage("Explain what do you see on this picture?",
        new Media(MimeTypeUtils.IMAGE_PNG,
                URI.create("https://docs.spring.io/spring-ai/reference/_images/multimodal.test.png")));

ChatResponse response = chatModel.call(new Prompt(this.userMessage,
        ChatOptions.builder().model(MistralAiApi.ChatModel.MISTRAL_LARGE.getValue()).build()));
```

> **提示**：你也可以传入多张图像。

该示例展示了模型以 `multimodal.test.png` 图像为输入：

![多模态测试图像](https://docs.spring.io/spring-ai/reference/_images/multimodal.test.png)

再加上文本消息 "Explain what do you see on this picture?"，并生成如下响应：

```none
This is an image of a fruit bowl with a simple design. The bowl is made of metal with curved wire edges that
create an open structure, allowing the fruit to be visible from all angles. Inside the bowl, there are two
yellow bananas resting on top of what appears to be a red apple. The bananas are slightly overripe, as
indicated by the brown spots on their peels. The bowl has a metal ring at the top, likely to serve as a handle
for carrying. The bowl is placed on a flat surface with a neutral-colored background that provides a clear
view of the fruit inside.
```

## OpenAI API 兼容性 (OpenAI API Compatibility)

Mistral 与 OpenAI API 兼容，你可以使用 [[030 OpenAI|Spring AI OpenAI]] 客户端来访问 Mistral。为此，你需要把 OpenAI base URL 配置为 Mistral AI 平台：`spring.ai.openai.chat.base-url=https://api.mistral.ai/v1`，选择一个 Mistral 模型：`spring.ai.openai.chat.model=mistral-small-latest`，并设置 Mistral AI API key：`spring.ai.openai.chat.api-key=<YOUR MISTRAL API KEY`。

关于通过 Spring AI OpenAI 使用 Mistral 的示例，请参考 [MistralWithOpenAiChatModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/chat/proxy/MistralWithOpenAiChatModelIT.java) 测试。

## 示例控制器（自动配置）(Sample Controller (Auto-configuration))

[创建一个](https://start.spring.io/)新的 Spring Boot 项目，并把 `spring-ai-starter-model-mistral-ai` 添加到你的 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，以启用并配置 Mistral AI 对话模型：

```properties
spring.ai.mistralai.api-key=YOUR_API_KEY
spring.ai.mistralai.chat.model=mistral-small-latest
spring.ai.mistralai.chat.temperature=0.7
```

> **提示**：把 `api-key` 替换为你的 Mistral AI 凭证。

这会创建一个 `MistralAiChatModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@RestController` 类示例，它使用对话模型进行文本生成。

```java
@RestController
public class ChatController {

    private final MistralAiChatModel chatModel;

    @Autowired
    public ChatController(MistralAiChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/ai/generate")
    public Map<String,String> generate(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        return Map.of("generation", this.chatModel.call(message));
    }

    @GetMapping("/ai/generateStream")
	public Flux<ChatResponse> generateStream(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        var prompt = new Prompt(new UserMessage(message));
        return this.chatModel.stream(prompt);
    }
}
```

## 手动配置 (Manual Configuration)

[MistralAiChatModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/main/java/org/springframework/ai/mistralai/MistralAiChatModel.java) 实现了 `ChatModel` 和 `StreamingChatModel`，并使用低层 API 连接到 Mistral AI 服务。

把 `spring-ai-mistral-ai` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-mistral-ai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-mistral-ai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

接下来，创建一个 `MistralAiChatModel` 并用它进行文本生成：

```java
var mistralAiApi = new MistralAiApi(System.getenv("MISTRAL_AI_API_KEY"));

var chatModel = new MistralAiChatModel(this.mistralAiApi, MistralAiChatOptions.builder()
                .model(MistralAiApi.ChatModel.MISTRAL_LARGE.getValue())
                .temperature(0.4)
                .maxTokens(200)
                .build());

ChatResponse response = this.chatModel.call(
    new Prompt("Generate the names of 5 famous pirates."));

// Or with streaming responses
Flux<ChatResponse> response = this.chatModel.stream(
    new Prompt("Generate the names of 5 famous pirates."));
```

`MistralAiChatOptions` 提供对话请求的配置信息。`MistralAiChatOptions.Builder` 是流畅式选项构建器。

### 低层 MistralAiApi 客户端 (Low-level MistralAiApi Client)

[MistralAiApi](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/main/java/org/springframework/ai/mistralai/api/MistralAiApi.java) 为 [Mistral AI API](https://docs.mistral.ai/api/) 提供了轻量级 Java 客户端。

下面是一段简单代码，演示如何以编程方式使用该 API：

```java
MistralAiApi mistralAiApi = new MistralAiApi(System.getenv("MISTRAL_AI_API_KEY"));

ChatCompletionMessage chatCompletionMessage =
    new ChatCompletionMessage("Hello world", Role.USER);

// Sync request
ResponseEntity<ChatCompletion> response = this.mistralAiApi.chatCompletionEntity(
    new ChatCompletionRequest(List.of(this.chatCompletionMessage), MistralAiApi.ChatModel.MISTRAL_LARGE.getValue(), 0.8, false));

// Streaming request
Flux<ChatCompletionChunk> streamResponse = this.mistralAiApi.chatCompletionStream(
        new ChatCompletionRequest(List.of(this.chatCompletionMessage), MistralAiApi.ChatModel.MISTRAL_LARGE.getValue(), 0.8, true));
```

更多信息请参阅 [MistralAiApi.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/main/java/org/springframework/ai/mistralai/api/MistralAiApi.java) 的 JavaDoc。

#### MistralAiApi 示例 (MistralAiApi Samples)

* [MistralAiApiIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/test/java/org/springframework/ai/mistralai/api/MistralAiApiIT.java) 测试提供了一些使用该轻量级库的通用示例。

* [PaymentStatusFunctionCallingIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/test/java/org/springframework/ai/mistralai/api/tool/PaymentStatusFunctionCallingIT.java) 测试展示了如何使用低层 API 调用工具函数。它基于 [Mistral AI Function Calling](https://docs.mistral.ai/guides/function-calling/) 教程。

## Mistral AI OCR

Spring AI 支持使用 Mistral AI 进行光学字符识别（OCR）。这让你可以从文档中提取文本和图像数据。

## 前提条件 (Prerequisites)

你需要先在 Mistral AI 创建 API，才能访问 Mistral AI 语言模型。在 [Mistral AI 注册页面](https://auth.mistral.ai/ui/registration)创建账号，并在 [API Keys 页面](https://console.mistral.ai/api-keys/)生成 token。

### 添加依赖 (Add Dependencies)

要使用 Mistral AI OCR API，你需要把 `spring-ai-mistral-ai` 依赖添加到项目中。

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-mistral-ai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-mistral-ai'
}
```

### 低层 MistralOcrApi 客户端 (Low-level MistralOcrApi Client)

[MistralOcrApi](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/main/java/org/springframework/ai/mistralai/api/MistralOcrApi.java) 为 [Mistral AI OCR API](https://docs.mistral.ai/api/#tag/OCR) 提供了轻量级 Java 客户端。

下面是一段简单代码，演示如何以编程方式使用该 API：

```java
MistralOcrApi mistralAiApi = new MistralOcrApi(System.getenv("MISTRAL_AI_API_KEY"));

String documentUrl = "https://arxiv.org/pdf/2201.04234";
MistralOcrApi.OCRRequest request = new MistralOcrApi.OCRRequest(
        MistralOcrApi.OCRModel.MISTRAL_OCR_LATEST.getValue(), "test_id",
        new MistralOcrApi.OCRRequest.DocumentURLChunk(documentUrl), List.of(0, 1, 2), true, 5, 50);

ResponseEntity<MistralOcrApi.OCRResponse> response = mistralAiApi.ocr(request);
```

更多信息请参阅 [MistralOcrApi.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/main/java/org/springframework/ai/mistralai/api/MistralOcrApi.java) 的 JavaDoc。

#### MistralOcrApi 示例 (MistralOcrApi Sample)

* [MistralOcrApiIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/test/java/org/springframework/ai/mistralai/api/MistralOcrApiIT.java) 测试提供了一些使用该轻量级库的通用示例。

## 相关笔记

- [[009 Structured Output]]
- [[030 OpenAI]]
- [[065 Tool Calling]]
- [[013 Multimodality]]
