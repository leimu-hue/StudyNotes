---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/perplexity-chat.html
status: 已完成
---

# Perplexity AI 对话模型 (Perplexity AI)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/perplexity-chat.html（Spring AI 2.0.2 Reference）

[Perplexity AI](https://perplexity.ai/) 提供了一种独特的 AI 服务，将其语言模型与实时搜索能力集成在一起。它提供多种模型，并支持对话式 AI 的流式响应。

Spring AI 通过复用已有的 [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI]] 客户端来集成 Perplexity AI。要开始使用，你需要获取 [Perplexity API Key](https://docs.perplexity.ai/guides/getting-started)、配置基础 URL，并选择受支持的[模型](https://docs.perplexity.ai/guides/model-cards)之一。

![Spring AI Perplexity 集成](https://docs.spring.io/spring-ai/reference/_images/spring-ai-perplexity-integration.jpg)

> **注意**：Perplexity API 并非完全兼容 OpenAI API。Perplexity 将实时网页搜索结果与其语言模型响应结合在一起。与 OpenAI 不同，Perplexity 不提供 `toolCalls` - `function call` 机制。此外，目前 Perplexity 不支持多模态消息。

关于在 Spring AI 中使用 Perplexity 的示例，请查看 [PerplexityWithOpenAiChatModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/chat/proxy/PerplexityWithOpenAiChatModelIT.java) 测试。

## 前置条件 (Prerequisites)

- **创建 API Key**：
访问[此处](https://docs.perplexity.ai/guides/getting-started)创建 API Key。
在 Spring AI 项目中通过 `spring.ai.openai.api-key` 属性进行配置。

- **设置 Perplexity 基础 URL**：
将 `spring.ai.openai.base-url` 属性设置为 `https://api.perplexity.ai`。

- **选择一个 Perplexity 模型**：
使用 `spring.ai.openai.chat.model=<model name>` 属性指定模型。
可用选项请参阅[受支持的模型](https://docs.perplexity.ai/guides/model-cards)。

你可以在 `application.properties` 文件中设置这些配置属性：

```properties
spring.ai.openai.api-key=<your-perplexity-api-key>
spring.ai.openai.base-url=https://api.perplexity.ai
spring.ai.openai.chat.model=llama-3.1-sonar-small-128k-online
```

为了在处理 API key 等敏感信息时增强安全性，你可以使用 Spring 表达式语言（SpEL）引用自定义环境变量：

```yaml
# In application.yml
spring:
  ai:
    openai:
      api-key: ${PERPLEXITY_API_KEY}
      base-url: ${PERPLEXITY_BASE_URL}
      chat:
        model: ${PERPLEXITY_MODEL}
```

```bash
# In your environment or .env file
export PERPLEXITY_API_KEY=<your-perplexity-api-key>
export PERPLEXITY_BASE_URL=https://api.perplexity.ai
export PERPLEXITY_MODEL=llama-3.1-sonar-small-128k-online
```

你也可以在应用代码中以编程方式设置这些配置：

```java
// Retrieve configuration from secure sources or environment variables
String apiKey = System.getenv("PERPLEXITY_API_KEY");
String baseUrl = System.getenv("PERPLEXITY_BASE_URL");
String model = System.getenv("PERPLEXITY_MODEL");
```

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 构件发布在 Maven Central 与 Spring Snapshot 仓库中。
请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，将这些仓库添加到你的构建系统中。

为帮助进行依赖管理，Spring AI 提供了 BOM（物料清单），以确保整个项目使用一致的 Spring AI 版本。请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#_dependency_management)一节，将 Spring AI BOM 添加到你的构建系统中。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的构件名称发生了重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenAI Chat Client 提供 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 或 Gradle `build.gradle` 构建文件中：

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
| `spring.ai.openai.base-url` | 要连接的 URL。必须设置为 `https://api.perplexity.ai` | - |
| `spring.ai.openai.chat.api-key` | 你的 Perplexity API Key | - |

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
| `spring.ai.model.chat` | 启用 OpenAI 对话模型。 | openai |
| `spring.ai.openai.chat.model` | 受支持的 [Perplexity 模型](https://docs.perplexity.ai/guides/model-cards)之一。例如：`llama-3.1-sonar-small-128k-online`。 | - |
| `spring.ai.openai.chat.base-url` | 可选，覆盖 `spring.ai.openai.base-url` 以提供对话专用的 url。必须设置为 `https://api.perplexity.ai` | - |
| `spring.ai.openai.chat.temperature` | 响应中的随机程度，取值范围为大于等于 0 且小于 2。较高的值更随机，较低的值更确定。要求范围：`0 < x < 2`。 | 0.2 |
| `spring.ai.openai.chat.frequency-penalty` | 大于 0 的乘性惩罚。大于 1.0 的值会依据新 token 在迄今文本中已有的出现频率对其进行惩罚，从而降低模型逐字重复同一行的可能性。值为 1.0 表示不惩罚。与 `presence_penalty` 不兼容。要求范围：`x > 0`。 | 1 |
| `spring.ai.openai.chat.max-tokens` | API 返回的最大补全 token 数。`max_tokens` 中请求的 token 总数加上消息中发送的提示词 token 数，不得超过所请求模型的上下文窗口 token 上限。如果未指定，模型会持续生成 token，直到遇到停止 token 或到达上下文窗口末尾。 | - |
| `spring.ai.openai.chat.presence-penalty` | 介于 -2.0 与 2.0 之间的值。正值会依据新 token 是否已出现在迄今文本中对其进行惩罚，从而提高模型谈论新话题的可能性。与 `frequency_penalty` 不兼容。要求范围：`-2 < x < 2`。 | 0 |
| `spring.ai.openai.chat.top-p` | 核采样阈值，取值范围为大于等于 0 且小于等于 1。对于每个后续 token，模型会考虑 top_p 概率质量所对应 token 的结果。我们建议修改 top_k 或 top_p 其中之一，而不要同时修改两者。要求范围：`0 < x < 1`。 | 0.9 |
| `spring.ai.openai.chat.stream-usage` | （仅用于流式）设置后会额外增加一个包含整个请求 token 用量统计的分块。该分块的 `choices` 字段为空数组，其他所有分块也会包含 usage 字段，但值为 null。 | false |

> **提示**：所有以 `spring.ai.openai.chat` 为前缀的属性都可以在运行时通过在 `Prompt` 调用中添加请求专属的[对话选项](#运行时选项-runtime-options-chat-options)来覆盖。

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
            .model("llama-3.1-sonar-large-128k-online")
            .temperature(0.4)
        .build()
    ));
```

> **提示**：除了模型专属的 [OpenAiChatOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatOptions.java) 之外，你还可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 工具调用 (Tool Calling)

> **注意**：Perplexity 不支持显式的工具调用。取而代之的是，它把搜索结果直接集成到响应中。Spring AI 通用的工具调用架构请参见 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用]]。

## 多模态 (Multimodal)

> **注意**：目前，Perplexity API 不支持媒体内容。

## 示例控制器 (Sample Controller)

用 [Spring Initializr](https://start.spring.io/) 创建一个新的 Spring Boot 项目，并将 `spring-ai-starter-model-openai` 添加到你的 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加 `application.properties` 文件，以启用并配置 OpenAi 对话模型：

```properties
spring.ai.openai.api-key=<PERPLEXITY_API_KEY>
spring.ai.openai.base-url=https://api.perplexity.ai
spring.ai.openai.chat.model=llama-3.1-sonar-small-128k-online
spring.ai.openai.chat.temperature=0.7

# The Perplexity API doesn't support embeddings, so we need to disable it.
spring.ai.model.embedding=none
```

> **提示**：将 `api-key` 替换为你的 Perplexity Api key。

这会创建一个可以注入到你的类中的 `OpenAiChatModel` 实现。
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

## 受支持的模型 (Supported Models)

Perplexity 支持多种针对搜索增强对话式 AI 优化的模型。详情请参阅[受支持的模型](https://docs.perplexity.ai/guides/model-cards)。

## 参考资料 (References)

- [文档首页](https://docs.perplexity.ai/home)
- [API 参考](https://docs.perplexity.ai/api-reference/chat-completions)
- [快速开始](https://docs.perplexity.ai/guides/getting-started)
- [速率限制](https://docs.perplexity.ai/guides/rate-limits)

## 相关笔记

- [[Java/Spring AI/Reference/Models/chat/030 OpenAI]]
- [[Java/Spring AI/Reference/Models/015 Chat Models]]
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling]]
