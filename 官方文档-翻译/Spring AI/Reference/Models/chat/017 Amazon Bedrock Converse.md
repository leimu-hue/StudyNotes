---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/bedrock-converse.html
status: 已完成
---

# Amazon Bedrock Converse 对话模型 (Amazon Bedrock Converse)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/bedrock-converse.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **一个响应是有序 `MessagePart` 的单次生成**：文本 → `TextPart`，tool use → `ToolCallPart`，带签名/被编辑的推理 → `ReasoningPart`（负载携带签名或 Base64 被编辑内容）；非流式响应不再按文本块拆成多个 `Generation`，统一从 `getResult().getOutput()` 读取。
> - 包级私有的 `BedrockAssistantMessage`、`BedrockReasoningContent` 已移除；推理改从 `getReasoning()` 读取。
> - **流式响应现在保留推理**（此前丢弃），带扩展思考的流式工具循环会回放推理；流会额外发出推理增量/签名/被编辑推理的分片（`getText()` 为空、无工具调用）。
> - 未签名的推理（如 gpt-oss）仅在 `ReasoningPart` 带 `provider=bedrock` 属性时回放。
> - **`BedrockChatOptions.requestParameters` 类型扩展为 `Map<String, Object>`**（支持嵌套 map/list，如 `output_config`），显式 `Map<String, String>` 变量需改类型；map 键按字面绑定。

[Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) 为对话式 AI 模型提供了统一接口，并增强了能力，包括函数/工具调用、多模态输入以及流式响应。

Bedrock Converse API 具备以下高层特性：

* 工具/函数调用（Tool/Function Calling）：在对话过程中支持函数定义与工具使用
* 多模态输入（Multimodal Input）：能够在对话中同时处理文本与图像输入
* 流式支持（Streaming Support）：实时流式输出模型响应
* 系统消息（System Messages）：支持系统级指令与上下文设定

> **提示**：Bedrock Converse API 在多个模型提供商之间提供了统一接口，同时处理了 AWS 特有的身份认证与基础设施问题。目前，Converse API 的[支持的模型 (Supported Models)](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference-supported-models-features.html) 包括：`Amazon Titan`、`Amazon Nova`、`AI21 Labs`、`Anthropic Claude`、`Cohere Command`、`Meta Llama`、`Mistral AI`。

> **注意**：按照 Bedrock 的官方建议，Spring AI 正在转向使用 Amazon Bedrock 的 Converse API 来实现 Spring AI 中所有对话实现。尽管现有的 [InvokeModel API](https://docs.spring.io/spring-ai/reference/api/bedrock-chat.html) 也支持对话类应用，我们仍强烈建议所有对话模型都采用 Converse API。
>
> Converse API 不支持向量嵌入操作，因此向量嵌入仍保留在当前 API 中，现有 `InvokeModel API` 中的向量嵌入模型功能将继续维护。

## 前置条件 (Prerequisites)

关于如何配置 API 访问，请参阅 [Amazon Bedrock 入门 (Getting started with Amazon Bedrock)](https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started.html)。

* 获取 AWS 凭证：如果你还没有 AWS 账户，也尚未配置 AWS CLI，可以参考这份视频指南完成配置：[AWS CLI & SDK Setup in Less Than 4 Minutes!](https://youtu.be/gswVHTrRX8I?si=buaY7aeI0l3-bBVb)。你应当能够获得 access key 与 secret key。

* 启用所需模型：前往 [Amazon Bedrock](https://us-east-1.console.aws.amazon.com/bedrock/home) 控制台，在左侧的 [Model Access](https://us-east-1.console.aws.amazon.com/bedrock/home?region=us-east-1#/modelaccess) 菜单中，配置你要使用的模型的访问权限。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置与启动器（Starter）模块的 artifact 名称发生了重大变化。更多信息请参阅 [[114 Upgrade Notes|升级说明 (upgrade notes)]]。

将 `spring-ai-starter-model-bedrock-converse` 依赖添加到项目的 Maven `pom.xml` 或 Gradle `build.gradle` 构建文件中：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-bedrock-converse</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-bedrock-converse'
}
```

> **提示**：请参阅 [[003 Getting Started|依赖管理 (Dependency Management)]] 章节，将 Spring AI BOM 添加到你的构建文件中。

### 对话属性 (Chat Properties)

前缀 `spring.ai.bedrock.aws` 是用于配置与 AWS Bedrock 连接的属性前缀。

| 属性 (Property) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `spring.ai.bedrock.aws.region` | 要使用的 AWS 区域 | `us-east-1` |
| `spring.ai.bedrock.aws.timeout` | 整个 API 调用的 AWS 最长持续时间 | `5m` |
| `spring.ai.bedrock.aws.connection-timeout` | 建立连接时等待的最长持续时间 | `5s` |
| `spring.ai.bedrock.aws.connection-acquisition-timeout` | 从连接池中获取新连接时等待的最长持续时间 | `30s` |
| `spring.ai.bedrock.aws.async-read-timeout` | 读取异步响应所花费的最长持续时间 | `30s` |
| `spring.ai.bedrock.aws.access-key` | AWS access key | `-` |
| `spring.ai.bedrock.aws.secret-key` | AWS secret key | `-` |
| `spring.ai.bedrock.aws.session-token` | 用于临时凭证的 AWS session token | `-` |
| `spring.ai.bedrock.aws.profile.name` | AWS profile 名称 | `-` |
| `spring.ai.bedrock.aws.profile.credentials-path` | AWS 凭证文件路径 | `-` |
| `spring.ai.bedrock.aws.profile.configuration-path` | AWS 配置文件路径 | `-` |

> **注意**：对话自动配置的启用与禁用现在通过以 `spring.ai.model.chat` 为前缀的顶层属性进行配置。
>
> 启用方式：`spring.ai.model.chat=bedrock-converse`（默认即为启用状态）
>
> 禁用方式：`spring.ai.model.chat=none`（或任何与 `bedrock-converse` 不匹配的值）
>
> 做出这一变更，是为了支持同时配置多个模型。

前缀 `spring.ai.bedrock.converse.chat` 是用于配置 Converse API 对话模型实现的属性前缀。

| 属性 (Property) | 说明 (Description) | 默认值 (Default) |
| --- | --- | --- |
| `spring.ai.bedrock.converse.chat.enabled`（已移除，不再有效） | 启用 Bedrock Converse 对话模型 | `true` |
| `spring.ai.model.chat` | 启用 Bedrock Converse 对话模型 | `bedrock-converse` |
| `spring.ai.bedrock.converse.chat.model` | 要使用的模型 ID。可参考[支持的模型与模型特性 (Supported models and model features)](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference-supported-models-features.html) | 无。请从 AWS Bedrock 控制台选择你的 [modelId](https://us-east-1.console.aws.amazon.com/bedrock/home?region=us-east-1#/models)。 |
| `spring.ai.bedrock.converse.chat.temperature` | 控制输出的随机性。取值范围为 `[0.0,1.0]` | `0.8` |
| `spring.ai.bedrock.converse.chat.top-p` | 采样时考虑的最大累计概率（token） | AWS Bedrock 默认值 |
| `spring.ai.bedrock.converse.chat.top-k` | 生成下一个 token 时可选的 token 数量 | AWS Bedrock 默认值 |
| `spring.ai.bedrock.converse.chat.max-tokens` | 生成响应中的最大 token 数量 | `500` |

## 运行时选项 (Runtime Options)

使用可移植的 `ChatOptions` 或 `BedrockChatOptions` 构建器（builder）创建模型配置，例如 temperature、maxToken、topP 等。

在启动时，可以通过 `BedrockConverseProxyChatModel(api, options)` 构造函数或 `spring.ai.bedrock.converse.chat.*` 属性来配置默认选项。

在运行时，你可以向 `Prompt` 调用添加新的、请求特定的选项，从而覆盖默认选项：

```java
var options = BedrockChatOptions.builder()
        .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
        .temperature(0.6)
        .maxTokens(300)
        .toolCallbacks(List.of(FunctionToolCallback.builder("getCurrentWeather", new WeatherService())
            .description("Get the weather in location. Return temperature in 36°F or 36°C format. Use multi-turn if needed.")
            .inputType(WeatherService.Request.class)
            .build()))
        .build();

String response = ChatClient.create(this.chatModel)
    .prompt("What is current weather in Amsterdam?")
    .options(options)
    .call()
    .content();
```

## 提示词缓存 (Prompt Caching)

AWS Bedrock 的[提示词缓存功能 (prompt caching feature)](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html) 允许你缓存频繁使用的提示词，从而降低成本并缩短重复交互的响应时间。当你缓存了某个提示词后，后续完全相同的请求可以复用已缓存的内容，从而大幅减少需要处理的输入 token 数量。

> **注意**：*支持的模型*
>
> 提示词缓存已在通过 AWS Bedrock 提供的 Claude 3.x、Claude 4.x 以及 Amazon Nova 模型上得到支持。
>
> *Token 要求*
>
> 不同模型对缓存生效的最低 token 阈值要求不同：
> - Claude Sonnet 4 及大多数模型：1024+ tokens
> - 具体模型的特定要求可能有所不同——请查阅 AWS Bedrock 文档

### 缓存策略 (Cache Strategies)

Spring AI 通过 `BedrockCacheStrategy` 枚举提供了策略化的缓存放置方式：

* `NONE`：完全禁用提示词缓存（默认值）
* `SYSTEM_ONLY`：仅缓存系统消息内容
* `TOOLS_ONLY`：仅缓存工具定义（仅限 Claude 模型）
* `SYSTEM_AND_TOOLS`：同时缓存系统消息与工具定义（仅限 Claude 模型）
* `CONVERSATION_HISTORY`：在对话记忆场景下缓存整个对话历史

这种策略化方式可在遵守 AWS Bedrock 最多 4 个缓存断点（breakpoint）限制的前提下，确保缓存断点被放置在最优位置。

> **注意**：*Amazon Nova 限制*
>
> Amazon Nova 模型（Nova Micro、Lite、Pro、Premier）仅支持对 `system` 与 `messages` 内容进行缓存。它们**不**支持对 `tools` 进行缓存。
>
> 如果你尝试对 Nova 模型使用 `TOOLS_ONLY` 或 `SYSTEM_AND_TOOLS` 策略，AWS 将返回 `ValidationException`。请对 Amazon Nova 模型使用 `SYSTEM_ONLY` 策略。

### 启用提示词缓存 (Enabling Prompt Caching)

通过在 `BedrockChatOptions` 上设置 `cacheOptions` 并选择一个 `strategy`，即可启用提示词缓存。

#### 仅系统内容缓存 (System-Only Caching)

最常见的用例——在多个请求之间缓存系统指令：

```java
// Cache system message content
ChatResponse response = chatModel.call(
    new Prompt(
        List.of(
            new SystemMessage("You are a helpful AI assistant with extensive knowledge..."),
            new UserMessage("What is machine learning?")
        ),
        BedrockChatOptions.builder()
            .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.SYSTEM_ONLY)
                .build())
            .maxTokens(500)
            .build()
    )
);
```

#### 仅工具缓存 (Tools-Only Caching)

在保持系统提示词动态变化的同时，缓存体积较大的工具定义（仅限 Claude 模型）：

```java
// Cache tool definitions only
ChatResponse response = chatModel.call(
    new Prompt(
        "What's the weather in San Francisco?",
        BedrockChatOptions.builder()
            .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.TOOLS_ONLY)
                .build())
            .toolCallbacks(weatherToolCallbacks)  // Large tool definitions
            .maxTokens(500)
            .build()
    )
);
```

> **注意**：该策略仅在 Claude 模型上受支持。Amazon Nova 模型将返回 `ValidationException`。

#### 系统与工具缓存 (System and Tools Caching)

同时缓存系统指令与工具定义，以获得最大复用率（仅限 Claude 模型）：

```java
// Cache system message and tool definitions
ChatResponse response = chatModel.call(
    new Prompt(
        List.of(
            new SystemMessage("You are a weather analysis assistant..."),
            new UserMessage("What's the weather like in Tokyo?")
        ),
        BedrockChatOptions.builder()
            .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.SYSTEM_AND_TOOLS)
                .build())
            .toolCallbacks(weatherToolCallbacks)
            .maxTokens(500)
            .build()
    )
);
```

> **注意**：该策略会使用 2 个缓存断点（一个用于 tools，一个用于 system）。仅在 Claude 模型上受支持。

#### 对话历史缓存 (Conversation History Caching)

为多轮聊天机器人与助手缓存不断增长的对话历史：

```java
// Cache conversation history with ChatClient and memory
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultSystem("You are a personalized career counselor...")
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
    .build();

String response = chatClient.prompt()
    .user("What career advice would you give me?")
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
    .options(BedrockChatOptions.builder()
        .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
        .cacheOptions(BedrockCacheOptions.builder()
            .strategy(BedrockCacheStrategy.CONVERSATION_HISTORY)
            .build())
        .maxTokens(500)
        .build())
    .call()
    .content();
```

#### 多块系统消息缓存 (Multi-Block System Message Caching)

使用顾问器（Advisor）时（例如 RAG 上下文注入），你的系统提示词可能由多个 `SystemMessage` 实例组成：一个是静态前缀（你的基础指令），另一个是动态后缀（顾问器注入的、每次请求都会变化的上下文）。

默认情况下，当启用 `SYSTEM_ONLY` 或 `SYSTEM_AND_TOOLS` 缓存时，每个 `SystemMessage` 都会作为一个独立的 `SystemContentBlock` 发出，而缓存点被放置在**最后一个块之后**。如果该内容的任何部分在请求之间发生变化，整个系统缓存都会失效——导致每次请求都要承担 1.25 倍的缓存写入成本，而不是便宜得多的缓存读取成本。

`multiBlockSystemCaching` 选项通过把缓存点放置在**倒数第二个**系统块之后（即静态前缀与动态后缀的边界处）来解决该问题，这样即使最后一个块自由变化，静态部分仍能保持缓存状态。

```java
BedrockCacheOptions cacheOptions = BedrockCacheOptions.builder()
    .strategy(BedrockCacheStrategy.SYSTEM_ONLY)
    .multiBlockSystemCaching(true)
    .ttl(BedrockCacheTtl.ONE_HOUR)
    .build();

BedrockChatOptions chatOptions = BedrockChatOptions.builder()
    .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
    .cacheOptions(cacheOptions)
    .build();

// Static system prompt (will be cached)
SystemMessage staticPrompt = new SystemMessage("You are an expert assistant...");
// Dynamic RAG context (injected by advisor, changes each request)
SystemMessage dynamicContext = new SystemMessage("Relevant context: " + ragResults);

Prompt prompt = new Prompt(List.of(staticPrompt, dynamicContext, new UserMessage("...")), chatOptions);
```

这会生成形如 `[text(static), cachePoint, text(dynamic)]` 的 Bedrock `system` 数组，因此只有静态前缀参与缓存键（cache key）。

> **注意**：如果只存在单个 `SystemMessage`，缓存点会被放置在该单个块之后（与默认行为相同）。`multiBlockSystemCaching` 选项仅在存在两个或更多系统消息时才会改变放置位置。

> **重要**：消息顺序很重要。缓存点始终被放置在倒数第二个系统块之后，因此静态内容必须在消息列表中位于动态内容之前。如果你把基础指令注册为第一个 `SystemMessage`，并让顾问器在其后追加动态上下文，该顺序自然就能得到满足。

#### 使用 ChatClient 流畅式 API (Using ChatClient Fluent API)

```java
String response = ChatClient.create(chatModel)
    .prompt()
    .system("You are an expert document analyst...")
    .user("Analyze this large document: " + document)
    .options(BedrockChatOptions.builder()
        .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
        .cacheOptions(BedrockCacheOptions.builder()
            .strategy(BedrockCacheStrategy.SYSTEM_ONLY)
            .build())
        .build())
    .call()
    .content();
```

### 使用示例 (Usage Example)

下面是一个完整示例，演示如何在跟踪成本的同时使用提示词缓存：

```java
// Create system content that will be reused multiple times
String largeSystemPrompt = "You are an expert software architect specializing in distributed systems...";
// (Ensure this is 1024+ tokens for cache effectiveness)

// First request - creates cache
ChatResponse firstResponse = chatModel.call(
    new Prompt(
        List.of(
            new SystemMessage(largeSystemPrompt),
            new UserMessage("What is microservices architecture?")
        ),
        BedrockChatOptions.builder()
            .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.SYSTEM_ONLY)
                .build())
            .maxTokens(500)
            .build()
    )
);

// Access cache-related token usage from metadata
Integer cacheWrite1 = (Integer) firstResponse.getMetadata()
    .getMetadata()
    .get("cacheWriteInputTokens");
Integer cacheRead1 = (Integer) firstResponse.getMetadata()
    .getMetadata()
    .get("cacheReadInputTokens");

System.out.println("Cache creation tokens: " + cacheWrite1);
System.out.println("Cache read tokens: " + cacheRead1);

// Second request with same system prompt - reads from cache
ChatResponse secondResponse = chatModel.call(
    new Prompt(
        List.of(
            new SystemMessage(largeSystemPrompt),  // Same prompt - cache hit
            new UserMessage("What are the benefits of event sourcing?")
        ),
        BedrockChatOptions.builder()
            .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.SYSTEM_ONLY)
                .build())
            .maxTokens(500)
            .build()
    )
);

Integer cacheWrite2 = (Integer) secondResponse.getMetadata()
    .getMetadata()
    .get("cacheWriteInputTokens");
Integer cacheRead2 = (Integer) secondResponse.getMetadata()
    .getMetadata()
    .get("cacheReadInputTokens");

System.out.println("Cache creation tokens: " + cacheWrite2); // Should be 0
System.out.println("Cache read tokens: " + cacheRead2);      // Should be > 0
```

### Token 用量跟踪 (Token Usage Tracking)

AWS Bedrock 通过响应提供缓存专用的指标。缓存指标可以通过两种方式访问：

#### 原生 Usage 对象（可观测性推荐）(Native Usage Object (Recommended for Observability))

对于可观测性处理器与指标采集，可通过原生 `TokenUsage` 对象访问缓存指标：

```java
import software.amazon.awssdk.services.bedrockruntime.model.TokenUsage;

ChatResponse response = chatModel.call(/* ... */);

// Access cache metrics from native TokenUsage object
TokenUsage tokenUsage = (TokenUsage) response.getMetadata()
    .getUsage()
    .getNativeUsage();

if (tokenUsage != null) {
    Integer cacheWrite = tokenUsage.cacheWriteInputTokens();
    Integer cacheRead = tokenUsage.cacheReadInputTokens();
    System.out.println("Cache write: " + cacheWrite + ", Cache read: " + cacheRead);
}
```

#### 元数据 Map（向后兼容）(Metadata Map (Backward Compatible))

出于向后兼容的考虑，缓存指标也可以通过元数据 Map 访问：

```java
ChatResponse response = chatModel.call(/* ... */);

// Access cache metrics from metadata Map
Integer cacheWrite = (Integer) response.getMetadata()
    .getMetadata()
    .get("cacheWriteInputTokens");
Integer cacheRead = (Integer) response.getMetadata()
    .getMetadata()
    .get("cacheReadInputTokens");
```

缓存专用指标包括：

* `cacheWriteInputTokens`：返回创建缓存条目时使用的 token 数量
* `cacheReadInputTokens`：返回从已有缓存条目中读取的 token 数量

当你首次发送带有缓存的提示词时：
- `cacheWriteInputTokens` 将大于 0
- `cacheReadInputTokens` 将为 0

当你再次发送同一缓存提示词时（在 5 分钟 TTL 内）：
- `cacheWriteInputTokens` 将为 0
- `cacheReadInputTokens` 将大于 0

### 真实场景用例 (Real-World Use Cases)

#### 法律文档分析 (Legal Document Analysis)

通过在多个问题之间缓存文档内容，高效分析大型法律合同或合规文档：

```java
// Load a legal contract (PDF or text)
String legalContract = loadDocument("merger-agreement.pdf"); // ~3000 tokens

// System prompt with legal expertise
String legalSystemPrompt = "You are an expert legal analyst specializing in corporate law. " +
    "Analyze the following contract and provide precise answers about terms, obligations, and risks: " +
    legalContract;

// First analysis - creates cache
ChatResponse riskAnalysis = chatModel.call(
    new Prompt(
        List.of(
            new SystemMessage(legalSystemPrompt),
            new UserMessage("What are the key termination clauses and associated penalties?")
        ),
        BedrockChatOptions.builder()
            .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.SYSTEM_ONLY)
                .build())
            .maxTokens(1000)
            .build()
    )
);

// Subsequent questions reuse cached document - 90% cost savings
ChatResponse obligationAnalysis = chatModel.call(
    new Prompt(
        List.of(
            new SystemMessage(legalSystemPrompt), // Same content - cache hit
            new UserMessage("List all financial obligations and payment schedules.")
        ),
        BedrockChatOptions.builder()
            .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.SYSTEM_ONLY)
                .build())
            .maxTokens(1000)
            .build()
    )
);
```

#### 批量代码审查 (Batch Code Review)

在缓存审查准则的同时，用一致的评审标准处理多个代码文件：

```java
// Define comprehensive code review guidelines
String reviewGuidelines = """
    You are a senior software engineer conducting code reviews. Apply these criteria:
    - Security vulnerabilities and best practices
    - Performance optimizations and memory usage
    - Code maintainability and readability
    - Testing coverage and edge cases
    - Design patterns and architecture compliance
    """;

List<String> codeFiles = Arrays.asList(
    "UserService.java", "PaymentController.java", "SecurityConfig.java"
);

List<String> reviews = new ArrayList<>();

for (String filename : codeFiles) {
    String sourceCode = loadSourceFile(filename);

    ChatResponse review = chatModel.call(
        new Prompt(
            List.of(
                new SystemMessage(reviewGuidelines), // Cached across all reviews
                new UserMessage("Review this " + filename + " code:\n\n" + sourceCode)
            ),
            BedrockChatOptions.builder()
                .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
                .cacheOptions(BedrockCacheOptions.builder()
                    .strategy(BedrockCacheStrategy.SYSTEM_ONLY)
                    .build())
                .maxTokens(800)
                .build()
        )
    );

    reviews.add(review.getResult().getOutput().getText());
}

// Guidelines cached after first request, subsequent reviews are faster and cheaper
```

#### 带知识库的客户支持 (Customer Support with Knowledge Base)

构建一个客户支持系统，缓存产品知识库以获得一致、准确的响应：

```java
// Load comprehensive product knowledge
String knowledgeBase = """
    PRODUCT DOCUMENTATION:
    - API endpoints and authentication methods
    - Common troubleshooting procedures
    - Billing and subscription details
    - Integration guides and examples
    - Known issues and workarounds
    """ + loadProductDocs(); // ~2500 tokens

@Service
public class CustomerSupportService {

    public String handleCustomerQuery(String customerQuery, String customerId) {
        ChatResponse response = chatModel.call(
            new Prompt(
                List.of(
                    new SystemMessage("You are a helpful customer support agent. " +
                        "Use this knowledge base to provide accurate solutions: " + knowledgeBase),
                    new UserMessage("Customer " + customerId + " asks: " + customerQuery)
                ),
                BedrockChatOptions.builder()
                    .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
                    .cacheOptions(BedrockCacheOptions.builder()
                        .strategy(BedrockCacheStrategy.SYSTEM_ONLY)
                        .build())
                    .maxTokens(600)
                    .build()
            )
        );

        return response.getResult().getOutput().getText();
    }
}

// Knowledge base is cached across all customer queries
// Multiple support agents can benefit from the same cached content
```

#### 多租户 SaaS 应用 (Multi-Tenant SaaS Application)

在不同租户之间缓存共享的工具定义，同时为每个租户定制系统提示词：

```java
// Shared tool definitions (cached once, used across all tenants)
List<FunctionToolCallback> sharedTools = createLargeToolRegistry(); // ~2000 tokens

// Tenant-specific configuration
@Service
public class MultiTenantAIService {

    public String processRequest(String tenantId, String userQuery) {
        // Load tenant-specific system prompt (changes per tenant)
        String tenantPrompt = loadTenantSystemPrompt(tenantId);

        ChatResponse response = chatModel.call(
            new Prompt(
                List.of(
                    new SystemMessage(tenantPrompt), // Tenant-specific, not cached
                    new UserMessage(userQuery)
                ),
                BedrockChatOptions.builder()
                    .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
                    .cacheOptions(BedrockCacheOptions.builder()
                        .strategy(BedrockCacheStrategy.TOOLS_ONLY)
                        .build())
                    .toolCallbacks(sharedTools) // Shared tools - cached
                    .maxTokens(500)
                    .build()
            )
        );

        return response.getResult().getOutput().getText();
    }
}

// Tools cached once, each tenant gets customized system prompt
```

### 最佳实践 (Best Practices)

1. **选择正确的策略**：
   - 对可复用的系统提示词与指令使用 `SYSTEM_ONLY`（适用于所有模型）
   - 当你有体积大且稳定的工具、但系统提示词动态变化时，使用 `TOOLS_ONLY`（仅限 Claude）
   - 当 system 与 tools 都体积大且稳定时，使用 `SYSTEM_AND_TOOLS`（仅限 Claude）
   - 在多轮对话中配合 ChatClient 的对话记忆使用 `CONVERSATION_HISTORY`
   - 使用 `NONE` 显式禁用缓存

2. **满足 token 要求**：重点关注缓存那些满足最低 token 要求的内容（大多数模型要求 1024+ tokens）。

3. **复用完全相同的内容**：缓存对提示词内容的精确匹配效果最好。即使只有很小的改动，也需要创建新的缓存条目。

4. **监控 token 用量**：通过元数据指标跟踪缓存效果：

   ```java
   Integer cacheWrite = (Integer) response.getMetadata().getMetadata().get("cacheWriteInputTokens");
   Integer cacheRead = (Integer) response.getMetadata().getMetadata().get("cacheReadInputTokens");
   if (cacheRead != null && cacheRead > 0) {
       System.out.println("Cache hit: " + cacheRead + " tokens saved");
   }
   ```

5. **策略化缓存放置**：实现会根据你所选策略自动把缓存断点放置在最优位置，确保符合 AWS Bedrock 的 4 个断点限制。

6. **缓存生命周期**：AWS Bedrock 缓存默认 TTL 为 5 分钟，但也支持 1 小时的 TTL 时长。每次访问缓存都会重置计时器。可以通过 `BedrockCacheOptions` 上的 `BedrockCacheTtl` 或 `spring.ai.bedrock.converse.chat.cache-options.ttl` 属性进行配置。

7. **模型兼容性**：注意模型特定的限制：
   - **Claude 模型**：支持所有缓存策略
   - **Amazon Nova 模型**：仅支持 `SYSTEM_ONLY` 与 `CONVERSATION_HISTORY`（不支持工具缓存）

8. **工具稳定性**：使用 `TOOLS_ONLY`、`SYSTEM_AND_TOOLS` 或 `CONVERSATION_HISTORY` 策略时，请确保工具保持稳定。修改工具定义会因级联失效（cascade invalidation）而使所有下游缓存断点失效。

### 缓存失效与级联行为 (Cache Invalidation and Cascade Behavior)

AWS Bedrock 遵循带有级联失效的分层缓存模型：

**缓存层级（Cache Hierarchy）**：`Tools → System → Messages`

每一层的变化都会使该层及其后续所有层失效：

| 发生变更的层级 (What Changes) | Tools 缓存 | System 缓存 | Messages 缓存 |
| --- | --- | --- | --- |
| Tools | ❌ 失效 | ❌ 失效 | ❌ 失效 |
| System | ✅ 有效 | ❌ 失效 | ❌ 失效 |
| Messages | ✅ 有效 | ✅ 有效 | ❌ 失效 |

**使用 `SYSTEM_AND_TOOLS` 策略的示例**：

```java
// Request 1: Cache both tools and system
ChatResponse r1 = chatModel.call(
    new Prompt(
        List.of(new SystemMessage("System prompt"), new UserMessage("Question")),
        BedrockChatOptions.builder()
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.SYSTEM_AND_TOOLS)
                .build())
            .toolCallbacks(tools)
            .build()
    )
);
// Result: Both caches created

// Request 2: Change only system prompt (tools same)
ChatResponse r2 = chatModel.call(
    new Prompt(
        List.of(new SystemMessage("DIFFERENT system prompt"), new UserMessage("Question")),
        BedrockChatOptions.builder()
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.SYSTEM_AND_TOOLS)
                .build())
            .toolCallbacks(tools) // SAME tools
            .build()
    )
);
// Result: Tools cache HIT (reused), system cache MISS (recreated)

// Request 3: Change tools (system same as Request 2)
ChatResponse r3 = chatModel.call(
    new Prompt(
        List.of(new SystemMessage("DIFFERENT system prompt"), new UserMessage("Question")),
        BedrockChatOptions.builder()
            .cacheOptions(BedrockCacheOptions.builder()
                .strategy(BedrockCacheStrategy.SYSTEM_AND_TOOLS)
                .build())
            .toolCallbacks(newTools) // DIFFERENT tools
            .build()
    )
);
// Result: BOTH caches MISS (tools change invalidates everything downstream)
```

### 实现细节 (Implementation Details)

Spring AI 中的提示词缓存实现遵循以下关键设计原则：

1. **策略化缓存放置**：缓存断点会根据所选策略自动放置在最优位置，确保符合 AWS Bedrock 的 4 个断点限制。

2. **提供商可移植性**：缓存配置通过 `BedrockChatOptions` 完成，而不是配置在各个消息上，从而在不同 AI 提供商之间切换时保持兼容性。

3. **线程安全**：缓存断点跟踪采用线程安全机制实现，以正确处理并发请求。

4. **UNION 类型模式**：AWS SDK 使用 UNION 类型，缓存点作为独立的块添加，而不是作为属性。这与直接调用 API 的方式不同，但可确保类型安全与 API 合规。

5. **增量缓存**：`CONVERSATION_HISTORY` 策略把缓存断点放置在最后一条用户消息上，从而实现增量缓存——每个对话轮次都建立在之前已缓存的前缀之上。

### 成本考量 (Cost Considerations)

AWS Bedrock 针对提示词缓存的定价（近似值，因模型而异）：

* **缓存写入（Cache writes）**：比基础输入 token 贵约 25%
* **缓存读取（Cache reads）**：便宜约 90%（仅为基础输入 token 价格的 10%）
* **盈亏平衡点**：只需 1 次缓存读取，你就已经省下钱了

**成本计算示例**：

```java
// System prompt: 2000 tokens
// User question: 50 tokens

// Without caching (5 requests):
// Cost: 5 × (2000 + 50) = 10,250 tokens at base rate

// With caching (5 requests):
// Request 1: 2000 tokens × 1.25 (cache write) + 50 = 2,550 tokens
// Requests 2-5: 4 × (2000 × 0.10 (cache read) + 50) = 4 × 250 = 1,000 tokens
// Total: 2,550 + 1,000 = 3,550 tokens equivalent

// Savings: (10,250 - 3,550) / 10,250 = 65% cost reduction
```

## 工具调用 (Tool Calling)

`BedrockProxyChatModel` 支持工具调用。模型可以请求执行工具，但不会自行运行工具——由 Spring AI 负责执行。

对大多数应用而言，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor`——参见 [[065 Tool Calling|工具调用 (Tool Calling)]]。如果需要底层控制、由你自己驱动循环（例如在同时使用工具调用与提示词缓存时），请参见 [[068 ChatModel Tool Calling|ChatModel 工具调用 (ChatModel Tool Calling)]]。

### 带工具调用的推理 (Reasoning with Tool Calls)

当启用扩展思考（extended thinking）且模型决定调用工具时，该响应中带签名的推理块（reasoning blocks）会被自动保留，并在后续请求中与工具结果一起回放。Amazon Bedrock 要求在回放时必须包含这些推理块——省略它们会导致 API 错误。

无需任何特殊配置。无论你使用自动管理的工具循环（`ChatClient` 配合 `ToolCallingAdvisor`），还是通过 `ToolCallingManager` 手动驱动循环，Spring AI 都会透明地处理回放。

## 结构化输出 (Structured Output)

AWS Bedrock 通过 JSON Schema 支持原生结构化输出，确保模型生成的响应严格符合你指定的结构。该特性适用于[受支持的模型 (supported models)](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference-supported-models-features.html)，包括 Anthropic Claude 与 Amazon Nova。

### 使用 ChatClient 与原生结构化输出 (Using ChatClient with Native Structured Output)

使用结构化输出最简单的方式是配合 `ChatClient` 高层 API 与 `ENABLE_NATIVE_STRUCTURED_OUTPUT` 顾问器：

```java
record ActorsFilms(String actor, List<String> movies) {}

ActorsFilms actorsFilms = ChatClient.create(chatModel).prompt()
    .options(ToolCallingChatOptions.builder()
        .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
        .build())
    .advisors(AdvisorParams.ENABLE_NATIVE_STRUCTURED_OUTPUT)
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class);
```

这种方式会自动完成：

- 根据你的 Java 类生成 JSON schema
- 通过 AWS Bedrock 的 `OutputConfig` API 在 `BedrockChatOptions` 上设置 `outputSchema`
- 把 JSON 响应解析为你指定的类型

### 直接使用 outputSchema (Using outputSchema Directly)

如果需要更强的控制力，你可以直接在 `BedrockChatOptions` 上设置 JSON schema：

```java
String jsonSchema = """
        {
            "type": "object",
            "properties": {
                "actor": { "type": "string" },
                "movies": {
                    "type": "array",
                    "items": { "type": "string" }
                }
            },
            "required": ["actor", "movies"],
            "additionalProperties": false
        }
        """;

ChatResponse response = chatModel.call(
    new Prompt("Generate the filmography for a random actor.",
        BedrockChatOptions.builder()
            .model("us.anthropic.claude-haiku-4-5-20251001-v1:0")
            .outputSchema(jsonSchema)
            .build()));

String content = response.getResult().getOutput().getText();
```

> **注意**：在构造 `OutputConfig` 时，AWS Bedrock 结构化输出内部使用固定的 schema 名称 `response_schema`。schema JSON 会被直接传递给 AWS SDK 的 `JsonSchemaDefinition`。

更多信息请参阅 [[009 Structured Output|结构化输出 (Structured Output)]] 文档。

## 多模态 (Multimodal)

多模态（Multimodality）指的是模型能够同时理解并处理来自多种来源的信息，包括文本、图像、视频、pdf、doc、html、md 以及更多数据格式。

Bedrock Converse API 支持多模态输入，包括文本与图像输入，并可基于组合输入生成文本响应。

你需要一个支持多模态输入的模型，例如 Anthropic Claude 或 Amazon Nova 模型。

### 图像 (Images)

对于支持视觉多模态的[模型 (models)](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference-supported-models-features.html)，例如 Amazon Nova、Anthropic Claude、Llama 3.2，Bedrock Converse API 允许你在 payload 中包含多张图像。这些模型可以分析传入的图像并回答问题、对图像进行分类，以及根据所提供的指令对图像进行总结。

目前，Bedrock Converse 支持 `image/jpeg`、`image/png`、`image/gif` 与 `image/webp` mime 类型的 `base64` 编码图像。

Spring AI 的 `Message` 接口通过引入 `Media` 类型来支持多模态 AI 模型。它包含消息中媒体附件的数据与信息，使用 Spring 的 `org.springframework.util.MimeType` 以及 `java.lang.Object` 承载原始媒体数据。

下面是一个简单代码示例，演示用户文本与图像的组合。

```java
String response = ChatClient.create(chatModel)
    .prompt()
    .user(u -> u.text("Explain what do you see on this picture?")
        .media(Media.Format.IMAGE_PNG, new ClassPathResource("/test.png")))
    .call()
    .content();

logger.info(response);
```

它以 `test.png` 图像作为输入：

![多模态测试图像 (Multimodal Test Image)](https://docs.spring.io/spring-ai/reference/_images/multimodal.test.png)

并附带文本消息 "Explain what do you see on this picture?"，生成的响应大致如下：

```none
The image shows a close-up view of a wire fruit basket containing several pieces of fruit.
...
```

### 视频 (Video)

[Amazon Nova 模型 (Amazon Nova models)](https://docs.aws.amazon.com/nova/latest/userguide/modalities-video.html)允许你在 payload 中包含单个视频，视频可以以 base64 格式提供，也可以通过 Amazon S3 URI 提供。

目前，Bedrock Nova 支持 `video/x-matroska`、`video/quicktime`、`video/mp4`、`video/webm`、`video/x-flv`、`video/mpeg`、`video/x-ms-wmv` 与 `video/3gpp` mime 类型的视频。

Spring AI 的 `Message` 接口通过引入 `Media` 类型来支持多模态 AI 模型。它包含消息中媒体附件的数据与信息，使用 Spring 的 `org.springframework.util.MimeType` 以及 `java.lang.Object` 承载原始媒体数据。

下面是一个简单代码示例，演示用户文本与视频的组合。

```java
String response = ChatClient.create(chatModel)
    .prompt()
    .user(u -> u.text("Explain what do you see in this video?")
        .media(Media.Format.VIDEO_MP4, new ClassPathResource("/test.video.mp4")))
    .call()
    .content();

logger.info(response);
```

它以 `test.video.mp4` 视频作为输入：

![多模态测试视频 (Multimodal Test Video)](https://docs.spring.io/spring-ai/reference/_images/test.video.jpeg)

并附带文本消息 "Explain what do you see in this video?"，生成的响应大致如下：

```none
The video shows a group of baby chickens, also known as chicks, huddled together on a surface
...
```

### 文档 (Documents)

对某些模型而言，Bedrock 允许你通过 Converse API 的文档支持在 payload 中包含文档，文档可以以字节（bytes）形式提供。文档支持有两种不同的变体，说明如下：

- **文本文档类型（Text document types）**（txt、csv、html、md 等），其重点在于文本理解。这类用例包括基于文档的文本元素来回答问题。
- **媒体文档类型（Media document types）**（pdf、docx、xlsx），其重点在于基于视觉的理解来回答问题。这类用例包括基于图表、图形等来回答问题。

目前，Anthropic 的 [PDF 支持（beta）(PDF support (beta))](https://docs.anthropic.com/en/docs/build-with-claude/pdf-support) 与 Amazon Bedrock Nova 模型支持文档多模态。

下面是一个简单代码示例，演示用户文本与媒体文档的组合。

```java
String response = ChatClient.create(chatModel)
    .prompt()
    .user(u -> u.text(
            "You are a very professional document summarization specialist. Please summarize the given document.")
        .media(Media.Format.DOC_PDF, new ClassPathResource("/spring-ai-reference-overview.pdf")))
    .call()
    .content();

logger.info(response);
```

它以 `spring-ai-reference-overview.pdf` 文档作为输入：

![多模态测试 PNG (Multimodal Test PNG)](https://docs.spring.io/spring-ai/reference/_images/test.pdf.png)

并附带文本消息 "You are a very professional document summarization specialist. Please summarize the given document."，生成的响应大致如下：

```none
**Introduction:**
- Spring AI is designed to simplify the development of applications with artificial intelligence (AI) capabilities, aiming to avoid unnecessary complexity.
...
```

## 示例控制器 (Sample Controller)

创建一个新的 Spring Boot 项目，并在依赖中添加 `spring-ai-starter-model-bedrock-converse`。

在 `src/main/resources` 下添加一个 `application.properties` 文件：

```properties
spring.ai.bedrock.aws.region=eu-central-1
spring.ai.bedrock.aws.timeout=10m
spring.ai.bedrock.aws.access-key=${AWS_ACCESS_KEY_ID}
spring.ai.bedrock.aws.secret-key=${AWS_SECRET_ACCESS_KEY}
# session token is only required for temporary credentials
spring.ai.bedrock.aws.session-token=${AWS_SESSION_TOKEN}

spring.ai.bedrock.converse.chat.temperature=0.8
spring.ai.bedrock.converse.chat.top-k=15
```

下面是一个使用该对话模型的示例控制器：

```java
@RestController
public class ChatController {

    private final ChatClient chatClient;

    @Autowired
    public ChatController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping("/ai/generate")
    public Map generate(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        return Map.of("generation", this.chatClient.prompt(message).call().content());
    }

    @GetMapping("/ai/generateStream")
    public Flux<ChatResponse> generateStream(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        return this.chatClient.prompt(message).stream().content();
    }
}
```

## 相关笔记

- [[015 Chat Models]]
- [[004 Chat Client API]]
- [[064 Chat Memory]]
- [[065 Tool Calling]]
- [[009 Structured Output]]
