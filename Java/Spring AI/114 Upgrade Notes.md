---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/upgrade-notes.html
status: 已完成
---

# 升级说明 (Upgrade Notes)

> 原文：https://docs.spring.io/spring-ai/reference/upgrade-notes.html（Spring AI 2.0.2 Reference）

## 升级到 2.0.2 (Upgrading to 2.0.2)

### 语音合成与转录模型的观测 (Observations for Text-to-Speech and Transcription Models)

OpenAI 的文本转语音（text-to-speech）模型和转录（transcription）模型、ElevenLabs 的文本转语音模型以及 Stability AI 的图像模型，现在会在存在 `ObservationRegistry` 时上报观测（Observations）（`gen_ai.client.operation`，其中 `gen_ai.operation.name` 被设置为 `text_to_speech`、`transcription` 或 `image`）。配置了注册表（registry）的应用程序将看到针对这些调用的新指标序列（metric series）和 span。内容日志处理器（content logging handlers）默认是关闭的；参见 [[Java/Spring AI/Reference/106 Observability|可观测性 (Observability)]]。

### Neo4j Chat Memory Repository

#### 过期的索引被正确的属性索引取代 (Stale indexes replaced with correct property indexes)

`Neo4jChatMemoryRepositoryConfig` 创建的索引引用了错误的节点属性，因此始终为空，导致每次会话查找都回退为全标签扫描（full label scan）。

##### 影响

现有部署中存在两个过期索引，它们索引的是任何节点都不具备的属性：

- `session_conversation_id_index`（位于 `Session.conversationId` 上，而仓库实际查询的是 `Session.id`）
- `message_index_index`（位于 `Message.index` 上，而仓库实际按 `Message.idx` 排序）

启动时会创建两个使用正确属性的新索引：

- `session_id_index`（位于 `Session.id` 上）
- `message_idx_index`（位于 `Message.idx` 上）

##### 迁移

过期索引无害，但会浪费空间。升级后请手动删除它们：

```cypher
DROP INDEX session_conversation_id_index IF EXISTS;
DROP INDEX message_index_index IF EXISTS;
```

## 升级到 2.0.1 (Upgrading to 2.0.1)

### Redis Chat Memory Repository 自动配置模块重命名 (Redis Chat Memory Repository Auto-Configuration Module Renaming)

Redis 聊天记忆（chat memory）自动配置模块已重命名为 `spring-ai-autoconfigure-model-chat-memory-repository-redis`。

#### 影响

Redis 聊天记忆自动配置模块的构件 ID（artifact ID）和配置属性已变更：

- **构件（Artifact）：** `spring-ai-autoconfigure-model-chat-memory-redis` → `spring-ai-autoconfigure-model-chat-memory-repository-redis`
- **配置属性：** `spring.ai.chat.memory.redis.*` → `spring.ai.chat.memory.repository.redis.*`

#### 迁移

- 更新你的 Maven/Gradle 依赖，使用新的构件 ID：

```xml
<!-- Before -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-autoconfigure-model-chat-memory-redis</artifactId>
</dependency>

<!-- After -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-autoconfigure-model-chat-memory-repository-redis</artifactId>
</dependency>
```

- 更新你的配置属性，使用新的前缀：

```properties
# Before
spring.ai.chat.memory.redis.*=xxx

# After
spring.ai.chat.memory.repository.redis.*=xxx
```

#### 平滑过渡 (Smooth Transition)

新模块提供了从弃用模块平滑过渡的途径：

- 弃用的 `spring-ai-autoconfigure-model-chat-memory-redis` 模块仍然存在，并通过传递依赖（transitive dependency）依赖新模块，因此现有依赖无需更改即可继续工作。
- 弃用的 `RedisChatMemoryProperties`（`spring.ai.chat.memory.redis`）将每个属性委托给当前的 `RedisChatMemoryRepositoryProperties`（`spring.ai.chat.memory.repository.redis`），与本页下文 `.options` 弃用所使用的委托机制相同，因此现有属性配置可继续工作。

> **NOTE**：弃用的模块与旧配置前缀都将在未来的版本中被移除。

### Mistral AI 内容审核类别重构 (Mistral AI Moderation Categories Restructured)

Mistral AI 的内容审核（moderation）模型已从 `mistral-moderation-2411`（2026 年 6 月 30 日退役）迁移到 `mistral-moderation-2603`。作为此次迁移的一部分，单一的 `dangerousAndCriminalContent` 类别被拆分为两个不同的类别：`dangerous` 和 `criminal`。同时还新增了一个 `jailbreaking` 类别。

#### 影响

`Categories` 和 `CategoryScores` 上的以下方法已被弃用，并将在未来的版本中移除：

- `Categories.isDangerousAndCriminalContent()`
- `Categories.Builder.dangerousAndCriminalContent(boolean)`
- `CategoryScores.getDangerousAndCriminalContent()`
- `CategoryScores.Builder.dangerousAndCriminalContent(double)`

#### 迁移

将弃用的 `dangerousAndCriminalContent` 方法的用法替换为新的 `criminal` 和 `dangerous` 等价方法：

```java
// Before
boolean flagged = categories.isDangerousAndCriminalContent();
double score = categoryScores.getDangerousAndCriminalContent();

Categories categories = Categories.builder()
    .dangerousAndCriminalContent(true)
    .build();

// After
boolean flagged = categories.isCriminal() || categories.isDangerous();
double score = categoryScores.getCriminal() + categoryScores.getDangerous();

Categories categories = Categories.builder()
    .criminal(true)
    .dangerous(true)
    .build();
```

你还可以检查新的 `jailbreaking` 类别，该类别没有先前的等价物：

```java
boolean jailbreakAttempt = categories.isJailbreaking();
double jailbreakScore = categoryScores.getJailbreaking();
```

### Mistral AI 聊天模型枚举更新 (Mistral AI Chat Model Enumeration Updated)

`MistralAiApi.ChatModel` 已更新，以跟踪 Mistral AI 的[当前模型阵容](https://docs.mistral.ai/models/overview#legacy-models)。其中若干常量指向了 Mistral AI 此后已退役的模型。

#### 影响

- `ChatModel.MAGISTRAL_MEDIUM`、`ChatModel.MAGISTRAL_SMALL`、`ChatModel.DEVSTRAL` 和 `ChatModel.OPEN_MISTRAL_NEMO` 已被移除。它们所指向的模型（`magistral-medium-latest`、`magistral-small-latest`、`devstral-latest`、`open-mistral-nemo`）均已过退役日期，因此引用这些常量的代码将无法再编译。
- `ChatModel.MISTRAL_SMALL` 现在指向 `mistral-small-2603`（此前为 `mistral-small-latest`）。
- `ChatModel.MISTRAL_MEDIUM` 现在指向 `mistral-medium-3-5`（此前为 `mistral-medium-latest`）。
- `ChatModel.MISTRAL_LARGE` 现在也指向 `mistral-medium-3-5`。Mistral Large 已退役，Mistral AI 推荐以 Mistral Medium 3.5 作为其替代；`MISTRAL_LARGE` 仅保留为别名以向后兼容。

#### 迁移

将任何对已移除常量的引用替换为受支持的模型：

```java
// Before
String model = MistralAiApi.ChatModel.MAGISTRAL_MEDIUM.getValue();

// After
String model = MistralAiApi.ChatModel.MISTRAL_MEDIUM.getValue();
```

如果你依赖 Magistral 的推理（"thinking"）输出，请改用 `MistralAiApi.ChatCompletionRequest.ReasoningEffort`，并与 `MISTRAL_SMALL` 或 `MISTRAL_MEDIUM` 一起使用。

### MCP 工具异常处理 (MCP Tool Exception Handling)

#### 变更：`@McpTool` 异常处理现在与 `@Tool` 保持一致 (Changed: `@McpTool` Exception Handling Now Mirrors `@Tool`)

带 `@McpTool` 注解的服务端方法的异常处理约定已与 `@Tool` 对齐。此前，`@McpTool` 方法抛出的所有异常——包括声明的受检异常（checked exceptions）、`Error` 子类型以及协议级的 `McpError`——都会被捕获，并被静默转换为一个错误的 `CallToolResult` 传给模型。从 2.0.1 开始，异常分派遵循 `@Tool` 所使用的同一种基于类型（type-based）的规则：

| 异常类型 | 行为 |
| --- | --- |
| `RuntimeException`（非 `McpError`） | 转换为错误的 `CallToolResult` 并传给模型 |
| 声明的受检异常 | 作为 `UndeclaredThrowableException` 向上冒泡——硬性失败，永远不会到达模型 |
| `Error` 子类型 | 原样向上冒泡——硬性失败 |
| `McpError` | 原样向上冒泡——硬性失败（协议级信号，例如 URL elicitation） |

##### 影响

那些故意抛出受检异常或 `Error` 来指示问题、并期望异常作为错误消息传达给模型的 `@McpTool` 方法，现在会改为传播该异常。

##### 迁移

如果你的 `@McpTool` 方法抛出受检异常或 `Error`，并且你希望模型看到错误消息，请在方法体内抛出之前将其转换为 `RuntimeException`（或其子类型）：

```java
// Before — checked exception was silently converted to an error result
@McpTool(description = "Look up an order")
public String lookupOrder(String orderId) throws NotFoundException {
    throw new NotFoundException("Order not found: " + orderId);
}

// After — wrap in RuntimeException to convey error to model,
//         or remove the checked-exception declaration and let it propagate
@McpTool(description = "Look up an order")
public String lookupOrder(String orderId) {
    throw new RuntimeException("Order not found: " + orderId); // reaches model as error result
}
```

如果你希望受检异常成为硬性失败，则无需任何更改——它默认已经会作为 `UndeclaredThrowableException` 冒泡。

#### 已弃用：`toolCallExceptionClass` 构造器参数 (Deprecated: `toolCallExceptionClass` Constructor Parameter)

以下类上的 `toolCallExceptionClass` 参数已被弃用，并将在 2.1.0 中移除。它在运行时会被忽略——异常分派现在是基于类型（type-based），而非基于类（class-based）：

- `SyncMcpToolMethodCallback(ReturnMode, Method, Object, Class<? extends Throwable>)`
- `AsyncMcpToolMethodCallback(ReturnMode, Method, Object, Class<? extends Throwable>)`
- `SyncStatelessMcpToolMethodCallback(ReturnMode, Method, Object, Class<? extends Throwable>)`
- `AsyncStatelessMcpToolMethodCallback(ReturnMode, Method, Object, Class<? extends Throwable>)`
- `AbstractMcpToolProvider.doGetToolCallException()`

##### 迁移

使用三参数构造器。`toolCallExceptionClass` 参数仍会被接受，但不再有任何效果：

```java
// Before
new SyncMcpToolMethodCallback(ReturnMode.TEXT, method, provider, Exception.class);

// After
new SyncMcpToolMethodCallback(ReturnMode.TEXT, method, provider);
```

### 工具调用 (Tool Calling)

#### 新增：工具调用次数限制 (New: Tool Call Limits)

`DefaultToolCallingManager` 现在会对每一轮（turn）的工具调用设置上限——每个工具 `DefaultToolCallingManager.DEFAULT_MAX_CALLS_PER_TOOL`（40 次），总体 `DEFAULT_MAX_TOTAL_TOOL_CALLS`（150 次）——而此前完全没有限制。

由于这些默认值相当宽裕，大多数应用不会察觉。如果正当的工作负载超出了它们，可以通过 `ToolCallingManager.builder().maxCallsPerTool(...)` / `.unlimitedCallsPerTool()`（或 `spring.ai.tools.limits.*` 属性）来提高或取消限制。参见 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用次数限制 (Tool Call Limits)#tool-call-limits]]。

#### 变更：`ToolCallingAdvisor` 的 Usage 现在跨循环累积 (Changed: `ToolCallingAdvisor` Usage Now Accumulated Across the Loop)

`ToolCallingAdvisor` 现在会汇总工具调用循环中每一次内部模型调用的 token 用量（usage），而不再只在最终的 `ChatClientResponse` 上暴露最后一次调用的 `Usage`。在一轮工具调用交互后断言精确 `Usage`/token 数量的代码或测试，将观察到更高的、现在为累积值的数字。无需更改 API。

### OpenAI

#### 变更：Tool Calling 严格模式 (Strict Mode) 现在默认为 `false` (Changed: Tool Calling Strict Mode Now Defaults to `false`)

`OpenAiChatModel` 不再将工具 schema 默认为 `strict(true)`。`JsonSchemaGenerator` 现在从 `required` 中省略可选参数，而不是使用 OpenAI 严格模式所要求的可空类型（nullable-type）模式，因此在旧默认值下，任何带有可选参数的工具都会被 OpenAI 以 400 错误拒绝。

##### 影响

依赖隐式 `strict(true)` 默认值的工具，现在除非显式请求，否则将以非严格（non-strict）方式发送。这只影响 OpenAI 自身的 schema 遵守性检查；工具执行和结果不变。

##### 迁移

通过 `OpenAiChatOptions#strict(true)` 重新选择启用（opt back in）。启用后，可选参数会自动扩展为可空类型并回填到 `required` 中，使 schema 仍然满足 OpenAI 的严格模式契约：

```java
OpenAiChatOptions options = OpenAiChatOptions.builder()
    .strict(true)
    .build();
```

#### 变更：`OpenAiAudioSpeechModel` 流式现在发出真实音频块 (Changed: `OpenAiAudioSpeechModel` Streaming Now Emits Real Audio Chunks)

`OpenAiAudioSpeechModel.stream(TextToSpeechPrompt)` 此前会缓冲整个响应并将其作为单个 `Flux` 元素发出。现在它向 OpenAI 请求 `stream_format=audio`，并随到达随发出各个数据块（chunk）。

##### 影响

只消费 `Flux` 第一个元素（例如通过 `blockFirst()`）、并假设它包含完整音频的代码，现在只会得到第一个数据块。

##### 迁移

拼接（concatenate）每一个发出的数据块，而不是取第一个元素。完整示例参见 [[Java/Spring AI/Reference/Models/audio/057 Text-to-Speech API|桥接流式响应 (Bridging a Streaming Response)#streaming-consume-inputstream]]。

### TranscriptionModel 现在继承 StreamingTranscriptionModel (TranscriptionModel Now Extends StreamingTranscriptionModel)

`TranscriptionModel` 现在继承 `StreamingTranscriptionModel`，使流式转录（streaming transcription）成为每个转录模型的一等能力。

`StreamingTranscriptionModel` 提供了默认的 `stream(AudioTranscriptionPrompt)` 实现，返回 `Flux.error(new UnsupportedOperationException(...))`，因此现有的 `TranscriptionModel` 自定义实现无需更改即可继续编译。

#### 影响

在未重写该方法的自定义实现上调用 `stream()`，将返回一个发出 `UnsupportedOperationException` 的 `Flux`。

#### 迁移

如果你的自定义 `TranscriptionModel` 需要支持流式转录，请重写 `stream(AudioTranscriptionPrompt)` 方法。你可以提供原生流式实现，也可以将同步的 `call()` 结果包装为单元素 `Flux`：

```java
public class CustomTranscriptionModel implements TranscriptionModel {

    @Override
    public AudioTranscriptionResponse call(AudioTranscriptionPrompt prompt) {
        // ...
    }

    @Override
    public Flux<AudioTranscriptionResponse> stream(AudioTranscriptionPrompt prompt) {
        // Wrap the synchronous call result as a single-element Flux
        return Flux.just(call(prompt));
    }
}
```

如果不需要流式，则无需任何操作——默认实现会被自动继承。

### Media Builder：类型化的 `data()` 重载取代 `data(Object)` (Media Builder: Typed `data()` Overloads Replace `data(Object)`)

`Media.Builder.data(Object)` 已被类型化重载取代：`data(byte[])`、`data(String)`、`data(URI)`、`data(URL)` 和 `data(Resource)`。

#### 影响

以静态类型为 `Object` 的参数调用 `.data(...)` 的代码将无法再编译——没有匹配的重载。

#### 迁移

在调用 `.data(...)` 之前收窄为具体类型：

```java
// Before
Object data = getMediaData();
Media.builder().mimeType(mimeType).data(data).build();

// After
Object data = getMediaData();
if (data instanceof byte[] bytes) {
    Media.builder().mimeType(mimeType).data(bytes).build();
}
else if (data instanceof String s) {
    Media.builder().mimeType(mimeType).data(s).build();
}
```

### 工具解析回退默认禁用 (Tool Resolution Fallback Disabled by Default)

用于解析并执行那些注册为 Bean 但未附加到请求上的工具的解析回退（resolution fallback），现在默认被禁用。此前，当模型返回一个针对未附加到请求上的工具的工具调用时，`DefaultToolCallingManager` 会回退到应用级的 `ToolCallbackResolver`（由应用上下文中的每个 `ToolCallback` Bean 支撑）并执行解析到的工具。从 2.0.1 开始，附加到请求上的工具——通过 `.tools(...)`、`.defaultTools(...)` 或 `ToolCallingChatOptions.toolCallbacks(...)`——是能够为该请求执行的唯一工具。

要恢复先前的行为，请重新启用解析回退：

```properties
spring.ai.tools.resolution.fallback.enabled=true
```

直接构造 `ToolCallingManager` 时，改用 builder 开关：

```java
ToolCallingManager toolCallingManager = ToolCallingManager.builder()
    .toolCallbackResolver(toolCallbackResolver)
    .resolutionFallbackEnabled(true) // default is false
    .build();
```

详情参见 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具解析 (Tool Resolution)#tool-resolution]]。

## 升级到 2.0.0 (Upgrading to 2.0.0)

本节涵盖从 Spring AI 1.1.x 升级到 2.0.0 时的所有破坏性变更和迁移步骤。

### Advisors

#### `spring-ai-advisors-vector-store` 重命名为 `spring-ai-vector-store-advisor`

`spring-ai-advisors-vector-store` 模块已重命名为 `spring-ai-vector-store-advisor`，以更好地与其他 Spring AI 模块的命名约定保持一致。

#### 新增：`ToolSearchToolCallingAdvisor` 自动配置与 Starter (New: `ToolSearchToolCallingAdvisor` Auto-Configuration and Starter)

现在提供了 Spring Boot 自动配置（`spring-ai-autoconfigure-tool-search-advisor`）和配套的 starter（`spring-ai-starter-tool-search-advisor`）。启用后，`ToolSearchToolCallingAdvisor` 会替换自动配置的 `ChatClient` 中默认的 `ToolCallingAdvisor`，将每次调用发送给 LLM 的工具定义限制为仅最相关的那些（通过关键词或语义搜索）。

添加 starter 并设置属性即可选择启用：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-tool-search-advisor</artifactId>
</dependency>
```

```properties
spring.ai.chat.client.tool-search-advisor.enabled=true

# Choose the index type: regex (default), lucene, or vector
spring.ai.chat.client.tool-search-advisor.tool-index-type=regex
```

`regex` 索引不需要任何额外依赖。`lucene` 索引需要 classpath 上有 `org.apache.lucene:lucene-core`。`vector` 索引需要一个 `VectorStore` Bean（classpath 上有 `spring-ai-vector-store`）。

#### 变更：`Advisor.DEFAULT_CHAT_MEMORY_PRECEDENCE_ORDER` 默认值 (Changed: `Advisor.DEFAULT_CHAT_MEMORY_PRECEDENCE_ORDER` default value)

`Advisor.DEFAULT_CHAT_MEMORY_PRECEDENCE_ORDER` 从 `Ordered.HIGHEST_PRECEDENCE + 1000` 变更为 `Ordered.HIGHEST_PRECEDENCE + 200`，使记忆 advisor 在默认顺序下位于 `ToolCallingAdvisor`（`HIGHEST_PRECEDENCE + 300`）的*外部*。

`ToolCallingAdvisor` 现在默认在工具调用迭代内部跨轮管理对话历史。记忆 advisor 只存储最终的用户/助手交互，从不将工具调用消息写入 `ChatMemoryRepository`。这是正确的默认行为，因为大多数仓库实现并不支持这些消息类型。

如果你需要在循环*内部*使用记忆（例如配合 `InMemoryChatMemoryRepository`），请将 advisor 顺序显式设置为高于 `ToolCallingAdvisor.DEFAULT_ORDER`，并调用 `.disableInternalConversationHistory()`：

```java
var toolCallingAdvisor = ToolCallingAdvisor.builder()
    .disableInternalConversationHistory()
    .build();
var chatMemoryAdvisor = MessageChatMemoryAdvisor.builder(chatMemory)
    .advisorOrder(Ordered.HIGHEST_PRECEDENCE + 400)
    .build();
```

> **TIP**：[spring-ai-session](https://github.com/spring-ai-community/spring-ai-session) 社区项目提供了一个具备会话感知（session-aware）的记忆实现，它完整支持工具调用消息，并且可以安全地与任何后端一起在工具调用循环内部使用。它计划在 Spring AI 2.1 中取代 `ChatMemory`。详情参见 [spring-ai-session 文档](https://spring-ai-community.github.io/spring-ai-session/latest-snapshot/)。

### 工具调用 (Tool Calling)

#### 移除：`ToolCallingChatOptions` 中的 `internalToolExecutionEnabled` (Removed: `internalToolExecutionEnabled` from `ToolCallingChatOptions`)

`internalToolExecutionEnabled` 选项已从 `ToolCallingChatOptions` 和所有供应商特定的 `ChatOptions` 类（例如 `OpenAiChatOptions`、`AnthropicChatOptions`）中移除。对应的 Spring Boot 配置属性 `spring.ai.<provider>.chat.internal-tool-execution-enabled` 也已被移除。

##### 影响

设置 `.internalToolExecutionEnabled(false)` 以选择用户控制工具执行的代码将无法再编译。设置 `.internalToolExecutionEnabled(true)`（显式启用内部循环）的代码也将无法再编译，且其所隐含的行为已不复存在——按模型（per-model）的内部工具执行已从所有 `ChatModel` 实现中移除。

##### 迁移

移除所有对 `.internalToolExecutionEnabled(...)` 的调用。推荐的做法是：

- **通过 `ChatClient` 使用 `ToolCallingAdvisor`**（推荐）——存在工具时自动注册；无需标志。
- **通过直接使用 `ChatModel` 实现用户控制循环**——只需不使用 `ToolCallingAdvisor` 而直接调用 `ChatModel`。工具调用不会被自动执行；自行检查 `chatResponse.hasToolCalls()` 并用 `ToolCallingManager` 驱动循环。

```java
// Before
ChatOptions options = ToolCallingChatOptions.builder()
    .toolCallbacks(ToolCallbacks.from(new MyTools()))
    .internalToolExecutionEnabled(false)   // <-- remove this line
    .build();

// After
ChatOptions options = ToolCallingChatOptions.builder()
    .toolCallbacks(ToolCallbacks.from(new MyTools()))
    .build();
```

#### 移除：`ToolExecutionEligibilityPredicate` 与 `DefaultToolExecutionEligibilityPredicate` (Removed: `ToolExecutionEligibilityPredicate` and `DefaultToolExecutionEligibilityPredicate`)

`ToolExecutionEligibilityPredicate`（自 2.0.0 起已弃用）及其默认实现 `DefaultToolExecutionEligibilityPredicate` 已被移除。这些接口将基于选项的策略检查（`internalToolExecutionEnabled`）与基于响应的检查（`hasToolCalls()`）结合在一起。既然基于选项的标志已消失，`ChatModel` 层级不再有替代物。

##### 迁移

如果你曾实现 `ToolExecutionEligibilityPredicate` 来自定义工具执行何时触发，请迁移到 `ToolExecutionEligibilityChecker`（见下文），并将其提供给 `ToolCallingAdvisor`。

#### 新增：`ToolCallingAdvisor` 中的 `ToolExecutionEligibilityChecker` (New: `ToolExecutionEligibilityChecker` in `ToolCallingAdvisor`)

现在可以在 `ToolCallingAdvisor.Builder` 上设置 `ToolExecutionEligibilityChecker`（`Function<ChatResponse, Boolean>`），来自定义工具调用循环何时迭代。默认值为 `chatResponse -> chatResponse != null && chatResponse.hasToolCalls()`。

这是用于供应商特定的停止原因（stop-reason）逻辑的扩展点（例如除了检查工具调用的存在外，还检查 finish reason）：

```java
ToolCallingAdvisor advisor = ToolCallingAdvisor.builder()
    .toolExecutionEligibilityChecker(response ->
        response != null && response.hasToolCalls()
            && !"stop".equals(response.getResult().getMetadata().getFinishReason()))
    .build();
```

Spring Boot 用户可以提供 `ToolExecutionEligibilityChecker` Bean；它会被自动配置的 `ToolCallingAdvisor.Builder` 自动拾取：

```java
@Bean
ToolExecutionEligibilityChecker myChecker() {
    return response -> response != null && response.hasToolCalls();
}
```

#### 新增：`spring.ai.chat.client.tool-calling.enabled` 属性 (New: `spring.ai.chat.client.tool-calling.enabled` Property)

新的 `spring.ai.chat.client.tool-calling.enabled` 属性（默认 `true`）控制 `ToolCallingAdvisor` 是否由自动配置的 `ChatClient` 自动注册。将其设置为 `false` 可禁用所有调用的自动工具执行——工具仍会作为定义发送给 AI 模型，但工具调用响应不会被自动执行。

```properties
spring.ai.chat.client.tool-calling.enabled=false
```

这是在每次调用上都使用 `AdvisorParams.toolCallingAdvisorAutoRegister(false)` 的全局替代方案。

#### 移除：Advisor Builder 与自动配置中的 `streamToolCallResponses` (Removed: `streamToolCallResponses` from Advisor Builders and Auto-Configuration)

`streamToolCallResponses` 选项已从 `ToolCallingAdvisor.Builder`、`ToolCallAdvisor.Builder` 和 `ToolSearchToolCallingAdvisor.Builder` 中移除，同时也从它们对应的 Spring Boot 自动配置属性中移除：

- `spring.ai.chat.client.tool-calling.stream-tool-call-responses`
- `spring.ai.chat.client.tool-search-advisor.stream-tool-call-responses`

##### 原因 (Why)

当 `streamToolCallResponses=true` 时，中间的工具调用请求块（chunk）会被流式地发往下游，但配对的 `ToolResponseMessage`（发回给 LLM 的）并不会。任何记录这些块的下游记忆 advisor 都会收到一个没有对应工具响应的工具调用请求，从而产生损坏的对话历史。这一设计缺陷无法在不引入 `ChatClientResponse` 破坏性变更的情况下修复，因此该选项被彻底移除。

##### 影响

- 在任何 advisor builder 上调用 `.streamToolCallResponses(true)` 或 `.streamToolCallResponses(false)` 的代码都将编译失败。
- `application.properties` 或 `application.yml` 中针对已移除属性的任何条目都会被静默忽略。

##### 迁移

从 builder 链中移除所有对 `.streamToolCallResponses(...)` 的调用：

```java
// Before
var advisor = ToolCallingAdvisor.builder()
    .streamToolCallResponses(true)   // <-- remove this line
    .build();

// After
var advisor = ToolCallingAdvisor.builder().build();
```

要获得对工具调用循环每次迭代的可见性——即 `streamToolCallResponses=true` 试图解决的用例——请使用 `AdvisorParams.toolCallingAdvisorAutoRegister(false)` 退出自动注册的 advisor，并手动驱动循环：

```java
ToolCallingManager toolCallingManager = ToolCallingManager.builder().build();
ToolCallback[] tools = ToolCallbacks.from(new WeatherTools());
ChatOptions chatOptions = ToolCallingChatOptions.builder()
    .toolCallbacks(tools)
    .build();

String question = "What is the weather in Amsterdam and Paris?";
Prompt prompt = new Prompt(List.of(new UserMessage(question)), chatOptions);

ChatClientResponse response = chatClient.prompt()
    .user(question)
    .options(chatOptions)
    .advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))
    .call()
    .chatClientResponse();

while (response.chatResponse() != null && response.chatResponse().hasToolCalls()) {
    // inspect or forward the tool-call chunk here before executing
    ToolExecutionResult result = toolCallingManager.executeToolCalls(prompt, response.chatResponse());
    prompt = new Prompt(result.conversationHistory(), chatOptions);
    response = chatClient.prompt()
        .messages(result.conversationHistory())
        .options(chatOptions)
        .advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))
        .call()
        .chatClientResponse();
}
// forward or process the final answer here
```

包含流式路径的完整示例，参见 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|用户控制的工具执行 — 使用 ChatClient (User-Controlled Tool Execution — With ChatClient)#user-controlled-tool-execution]]。

#### 移除：`ChatModel` 中的内部工具执行循环 (Removed: Internal Tool Execution Loop in `ChatModel`)

在 Spring AI 1.x 中，每个 `ChatModel` 实现都包含自己的内部工具执行循环：携带工具调用 `chatModel.call(prompt)` 时，会执行响应中的任何工具调用并自动再次调用模型，循环直到模型产生非工具调用的响应为止。

在 2.0 中，这个内部循环已从每个 `ChatModel` 实现（OpenAI、Anthropic、Ollama、DeepSeek、Bedrock、MiniMax、Mistral、Google GenAI）中移除。`ChatModel.call(prompt)` 和 `ChatModel.stream(prompt)` 现在返回模型的原始响应——工具调用不会被自动执行。

##### 影响

携带工具直接调用 `ChatModel` 并依赖自动执行的代码，现在会在响应中收到模型的工具调用请求，但它不会被执行。

##### 迁移

对于大多数应用，切换到 `ChatClient`。自动注册的 `ToolCallingAdvisor` 会为你运行循环：

```java
ChatClient.create(chatModel)
    .prompt(question)
    .tools(new MyTools())
    .call()
    .content();
```

当你确实需要直接使用 `ChatModel`（自定义编排器、基础设施代码）时，用 `ToolCallingManager` 手动驱动循环。参见 [[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling|ChatModel 工具调用：手动驱动循环 (ChatModel Tool Calling: Driving the Loop Manually)#driving-the-loop-manually]]。

#### 移除：`SpringBeanToolCallbackResolver` 与 `toolNames()` (Removed: `SpringBeanToolCallbackResolver` and `toolNames()`)

`SpringBeanToolCallbackResolver` 和 `toolNames()` API——即通过名称从裸的 `Function`/`Supplier`/`Consumer` Bean 解析工具——已被移除。工具现在必须注册为显式的 `ToolCallback` 实例或带 `@Tool` 注解的对象。

##### 影响

声明 `Function` Bean 并通过 `toolNames(...)` 按名称引用它们的代码将无法再编译或解析。

##### 迁移

直接声明 `ToolCallback` Bean（对于函数式工具，使用 `FunctionToolCallback.builder()`）：

```java
// Before (1.x) — bare Function bean resolved by name
@Bean
@Description("Get the weather in location")
Function<WeatherRequest, WeatherResponse> currentWeather() {
    return weatherService::getWeather;
}
chatClient.prompt().toolNames("currentWeather"); // no longer exists

// After (2.0) — explicit ToolCallback bean
@Bean
ToolCallback currentWeather() {
    return FunctionToolCallback.builder("currentWeather", weatherService::getWeather)
        .description("Get the weather in location")
        .inputType(WeatherRequest.class)
        .build();
}

@Autowired ToolCallback currentWeather;

chatClient.prompt()
    .user("What's the weather in Copenhagen?")
    .tools(currentWeather)
    .call()
    .content();
```

基于方法（method）的工具也可以用 `@Tool` 声明：

```java
class WeatherTools {
    @Tool(description = "Get the weather in location")
    WeatherResponse currentWeather(WeatherRequest request) {
        return weatherService.getWeather(request);
    }
}

chatClient.prompt().tools(new WeatherTools()).call().content();
```

#### 重命名：`ToolCallAdvisor` → `ToolCallingAdvisor` (Renamed: `ToolCallAdvisor` → `ToolCallingAdvisor`)

递归工具调用 advisor 类为更精确而重命名。如果你直接引用了 `ToolCallAdvisor`（例如注册自定义实例或继承它），请将引用更新为 `ToolCallingAdvisor`。

```java
// Before (1.x)
var advisor = ToolCallAdvisor.builder()...;

// After (2.0)
var advisor = ToolCallingAdvisor.builder()...;
```

#### 重命名：`FunctionCallback` API → `ToolCallback` API (Renamed: `FunctionCallback` API → `ToolCallback` API)

Spring AI 1.0 引入了 `ToolCallback` 作为旧 `FunctionCallback` API 的替代；2.0 彻底移除了已弃用的 `FunctionCallback` 类型和方法。术语现在一致了——处处是 "tools"，不再有 "functions"。

如果你是从仍使用旧 `FunctionCallback` API 的版本升级而来：

| 之前（旧版） | 之后（2.0） |
| --- | --- |
| `FunctionCallback` | `ToolCallback` |
| `FunctionCallback.builder().function(name, fn)` | `FunctionToolCallback.builder(name, fn)` |
| `FunctionCallback.builder().method(...)` | `MethodToolCallback.builder()` 配合 `ToolDefinition` |
| `FunctionCallingOptions` | `ToolCallingChatOptions` |
| `FunctionCallingOptions.builder().functionCallbacks(...)` | `ToolCallingChatOptions.builder().toolCallbacks(...)` |
| `ChatClient.Builder#defaultFunctions(...)` | `ChatClient.Builder#defaultTools(...)` |
| `ChatClient.prompt().functions(...)` | `ChatClient.prompt().tools(...)` |

示例：

```java
// Before — function-style callback
FunctionCallback.builder()
    .function("getCurrentWeather", new MockWeatherService())
    .description("Get the weather in location")
    .inputType(MockWeatherService.Request.class)
    .build();

// After — explicit ToolCallback via FunctionToolCallback
FunctionToolCallback.builder("getCurrentWeather", new MockWeatherService())
    .description("Get the weather in location")
    .inputType(MockWeatherService.Request.class)
    .build();
```

```java
// Before — defaultFunctions in builder
ChatClient.builder(chatModel)
    .defaultFunctions(
        FunctionCallback.builder()
            .function("WeatherInfo", new MockWeatherService())
            .description("Get the current weather")
            .inputType(MockWeatherService.Request.class)
            .build())
    .build();

// After — defaultTools in builder
ChatClient.builder(chatModel)
    .defaultTools(
        FunctionToolCallback.builder("WeatherInfo", new MockWeatherService())
            .description("Get the current weather")
            .inputType(MockWeatherService.Request.class)
            .build())
    .build();
```

```java
// Before — per-call functions()
chatClient.prompt()
    .user("...")
    .functions(callback)
    .call();

// After — per-call tools()
chatClient.prompt()
    .user("...")
    .tools(callback)
    .call();
```

对于新代码，优先使用声明式的 `@Tool` 注解——参见 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|定义工具 (Defining Tools)#defining-tools]]。

### JDBC 聊天记忆的 `sequence_id` 列 (JDBC Chat Memory `sequence_id` Column)

`JdbcChatMemoryRepository` 的 schema 新增了一个 `sequence_id BIGINT` 列，用于确定会话内消息的顺序。此前顺序依赖 `timestamp` 列，但 `TIMESTAMP` 的精度在不同数据库之间并不一致——在 MySQL 和 MariaDB 上默认精度为一秒，因此同一秒内保存的消息会以非确定性的顺序返回。专用的整数序列在所有受支持的数据库上都能给出一致的排序。

`timestamp` 列被保留。它现在存储消息创建时间，并在消息元数据中通过 `JdbcChatMemoryRepository.CONVERSATION_TS` 键暴露（一个 `java.time.Instant`），以便应用显示消息的创建时间。时间戳在多次保存之间保持保留：重新保存会话时，每条已有消息的原始创建时间都会保留。

#### 影响

- `SPRING_AI_CHAT_MEMORY` 表新增 `sequence_id` 列（`BIGINT`，Oracle 上为 `NUMBER(19)`，SQLite 上为 `INTEGER`）和 `SPRING_AI_CHAT_MEMORY_CONVERSATION_ID_SEQUENCE_ID_IDX` 索引。`timestamp` 列及其索引不变。
- Spring AI 1.x 创建的现有表需要新列才能工作，因为消息现在按 `sequence_id` 排序。
- 从仓库读取的消息现在会在元数据中携带其创建时间戳。由于元数据不同，检索到的消息不再与代码中构造的其余相同消息相等（`Message.equals`）。按值比较消息、或依赖集合或 Map 中消息身份（identity）的代码，应当考虑这一点。

#### 迁移

该变更是增量式的：添加新列并从现有的每会话顺序回填。不会丢失数据，`timestamp` 列也不受影响。对于 PostgreSQL：

```sql
ALTER TABLE SPRING_AI_CHAT_MEMORY ADD COLUMN sequence_id BIGINT;

WITH ordered AS (
    SELECT ctid, ROW_NUMBER() OVER (PARTITION BY conversation_id ORDER BY "timestamp") - 1 AS seq
    FROM SPRING_AI_CHAT_MEMORY
)
UPDATE SPRING_AI_CHAT_MEMORY t
SET sequence_id = o.seq
FROM ordered o
WHERE t.ctid = o.ctid;

ALTER TABLE SPRING_AI_CHAT_MEMORY ALTER COLUMN sequence_id SET NOT NULL;

CREATE INDEX SPRING_AI_CHAT_MEMORY_CONVERSATION_ID_SEQUENCE_ID_IDX
ON SPRING_AI_CHAT_MEMORY(conversation_id, sequence_id);
```

根据你的数据库调整标识符引用方式和行身份表达式（上述 `ctid`）。`ROW_NUMBER() OVER (PARTITION BY conversation_id ORDER BY <timestamp>)` 模式可以在所有受支持的引擎上复现现有的每会话顺序。或者，由于聊天记忆保存的是近期对话上下文而非永久历史，你可以删除表并使用更新后的 `schema-<platform>.sql` 脚本重新创建。

### 选项的不可变性与默认值 (Options Immutability and Default Values)

#### 选项的严格不可变性 (Strict Immutability for Options)

选项类（如 `ChatOptions`、`EmbeddingOptions` 等）现在是严格不可变的。选项内的集合（如 `toolCallbacks`、`stopSequences`、`customHeaders`）现在以不可修改（unmodifiable）集合存储。此外，现在使用可空集合代替空集合，以更好地表示"值缺失"。

##### 影响

- 由于选项现在是严格不可变的，`ChatOptions#copy()` 和 `*Options#fromOptions(*Options)` 方法已被移除。
- 修改选项 getter 返回的集合将抛出 `UnsupportedOperationException`。

##### 迁移

要创建选项实例的修改副本，请使用 `mutate()` 方法，而不是 `copy()` 或 `fromOptions()`：

```java
// Before
OllamaChatOptions options = originalOptions.copy();
options.setFoo("...");

// After
OllamaChatOptions options = originalOptions.mutate()
        .foo("...")
        .build();
```

#### 默认值移至选项构造器 (Default Values Moved to Options Constructors)

选项的默认值（如默认模型名、temperature 等）已从 `Model` 实现和 `*Properties` 配置类移至选项构造器本身。`*Properties` 类中的默认配置属性已被移除，因为它们不再需要，且应与选项级默认值保持一致。

##### 影响

- `ChatModel#getDefaultOptions()` 已弃用，建议改用 `ChatModel#getOptions()`。
- 默认值不再在 `*Properties` 类中重复。

##### 迁移

获取模型的默认选项时，使用 `getOptions()` 而不是 `getDefaultOptions()`：

```java
// Before
ChatOptions options = chatModel.getDefaultOptions();

// After
ChatOptions options = chatModel.getOptions();
```

#### 配置属性扁平化 (Configuration Properties Flattening)

在上述聊天配置变更的基础上，所有其他模型（Embedding、Image、Audio、Moderation、OCR 等）的配置属性不再使用 `.options` 前缀。例如，原来的 `spring.ai.openai.embedding.options.model` 现在是 `spring.ai.openai.embedding.model`。为 `.options` 变体提供了弃用的配置属性，以确保更平滑的迁移体验。

##### 影响

- `*Properties` 类中的 `getOptions()` 方法已弃用。
- `*Properties` 内嵌的 `Options` 类已弃用。
- `toOptions()` 方法已从内嵌 `Options` 类移至根 `*Properties` 类。

##### 迁移

更新 `application.properties` 或 `application.yml`，从属性键中移除 `.options` 段。

```properties
# Before
spring.ai.openai.embedding.options.model=text-embedding-3-small

# After
spring.ai.openai.embedding.model=text-embedding-3-small
```

在 Java 代码中，直接使用根属性类访问选项或调用 `toOptions()`：

```java
// Before
String model = properties.getOptions().getModel();
OpenAiEmbeddingOptions options = properties.getOptions().toOptions();

// After
String model = properties.getModel();
OpenAiEmbeddingOptions options = properties.toOptions();
```

#### 选项 Builder 中 `N()` 重命名为 `n()` (Renamed `N()` to `n()` in Options Builders)

各种 `*Options` 和配置属性类中的 `N()` builder 方法已重命名为 `n()`，以符合 Java 命名约定。

##### 影响

- 在这些 builder 上调用 `.N(value)` 的任何 Java 代码都将编译失败。

##### 迁移

更新代码，改为调用 `.n(value)`。

```java
// Before
OpenAiChatOptions.builder().N(1).build();

// After
OpenAiChatOptions.builder().n(1).build();
```

### Ollama

#### 重命名：`spring.ai.ollama.chat.think-option` 改为 `spring.ai.ollama.chat.think` (Renamed: `spring.ai.ollama.chat.think-option` to `spring.ai.ollama.chat.think`)

`spring.ai.ollama.chat.think-option` 配置属性已重命名为 `spring.ai.ollama.chat.think`。

相应地更新你的 `application.properties` 或 `application.yml`：

```properties
# Before
spring.ai.ollama.chat.think-option=true

# After
spring.ai.ollama.chat.think=true
```

### Minimax 专用支持被 Anthropic 支持取代 (Minimax dedicated support superseded by Anthropic support)

Minimax 的专用支持已被移除，按照 [Minimax 官方](https://platform.minimax.io/docs/api-reference/text-anthropic-api)的推荐，改为使用 Anthropic 支持。
请改用 Spring AI 的 Anthropic 支持，配置其 `\https://api.minimax.io/anthropic` 基础 URL 和 MiniMax 模型。
不再支持 Embeddings。

### JSON 工具重构 (JSON Utilities Refactoring)

#### 新增：`JsonHelper` 与更新的 `JacksonUtils` (New: `JsonHelper` and Updated `JacksonUtils`)

`spring-ai-commons` 中引入了新的 `JsonHelper` 类，作为执行 JSON 序列化和反序列化的标准方式。
它是可实例化的，并接受自定义 `JsonMapper`，便于按用例定制 JSON 行为。
`JacksonUtils` 新增了 `getDefaultJsonMapper()` 静态方法，返回一个共享的、预先配置好的 `JsonMapper` 实例。

`JsonHelper` 集中了此前分散在 `JsonParser`、`ModelOptionsUtils` 和 `McpJsonParser` 中的 JSON 操作。
默认构造器使用 `JacksonUtils.getDefaultJsonMapper()` 的共享 mapper。
如需不同的序列化设置，注入自定义 `JsonMapper` 即可：

```java
// Default — uses the shared JsonMapper from JacksonUtils
JsonHelper jsonHelper = new JsonHelper();

// Custom — supply your own JsonMapper
JsonMapper myMapper = JsonMapper.builder()
    .addModule(new JavaTimeModule())
    .build();
JsonHelper customHelper = new JsonHelper(myMapper);
```

#### 已弃用：`JsonParser` (Deprecated: `JsonParser`)

`JsonParser`（位于 `org.springframework.ai.util.json`）已弃用并计划移除。所有方法现在都委托给 `JsonHelper`。

##### 影响

调用 `JsonParser` 方法的代码在编译时会看到弃用警告。

##### 迁移

| 之前 | 之后 |
| --- | --- |
| `JsonParser.getJsonMapper()` | `JacksonUtils.getDefaultJsonMapper()` |
| `JsonParser.fromJson(json, MyType.class)` | `jsonHelper.fromJson(json, MyType.class)` |
| `JsonParser.fromJson(json, type)` | `jsonHelper.fromJson(json, type)` |
| `JsonParser.toJson(object)` | `jsonHelper.toJson(object)` |
| `JsonParser.toTypedObject(value, type)` | `jsonHelper.convertToTypedObject(value, type)` |

#### 移除：`ModelOptionsUtils` 中的 JSON 方法 (Removed: JSON Methods from `ModelOptionsUtils`)

`ModelOptionsUtils` 的以下成员已被移除，因为模型选项不再直接依赖 Jackson。

| 被移除的成员 | 替代 |
| --- | --- |
| `ModelOptionsUtils.JSON_MAPPER` | `JacksonUtils.getDefaultJsonMapper()` |
| `ModelOptionsUtils.jsonToMap(String)` | `jsonHelper.fromJsonToMap(json)` |
| `ModelOptionsUtils.jsonToObject(String, Class<T>)` | `jsonHelper.fromJson(json, type)` |
| `ModelOptionsUtils.toJsonString(Object)` | `jsonHelper.toJson(object)` |
| `ModelOptionsUtils.toJsonStringPrettyPrinter(Object)` | `JacksonUtils.getDefaultJsonMapper().writerWithDefaultPrettyPrinter().writeValueAsString(object)` |
| `ModelOptionsUtils.getJsonSchema(Type, boolean)` | `JsonSchemaUtils.getJsonSchema(type, toUpperCase)` |
| `ModelOptionsUtils.getJsonSchema(Type)` | `JsonSchemaUtils.getJsonSchema(type)` |
| `ModelOptionsUtils.toUpperCaseTypeValues(ObjectNode)` | `JsonSchemaUtils.toUpperCaseTypeValues(node)` |

##### 影响

引用已移除字段或方法的代码将编译失败。

##### 迁移

```java
// Before
import org.springframework.ai.model.ModelOptionsUtils;

Map<String, Object> map = ModelOptionsUtils.jsonToMap(jsonString);
String json = ModelOptionsUtils.toJsonString(myObject);
JsonMapper mapper = ModelOptionsUtils.JSON_MAPPER;

// After
import org.springframework.ai.util.JsonHelper;
import org.springframework.ai.util.JacksonUtils;

private static final JsonHelper jsonHelper = new JsonHelper();

Map<String, Object> map = jsonHelper.fromJsonToMap(jsonString);
String json = jsonHelper.toJson(myObject);
JsonMapper mapper = JacksonUtils.getDefaultJsonMapper();
```

#### 移除：`McpJsonParser` (Removed: `McpJsonParser`)

`McpJsonParser`（位于 `org.springframework.ai.mcp.annotation.method.tool.utils`）已被删除。
其功能现在由 `JsonHelper` 覆盖。

##### 迁移

| 之前 | 之后 |
| --- | --- |
| `McpJsonParser.toMap(object)` | `jsonHelper.convertToMap(object)` |
| `McpJsonParser.fromMap(map, MyType.class)` | `jsonHelper.convertFromMap(map, MyType.class)` |
| `McpJsonParser.fromMap(map, typeReference)` | `jsonHelper.convertFromMap(map, parameterizedTypeReference)` |

### MCP Elicitation API：`TypeReference` 被 `ParameterizedTypeReference` 取代 (MCP Elicitation API: `TypeReference` Replaced by `ParameterizedTypeReference`)

`McpAsyncRequestContext` 和 `McpSyncRequestContext` 中此前接受 `tools.jackson.core.type.TypeReference<T>` 的 `elicit(...)` 重载，现在接受 `org.springframework.core.ParameterizedTypeReference<T>`。

#### 影响

以 Jackson `TypeReference` 调用这些方法的任何代码都将编译失败。

受影响的方法签名：

- `McpAsyncRequestContext.elicit(TypeReference<T>)`
- `McpAsyncRequestContext.elicit(Consumer<ElicitationSpec>, TypeReference<T>)`
- `McpSyncRequestContext.elicit(TypeReference<T>)`
- `McpSyncRequestContext.elicit(Consumer<ElicitationSpec>, TypeReference<T>)`

#### 迁移

将 Jackson `TypeReference` 匿名类替换为 Spring `ParameterizedTypeReference` 匿名类：

```java
// Before
import tools.jackson.core.type.TypeReference;

Mono<StructuredElicitResult<Map<String, Object>>> result =
    context.elicit(e -> e.message("Please fill in the form"),
        new TypeReference<Map<String, Object>>() {});

// After
import org.springframework.core.ParameterizedTypeReference;

Mono<StructuredElicitResult<Map<String, Object>>> result =
    context.elicit(e -> e.message("Please fill in the form"),
        new ParameterizedTypeReference<Map<String, Object>>() {});
```

相同的改动同样适用于 `McpSyncRequestContext`：

```java
// Before
StructuredElicitResult<Person> result =
    context.elicit(e -> e.message("Provide your details"),
        new TypeReference<Person>() {});

// After
StructuredElicitResult<Person> result =
    context.elicit(e -> e.message("Provide your details"),
        new ParameterizedTypeReference<Person>() {});
```

### Google GenAI Embedding：`GoogleGenAiEmbeddingConnectionDetails` 包变更 (Google GenAI Embedding: `GoogleGenAiEmbeddingConnectionDetails` Package Change)

`GoogleGenAiEmbeddingConnectionDetails` 已从 `org.springframework.ai.google.genai` 移至 `org.springframework.ai.google.genai.embedding`。

#### 影响

任何直接导入 `GoogleGenAiEmbeddingConnectionDetails` 的代码都将编译失败。

#### 迁移

更新 import 语句：

```java
// Before
import org.springframework.ai.google.genai.GoogleGenAiEmbeddingConnectionDetails;

// After
import org.springframework.ai.google.genai.embedding.GoogleGenAiEmbeddingConnectionDetails;
```

### ChatClient 工具调用 (ChatClient Tool Calling)

#### `ToolCallingAdvisor` 自动注册 (Automatic `ToolCallingAdvisor` Registration)

`ChatClient` 现在总是在 advisor 链中自动注册一个 `ToolCallingAdvisor`（除非显式禁用），因此无论工具是静态配置的，还是运行时由其他 advisor 注入的，模型请求的工具调用都会被自动处理。

##### 影响

已经显式添加 `ToolCallingAdvisor` 的现有代码，将使该 advisor 在链中出现两次——一次来自显式添加，一次来自自动注册。

##### 迁移

从链中移除显式的 `ToolCallingAdvisor`，让自动注册来处理。如需自定义配置，要么在构建 `ChatClient` 时提供预配置的 `ToolCallingAdvisor.Builder`（参见 [[Java/Spring AI/Reference/004 Chat Client API|自定义默认 ToolCallingAdvisor (Customizing the Default ToolCallingAdvisor)#_customizing_the_default_toolcallingadvisor]]），要么禁用自动注册并手动注册该 advisor：

```java
// Before — manual registration
chatClient.prompt("What's the weather?")
    .tools(weatherTool)
    .advisors(ToolCallingAdvisor.builder().build())
    .call().content();

// After — auto-registration handles it; no explicit advisor needed
chatClient.prompt("What's the weather?")
    .tools(weatherTool)
    .call().content();

// Or, to keep full control, disable auto-registration explicitly
chatClient.prompt("What's the weather?")
    .tools(weatherTool)
    .advisors(
        AdvisorParams.toolCallingAdvisorAutoRegister(false),
        ToolCallingAdvisor.builder().build()
    )
    .call().content();
```

#### 新增：`ToolAdvisor` 标记接口 (New: `ToolAdvisor` Marker Interface)

新增了 `ToolAdvisor` 标记接口。`ToolCallingAdvisor` 实现了它。`DefaultChatClient` 通过检查该标记来决定是否自动注册 `ToolCallingAdvisor`——如果链中任何 advisor 已经实现了 `ToolAdvisor`，自动注册将被跳过。

自行掌控工具调用生命周期的自定义 advisor 应当实现 `ToolAdvisor`，以防止自动添加重复的 `ToolCallingAdvisor`。

#### 新增：`MemoryAdvisor` 标记接口 (New: `MemoryAdvisor` Marker Interface)

新增了 `MemoryAdvisor` 标记接口。`BaseChatMemoryAdvisor` 现在继承它。`DefaultChatClient` 利用该标记检测下游记忆 advisor，并在存在这类 advisor 时禁用 `ToolCallingAdvisor` 的内部对话历史。

不继承 `BaseChatMemoryAdvisor`、但应与工具调用自动注册逻辑集成的自定义记忆 advisor，应当实现 `MemoryAdvisor`。

#### 新增：`ChatClient.builder()` 用于自定义 `ToolCallingAdvisor` 配置的重载 (New: `ChatClient.builder()` Overload for Custom `ToolCallingAdvisor` Configuration)

新的 5 参数 `ChatClient.builder()` 静态方法及配套的 `DefaultChatClientBuilder` 构造器接受 `ToolCallingAdvisor.Builder<?>`，用于配置自动注册时使用的 advisor：

```java
ChatClient chatClient = ChatClient
    .builder(chatModel, observationRegistry, null, null,
            ToolCallingAdvisor.builder().toolCallingManager(myToolCallingManager))
    .build();
```

Spring Boot 用户更推荐以下做法之一：

- 设置 `spring.ai.chat.client.tool-calling.advisor-order` 以控制 advisor 在链中的位置。
- 声明一个 `ToolCallingAdvisor.Builder<?>` Bean 以完全替换自动配置的 builder（通过 `@ConditionalOnMissingBean` 抑制）。

#### 移除：`ChatClient` 上的 `ToolSpec` Consumer API (Removed: `ToolSpec` Consumer API on `ChatClient`)

`tools(Consumer<ToolSpec>)` / `defaultTools(Consumer<ToolSpec>)` API 和 `ChatClient.ToolSpec` 接口已被移除。`tools(Object...)` / `defaultTools(Object...)` 方法现在直接接受 `ToolCallback`、`ToolCallbackProvider`、带 `@Tool` 注解的 POJO 实例，以及其中任意类型的集合或数组。上下文通过专门的 `toolContext()` / `defaultToolContext()` 方法单独设置。

##### 迁移

```java
// Before
chatClient.prompt()
    .tools(t -> t.callbacks(myCallback).context("tenantId", "acme"))
    .call().content();

// After
chatClient.prompt()
    .tools(myCallback)
    .toolContext(Map.of("tenantId", "acme"))
    .call().content();
```

`ChatClientRequestSpec` 上的各个 `toolCallbacks()` 方法以及 `ChatClient.Builder` 上的 `defaultToolCallbacks()` 已弃用，建议改用 `tools(Object...)` / `defaultTools(Object...)`。

#### 变更：`MethodToolCallbackProvider` 抛出 `IllegalArgumentException` 而非 `IllegalStateException` (Changed: `MethodToolCallbackProvider` throws `IllegalArgumentException` instead of `IllegalStateException`)

`MethodToolCallbackProvider` 在以下两种情况下现在抛出 `IllegalArgumentException`（而非 `IllegalStateException`）：

- 工具对象没有任何带 `@Tool` 注解的方法。
- 多个工具对象产生重名的回调。

##### 影响

捕获来自 `MethodToolCallbackProvider`（直接或通过 `ToolCallbacks.from()`）的 `IllegalStateException` 的代码必须更新。

```java
// Before
try {
    ToolCallbacks.from(myObject);
}
catch (IllegalStateException e) { ... }

// After
try {
    ToolCallbacks.from(myObject);
}
catch (IllegalArgumentException e) { ... }
```

#### 移除：Spring Bean 工具解析（`SpringBeanToolCallbackResolver`） (Removed: Spring Bean Tool Resolution (`SpringBeanToolCallbackResolver`))

`SpringBeanToolCallbackResolver` 以及"声明裸的 `Function` / `Supplier` / `Consumer` Bean 并通过 `toolNames()` 按名称引用"的模式已被移除。`toolNames()` 方法已从所有聊天选项类和 `ChatClient` 中移除。

##### 迁移

直接声明 `ToolCallback` Bean，而不是裸函数式 Bean：

```java
// Before — bare Function bean resolved by name at runtime
@Bean
@Description("Get the weather in location")
Function<WeatherRequest, WeatherResponse> currentWeather() {
    return weatherService::getWeather;
}

// After — explicit ToolCallback bean
@Bean
ToolCallback currentWeather() {
    return FunctionToolCallback.builder("currentWeather", weatherService::getWeather)
        .description("Get the weather in location")
        .inputType(WeatherRequest.class)
        .build();
}
```

然后用 `tools()` 直接注册该 Bean：

```java
chatClient.prompt("What's the weather like in Copenhagen?")
    .tools(currentWeather)
    .call().content();
```

或者使用带 `@Tool` 注解的方法采用声明式方法（参见 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|Tools API]]）。

### Cloud Bindings

提供 [spring-cloud-bindings](https://github.com/spring-cloud/spring-cloud-bindings) 集成的 `spring-ai-spring-cloud-bindings` 模块已被移除。

### BeanOutputConverter 的 JSON Schema 生成 (BeanOutputConverter JSON Schema Generation)

`BeanOutputConverter` 现在将 JSON Schema 生成委托给 `JsonSchemaGenerator`，使结构化输出转换与工具调用所使用的 JSON Schema 行为保持一致。

#### 影响

- 在主构造器中为可选的 Kotlin 属性（可空或声明了默认值）不再包含在 JSON Schema 的 `required` 数组中。
- 带 `@JsonProperty(required = false)` 注解的属性（包括未指定 `required` 的 `@JsonProperty` 声明）不再被视为必需。
- 生成的 schema 现在为基本类型包含 OpenAPI 风格的 `format` 提示（例如 `int` 对应 `int32`、`long` 对应 `int64`、`LocalDateTime` 对应 `date-time`），与工具调用使用的 format 约定一致。
- `BeanOutputConverter.postProcessSchema(JsonNode)` 扩展点已被移除。重写该方法自定义子类的代码将编译失败。

#### 迁移

要自定义 JSON Schema 生成，请改为重写 `BeanOutputConverter.generateSchema()`。子类可以通过委托 `super.generateSchema()` 对默认 schema 做后处理。

```java
// Before
class CustomConverter extends BeanOutputConverter<MyType> {

    CustomConverter() {
        super(MyType.class);
    }

    @Override
    protected void postProcessSchema(JsonNode schema) {
        // mutate schema
    }
}

// After
class CustomConverter extends BeanOutputConverter<MyType> {

    CustomConverter() {
        super(MyType.class);
    }

    @Override
    protected String generateSchema() {
        String schema = super.generateSchema();
        // post-process schema
        return schema;
    }
}
```

### Azure Cosmos DB 支持 (Azure Cosmos DB Support)

Azure Cosmos DB 向量存储（`spring-ai-azure-cosmos-db-store`）和聊天记忆仓库（`spring-ai-model-chat-memory-repository-cosmos-db`）模块及其对应的自动配置和 starter，已从 Spring AI 项目中移除。

Azure Cosmos DB 支持现在作为由 Azure Cosmos DB 团队维护的外部模块提供。
文档和依赖坐标参见 <https://azurecosmosdb.github.io/spring-ai/docs/index.html>。

### MCP SDK 破坏性变更：必填字段 (MCP SDK Breaking Changes: Required Fields)

MCP SDK 现在通过紧凑 record 构造器中的 `Assert.notNull()`，在构造时强制要求此前可选的字段为必填。

#### 破坏性变更：`CreateMessageResult` — `model` 现在必填 (Breaking: `CreateMessageResult` — `model` now required)

```java
// Before
CreateMessageResult.builder()
    .content(TextContent.builder(response).build())
    .build();

// After
CreateMessageResult.builder(Role.ASSISTANT, response, modelHint)
    .build();
```

#### 破坏性变更：`CreateMessageRequest` — `maxTokens` 现在必填 (Breaking: `CreateMessageRequest` — `maxTokens` now required)

```java
// Before
CreateMessageRequest.builder()
    .messages(messages)
    .build();

// After
CreateMessageRequest.builder(messages, 500)
    .build();
```

#### 已弃用的 Builder API (Deprecated Builder APIs)

以下无参构造器和 `builder()` 方法已弃用，建议改用预先要求必填参数的工厂方法：

| 已弃用 | 替代 |
| --- | --- |
| `new TextContent(text)` | `TextContent.builder(text).build()` |
| `new ReadResourceResult(contents)` | `ReadResourceResult.builder(contents).build()` |
| `new GetPromptResult(description, messages)` | `GetPromptResult.builder(messages).description(description).build()` |
| `new ProgressNotification(token, progress, total, message)` | `ProgressNotification.builder(token, progress).total(total).message(message).build()` |
| `LoggingMessageNotification.builder()` | `LoggingMessageNotification.builder(level, data)` |
| `ElicitRequest.builder()` | `ElicitRequest.builder(message, requestedSchema)` |
| `CallToolRequest.builder()` | `CallToolRequest.builder(name)` |

### 可观测性 (Observability)

#### 工具调用 (Tool Calling)

工具调用操作产生的观测（observations）变更如下：

- span 名称为 `execute_tool <tool-name>`，而非 `tool_call <tool-name>`。
- 指标/span 属性 `gen_ai.operation.name` 的值为 `execute_tool`，而非 `framework`。
- 引入新的 `spring.ai.tool.type` 指标/span 属性，用于捕获工具类型（例如 `function`）。
- 引入新的 `spring.ai.tool.call.id` span 属性，用于捕获由聊天模型识别的工具调用 ID。

### 已移除的模块 (Removed Modules)

#### `spring-ai-hanadb-store` 模块移除

`spring-ai-hanadb-store` 模块已从 Spring AI 中**移除**。

### 聊天记忆 Advisor：会话 ID 现在是必需的 (Chat Memory Advisors: Conversation ID Is Now Required)

内置记忆 advisor（`MessageChatMemoryAdvisor` 和 `VectorStoreChatMemoryAdvisor`）不再允许会话 ID 为可选项。
通过这些 advisor 的每次调用都必须通过 advisor 上下文提供 `ChatMemory.CONVERSATION_ID`。
如果该值缺失或为 `null`，advisor 会立即抛出 `IllegalArgumentException`。

#### 移除：`ChatMemory.DEFAULT_CONVERSATION_ID` (Removed: `ChatMemory.DEFAULT_CONVERSATION_ID`)

常量 `ChatMemory.DEFAULT_CONVERSATION_ID`（值 `"default"`）已从 `ChatMemory` 接口中移除。

##### 影响

引用该常量的代码将编译失败。

##### 迁移

将任何对 `ChatMemory.DEFAULT_CONVERSATION_ID` 的引用替换为显式的会话 ID 字符串，或从你的会话/用户上下文派生的值。

```java
// Before
String conversationId = ChatMemory.DEFAULT_CONVERSATION_ID;

// After
String conversationId = "my-conversation-id";
```

#### 移除：记忆 Advisor 上的 `.conversationId()` Builder 方法 (Removed: `.conversationId()` Builder Method on Memory Advisors)

`.conversationId(String)` builder 方法已从 `MessageChatMemoryAdvisor.Builder` 和 `VectorStoreChatMemoryAdvisor.Builder` 中移除。
不再支持在构造时设置默认会话 ID。

##### 影响

在任何这些 builder 上调用 `.conversationId()` 的代码将编译失败。

##### 迁移

移除 `.conversationId()` builder 调用，始终在调用时通过 advisor 上下文使用 `ChatMemory.CONVERSATION_ID` 提供会话 ID：

```java
// Before
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory)
        .conversationId("my-session")
        .build())
    .build();

chatClient.prompt()
    .user("Hello!")
    .call()
    .content();

// After
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
    .build();

chatClient.prompt()
    .user("Hello!")
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, "my-session"))
    .call()
    .content();
```

#### 变更：`BaseChatMemoryAdvisor.getConversationId()` 签名 (Changed: `BaseChatMemoryAdvisor.getConversationId()` Signature)

默认方法 `BaseChatMemoryAdvisor.getConversationId(Map, String)` 已被 `getConversationId(Map)` 取代。

##### 影响

重写或调用双参数形式的自定义 advisor 实现将编译失败。

##### 迁移

将重写和调用点更新为单参数形式。调用该方法前，确保上下文中始终包含 `ChatMemory.CONVERSATION_ID`。

```java
// Before
String conversationId = getConversationId(context, this.defaultConversationId);

// After
String conversationId = getConversationId(context); // throws if CONVERSATION_ID is absent
```

### 移除：`PromptChatMemoryAdvisor` (Removed: `PromptChatMemoryAdvisor`)

`PromptChatMemoryAdvisor` 已被移除。请使用 `MessageChatMemoryAdvisor` 作为替代。

#### 影响

导入或引用 `PromptChatMemoryAdvisor` 的代码将编译失败。

#### 迁移

将 `PromptChatMemoryAdvisor` 替换为 `MessageChatMemoryAdvisor`。Builder API 完全相同。
与把记忆作为纯文本注入系统提示词不同，`MessageChatMemoryAdvisor` 将对话历史直接作为聊天消息包含在提示词中。

```java
// Before
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(PromptChatMemoryAdvisor.builder(chatMemory).build())
    .build();

// After
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
    .build();
```

### ChatClient 的 Options 现在要求传入 Builder (ChatClient Options Now Require a Builder)

使用 `ChatClient` 时，`.options()` / `.defaultOptions()` 方法现在接受 `ChatOptions.Builder`（或任何供应商特定的 builder 子类型），而不是构造完成的 `ChatOptions` 实例。
该变更在编译时通过方法的泛型类型约束 `<B extends ChatOptions.Builder<?>>` 强制执行。

选项 builder 会在第一个 advisor 被调用之前与模型的默认选项合并，因此只有你显式设置的字段才会覆盖默认值。

```java
// Before — passing a built ChatOptions instance (no longer compiles with ChatClient)
ChatOptions opts = AnthropicChatOptions.builder()
    .maxTokens(100)
    .temperature(0.7)
    .build();
String response = chatClient.prompt("Tell me a joke")
    .options(opts)
    .call().content();

// After — pass the builder directly
String response = chatClient.prompt("Tell me a joke")
    .options(AnthropicChatOptions.builder()
        .maxTokens(100)
        .temperature(0.7))
    .call().content();
```

> **NOTE**：该限制仅适用于 `ChatClient`。直接调用 `ChatModel.call(Prompt)` 时，提示词必须携带构造完成的、模型所期望具体类型的 `ChatOptions` 实例（*例如* `AnthropicChatModel` 对应 `AnthropicChatOptions`）。`ChatModel` **不会**合并选项：如果 `Prompt.getOptions()` 非空则原样使用；如果为 `null`，则改用模型自身的默认选项。`ChatModel` 层级不会发生部分合并。

#### `buildRequestPrompt` 从公共 API 移除

`buildRequestPrompt` 方法不再是公共 API 的一部分。
它此前是意外暴露的，现已恢复为 private 或包级私有可见性。

### OpenAI Java SDK 迁移 (OpenAI Java SDK Transition)

Spring AI 现在在底层为 `spring-ai-openai` 模块中的所有 OpenAI 模型（Chat、Embeddings、Image、Audio Speech、Audio Transcription 和 Moderation）使用官方 `openai-java` SDK。

这次迁移应当是无感的，对于 `spring-ai-openai` 模块的现有用户**不预计有重大破坏性变更**。
所有属性（带 `spring.ai.openai.*` 前缀）、builder 和选项都完整保留。现有的 `extraBody` 配置参数会透明地映射到底层 `openai-java` SDK 中的 `additionalBodyProperties`。

#### `spring-ai-azure-openai` 模块移除

`spring-ai-azure-openai` 模块（及其关联的 Spring Boot starter `spring-ai-starter-model-azure-openai` 和自动配置 `spring-ai-autoconfigure-model-azure-openai`）已从 Spring AI 中**移除**。

现有用户应改用 `spring-ai-openai` 模块（及相关 starter 和自动配置），并相应地调整类名（例如去掉 `Azure` 前缀）和配置属性。

#### `spring-ai-openai-sdk` 模块移除

`spring-ai-openai-sdk` 模块（及其关联的 Spring Boot starter `spring-ai-starter-model-openai-sdk` 和自动配置 `spring-ai-autoconfigure-model-openai-sdk`）已从 Spring AI 中**移除**。

现有用户应改用 `spring-ai-openai` 模块（及相关 starter 和自动配置），并相应调整类名（例如去掉 `Sdk` 后缀）和配置属性。

#### `spring-ai-oci-genai` 模块移除

相关模块现在可以在 <https://github.com/oracle/spring-cloud-oracle/tree/main/spring-ai-oracle> 找到。

### MCP Java SDK 升级到 2.0.0 (MCP Java SDK Upgraded to 2.0.0)

Spring AI 2.0.0 将 MCP Java SDK 从 `1.1.x` 升级到 `2.0.0`。该版本在 SDK 层面引入了若干破坏性变更，可能影响直接与 MCP 类型交互的应用。

#### 服务端工具输入校验默认启用 (Server-Side Tool Input Validation Enabled by Default)

MCP 服务器现在会在调用工具处理器之前，按工具的 JSON schema 校验传入的工具参数。
校验失败会产生 `isError=true` 且带有描述性错误消息的 `CallToolResult`。

##### 影响

此前接受松散类型或缺失工具参数的现有 MCP 服务器，现在可能向发送不合规参数的客户端返回校验错误。

##### 迁移

确保你的工具定义携带准确的 JSON schema，且所有客户端发送合规的参数。
要禁用校验并恢复 2.0 之前的行为，请在 server builder 上设置 `validateToolInputs(false)`：

```java
McpServer.sync(transportProvider)
    .validateToolInputs(false)
    .tool(myTool, handler)
    .build();
```

> **NOTE**：使用 `@McpTool` 注解时，Spring AI 会自动从方法参数生成 JSON schema。这些 schema 与内置校验器兼容，无需任何额外操作。

#### `Tool.inputSchema` 从 `JsonSchema` 变更为 `Map<String, Object>` (Tool.inputSchema Changed from `JsonSchema` to `Map<String, Object>`)

`McpSchema.Tool.inputSchema()`（以及 `outputSchema()`）现在返回 `Map<String, Object>`，而非此前的 `JsonSchema` record。
这允许任意 JSON Schema 方言关键字（`$ref`、`unevaluatedProperties`、厂商扩展）往返时不被裁剪。

##### 影响

将 `tool.inputSchema()` 作为 `JsonSchema` 对象使用的代码将编译失败。

##### 迁移

改用 `Map<String, Object>`：

```java
// Before
McpSchema.JsonSchema schema = tool.inputSchema();

// After
Map<String, Object> schema = tool.inputSchema();
```

通过 `McpSchema.Tool.Builder` 构造工具时，已弃用的 `inputSchema(JsonSchema)` 辅助方法仍为向后兼容而保留，但建议使用 `inputSchema(Map)` 或 `inputSchema(McpJsonMapper, String)`。

> **NOTE**：使用 `@McpTool` 注解或 Spring AI 的 `SyncMcpToolProvider` / `AsyncMcpToolProvider` 的应用不受影响——Spring AI 在内部处理 schema 生成。

#### HTTP 客户端传输中的 `Builder.customizeRequest()` 移除 (Builder.customizeRequest() Removed from HTTP Client Transports)

已弃用的 `Builder.customizeRequest()` 方法已从 `HttpClientSseClientTransport.Builder` 和 `HttpClientStreamableHttpTransport.Builder` 中移除。

##### 影响

直接在这些 builder 类型上调用 `.customizeRequest()` 的任何代码将编译失败。

##### 迁移

将 `customizeRequest()` 替换为 `httpRequestCustomizer()`（同步）或 `asyncHttpRequestCustomizer()`（异步）：

```java
// Before
HttpClientSseClientTransport.builder(baseUrl)
    .customizeRequest(req -> req.header("Authorization", "Bearer token"))
    .build();

// After
HttpClientSseClientTransport.builder(baseUrl)
    .httpRequestCustomizer(req -> req.header("Authorization", "Bearer token"))
    .build();
```

> **NOTE**：如果你已经迁移到 `McpClientCustomizer<B>` API，则无需进一步操作。

#### 移除 Sealed MCP Schema 接口 (Sealed MCP Schema Interfaces Removed)

以下接口不再是 `sealed`：
`McpSchema.JSONRPCMessage`、`McpSchema.Request`、`McpSchema.Result`、`McpSchema.Notification`、
`McpSchema.ResourceContents`、`McpSchema.CompleteReference` 和 `McpSchema.Content`。

##### 影响

依赖 sealed 层级保证完备性、对这些类型做穷举 `switch` 表达式的代码，没有 `default` 分支时将无法再编译。

##### 迁移

对这些类型的任何穷举 `switch` 添加 `default` 分支：

```java
// Before (no default needed when McpSchema.Content was sealed)
String text = switch (content) {
    case McpSchema.TextContent tc   -> tc.text();
    case McpSchema.ImageContent ic  -> "[image]";
    case McpSchema.EmbeddedResource er -> "[resource]";
};

// After
String text = switch (content) {
    case McpSchema.TextContent tc   -> tc.text();
    case McpSchema.ImageContent ic  -> "[image]";
    case McpSchema.EmbeddedResource er -> "[resource]";
    default -> throw new IllegalArgumentException("Unknown content type: " + content);
};
```

> **NOTE**：此变更不太可能影响通过注解或 Spring AI 更高层抽象与 MCP 交互的大多数 Spring AI 用户。

### `Usage` 上的统一缓存用量指标 (Unified Cache Usage Metrics on `Usage`)

`org.springframework.ai.chat.metadata.Usage` 接口新增两个默认方法 `getCacheReadInputTokens()` 和 `getCacheWriteInputTokens()`。当供应商未上报值时，两者都返回 `null`。

Anthropic、Bedrock Converse、OpenAI 和 Google GenAI 会填充它们：Anthropic 和 Bedrock 双向都填，OpenAI 和 Google 仅填充缓存读取。

此前将类型转换为原生类型、或读取供应商特定元数据键来获取这些数值的代码，可以改用接口方法。示例参见 [[Java/Spring AI/Reference/008 Chat Response Metadata|提示词缓存用量指标 (Prompt Cache Usage Metrics)#_prompt_cache_usage_metrics]]。

### Anthropic 模块 (Anthropic Module)

`spring-ai-anthropic` 现在构建在 `com.anthropic:anthropic-java` 之上，替代了此前手写的 `RestClient` / `WebClient` 实现。

对大多数应用而言，该变更是透明的。Maven 构件、`spring.ai.anthropic.*` 配置以及 `AnthropicChatModel` / `AnthropicChatOptions` / `ChatClient` API 都得以保留，通过 `ChatClient` 或 `ChatModel.call(Prompt)` 编写的代码无需更新。

从 `org.springframework.ai.anthropic.api` 导入、使用 `AnthropicApi` 参数构造 `AnthropicChatModel`、或依赖旧的 `maxTokens` 默认值的代码需要注意。

#### 影响

- `org.springframework.ai.anthropic.api.AnthropicApi` 及其所有嵌套 record 类型（`ChatCompletionRequest`、`ContentBlock`、`Tool`、`ToolChoice*`、流式事件 record）已消失。引用它们的代码无法编译。
- 公开的 `AnthropicChatModel(AnthropicApi, AnthropicChatOptions, ...)` 构造器已消失。请使用 `AnthropicChatModel.builder()`。
- `AnthropicChatOptions#maxTokens` 默认值从 `500` 变为 `4096`。触及旧上限的响应现在会运行得更久，token 用量相应更高。
- `AnthropicCacheOptions`、`AnthropicCacheStrategy`、`AnthropicCacheTtl`、`CacheBreakpointTracker` 和 `CacheEligibilityResolver` 已从 `api`（及 `api.utils`）移出，进入根 `org.springframework.ai.anthropic` 包。
- `AnthropicCacheType`、`StreamHelper` 和 `metadata.AnthropicRateLimit` 已被移除；直接使用等价 SDK 类型（`CacheControlEphemeral`、`AsyncStreamResponse<RawMessageStreamEvent>`、`RateLimitException`）。
- `CitationDocument` 已重命名为 `AnthropicCitationDocument`。
- `com.anthropic:anthropic-java` 会传递地把 `com.squareup.okhttp3:okhttp` 带入 classpath。

#### 迁移

更新已移动缓存与引用类的 import：

| 之前 | 之后 |
| --- | --- |
| `org.springframework.ai.anthropic.api.AnthropicCacheOptions` | `org.springframework.ai.anthropic.AnthropicCacheOptions` |
| `org.springframework.ai.anthropic.api.AnthropicCacheStrategy` | `org.springframework.ai.anthropic.AnthropicCacheStrategy` |
| `org.springframework.ai.anthropic.api.AnthropicCacheTtl` | `org.springframework.ai.anthropic.AnthropicCacheTtl` |
| `org.springframework.ai.anthropic.api.utils.CacheBreakpointTracker` | `org.springframework.ai.anthropic.CacheBreakpointTracker` |
| `org.springframework.ai.anthropic.api.utils.CacheEligibilityResolver` | `org.springframework.ai.anthropic.CacheEligibilityResolver` |
| `org.springframework.ai.anthropic.api.CitationDocument` | `org.springframework.ai.anthropic.AnthropicCitationDocument` |

`AnthropicCacheStrategy`（`NONE`、`TOOLS_ONLY`、`SYSTEM_ONLY`、`SYSTEM_AND_TOOLS`、`CONVERSATION_HISTORY`）和 `AnthropicCacheTtl`（`FIVE_MINUTES`、`ONE_HOUR`）保持相同的枚举值。

将直接使用构造器改为使用 builder：

```java
// Before
AnthropicApi anthropicApi = new AnthropicApi(apiKey);
AnthropicChatModel chatModel = new AnthropicChatModel(anthropicApi, options);

// After
AnthropicChatModel chatModel = AnthropicChatModel.builder()
    .apiKey(apiKey)
    .defaultOptions(options)
    .build();
```

如果你依赖 `500` token 默认值来控制成本，请显式设置它：

```java
AnthropicChatOptions.builder()
    .maxTokens(500)
    // ...
    .build();
```

[[Java/Spring AI/Reference/Models/chat/115 Anthropic Migration|将 Anthropic 模块迁移到官方 Java SDK]] 涵盖了其余内容：直接 SDK 访问、流式行为、提示词缓存、引用（citations）以及被移除的类型。

#### 新的聊天选项 (New Chat Options)

`spring-ai-anthropic` 还新增四个聊天选项。每个选项的完整参考在 [[Java/Spring AI/Reference/Models/chat/018 Anthropic|Anthropic Chat]] 中；要点如下：

| 选项 | 新增内容 |
| --- | --- |
| Thinking 展示 | `thinkingEnabled` / `thinkingAdaptive` builder 上的 `Display.SUMMARIZED` 和 `Display.OMITTED`，使 Claude 可以使用思考预算而无需展示完整推理。 |
| 服务层级 | Anthropic 优先容量层级的 `AnthropicServiceTier.AUTO` / `STANDARD_ONLY`。属性 `spring.ai.anthropic.chat.service-tier`。 |
| 内置网络搜索 | `AnthropicWebSearchTool` 让 Claude 在请求期间搜索网络。属性位于 `spring.ai.anthropic.chat.web-search-tool.*`。 |
| 推理地域 | `inferenceGeo("us")` 或 `inferenceGeo("eu")` 用于数据驻留路由。属性 `spring.ai.anthropic.chat.inference-geo`。 |

> **NOTE**：如果你是从 `1.1.x`（或 `1.0.x`）升级而来，完整的 `RestClient` → SDK 迁移指南参见 [将 Anthropic 模块迁移到官方 Java SDK](https://docs.spring.io/spring-ai/reference/api/chat/anthropic-migration.html)。
