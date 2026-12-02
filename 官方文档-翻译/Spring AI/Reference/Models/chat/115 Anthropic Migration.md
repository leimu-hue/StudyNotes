---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/anthropic-migration.html
status: 已完成
---

# Anthropic 模块迁移到官方 Java SDK (Migrating the Anthropic Module to the Official Java SDK)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/anthropic-migration.html（Spring AI 2.1.0 Reference）

在 `2.0.0-M3` 中，`spring-ai-anthropic` 基于官方 `com.anthropic:anthropic-java` SDK 重写，取代了手写的 `RestClient` / `WebClient` 实现。此前的 `AnthropicApi` 类是一个 2,300 行、包含 47 个嵌套 DTO record 的文件。

新模块是 SDK 之上的一层薄适配器，而不是一套并行的 API。Spring AI 的价值在于它自己的抽象——`ChatModel`、`ChatClient`、顾问器（Advisor）、可观测性、自动配置——以及那些跨提供商通用的特性。凡是 SDK 已经覆盖的关注点（缓存控制建模、流式、速率限制处理），旧模块的包装就被舍弃而不是继续保留，因此应用直接使用 SDK 的类型。这让暴露的表面积保持很小，并避免在 Anthropic 发布新版 SDK 时产生漂移。

Maven 坐标、`spring-ai-starter-model-anthropic` Boot 启动器以及 `spring.ai.anthropic.*` 配置属性都没有变化。`ChatClient` API 没有变化。`ChatModel.call(Prompt)` 与 `ChatModel.stream(Prompt)` 保持原有签名。`AnthropicChatOptions` 保留所有既有字段，同时新增了用于技能（skills）、Web 搜索、服务层级（service tier）、推理地理区域（inference geo）以及结构化输出的字段。

## Anthropic Java SDK 3.x (Anthropic Java SDK 3.x) — 2.1 新增

Spring AI 现在使用 Anthropic Java SDK `3.4.0`，API 版本 `2026-10-21`。此次升级不需要额外的依赖版本变更。

从 Java 配置和提示选项中移除 `temperature`、`topP` 和 `topK`，包括显式设置的默认值。移除对应的 `spring.ai.anthropic.chat.temperature`、`spring.ai.anthropic.chat.top-p` 和 `spring.ai.anthropic.chat.top-k` 属性，包括它们的旧版 `.options` 别名。Java 方法和 Boot 属性为兼容而保留并标记弃用。非 null 的采样值——无论设为模型默认值还是请求级覆盖——都会被丢弃，绝不会发送到 API。模型构造时，以及每个携带这些值的请求，都会记录一条列出被丢弃值的 `WARN` 日志。扩展思考（extended thinking）不再要求设置 `temperature(1.0)`。

API 密钥现在使用 `Authorization: Bearer` 请求头，而不再使用 `X-Api-Key`。请更新依赖旧请求头的代理、请求拦截器和请求头白名单。覆盖认证的自定义拦截器现在必须替换 `Authorization`。

直接调用 SDK 的代码必须使用 `addUserMessageOfContentBlockParams` 和 `addAssistantMessageOfContentBlockParams`，而不是对应的 `OfBlockParams` 方法。`MessageParam` 现在是按角色区分的消息类型的联合（union），其内容访问器使用 `contentBlockParams`、`asContentBlockParams` 和 `isContentBlockParams`。`HttpRequest.body()` 以及重命名后的 `RequestOptions.timeout()`、`RequestOptions.followRedirects()` 访问器返回 `Optional`。`HttpRequest` 的 builder 必须提供 base URL。

上游变更参见 [Anthropic API 迁移指南](https://platform.claude.com/docs/en/api/migration-2026-10-21#java)。

## 变更内容 (What Changed)

| 区域 (Area) | 变更 (Change) |
| --- | --- |
| `AnthropicChatModel` 的构造 | 移除了公共构造函数。请使用 `AnthropicChatModel.builder()`。 |
| `org.springframework.ai.anthropic.api.AnthropicApi` 及其嵌套 DTO | 已移除。如需直接访问 API，请使用 SDK 的 `com.anthropic.client.AnthropicClient`。 |
| `AnthropicCacheOptions`、`AnthropicCacheStrategy`、`AnthropicCacheTtl`、`CacheBreakpointTracker`、`CacheEligibilityResolver` | 从 `org.springframework.ai.anthropic.api`（以及 `api.utils`）移动到根包 `org.springframework.ai.anthropic`。枚举值未变。 |
| `CitationDocument` | 重命名为 `AnthropicCitationDocument`。 |
| `AnthropicCacheType`、`StreamHelper`、`metadata.AnthropicRateLimit` | 已移除，无直接替代。 |
| 默认 `maxTokens` | 从 `500` 改为 `4096`。 |
| 传递依赖 `com.squareup.okhttp3:okhttp` | 新增，由 `com.anthropic:anthropic-java` 引入。 |

## 如果只使用 ChatClient 或 ChatModel (If You Use Only `ChatClient` or `ChatModel`)

如果你的代码长这样，则无需迁移：

```java
@Autowired ChatClient.Builder builder;

String response = builder.build()
    .prompt("Tell me a joke")
    .call()
    .content();
```

自动配置会生成一个基于新 SDK 实现的 `AnthropicChatModel` Bean。调用方代码不受影响。

唯一需要留意的行为变化是新的默认 `maxTokens` 值（见下文「默认 `maxTokens` 现在为 4096」一节）。

## 如果以编程方式构造 AnthropicChatModel (If You Construct `AnthropicChatModel` Programmatically)

用 builder 取代直接使用构造函数：

```java
// Before
AnthropicApi anthropicApi = new AnthropicApi(apiKey);
AnthropicChatModel chatModel = new AnthropicChatModel(anthropicApi,
    AnthropicChatOptions.builder().model("claude-haiku-4-5").maxTokens(2048).build(),
    retryTemplate,
    toolCallingManager);

// After
AnthropicChatModel chatModel = AnthropicChatModel.builder()
    .apiKey(apiKey)
    .defaultOptions(AnthropicChatOptions.builder()
        .model("claude-haiku-4-5")
        .maxTokens(2048)
        .build())
    .toolCallingManager(toolCallingManager)
    .build();
```

builder 还接受 `baseUrl`、`timeout`、`maxRetries`、`proxy`、`customHeaders`、`observationRegistry` 与 `observationConvention`。没有 `retryTemplate` builder 方法；重试现在由 SDK 处理（见下文「重试使用 SDK 的 maxRetries」一节）。

## 如果导入了缓存或引用类型 (If You Imported Cache or Citation Types)

缓存与引用辅助类已从 `api`（以及 `api.utils`）子包移到根包 `org.springframework.ai.anthropic`。请按如下方式更新 import：

| 旧 import (Old import) | 新 import (New import) |
| --- | --- |
| `org.springframework.ai.anthropic.api.AnthropicCacheOptions` | `org.springframework.ai.anthropic.AnthropicCacheOptions` |
| `org.springframework.ai.anthropic.api.AnthropicCacheStrategy` | `org.springframework.ai.anthropic.AnthropicCacheStrategy` |
| `org.springframework.ai.anthropic.api.AnthropicCacheTtl` | `org.springframework.ai.anthropic.AnthropicCacheTtl` |
| `org.springframework.ai.anthropic.api.utils.CacheBreakpointTracker` | `org.springframework.ai.anthropic.CacheBreakpointTracker` |
| `org.springframework.ai.anthropic.api.utils.CacheEligibilityResolver` | `org.springframework.ai.anthropic.CacheEligibilityResolver` |
| `org.springframework.ai.anthropic.api.CitationDocument` | `org.springframework.ai.anthropic.AnthropicCitationDocument` |

`AnthropicCacheStrategy` 的枚举值（`NONE`、`TOOLS_ONLY`、`SYSTEM_ONLY`、`SYSTEM_AND_TOOLS`、`CONVERSATION_HISTORY`）与 `AnthropicCacheTtl` 的枚举值（`FIVE_MINUTES`、`ONE_HOUR`）未变。`plainText(...)`、`pdf(...)` 与 `customContent(...)` 工厂方法在重命名后的 `AnthropicCitationDocument` 上仍然存在。

## 如果直接使用 AnthropicApi (If You Used `AnthropicApi` Directly)

`AnthropicApi`、它的嵌套 DTO record 以及 `AnthropicCacheType` 都已移除。在直接使用 SDK 客户端之前，请先考虑 `AnthropicChatModel` 是否已覆盖你原本做的事情。它通常可以覆盖，而且你能保留框架集成。

`AnthropicChatModel` 在裸 `AnthropicClient` 之上增加了以下能力：

* 提供商中立的请求与响应类型（`Prompt`、`ChatResponse`、`Generation`、`Usage`），使应用代码不依赖 `com.anthropic.*`。
* 与 `ToolCallback` 及 `ToolCallingManager` 循环集成的工具调用，包括自动多轮执行。
* 以 Reactor `Flux<ChatResponse>` 形式提供流式，而不是 SDK 基于回调的 `AsyncStreamResponse`。
* 提示词缓存，带策略建模、TTL 控制与 4 断点强制限制（`AnthropicCacheOptions`）。
* `Citation`，包含四种位置变体，呈现在 `ChatResponseMetadata` 下。
* 技能、内置 Web 搜索、服务层级、推理地理区域与结构化输出，作为 `AnthropicChatOptions` 字段，均可从 `spring.ai.anthropic.chat.*` 绑定。
* Spring Boot 自动配置与 Micrometer 可观测性。
* 模型之上完整的 `ChatClient` 流水线（顾问器、消息模板、RAG、对话记忆、结构化输出转换器）。
* 提供商可移植性：相同的 `ChatClient` 代码可以运行在 OpenAI、Bedrock、Google GenAI 等之上。

对于典型的对话用法，请切换到 `AnthropicChatModel.builder()`（见上文「如果以编程方式构造 AnthropicChatModel」一节）：

```java
// Before
AnthropicApi api = new AnthropicApi(apiKey);
AnthropicApi.ChatCompletionRequest req = new AnthropicApi.ChatCompletionRequest(
    AnthropicApi.ChatModel.CLAUDE_HAIKU_4_5.getValue(),
    List.of(new AnthropicApi.AnthropicMessage(List.of(new AnthropicApi.ContentBlock("hello")), AnthropicApi.Role.USER)),
    null, 1024, null, 0.7, null, null, null, null, false);
ResponseEntity<AnthropicApi.ChatCompletionResponse> resp = api.chatCompletionEntity(req);

// After
AnthropicChatModel chatModel = AnthropicChatModel.builder()
    .apiKey(apiKey)
    .defaultOptions(AnthropicChatOptions.builder()
        .model("claude-haiku-4-5")
        .maxTokens(1024)
        .temperature(0.7)
        .build())
    .build();
ChatResponse response = chatModel.call(new Prompt("hello"));
```

如果你确实需要 `AnthropicChatModel` 未暴露的某个 Anthropic API 面（某个 beta 端点、Files API、自定义技能 CRUD），请下沉到 SDK 客户端。此时你就已经脱离了框架——没有可观测性、没有提供商中立性、也没有 `ChatClient` 流水线：

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Model;

AnthropicClient client = AnthropicOkHttpClient.builder().apiKey(apiKey).build();
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_HAIKU_4_5)
    .maxTokens(1024)
    .temperature(0.7)
    .addUserMessage("hello")
    .build();
com.anthropic.models.messages.Message message = client.messages().create(params);
```

手写的 record 类型在 SDK 的 `com.anthropic.models.messages.*` 下都有直接对应物：

| 移除的类型（旧的 `AnthropicApi.*`） | SDK 替代（`com.anthropic.models.messages.*`） |
| --- | --- |
| `ChatCompletionRequest` | `MessageCreateParams` |
| `ChatCompletionResponse` | `Message` |
| `AnthropicMessage` | `MessageParam` |
| `ContentBlock` | `ContentBlock`（sealed union：`TextBlock`、`ToolUseBlock`、`ThinkingBlock`、`RedactedThinkingBlock`、`ServerToolUseBlock`、`WebSearchToolResultBlock`、`ContainerUploadBlock` 等） |
| `Tool` | `Tool` |
| `ToolChoiceAuto` / `ToolChoiceAny` / `ToolChoiceTool` / `ToolChoiceNone` | `ToolChoice`（sealed union，含 `ToolChoiceAuto`、`ToolChoiceAny`、`ToolChoiceTool`、`ToolChoiceNone` 变体） |
| `Source`（图像 / PDF 媒体） | `Base64ImageSource`、`UrlImageSource`、`Base64PdfSource`、`UrlPdfSource` |
| `MessageStartEvent`、`ContentBlockStartEvent`、`ContentBlockDeltaEvent`、`MessageDeltaEvent` 等 | `RawMessageStreamEvent`（sealed union） |

> **注意**：`ToolUseBlock.input()` 返回的是 SDK 的 `JsonValue`，而不是 JSON 字符串。对 `JsonValue` 调用 `.toString()` 会产生 Java map 语法（`{key=value}`），看起来像 JSON 但并不是。请用 `JsonValue.Visitor<T>` 遍历它，或通过 Jackson 序列化以获得真正的 JSON 字符串。

## 已被 SDK 等价物取代的移除项 (Removed in Favor of SDK Equivalents)

以下类型已被移除，因为 SDK 已经暴露了相同的概念。请直接使用 SDK 类型。

| 已移除 (Removed) | 替代使用 (Use instead) |
| --- | --- |
| `org.springframework.ai.anthropic.api.AnthropicCacheType` | `com.anthropic.models.messages.CacheControlEphemeral`。旧枚举只携带字面量 `ephemeral` 值，而这也是 API 支持的唯一缓存控制类型。 |
| `org.springframework.ai.anthropic.api.StreamHelper` | `com.anthropic.core.http.AsyncStreamResponse<RawMessageStreamEvent>`。`StreamHelper` 是旧 `WebClient` 流式路径的内部 SSE 合并辅助类；现在 SDK 原生交付流事件，Spring AI 在内部把它们桥接到 Reactor `Flux`。调用 `ChatModel.stream(Prompt)` 的代码不受影响。 |
| `org.springframework.ai.anthropic.metadata.AnthropicRateLimit` | `com.anthropic.errors.RateLimitException`（SDK 在重试耗尽后抛出），以及 SDK 响应对象上的响应头。请把原先从 `ChatResponseMetadata` 读取速率限制元数据的代码改为异常处理。 |

## 行为变更 (Behavior Changes)

### 提示词级选项不再与模型默认值合并 (Prompt-level options no longer merge with model defaults)

旧模块通过 `ModelOptionsUtils.copyToTarget(...)` 与 `ModelOptionsUtils.merge(...)` 把提示词级的 `AnthropicChatOptions` 合并到模型级默认值上，因此 `model`、`temperature` 以及其他未设置的字段都会用模型的默认值填充：

```java
// Before: only maxTokens set; model + temperature inherited from defaults.
Prompt prompt = new Prompt(
    "Tell me a joke",
    AnthropicChatOptions.builder().maxTokens(2048).build());
chatModel.call(prompt);
```

新模块不做合并。提示词级的选项实例会被原样使用；如果提示词没有选项，则使用模型默认值。

```java
// After: prompt-level options must be "full", or null.
Prompt prompt = new Prompt(
    "Tell me a joke",
    chatModel.getOptions().mutate().maxTokens(2048).build());
chatModel.call(prompt);
```

这是 [[114 Upgrade Notes|升级到 2.0.0-M5 —— ChatOptions 处理 (Upgrading to 2.0.0-M5 — ChatOptions Handling)]] 中更大范围变更的向前移植，只是针对 Anthropic 提前落地。`ChatClient` 在到达模型之前会自行执行合并，因此使用 `ChatClient` 的调用方不受影响。

### 默认 maxTokens 现在为 4096 (Default `maxTokens` is now 4096)

`AnthropicChatOptions` 现在把 `maxTokens` 默认为 `4096`，而不是 `500`。此前的默认值经常导致响应被截断；新数值与其他 Spring AI 对话模块保持一致。

如果你依赖 `500` 来控制成本，请显式设置：

```properties
spring.ai.anthropic.chat.max-tokens=500
```

### 重试使用 SDK 的 maxRetries，而不是 RetryTemplate (Retry uses SDK `maxRetries`, not `RetryTemplate`)

旧模块在其构造函数中接收 Spring Retry 的 `RetryTemplate`。现在重试由 SDK 处理，并通过 `maxRetries` 配置（默认 `2`）：

```properties
spring.ai.anthropic.max-retries=5
```

任何专门为 Anthropic 模块装配的 `RetryTemplate` Bean 都可以删除。如需更细的控制，请通过自定义 `AnthropicSetup` 配置 SDK 客户端。

### 流式思考事件 (Streaming thinking events)

有两处变更会影响任何订阅原始 `Flux<ChatResponse>` 流的代码（即不交给 `ChatClient` 或 `MessageAggregator` 折叠的情况）。

旧模块会把思考块的文本与签名打包进单个 `Generation`。SDK 将它们作为独立事件交付，新模块也按这种方式转发：带有 `properties.signature` 的 `Generation` 会在思考文本增量之后、任何后续文本增量之前到达。`MessageAggregator` 与 `ChatClient` 的内置聚合会透明地吸收这个额外分片。

思考文本增量现在还包含 `properties.thinking = Boolean.TRUE`。旧模块把它们作为普通内容发出，使调用方在流式过程中无法可靠地区分思考文本与响应文本。

完整的流式元数据键如下：

| 块 (Block) | `Generation` 携带的内容 |
| --- | --- |
| 思考文本增量（Thinking text delta） | `content = <thinking text>`，`properties.thinking = true`（M3 新增） |
| 思考签名增量（Thinking signature delta） | 空的 `content`，`properties.signature = <signature>` |
| 已隐去的思考块（Redacted thinking block） | 空的 `content`，`properties.data = <data>` |
| 同步思考块（非流式，Sync thinking block (non-streaming)） | `content = <thinking text>`，`properties.signature = <signature>`（单个 `Generation`） |

### 提示词缓存变更 (Prompt caching changes)

如果你配置过 `AnthropicCacheOptions`，需要了解以下三处行为：

* *4 断点限制由 Spring AI 强制，而不是 API。*Anthropic 每次请求最多允许 4 个缓存断点。旧模块把标记直接透传，让 API 拒绝超出的请求。现在 `CacheBreakpointTracker` 会保持计数，并静默跳过第 4 个之后的添加，同时记录一次 `WARN` 日志。最可能触及上限的情形是 `SYSTEM_AND_TOOLS` 与多块系统缓存以及引用文档组合使用。此前因 API 错误而失败的请求现在可能以缩减后的缓存成功执行，因此升级后请检查你的缓存命中率。
* *`AnthropicCacheStrategy.NONE` 表示「未设置」，而不是「已禁用」。*在提示词级设置 `NONE` 会回退到模型默认值。若要在模型默认已开启缓存的情况下关闭缓存，请构建第二个 `AnthropicChatModel`，并把 `AnthropicCacheOptions.disabled()` 作为其默认值。
* *工具缓存的 TTL 取自 `MessageType.SYSTEM`。*无论采用哪种策略，`resolveToolCacheControl` 都会查找 `messageTypeTtl(MessageType.SYSTEM)`。设置 `messageTypeTtl(MessageType.USER, ONE_HOUR)` 对工具缓存没有影响。

### 引用文档一致性在客户端校验 (Citation document consistency is validated client-side)

Anthropic API 要求单个请求中所有带引用配置的 `DocumentBlockParam` 必须共享相同的 `citations.enabled` 值。`AnthropicChatOptions.validateCitationConsistency()` 现在会强制这一点，并在请求发出前抛出 `IllegalArgumentException`。旧模块则让 API 返回 HTTP 400 错误。那些混用启用引用与禁用引用文档的测试或调用点，现在会在构建时失败，而不是在网络调用时失败。

## 新增的 OkHttp 传递依赖 (New OkHttp Transitive Dependency)

`com.anthropic:anthropic-java` 会引入 `com.squareup.okhttp3:okhttp`。大多数应用不会察觉；如果你有严格的依赖收敛规则或已有 OkHttp 版本固定，可能需要添加一条 `<dependencyManagement>` 条目。

## 新增能力 (New Capabilities)

此次迁移还启用了若干 Anthropic 特性。完整参考请参阅 [[018 Anthropic|Anthropic 对话模型 (Anthropic Chat)]]。

* 原生技能（`AnthropicSkill`、`AnthropicSkillContainer`）。
* 内置 Web 搜索工具（`AnthropicWebSearchTool`）。
* 服务层级选择（`AnthropicServiceTier`）。
* 用于数据驻留的推理地理区域（`us`、`eu`）。
* 通过 `JsonOutputFormat` 与 `Effort` 提供的原生结构化输出（需要 `claude-sonnet-4-6` 或更新版本）。
* 扩展思考的显示模式（摘要 / 省略）。
* `Citation` 类型，含四种位置变体（`CHAR_LOCATION`、`PAGE_LOCATION`、`CONTENT_BLOCK_LOCATION`、`WEB_SEARCH_RESULT_LOCATION`）。
* `AnthropicChatOptions#httpHeaders` 上的按请求 HTTP 头，与 `AbstractAnthropicOptions` 上客户端级的 `customHeaders` 不同。`customHeaders` 在客户端上设置一次并应用于每个请求；`httpHeaders` 按每个 `Prompt` 设置，并在构建请求时合并进去。适用于请求追踪、beta API 开关与路由。

## 会静默失败的情形 (Things That Fail Silently)

编译错误容易发现，而下面这些不会抛异常，却会产生不同的输出。

* *部分设置的提示词级选项。*`new Prompt(text, AnthropicChatOptions.builder().maxTokens(2048).build())` 不再从模型默认值继承 `model`、`temperature` 等字段（见上文「提示词级选项不再与模型默认值合并」一节）。没有编译错误、没有异常；请求会以不同的取值运行。如果升级后输出出现漂移，而你又是直接调用 `ChatModel`，请先从这里排查。
* 如果升级后成本上升，请检查你是否曾经依赖旧的 `500` token `maxTokens` 默认值来限制响应长度。
* *第 4 个之后的缓存断点被丢弃。*把多块系统缓存与工具、引用文档叠加使用，可能超过 Anthropic 的 4 断点上限。`CacheBreakpointTracker` 会跳过多余的部分并记录一次 `WARN`。缓存命中率下降，但不会报错。
* 残留的 `org.springframework.ai.anthropic.api.AnthropicCache*` import 是升级后大多数编译错误的来源。一次项目范围的查找替换即可修复。

## 相关笔记

- [[018 Anthropic]]
- [[114 Upgrade Notes]]
- [[004 Chat Client API]]
- [[064 Chat Memory]]
- [[106 Observability]]
