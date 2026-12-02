---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html
status: 已完成
---

# OpenAI 对话模型 (OpenAI Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **`OpenAiChatModel` 基于消息部件构建消息**：`reasoning_content`（或 `reasoning`）→ `ReasoningPart`，content → `TextPart`，函数工具调用 → `ToolCallPart`，音频输出 → `MediaPart`；工具调用上的额外字段（如 `extra_content` 中的 Gemini thought 签名）存入 `ToolCallPart` 的 `OpaquePayload`；用户消息部件按原顺序发送（文本与媒体可交错）。
> - 只含工具调用的 choice 不再持有空 `TextPart`；服务端在工具调用增量前后流式发送的文本不再被截断。
> - 无负载的推理部件以 `reasoning_content` 回放；服务端拒绝该字段时可把 `replayReasoningContent` 设为 `false`。元数据键 `reasoningContent`、`openai.tool_calls.additional_properties` 已弃用，改读部件。
> - **API 未定义的 finish reason 被保留**：如 `eos` 不再被报告为 `null`。
> - **新增 `OpenAiConnectionDetails`**：base URL 与 API 密钥改经 Spring Boot `ConnectionDetails` 解析（默认由 `spring.ai.openai.base-url`/`api-key` 属性支撑，自定义 Bean 可取而代之），便于指向容器中的 OpenAI 兼容服务端。
> - **新增能力**：`OpenAiResponsesChatModel` 支持 OpenAI Responses API（与 `OpenAiChatModel` 的 Chat Completions API 并列），见 [[131 OpenAI Responses API|OpenAI Responses API]]。

Spring AI 支持 OpenAI 的各种 AI 语言模型。OpenAI 是 ChatGPT 背后的公司，它创造了业界领先的文本生成模型与向量嵌入模型，从而点燃了人们对 AI 驱动文本生成的兴趣。

> **注意**：从 `2.0.0-M5` 版本开始，Spring AI 在所有 OpenAI 模型底层使用官方 `openai-java` SDK。这一过渡预期是无缝的，对现有使用 OpenAI API 属性与 builder 的用户不存在破坏性变更。如果你发现问题，请在 [Spring AI GitHub Issues](https://github.com/spring-projects/spring-ai/issues) 上向我们报告。

## 前置条件 (Prerequisites)

你需要先在 OpenAI 创建一个 API 以访问 ChatGPT 模型。

在 [OpenAI 注册页](https://platform.openai.com/signup)创建账号，并在 [API Keys 页面](https://platform.openai.com/account/api-keys)生成 token。

Spring AI 项目定义了一个名为 `spring.ai.openai.api-key` 的配置属性，你应将其设置为从 openai.com 获取的 `API Key` 值。

你可以在 `application.properties` 文件中设置该配置属性：

```properties
spring.ai.openai.api-key=<your-openai-api-key>
```

为了在处理 API key 等敏感信息时增强安全性，你可以使用 Spring 表达式语言（SpEL）引用自定义环境变量：

```yaml
# In application.yml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
```

```bash
# In your environment or .env file
export OPENAI_API_KEY=<your-openai-api-key>
```

你也可以在应用代码中以编程方式设置该配置：

```java
// Retrieve API key from a secure source or environment variable
String apiKey = System.getenv("OPENAI_API_KEY");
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
| `spring.ai.openai.base-url` | 要连接的 URL | https://api.openai.com |
| `spring.ai.openai.api-key` | API Key | - |
| `spring.ai.openai.organization-id` | 可选，你可以指定 API 请求使用哪个组织。 | - |
| `spring.ai.openai.project-id` | 可选，你可以指定 API 请求使用哪个项目。 | - |
| `spring.ai.openai.timeout` | OpenAI 客户端的请求超时时间。 | 60 秒 |
| `spring.ai.openai.max-retries` | OpenAI 客户端的最大重试次数。 | 3 |
| `spring.ai.openai.proxy` | OpenAI 客户端的代理设置。 | - |
| `spring.ai.openai.custom-headers` | 要添加到 OpenAI 客户端请求的自定义 HTTP 头。 | empty |
| `spring.ai.openai.connection-pool-metrics-enabled` | 是否为底层 OkHttp 客户端启用连接池指标。 | false |

> **提示**：对于属于多个组织（或通过旧版用户 API key 访问其项目）的用户，你可以选择指定 API 请求使用哪个组织与项目。这些 API 请求的使用量将计入指定的组织与项目。

#### User-Agent 请求头 (User-Agent Header)

Spring AI 会自动在所有发往 OpenAI 的请求中发送 `User-Agent: spring-ai` 请求头。
这有助于 OpenAI 识别来自 Spring AI 的请求，用于分析与支持目的。
该请求头会自动发送，Spring AI 用户无需任何配置。

如果你是正在构建 OpenAI 兼容服务的 API 提供商，可以在服务端读取传入请求的 `User-Agent` HTTP 请求头，以便统计 Spring AI 的使用情况。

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
| `spring.ai.openai.chat.base-url` | 可选，覆盖 `spring.ai.openai.base-url` 属性以提供对话专用的 URL。 | - |
| `spring.ai.openai.chat.api-key` | 可选，覆盖 `spring.ai.openai.api-key` 以提供对话专用的 API Key。 | - |
| `spring.ai.openai.chat.organization-id` | 可选，你可以指定 API 请求使用哪个组织。 | - |
| `spring.ai.openai.chat.project-id` | 可选，你可以指定 API 请求使用哪个项目。 | - |
| `spring.ai.openai.chat.model` | 要使用的 OpenAI 对话模型名称。可以在诸如 `gpt-5-mini`、`gpt-4o`、`gpt-4o-mini`、`gpt-4-turbo`、`gpt-3.5-turbo` 等模型之间选择。更多信息请参阅[模型](https://platform.openai.com/docs/models)页面。 | `gpt-5-mini` |
| `spring.ai.openai.chat.temperature` | 采样温度，用于控制生成补全内容在表面上的创造性。较高的值会让输出更随机，较低的值会让结果更聚焦、更确定。不建议对同一个补全请求同时修改 `temperature` 和 `top_p`，因为这两个设置的相互影响难以预测。 | 0.8 |
| `spring.ai.openai.chat.frequency-penalty` | 介于 -2.0 与 2.0 之间的数字。正值会依据新 token 在迄今文本中已有的出现频率对其进行惩罚，从而降低模型逐字重复同一行的可能性。 | 0.0f |
| `spring.ai.openai.chat.logit-bias` | 修改指定 token 出现在补全内容中的可能性。 | - |
| `spring.ai.openai.chat.max-tokens` | 对话补全中要生成的最大 token 数。输入 token 与生成 token 的总长度受模型上下文长度限制。**用于非推理模型**（例如 gpt-4o、gpt-3.5-turbo）。**不能与推理模型一起使用**（例如 o1、o3、o4-mini 系列）。**与 `maxCompletionTokens` 互斥** —— 同时设置两者会导致 API 错误。 | - |
| `spring.ai.openai.chat.max-completion-tokens` | 一次补全可生成的 token 数上限，包含可见输出 token 与推理 token。**推理模型必需**（例如 o1、o3、o4-mini 系列）。**不能与非推理模型一起使用**（例如 gpt-4o、gpt-3.5-turbo）。**与 `maxTokens` 互斥** —— 同时设置两者会导致 API 错误。 | - |
| `spring.ai.openai.chat.n` | 针对每条输入消息生成多少个对话补全候选。请注意，将按所有候选中生成的 token 数量计费。将 `n` 保持为 1 可将成本降到最低。 | 1 |
| `spring.ai.openai.chat.store` | 是否存储该对话补全请求的输出，以便在我们的模型中使用 | false |
| `spring.ai.openai.chat.metadata` | 开发者定义的标签与值，用于在对话补全仪表盘中过滤补全结果 | empty map |
| `spring.ai.openai.chat.output-modalities` | 你希望模型为本次请求生成的输出类型。大多数模型能够生成文本，这也是默认值。`gpt-audio` 模型还可以用于生成音频。要请求该模型同时生成文本与音频响应，可以使用：`text`、`audio`。流式不支持。 | - |
| `spring.ai.openai.chat.output-audio` | 音频生成的音频参数。当通过 `output-modalities` 请求 `audio` 输出时必需。需要 `gpt-audio` 模型，且流式补全不支持。 | - |
| `spring.ai.openai.chat.presence-penalty` | 介于 -2.0 与 2.0 之间的数字。正值会依据新 token 是否已出现在迄今文本中对其进行惩罚，从而提高模型谈论新话题的可能性。 | - |
| `spring.ai.openai.chat.response-format.type` | 兼容 `GPT-4o`、`GPT-4o mini`、`GPT-4 Turbo` 以及所有比 `gpt-3.5-turbo-1106` 更新的 `GPT-3.5 Turbo` 模型。`JSON_OBJECT` 类型启用 JSON 模式，该模式保证模型生成的消息是合法的 JSON。`JSON_SCHEMA` 类型启用[结构化输出](https://platform.openai.com/docs/guides/structured-outputs)，保证模型会匹配你提供的 JSON schema。`JSON_SCHEMA` 类型还要求设置 `responseFormat.schema` 属性。 | - |
| `spring.ai.openai.chat.response-format.name` | 响应格式的 schema 名称。仅适用于 `responseFormat.type=JSON_SCHEMA` | custom_schema |
| `spring.ai.openai.chat.response-format.schema` | 响应格式的 JSON schema。仅适用于 `responseFormat.type=JSON_SCHEMA` | - |
| `spring.ai.openai.chat.response-format.strict` | 响应格式对 JSON schema 的遵循严格程度。仅适用于 `responseFormat.type=JSON_SCHEMA` | - |
| `spring.ai.openai.chat.seed` | 此功能处于 Beta 阶段。如果指定，系统将尽力进行确定性采样，使得使用相同 seed 和参数的重复请求应返回相同结果。 | - |
| `spring.ai.openai.chat.stop` | 最多 4 个序列，API 将在这些序列处停止生成后续 token。 | - |
| `spring.ai.openai.chat.top-p` | 一种替代基于温度采样的方法，称为核采样（nucleus sampling），模型会考虑 `top_p` 概率质量所对应 token 的结果。因此 0.1 意味着只考虑构成前 10% 概率质量的 token。我们通常建议修改此项或 `temperature`，但不要同时修改两者。 | - |
| `spring.ai.openai.chat.tools` | 模型可以调用的工具列表。目前仅支持将函数作为工具。使用此项可提供模型可能为其生成 JSON 输入的函数列表。 | - |
| `spring.ai.openai.chat.tool-choice` | 控制模型调用哪个（如果有）函数。`none` 表示模型不会调用函数，而是生成消息。`auto` 表示模型可以在生成消息与调用函数之间自行选择。通过 `{"type: "function", "function": {"name": "my_function"}}` 指定某个特定函数会强制模型调用该函数。当没有函数时，`none` 是默认值；当存在函数时，`auto` 是默认值。 | - |
| `spring.ai.openai.chat.user` | 代表你的最终用户的唯一标识符，可帮助 OpenAI 监控并检测滥用行为。 | - |
| `spring.ai.openai.chat.stream-usage` | （仅用于流式）设置后会额外增加一个包含整个请求 token 用量统计的分块。该分块的 `choices` 字段为空数组，其他所有分块也会包含 usage 字段，但值为 null。 | false |
| `spring.ai.openai.chat.parallel-tool-calls` | 在工具使用期间是否启用[并行函数调用](https://platform.openai.com/docs/guides/function-calling/parallel-function-calling)。 | true |
| `spring.ai.openai.chat.reasoning-effort` | 控制支持该参数的模型的推理投入程度。该值会被转发给 OpenAI Chat Completions API；请只使用所选模型支持的值。对于启用推理时不支持函数工具的模型，请将其设为 `none`，或改用兼容的 API/模型组合。 | - |
| `spring.ai.openai.chat.prompt-cache-key` | OpenAI 用于优化相似请求缓存命中率的缓存键。可改善延迟并降低成本。在缓存用途上取代已废弃的 `user` 字段。[了解更多](https://platform.openai.com/docs/guides/prompt-caching)。 | - |
| `spring.ai.openai.chat.safety-identifier` | 一个稳定的标识符，帮助 OpenAI 检测违反使用政策的用户。应为哈希后的值（例如哈希后的用户名或邮箱）。在安全追踪用途上取代已废弃的 `user` 字段。[了解更多](https://platform.openai.com/docs/guides/safety-best-practices#safety-identifiers)。 | - |
| `spring.ai.openai.chat.http-headers` | 要添加到对话补全请求的可选 HTTP 头。要覆盖 `api-key`，你需要使用 `Authorization` 头键，并且必须在键值前加上 `Bearer` 前缀。 | - |
| `spring.ai.openai.chat.tool-callbacks` | 要向 ChatModel 注册的工具回调。 | - |
| `spring.ai.openai.chat.service-tier` | 指定用于服务该请求的[处理类型](https://platform.openai.com/docs/api-reference/responses/create#responses_create-service_tier)。 | - |
| `spring.ai.openai.chat.extra-body` | 要包含在请求中的额外参数。接受任意键值对，它们会被扁平化到 JSON 请求的顶层。面向支持标准 OpenAI API 之外参数的 OpenAI 兼容服务端（vLLM、Ollama 等）。官方 OpenAI API 会以 400 错误拒绝未知参数。详情参见 [OpenAI 兼容服务端](#使用额外参数对接-openai-兼容服务端-using-extra-parameters-with-openai-compatible-servers)。 | - |
| `spring.ai.openai.chat.replay-reasoning-content` | 是否将上一条 assistant 消息的推理内容作为下一次请求的 `reasoning_content` 属性回传。DeepSeek 思考模式等 OpenAI 兼容推理端点需要该属性、并会拒绝不含它的请求，而 Groq 等其他端点则会拒绝该属性本身。对后者请设为 `false`。默认在内容存在时回传。 | - |

> **注意**：当使用暴露 OpenAI 兼容 API 的本地 Docker Model Runner 时，如果服务端要求，你可能需要在 base URL 后追加 `/v1`。例如：使用 `spring.ai.openai.chat.base-url=http://localhost:12434/engines/v1` 而不是 `http://localhost:12434/engines`。

> **注意**：使用 `gpt-5`、`gpt-5-mini`、`gpt-5-nano` 等 GPT-5 模型时，不支持 `temperature` 参数。这些模型针对推理进行了优化，不使用温度。指定温度值会导致错误。相比之下，`gpt-5-chat` 这类对话模型确实支持 `temperature` 参数。

> **注意**：你可以为 `ChatModel` 与 `EmbeddingModel` 实现覆盖公共的 `spring.ai.openai.base-url` 与 `spring.ai.openai.api-key`。如果设置了 `spring.ai.openai.chat.base-url` 与 `spring.ai.openai.chat.api-key` 属性，它们将优先于公共属性。当你希望为不同模型和不同模型端点使用不同的 OpenAI 账号时，这很有用。

> **提示**：所有以 `spring.ai.openai.chat` 为前缀的属性都可以在运行时通过在 `Prompt` 调用中添加请求专属的[对话选项](#运行时选项-runtime-options-chat-options)来覆盖。

### Token 上限参数：模型专属用法 (Token Limit Parameters: Model-Specific Usage)

OpenAI 提供两个互斥的参数来控制 token 生成上限：

| 参数 | 使用场景 | 兼容模型 |
| --- | --- | --- |
| `maxTokens` | 非推理模型 | gpt-4o、gpt-4o-mini、gpt-4-turbo、gpt-3.5-turbo |
| `maxCompletionTokens` | 推理模型 | o1、o1-mini、o1-preview、o3、o4-mini 系列 |

> **重要**：这两个参数是**互斥的**。同时设置两者会导致 OpenAI 返回 API 错误。

#### 用法示例 (Usage Examples)

**用于非推理模型（gpt-4o、gpt-3.5-turbo）：**

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Explain quantum computing in simple terms.",
        OpenAiChatOptions.builder()
            .model("gpt-4o")
            .maxTokens(150)  // Use maxTokens for non-reasoning models
        .build()
    ));
```

**用于推理模型（o1、o3 系列）：**

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Solve this complex math problem step by step: ...",
        OpenAiChatOptions.builder()
            .model("o1-preview")
            .maxCompletionTokens(1000)  // Use maxCompletionTokens for reasoning models
        .build()
    ));
```

**Builder 模式校验：**
OpenAI ChatOptions builder 会自动以「最后设置者生效」的方式强制执行互斥性：

```java
// This will automatically clear maxTokens and use maxCompletionTokens
OpenAiChatOptions options = OpenAiChatOptions.builder()
    .maxTokens(100)           // Set first
    .maxCompletionTokens(200) // This clears maxTokens and logs a warning
    .build();

// Result: maxTokens = null, maxCompletionTokens = 200
```

## 运行时选项 (Runtime Options)

[OpenAiChatOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatOptions.java) 类提供模型配置，例如要使用的模型、温度、频率惩罚等。

在启动时，可以通过 `OpenAiChatModel(api, options)` 构造函数或 `spring.ai.openai.chat.*` 属性配置默认选项。

在运行时，你可以通过向 `Prompt` 调用添加新的、请求专属的选项来覆盖默认选项。
例如，为某个特定请求覆盖默认模型和温度：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Generate the names of 5 famous pirates.",
        OpenAiChatOptions.builder()
            .model("gpt-4o")
            .temperature(0.4)
        .build()
    ));
```

> **提示**：除了模型专属的 [OpenAiChatOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatOptions.java) 之外，你还可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 速率限制元数据 (Rate Limit Metadata)

OpenAI 会在[速率限制响应头](https://developers.openai.com/api/docs/guides/rate-limits/#rate-limits-in-headers)中报告你当前的请求与 token 预算。
Spring AI 通过标准的 `ChatResponseMetadata#getRateLimit()` 访问器暴露它们，该方法返回一个由这些响应头填充的 `OpenAiRateLimit`。

```java
ChatResponse response = chatModel.call(prompt);

RateLimit rateLimit = response.getMetadata().getRateLimit();
rateLimit.getRequestsLimit();      // overall request ceiling
rateLimit.getRequestsRemaining();  // requests left in the current window
rateLimit.getRequestsReset();      // time until the request window resets

rateLimit.getTokensLimit();        // overall token ceiling
rateLimit.getTokensRemaining();    // tokens left in the current window
rateLimit.getTokensReset();        // time until the token window resets
```

如果响应不携带任何速率限制响应头，`getRateLimit()` 会返回一个 `EmptyRateLimit` 实例。

> **注意**：速率限制元数据仅在 `call(Prompt)` 上被填充。在 `stream(Prompt)` 上读取它需要 SDK 的阻塞式流式响应，而这会在整个流期间占用一个工作线程，因此 `stream(Prompt)` 报告的是 `EmptyRateLimit`。

## 工具调用 (Tool Calling)

`OpenAiChatModel` 支持工具调用。模型可以请求执行工具，但自身并不运行工具 —— 由 Spring AI 负责执行。

对大多数应用而言，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor` —— 参见 [[065 Tool Calling|工具调用]]。若需要自行驱动循环的底层控制方式，请参见 [[068 ChatModel Tool Calling|ChatModel 工具调用]]。

## 多模态 (Multimodal)

多模态（Multimodality）指模型同时理解并处理来自多种来源（包括文本、图像、音频及其他数据格式）信息的能力。
OpenAI 支持文本、视觉与音频输入模态。

### 视觉 (Vision)

提供视觉多模态支持的 OpenAI 模型包括 `gpt-4`、`gpt-4o` 和 `gpt-4o-mini`。
更多信息请参阅[视觉](https://platform.openai.com/docs/guides/vision)指南。

OpenAI 的 [User Message API](https://platform.openai.com/docs/api-reference/chat/create#chat-create-messages) 可以在消息中附带一组 base64 编码的图像或图像 url。
Spring AI 的 [Message](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/messages/Message.java) 接口通过引入 [Media](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-commons/src/main/java/org/springframework/ai/content/Media.java) 类型来支持多模态 AI 模型。
该类型封装了消息中媒体附件的数据与细节，使用 Spring 的 `org.springframework.util.MimeType` 以及用于原始媒体数据的 `org.springframework.core.io.Resource`。

下面是一段摘自 [OpenAiChatModelIT.java](https://github.com/spring-projects/spring-ai/blob/c9a3e66f90187ce7eae7eb78c462ec622685de6c/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/chat/OpenAiChatModelIT.java#L293) 的代码示例，展示使用 `gpt-4o` 模型将用户文本与图像融合。

```java
var imageResource = new ClassPathResource("/multimodal.test.png");

var userMessage = new UserMessage("Explain what do you see on this picture?",
        new Media(MimeTypeUtils.IMAGE_PNG, this.imageResource));

ChatResponse response = chatModel.call(new Prompt(this.userMessage,
        OpenAiChatOptions.builder().model("gpt-4o").build()));
```

> **提示**：自 2024 年 6 月 17 日起，GPT_4_VISION_PREVIEW 将仅向该模型的既有用户开放。如果你不是既有用户，请使用 GPT_4_O 或 GPT_4_TURBO 模型。更多详情见[此处](https://platform.openai.com/docs/deprecations/2024-06-06-gpt-4-32k-and-vision-preview-models)

或者使用 `gpt-4o` 模型的等效图像 URL 写法：

```java
var userMessage = new UserMessage("Explain what do you see on this picture?",
        new Media(MimeTypeUtils.IMAGE_PNG,
                URI.create("https://docs.spring.io/spring-ai/reference/_images/multimodal.test.png")));

ChatResponse response = chatModel.call(new Prompt(this.userMessage,
        OpenAiChatOptions.builder().model("gpt-4o").build()));
```

> **提示**：你也可以传入多张图像。

该示例展示了一个模型以 `multimodal.test.png` 图像为输入：

![多模态测试图像](https://docs.spring.io/spring-ai/reference/_images/multimodal.test.png)

以及文本消息 "Explain what do you see on this picture?"，并生成如下响应：

```none
This is an image of a fruit bowl with a simple design. The bowl is made of metal with curved wire edges that
create an open structure, allowing the fruit to be visible from all angles. Inside the bowl, there are two
yellow bananas resting on top of what appears to be a red apple. The bananas are slightly overripe, as
indicated by the brown spots on their peels. The bowl has a metal ring at the top, likely to serve as a handle
for carrying. The bowl is placed on a flat surface with a neutral-colored background that provides a clear
view of the fruit inside.
```

### 音频 (Audio)

提供输入音频多模态支持的 OpenAI 模型包括 `gpt-audio`。
更多信息请参阅[音频](https://platform.openai.com/docs/guides/audio)指南。

OpenAI 的 [User Message API](https://platform.openai.com/docs/api-reference/chat/create#chat-create-messages) 可以在消息中附带一组 base64 编码的音频文件。
Spring AI 的 [Message](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/messages/Message.java) 接口通过引入 [Media](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-commons/src/main/java/org/springframework/ai/content/Media.java) 类型来支持多模态 AI 模型。
该类型封装了消息中媒体附件的数据与细节，使用 Spring 的 `org.springframework.util.MimeType` 以及用于原始媒体数据的 `org.springframework.core.io.Resource`。
目前 OpenAI 仅支持以下媒体类型：`audio/mp3` 和 `audio/wav`。

下面是一段摘自 [OpenAiChatModelIT.java](https://github.com/spring-projects/spring-ai/blob/c9a3e66f90187ce7eae7eb78c462ec622685de6c/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/chat/OpenAiChatModelIT.java#L442) 的代码示例，展示使用 `gpt-audio` 模型将用户文本与音频文件融合。

```java
var audioResource = new ClassPathResource("speech1.mp3");

var userMessage = new UserMessage("What is this recording about?",
        List.of(new Media(MimeTypeUtils.parseMimeType("audio/mp3"), audioResource)));

ChatResponse response = chatModel.call(new Prompt(List.of(userMessage),
        OpenAiChatOptions.builder().model("gpt-audio").build()));
```

> **提示**：你也可以传入多个音频文件。

### 输出音频 (Output Audio)

提供输入音频多模态支持的 OpenAI 模型包括 `gpt-audio`。
更多信息请参阅[音频](https://platform.openai.com/docs/guides/audio)指南。

OpenAI 的 [Assistant Message API](https://platform.openai.com/docs/api-reference/chat/create#chat-create-messages) 可以在消息中携带一组 base64 编码的音频文件。
Spring AI 的 [Message](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/messages/Message.java) 接口通过引入 [Media](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-commons/src/main/java/org/springframework/ai/content/Media.java) 类型来支持多模态 AI 模型。
该类型封装了消息中媒体附件的数据与细节，使用 Spring 的 `org.springframework.util.MimeType` 以及用于原始媒体数据的 `org.springframework.core.io.Resource`。
目前 OpenAI 仅支持以下音频类型：`audio/mp3` 和 `audio/wav`。

下面是一个代码示例，展示使用 `gpt-audio` 模型返回用户文本以及音频字节数组的响应：

```java
var userMessage = new UserMessage("Tell me joke about Spring Framework");

ChatResponse response = chatModel.call(new Prompt(List.of(userMessage),
        OpenAiChatOptions.builder()
            .model("gpt-audio")
            .outputModalities(List.of("text", "audio"))
            .outputAudio(new AudioParameters(Voice.ALLOY, AudioResponseFormat.WAV))
            .build()));

String text = response.getResult().getOutput().getText(); // audio transcript

byte[] waveAudio = response.getResult().getOutput().getMedia().get(0).getDataAsByteArray(); // audio data
```

你必须在 `OpenAiChatOptions` 中指定 `audio` 模态才能生成音频输出。
`AudioParameters` 类提供音频输出所用的语音与音频格式。

## 结构化输出 (Structured Outputs)

OpenAI 提供自定义的[结构化输出](https://platform.openai.com/docs/guides/structured-outputs) API，可确保你的模型生成的响应严格符合你提供的 `JSON Schema`。
除了 Spring AI 已有的模型无关的[结构化输出](https://docs.spring.io/spring-ai/reference/api/structured-output.html)之外，这些 API 还提供更强的控制力与精度。

> **注意**：目前 OpenAI 支持 JSON Schema 语言的一个[子集](https://platform.openai.com/docs/guides/structured-outputs/supported-schemas)格式。

### 配置 (Configuration)

Spring AI 允许你通过 `OpenAiChatOptions` builder 以编程方式，或通过应用属性来配置响应格式。

#### 使用对话选项 builder (Using the Chat Options Builder)

你可以通过 `OpenAiChatOptions` builder 以编程方式设置响应格式，如下所示：

```java
String jsonSchema = """
        {
            "type": "object",
            "properties": {
                "steps": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "properties": {
                            "explanation": { "type": "string" },
                            "output": { "type": "string" }
                        },
                        "required": ["explanation", "output"],
                        "additionalProperties": false
                    }
                },
                "final_answer": { "type": "string" }
            },
            "required": ["steps", "final_answer"],
            "additionalProperties": false
        }
        """;

Prompt prompt = new Prompt("how can I solve 8x + 7 = -23",
        OpenAiChatOptions.builder()
            .model(ChatModel.GPT_4_O_MINI)
            .responseFormat(new ResponseFormat(ResponseFormat.Type.JSON_SCHEMA, this.jsonSchema))
            .build());

ChatResponse response = this.openAiChatModel.call(this.prompt);
```

> **注意**：请遵循 OpenAI 的 [JSON Schema 语言子集](https://platform.openai.com/docs/guides/structured-outputs/supported-schemas)格式。

#### 与 BeanOutputConverter 工具集成 (Integrating with BeanOutputConverter Utilities)

你可以利用已有的 [BeanOutputConverter](https://docs.spring.io/spring-ai/reference/api/structured-output/converters.html#_bean_output_converter) 工具，从领域对象自动生成 JSON Schema，之后再将会结构化响应转换成领域专属实例：

**Java**

```java
record MathReasoning(
    @JsonProperty(required = true, value = "steps") Steps steps,
    @JsonProperty(required = true, value = "final_answer") String finalAnswer) {

    record Steps(
        @JsonProperty(required = true, value = "items") Items[] items) {

        record Items(
            @JsonProperty(required = true, value = "explanation") String explanation,
            @JsonProperty(required = true, value = "output") String output) {
        }
    }
}

var outputConverter = new BeanOutputConverter<>(MathReasoning.class);

var jsonSchema = this.outputConverter.getJsonSchema();

Prompt prompt = new Prompt("how can I solve 8x + 7 = -23",
        OpenAiChatOptions.builder()
            .model(ChatModel.GPT_4_O_MINI)
            .responseFormat(new ResponseFormat(ResponseFormat.Type.JSON_SCHEMA, this.jsonSchema))
            .build());

ChatResponse response = this.openAiChatModel.call(this.prompt);
String content = this.response.getResult().getOutput().getText();

MathReasoning mathReasoning = this.outputConverter.convert(this.content);
```

**Kotlin**

```kotlin
data class MathReasoning(
	val steps: Steps,
	@get:JsonProperty(value = "final_answer") val finalAnswer: String) {

	data class Steps(val items: Array<Items>) {

		data class Items(
			val explanation: String,
			val output: String)
	}
}

val outputConverter = BeanOutputConverter(MathReasoning::class.java)

val jsonSchema = outputConverter.jsonSchema;

val prompt = Prompt("how can I solve 8x + 7 = -23",
	OpenAiChatOptions.builder()
		.model(ChatModel.GPT_4_O_MINI)
		.responseFormat(ResponseFormat(ResponseFormat.Type.JSON_SCHEMA, jsonSchema))
		.build())

val response = openAiChatModel.call(prompt)
val content = response.getResult().getOutput().getText()

val mathReasoning = outputConverter.convert(content)
```

> **注意**：虽然对 JSON Schema 而言这是可选的，但 OpenAI [强制要求](https://platform.openai.com/docs/guides/structured-outputs/all-fields-must-be-required#all-fields-must-be-required)使用 required 字段，结构化响应才能正确工作。Kotlin 反射会根据类型的可空性以及参数的默认值来推断哪些属性是必须的，因此大多数用例下不需要 `@get:JsonProperty(required = true)`。`@get:JsonProperty(value = "custom_name")` 可用于自定义属性名。请确保在相关 getter 上使用 `@get:` 语法生成注解，参见[相关文档](https://kotlinlang.org/docs/annotations.html#annotation-use-site-targets)。

#### 通过应用属性配置 (Configuring via Application Properties)

另外，在使用 OpenAI 自动配置时，你可以通过以下应用属性配置所需的响应格式：

```properties
spring.ai.openai.api-key=YOUR_API_KEY
spring.ai.openai.chat.model=gpt-4o-mini

spring.ai.openai.chat.response-format.type=JSON_SCHEMA
spring.ai.openai.chat.response-format.name=MySchemaName
spring.ai.openai.chat.response-format.schema={"type":"object","properties":{"steps":{"type":"array","items":{"type":"object","properties":{"explanation":{"type":"string"},"output":{"type":"string"}},"required":["explanation","output"],"additionalProperties":false}},"final_answer":{"type":"string"}},"required":["steps","final_answer"],"additionalProperties":false}
spring.ai.openai.chat.response-format.strict=true
```

## 示例控制器 (Sample Controller)

用 [Spring Initializr](https://start.spring.io/) 创建一个新的 Spring Boot 项目，并将 `spring-ai-starter-model-openai` 添加到你的 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加 `application.properties` 文件，以启用并配置 OpenAi 对话模型：

```properties
spring.ai.openai.api-key=YOUR_API_KEY
spring.ai.openai.chat.model=gpt-4o
spring.ai.openai.chat.temperature=0.7
```

> **提示**：将 `api-key` 替换为你的 OpenAI 凭证。

这会创建一个可以注入到你的类中的 `OpenAiChatModel` 实现。
下面是一个简单的 `@RestController` 类示例，它使用对话模型进行文本生成。

```java
@RestController
public class ChatController {

    private final OpenAiChatModel chatModel;

    @Autowired
    public ChatController(OpenAiChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/ai/generate")
    public Map<String,String> generate(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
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

[OpenAiChatModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiChatModel.java) 实现了 `ChatModel` 与 `StreamingChatModel`，并使用底层 API 连接 OpenAI 服务。

将 `spring-ai-openai` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-openai</artifactId>
</dependency>
```

或者添加到 Gradle `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#_dependency_management)一节，将 Spring AI BOM 添加到你的构建文件中。

接下来，创建一个 `OpenAiChatModel` 并用它进行文本生成：

```java
var chatModel = OpenAiChatModel.builder()
    .options(OpenAiChatOptions.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .model("gpt-3.5-turbo")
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

`OpenAiChatOptions` 为对话请求提供配置信息。
`OpenAiChatOptions.Builder` 是对话配置的流畅式选项构建器。

## API Key 管理 (API Key Management)

Spring AI 通过 `ApiKey` 接口及其实现提供灵活的 API key 管理。默认实现 `SimpleApiKey` 适用于大多数用例，但你也可以为更复杂的场景创建自定义实现。

### 默认配置 (Default Configuration)

默认情况下，Spring Boot 自动配置会使用 `spring.ai.openai.api-key` 属性创建一个 API key Bean：

```properties
spring.ai.openai.api-key=your-api-key-here
```

### 自定义 API Key 配置 (Custom API Key Configuration)

你可以使用 builder 模式，用你自己的 `ApiKey` 实现创建自定义的 `OpenAiChatModel` 实例：

```java
ApiKey customApiKey = new ApiKey() {
    @Override
    public String getValue() {
        // Custom logic to retrieve API key
        return "your-api-key-here";
    }
};

// Create a chat model with the custom API key
OpenAiChatModel chatModel = OpenAiChatModel.builder()
    .options(OpenAiChatOptions.builder()
        .apiKey(customApiKey.getValue())
        .build())
    .build();
// Build the ChatClient using the custom chat model
ChatClient openAiChatClient = ChatClient.builder(chatModel).build();
```

当你需要以下场景时，这很有用：

- 从安全的密钥库中获取 API key
- 动态轮换 API key
- 实现自定义的 API key 选择逻辑

## 可观测性 (Observability)

Spring AI 在每次 OpenAI 调用时都会在两个层次发出 Micrometer 观测（observation）：

- **对话模型层。** 一个 `gen_ai.client.operation` 观测包裹每次对 `OpenAiChatModel.call(...)` 或 `.stream(...)` 的调用，携带请求参数、响应元数据与 token 用量。完整的标签与指标集合参见[可观测性参考](https://docs.spring.io/spring-ai/reference/observability/index.html)。
- **HTTP 层。** 一个 `okhttp.requests` 观测包裹每次发往 OpenAI API 的 HTTP 尝试，携带 HTTP 方法、URI、状态码与异常标签。每个请求还会在链路上向下游服务（AI 网关、OpenAI 兼容推理服务端、代理）传播 `traceparent`。

在包含 `spring-boot-starter-actuator` 与追踪桥接（`micrometer-tracing-bridge-otel` 或 `micrometer-tracing-bridge-brave`）的 Spring Boot 应用中，这两层都会被自动装配 —— 无需手动开启。
对于非 Boot 应用，请将 `ObservationRegistry` 传给 `OpenAiChatModel.builder()`：

```java
OpenAiChatModel chatModel = OpenAiChatModel.builder()
    .options(...)
    .observationRegistry(observationRegistry)
    .build();
```

### 连接池指标（可选开启） (Connection-pool metrics (opt-in))

Spring AI 还可以把 OkHttp 连接池的 gauge（`okhttp.pool.connection.count`，带 `state=active|idle` 与 `client.kind=sync|async`）绑定到应用的 `MeterRegistry`。
这些属于次级遥测数据 —— 对容量调优有用，但不是追踪或单请求延迟所必需的 —— 因此默认关闭。

要在 Spring Boot 应用中启用它们：

```properties
spring.ai.openai.chat.connection-pool-metrics-enabled=true
```

对于非 Boot 应用，直接把 `MeterRegistry` 传给 builder；只要提供了 registry，gauge 就会被绑定：

```java
OpenAiChatModel chatModel = OpenAiChatModel.builder()
    .options(...)
    .observationRegistry(observationRegistry)
    .meterRegistry(meterRegistry)
    .build();
```

### HTTP dispatcher 执行器（高级） (HTTP dispatcher executor (advanced))

默认情况下，Spring AI 管理 OkHttp dispatcher 的执行器 —— 一个无界的平台线程池，复刻了 SDK 的默认行为。
对于 HTTP 并发很高的工作负载，或希望利用 Java 21+ 虚拟线程，你可以提供自己的 `ExecutorService`：

```java
OpenAiChatModel chatModel = OpenAiChatModel.builder()
    .options(...)
    .dispatcherExecutor(Executors.newVirtualThreadPerTaskExecutor())
    .build();
```

同一个执行器会同时支撑同步客户端与异步（流式）客户端。
当你提供自己的执行器时，你需自行管理其生命周期 —— Spring AI 绝不会对它调用 `shutdown()`。
未提供时，内部执行器会被自动创建并清理。

> **重要**：**流式 HTTP 观测不会挂到对话模型观测之下**
>
> 对于同步调用，`okhttp.requests` span 会被正确地嵌套在 `gen_ai.client.operation` span 之下 —— 完整追踪树按预期形成。
>
> 对于流式调用，`okhttp.requests` span 会触发并记录到 registry 中，计时器会记录到 `MeterRegistry`，`traceparent` 也仍会向外发请求传播 —— 但该 span **不会**嵌套在对话模型 span 之下。这是因为 OpenAI SDK 的异步流式实现会在调用 Spring AI 的 HTTP 客户端之前跳转到 `ForkJoinPool.commonPool()`，从而在该边界处丢失了调用线程的观测上下文。Spring AI 无法在其 HTTP 客户端包装内部恢复该上下文。
>
> 如果你需要在追踪 UI 中把流式 HTTP span 与其父对话模型 span 关联起来，请按 span 名 `okhttp.requests`、host `api.openai.com` 过滤，并按 trace ID 或时间戳范围连接到对应的 `gen_ai.client.operation` span。内建的流式父子关联正在上游 OpenAI Java SDK 中推进。

## 自定义 HTTP 客户端 (Customizing the HTTP Client)

Spring AI 在底层使用官方 `openai-java` SDK，并用由 `SpringAiOpenAiHttpClient.Builder` 构建的自定义 OkHttp 客户端配置其 HTTP 传输层。
你可以通过暴露一个或多个 `OpenAiHttpClientBuilderCustomizer` Bean，在底层 `OkHttpClient` 被创建之前拦截该 builder。
每个 customizer 都会收到所有 OpenAI 模型（对话、向量嵌入、图像、音频、内容审核）共用的同一个 builder，因此该定制会统一生效。

```java
@FunctionalInterface
public interface OpenAiHttpClientBuilderCustomizer {
    void customize(SpringAiOpenAiHttpClient.Builder builder);
}
```

典型用例包括：

- 注册 OkHttp `Interceptor` 实例（认证、传播请求头、自定义日志）；
- 替换 dispatcher 的 `ExecutorService`（例如，把异步 I/O 路由到虚拟线程）；
- 配置 builder 暴露的代理、SSL、主机名校验或连接池大小。

当存在多个 customizer 时，它们会按 `@Order` / `Ordered` 顺序、在 Spring AI 自身默认值之后应用，因此用户代码优先。

在通过 `OpenAi*Model.Builder` 手动装配模型时，同一个钩子同样可用：

```java
var chatModel = OpenAiChatModel.builder()
    .options(OpenAiChatOptions.builder().model("gpt-4o").build())
    .httpClientBuilderCustomizer(myCustomizer)
    .build();
```

## 使用额外参数对接 OpenAI 兼容服务端 (Using Extra Parameters with OpenAI-Compatible Servers)

vLLM、Ollama 等 OpenAI 兼容推理服务端通常支持 OpenAI 标准 API 之外定义的额外参数。
例如，这些服务端可能接受 `top_k`、`repetition_penalty` 或其他采样控制参数，而官方 OpenAI API 并不识别这些参数。

`extraBody` 选项允许你向这些服务端传递任意参数。
在 `extraBody` 中提供的任意键值对都会包含在 JSON 请求的顶层，使你可以在使用 Spring AI 的 OpenAI 客户端的同时利用服务端专属特性。

> **重要**：`extraBody` 参数是为 OpenAI 兼容服务端设计的，不适用于官方 OpenAI API。官方 OpenAI API 会执行严格校验，遇到无法识别的字段会返回 HTTP 400 错误（`"Unknown parameter: 'extra_body'"`）。
>
> 如果你与官方 OpenAI API 通信，**绝不要**填充 `extraBody` 参数。
>
> 另请注意，`extraBody` 这个 Map 在序列化时会被有意扁平化到 JSON 请求的顶层。因此设置 `extraBody(Map.of("custom_flag", true))` 会在 JSON 载荷根部产生 `{"custom_flag": true}`，与官方 SDK 的行为一致。

### 通过属性配置 (Configuration with Properties)

你可以使用 Spring Boot 属性配置额外参数。
`spring.ai.openai.chat.extra-body` 下的每个属性都会成为请求中的一个顶层参数：

```properties
spring.ai.openai.base-url=http://localhost:8000
spring.ai.openai.chat.model=meta-llama/Llama-3-8B-Instruct
spring.ai.openai.chat.temperature=0.7
spring.ai.openai.chat.extra-body.top_k=50
spring.ai.openai.chat.extra-body.repetition_penalty=1.1
```

该配置会产生如下 JSON 请求：

```json
{
  "model": "meta-llama/Llama-3-8B-Instruct",
  "temperature": 0.7,
  "top_k": 50,
  "repetition_penalty": 1.1,
  "messages": [...]
}
```

### 使用 Builder 进行运行时配置 (Runtime Configuration with Builder)

你也可以在运行时使用选项 builder 指定额外参数：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Tell me a creative story",
        OpenAiChatOptions.builder()
            .model("meta-llama/Llama-3-8B-Instruct")
            .temperature(0.7)
            .extraBody(Map.of(
                "top_k", 50,
                "repetition_penalty", 1.1,
                "frequency_penalty", 0.5
            ))
            .build()
    ));
```

### 示例：vLLM 服务端 (Example: vLLM Server)

在使用 vLLM 运行 Llama 模型时，你可能希望使用 vLLM 专属的采样参数：

```properties
spring.ai.openai.base-url=http://localhost:8000
spring.ai.openai.chat.model=meta-llama/Llama-3-70B-Instruct
spring.ai.openai.chat.extra-body.top_k=40
spring.ai.openai.chat.extra-body.top_p=0.95
spring.ai.openai.chat.extra-body.repetition_penalty=1.05
spring.ai.openai.chat.extra-body.min_p=0.05
```

受支持采样参数的完整列表请参阅 [vLLM 文档](https://docs.vllm.ai/en/latest/)。

### 示例：Ollama 服务端 (Example: Ollama Server)

通过 OpenAI 兼容端点使用 Ollama 时，你可以传递 Ollama 专属参数：

```java
OpenAiChatOptions options = OpenAiChatOptions.builder()
    .model("llama3.2")
    .extraBody(Map.of(
        "num_predict", 100,
        "top_k", 40,
        "repeat_penalty", 1.1
    ))
    .build();

ChatResponse response = chatModel.call(new Prompt("Generate text", options));
```

可用参数请参阅 [Ollama API 文档](https://github.com/ollama/ollama/blob/main/docs/api.md)。

> **注意**：`extraBody` 参数接受任意 `Map<String, Object>`，允许你传递目标服务端支持的任何参数。Spring AI 不会校验这些参数 —— 它们会被直接传给服务端。这一设计为对接各种 OpenAI 兼容实现提供了最大灵活性。

### 推理模型的推理内容 (Reasoning Content from Reasoning Models)

一些支持推理模型的 OpenAI 兼容服务端（例如 DeepSeek R1、配置了推理解析器的 vLLM）会通过 API 响应中的 `reasoning_content` 字段暴露模型的内部思维链。
该字段包含模型得出最终答案所经历的逐步推理过程。

Spring AI 会把该字段从 JSON 响应映射到 AssistantMessage 元数据中的 `reasoningContent` 键。

> **重要**：**关于 `reasoning_content` 可用性的重要区别：**
>
> - **OpenAI 兼容服务端**（DeepSeek、vLLM）：在 Chat Completions API 响应中暴露 `reasoning_content` ✅
> - **官方 OpenAI 模型**（GPT-5、o1、o3）：在 Chat Completions API 响应中**不会**暴露推理文本 ❌
>
> 官方 OpenAI 推理模型在使用 Chat Completions API 时会隐藏思维链内容。它们只在用量统计中暴露 `reasoning_tokens` 数量。要获取官方 OpenAI 模型的实际推理文本，你必须使用 OpenAI 的 Responses API（一个本客户端目前尚不支持的独立端点）。
>
> **回退行为：** 当服务端未提供 `reasoning_content` 时（例如官方 OpenAI Chat Completions），`reasoningContent` 元数据字段将是空字符串。

#### 访问推理内容 (Accessing Reasoning Content)

在使用兼容服务端时，你可以从响应元数据中访问推理内容。

**直接使用 ChatModel：**

```java
// Configure to use DeepSeek R1 or vLLM with a reasoning model
ChatResponse response = chatModel.call(
    new Prompt("Which number is larger: 9.11 or 9.8?")
);

// Get the assistant message
AssistantMessage message = response.getResult().getOutput();

// Access the reasoning content from metadata
String reasoning = message.getMetadata().get("reasoningContent");
if (reasoning != null && !reasoning.isEmpty()) {
    System.out.println("Model's reasoning process:");
    System.out.println(reasoning);
}

// The final answer is in the regular content
System.out.println("\nFinal answer:");
System.out.println(message.getContent());
```

**使用 ChatClient：**

```java
ChatClient chatClient = ChatClient.create(chatModel);

String result = chatClient.prompt()
    .user("Which number is larger: 9.11 or 9.8?")
    .call()
    .chatResponse()
    .getResult()
    .getOutput()
    .getContent();

// To access reasoning content with ChatClient, retrieve the full response
ChatResponse response = chatClient.prompt()
    .user("Which number is larger: 9.11 or 9.8?")
    .call()
    .chatResponse();

AssistantMessage message = response.getResult().getOutput();
String reasoning = message.getMetadata().get("reasoningContent");
```

#### 流式推理内容 (Streaming Reasoning Content)

使用流式响应时，推理内容会像普通消息内容一样跨分块累积：

```java
Flux<ChatResponse> responseFlux = chatModel.stream(
    new Prompt("Solve this logic puzzle...")
);

StringBuilder reasoning = new StringBuilder();
StringBuilder answer = new StringBuilder();

responseFlux.subscribe(chunk -> {
    AssistantMessage message = chunk.getResult().getOutput();

    // Accumulate reasoning if present
    String reasoningChunk = message.getMetadata().get("reasoningContent");
    if (reasoningChunk != null) {
        reasoning.append(reasoningChunk);
    }

    // Accumulate the final answer
    if (message.getContent() != null) {
        answer.append(message.getContent());
    }
});
```

#### 示例：DeepSeek R1 (Example: DeepSeek R1)

DeepSeek R1 是一个会暴露其内部推理过程的推理模型：

```properties
spring.ai.openai.api-key=${DEEPSEEK_API_KEY}
spring.ai.openai.base-url=https://api.deepseek.com
spring.ai.openai.chat.model=deepseek-reasoner
```

向 DeepSeek R1 发起请求时，响应会同时包含推理内容（模型的思考过程）与最终答案。

关于推理模型的更多细节，请参阅 [DeepSeek API 文档](https://api-docs.deepseek.com/guides/reasoning_model)。

#### 示例：带推理解析器的 vLLM (Example: vLLM with Reasoning Parser)

在配置了推理解析器时，vLLM 支持推理模型：

```bash
vllm serve deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B \
    --enable-reasoning \
    --reasoning-parser deepseek_r1
```

```properties
spring.ai.openai.base-url=http://localhost:8000
spring.ai.openai.chat.model=deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B
```

受支持的推理模型与解析器请参阅 [vLLM 推理输出文档](https://docs.vllm.ai/en/latest/features/reasoning_outputs.html)。

> **注意**：`reasoning_content` 的可用性完全取决于你使用的推理服务端。并非所有 OpenAI 兼容服务端都会暴露推理内容，即使使用的是具备推理能力的模型。请始终参阅你所用服务端的 API 文档，以了解响应中提供哪些字段。

#### 在多轮对话中回传推理内容 (Replaying Reasoning Content in Multi-Turn Conversations)

当携带 `reasoning_content` 的 assistant 消息被包含在后续请求中时，Spring AI 会将该内容作为下一次请求的 `reasoning_content` 属性回传。
一些 OpenAI 兼容推理端点 —— 例如 DeepSeek 的思考模式 —— 需要这样做，若缺少该属性会返回 HTTP 400。
另一些端点（例如 Groq）则完全拒绝该属性。

你可以通过 `spring.ai.openai.chat.replay-reasoning-content`（或 `OpenAiChatOptions.replayReasoningContent`）控制该行为。
在未设置（默认）时，只要内容存在就会被回传。
设为 `false` 可抑制回传：

```properties
# Disable reasoning content replay (e.g. for Groq)
spring.ai.openai.chat.replay-reasoning-content=false
```

或按请求通过选项设置：

```java
OpenAiChatOptions options = OpenAiChatOptions.builder()
    .replayReasoningContent(false)
    .build();

ChatResponse response = chatModel.call(new Prompt(messages, options));
```

### OpenAI 兼容提供商的工具调用附加属性 (Tool Call Additional Properties for OpenAI-Compatible Providers)

一些 OpenAI 兼容提供商会在响应中给工具调用对象附加额外字段。
一个常见例子是 Google Gemini 的 OpenAI 兼容端点，它会返回多轮工具调用所需的 `thought_signature` 字段：

```json
{
  "tool_calls": [
    {
      "id": "call_1",
      "type": "function",
      "function": { "name": "get_weather", "arguments": "{\"location\":\"Seoul\"}" },
      "extra_content": { "google": { "thought_signature": "..." } }
    }
  ]
}
```

如果后续请求中缺少这些提供商专属字段，某些模型会拒绝该工具调用历史。

Spring AI 会自动捕获提供商响应中工具调用对象上的任何额外字段，并在该 assistant 消息被包含在后续请求中时原样回传。
无需任何配置 —— 该行为在阻塞式与流式流程中都是透明的。

> **注意**：这只适用于工具调用对象本身的额外字段。嵌套 `function` 对象内部的额外字段不会被保留。

## 相关笔记

- [[015 Chat Models]]
- [[004 Chat Client API]]
- [[009 Structured Output]]
- [[106 Observability]]
- [[065 Tool Calling]]
