---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/groq-chat.html
status: 已完成
---

# Groq 对话模型 (Groq Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/groq-chat.html（Spring AI 2.0.2 Reference）

[Groq](https://groq.com/) 是一个基于 LPU™ 的极速 AI 推理引擎，支持多种 [AI 模型](https://console.groq.com/docs/models)，支持 `Tool/Function Calling`（工具/函数调用），并暴露一个与 `OpenAI API` 兼容的端点。

Spring AI 通过复用现有的 [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI]] 客户端来集成 [Groq](https://groq.com/)。为此你需要获取 [Groq Api Key](https://console.groq.com/keys)，把 base-url 设置为 https://api.groq.com/openai/v1，并从它提供的 [Groq 模型](https://console.groq.com/docs/models)中选择一个。

![Spring AI 与 Groq 集成](https://docs.spring.io/spring-ai/reference/_images/spring-ai-groq-integration.jpg)

> **注意**：Groq API 与 OpenAI API 并非完全兼容。请注意以下[兼容性限制](https://console.groq.com/docs/openai)。此外，目前 Groq 不支持多模态消息。

关于如何把 Groq 与 Spring AI 一起使用，请参考 [GroqWithOpenAiChatModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/chat/proxy/GroqWithOpenAiChatModelIT.java) 测试中的示例。

## 前提条件 (Prerequisites)

* **创建 API Key**：访问[这里](https://console.groq.com/keys)创建 API Key。Spring AI 项目定义了名为 `spring.ai.openai.api-key` 的配置属性，你应当把它设置为从 groq.com 获取的 `API Key` 值。

* **设置 Groq URL**：你必须把 `spring.ai.openai.base-url` 属性设置为 `https://api.groq.com/openai/v1`。

* **选择 Groq 模型**：使用 `spring.ai.openai.chat.model=<model name>` 属性从可用的 [Groq 模型](https://console.groq.com/docs/models)中选择。

你可以在 `application.properties` 文件中设置这些配置属性：

```properties
spring.ai.openai.api-key=<your-groq-api-key>
spring.ai.openai.base-url=https://api.groq.com/openai/v1
spring.ai.openai.chat.model=llama3-70b-8192
```

为了在处理 API key 等敏感信息时增强安全性，你可以使用 Spring Expression Language（SpEL）引用自定义环境变量：

```yaml
# In application.yml
spring:
  ai:
    openai:
      api-key: ${GROQ_API_KEY}
      base-url: ${GROQ_BASE_URL}
      chat:
        model: ${GROQ_MODEL}
```

```bash
# In your environment or .env file
export GROQ_API_KEY=<your-groq-api-key>
export GROQ_BASE_URL=https://api.groq.com/openai/v1
export GROQ_MODEL=llama3-70b-8192
```

你也可以在应用代码中以编程方式设置这些配置：

```java
// Retrieve configuration from secure sources or environment variables
String apiKey = System.getenv("GROQ_API_KEY");
String baseUrl = System.getenv("GROQ_BASE_URL");
String model = System.getenv("GROQ_MODEL");
```

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 的构件发布在 Maven Central 和 Spring Snapshot 仓库中。请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把这些仓库添加到你的构建系统。

为了便于依赖管理，Spring AI 提供了 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建系统。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenAI Chat Client 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 或 Gradle `build.gradle` 构建文件中：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

### 对话属性 (Chat Properties)

#### 重试属性 (Retry Properties)

前缀 `spring.ai.retry` 用作属性前缀，让你可以针对 OpenAI 对话模型配置重试机制。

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

前缀 `spring.ai.openai` 用作属性前缀，让你可以连接到 OpenAI。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.base-url` | 要连接的 URL。必须设置为 `https://api.groq.com/openai/v1` | - |
| `spring.ai.openai.api-key` | Groq API Key | - |

#### 配置属性 (Configuration Properties)

> **注意**：对话自动配置的启用与禁用现在通过前缀为 `spring.ai.model.chat` 的顶层属性配置。
>
> 要启用，设置 spring.ai.model.chat=openai（默认即为启用状态）
>
> 要禁用，设置 spring.ai.model.chat=none（或任何与 openai 不匹配的值）
>
> 这一变更是为了支持配置多个模型。

前缀 `spring.ai.openai.chat` 是用作属性前缀，让你可以配置 OpenAI 的对话模型实现。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.chat.enabled`（已移除，不再有效） | 启用 OpenAI 对话模型。 | true |
| `spring.ai.openai.chat` | 启用 OpenAI 对话模型。 | openai |
| `spring.ai.openai.chat.base-url` | 可选，覆盖 spring.ai.openai.base-url，提供对话专用的 URL。必须设置为 `https://api.groq.com/openai/v1` | - |
| `spring.ai.openai.chat.api-key` | 可选，覆盖 spring.ai.openai.api-key，提供对话专用的 api-key | - |
| `spring.ai.openai.chat.model` | [可用模型](https://console.groq.com/docs/models)名称有 `llama3-8b-8192`、`llama3-70b-8192`、`mixtral-8x7b-32768`、`gemma2-9b-it`。 | - |
| `spring.ai.openai.chat.temperature` | 采样温度，用于控制生成补全结果表面上的创造性。值越高输出越随机，值越低结果越聚焦、越确定。不建议在同一次补全请求中同时修改 temperature 和 top_p，因为这两个设置的相互作用难以预测。 | 0.8 |
| `spring.ai.openai.chat.frequency-penalty` | 介于 -2.0 和 2.0 之间的数字。正值会根据新 token 到目前为止在文本中已出现的频率对其进行惩罚，从而降低模型逐字重复同一行的可能性。 | 0.0f |
| `spring.ai.openai.chat.max-tokens` | 聊天补全中要生成的最大 token 数。输入 token 与生成 token 的总长度受模型上下文长度限制。 | - |
| `spring.ai.openai.chat.n` | 为每条输入消息生成多少个聊天补全选择。请注意，你将按所有选择所生成的 token 数量计费。将 n 保持为 1 可以将成本降到最低。 | 1 |
| `spring.ai.openai.chat.presence-penalty` | 介于 -2.0 和 2.0 之间的数字。正值会根据新 token 到目前为止是否已出现在文本中对其进行惩罚，从而增加模型谈论新话题的可能性。 | - |
| `spring.ai.openai.chat.response-format` | 一个对象，指定模型必须输出的格式。设置为 `{ "type": "json_object" }` 会启用 JSON 模式，该模式保证模型生成的消息是合法的 JSON。 | - |
| `spring.ai.openai.chat.seed` | 该特性处于 Beta 阶段。如果指定，系统将尽最大努力进行确定性采样，使得使用相同 seed 和参数重复请求应返回相同结果。 | - |
| `spring.ai.openai.chat.stop` | 最多 4 个序列，API 将在这些序列处停止生成后续 token。 | - |
| `spring.ai.openai.chat.top-p` | 一种替代 temperature 采样的方式，称为 nucleus sampling（核采样），模型只考虑具有 top_p 概率质量的 token 的结果。因此 0.1 表示只考虑构成前 10% 概率质量的 token。我们通常建议只修改这个或 temperature 中的一个，而不要同时修改两者。 | - |
| `spring.ai.openai.chat.tools` | 模型可以调用的工具列表。目前仅支持将函数作为工具。使用它可以提供一组函数，模型可以为这些函数生成 JSON 输入。 | - |
| `spring.ai.openai.chat.tool-choice` | 控制模型调用哪个（如果有）函数。none 表示模型不会调用函数，而是生成一条消息。auto 表示模型可以在生成消息或调用函数之间选择。通过 {"type: "function", "function": {"name": "my_function"}} 指定某个特定函数，会强制模型调用该函数。在没有任何函数时默认值为 none。在存在函数时默认值为 auto。 | - |
| `spring.ai.openai.chat.user` | 表示你的最终用户的唯一标识符，可帮助 OpenAI 监控和检测滥用行为。 | - |
| `spring.ai.openai.chat.stream-usage` | （仅用于流式）设置后会额外增加一个包含整个请求 token 用量统计的分块（chunk）。该分块的 `choices` 字段是空数组，而其他所有分块也会包含 usage 字段，但值为 null。 | false |
| `spring.ai.openai.chat.tool-callbacks` | 要在 ChatModel 中注册的工具回调（Tool Callbacks）。 | - |

> **提示**：所有以 `spring.ai.openai.chat` 为前缀的属性都可以在运行时通过向 `Prompt` 调用中添加请求专用的对话选项来覆盖。

## 运行时选项 (Runtime Options)

[OpenAiChatOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatOptions.java) 提供模型配置，例如要使用的模型、温度、频率惩罚等。

在启动时，可以通过 `OpenAiChatModel(api, options)` 构造函数或 `spring.ai.openai.chat.*` 属性来配置默认选项。

在运行时，你可以通过向 `Prompt` 调用中添加新的、请求专用的选项来覆盖默认选项。例如，要为某个特定请求覆盖默认的模型和温度：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Generate the names of 5 famous pirates.",
        OpenAiChatOptions.builder()
            .model("mixtral-8x7b-32768")
            .temperature(0.4)
        .build()
    ));
```

> **提示**：除了模型专用的 [OpenAiChatOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatOptions.java)，你还可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，它通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 工具调用 (Tool Calling)

当所选模型支持时，Groq 支持[工具调用](https://console.groq.com/docs/tool-use)。Spring AI 负责处理工具执行循环。

> **提示**：请查看[受支持的模型](https://console.groq.com/docs/tool-use)。

对大多数应用来说，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor`——参见[[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用]]。若需要自行驱动循环这种低层次控制，请参见[[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling|ChatModel 工具调用]]。

## 多模态 (Multimodal)

> **注意**：目前 Groq API 不支持媒体内容。

## 示例控制器 (Sample Controller)

[创建一个](https://start.spring.io/)新的 Spring Boot 项目，并把 `spring-ai-starter-model-openai` 添加到你的 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，以启用并配置 OpenAi 对话模型：

```properties
spring.ai.openai.api-key=<GROQ_API_KEY>
spring.ai.openai.base-url=https://api.groq.com/openai/v1
spring.ai.openai.chat.model=llama3-70b-8192
spring.ai.openai.chat.temperature=0.7
```

> **提示**：把 `api-key` 替换为你的 OpenAI 凭证。

这会创建一个 `OpenAiChatModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用对话模型进行文本生成。

```java
@RestController
public class ChatController {

    private final OpenAiChatModel chatModel;

    @Autowired
    public ChatController(OpenAiChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/ai/generate")
    public Map generate(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        return Map.of("generation", this.chatModel.call(message));
    }

    @GetMapping("/ai/generateStream")
	public Flux<ChatResponse> generateStream(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        Prompt prompt = new Prompt(new UserMessage(message));
        return this.chatModel.stream(prompt);
    }
}
```

## 手动配置 (Manual Configuration)

[OpenAiChatModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatModel.java) 实现了 `ChatModel` 和 `StreamingChatModel`，并使用低层 API 连接到 OpenAI 服务。

把 `spring-ai-openai` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

接下来，创建一个 `OpenAiChatModel` 并用它进行文本生成：

```java
var chatModel = OpenAiChatModel.builder()
    .options(OpenAiChatOptions.builder()
        .baseUrl("https://api.groq.com/openai/v1")
        .apiKey(System.getenv("GROQ_API_KEY"))
        .model("llama3-70b-8192")
        .temperature(0.4)
        .maxTokens(200)
        .build())
    .build();


ChatResponse response = this.chatModel.call(
    new Prompt("Generate the names of 5 famous pirates."));

// Or with streaming responses
Flux<ChatResponse> response = this.chatModel.stream(
    new Prompt("Generate the names of 5 famous pirates."));
```

`OpenAiChatOptions` 提供对话请求的配置信息。`OpenAiChatOptions.Builder` 是流畅式选项构建器。

## 相关笔记

- [[Java/Spring AI/Reference/Models/chat/030 OpenAI]]
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling]]
- [[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling]]
- [[Java/Spring AI/Reference/Models/015 Chat Models]]
