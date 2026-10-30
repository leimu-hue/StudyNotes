---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/dmr-chat.html
status: 已完成
---

# Docker Model Runner 对话模型 (Docker Model Runner Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/dmr-chat.html（Spring AI 2.0.2 Reference）

[Docker Model Runner](https://docs.docker.com/desktop/features/model-runner/) 是一个 AI 推理引擎，提供来自[多个提供商](https://hub.docker.com/u/ai)的多种模型。

Spring AI 通过复用现有的、以 [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI]] 为后端的 `ChatClient` 来集成 Docker Model Runner。为此，只需把 base URL 设置为 `http://localhost:12434/engines/v1`，并选择一个它提供的 [LLM 模型](https://hub.docker.com/u/ai)。

关于如何在 Spring AI 中使用 Docker Model Runner，请参考 [DockerModelRunnerWithOpenAiChatModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/chat/proxy/DockerModelRunnerWithOpenAiChatModelIT.java) 测试中的示例。

## 前提条件 (Prerequisite)

* 下载 Docker Desktop for Mac 4.40.0。

选择以下选项之一来启用 Model Runner：

选项 1：

* 启用 Model Runner：`docker desktop enable model-runner --tcp 12434`。
* 将 base-url 设置为 `http://localhost:12434/engines/v1`

选项 2：

* 启用 Model Runner：`docker desktop enable model-runner`。
* 使用 Testcontainers，并按如下方式设置 base-url：

```java
@Container
private static final DockerModelRunnerContainer DMR = new DockerModelRunnerContainer("alpine/socat:1.7.4.3-r0");

@Bean
public OpenAiChatModel chatModel() {
	var baseUrl = DMR.getOpenAIEndpoint();
	return OpenAiChatModel.builder()
		.options(OpenAiChatOptions.builder().baseUrl(baseUrl).apiKey("test").build())
		.build();
}
```

你可以阅读 [Run LLMs Locally with Docker](https://www.docker.com/blog/run-llms-locally/) 博文来进一步了解 Docker Model Runner。

## 自动配置 (Auto-configuration)

> **注意**：自 1.0.0.M7 版本起，Spring AI starter 模块的 artifact ID 已重命名。依赖名称现在应遵循针对模型、向量存储和 MCP 启动器的更新命名模式。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenAI Chat Client 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

或者把下面的内容添加到 Gradle 的 `build.gradle` 构建文件中。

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
| `spring.ai.openai.base-url` | 要连接的 URL。必须设置为 `http://localhost:12434/engines/v1` | - |
| `spring.ai.openai.api-key` | 任意字符串 | - |

#### 配置属性 (Configuration Properties)

> **注意**：启用和禁用对话自动配置现在通过前缀为 `spring.ai.model.chat` 的顶层属性完成。
>
> 要启用，设置 `spring.ai.model.chat=openai`（默认即为启用状态）
>
> 要禁用，设置 `spring.ai.model.chat=none`（或任何与 openai 不匹配的值）
>
> 这一变更是为了支持在应用中配置多个模型。

前缀 `spring.ai.openai.chat` 是用作属性前缀，让你可以配置 OpenAI 的对话模型实现。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.chat.enabled`（已移除，不再有效） | 启用 OpenAI 对话模型。 | true |
| `spring.ai.model.chat` | 启用 OpenAI 对话模型。 | openai |
| `spring.ai.openai.chat.base-url` | 可选，覆盖 `spring.ai.openai.base-url`，提供对话专用的 URL。必须设置为 `http://localhost:12434/engines/v1` | - |
| `spring.ai.openai.chat.api-key` | 可选，覆盖 spring.ai.openai.api-key，提供对话专用的 api-key | - |
| `spring.ai.openai.chat.model` | 要使用的 [LLM 模型](https://hub.docker.com/u/ai) | - |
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

> **提示**：所有以 `spring.ai.openai.chat` 为前缀的属性都可以在运行时通过向 `Prompt` 调用中添加请求专用的对话选项（Chat Options）来覆盖。

## 运行时选项 (Runtime Options)

[OpenAiChatOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatOptions.java) 提供模型配置，例如要使用的模型、温度、频率惩罚等。

在启动时，可以通过 `OpenAiChatModel(api, options)` 构造函数或 `spring.ai.openai.chat.*` 属性来配置默认选项。

在运行时，你可以通过向 `Prompt` 调用中添加新的、请求专用的选项来覆盖默认选项。例如，要为某个特定请求覆盖默认的模型和温度：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Generate the names of 5 famous pirates.",
        OpenAiChatOptions.builder()
            .model("ai/gemma3:4B-F16")
        .build()
    ));
```

> **提示**：除了模型专用的 [OpenAiChatOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatOptions.java)，你还可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，它通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 工具调用 (Tool Calling)

当所选模型支持工具调用时，Docker Model Runner 支持工具调用。Spring AI 负责处理工具执行循环。

对大多数应用来说，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor`——参见[[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用]]。若需要自行驱动循环这种低层次控制，请参见[[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling|ChatModel 工具调用]]。

## 示例控制器 (Sample Controller)

[创建一个](https://start.spring.io/)新的 Spring Boot 项目，并把 `spring-ai-starter-model-openai` 添加到你的 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，以启用并配置 OpenAi 对话模型：

```properties
spring.ai.openai.api-key=test
spring.ai.openai.base-url=http://localhost:12434/engines/v1
spring.ai.openai.chat.model=ai/gemma3:4B-F16

# Docker Model Runner doesn't support embeddings, so we need to disable them.
spring.ai.model.embedding=none
```

下面是一个简单的 `@Controller` 类的示例，它使用对话模型进行文本生成。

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

## 相关笔记

- [[Java/Spring AI/Reference/Models/chat/030 OpenAI]]
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling]]
- [[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling]]
- [[Java/Spring AI/Reference/Models/015 Chat Models]]
