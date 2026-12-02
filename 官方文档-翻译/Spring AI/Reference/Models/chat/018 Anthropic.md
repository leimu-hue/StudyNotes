---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/anthropic-chat.html
status: 已完成
---

# Anthropic 对话模型 (Anthropic Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/anthropic-chat.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]] 与 [[115 Anthropic Migration|Anthropic 迁移]]）：
>
> - **Anthropic Java SDK 3.x**：模块改用 Java SDK `3.4.0`、API 版本 `2026-10-21`；从模型默认值/请求选项中移除 `temperature`、`topP`、`topK`（对应属性 `spring.ai.anthropic.chat.temperature`/`top-p`/`top-k` 已弃用，传入的采样值会被丢弃并记录 `WARN`）；API 密钥改用 `Authorization: Bearer`（不再是 `X-Api-Key`）。
> - **Thinking 作为单次生成的 `ReasoningPart` 返回**：thinking/redacted thinking 不再是独立 `Generation`，改从 `getResult().getOutput().getReasoning()` 读取；`AnthropicAssistantMessage` 与 `anthropicThinkingContents` 元数据已移除；未建模的服务端工具块变为 `UnknownPart` 而非丢弃。
> - 回放时签名的 thinking 块保留在其解释的工具调用之前；其他提供商产生的推理不回放。
> - 流式分片的 `thinking`/`thinkingText`/`signature`/`data` 元数据键已弃用（保留一个版本），改读分片部件。

Spring AI 通过官方 [Anthropic Java SDK](https://github.com/anthropics/anthropic-sdk-java) 支持 Anthropic 的 Claude 模型，可经由 Anthropic 的 API 访问 Claude。

## 前置条件 (Prerequisites)

在 [Anthropic Console](https://console.anthropic.com/) 创建账户，并在 [API Keys 页面 (API Keys page)](https://console.anthropic.com/settings/keys) 生成 API key。

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 的构件（artifact）发布在 Maven Central 与 Spring Snapshot 仓库中。请参阅 [[003 Getting Started|构件仓库 (Artifact Repositories)]] 章节，把这些仓库添加到你的构建系统。

为便于依赖管理，Spring AI 提供了 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参阅 [[003 Getting Started|依赖管理 (Dependency Management)]] 章节，把 Spring AI BOM 添加到你的构建系统。

## 自动配置 (Auto-Configuration)

Spring Boot 自动配置可通过 `spring-ai-starter-model-anthropic` 启动器获得。

**Maven**

将其添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-anthropic</artifactId>
</dependency>
```

**Gradle**

或添加到 Gradle `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-anthropic'
}
```

> **提示**：请参阅 [[003 Getting Started|依赖管理 (Dependency Management)]] 章节，将 Spring AI BOM 添加到你的构建文件中。

### 配置属性 (Configuration Properties)

使用 `spring.ai.anthropic.*` 属性配置 Anthropic 连接与对话选项：

| 属性 (Property) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `spring.ai.anthropic.api-key` | Anthropic API key | `-` |
| `spring.ai.anthropic.base-url` | API base URL | `https://api.anthropic.com` |
| `spring.ai.anthropic.timeout` | 构建期默认超时时间，在启动时固化到共享的 HTTP 客户端中。可通过在 `ChatClient` 上设置的 `AnthropicChatOptions.timeout()` 或按请求的 prompt 选项逐次调用覆盖。 | `60s` |
| `spring.ai.anthropic.max-retries` | 失败请求的最大重试次数 | `2` |
| `spring.ai.anthropic.custom-headers.*` | 要添加到所有 Anthropic 客户端请求的自定义 HTTP 头 | `-` |
| `spring.ai.anthropic.chat.model` | 模型名称 | `claude-haiku-4-5` |
| `spring.ai.anthropic.chat.max-tokens` | 最大 token 数量 | `4096` |
| `spring.ai.anthropic.chat.temperature` | 采样温度 | `-` |
| `spring.ai.anthropic.chat.top-p` | Top-p 采样 | `-` |
| `spring.ai.anthropic.chat.top-k` | Top-k 采样 | `-` |
| `spring.ai.anthropic.chat.cache-options.strategy` | 要使用的缓存策略 | `NONE` |
| `spring.ai.anthropic.chat.cache-options.multi-block-system-caching` | 为每条系统消息使用独立的块 | `false` |
| `spring.ai.anthropic.chat.http-headers` | 要传递给各个 API 调用的按请求 HTTP 头 | `-` |
| `spring.ai.anthropic.chat.inference-geo` | 处理请求的地理区域（`us` 或 `eu`） | `-` |
| `spring.ai.anthropic.chat.web-search-tool.max-uses` | 每次请求的最大 Web 搜索次数 | `-` |
| `spring.ai.anthropic.chat.web-search-tool.allowed-domains` | 以逗号分隔的域名列表，用于限定搜索结果范围 | `-` |
| `spring.ai.anthropic.chat.web-search-tool.blocked-domains` | 以逗号分隔的域名列表，用于从搜索结果中排除 | `-` |
| `spring.ai.anthropic.chat.web-search-tool.user-location.city` | 用于本地化搜索结果的城市 | `-` |
| `spring.ai.anthropic.chat.web-search-tool.user-location.country` | ISO 3166-1 alpha-2 国家代码 | `-` |
| `spring.ai.anthropic.chat.web-search-tool.user-location.region` | 区域或州/省 | `-` |
| `spring.ai.anthropic.chat.web-search-tool.user-location.timezone` | IANA 时区标识符 | `-` |
| `spring.ai.anthropic.chat.service-tier` | 容量路由：`auto`（若有优先级容量则使用）或 `standard_only`（始终使用标准容量）。参见 [Service Tiers](https://docs.claude.com/en/api/service-tiers)。 | `-` |

## 手动配置 (Manual Configuration)

[AnthropicChatModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-anthropic/src/main/java/org/springframework/ai/anthropic/AnthropicChatModel.java) 实现了 `ChatModel` 接口，并使用官方 Anthropic Java SDK 连接 Claude。

**Maven**

将 `spring-ai-anthropic` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-anthropic</artifactId>
</dependency>
```

**Gradle**

或添加到 Gradle `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-anthropic'
}
```

> **提示**：请参阅 [[003 Getting Started|依赖管理 (Dependency Management)]] 章节，将 Spring AI BOM 添加到你的构建文件中。

### 身份认证 (Authentication)

可以通过编程方式或环境变量配置 API key：

```java
var chatOptions = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .maxTokens(1024)
    .apiKey(System.getenv("ANTHROPIC_API_KEY"))
    .build();

var chatModel = AnthropicChatModel.builder()
    .options(chatOptions)
    .build();
```

或者设置环境变量，让 SDK 自动检测：

```bash
export ANTHROPIC_API_KEY=<your-api-key>
```

```java
// API key will be detected from ANTHROPIC_API_KEY environment variable
var chatModel = AnthropicChatModel.builder()
    .options(AnthropicChatOptions.builder()
        .model("claude-sonnet-4-20250514")
        .maxTokens(1024)
        .build())
    .build();
```

### 基本用法 (Basic Usage)

```java
ChatResponse response = chatModel.call(
    new Prompt("Generate the names of 5 famous pirates."));

// Or with streaming responses
Flux<ChatResponse> stream = chatModel.stream(
    new Prompt("Generate the names of 5 famous pirates."));
```

## 运行时选项 (Runtime Options)

[AnthropicChatOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-anthropic/src/main/java/org/springframework/ai/anthropic/AnthropicChatOptions.java) 类提供了诸如要使用的模型、temperature、max tokens 等模型配置。

在启动时，可通过 `AnthropicChatModel.builder().defaultOptions(options).build()` 构造函数配置默认选项。

在运行时，你可以向 `Prompt` 调用添加新的、请求特定的选项来覆盖默认选项。例如，为某次特定请求覆盖默认模型与 temperature：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Generate the names of 5 famous pirates.",
        AnthropicChatOptions.builder()
            .model("claude-sonnet-4-20250514")
            .temperature(0.4)
        .build()
    ));
```

### 对话选项 (Chat Options)

| 选项 (Option) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `model` | 要使用的 Claude 模型名称。模型包括：`claude-sonnet-4-20250514`、`claude-opus-4-20250514`、`claude-3-5-sonnet-20241022`、`claude-3-5-haiku-20241022` 等。参见 [Claude Models](https://docs.anthropic.com/en/docs/about-claude/models)。 | `claude-sonnet-4-20250514` |
| `maxTokens` | 响应中可生成的最大 token 数量。 | `4096` |
| `temperature` | 控制响应中的随机性。值越高输出越随机，值越低输出越确定。取值范围：0.0-1.0 | `1.0` |
| `topP` | 核采样（nucleus sampling）参数。模型只考虑累计概率质量达到 top_p 的 token。*仅在 Claude Opus 4.6 及更早模型上支持。对于 Claude Opus 4.6 之后发布的模型（例如 `claude-opus-4-7`），Anthropic 已弃用该参数；此时小于 `0.99` 的值会被以 HTTP 400 拒绝，而大于等于 `0.99` 的值会被当作向后兼容的空操作接受（不实际执行过滤）。* | `-` |
| `topK` | 仅为每个 token 从排名前 K 的候选中采样。*仅在 Claude Opus 4.6 及更早模型上支持。对于 Claude Opus 4.6 之后发布的模型（例如 `claude-opus-4-7`），Anthropic 已弃用该参数；在这些模型上任何值都会被以 HTTP 400 拒绝。* | `-` |
| `stopSequences` | 自定义序列，命中后会让模型停止生成。 | `-` |
| `apiKey` | 用于认证的 API key。若未设置，会自动从 `ANTHROPIC_API_KEY` 环境变量检测。 | `-` |
| `baseUrl` | Anthropic API 的 base URL。 | `https://api.anthropic.com` |
| `timeout` | 单次调用的超时覆盖。当通过 `ChatClient.Builder.defaultOptions()` 或按请求的 `ChatClient.prompt().options(...)` 设置时，它仅约束该次调用，并覆盖 `spring.ai.anthropic.timeout` 的构建期默认值。 | `60` 秒 |
| `maxRetries` | 失败请求的最大重试次数。 | `2` |
| `proxy` | HTTP 客户端的代理设置。 | `-` |
| `customHeaders` | 要包含在所有请求上的自定义 HTTP 头（客户端级）。 | `-` |
| `httpHeaders` | 按请求的 HTTP 头。它们通过 `MessageCreateParams.putAdditionalHeader()` 添加到各个 API 调用上。适用于请求级追踪、beta API 头或路由。 | `-` |
| `cacheOptions` | 用于配置提示词缓存行为的选项。包含缓存策略、多块缓存、TTL 以及内容长度要求。 | `-` |
| `thinking` | 思考（thinking）配置。可使用便捷构建器 `thinkingEnabled(budgetTokens)`、`thinkingEnabled(budgetTokens, display)`、`thinkingAdaptive()`、`thinkingAdaptive(display)`、`thinkingDisabled()`，或传入原始的 `ThinkingConfigParam`。`display` 参数控制思考内容在响应中的呈现方式：`SUMMARIZED`（精简摘要）或 `OMITTED`（已隐去，仅保留签名）。 | `-` |
| `outputConfig` | 针对结构化输出（JSON schema）与 effort 控制的输出配置。使用 `outputConfig(OutputConfig)` 获得完全控制，或使用便捷方法 `outputSchema(String)` 与 `effort(OutputConfig.Effort)`。需要 `claude-sonnet-4-6` 或更新版本。 | `-` |
| `inferenceGeo` | 控制处理请求的地理区域。支持的值：`us`、`eu`。用于满足数据驻留合规要求。可通过 `spring.ai.anthropic.chat.inference-geo` 配置。 | `-` |
| `serviceTier` | 控制请求的容量路由。使用 `MessageCreateParams.ServiceTier.AUTO` 机会性地使用优先级容量，或使用 `STANDARD_ONLY` 始终使用标准容量。参见 [Service Tiers](https://docs.claude.com/en/api/service-tiers)。 | `-` |

### 工具调用选项 (Tool Calling Options)

| 选项 (Option) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `toolChoice` | 控制模型调用哪个工具（如果有的话）。使用 `ToolChoiceAuto`、`ToolChoiceAny`、`ToolChoiceTool` 或 `ToolChoiceNone`。 | `AUTO` |
| `toolCallbacks` | 要向模型注册的工具回调列表。 | `-` |
| `disableParallelToolUse` | 当为 true 时，模型每次响应最多使用一个工具。 | `false` |

> **提示**：除了模型特定的 [AnthropicChatOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-anthropic/src/main/java/org/springframework/ai/anthropic/AnthropicChatOptions.java)，你也可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 速率限制元数据 (Rate Limit Metadata)

Anthropic API 在每次响应中都会包含[速率限制响应头 (rate limit headers)](https://docs.anthropic.com/en/api/rate-limits#response-headers)，报告当前请求预算与 token 预算，以及各个窗口的重置时间。Spring AI 通过标准的 `ChatResponseMetadata#getRateLimit()` 访问器暴露这些数据，它返回一个由响应头填充的 `AnthropicRateLimit`。

可移植的 `RateLimit` 接口暴露了请求与 token 两个家族：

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

Anthropic 还会分别报告输入 token 与输出 token 的独立配额。这些由 `AnthropicRateLimit` 具体类型暴露：

```java
if (response.getMetadata().getRateLimit() instanceof AnthropicRateLimit anthropic) {
    anthropic.getInputTokensLimit();
    anthropic.getInputTokensRemaining();
    anthropic.getInputTokensReset();

    anthropic.getOutputTokensLimit();
    anthropic.getOutputTokensRemaining();
    anthropic.getOutputTokensReset();
}
```

如果 Anthropic 在某个响应中没有返回任何速率限制响应头，`getRateLimit()` 会返回一个 `EmptyRateLimit` 实例，这与其他 Spring AI 提供商的约定一致。

速率限制元数据在同步的 `call(Prompt)` 与流式的 `stream(Prompt)` 两条路径上都会被填充。对于流式响应，响应头在流开始时读取一次，并附加到携带最终用量的响应块上，因此在那里 `getRateLimit()` 也会解析为已填充的 `AnthropicRateLimit`。

> **注意**：为了读取响应头，流式路径会在 `Schedulers.boundedElastic()` 工作线程上消费 Anthropic SDK 的阻塞式流，因此一次流式调用会在整个流期间占用一个工作线程。

## 工具调用 (Tool Calling)

`AnthropicChatModel` 支持工具调用。Claude 可以请求执行工具，但不会自行运行工具——由 Spring AI 负责执行。

对大多数应用而言，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor`——参见 [[065 Tool Calling|工具调用 (Tool Calling)]]。如果需要底层控制、由你自己驱动循环（例如在同时使用工具调用与提示词缓存时），请参见 [[068 ChatModel Tool Calling|ChatModel 工具调用 (ChatModel Tool Calling)]]。

### 工具选择选项 (Tool Choice Options)

通过 `toolChoice` 选项控制 Claude 选择哪个工具：

```java
import com.anthropic.models.messages.ToolChoiceAny;
import com.anthropic.models.messages.ToolChoiceTool;
import com.anthropic.models.messages.ToolChoiceNone;

// Force Claude to use any available tool
var options = AnthropicChatOptions.builder()
    .toolChoice(ToolChoiceAny.builder().build())
    .toolCallbacks(...)
    .build();

// Force Claude to use a specific tool
var options = AnthropicChatOptions.builder()
    .toolChoice(ToolChoiceTool.builder().name("getCurrentWeather").build())
    .toolCallbacks(...)
    .build();

// Prevent tool use entirely
var options = AnthropicChatOptions.builder()
    .toolChoice(ToolChoiceNone.builder().build())
    .toolCallbacks(...)
    .build();
```

> **提示**：Anthropic Java SDK 为常见的工具选择提供了便捷的静态工厂方法，可以让你的代码更简洁：
>
> * `ToolChoice.auto()` 可用于替代 `ToolChoice.ofAuto(...)`。
> * `ToolChoice.any()` 可用于替代 `ToolChoice.ofAny(...)`。
> * `ToolChoice.none()` 可用于替代 `ToolChoice.ofNone(...)`。

## 流式 (Streaming)

Anthropic SDK 模块同时支持同步与流式响应。流式允许 Claude 在生成响应时增量返回。

```java
Flux<ChatResponse> stream = chatModel.stream(new Prompt("Tell me a story"));

stream.subscribe(response -> {
    String content = response.getResult().getOutput().getContent();
    if (content != null) {
        System.out.print(content);
    }
});
```

## 扩展思考 (Extended Thinking)

Anthropic Claude 模型支持「思考（thinking）」特性，允许模型在给出最终答案前展示其推理过程。这对需要逐步推理的复杂问题尤其有用，例如数学、逻辑与分析类任务。

> **注意**：*支持的模型*
>
> 思考特性由以下 Claude 模型支持：
>
> * Claude 4 模型（`claude-opus-4-20250514`、`claude-sonnet-4-20250514`）
> * Claude 3.7 Sonnet（`claude-3-7-sonnet-20250219`）
>
> *模型能力：*
>
> * *Claude 3.7 Sonnet*：返回完整的思考输出。
> * *Claude 4 模型*：支持摘要式思考与增强的工具集成。
>
> API 请求结构在所有受支持模型上都相同，但输出行为存在差异。

### 思考配置 (Thinking Configuration)

要启用思考，请进行如下配置：

1. **设置思考预算**：`budgetTokens` 必须 >= 1024 且小于 `maxTokens`。
2. **将 temperature 设为 1.0**：启用思考时这是必需的。

### 便捷构建器方法 (Convenience Builder Methods)

`AnthropicChatOptions.Builder` 为思考配置提供了便捷方法：

```java
// Enable thinking with a specific token budget
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .temperature(1.0)
    .maxTokens(16000)
    .thinkingEnabled(10000L)    // budget must be >= 1024 and < maxTokens
    .build();

// Let Claude adaptively decide whether to think
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .thinkingAdaptive()
    .build();

// Explicitly disable thinking
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .thinkingDisabled()
    .build();
```

你也可以直接使用 SDK 原生的 `ThinkingConfigParam`：

```java
import com.anthropic.models.messages.ThinkingConfigParam;
import com.anthropic.models.messages.ThinkingConfigEnabled;

var options = AnthropicChatOptions.builder()
    .thinking(ThinkingConfigParam.ofEnabled(
        ThinkingConfigEnabled.builder().budgetTokens(10000L).build()))
    .build();
```

### 思考显示设置 (Thinking Display Setting)

默认情况下，响应中会返回完整的思考输出。你可以通过 `display` 参数控制这一点，以降低 token 成本：

* **`SUMMARIZED`** —— Claude 仍会完整思考，但返回的是精简摘要而不是原始思维链。这能减少输出 token，同时仍提供对推理过程的洞察。
* **`OMITTED`** —— 仍会执行思考，但会从响应中完全隐去，只返回一个密码学签名（多轮连续性需要它）。这是输出 token 成本最低的方式。

```java
import com.anthropic.models.messages.ThinkingConfigEnabled;
import com.anthropic.models.messages.ThinkingConfigAdaptive;

// Enabled thinking with summarized display
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .temperature(1.0)
    .maxTokens(16000)
    .thinkingEnabled(10000L, ThinkingConfigEnabled.Display.SUMMARIZED)
    .build();

// Enabled thinking with omitted display
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .temperature(1.0)
    .maxTokens(16000)
    .thinkingEnabled(10000L, ThinkingConfigEnabled.Display.OMITTED)
    .build();

// Adaptive thinking with summarized display
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .temperature(1.0)
    .maxTokens(16000)
    .thinkingAdaptive(ThinkingConfigAdaptive.Display.SUMMARIZED)
    .build();
```

> **注意**：display 设置不会影响最终答案的质量——无论设置如何，Claude 执行的思考量都相同。它只控制返回的思考内容。

### 非流式示例 (Non-streaming Example)

```java
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .temperature(1.0)
    .maxTokens(16000)
    .thinkingEnabled(10000L)
    .build();

ChatResponse response = chatModel.call(
    new Prompt("Are there an infinite number of prime numbers such that n mod 4 == 3?", options));

// The response contains multiple generations:
// - ThinkingBlock generations (with "signature" in metadata)
// - TextBlock generations (with the final answer)
for (Generation generation : response.getResults()) {
    AssistantMessage message = generation.getOutput();
    if (message.getMetadata().containsKey("signature")) {
        // This is a thinking block - contains Claude's reasoning
        System.out.println("Thinking: " + message.getText());
        System.out.println("Signature: " + message.getMetadata().get("signature"));
    }
    else if (message.getMetadata().containsKey("data")) {
        // This is a redacted thinking block (safety-redacted reasoning)
        System.out.println("Redacted thinking data: " + message.getMetadata().get("data"));
    }
    else if (message.getText() != null && !message.getText().isBlank()) {
        // This is the final text response
        System.out.println("Answer: " + message.getText());
    }
}
```

### 流式示例 (Streaming Example)

思考在流式模式下得到完整支持。思考增量（thinking delta）与签名增量（signature delta）会在到达时发出：

```java
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .temperature(1.0)
    .maxTokens(16000)
    .thinkingEnabled(10000L)
    .build();

Flux<ChatResponse> stream = chatModel.stream(
    new Prompt("Are there an infinite number of prime numbers such that n mod 4 == 3?", options));

stream.subscribe(response -> {
    Generation generation = response.getResult();
    AssistantMessage message = generation.getOutput();

    if (message.getMetadata().containsKey(AnthropicChatModel.THINKING_METADATA_KEY)) {
        // Thinking delta — getText() returns null so thinking does not mix into the
        // answer; the incremental thinking text is in the THINKING_TEXT_METADATA_KEY.
        System.out.print(message.getMetadata().get(AnthropicChatModel.THINKING_TEXT_METADATA_KEY));
    }
    else if (message.getMetadata().containsKey("signature")) {
        // Thinking block signature (emitted at end of thinking)
        System.out.println("\nSignature: " + message.getMetadata().get("signature"));
    }
    else if (message.getText() != null) {
        // Final text content
        System.out.print(message.getText());
    }
});
```

### 响应结构 (Response Structure)

当启用思考时，响应会包含不同类型的内容：

| 内容类型 (Content Type) | 元数据键 (Metadata Key) | 说明 (Description) |
| --- | --- | --- |
| **思考块 (Thinking Block)** | `signature` | Claude 的推理文本，附带密码学签名。在同步模式下，思考文本位于 `getText()`，签名位于 `getMetadata().get("signature")`。 |
| **已隐去的思考 (Redacted Thinking)** | `data` | 因安全原因被隐去的推理。只包含一个 `data` 标记，没有可见文本。 |
| **签名（流式）(Signature (streaming))** | `signature` | 在流式模式下，签名会在思考块结束时作为独立的增量到达。 |
| **思考增量（流式）(Thinking Delta (streaming))** | `THINKING_METADATA_KEY`、`THINKING_TEXT_METADATA_KEY` | 流式过程中的增量思考片段。`THINKING_METADATA_KEY`（`"thinking"`）被置为 `true`，`THINKING_TEXT_METADATA_KEY`（`"thinkingText"`）保存增量思考文本。这些块上 `getText()` 返回 null，因此思考内容不会被聚合进答案文本；在聚合后的响应上也可通过 `AnthropicAssistantMessage.getThinkingContents()` 获取完整思考文本。 |
| **文本块 (Text Block)** | _(无)_ | `getText()` 中的最终答案文本。 |

### 结合工具调用进行思考 (Thinking with Tool Calls)

当启用思考且 Claude 决定调用工具时，该响应中的思考块会被自动保留，并在后续请求中与工具结果一起回放。这是 Anthropic API 的要求——在回放中省略思考块会导致 API 错误。

无需任何特殊配置。无论你使用自动管理的工具循环（`ChatClient` 配合 `ToolCallingAdvisor`），还是通过 `ToolCallingManager` 手动驱动循环，Spring AI 都会透明地处理回放。

## 多模态支持 (Multi-Modal Support)

Anthropic SDK 模块支持多模态输入，允许你在提示词中同时发送图像、PDF 文档与文本。

### 图像输入 (Image Input)

使用 `Media` 类把图像发送给 Claude 进行分析：

```java
var imageResource = new ClassPathResource("/test-image.png");

var userMessage = UserMessage.builder()
    .text("What do you see in this image?")
    .media(List.of(new Media(MimeTypeUtils.IMAGE_PNG, imageResource)))
    .build();

ChatResponse response = chatModel.call(new Prompt(List.of(userMessage)));
```

支持的图像格式：PNG、JPEG、GIF、WebP。图像可以通过以下方式提供：

* 字节数组（会自动进行 base64 编码）
* HTTPS URL（直接传给 API）

### PDF 文档输入 (PDF Document Input)

发送 PDF 文档供 Claude 分析：

```java
var pdfResource = new ClassPathResource("/document.pdf");

var userMessage = UserMessage.builder()
    .text("Please summarize this document.")
    .media(List.of(new Media(new MimeType("application", "pdf"), pdfResource)))
    .build();

ChatResponse response = chatModel.call(new Prompt(List.of(userMessage)));
```

### 多个媒体项 (Multiple Media Items)

你可以在单条消息中包含多张图像或文档：

```java
var userMessage = UserMessage.builder()
    .text("Compare these two images.")
    .media(List.of(
        new Media(MimeTypeUtils.IMAGE_PNG, image1Resource),
        new Media(MimeTypeUtils.IMAGE_PNG, image2Resource)))
    .build();
```

## 引用 (Citations)

Anthropic 的 [Citations API](https://docs.anthropic.com/en/docs/build-with-claude/citations) 允许 Claude 在生成响应时引用所提供文档的特定部分。当提示词中包含引用文档时，Claude 可以引用原始材料，并且引用元数据（字符范围、页码或内容块）会在响应元数据中返回。

引用有助于改善：

* **准确性验证（Accuracy verification）**：用户可以对照原始材料验证 Claude 的响应
* **透明度（Transparency）**：准确看到文档中哪些部分影响了响应
* **合规性（Compliance）**：满足受监管行业对来源标注的要求
* **信任（Trust）**：通过展示信息来自何处来建立信心

> **注意**：*支持的模型*
>
> 引用功能在 Claude 3.7 Sonnet 与 Claude 4 模型（Opus 与 Sonnet）上受支持。
>
> *文档类型*
>
> 支持三种引用文档类型：
>
> * **纯文本（Plain Text）**：文本内容，支持字符级引用
> * **PDF**：PDF 文档，支持页面级引用
> * **自定义内容（Custom Content）**：用户定义的内容块，支持块级引用

### 创建引用文档 (Creating Citation Documents)

使用 `AnthropicCitationDocument` 构建器创建可被引用的文档：

#### 纯文本文档 (Plain Text Documents)

```java
AnthropicCitationDocument document = AnthropicCitationDocument.builder()
    .plainText("The Eiffel Tower was completed in 1889 in Paris, France. " +
               "It stands 330 meters tall and was designed by Gustave Eiffel.")
    .title("Eiffel Tower Facts")
    .citationsEnabled(true)
    .build();
```

#### PDF 文档 (PDF Documents)

```java
// From file path
AnthropicCitationDocument document = AnthropicCitationDocument.builder()
    .pdfFile("path/to/document.pdf")
    .title("Technical Specification")
    .citationsEnabled(true)
    .build();

// From byte array
byte[] pdfBytes = loadPdfBytes();
AnthropicCitationDocument document = AnthropicCitationDocument.builder()
    .pdf(pdfBytes)
    .title("Product Manual")
    .citationsEnabled(true)
    .build();
```

#### 自定义内容块 (Custom Content Blocks)

如需对引用进行细粒度控制，可使用自定义内容块：

```java
AnthropicCitationDocument document = AnthropicCitationDocument.builder()
    .customContent(
        "The Great Wall of China is approximately 21,196 kilometers long.",
        "It was built over many centuries, starting in the 7th century BC.",
        "The wall was constructed to protect Chinese states from invasions."
    )
    .title("Great Wall Facts")
    .citationsEnabled(true)
    .build();
```

### 在请求中使用引用 (Using Citations in Requests)

在对话选项中包含引用文档：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "When was the Eiffel Tower built and how tall is it?",
        AnthropicChatOptions.builder()
            .model("claude-sonnet-4-20250514")
            .maxTokens(1024)
            .citationDocuments(document)
            .build()
    )
);
```

#### 多个文档 (Multiple Documents)

你可以提供多个文档供 Claude 引用：

```java
AnthropicCitationDocument parisDoc = AnthropicCitationDocument.builder()
    .plainText("Paris is the capital city of France with a population of 2.1 million.")
    .title("Paris Information")
    .citationsEnabled(true)
    .build();

AnthropicCitationDocument eiffelDoc = AnthropicCitationDocument.builder()
    .plainText("The Eiffel Tower was designed by Gustave Eiffel for the 1889 World's Fair.")
    .title("Eiffel Tower History")
    .citationsEnabled(true)
    .build();

ChatResponse response = chatModel.call(
    new Prompt(
        "What is the capital of France and who designed the Eiffel Tower?",
        AnthropicChatOptions.builder()
            .model("claude-sonnet-4-20250514")
            .citationDocuments(parisDoc, eiffelDoc)
            .build()
    )
);
```

### 缓存引用文档 (Caching Citation Documents)

引用文档会作为第一条用户消息的一部分发送，通常体积很大且在请求之间完全相同，因此天然适合提示词缓存。当启用的缓存策略不是 `NONE` 或 `TOOLS_ONLY` 时，缓存断点会放在最后一个引用文档块上。该断点覆盖请求中的所有文档，Anthropic 在后续发送相同文档的请求中会从缓存读取它们。

```java
AnthropicCitationDocument document = AnthropicCitationDocument.builder()
    .pdf(pdfBytes)
    .title("Annual Report")
    .citationsEnabled(true)
    .build();

AnthropicChatOptions options = AnthropicChatOptions.builder()
    .citationDocuments(document)
    .cacheOptions(AnthropicCacheOptions.builder()
        .strategy(AnthropicCacheStrategy.SYSTEM_ONLY)
        .build())
    .build();
```

文档断点使用 `MessageType.SYSTEM` 的 TTL，并占用每次请求允许的四个缓存断点之一。`TOOLS_ONLY` 不会缓存文档，因为若在文档块上设断点，也会把其前面的系统提示词一起缓存。

在多轮对话中，文档只附加到第一条用户消息，因此随着对话增长，已缓存的前缀保持稳定。

### 访问引用 (Accessing Citations)

引用会在响应元数据中返回：

```java
ChatResponse response = chatModel.call(prompt);

// Get citations from metadata
@SuppressWarnings("unchecked")
List<Citation> citations = (List<Citation>) response.getMetadata().get("citations");

// Optional: Get citation count directly from metadata
Integer citationCount = (Integer) response.getMetadata().get("citationCount");
System.out.println("Total citations: " + citationCount);

// Process each citation
for (Citation citation : citations) {
    System.out.println("Document: " + citation.getDocumentTitle());
    System.out.println("Location: " + citation.getLocationDescription());
    System.out.println("Cited text: " + citation.getCitedText());
    System.out.println("Document index: " + citation.getDocumentIndex());
    System.out.println();
}
```

### 引用类型 (Citation Types)

引用所包含的位置信息因文档类型而异：

#### 字符位置（纯文本）(Character Location (Plain Text))

对于纯文本文档，引用会包含字符索引：

```java
Citation citation = citations.get(0);
if (citation.getType() == Citation.LocationType.CHAR_LOCATION) {
    int start = citation.getStartCharIndex();
    int end = citation.getEndCharIndex();
    String text = citation.getCitedText();
    System.out.println("Characters " + start + "-" + end + ": " + text);
}
```

#### 页面位置（PDF）(Page Location (PDF))

对于 PDF 文档，引用会包含页码：

```java
Citation citation = citations.get(0);
if (citation.getType() == Citation.LocationType.PAGE_LOCATION) {
    int startPage = citation.getStartPageNumber();
    int endPage = citation.getEndPageNumber();
    System.out.println("Pages " + startPage + "-" + endPage);
}
```

#### 内容块位置（自定义内容）(Content Block Location (Custom Content))

对于自定义内容，引用会指向特定的内容块：

```java
Citation citation = citations.get(0);
if (citation.getType() == Citation.LocationType.CONTENT_BLOCK_LOCATION) {
    int startBlock = citation.getStartBlockIndex();
    int endBlock = citation.getEndBlockIndex();
    System.out.println("Content blocks " + startBlock + "-" + endBlock);
}
```

### 完整示例 (Complete Example)

下面是一个演示引用用法的完整示例：

```java
// Create a citation document
AnthropicCitationDocument document = AnthropicCitationDocument.builder()
    .plainText("Spring AI is an application framework for AI engineering. " +
               "It provides a Spring-friendly API for developing AI applications. " +
               "The framework includes abstractions for chat models, embedding models, " +
               "and vector databases.")
    .title("Spring AI Overview")
    .citationsEnabled(true)
    .build();

// Call the model with the document
ChatResponse response = chatModel.call(
    new Prompt(
        "What is Spring AI?",
        AnthropicChatOptions.builder()
            .model("claude-sonnet-4-20250514")
            .maxTokens(1024)
            .citationDocuments(document)
            .build()
    )
);

// Display the response
System.out.println("Response: " + response.getResult().getOutput().getText());
System.out.println("\nCitations:");

// Process citations
List<Citation> citations = (List<Citation>) response.getMetadata().get("citations");

if (citations != null && !citations.isEmpty()) {
    for (int i = 0; i < citations.size(); i++) {
        Citation citation = citations.get(i);
        System.out.println("\n[" + (i + 1) + "] " + citation.getDocumentTitle());
        System.out.println("    Location: " + citation.getLocationDescription());
        System.out.println("    Text: " + citation.getCitedText());
    }
} else {
    System.out.println("No citations were provided in the response.");
}
```

### 最佳实践 (Best Practices)

1. **使用描述性标题**：为引用文档提供有意义的标题，帮助用户在引用中识别来源。
2. **检查 null 引用**：并非所有响应都会包含引用，因此在访问引用元数据前务必先校验其存在。
3. **考虑文档大小**：文档越大提供的上下文越多，但也会消耗更多输入 token，并可能影响响应时间。
4. **利用多文档**：当回答涉及多个来源的问题时，应在一次请求中提供所有相关文档，而不是发起多次调用。
5. **使用合适的文档类型**：简单内容用纯文本，已有文档用 PDF，需要对引用粒度进行细粒度控制时使用自定义内容块。

### 引用文档选项 (Citation Document Options)

#### Context 字段 (Context Field)

可选地为文档提供不会出现在引用中、但可引导 Claude 理解的上下文：

```java
AnthropicCitationDocument document = AnthropicCitationDocument.builder()
    .plainText("...")
    .title("Legal Contract")
    .context("This is a merger agreement dated January 2024 between Company A and Company B")
    .build();
```

#### 控制引用 (Controlling Citations)

默认情况下，所有文档都会禁用引用（opt-in 行为）。要启用引用，需显式设置 `citationsEnabled(true)`：

```java
AnthropicCitationDocument document = AnthropicCitationDocument.builder()
    .plainText("The Eiffel Tower was completed in 1889...")
    .title("Historical Facts")
    .citationsEnabled(true)  // Explicitly enable citations for this document
    .build();
```

你也可以提供不带引用的文档，仅作为背景上下文：

```java
AnthropicCitationDocument backgroundDoc = AnthropicCitationDocument.builder()
    .plainText("Background information about the industry...")
    .title("Context Document")
    // citationsEnabled defaults to false - Claude will use this but not cite it
    .build();
```

> **注意**：Anthropic 要求同一请求中所有文档的引用设置保持一致。你不能在同一个请求中混用启用引用与禁用引用的文档。

## 提示词缓存 (Prompt Caching)

Anthropic 的 [Prompt Caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching) 通过跨 API 调用缓存重复上下文来降低成本与延迟。Anthropic SDK 模块支持提示词缓存，可配置策略、TTL 以及按消息类型进行设置。

### 缓存策略 (Caching Strategies)

可通过 `AnthropicCacheStrategy` 使用五种缓存策略：

| 策略 (Strategy) | 说明 (Description) |
| --- | --- |
| `NONE` | 不缓存（默认）。不添加任何缓存控制头。 |
| `SYSTEM_ONLY` | 缓存系统消息内容与引用文档。最多使用 2 个缓存断点。 |
| `TOOLS_ONLY` | 仅缓存工具定义。使用 1 个缓存断点。 |
| `SYSTEM_AND_TOOLS` | 缓存系统消息、工具定义与引用文档。最多使用 3 个缓存断点。 |
| `CONVERSATION_HISTORY` | 缓存系统消息、工具定义、引用文档以及对话消息。最多使用 4 个缓存断点。 |

> **注意**：Anthropic 每次请求最多允许 4 个缓存断点。实现会跟踪断点使用情况，一旦达到上限就停止添加缓存控制。

### 基本用法 (Basic Usage)

```java
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .maxTokens(1024)
    .cacheOptions(AnthropicCacheOptions.builder()
        .strategy(AnthropicCacheStrategy.SYSTEM_ONLY)
        .build())
    .build();

ChatResponse response = chatModel.call(
    new Prompt(List.of(
        new SystemMessage("You are an expert assistant with deep domain knowledge..."),
        new UserMessage("What is the capital of France?")),
        options));
```

### 缓存配置选项 (Cache Configuration Options)

`AnthropicCacheOptions` 提供对缓存行为的细粒度控制：

```java
var cacheOptions = AnthropicCacheOptions.builder()
    .strategy(AnthropicCacheStrategy.SYSTEM_AND_TOOLS)
    .messageTypeTtl(MessageType.SYSTEM, AnthropicCacheTtl.ONE_HOUR)     // 1 hour TTL
    .messageTypeMinContentLength(MessageType.SYSTEM, 100)                   // Min 100 chars
    .multiBlockSystemCaching(true)                                          // Per-block caching
    .build();
```

| 选项 (Option) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `strategy` | 要使用的缓存策略。 | `NONE` |
| `messageTypeTtl` | 按消息类型设置的 TTL。可用值：`FIVE_MINUTES`、`ONE_HOUR`。 | 所有类型均为 `FIVE_MINUTES` |
| `messageTypeMinContentLength` | 缓存某类消息前所需的最小内容长度。 | `1` |
| `contentLengthFunction` | 用于计算内容长度的自定义函数（例如按 token 计数）。 | `String::length` |
| `multiBlockSystemCaching` | 当为 `true` 时，每条系统消息都会成为独立的可缓存块；缓存控制应用于倒数第二个块（静态前缀模式）。当为 `false` 时，所有系统消息会被合并为一个块。 | `false` |
| `cacheToolResults` | 当为 `true` 时，会在请求的最后一条工具结果消息上放置缓存断点，从而在多个工具调用轮次之间缓存工具输出。与 `CONVERSATION_HISTORY` 一起使用时生效。 | `false` |

### 缓存工具结果 (Caching Tool Results)

当某一轮触发工具调用时，每一轮都会追加一条 assistant 的 `tool_use` 消息和一条 user 的 `tool_result` 消息，并且每轮都会把不断增长的历史发回给 Anthropic。默认情况下 `CONVERSATION_HISTORY` 断点落在最后一条用户消息上，因此在它之后追加的工具结果会落在所有断点之外，每轮都会被当作未缓存输入计费。当工具输出很大时，这会造成浪费。

启用 `cacheToolResults` 可在请求的最后一个工具结果块上放置断点。下一轮 Anthropic 会从缓存读取上一轮的工具结果，而不是重新处理它们：

```java
var cacheOptions = AnthropicCacheOptions.builder()
    .strategy(AnthropicCacheStrategy.CONVERSATION_HISTORY)
    .cacheToolResults(true)
    .build();
```

断点每轮都会移动到最新的工具结果上，因此前几轮的工具输出从缓存读取，而最新的则被写入。这会额外消耗一个缓存断点（Anthropic 每次请求最多允许四个），在 `CONVERSATION_HISTORY` 下仍为工具、系统与最后一条用户消息断点留出空间。如果同时存在引用文档，则会有五个断点竞争四个位置，此时会丢弃工具定义断点。但这并不影响缓存，因为工具定义在请求中位于系统提示词之前，已被系统断点覆盖。TTL 与最小内容长度可通过 `messageTypeTtl(MessageType.TOOL, ...)` 与 `messageTypeMinContentLength(MessageType.TOOL, ...)` 配置。

### 多块系统缓存 (Multi-Block System Caching)

当你同时拥有静态系统提示词与动态指令时，可使用多块系统缓存，只缓存静态部分：

```java
var cacheOptions = AnthropicCacheOptions.builder()
    .strategy(AnthropicCacheStrategy.SYSTEM_ONLY)
    .multiBlockSystemCaching(true)
    .build();

ChatResponse response = chatModel.call(
    new Prompt(List.of(
        new SystemMessage("You are an expert knowledge base assistant..."),  // Static (cached)
        new SystemMessage("Today's date is 2025-02-23. User timezone: PST"), // Dynamic
        new UserMessage("What are the latest updates?")),
        AnthropicChatOptions.builder()
            .model("claude-sonnet-4-20250514")
            .cacheOptions(cacheOptions)
            .build()));
```

### Spring Boot 配置 (Spring Boot Configuration)

通过 `application.properties` 或 `application.yml` 配置提示词缓存：

```properties
spring.ai.anthropic.chat.cache-options.strategy=SYSTEM_AND_TOOLS
spring.ai.anthropic.chat.cache-options.multi-block-system-caching=true
```

### 访问缓存 token 用量 (Accessing Cache Token Usage)

缓存 token 指标可通过原生 SDK 的 `Usage` 对象获取：

```java
ChatResponse response = chatModel.call(prompt);

com.anthropic.models.messages.Usage sdkUsage =
    (com.anthropic.models.messages.Usage) response.getMetadata().getUsage().getNativeUsage();
long cacheCreation = sdkUsage.cacheCreationInputTokens().orElse(0L);
long cacheRead = sdkUsage.cacheReadInputTokens().orElse(0L);

System.out.println("Cache creation tokens: " + cacheCreation);
System.out.println("Cache read tokens: " + cacheRead);
```

在第一次请求时，`cacheCreationInputTokens` 将非零（写入缓存的 token）。在后续使用相同缓存前缀的请求中，`cacheReadInputTokens` 将非零（以更低成本从缓存读取的 token）。

### 对话历史缓存 (Conversation History Caching)

`CONVERSATION_HISTORY` 策略会缓存整个对话上下文，包括系统消息、工具定义以及最后一条用户消息。这对于多轮对话很有用，否则不断增长的上下文会在每次请求时被重新处理：

```java
var cacheOptions = AnthropicCacheOptions.builder()
    .strategy(AnthropicCacheStrategy.CONVERSATION_HISTORY)
    .build();

var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-20250514")
    .cacheOptions(cacheOptions)
    .build();

// First turn
ChatResponse response1 = chatModel.call(
    new Prompt(List.of(
        new SystemMessage("You are a helpful assistant."),
        new UserMessage("What is machine learning?")),
        options));

// Second turn - previous context is cached
ChatResponse response2 = chatModel.call(
    new Prompt(List.of(
        new SystemMessage("You are a helpful assistant."),
        new UserMessage("What is machine learning?"),
        new AssistantMessage(response1.getResult().getOutput().getText()),
        new UserMessage("Can you give me an example?")),
        options));
```

## 结构化输出 (Structured Output)

结构化输出会约束 Claude 生成符合 JSON schema 的响应。Anthropic SDK 模块还支持 Anthropic 的 effort 控制，用于在响应质量与速度之间权衡。

> **注意**：*模型要求*
>
> 结构化输出与 effort 控制需要 `claude-sonnet-4-6` 或更新版本。像 `claude-sonnet-4-20250514` 这样的旧模型不支持这些特性。
>
> *Schema 要求*
>
> 使用 JSON schema 输出时，Anthropic 要求 schema 中所有对象类型都带有 `"additionalProperties": false`。

### JSON Schema 输出 (JSON Schema Output)

使用 `outputSchema` 便捷方法将 Claude 的响应约束到特定 JSON schema：

```java
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-6")
    .outputSchema("""
        {
            "type": "object",
            "properties": {
                "name": {"type": "string"},
                "capital": {"type": "string"},
                "population": {"type": "integer"}
            },
            "required": ["name", "capital"],
            "additionalProperties": false
        }
        """)
    .build();

ChatResponse response = chatModel.call(new Prompt("Tell me about France.", options));
// Response text will be valid JSON conforming to the schema
```

### Effort 控制 (Effort Control)

控制 Claude 在响应上投入多少计算量。effort 越低响应越快越便宜；effort 越高推理越充分。

| Effort 级别 (Effort Level) | 说明 (Description) |
| --- | --- |
| `LOW` | 快速简洁的响应，推理最少 |
| `MEDIUM` | 在速度与充分性之间取得平衡 |
| `HIGH` | 更充分的推理与更详细的响应 |
| `MAX` | 最大计算量，以获得尽可能充分的响应 |

```java
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-6")
    .effort(OutputConfig.Effort.LOW)
    .build();

ChatResponse response = chatModel.call(new Prompt("What is the capital of France?", options));
```

### 组合 Schema 与 Effort (Combined Schema and Effort)

你可以把 JSON schema 输出与 effort 控制组合使用：

```java
var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-6")
    .outputSchema("""
        {
            "type": "object",
            "properties": {
                "answer": {"type": "integer"},
                "explanation": {"type": "string"}
            },
            "required": ["answer", "explanation"],
            "additionalProperties": false
        }
        """)
    .effort(OutputConfig.Effort.HIGH)
    .build();

ChatResponse response = chatModel.call(
    new Prompt("What is 15 * 23? Show your reasoning.", options));
```

### 直接使用 OutputConfig (Direct OutputConfig)

如需完全控制，可直接使用 SDK 的 `OutputConfig`：

```java
import com.anthropic.models.messages.OutputConfig;
import com.anthropic.models.messages.JsonOutputFormat;
import com.anthropic.core.JsonValue;

var outputConfig = OutputConfig.builder()
    .effort(OutputConfig.Effort.HIGH)
    .format(JsonOutputFormat.builder()
        .schema(JsonOutputFormat.Schema.builder()
            .putAdditionalProperty("type", JsonValue.from("object"))
            .putAdditionalProperty("properties", JsonValue.from(Map.of(
                "name", Map.of("type", "string"))))
            .putAdditionalProperty("additionalProperties", JsonValue.from(false))
            .build())
        .build())
    .build();

var options = AnthropicChatOptions.builder()
    .model("claude-sonnet-4-6")
    .outputConfig(outputConfig)
    .build();

ChatResponse response = chatModel.call(new Prompt("Tell me about France.", options));
```

### StructuredOutputChatOptions 接口 (StructuredOutputChatOptions Interface)

`AnthropicChatOptions` 实现了 `StructuredOutputChatOptions` 接口，该接口提供可移植的 `getOutputSchema()` 方法。这使得结构化输出可以与 Spring AI 的通用结构化输出基础设施配合工作。

## 服务层级 (Service Tier)

Anthropic 提供了不同的[服务层级 (service tiers)](https://docs.claude.com/en/api/service-tiers)，用于控制 API 请求的容量路由。你可以使用 `AnthropicServiceTier.AUTO` 在有优先级容量时机会性地使用它（更低延迟），或使用 `STANDARD_ONLY` 始终使用标准容量。

通过 Spring Boot 属性：

```properties
spring.ai.anthropic.chat.service-tier=auto
```

或以编程方式按请求设置：

```java
var options = AnthropicChatOptions.builder()
    .serviceTier(AnthropicServiceTier.AUTO)
    .build();

ChatResponse response = chatModel.call(new Prompt("Hello", options));
```

## 按请求的 HTTP 头 (Per-Request HTTP Headers)

Anthropic SDK 模块支持按请求的 HTTP 头，它们会被注入到各个 API 调用中。这与 `customHeaders` 不同（后者在客户端级别对所有请求设置）。

按请求的头适用于：

* **请求追踪（Request tracking）**：为每个请求添加关联 ID 或追踪头
* **Beta API 访问（Beta API access）**：为特定请求添加 beta 特性头
* **路由（Routing）**：为负载均衡添加路由或优先级头

```java
var options = AnthropicChatOptions.builder()
    .httpHeaders(Map.of(
        "X-Request-Id", "req-12345",
        "X-Custom-Tracking", "my-tracking-value"))
    .build();

ChatResponse response = chatModel.call(new Prompt("Hello", options));
```

> **注意**：`httpHeaders` 是按请求设置的，通过 `MessageCreateParams.putAdditionalHeader()` 完成。它们不会影响其他请求。对于应当应用于所有请求的头，请改用 `customHeaders`。

## 示例控制器 (Sample Controller)

下面是一个简单的 `@RestController` 类示例，它使用对话模型进行文本生成：

```java
@RestController
public class ChatController {

    private final AnthropicChatModel chatModel;

    public ChatController() {
        var options = AnthropicChatOptions.builder()
            .model("claude-sonnet-4-20250514")
            .maxTokens(1024)
            .apiKey(System.getenv("ANTHROPIC_API_KEY"))
            .build();
        this.chatModel = AnthropicChatModel.builder()
            .options(options)
            .build();
    }

    @GetMapping("/ai/generate")
    public Map<String, String> generate(
            @RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        return Map.of("generation", chatModel.call(message));
    }

    @GetMapping("/ai/generateStream")
    public Flux<ChatResponse> generateStream(
            @RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        Prompt prompt = new Prompt(new UserMessage(message));
        return chatModel.stream(prompt);
    }
}
```

## 访问原始响应 (Accessing the Raw Response)

完整的 Anthropic SDK `Message` 对象可在响应元数据中通过 `"anthropic-response"` 键获得。这样就能访问 Spring AI 抽象未显式映射的任何字段：

```java
ChatResponse response = chatModel.call(new Prompt("Hello"));

com.anthropic.models.messages.Message rawMessage =
    (com.anthropic.models.messages.Message) response.getMetadata().get("anthropic-response");

// Access native SDK fields
rawMessage.stopReason();    // Optional<StopReason>
rawMessage.content();       // List<ContentBlock>
rawMessage.usage();         // Usage with cache token details
```

> **注意**：原始响应仅在同步调用中可用。流式响应不包含它。

## 技能 (Skills)

Anthropic 的 [Skills API](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) 通过专门的、预打包的文档生成能力扩展了 Claude 的能力。技能（Skills）让 Claude 能够创建真正可下载的文件——Excel 电子表格、PowerPoint 演示文稿、Word 文档与 PDF——而不只是描述这些文档可能包含的内容。

> **注意**：*支持的模型*
>
> 技能在 Claude Sonnet 4、Claude Sonnet 4.5、Claude Opus 4 及更新模型上受支持。
>
> *要求*
>
> * 技能需要代码执行能力（配置技能时 Spring AI 会自动启用）
> * 每次请求最多 8 个技能
> * 生成的文件可通过 Files API 在 24 小时内下载

### 预置的 Anthropic 技能 (Pre-built Anthropic Skills)

Spring AI 通过 `AnthropicSkill` 枚举提供了对 Anthropic 预置技能的类型安全访问：

| 技能 (Skill) | 说明 (Description) | 生成的文件类型 (Generated File Type) |
| --- | --- | --- |
| `XLSX` | Excel 电子表格生成与操作 | `.xlsx`（Microsoft Excel） |
| `PPTX` | PowerPoint 演示文稿创建 | `.pptx`（Microsoft PowerPoint） |
| `DOCX` | Word 文档生成 | `.docx`（Microsoft Word） |
| `PDF` | PDF 文档创建 | `.pdf`（Portable Document Format） |

### 基本用法 (Basic Usage)

通过把技能添加到 `AnthropicChatOptions` 来启用：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Create an Excel spreadsheet with Q1 2025 sales data. " +
        "Include columns for Month, Revenue, and Expenses with 3 rows of sample data.",
        AnthropicChatOptions.builder()
            .model(Model.CLAUDE_SONNET_4_5)
            .maxTokens(4096)
            .skill(AnthropicSkill.XLSX)
            .build()
    )
);

// Claude will generate an actual Excel file
String responseText = response.getResult().getOutput().getText();
System.out.println(responseText);
// Output: "I've created an Excel spreadsheet with your Q1 2025 sales data..."
```

### 多个技能 (Multiple Skills)

你可以在单次请求中启用多个技能（最多 8 个）：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Create a sales report with both an Excel file containing the raw data " +
        "and a PowerPoint presentation summarizing the key findings.",
        AnthropicChatOptions.builder()
            .model(Model.CLAUDE_SONNET_4_5)
            .maxTokens(8192)
            .skill(AnthropicSkill.XLSX)
            .skill(AnthropicSkill.PPTX)
            .build()
    )
);
```

### 使用 AnthropicSkillContainer 进行高级配置 (Using AnthropicSkillContainer for Advanced Configuration)

如需对技能类型与版本进行更强的控制，可直接使用 `AnthropicSkillContainer`：

```java
AnthropicSkillContainer container = AnthropicSkillContainer.builder()
    .skill(AnthropicSkill.XLSX)
    .skill(AnthropicSkill.PPTX, "20251013") // Specific version
    .build();

ChatResponse response = chatModel.call(
    new Prompt(
        "Generate the quarterly report",
        AnthropicChatOptions.builder()
            .model(Model.CLAUDE_SONNET_4_5)
            .maxTokens(4096)
            .skillContainer(container)
            .build()
    )
);
```

### 下载生成的文件 (Downloading Generated Files)

当 Claude 使用技能生成文件时，响应中会包含文件 ID，可用于通过 Files API 下载实际文件。Spring AI 提供了 `AnthropicSkillsResponseHelper` 工具类，用于提取文件 ID 并下载文件。

#### 提取文件 ID (Extracting File IDs)

```java
import org.springframework.ai.anthropic.AnthropicSkillsResponseHelper;

ChatResponse response = chatModel.call(prompt);

// Extract all file IDs from the response
List<String> fileIds = AnthropicSkillsResponseHelper.extractFileIds(response);

for (String fileId : fileIds) {
    System.out.println("Generated file ID: " + fileId);
}
```

#### 下载所有文件 (Downloading All Files)

`AnthropicSkillsResponseHelper` 提供一个便捷方法，可一次下载所有生成的文件。这需要 `AnthropicClient` 实例（与创建对话模型所用的同一个）：

```java
import com.anthropic.client.AnthropicClient;

@Autowired
private AnthropicClient anthropicClient;

// Download all files to a target directory
Path targetDir = Path.of("generated-files");
Files.createDirectories(targetDir);

List<Path> savedFiles = AnthropicSkillsResponseHelper.downloadAllFiles(
        response, anthropicClient, targetDir);

for (Path file : savedFiles) {
    System.out.println("Downloaded: " + file.getFileName() +
                       " (" + Files.size(file) + " bytes)");
}
```

#### 提取容器 ID (Extracting Container ID)

对于涉及技能的的多轮对话，你可以提取容器 ID 以便复用：

```java
String containerId = AnthropicSkillsResponseHelper.extractContainerId(response);

if (containerId != null) {
    System.out.println("Container ID for reuse: " + containerId);
}
```

### 完整示例 (Complete Example)

下面是一个展示技能用法与文件下载的完整示例：

```java
@Service
public class DocumentGenerationService {

    private final AnthropicChatModel chatModel;
    private final AnthropicClient anthropicClient;

    public DocumentGenerationService(AnthropicChatModel chatModel,
                                     AnthropicClient anthropicClient) {
        this.chatModel = chatModel;
        this.anthropicClient = anthropicClient;
    }

    public Path generateSalesReport(String quarter, Path outputDir) throws IOException {
        // Generate Excel report using Skills
        ChatResponse response = chatModel.call(
            new Prompt(
                "Create an Excel spreadsheet with " + quarter + " sales data. " +
                "Include Month, Revenue, Expenses, and Profit columns.",
                AnthropicChatOptions.builder()
                    .model(Model.CLAUDE_SONNET_4_5)
                    .maxTokens(4096)
                    .skill(AnthropicSkill.XLSX)
                    .build()
            )
        );

        // Extract file IDs from the response
        List<String> fileIds = AnthropicSkillsResponseHelper.extractFileIds(response);

        if (fileIds.isEmpty()) {
            throw new RuntimeException("No file was generated");
        }

        // Download all generated files
        List<Path> savedFiles = AnthropicSkillsResponseHelper.downloadAllFiles(
                response, anthropicClient, outputDir);

        return savedFiles.get(0);
    }
}
```

### 最佳实践 (Best Practices)

1. **使用合适的模型**：技能在 Claude Sonnet 4 及更新模型上效果最好。请确保使用受支持的模型。

2. **设置足够的 max tokens**：文档生成可能需要大量 token。复杂文档请使用 `maxTokens(4096)` 或更高值。

3. **提示词要具体**：对文档结构、内容与格式提供清晰、详细的指令。

4. **及时处理文件下载**：生成的文件在 24 小时后过期。请在生成后尽快下载。

5. **检查文件 ID**：在尝试下载前务必确认返回了文件 ID。某些提示词可能只得到文本响应而没有生成文件。

6. **使用防御性错误处理**：把文件操作包裹在 try-catch 块中，以优雅地处理网络问题或已过期文件。

```java
List<String> fileIds = AnthropicSkillsResponseHelper.extractFileIds(response);

if (fileIds.isEmpty()) {
    // Claude may have responded with text instead of generating a file
    String text = response.getResult().getOutput().getText();
    log.warn("No files generated. Response: {}", text);
    return;
}

try {
    List<Path> files = AnthropicSkillsResponseHelper.downloadAllFiles(
            response, anthropicClient, targetDir);
    // Process files...
} catch (IOException e) {
    log.error("Failed to download file: {}", e.getMessage());
}
```

## Web 搜索 (Web Search)

Anthropic 的 [Web Search](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/web-search) 工具允许 Claude 在对话中搜索 Web，并使用结果生成带引用的响应。

> **注意**：
> * Web 搜索是内置的服务端工具——不需要外部工具回调
> * Web 搜索结果会自动包含带 URL 的引用
> * 你可以在同一请求中把 Web 搜索与其他工具（函数调用、代码执行、技能）组合使用

### 基本用法 (Basic Usage)

通过向对话选项添加 `AnthropicWebSearchTool` 来启用 Web 搜索：

```java
var webSearch = AnthropicWebSearchTool.builder().build();

ChatResponse response = chatModel.call(
    new Prompt("What is the latest released version of Spring AI?",
        AnthropicChatOptions.builder()
            .webSearchTool(webSearch)
            .build()));

String answer = response.getResult().getOutput().getText();
```

### 配置选项 (Configuration Options)

| 选项 (Option) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `maxUses` | Claude 每次请求可执行的最大 Web 搜索次数 | `-` |
| `allowedDomains` | 只允许从这些域名返回搜索结果 | `-` |
| `blockedDomains` | 从搜索结果中排除这些域名 | `-` |
| `userLocation` | 用于本地化结果的近似用户位置（城市、国家、区域、时区） | `-` |

### 域名过滤 (Domain Filtering)

限制或排除搜索结果中的特定域名：

```java
var webSearch = AnthropicWebSearchTool.builder()
    .allowedDomains(List.of("docs.spring.io", "github.com"))
    .blockedDomains(List.of("example.com"))
    .maxUses(5)
    .build();
```

### 用户位置 (User Location)

提供近似位置以本地化搜索结果：

```java
var webSearch = AnthropicWebSearchTool.builder()
    .userLocation("San Francisco", "US", "California", "America/Los_Angeles")
    .build();
```

### 访问 Web 搜索结果 (Accessing Web Search Results)

Web 搜索结果与引用可在响应元数据中获得：

```java
ChatResponse response = chatModel.call(
    new Prompt("What happened in tech news today?",
        AnthropicChatOptions.builder()
            .webSearchTool(AnthropicWebSearchTool.builder().build())
            .build()));

// Get web search results
@SuppressWarnings("unchecked")
List<AnthropicWebSearchResult> results =
    (List<AnthropicWebSearchResult>) response.getMetadata().get("web-search-results");

if (results != null) {
    for (AnthropicWebSearchResult result : results) {
        System.out.println("Title: " + result.title());
        System.out.println("URL: " + result.url());
        System.out.println("Page age: " + result.pageAge());
    }
}

// Get web search citations
@SuppressWarnings("unchecked")
List<Citation> citations =
    (List<Citation>) response.getMetadata().get("citations");

if (citations != null) {
    for (Citation citation : citations) {
        if (citation.getType() == Citation.LocationType.WEB_SEARCH_RESULT_LOCATION) {
            System.out.println("Source: " + citation.getUrl());
            System.out.println("Title: " + citation.getDocumentTitle());
            System.out.println("Cited text: " + citation.getCitedText());
        }
    }
}
```

### Spring Boot 配置 (Spring Boot Configuration)

通过 `application.properties` 或 `application.yml` 配置 Web 搜索：

```properties
spring.ai.anthropic.chat.web-search-tool.max-uses=5
spring.ai.anthropic.chat.web-search-tool.allowed-domains=docs.spring.io,github.com
spring.ai.anthropic.chat.web-search-tool.user-location.city=San Francisco
spring.ai.anthropic.chat.web-search-tool.user-location.country=US
```

## 可观测性 (Observability)

对每一次 Anthropic 调用，Spring AI 都会在两个层次发出 Micrometer observation：

* **对话模型层（Chat-model layer）**：一个 `gen_ai.client.operation` observation 包裹每次对 `AnthropicChatModel.call(...)` 或 `.stream(...)` 的调用，携带请求参数、响应元数据与 token 用量。完整的标签与指标集合请参见 [[106 Observability|可观测性参考 (observability reference)]]。
* **HTTP 层（HTTP layer）**：一个 `okhttp.requests` observation 包裹每次对 Anthropic API 的 HTTP 尝试，携带 HTTP 方法、URI、状态码与异常标签。每个请求还会在线路上向下游服务（AI 网关、兼容 OpenAI 的推理服务、代理）传播 `traceparent`。

对于 `call(...)` 与 `stream(...)`，`okhttp.requests` observation 都嵌套在 `gen_ai.client.operation` observation 之下，因此发送给 Anthropic 的 `traceparent` 会携带调用方的 trace。唯一的例外是通过 `AnthropicChatModel.builder().anthropicClientAsync(...)` 设置自己的异步客户端进行流式调用：Spring AI 会继续使用该客户端，但其 HTTP observation 不会嵌套在对话模型 observation 之下。

Anthropic Java SDK 也可以发出自己的 OpenTelemetry span。Spring AI 在它构建的客户端中会关闭这些 span，因为上面的 observation 已覆盖每个请求。你自己构建并传给 `AnthropicChatModel.builder()` 的客户端，会保留你给它的任何 SDK 追踪设置。

在带有 `spring-boot-starter-actuator` 与追踪桥接（`micrometer-tracing-bridge-otel` 或 `micrometer-tracing-bridge-brave`）的 Spring Boot 应用中，两个层次都会自动装配——无需额外开启。对于非 Boot 应用，请向 `AnthropicChatModel.builder()` 传入 `ObservationRegistry`：

```java
AnthropicChatModel chatModel = AnthropicChatModel.builder()
    .options(...)
    .observationRegistry(observationRegistry)
    .build();
```

### Anthropic 服务端 span (Anthropic server-side spans)

Claude API 也可以把每个请求自身的 span（例如 `anthropic.messages.create`）导出到你的可观测性平台。由于 Spring AI 在每个请求中都会发送 `traceparent` 头，这些 span 会加入你应用的 trace，位于该请求的 `okhttp.requests` span 之下。这不需要任何代码或 Spring AI 配置；你只需在 Anthropic 侧进行设置。

1. 在 Claude Console 中，由组织管理员添加一个遥测目标：你的可观测性平台的 OTLP/HTTP 端点及其凭证。该目标必须覆盖你应用所用 API key 的工作区。具体步骤参见 [Use OpenTelemetry with the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api)。
2. 把你应用的 trace 导出到同一个可观测性平台，这样它就能把两侧显示为同一条 trace。
3. 要找到 Anthropic 的 span，请按 `service.name` = `claude-platform` 过滤。

请记住：

* Claude API 会遵循 `traceparent` 中的采样标志：当你的应用没有对某个请求采样时，API 也不会为它发出 span。Spring Boot 默认采样 10% 的请求，你可以通过 `management.tracing.sampling.probability` 修改。
* Claude API 只读取 W3C 的 `traceparent` 头，这也是 Spring Boot 的默认设置。如果你使用 B3 传播，请同时加上 W3C，例如 `management.tracing.propagation.type=w3c,b3`。
* AWS 上的 Claude Platform 尚未读取 `traceparent`，因此发送给它的请求的 span 总是会开启自己的 trace。

### 连接池指标（可选项）(Connection-pool metrics (opt-in))

Spring AI 还可以把 OkHttp 连接池的 gauge（`okhttp.pool.connection.count`，带 `state=active|idle` 与 `client.kind=sync|async`）绑定到应用的 `MeterRegistry`。这些属于次要遥测——对容量调优有用，但不是追踪或单请求延迟所必需的——因此默认禁用。

要在 Spring Boot 应用中启用：

```properties
spring.ai.anthropic.chat.connection-pool-metrics-enabled=true
```

对于非 Boot 应用，直接向 builder 传入 `MeterRegistry`；只要提供了 registry，这些 gauge 就会被绑定：

```java
AnthropicChatModel chatModel = AnthropicChatModel.builder()
    .options(...)
    .observationRegistry(observationRegistry)
    .meterRegistry(meterRegistry)
    .build();
```

### HTTP dispatcher 执行器（高级）(HTTP dispatcher executor (advanced))

默认情况下，Spring AI 管理 OkHttp dispatcher 的执行器——一个无界的平台线程池，复刻 SDK 的默认行为。对于 HTTP 并发很高的工作负载，或为了利用 Java 21+ 的虚拟线程，你可以提供自己的 `ExecutorService`：

```java
AnthropicChatModel chatModel = AnthropicChatModel.builder()
    .options(...)
    .dispatcherExecutor(Executors.newVirtualThreadPerTaskExecutor())
    .build();
```

同一个执行器同时支撑同步与异步客户端。当你提供自己的执行器时，你负责其生命周期——Spring AI 永远不会对它调用 `shutdown()`。省略时，内部执行器会被自动创建与清理。

## 日志 (Logging)

通过设置环境变量启用 SDK 日志：

```bash
export ANTHROPIC_LOG=debug
```

## 限制 (Limitations)

以下特性尚未支持：

* Amazon Bedrock 后端
* Google Vertex AI 后端

这些特性计划在未来版本中提供。

## 自定义 HTTP 客户端 (Customizing the HTTP Client)

Spring AI 底层使用官方 `anthropic-java` SDK，并用由 `SpringAiAnthropicHttpClient.Builder` 构建的自定义 OkHttp 客户端配置其 HTTP 传输。你可以在底层 `OkHttpClient` 创建之前，通过暴露一个或多个 `AnthropicHttpClientBuilderCustomizer` Bean 来拦截该 builder。

```java
@FunctionalInterface
public interface AnthropicHttpClientBuilderCustomizer {
    void customize(SpringAiAnthropicHttpClient.Builder builder);
}
```

典型用例包括：

* 注册 OkHttp `Interceptor` 实例（认证、传播头、自定义日志）；
* 替换 dispatcher 的 `ExecutorService`（例如把异步 I/O 路由到虚拟线程）；
* 配置代理、SSL、主机名校验，或 builder 暴露的连接池大小。

当应用上下文中存在多个 customizer Bean 时，它们会按 `@Order` / `@Priority` 顺序、在 Spring AI 自身默认值之后应用，因此用户代码优先。

> **注意**：每个 customizer 对每个 `AnthropicChatModel` 会被调用*两次*——一次用于同步客户端，一次用于支撑该模型的异步客户端。实现应当是幂等的（即多次调用是安全的）。

通过 `AnthropicChatModel.Builder` 手动装配模型时也可使用同一钩子。此时 customizer 按注册顺序应用；`@Order` 注解在 Spring 的 Bean 容器之外无效：

```java
var chatModel = AnthropicChatModel.builder()
    .options(AnthropicChatOptions.builder().model("claude-sonnet-4-20250514").build())
    .httpClientBuilderCustomizer(myCustomizer)
    .build();
```

## 其他资源 (Additional Resources)

* [Official Anthropic Java SDK](https://github.com/anthropics/anthropic-sdk-java)
* [Anthropic API Documentation](https://docs.anthropic.com/)
* [Claude Models](https://docs.anthropic.com/en/docs/about-claude/models)

## 相关笔记

- [[015 Chat Models]]
- [[004 Chat Client API]]
- [[064 Chat Memory]]
- [[065 Tool Calling]]
- [[009 Structured Output]]
