---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/nvidia-chat.html
status: 已完成
---

# NVIDIA 对话模型 (NVIDIA Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/nvidia-chat.html（Spring AI 2.0.2 Reference）

[NVIDIA LLM API](https://docs.api.nvidia.com/nim/reference/llm-apis) 是一个代理式 AI 推理引擎，提供来自[各类提供商](https://docs.api.nvidia.com/nim/reference/llm-apis#models)的丰富模型。

Spring AI 通过复用已有的 [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI]] 客户端来集成 NVIDIA LLM API。
为此，你需要将 base-url 设置为 `https://integrate.api.nvidia.com`，从提供的 [LLM 模型](https://docs.api.nvidia.com/nim/reference/llm-apis#model)中选择一个，并为其获取 `api-key`。

![Spring AI NVIDIA LLM API](https://docs.spring.io/spring-ai/reference/_images/spring-ai-nvidia-llm-api-1.jpg)

> **注意**：NVIDIA LLM API 要求显式设置 `max-tokens` 参数，否则会抛出服务器错误。

请查看 [NvidiaWithOpenAiChatModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/chat/proxy/NvidiaWithOpenAiChatModelIT.java) 测试，了解在 Spring AI 中使用 NVIDIA LLM API 的示例。

## 前置条件 (Prerequisite)

- 创建一个拥有足够额度的 [NVIDIA](https://build.nvidia.com/explore/discover) 账号。
- 选择一个要使用的 LLM 模型。例如下图中展示的 `meta/llama-3.1-70b-instruct`。
- 在所选模型的页面上，你可以获取用于访问该模型的 `api-key`。

![Spring AI NVIDIA 注册](https://docs.spring.io/spring-ai/reference/_images/spring-ai-nvidia-registration.jpg)

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的构件名称发生了重大变化。更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenAI Chat Client 提供 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

或者添加到 Gradle `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#_dependency_management)一节，将 Spring AI BOM 添加到你的构建文件中。

### 对话属性 (Chat Properties)

#### 重试属性 (Retry Properties)

前缀 `spring.ai.retry` 用作属性前缀，让你可以配置 OpenAI 对话模型的重试机制。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.retry.max-attempts` | 最大重试次数。 | 10 |
| `spring.ai.retry.backoff.initial-interval` | 指数退避策略的初始休眠时长。 | 2 秒 |
| `spring.ai.retry.backoff.multiplier` | 退避间隔的乘数。 | 5 |
| `spring.ai.retry.backoff.max-interval` | 最大退避时长。 | 3 分钟 |
| `spring.ai.retry.on-client-errors` | 如果为 false，则抛出 `NonTransientAiException`，并且对 `4xx` 客户端错误码不尝试重试 | false |
| `spring.ai.retry.exclude-on-http-codes` | 不应触发重试的 HTTP 状态码列表（例如用于抛出 `NonTransientAiException`）。 | empty |
| `spring.ai.retry.on-http-codes` | 应触发重试的 HTTP 状态码列表（例如用于抛出 `TransientAiException`）。 | empty |

#### 连接属性 (Connection Properties)

前缀 `spring.ai.openai` 用作属性前缀，让你可以连接到 OpenAI。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.base-url` | 要连接的 URL。必须设置为 `https://integrate.api.nvidia.com` | - |
| `spring.ai.openai.api-key` | NVIDIA API Key | - |

#### 配置属性 (Configuration Properties)

> **注意**：对话自动配置的启用与禁用现在通过前缀为 `spring.ai.model.chat` 的顶层属性来配置。
>
> 要启用，设置 `spring.ai.model.chat=openai`（默认即为启用）。
>
> 要禁用，设置 `spring.ai.model.chat=none`（或任何不与 openai 匹配的值）。
>
> 此变更是为了支持多模型配置。

前缀 `spring.ai.openai.chat` 是属性前缀，让你可以配置 OpenAI 的对话模型实现。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.chat.enabled`（已移除，不再有效） | 启用 OpenAI 对话模型。 | true |
| `spring.ai.model.chat` | 启用 OpenAI 对话模型。 | openai |
| `spring.ai.openai.chat.base-url` | 可选，覆盖 `spring.ai.openai.base-url` 以提供对话专用的 url。必须设置为 `https://integrate.api.nvidia.com` | - |
| `spring.ai.openai.chat.api-key` | 可选，覆盖 `spring.ai.openai.api-key` 以提供对话专用的 api-key | - |
| `spring.ai.openai.chat.model` | 要使用的 [NVIDIA LLM 模型](https://docs.api.nvidia.com/nim/reference/llm-apis#models) | - |
| `spring.ai.openai.chat.temperature` | 采样温度，用于控制生成补全内容在表面上的创造性。较高的值会让输出更随机，较低的值会让结果更聚焦、更确定。不建议对同一个补全请求同时修改 temperature 和 top_p，因为这两个设置的相互影响难以预测。 | 0.8 |
| `spring.ai.openai.chat.frequency-penalty` | 介于 -2.0 与 2.0 之间的数字。正值会依据新 token 在迄今文本中已有的出现频率对其进行惩罚，从而降低模型逐字重复同一行的可能性。 | 0.0f |
| `spring.ai.openai.chat.max-tokens` | 对话补全中要生成的最大 token 数。输入 token 与生成 token 的总长度受模型上下文长度限制。 | **注意**：NVIDIA LLM API 要求显式设置 `max-tokens` 参数，否则会抛出服务器错误。 |
| `spring.ai.openai.chat.n` | 针对每条输入消息生成多少个对话补全候选。请注意，将按所有候选中生成的 token 数量计费。将 n 保持为 1 可将成本降到最低。 | 1 |
| `spring.ai.openai.chat.presence-penalty` | 介于 -2.0 与 2.0 之间的数字。正值会依据新 token 是否已出现在迄今文本中对其进行惩罚，从而提高模型谈论新话题的可能性。 | - |
| `spring.ai.openai.chat.response-format` | 一个对象，指定模型必须输出的格式。设置为 `{ "type": "json_object" }` 可启用 JSON 模式，该模式保证模型生成的消息是合法的 JSON。 | - |
| `spring.ai.openai.chat.seed` | 此功能处于 Beta 阶段。如果指定，系统将尽力进行确定性采样，使得使用相同 seed 和参数的重复请求应返回相同结果。 | - |
| `spring.ai.openai.chat.stop` | 最多 4 个序列，API 将在这些序列处停止生成后续 token。 | - |
| `spring.ai.openai.chat.top-p` | 一种替代基于温度采样的方法，称为核采样（nucleus sampling），模型会考虑 top_p 概率质量所对应 token 的结果。因此 0.1 意味着只考虑构成前 10% 概率质量的 token。我们通常建议修改此项或 temperature，但不要同时修改两者。 | - |
| `spring.ai.openai.chat.tools` | 模型可以调用的工具列表。目前仅支持将函数作为工具。使用此项可提供模型可能为其生成 JSON 输入的函数列表。 | - |
| `spring.ai.openai.chat.tool-choice` | 控制模型调用哪个（如果有）函数。`none` 表示模型不会调用函数，而是生成消息。`auto` 表示模型可以在生成消息与调用函数之间自行选择。通过 `{"type: "function", "function": {"name": "my_function"}}` 指定某个特定函数会强制模型调用该函数。当没有函数时，`none` 是默认值；当存在函数时，`auto` 是默认值。 | - |
| `spring.ai.openai.chat.user` | 代表你的最终用户的唯一标识符，可帮助 OpenAI 监控并检测滥用行为。 | - |
| `spring.ai.openai.chat.stream-usage` | （仅用于流式）设置后会额外增加一个包含整个请求 token 用量统计的分块。该分块的 `choices` 字段为空数组，其他所有分块也会包含 usage 字段，但值为 null。 | false |
| `spring.ai.openai.chat.tool-callbacks` | 要向 ChatModel 注册的工具回调。 | - |

> **提示**：所有以 `spring.ai.openai.chat` 为前缀的属性都可以在运行时通过在 `Prompt` 调用中添加请求专属的[对话选项](#对话选项)来覆盖。

## 运行时选项 (Runtime Options)

[OpenAiChatOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatOptions.java) 提供模型配置，例如要使用的模型、温度、频率惩罚等。

在启动时，可以通过 `OpenAiChatModel(api, options)` 构造函数或 `spring.ai.openai.chat.*` 属性配置默认选项。

在运行时，你可以通过向 `Prompt` 调用添加新的、请求专属的选项来覆盖默认选项。
例如，为某个特定请求覆盖默认模型和温度：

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

> **提示**：除了模型专属的 [OpenAiChatOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatOptions.java) 之外，你还可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 工具调用 (Tool Calling)

当所选模型支持工具调用时，NVIDIA LLM API 支持工具调用。Spring AI 负责工具执行循环。

对大多数应用而言，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor` —— 参见 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用]]。若需要自行驱动循环的底层控制方式，请参见 [[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling|ChatModel 工具调用]]。

## 示例控制器 (Sample Controller)

用 [Spring Initializr](https://start.spring.io/) 创建一个新的 Spring Boot 项目，并将 `spring-ai-starter-model-openai` 添加到你的 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加 `application.properties` 文件，以启用并配置 OpenAi 对话模型：

```properties
spring.ai.openai.api-key=${NVIDIA_API_KEY}
spring.ai.openai.base-url=https://integrate.api.nvidia.com
spring.ai.openai.chat.model=meta/llama-3.1-70b-instruct

# The NVIDIA LLM API doesn't support embeddings, so we need to disable it.
spring.ai.model.embedding=none

# The NVIDIA LLM API requires this parameter to be set explicitly or server internal error will be thrown.
spring.ai.openai.chat.max-tokens=2048
```

> **提示**：将 `api-key` 替换为你的 NVIDIA 凭证。

> **注意**：NVIDIA LLM API 要求显式设置 `max-token` 参数，否则会抛出服务器错误。

下面是一个简单的 `@Controller` 类示例，它使用对话模型进行文本生成。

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
- [[Java/Spring AI/Reference/Models/015 Chat Models]]
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling]]
- [[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling]]
