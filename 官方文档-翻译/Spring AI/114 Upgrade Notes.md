---
created: 2026-10-28
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/upgrade-notes.html
status: 已完成
---

# 升级说明 (Upgrade Notes)

> 原文：https://docs.spring.io/spring-ai/reference/upgrade-notes.html（Spring AI 2.1.0 Reference）

## 升级到 2.1.0 (Upgrading to 2.1.0)

> **本节速览**（⚠️ 破坏性变更 / ⚠️ 变更 / 🆕 新增 / 🪦 弃用）：
>
> | 条目 | 类型 | 一句话影响 |
> | --- | --- | --- |
> | Spring Boot 4.2 | ⚠️ | 构建基线升级，需同步升级 Spring Boot |
> | 2.1 新增能力（upsert、会话记忆、工具调用确认、OpenAI Responses） | 🆕 | 纯新增，无需迁移 |
> | `DecisionModel` API | 🆕 | 新决策模型抽象（OpenAI/Ollama/System One 三实现） |
> | 消息部件（`MessagePart`） | 🆕 | `AssistantMessage`/`UserMessage` 内容变为有序部件列表，旧 API 兼容 |
> | 部件的流式契约 | 🆕 | 流式分片携带带索引的局部部件与响应 id |
> | Anthropic Java SDK 3.x | ⚠️ | 移除 `temperature`/`topP`/`topK`；API 密钥改 `Authorization: Bearer` |
> | Anthropic Thinking 返回方式 | ⚠️ | 变为单次生成的 `ReasoningPart`，从 `getReasoning()` 读取 |
> | Google GenAI 候选与部件 | ⚠️ | 每个候选一个 `Generation`；`isThought` 元数据已移除 |
> | `OpenAiChatModel` 消息部件 | ⚠️ | 按部件构建消息；`reasoning_content` → `ReasoningPart` |
> | OpenAI Finish Reason | ⚠️ | API 未定义的 finish reason 不再报 `null` |
> | DeepSeek 消息部件 | ⚠️ | `DeepSeekAssistantMessage` 弃用；prefix 标志改为元数据 |
> | DeepSeek 流式通道 | ⚠️ | 改经 `chatCompletionStreamRaw`，mock 打桩需同步 |
> | `OpenAiConnectionDetails` | 🆕 | base URL/API 密钥经 `ConnectionDetails` 解析 |
> | Bedrock 单 `Generation` | ⚠️ | 响应为有序部件的单次生成；流式保留推理 |
> | `BedrockChatOptions.requestParameters` | ⚠️ | `Map<String,String>` → `Map<String,Object>`（源码级） |
> | Mistral 消息部件 | ⚠️ | 文本块无分隔符拼接；`ThinkChunk` 新增 `signature` |
> | Ollama 消息部件 | ⚠️ | 思考内容会回放给 Ollama |
> | 向量维度取自存储 | ⚠️ | 不再询问嵌入模型；Qdrant/Redis 新增 `dimensions` |
> | 空的 `upsert` | ⚠️ | 空列表直接返回，不调用数据库 |
> | `TokenTextSplitter` 块重叠 | 🆕 | `withChunkOverlap(int)` 可选 |
> | PgVector `distance` 保留键 | ⚠️ | 不再覆盖文档自带的 `distance` 元数据 |
> | Finish Reason 类别 | 🆕 | `FinishReasonCategory` 跨提供商归一化 |
> | `entity(...)` 与被过滤响应 | ⚠️ | 抛 `ContentFilteredException`；`responseEntity` 返回 null 实体 |
> | `StructuredOutputValidationAdvisor` | ⚠️ | 不再重复被过滤的响应 |
> | `ChatMemory` 弃用 | 🪦 | 由会话记忆取代，3.0.0 移除 |
> | Guardrail 拒答标记 | ⚠️ | 拒答带 `guardrailRefusal` finish reason；entity 抛 `GuardrailRefusalException` |
> | Modern MCP 补全归属 | ⚠️ | 补全归属于提示/模板（RC2 → GA 变更） |

### Spring Boot 4.2

Spring AI 2.1 构建于 Spring Boot 4.2 之上，而 Spring AI 2.0 构建于 Spring Boot 4.1。请将应用与 Spring AI 2.1 一起升级到 Spring Boot 4.2。

### 2.1 中的新增能力 (New in 2.1)

以下能力是纯新增的，无需迁移：

* `VectorStore.upsert(...)` 在写入文档的同时写入你自己计算的嵌入向量（embedding），并替换 id 相同的文档。参见“写入用户提供的嵌入向量 (Writing User-Supplied Embeddings)”。
* `VectorStoreRetriever.similaritySearch(float[], SearchRequest)` 使用你自己计算的查询嵌入向量进行搜索，无需借助存储所配置的嵌入模型。参见“使用用户提供的查询嵌入向量搜索 (Searching with a User-Supplied Query Embedding)”。
* 会话记忆（Session Memory）把对话（包括工具调用）保存为事件日志（event log），并在其增长时进行压缩（compaction）。它取代了已弃用的 `ChatMemory` API，参见下文“对话记忆 (Chat Memory)”一节。
* 工具调用确认（Tool Call Confirmation）会暂停工具调用循环，让人可以在工具运行前批准该次工具调用，参见 [[129 Tool Call Confirmation|工具调用确认 (Tool Call Confirmation)]]。
* `OpenAiResponsesChatModel` 支持 OpenAI Responses API，与 `OpenAiChatModel` 的 Chat Completions API 并列，参见 [[131 OpenAI Responses API|OpenAI Responses API]]。
* `DecisionModel` 是新的模型 API，见下一节及 [[125 Decision Models|决策模型 (Decision Models)]]。

### 决策模型 (Decision Models)

#### 新增：`DecisionModel` API (New: `DecisionModel` API)

新的 `DecisionModel` API 位于 `org.springframework.ai.decision` 包，用于在一组已知结果之间做出选择（例如是/否、若干类别之一、量表上的某一级别），并给出每种结果的可能性。它与其他模型 API 的形状一致：传入 `DecisionPrompt`，返回 `DecisionResponse`，由 `DecisionOptions` 调整调用。提供三种实现：

* `OpenAiDecisionModel`：基于 OpenAI Decisions API，由 OpenAI starter 在 `spring.ai.openai.decision` 前缀下自动配置。参见 OpenAI 决策模型 (OpenAI Decision Models)；
* `OllamaDecisionModel`：通过 `spring-ai-systemone` 模块的 `SystemOneClient` 对接 Ollama 的 `/v1/systemone` 端点，由 Ollama starter 在 `spring.ai.ollama.decision` 前缀下自动配置，默认模型为 `d1-omni:600m`，并可通过 `spring.ai.ollama.init.decision` 在启动时拉取决策模型。参见 Ollama 决策模型 (Ollama Decision Models)；
* `SystemOneDecisionModel`：面向 `/v1/systemone` 端点设计，使用 `spring-ai-systemone` 模块中该协议的 `SystemOneClient`，可用于 TypeSafe、Laya、llmman、Ollama 及其他兼容的推理服务，由 `spring-ai-starter-model-systemone` starter 在 `spring.ai.systemone` 前缀下自动配置。参见 System One 决策模型 (System One Decision Models)。

决策模型的观测（observation）操作名为 `decision`，新的 `spring-ai-autoconfigure-model-decision-observation` 模块会添加 token 用量指标。参见决策模型 (Decision Models)。

### 消息部件 (Message Parts)

#### 新增：`AssistantMessage` 与 `UserMessage` 上有序的 `MessagePart` 内容 (New: Ordered `MessagePart` Content on `AssistantMessage` and `UserMessage`)

`AssistantMessage` 和 `UserMessage` 现在把内容保存为有序的 `MessagePart` 条目列表（`TextPart`、`ReasoningPart`、`ToolCallPart`、`ToolResultPart`、`MediaPart`、`UnknownPart`），通过 `getParts()` 获取。`getText()`、`getMedia()`、`getToolCalls()` 以及新增的 `getReasoning()` 都是这些部件的视图。参见 [[015 Chat Models|消息部件 (Message Parts)]]。

> ⚠️ **影响**

构造器和现有的 builder 方法继续可用，并按 text、tool calls、media 的顺序生成部件，因此无需改动代码。

* `getMedia()` 和 `getToolCalls()` 返回不可变列表；请通过 builder 添加媒体和工具调用，而不要修改返回的列表。
* 两种消息类型的 `equals()` 与 `hashCode()` 比较的是部件，因此媒体现在参与相等性判断；`Media` 获得基于 id、MIME 类型和数据的值相等性（name 被排除在外，因为它默认是随机值）。
* 只有部件而没有文本部件的消息，其文本为空；仅当消息没有任何部件时 `getText()` 才是 `null`。
* 在同时持有部件的 builder 上（例如 `mutate()` 返回的 builder），遗留的 setter 会就地替换其对应类型的部件，而不是追加：`content(...)` 替换文本部件，`toolCalls(...)` 替换工具调用部件，`media(...)` 替换媒体部件，`ToolResponseMessage` 上的 `responses(...)` 替换工具结果部件。
  若想保留已有文本部件并在部件末尾追加一个新的，请改用 `part(TextPart.of(...))`。

> 🪦 **已弃用**

以下内容仍会写入或接受一个版本，之后移除。

* `AbstractMessage` 所有子类的 protected `textContent` 字段予以保留，但应通过 `getText()` 访问。
* `AssistantMessage` 与 `UserMessage` 的 protected `media` 字段，为读取它的子类保留。
* `ToolResponseMessage` 的 protected `responses` 字段，为读取它的子类保留。

#### 新增：部件的流式契约 (New: Streaming Contract for Parts)

流式分片（chunk）携带带索引的局部部件（`StreamingParts`）和响应 id，`MessageAggregator` 由它们重建完整部件。只读取 `getText()` 的原始 `ChatModel.stream()` 订阅者看到的文本增量与之前完全一致。推理（reasoning）增量现在把文本放在 `ReasoningPart` 中携带。

> ⚠️ **影响**

流式分片的文本永远不会是 `null`，因此 `map(AssistantMessage::getText).collect(Collectors.joining()))` 继续可用。

API 支持流式传输工具调用参数的聊天模型（Anthropic、OpenAI Chat Completions 与 Responses、Bedrock Converse、DeepSeek）会把每个参数增量作为持有局部 `ToolCallPart` 的分片发出，之后完整调用仍只到达一次，与之前一样。局部 `ToolCallPart` 不是一次工具调用：`getToolCalls()` 和 `hasToolCalls()` 会跳过它，因此不会触发任何执行，`MessageAggregator` 也跳过它，聊天记忆永远不会持久化它。`ChatClient` 会透传这些分片，让 UI 能够展示进行中的调用；`.stream().content()` 不受影响，因为它们不携带文本。参见 [[065 Tool Calling|流式工具调用参数 (Streaming Tool Call Arguments)]]。

在 2.1.0-M1 和 2.1.0-RC1 中，`MessageAggregator` 会把局部 `ToolCallPart` 的参数追加到对应的调用上。现在它会跳过它们，因此只以局部 `ToolCallPart` 形式流式发送工具调用的自定义聊天模型，聚合后的消息将不包含该工具调用。这样的聊天模型必须像内置聊天模型一样，同时发出完整的 `ToolCallPart`，且索引与其增量相同。

### Anthropic

#### 变更：Anthropic Java SDK 3.x (Changed: Anthropic Java SDK 3.x)

Anthropic 模块现在使用 Java SDK `3.4.0` 和 API 版本 `2026-10-21`。请从模型默认值和请求选项中移除 `temperature`、`topP` 和 `topK`，包括显式的默认值。移除 `spring.ai.anthropic.chat.temperature`、`spring.ai.anthropic.chat.top-p` 和 `spring.ai.anthropic.chat.top-k`，包括它们的旧版 `.options` 别名。保留的 Java 方法和 Boot 属性自 `2.1.0` 起弃用，旧类别名自 `2.0.0` 起弃用。模型默认值和请求选项中的采样值会被丢弃，并记录 `WARN` 日志。

API 密钥现在使用 `Authorization: Bearer` 而非 `X-Api-Key`。请更新依赖旧请求头的代理、拦截器和请求头白名单。详情参见 [[115 Anthropic Migration|Anthropic Java SDK 3.x 迁移]]。

#### 变更：Thinking 现在作为单次生成的 `ReasoningPart` 返回 (Changed: Thinking Is Returned as `ReasoningPart`s of a Single Generation)

`AnthropicChatModel` 把响应中的每个内容块按块顺序映射为一个 `MessagePart`：thinking 和 redacted thinking 变成 `ReasoningPart`，其负载（payload）携带签名或被编辑块的数据；Spring AI 尚未建模的块（服务端工具调用、服务端工具结果、容器上传）变为 `UnknownPart`，而不再是被丢弃。回放给 Anthropic 的助手消息按部件顺序回放，因此带签名的 thinking 块保留在它所解释的工具调用之前，服务端工具块按其到达时的 JSON 原样发回；由其他提供商产生的推理内容和 `UnknownPart` 不会被回放。参见 [[018 Anthropic|响应结构 (Response Structure)]]。

> ⚠️ **影响**

* 非流式响应只有一个 `Generation`；原来独立的 thinking 与 redacted thinking 生成不复存在。请从 `getResult().getOutput().getReasoning()` 读取推理内容。
* 包级私有的 `AnthropicChatModel.AnthropicAssistantMessage` 已移除，`anthropicThinkingContents` 元数据条目一并移除。从旧版本聊天记忆恢复的消息在回放时会丢失其 thinking 块。
* `signature` 与 `data` 元数据键不再设置在非流式响应上。
* 被编辑（redacted）的 thinking `ReasoningPart` 没有文本；其负载类型为 `AnthropicChatModel.PAYLOAD_REDACTED_THINKING`。

> 🪦 **已弃用**

流式分片仍会携带 `thinking`（`AnthropicChatModel.THINKING_METADATA_KEY`）、`thinkingText`（`AnthropicChatModel.THINKING_TEXT_METADATA_KEY`）、`signature` 和 `data` 元数据键一个版本；请改为读取分片的部件。

### Google GenAI

#### 变更：每个候选一个 `Generation`，消息部件有序 (Changed: One `Generation` per Candidate, with Ordered Message Parts)

`GoogleGenAiChatModel` 现在为每个响应候选返回一个 `Generation`，其消息按顺序持有 Gemini 部件：thought 成为 `ReasoningPart`，文本成为 `TextPart`，函数调用成为 `ToolCallPart`，内联数据成为 `MediaPart`，服务端工具调用与响应、可执行代码、代码执行结果和文件数据成为 `UnknownPart`。每个 thought 签名作为携带它的部件的 `OpaquePayload`，并在同一部件上回放。参见 [[022 Google GenAI|消息部件 (Message Parts)]]。

> ⚠️ **影响**

* 启用 `includeThoughts` 后，thought 不再是带有 `isThought` 元数据键的独立生成，函数调用候选也不再被拆成 thought、工具调用和回答三个生成。`getResult()` 是整个候选，因此 `ChatClient...content()` 返回的是回答而不是第一个 thought。请用 `AssistantMessage.getReasoning()` 读取 thought。
* 同一候选中位于函数调用之前的文本是消息文本的一部分。
* 服务端工具部件、可执行代码和代码执行结果会在消息回放时发回 Gemini，而不再是被丢弃。
* 流式分片携带响应 id 和带索引的局部部件，如上文流式契约所述。

> 🔧 **迁移**

替换遍历 `getResults()` 并按 `isThought` 元数据键过滤的代码：

```java
// Before
List<String> thoughts = response.getResults().stream()
    .filter(g -> Boolean.TRUE.equals(g.getOutput().getMetadata().get("isThought")))
    .map(g -> g.getOutput().getText())
    .toList();

// After
List<String> thoughts = response.getResult().getOutput().getReasoning().stream()
    .map(ReasoningPart::text)
    .toList();
```

> 🗑️ **已移除**

* `GoogleGenAiChatModel.THOUGHT_METADATA_KEY` 及其命名的 `isThought` 元数据键（在 2.0.x 系列中添加过）已删除。仍携带该键的助手消息（例如从 2.0.x 写入的聊天记忆恢复的消息）不再作为 thought 回放给 Gemini：其文本按普通文本发送，Gemini 可以接受。

> 🪦 **已弃用**

* `thoughtSignatures` 消息元数据列表仍会写入，并用于回放其部件未携带签名的消息的签名，但部件负载才是事实来源（source of truth）。

### OpenAI Chat Completions

#### 变更：`OpenAiChatModel` 基于消息部件构建消息 (Changed: `OpenAiChatModel` Builds Its Messages from Message Parts)

`OpenAiChatModel` 把 Chat Completions 响应中的每个 choice 映射为有序的消息部件：OpenAI 兼容服务端的 `reasoning_content`（或 `reasoning`）字段成为 `ReasoningPart`，content 成为 `TextPart`，每个函数工具调用成为 `ToolCallPart`，音频输出成为 `MediaPart`。服务端在工具调用上返回的额外字段（例如 `extra_content` 中的 Gemini thought 签名）作为该 `ToolCallPart` 的 `OpaquePayload`（provider 为 `OpenAiChatModel.CHAT_COMPLETIONS_PROVIDER`，kind 为 `OpenAiChatModel.PAYLOAD_TOOL_CALL_ADDITIONAL_PROPERTIES`）。助手消息从其部件回放，用户消息的部件按其顺序发送，因此文本与媒体可以交错。参见 [[030 OpenAI|消息部件 (Message Parts)]]。

> ⚠️ **影响**

* 只含工具调用的 choice 不再持有空的 `TextPart`；`getText()` 仍返回空字符串。
* 没有负载的推理部件以 `reasoning_content` 回放，包括由其他聊天模型产生的推理部件，例如 `OpenAiResponsesChatModel` 为没有加密内容的 reasoning item 返回的推理文本（例如来自 Responses 兼容服务端后面的 `gpt-oss`）。由其他提供商签名的推理不会回放；如果一条消息本身带有某提供商的推理，也不会回放任何推理。若服务端拒绝 `reasoning_content`，请把 `replayReasoningContent` 设为 `false`。
* 流式分片携带带索引的局部推理部件与文本部件，如上文流式契约所述。
* 服务端在一轮的工具调用增量之前或之后流式发送的文本，不再被截断为第一个片段。

> 🪦 **已弃用**

以下消息元数据键仍会写入，并在部件未携带相应值时于回放时读取，保留一个版本；请改为读取部件。

* `reasoningContent`：改用 `AssistantMessage.getReasoning()`。在流式分片上它持有的是到目前为止累积的推理，而不是增量。
* `openai.tool_calls.additional_properties`：改用 `ToolCallPart` 的负载。

#### 变更：API 未定义的 Finish Reason 会被保留 (Changed: A Finish Reason That the API Does Not Define Is Kept)

OpenAI 兼容的提供商可能发送 OpenAI API 未定义的 finish reason（例如 `eos`），`OpenAiChatModel` 过去会把它报告为 `null`。`ChatGenerationMetadata.getFinishReason()` 现在按原样返回该值。API 定义的 finish reason 仍按其名称报告（例如 `STOP`）。

### DeepSeek

#### 变更：`DeepSeekChatModel` 基于消息部件构建消息 (Changed: `DeepSeekChatModel` Builds Its Messages from Message Parts)

`DeepSeekChatModel` 把每个 choice 映射为有序的消息部件：`reasoning_content` 成为 `ReasoningPart`，content 成为 `TextPart`，每个工具调用成为 `ToolCallPart`。助手消息从其部件回放，聊天前缀补全（chat prefix completion）标志是新的 `DeepSeekChatModel.PREFIX_METADATA_KEY`（`deepseek.prefix`）元数据条目，因此普通的 `AssistantMessage` 可以同时携带两者。参见 [[020 DeepSeek|消息部件 (Message Parts)]]。

> ⚠️ **影响**

* 只含工具调用的 choice 不再持有空的 `TextPart`；`getText()` 返回空字符串。
* 没有任何内容的 choice 的文本为空字符串，而不再是 `null`。
* 流式响应现在会保留推理：聚合后的消息持有 `ReasoningPart`，并以 `reasoning_content` 回放——DeepSeek 文档要求在思考模式下，携带工具的请求中的每条助手消息都必须如此。
* 早期助手消息（包括流式产生的）的推理，在不带工具的请求中也会以 `reasoning_content` 发送，API 会忽略它。
* 与工具调用在同一批流式分片中发送的推理（DeepSeek 通常在工具调用之前流式发送）不再被截断为最后一个片段。
* 前缀标志只在提示的最后一条消息上生效。

> 🪦 **已弃用**

`DeepSeekAssistantMessage` 已弃用并将移除。`DeepSeekChatModel` 仍会返回它，因此现有的强制类型转换继续可用，其访问器是普通 `AssistantMessage` 状态上的视图：

* `getReasoningContent()` 拼接 `ReasoningPart` 的文本，builder 的 `reasoningContent(...)` 会替换它们；请改用 `AssistantMessage.getReasoning()`。`setReasoningContent(...)` 无法改变不可变的部件：它只覆盖 `getReasoningContent()` 的返回值以及回放内容，而 `copy()` 或 `mutate()` 会把该覆盖转换为新消息的推理部件。
* `getPrefix()`、`setPrefix(...)` 和 builder 的 `prefix(...)` 读写 `DeepSeekChatModel.PREFIX_METADATA_KEY` 元数据条目；请直接设置该条目。

> 🗑️ **已移除**

自 2.0.0 起弃用的 `DeepSeekAssistantMessage.prefixAssistantMessage(...)` 工厂方法已移除。

> 🔧 **迁移**

````java
// Before
String reasoning = ((DeepSeekAssistantMessage) response.getResult().getOutput()).getReasoningContent();
Message prefix = DeepSeekAssistantMessage.builder().content("```python\n").prefix(true).build();

// After
List<ReasoningPart> reasoning = response.getResult().getOutput().getReasoning();
Message prefix = AssistantMessage.builder()
	.content("```python\n")
	.properties(Map.of(DeepSeekChatModel.PREFIX_METADATA_KEY, true))
	.build();
````

把前缀消息的推理内容作为 `ReasoningPart` 添加，例如 `AssistantMessage.builder().part(ReasoningPart.of(...))`。

#### 变更：`DeepSeekChatModel` 通过 `DeepSeekApi.chatCompletionStreamRaw` 流式传输 (Changed: `DeepSeekChatModel` Streams Through `DeepSeekApi.chatCompletionStreamRaw`)

`DeepSeekChatModel` 通过新的 `DeepSeekApi.chatCompletionStreamRaw` 流式传输，它按服务端发送的原样返回分片，从而能够流式传输工具调用参数的增量。`DeepSeekApi.chatCompletionStream` 仍会合并某个工具调用的分片，`DeepSeekChatModel` 不再使用它。

> ⚠️ **影响**

覆盖 `chatCompletionStream` 的 `DeepSeekApi` 子类不再被 `DeepSeekChatModel` 调用。只对 `chatCompletionStream` 打桩的测试 mock 会从 `chatCompletionStreamRaw` 返回 `null`，流式传输将以 `NullPointerException` 失败。

> 🔧 **迁移**

改为覆盖或打桩 `chatCompletionStreamRaw`，而不是 `chatCompletionStream`。

### OpenAI 服务连接 (OpenAI Service Connections)

#### 新增：`OpenAiConnectionDetails` (New: `OpenAiConnectionDetails`)

OpenAI 自动配置现在通过 Spring Boot 的 `ConnectionDetails` Bean（`OpenAiConnectionDetails`）解析 base URL 和 API 密钥。默认情况下，该 Bean 由 `spring.ai.openai.base-url` 和 `spring.ai.openai.api-key` 属性支撑，因此现有配置继续可用。声明自己的 `OpenAiConnectionDetails` Bean 会取代这两个属性，而模型级覆盖（如 `spring.ai.openai.chat.base-url`、`spring.ai.openai.chat.api-key`）仍然优先生效。这是把 OpenAI 模型指向运行在容器中的 OpenAI 兼容服务端的钩子，例如通过 Testcontainers 或 Docker Compose。参见 [[030 OpenAI|连接详情 (Connection Details)]]。

### Bedrock Converse

#### 变更：一个响应是有序 `MessagePart` 的单次生成 (Changed: A Response Is a Single Generation of Ordered `MessagePart`s)

`BedrockProxyChatModel` 把响应中的每个内容块按块顺序映射为一个 `MessagePart`：文本成为 `TextPart`，tool use 成为 `ToolCallPart`，带签名或被编辑的推理成为 `ReasoningPart`，其负载携带签名或 Base64 编码的被编辑内容。助手消息按部件顺序回放给 Bedrock，`UserMessage` 的部件按其顺序发送，因此文本与媒体可以交错。流式响应现在会携带此前被丢弃的推理，因此带扩展思考（extended thinking）的流式工具循环也会回放其推理。参见 [[017 Amazon Bedrock Converse|推理 (Reasoning)]]。

> ⚠️ **影响**

* 非流式响应只有一个 `Generation`。包含多个文本块、或同时包含文本与工具调用的响应，过去会产生“每个文本块一个生成 + 工具调用一个生成”；请从 `getResult().getOutput().getText()` 读取拼接后的文本，从 `getResult().getOutput().getToolCalls()` 读取工具调用。
* 包级私有的 `BedrockAssistantMessage` 和 `BedrockReasoningContent` 已移除。请从 `getResult().getOutput().getReasoning()` 读取推理。
* 没有签名的推理（例如 OpenAI gpt-oss 模型返回的）只有当其 `ReasoningPart` 携带 `provider` 属性（`MessagePart.PROVIDER_ATTRIBUTE`）且取值为 `bedrock` 时才会回放，因此当对话历史不带部件属性地存储或重建时会丢失；由其他提供商产生的未签名推理不会回放。
* 流式文本增量现在把文本放在带索引的局部 `TextPart` 中携带；每个分片的 `getText()` 返回与之前相同的增量。
* 流现在会为推理增量、推理签名和被编辑的推理发出额外的分片。它们的 `getText()` 为空且不携带工具调用，因此统计分片数量或把每个分片都当作回答文本的代码会看到它们。

#### `BedrockChatOptions.requestParameters` 扩展为 `Map<String, Object>` (`BedrockChatOptions.requestParameters` widened to `Map<String, Object>`)

`BedrockChatOptions.requestParameters`（及其 Spring Boot 属性镜像 `BedrockConverseProxyChatProperties.requestParameters`）的类型从 `Map<String, String>` 扩展为 `Map<String, Object>`。这允许嵌套的 map 和 list 作为值，用于结构化的提供商专有字段（例如通过 Bedrock Converse 的 `additionalModelRequestFields` 传递的 Anthropic `output_config`）。

> ⚠️ **影响**

对于持有显式类型为 `Map<String, String>` 的变量并赋值给该 API 或从该 API 读取的调用方，这是源码级的破坏性变更。内联 map 字面量以及已经使用 `Map<String, Object>`（或 `var`）的调用方不受影响。

> 🔧 **迁移**

把显式类型为 `Map<String, String>` 的变量改为 `Map<String, Object>`：

<details>
<summary>查看代码</summary>

```java
// Before
Map<String, String> params = Map.of("anthropic_version", "bedrock-2023-05-31");
BedrockChatOptions options = BedrockChatOptions.builder()
    .requestParameters(params)
    .build();

// After
Map<String, Object> params = Map.of("anthropic_version", "bedrock-2023-05-31");
BedrockChatOptions options = BedrockChatOptions.builder()
    .requestParameters(params)
    .build();
```

</details>

现在支持嵌套值：

```java
BedrockChatOptions options = BedrockChatOptions.builder()
    .requestParameters(Map.of("output_config", Map.of("effort", "low")))
    .build();
```

```yaml
spring:
  ai:
    bedrock:
      converse:
        chat:
          request-parameters:
            output_config:
              effort: low
            anthropic_version: bedrock-2023-05-31
```

> 注意：map 的键按字面绑定——请使用提供商字段的确切名称（例如 `output_config`，而不是 `output-config`）。

### Mistral AI

#### 变更：`MistralAiChatModel` 基于消息部件构建消息 (Changed: `MistralAiChatModel` Builds Its Messages from Message Parts)

`MistralAiChatModel` 把响应中的每个内容块按块顺序映射为一个 `MessagePart`：thinking 成为 `ReasoningPart`，文本成为 `TextPart`，引用标记或图片块成为 `UnknownPart`；工具调用随后成为 `ToolCallPart`。携带 Mistral 推理或其他 Mistral 内容块的助手消息按部件顺序作为内容块回放，因此推理模型会拿回它的思考内容，正如 Mistral 所推荐的那样。带媒体的 `UserMessage` 的部件按其顺序发送，因此文本与图片可以交错。参见 [[024 Mistral AI|推理内容 (Reasoning Content)]]。

> ⚠️ **影响**

* `getText()` 无分隔符地拼接响应中的文本块；过去它使用平台行分隔符拼接，这会把文本在引用处拆开。
* 流式分片现在总是在 `ChatResponseMetadata` 中携带响应 id 和模型；没有用量信息的分片报告空的 usage。
* 推理只在其 `ReasoningPart` 携带 `provider` 属性（`MessagePart.PROVIDER_ATTRIBUTE`）且取值为 `mistral_ai` 时才回放，因此当对话历史不带部件属性地存储或重建时会丢失。
* 没有推理部件的助手消息（例如由旧版本构建的），其 `thinking_content` 元数据键下的思考内容会作为 thinking 块回放；旧版本从不把思考内容发回。
* 带媒体但没有文本的 `UserMessage` 不再发送空的文本块。
* `MistralAiApi.ChatCompletionMessage.ThinkChunk` 新增 `signature` 组件；使用 record 模式解构它的代码必须补充该组件。

> 🪦 **已弃用**

* `MistralAiChatModel.THINKING_CONTENT_METADATA`：请从 `getResult().getOutput().getReasoning()` 读取推理。该元数据条目仍会写入，且仅在助手消息没有推理部件时才在回放中读取。

### Ollama

#### 变更：`OllamaChatModel` 基于消息部件构建消息 (Changed: `OllamaChatModel` Builds Its Messages from Message Parts)

`OllamaChatModel` 把响应消息映射为有序的消息部件：thinking 成为 `ReasoningPart`，content 成为 `TextPart`，每个工具调用成为 `ToolCallPart`，顺序即如此。带推理部件的助手消息会带着思考内容发回 Ollama，因此思考模型能看到它此前的推理，例如在工具调用循环的多轮之间。旧版本不会把思考内容发回。参见 [[027 Ollama|思考模式（推理）(Thinking Mode (Reasoning))]]。

> ⚠️ **影响**

* 用 `getResult().getOutput().getReasoning()` 读取思考内容。
* 空的 thinking 或 content 不产生部件，因此带工具调用的响应在它们之前没有空的文本部件。没有任何部件的消息（例如流的最后一个分片）的文本仍为空。
* 在流中，thinking 与 content 的增量是带流索引的局部部件，`MessageAggregator` 把它们拼接为完整部件。Ollama 整体发送的工具调用是完整部件。
* Ollama 只有一个 thinking 字段，因此多个推理部件会以换行拼接后发回。带负载的推理部件（例如其他提供商签名或加密的推理）不会发送给 Ollama。

> 🪦 **已弃用**

* 消息元数据和生成元数据中的 `thinking` 条目：请从 `getResult().getOutput().getReasoning()` 读取推理。该条目仍会写入，且仅在助手消息没有推理部件（例如由旧版本存储的消息）时才在回放中读取。

### 向量数据库 (Vector Stores)

#### 变更：向量维度取自存储，而非嵌入模型 (Changed: The Vector Size Comes from the Store, Not from the Embedding Model)

支持 `upsert` 和使用查询嵌入向量搜索的向量数据库，会在发送每个向量前对照索引宽度进行校验。宽度取自配置的 `dimensions`，否则取自已有的索引、表或集合。只有在它们自己创建索引时才会询问嵌入模型。`QdrantVectorStore` 和 `RedisVectorStore` 新增 `dimensions` builder 选项以及 `spring.ai.vectorstore.qdrant.dimensions` 和 `spring.ai.vectorstore.redis.dimensions` 属性。参见 [[084 Vector Databases|写入用户提供的嵌入向量 (Writing User-Supplied Embeddings)]]。

> ⚠️ **影响**

* 使用 `upsert` 写入已有索引、或配置了 `dimensions` 的应用，不会调用嵌入模型来查询宽度。
* `PgVectorStore` 在启动时先查找已存在的表，再询问嵌入模型，并且不校验声明为普通 `vector` 的列。
* `ElasticsearchVectorStore` 在无法读取索引 mapping 时使用配置的 `dimensions`。
* 当宽度无法读取时，它保持未知，并在下次调用时再次读取，由数据库拒绝尺寸错误的向量。`RedisVectorStore` 则直接拒绝写入，因为 Redis 会无错误地存储尺寸错误的向量并且永远检索不到它。
* 当宽度未知时，观测（observation）会省略维度标签。

#### 变更：空的 `upsert` 什么都不做 (Changed: An Empty `upsert` Does Nothing)

`upsert` 是 2.1 的新增能力。在 2.1.0-M1 中，空列表的 `upsert` 会到达存储。扩展 `AbstractObservationVectorStore` 的存储（内置存储均如此）现在对空列表立即返回，不调用数据库、不产生观测。这对不支持 `upsert` 的存储同样成立：它只对非空列表抛出 `UnsupportedOperationException`。

### ETL 流程 (ETL Pipeline)

#### 新增：`TokenTextSplitter` 可选的块重叠 (New: Opt-In Chunk Overlap in `TokenTextSplitter`)

`TokenTextSplitter.builder().withChunkOverlap(int)` 让每个块以上一个块的最后若干 token 开头，从而使块边界附近的文本至少在某个块中是完整的。参见 [[082 ETL Pipeline|块重叠 (Chunk Overlap)]]。

> ⚠️ **影响**

* 重叠默认为 `0`，因此不设置重叠的切分器产生的块与之前完全一致。
* 重叠必须大于等于 0 且小于块大小。
* 覆盖 `doSplit(String, int)` 的子类会替换整个算法，除非它调用新的 `doSplit(String, int, int)`，否则重叠对它不生效。

### PgVector 存储 (PgVector Store)

#### `distance` 是 `PgVectorStore` 的保留元数据键 (`distance` is a reserved metadata key in `PgVectorStore`)

`PgVectorStore` 会把计算出的相似度距离写入每个返回文档的元数据中（键为 `distance`，通过 `DocumentMetadata.DISTANCE`）。此前，如果存储的文档元数据本身含有 `distance` 键，它会被静默覆盖为计算值。该问题已修复：现在会保留存储的值，并在检测到冲突时记录警告。

> ⚠️ **影响**

如果你的文档把名为 `distance` 的字段用于领域数据（例如地理距离），该值现在能在相似度搜索后存活。每个受影响的文档会输出一条 `WARN` 级日志：

```
Skipping computed similarity distance for document <id> because its metadata already contains a 'distance' key
```

无论元数据键是否写入，计算出的相似度分数始终可通过 `Document.getScore()` 获取。

> 🔧 **迁移**

如果你依赖从 `document.getMetadata().get("distance")` 读取计算出的相似度距离，请改用 `document.getScore()`，它始终有值并返回 `1.0 - distance`（越大越相似）。如果你的文档把 `distance` 用于领域数据，建议重命名该字段以避免冲突和警告。

### 聊天客户端 (Chat Client)

#### 新增：Finish Reason 类别 (New: Finish Reason Categories)

`ChatGenerationMetadata.getFinishReasonCategory()` 把提供商的 finish reason 映射为 `FinishReasonCategory`（`COMPLETED`、`TRUNCATED`、`TOOL_CALL`、`FILTERED`、`OTHER`、`UNSPECIFIED`），`ChatResponse.hasFinishReasonCategory(...)` 检查响应的所有生成。`getFinishReason()` 仍返回提供商使用的名称。Spring AI 的聊天模型会对自己的 finish reason 进行分类。自定义 `ChatModel` 可以通过 `ChatGenerationMetadata.builder().finishReasonCategory(...)` 做同样的事。没有设置时，类别由原始 finish reason 推导。参见 [[004 Chat Client API|Finish Reason 类别 (Finish Reason Categories)]]。

#### 变更：`entity(...)` 对无法转换的被过滤响应抛出 `ContentFilteredException` (Changed: `entity(...)` Throws a `ContentFilteredException` for a Filtered Response It Cannot Convert)

当 `entity(...)` 转换的生成以 `FILTERED` 类别结束（例如 `content_filter`、`refusal`、`guardrail_intervened` 或 `SAFETY`），且其文本为空或无法转换时，`entity(...)` 抛出 `ContentFilteredException`。同一情形下 `responseEntity(...)` 返回响应，实体为 `null`。

> ⚠️ **影响**

* 能够转换的被过滤响应照常返回。
* 以前，`entity(...)` 会以转换器的解析错误失败，或在响应没有文本时返回 `null`。为被过滤响应捕获解析错误或处理 `null` 的代码现在会得到 `ContentFilteredException`，解析错误是它的 cause。
* 以前 `responseEntity(...)` 会以解析错误失败；现在返回实体为 `null` 的响应。
* `content()`、`chatResponse()` 和流式接口不变。

> 🔧 **迁移**

在需要处理被过滤响应的地方捕获 `ContentFilteredException`。它携带 finish reason、提供商返回的文本和响应。

#### 变更：`StructuredOutputValidationAdvisor` 不再重复被过滤的响应 (Changed: `StructuredOutputValidationAdvisor` Does Not Repeat a Filtered Response)

当响应校验失败且以 `FILTERED` 类别结束时，该 advisor 直接返回它，不再次询问模型。此前，它会带着校验错误重复请求最多 `maxRepeatAttempts` 次，而每次尝试都会以同样的方式被拦截。

### 对话记忆 (Chat Memory)

#### 已弃用：`ChatMemory` 被会话记忆取代 (Deprecated: `ChatMemory` in Favor of Session Memory)

`ChatMemory` API（`ChatMemory`、`MessageWindowChatMemory`、`ChatMemoryRepository`、`InMemoryChatMemoryRepository`）、`MessageChatMemoryAdvisor`、JDBC、Cassandra、Neo4j、MongoDB 和 Redis 聊天记忆存储库及其自动配置，均已在 3.0.0 中弃用并将移除。会话记忆（session memory，参见 [[116 Session Memory|会话记忆 (Session Memory)]]）取代了它们；“迁移到会话记忆 (Migrating to Session Memory)”指南（见 [[064 Chat Memory|对话记忆]]）给出了逐项对应关系。Cassandra、Neo4j、MongoDB 和 Redis 的会话存储（session store），以及 HSQLDB、Oracle、SQL Server 和 SQLite 的会话方言（session dialect），计划在 3.0.0 之前提供，届时这些弃用模块将被移除。

> ⚠️ **影响**

运行时行为不变：弃用的类型在 3.0.0 之前继续可用。

* 对话键移至 `MemoryAdvisor.CONVERSATION_ID`，取值与 `ChatMemory.CONVERSATION_ID` 相同，因此请求可以同时到达聊天记忆 advisor 和会话 advisor。
* `getConversationId(context)` 从 `BaseChatMemoryAdvisor` 上移到 `MemoryAdvisor`；`BaseChatMemoryAdvisor` 继承它，其实现无需改动。
* `VectorStoreChatMemoryAdvisor` 不被弃用。

### Advisors

#### 变更：Guardrail 拒答会被标记 (Changed: Guardrail Refusals Are Marked)

`SafeGuardAdvisor` 的失败响应现在会被标记为 guardrail 的拒答（refusal），finish reason 为 `GuardrailRefusal.FINISH_REASON`（`guardrailRefusal`）。`GuardrailRefusal.isRefusal(chatResponse)` 可以区分这种拒答与模型的回答，`GuardrailRefusal.generation(text)` 用于在你自己的 guardrail advisor 中构建一个拒答。参见 [[005 Advisors|Advisors]]。

> ⚠️ **影响**

失败响应的文本以及 `content()`、`chatResponse()`、`stream()` 的结果与之前相同。

* `ChatClient.entity(...)` 抛出 `GuardrailRefusalException`（携带拒答内容），而此前它把失败响应交给输出转换器。它是 `ContentFilteredException` 的子类。对默认的 JSON 转换器而言那次转换本来就会失败，因此异常类型发生了变化。对接受纯文本的转换器（如 `ListOutputConverter`）而言，调用过去返回转换后的失败响应，现在则抛出异常。
* `ChatClient.responseEntity(...)` 返回实体为 `null` 的响应，而不是执行转换。
* `StructuredOutputValidationAdvisor` 原样返回拒答，不校验它、也不再次询问模型。
* `SemanticCacheAdvisor` 不缓存拒答。
* 失败响应此前没有 finish reason。在流中，基于 `BaseAdvisor` 构建的 advisor 会在带 finish reason 的响应上运行其 `after` 步骤，因此链中位于 `SafeGuardAdvisor` 之前的 advisor 现在会在拒答上运行 `after`（它们此前已在调用上这样做）。

> 🔧 **迁移**

当链中有 `SafeGuardAdvisor` 时，请在 `entity(...)` 外捕获 `GuardrailRefusalException`，并用 `getRefusal()` 读取拒答内容。使用 `responseEntity(...)` 可以不抛异常地拿到拒答。

### Modern MCP 服务端 (Modern MCP Server)

#### 变更：补全归属于其提示或模板 (Changed: Completions Belong to Their Prompt or Template)

在 Spring AI 2.1.0-RC2 中，modern MCP 服务端（`spring.ai.mcp.server.protocol=MODERN`）通过独立的 `List<SyncCompletionRegistration>` Bean 和 `McpSyncCompletionRepository` 提供补全（completion）。两者均已移除：补全现在归属于其提示（prompt）或资源模板（resource template）。

> 🔧 **迁移**

* 把编程式注册的补全移到其提示或模板的 `withCompletionHandler` 上。
* `SyncResourceTemplateRegistration` 现在持有 SDK 的 `McpSyncResourceTemplate`。它的 `of(...)` 工厂方法不变，但访问器改为 `template()`：其 `definition()` 是原先 `resourceTemplate()` 返回的 `ResourceTemplate`，规范构造器（canonical constructor）接收 SDK 模板。

## 升级到 2.0.3 (Upgrading to 2.0.3)

> **本节速览**：
>
> | 条目 | 类型 | 一句话影响 |
> | --- | --- | --- |
> | 提示 token 用量与缓存 | ⚠️ | Anthropic/Bedrock 把缓存读写 token 计入 prompt tokens，避免重复计数 |
> | `TikaDocumentReader` 提取上限 | ⚠️ | 最多提取 1000 万字符，超出抛 `IllegalStateException`（可配 `-1` 恢复） |
> | Typesense 过滤转义加固 | ⚠️ | 字符串值改反引号字面量；日期改 epoch 毫秒（修复日期过滤） |

### 提示 token 用量与缓存 (Prompt Token Usage with Caching)

Anthropic 和 Bedrock Converse 现在把缓存读取（cache read）和缓存写入（cache write）token 计入 `Usage.getPromptTokens()` 和观测属性 `gen_ai.usage.input_tokens`，同步与流式响应均如此。此前这些值只统计未缓存的输入 token。Anthropic 的 `Usage.getTotalTokens()` 也包含缓存的输入 token；Bedrock 由提供商上报的总数本来就包含它们。单独的缓存读取与缓存写入用量字段仍然可用。如果你的应用此前为抵消旧行为而手动把缓存 token 加到提示 token 计数中，请移除该调整以避免重复计数。

### TikaDocumentReader 文本提取上限 (TikaDocumentReader Text Extraction Limit)

`TikaDocumentReader` 现在最多从文档中提取 `TikaDocumentReader.DEFAULT_MAX_CHARACTERS`（10,000,000）个字符。此前会把整个文档提取到内存中，因此一次读取的内存占用只受文档大小限制。

> ⚠️ **影响**

读取文本超过 10,000,000 个字符的文档现在抛出 `IllegalStateException`，而不再返回 `Document`。这大约相当于几千页文本，典型文档不受影响。

接收 `ContentHandler` 的构造器不受影响，因为处理器自行控制其写入上限。

> 🔧 **迁移**

传入显式上限以读取更大的文档，或传 `-1` 恢复旧行为。由于提取的文本保存在内存中，禁用上限只对来自可信来源的文档是安全的。

```java
// Before
new TikaDocumentReader(resource, ExtractedTextFormatter.defaults());

// After, reading documents of up to 50,000,000 characters
new TikaDocumentReader(resource, 50_000_000, ExtractedTextFormatter.defaults());

// After, without any limit
new TikaDocumentReader(resource, -1, ExtractedTextFormatter.defaults());
```

### Typesense 向量数据库过滤值转义加固 (Typesense Vector Store Filter Value Escaping Hardened)

`TypesenseFilterExpressionConverter` 不再把过滤值序列化为 JSON。`filter_by` 语法不是 JSON：只有反引号（backtick）界定字符串字面量，双引号会被当作值的一部分而非定界符。值现在以反引号字面量输出，包含反引号的值会被拒绝，`java.util.Date` 值以 epoch 毫秒输出。

> ⚠️ **影响**

* 字符串值过滤器生成的 `filter_by` 字符串格式发生变化，用反引号而非双引号界定值：

```
# Before
metadata.country: "BG"

# After
metadata.country: `BG`
```

对于不含反引号、双引号、圆括号、方括号、逗号、`&&` 或 `||` 的值，Typesense 对两种形式的求值结果相同，因此除线上格式外大多数应用不会看到行为变化。包含这些字符的值在此变更前会被错误匹配。
* 包含字面反引号的过滤值现在会在转换时以 `IllegalArgumentException` 被拒绝。Typesense 的 `filter_by` 解析器没有内嵌反引号的转义机制，此类值无法安全表示，在此变更前本就不可靠。
* 既不是 `Number`、`Boolean` 也不是 `Date` 的值用 `String#valueOf` 转换并以反引号字面量输出。此前这些值会被 JSON 序列化并用双引号包裹。例如枚举过滤值现在产生 ``metadata.day: `MONDAY` ``，而不再是 `metadata.day: "MONDAY"`。
* `java.util.Date` 过滤值现在以 epoch 毫秒输出，与 Typesense 客户端存储它们时的表示一致：

```
# Before
metadata.activationDate: "1970-01-01T00:00:02.000Z"

# After
metadata.activationDate: 2000
```

在此变更前日期过滤器无法匹配任何文档，因为存储的值是数字，而过滤器却拿带引号的字符串去比较。

> 🔧 **迁移**

除非你的应用属于以下情况，否则无需改动代码：

* 在测试中对 `TypesenseFilterExpressionConverter#convertExpression()` 产生的字符串做精确断言。请把期望更新为反引号界定的格式。
* 向 Typesense 向量数据库的 `SearchRequest.filterExpression()` 传入包含字面反引号的元数据值。请移除或替换反引号，此类值不再被接受。
* 曾绕开此前损坏的日期过滤行为，例如传入数字形式的 epoch 毫秒而不是 `Date`。这类过滤器继续可用，现在也可以直接传 `Date` 值。

## 升级到 2.0.2 (Upgrading to 2.0.2)

> **本节速览**：
>
> | 条目 | 类型 | 一句话影响 |
> | --- | --- | --- |
> | 语音合成与转录模型的观测 | 🆕 | OpenAI/ElevenLabs TTS 与 OpenAI 转录上报观测（指标与 span） |
> | Neo4j Chat Memory Repository | ⚠️ | 旧索引属性错误，新建正确索引，需手动清理过期索引 |

### 语音合成与转录模型的观测 (Observations for Text-to-Speech and Transcription Models)

OpenAI 的文本转语音（text-to-speech）模型和转录（transcription）模型、ElevenLabs 的文本转语音模型以及 Stability AI 的图像模型，现在会在存在 `ObservationRegistry` 时上报观测（Observations）（`gen_ai.client.operation`，其中 `gen_ai.operation.name` 被设置为 `text_to_speech`、`transcription` 或 `image`）。配置了注册表（registry）的应用程序将看到针对这些调用的新指标序列（metric series）和 span。内容日志处理器（content logging handlers）默认是关闭的；参见 [[106 Observability|可观测性 (Observability)]]。

### Neo4j Chat Memory Repository

#### 过期的索引被正确的属性索引取代 (Stale indexes replaced with correct property indexes)

`Neo4jChatMemoryRepositoryConfig` 创建的索引引用了错误的节点属性，因此始终为空，导致每次会话查找都回退为全标签扫描（full label scan）。

> ⚠️ **影响**

现有部署中存在两个过期索引，它们索引的是任何节点都不具备的属性：

- `session_conversation_id_index`（位于 `Session.conversationId` 上，而仓库实际查询的是 `Session.id`）
- `message_index_index`（位于 `Message.index` 上，而仓库实际按 `Message.idx` 排序）

启动时会创建两个使用正确属性的新索引：

- `session_id_index`（位于 `Session.id` 上）
- `message_idx_index`（位于 `Message.idx` 上）

> 🔧 **迁移**

过期索引无害，但会浪费空间。升级后请手动删除它们：

```cypher
DROP INDEX session_conversation_id_index IF EXISTS;
DROP INDEX message_index_index IF EXISTS;
```

## 升级到 2.0.1 (Upgrading to 2.0.1)

> **本节速览**：
>
> | 条目 | 类型 | 一句话影响 |
> | --- | --- | --- |
> | Redis 记忆模块重命名 | ⚠️ | 构件 ID 与属性前缀改名（含平滑过渡方案） |
> | Mistral 审核类别重构 | ⚠️ | 内容审核类别枚举重构 |
> | Mistral 聊天模型枚举 | ⚠️ | 聊天模型枚举值更新 |
> | `@McpTool` 异常处理 | ⚠️ | 与 `@Tool` 对齐；`toolCallExceptionClass` 构造器参数弃用 |
> | 工具调用次数限制 | 🆕 | 新增工具调用次数上限 |
> | `ToolCallingAdvisor` Usage | ⚠️ | token 用量跨循环累积 |
> | OpenAI strict 默认值 | ⚠️ | Tool Calling 严格模式默认改为 `false` |
> | `OpenAiAudioSpeechModel` 流式 | ⚠️ | 流式发出真实音频块 |
> | `TranscriptionModel` 继承关系 | ⚠️ | 继承 `StreamingTranscriptionModel` |
> | Media Builder `data()` | ⚠️ | 类型化重载取代 `data(Object)` |
> | 工具解析回退 | ⚠️ | 默认禁用，需显式开启 |

### Redis Chat Memory Repository 自动配置模块重命名 (Redis Chat Memory Repository Auto-Configuration Module Renaming)

Redis 聊天记忆（chat memory）自动配置模块已重命名为 `spring-ai-autoconfigure-model-chat-memory-repository-redis`。

> ⚠️ **影响**

Redis 聊天记忆自动配置模块的构件 ID（artifact ID）和配置属性已变更：

- **构件（Artifact）：** `spring-ai-autoconfigure-model-chat-memory-redis` → `spring-ai-autoconfigure-model-chat-memory-repository-redis`
- **配置属性：** `spring.ai.chat.memory.redis.*` → `spring.ai.chat.memory.repository.redis.*`

> 🔧 **迁移**

- 更新你的 Maven/Gradle 依赖，使用新的构件 ID：

<details>
<summary>查看代码</summary>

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

</details>

- 更新你的配置属性，使用新的前缀：

```properties
# Before
spring.ai.chat.memory.redis.*=xxx

# After
spring.ai.chat.memory.repository.redis.*=xxx
```

> 🔄 **平滑过渡**

新模块提供了从弃用模块平滑过渡的途径：

- 弃用的 `spring-ai-autoconfigure-model-chat-memory-redis` 模块仍然存在，并通过传递依赖（transitive dependency）依赖新模块，因此现有依赖无需更改即可继续工作。
- 弃用的 `RedisChatMemoryProperties`（`spring.ai.chat.memory.redis`）将每个属性委托给当前的 `RedisChatMemoryRepositoryProperties`（`spring.ai.chat.memory.repository.redis`），与本页下文 `.options` 弃用所使用的委托机制相同，因此现有属性配置可继续工作。

> **NOTE**：弃用的模块与旧配置前缀都将在未来的版本中被移除。

### Mistral AI 内容审核类别重构 (Mistral AI Moderation Categories Restructured)

Mistral AI 的内容审核（moderation）模型已从 `mistral-moderation-2411`（2026 年 6 月 30 日退役）迁移到 `mistral-moderation-2603`。作为此次迁移的一部分，单一的 `dangerousAndCriminalContent` 类别被拆分为两个不同的类别：`dangerous` 和 `criminal`。同时还新增了一个 `jailbreaking` 类别。

> ⚠️ **影响**

`Categories` 和 `CategoryScores` 上的以下方法已被弃用，并将在未来的版本中移除：

- `Categories.isDangerousAndCriminalContent()`
- `Categories.Builder.dangerousAndCriminalContent(boolean)`
- `CategoryScores.getDangerousAndCriminalContent()`
- `CategoryScores.Builder.dangerousAndCriminalContent(double)`

> 🔧 **迁移**

将弃用的 `dangerousAndCriminalContent` 方法的用法替换为新的 `criminal` 和 `dangerous` 等价方法：

<details>
<summary>查看代码</summary>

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

</details>

你还可以检查新的 `jailbreaking` 类别，该类别没有先前的等价物：

```java
boolean jailbreakAttempt = categories.isJailbreaking();
double jailbreakScore = categoryScores.getJailbreaking();
```

### Mistral AI 聊天模型枚举更新 (Mistral AI Chat Model Enumeration Updated)

`MistralAiApi.ChatModel` 已更新，以跟踪 Mistral AI 的[当前模型阵容](https://docs.mistral.ai/models/overview#legacy-models)。其中若干常量指向了 Mistral AI 此后已退役的模型。

> ⚠️ **影响**

- `ChatModel.MAGISTRAL_MEDIUM`、`ChatModel.MAGISTRAL_SMALL`、`ChatModel.DEVSTRAL` 和 `ChatModel.OPEN_MISTRAL_NEMO` 已被移除。它们所指向的模型（`magistral-medium-latest`、`magistral-small-latest`、`devstral-latest`、`open-mistral-nemo`）均已过退役日期，因此引用这些常量的代码将无法再编译。
- `ChatModel.MISTRAL_SMALL` 现在指向 `mistral-small-2603`（此前为 `mistral-small-latest`）。
- `ChatModel.MISTRAL_MEDIUM` 现在指向 `mistral-medium-3-5`（此前为 `mistral-medium-latest`）。
- `ChatModel.MISTRAL_LARGE` 现在也指向 `mistral-medium-3-5`。Mistral Large 已退役，Mistral AI 推荐以 Mistral Medium 3.5 作为其替代；`MISTRAL_LARGE` 仅保留为别名以向后兼容。

> 🔧 **迁移**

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

> ⚠️ **影响**

那些故意抛出受检异常或 `Error` 来指示问题、并期望异常作为错误消息传达给模型的 `@McpTool` 方法，现在会改为传播该异常。

> 🔧 **迁移**

如果你的 `@McpTool` 方法抛出受检异常或 `Error`，并且你希望模型看到错误消息，请在方法体内抛出之前将其转换为 `RuntimeException`（或其子类型）：

<details>
<summary>查看代码</summary>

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

</details>

如果你希望受检异常成为硬性失败，则无需任何更改——它默认已经会作为 `UndeclaredThrowableException` 冒泡。

#### 已弃用：`toolCallExceptionClass` 构造器参数 (Deprecated: `toolCallExceptionClass` Constructor Parameter)

以下类上的 `toolCallExceptionClass` 参数已被弃用，并将在 2.1.0 中移除。它在运行时会被忽略——异常分派现在是基于类型（type-based），而非基于类（class-based）：

- `SyncMcpToolMethodCallback(ReturnMode, Method, Object, Class<? extends Throwable>)`
- `AsyncMcpToolMethodCallback(ReturnMode, Method, Object, Class<? extends Throwable>)`
- `SyncStatelessMcpToolMethodCallback(ReturnMode, Method, Object, Class<? extends Throwable>)`
- `AsyncStatelessMcpToolMethodCallback(ReturnMode, Method, Object, Class<? extends Throwable>)`
- `AbstractMcpToolProvider.doGetToolCallException()`

> 🔧 **迁移**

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

由于这些默认值相当宽裕，大多数应用不会察觉。如果正当的工作负载超出了它们，可以通过 `ToolCallingManager.builder().maxCallsPerTool(...)` / `.unlimitedCallsPerTool()`（或 `spring.ai.tools.limits.*` 属性）来提高或取消限制。参见 [[065 Tool Calling|工具调用次数限制 (Tool Call Limits)#tool-call-limits]]。

#### 变更：`ToolCallingAdvisor` 的 Usage 现在跨循环累积 (Changed: `ToolCallingAdvisor` Usage Now Accumulated Across the Loop)

`ToolCallingAdvisor` 现在会汇总工具调用循环中每一次内部模型调用的 token 用量（usage），而不再只在最终的 `ChatClientResponse` 上暴露最后一次调用的 `Usage`。在一轮工具调用交互后断言精确 `Usage`/token 数量的代码或测试，将观察到更高的、现在为累积值的数字。无需更改 API。

### OpenAI

#### 变更：Tool Calling 严格模式 (Strict Mode) 现在默认为 `false` (Changed: Tool Calling Strict Mode Now Defaults to `false`)

`OpenAiChatModel` 不再将工具 schema 默认为 `strict(true)`。`JsonSchemaGenerator` 现在从 `required` 中省略可选参数，而不是使用 OpenAI 严格模式所要求的可空类型（nullable-type）模式，因此在旧默认值下，任何带有可选参数的工具都会被 OpenAI 以 400 错误拒绝。

> ⚠️ **影响**

依赖隐式 `strict(true)` 默认值的工具，现在除非显式请求，否则将以非严格（non-strict）方式发送。这只影响 OpenAI 自身的 schema 遵守性检查；工具执行和结果不变。

> 🔧 **迁移**

通过 `OpenAiChatOptions#strict(true)` 重新选择启用（opt back in）。启用后，可选参数会自动扩展为可空类型并回填到 `required` 中，使 schema 仍然满足 OpenAI 的严格模式契约：

```java
OpenAiChatOptions options = OpenAiChatOptions.builder()
    .strict(true)
    .build();
```

#### 变更：`OpenAiAudioSpeechModel` 流式现在发出真实音频块 (Changed: `OpenAiAudioSpeechModel` Streaming Now Emits Real Audio Chunks)

`OpenAiAudioSpeechModel.stream(TextToSpeechPrompt)` 此前会缓冲整个响应并将其作为单个 `Flux` 元素发出。现在它向 OpenAI 请求 `stream_format=audio`，并随到达随发出各个数据块（chunk）。

> ⚠️ **影响**

只消费 `Flux` 第一个元素（例如通过 `blockFirst()`）、并假设它包含完整音频的代码，现在只会得到第一个数据块。

> 🔧 **迁移**

拼接（concatenate）每一个发出的数据块，而不是取第一个元素。完整示例参见 [[057 Text-to-Speech API|桥接流式响应 (Bridging a Streaming Response)#streaming-consume-inputstream]]。

### TranscriptionModel 现在继承 StreamingTranscriptionModel (TranscriptionModel Now Extends StreamingTranscriptionModel)

`TranscriptionModel` 现在继承 `StreamingTranscriptionModel`，使流式转录（streaming transcription）成为每个转录模型的一等能力。

`StreamingTranscriptionModel` 提供了默认的 `stream(AudioTranscriptionPrompt)` 实现，返回 `Flux.error(new UnsupportedOperationException(...))`，因此现有的 `TranscriptionModel` 自定义实现无需更改即可继续编译。

> ⚠️ **影响**

在未重写该方法的自定义实现上调用 `stream()`，将返回一个发出 `UnsupportedOperationException` 的 `Flux`。

> 🔧 **迁移**

如果你的自定义 `TranscriptionModel` 需要支持流式转录，请重写 `stream(AudioTranscriptionPrompt)` 方法。你可以提供原生流式实现，也可以将同步的 `call()` 结果包装为单元素 `Flux`：

<details>
<summary>查看代码</summary>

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

</details>

如果不需要流式，则无需任何操作——默认实现会被自动继承。

### Media Builder：类型化的 `data()` 重载取代 `data(Object)` (Media Builder: Typed `data()` Overloads Replace `data(Object)`)

`Media.Builder.data(Object)` 已被类型化重载取代：`data(byte[])`、`data(String)`、`data(URI)`、`data(URL)` 和 `data(Resource)`。

> ⚠️ **影响**

以静态类型为 `Object` 的参数调用 `.data(...)` 的代码将无法再编译——没有匹配的重载。

> 🔧 **迁移**

在调用 `.data(...)` 之前收窄为具体类型：

<details>
<summary>查看代码</summary>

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

</details>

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

详情参见 [[065 Tool Calling|工具解析 (Tool Resolution)#tool-resolution]]。

## 升级到 2.0.0 (Upgrading to 2.0.0)

本节涵盖从 Spring AI 1.1.x 升级到 2.0.0 时的所有破坏性变更和迁移步骤。

> **本节速览**（按主题，共 68 个条目；⚠️ 破坏性变更 / 🆕 新增 / 🪦 弃用 / 🗑️ 移除）：
>
> | 主题 | 类型 | 一句话影响 |
> | --- | --- | --- |
> | Advisors | ⚠️ | 模块重命名、`ToolSearchToolCallingAdvisor` 新 Starter、记忆优先级默认值变更 |
> | 工具调用 (Tool Calling) | ⚠️ | 移除内部执行循环与多个 API、`FunctionCallback` → `ToolCallback` 重命名 |
> | JDBC 聊天记忆 `sequence_id` | ⚠️ | 表结构新增序列列，需迁移 |
> | 选项的不可变性与默认值 | ⚠️ | Options 严格不可变、默认值移入构造器、属性扁平化、`N()` → `n()` |
> | Ollama | ⚠️ | `think-option` 改名 `think` |
> | Minimax | ⚠️ | 专用支持被 Anthropic 支持取代 |
> | JSON 工具重构 | ⚠️ | 新增 `JsonHelper`；`JsonParser` 弃用；旧 JSON 方法移除 |
> | MCP Elicitation API | ⚠️ | `TypeReference` → `ParameterizedTypeReference` |
> | Google GenAI Embedding | ⚠️ | `ConnectionDetails` 包变更 |
> | ChatClient 工具调用 | ⚠️ | `ToolCallingAdvisor` 自动注册、新增标记接口、`ToolSpec` API 移除 |
> | Cloud Bindings | 🆕 | 云绑定支持 |
> | `BeanOutputConverter` | ⚠️ | JSON Schema 生成行为变更 |
> | Azure Cosmos DB | 🆕 | 新向量库支持 |
> | MCP SDK 必填字段 | ⚠️ | `model`/`maxTokens` 必填；旧 Builder API 弃用 |
> | 可观测性 (Observability) | ⚠️ | 工具调用观测行为变更 |
> | 已移除的模块 | 🗑️ | `spring-ai-hanadb-store` 移除 |
> | 聊天记忆 Advisor | ⚠️ | 会话 ID 必需；`DEFAULT_CONVERSATION_ID` 等多个 API 移除 |
> | `PromptChatMemoryAdvisor` | 🗑️ | 移除 |
> | ChatClient Options | ⚠️ | 必须用 Builder 构建 |
> | OpenAI Java SDK 迁移 | ⚠️ | `azure-openai`/`openai-sdk`/`oci-genai` 三个模块移除 |
> | MCP Java SDK 2.0.0 | ⚠️ | 输入校验默认启用、`Tool.inputSchema` 类型变更、sealed 接口移除 |
> | `Usage` 缓存用量指标 | 🆕 | 统一缓存用量指标 |
> | Anthropic 模块 | ⚠️ | 基于官方 SDK 重写，新增多项聊天选项 |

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

> ⚠️ **影响**

设置 `.internalToolExecutionEnabled(false)` 以选择用户控制工具执行的代码将无法再编译。设置 `.internalToolExecutionEnabled(true)`（显式启用内部循环）的代码也将无法再编译，且其所隐含的行为已不复存在——按模型（per-model）的内部工具执行已从所有 `ChatModel` 实现中移除。

> 🔧 **迁移**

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

> 🔧 **迁移**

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

> 🤔 **原因**

当 `streamToolCallResponses=true` 时，中间的工具调用请求块（chunk）会被流式地发往下游，但配对的 `ToolResponseMessage`（发回给 LLM 的）并不会。任何记录这些块的下游记忆 advisor 都会收到一个没有对应工具响应的工具调用请求，从而产生损坏的对话历史。这一设计缺陷无法在不引入 `ChatClientResponse` 破坏性变更的情况下修复，因此该选项被彻底移除。

> ⚠️ **影响**

- 在任何 advisor builder 上调用 `.streamToolCallResponses(true)` 或 `.streamToolCallResponses(false)` 的代码都将编译失败。
- `application.properties` 或 `application.yml` 中针对已移除属性的任何条目都会被静默忽略。

> 🔧 **迁移**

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

<details>
<summary>查看代码</summary>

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

</details>

包含流式路径的完整示例，参见 [[065 Tool Calling|用户控制的工具执行 — 使用 ChatClient (User-Controlled Tool Execution — With ChatClient)#user-controlled-tool-execution]]。

#### 移除：`ChatModel` 中的内部工具执行循环 (Removed: Internal Tool Execution Loop in `ChatModel`)

在 Spring AI 1.x 中，每个 `ChatModel` 实现都包含自己的内部工具执行循环：携带工具调用 `chatModel.call(prompt)` 时，会执行响应中的任何工具调用并自动再次调用模型，循环直到模型产生非工具调用的响应为止。

在 2.0 中，这个内部循环已从每个 `ChatModel` 实现（OpenAI、Anthropic、Ollama、DeepSeek、Bedrock、MiniMax、Mistral、Google GenAI）中移除。`ChatModel.call(prompt)` 和 `ChatModel.stream(prompt)` 现在返回模型的原始响应——工具调用不会被自动执行。

> ⚠️ **影响**

携带工具直接调用 `ChatModel` 并依赖自动执行的代码，现在会在响应中收到模型的工具调用请求，但它不会被执行。

> 🔧 **迁移**

对于大多数应用，切换到 `ChatClient`。自动注册的 `ToolCallingAdvisor` 会为你运行循环：

```java
ChatClient.create(chatModel)
    .prompt(question)
    .tools(new MyTools())
    .call()
    .content();
```

当你确实需要直接使用 `ChatModel`（自定义编排器、基础设施代码）时，用 `ToolCallingManager` 手动驱动循环。参见 [[068 ChatModel Tool Calling|ChatModel 工具调用：手动驱动循环 (ChatModel Tool Calling: Driving the Loop Manually)#driving-the-loop-manually]]。

#### 移除：`SpringBeanToolCallbackResolver` 与 `toolNames()` (Removed: `SpringBeanToolCallbackResolver` and `toolNames()`)

`SpringBeanToolCallbackResolver` 和 `toolNames()` API——即通过名称从裸的 `Function`/`Supplier`/`Consumer` Bean 解析工具——已被移除。工具现在必须注册为显式的 `ToolCallback` 实例或带 `@Tool` 注解的对象。

> ⚠️ **影响**

声明 `Function` Bean 并通过 `toolNames(...)` 按名称引用它们的代码将无法再编译或解析。

> 🔧 **迁移**

直接声明 `ToolCallback` Bean（对于函数式工具，使用 `FunctionToolCallback.builder()`）：

<details>
<summary>查看代码</summary>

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

</details>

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

<details>
<summary>查看代码</summary>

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

</details>

<details>
<summary>查看代码</summary>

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

</details>

<details>
<summary>查看代码</summary>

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

</details>

对于新代码，优先使用声明式的 `@Tool` 注解——参见 [[065 Tool Calling|定义工具 (Defining Tools)#defining-tools]]。

### JDBC 聊天记忆的 `sequence_id` 列 (JDBC Chat Memory `sequence_id` Column)

`JdbcChatMemoryRepository` 的 schema 新增了一个 `sequence_id BIGINT` 列，用于确定会话内消息的顺序。此前顺序依赖 `timestamp` 列，但 `TIMESTAMP` 的精度在不同数据库之间并不一致——在 MySQL 和 MariaDB 上默认精度为一秒，因此同一秒内保存的消息会以非确定性的顺序返回。专用的整数序列在所有受支持的数据库上都能给出一致的排序。

`timestamp` 列被保留。它现在存储消息创建时间，并在消息元数据中通过 `JdbcChatMemoryRepository.CONVERSATION_TS` 键暴露（一个 `java.time.Instant`），以便应用显示消息的创建时间。时间戳在多次保存之间保持保留：重新保存会话时，每条已有消息的原始创建时间都会保留。

> ⚠️ **影响**

- `SPRING_AI_CHAT_MEMORY` 表新增 `sequence_id` 列（`BIGINT`，Oracle 上为 `NUMBER(19)`，SQLite 上为 `INTEGER`）和 `SPRING_AI_CHAT_MEMORY_CONVERSATION_ID_SEQUENCE_ID_IDX` 索引。`timestamp` 列及其索引不变。
- Spring AI 1.x 创建的现有表需要新列才能工作，因为消息现在按 `sequence_id` 排序。
- 从仓库读取的消息现在会在元数据中携带其创建时间戳。由于元数据不同，检索到的消息不再与代码中构造的其余相同消息相等（`Message.equals`）。按值比较消息、或依赖集合或 Map 中消息身份（identity）的代码，应当考虑这一点。

> 🔧 **迁移**

该变更是增量式的：添加新列并从现有的每会话顺序回填。不会丢失数据，`timestamp` 列也不受影响。对于 PostgreSQL：

<details>
<summary>查看代码</summary>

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

</details>

根据你的数据库调整标识符引用方式和行身份表达式（上述 `ctid`）。`ROW_NUMBER() OVER (PARTITION BY conversation_id ORDER BY <timestamp>)` 模式可以在所有受支持的引擎上复现现有的每会话顺序。或者，由于聊天记忆保存的是近期对话上下文而非永久历史，你可以删除表并使用更新后的 `schema-<platform>.sql` 脚本重新创建。

### 选项的不可变性与默认值 (Options Immutability and Default Values)

#### 选项的严格不可变性 (Strict Immutability for Options)

选项类（如 `ChatOptions`、`EmbeddingOptions` 等）现在是严格不可变的。选项内的集合（如 `toolCallbacks`、`stopSequences`、`customHeaders`）现在以不可修改（unmodifiable）集合存储。此外，现在使用可空集合代替空集合，以更好地表示"值缺失"。

> ⚠️ **影响**

- 由于选项现在是严格不可变的，`ChatOptions#copy()` 和 `*Options#fromOptions(*Options)` 方法已被移除。
- 修改选项 getter 返回的集合将抛出 `UnsupportedOperationException`。

> 🔧 **迁移**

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

> ⚠️ **影响**

- `ChatModel#getDefaultOptions()` 已弃用，建议改用 `ChatModel#getOptions()`。
- 默认值不再在 `*Properties` 类中重复。

> 🔧 **迁移**

获取模型的默认选项时，使用 `getOptions()` 而不是 `getDefaultOptions()`：

```java
// Before
ChatOptions options = chatModel.getDefaultOptions();

// After
ChatOptions options = chatModel.getOptions();
```

#### 配置属性扁平化 (Configuration Properties Flattening)

在上述聊天配置变更的基础上，所有其他模型（Embedding、Image、Audio、Moderation、OCR 等）的配置属性不再使用 `.options` 前缀。例如，原来的 `spring.ai.openai.embedding.options.model` 现在是 `spring.ai.openai.embedding.model`。为 `.options` 变体提供了弃用的配置属性，以确保更平滑的迁移体验。

> ⚠️ **影响**

- `*Properties` 类中的 `getOptions()` 方法已弃用。
- `*Properties` 内嵌的 `Options` 类已弃用。
- `toOptions()` 方法已从内嵌 `Options` 类移至根 `*Properties` 类。

> 🔧 **迁移**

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

> ⚠️ **影响**

- 在这些 builder 上调用 `.N(value)` 的任何 Java 代码都将编译失败。

> 🔧 **迁移**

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

> ⚠️ **影响**

调用 `JsonParser` 方法的代码在编译时会看到弃用警告。

> 🔧 **迁移**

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

> ⚠️ **影响**

引用已移除字段或方法的代码将编译失败。

> 🔧 **迁移**

<details>
<summary>查看代码</summary>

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

</details>

#### 移除：`McpJsonParser` (Removed: `McpJsonParser`)

`McpJsonParser`（位于 `org.springframework.ai.mcp.annotation.method.tool.utils`）已被删除。
其功能现在由 `JsonHelper` 覆盖。

> 🔧 **迁移**

| 之前 | 之后 |
| --- | --- |
| `McpJsonParser.toMap(object)` | `jsonHelper.convertToMap(object)` |
| `McpJsonParser.fromMap(map, MyType.class)` | `jsonHelper.convertFromMap(map, MyType.class)` |
| `McpJsonParser.fromMap(map, typeReference)` | `jsonHelper.convertFromMap(map, parameterizedTypeReference)` |

### MCP Elicitation API：`TypeReference` 被 `ParameterizedTypeReference` 取代 (MCP Elicitation API: `TypeReference` Replaced by `ParameterizedTypeReference`)

`McpAsyncRequestContext` 和 `McpSyncRequestContext` 中此前接受 `tools.jackson.core.type.TypeReference<T>` 的 `elicit(...)` 重载，现在接受 `org.springframework.core.ParameterizedTypeReference<T>`。

> ⚠️ **影响**

以 Jackson `TypeReference` 调用这些方法的任何代码都将编译失败。

受影响的方法签名：

- `McpAsyncRequestContext.elicit(TypeReference<T>)`
- `McpAsyncRequestContext.elicit(Consumer<ElicitationSpec>, TypeReference<T>)`
- `McpSyncRequestContext.elicit(TypeReference<T>)`
- `McpSyncRequestContext.elicit(Consumer<ElicitationSpec>, TypeReference<T>)`

> 🔧 **迁移**

将 Jackson `TypeReference` 匿名类替换为 Spring `ParameterizedTypeReference` 匿名类：

<details>
<summary>查看代码</summary>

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

</details>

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

> ⚠️ **影响**

任何直接导入 `GoogleGenAiEmbeddingConnectionDetails` 的代码都将编译失败。

> 🔧 **迁移**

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

> ⚠️ **影响**

已经显式添加 `ToolCallingAdvisor` 的现有代码，将使该 advisor 在链中出现两次——一次来自显式添加，一次来自自动注册。

> 🔧 **迁移**

从链中移除显式的 `ToolCallingAdvisor`，让自动注册来处理。如需自定义配置，要么在构建 `ChatClient` 时提供预配置的 `ToolCallingAdvisor.Builder`（参见 [[004 Chat Client API|自定义默认 ToolCallingAdvisor (Customizing the Default ToolCallingAdvisor)#_customizing_the_default_toolcallingadvisor]]），要么禁用自动注册并手动注册该 advisor：

<details>
<summary>查看代码</summary>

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

</details>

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

> 🔧 **迁移**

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

> ⚠️ **影响**

捕获来自 `MethodToolCallbackProvider`（直接或通过 `ToolCallbacks.from()`）的 `IllegalStateException` 的代码必须更新。

<details>
<summary>查看代码</summary>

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

</details>

#### 移除：Spring Bean 工具解析（`SpringBeanToolCallbackResolver`） (Removed: Spring Bean Tool Resolution (`SpringBeanToolCallbackResolver`))

`SpringBeanToolCallbackResolver` 以及"声明裸的 `Function` / `Supplier` / `Consumer` Bean 并通过 `toolNames()` 按名称引用"的模式已被移除。`toolNames()` 方法已从所有聊天选项类和 `ChatClient` 中移除。

> 🔧 **迁移**

直接声明 `ToolCallback` Bean，而不是裸函数式 Bean：

<details>
<summary>查看代码</summary>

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

</details>

然后用 `tools()` 直接注册该 Bean：

```java
chatClient.prompt("What's the weather like in Copenhagen?")
    .tools(currentWeather)
    .call().content();
```

或者使用带 `@Tool` 注解的方法采用声明式方法（参见 [[065 Tool Calling|Tools API]]）。

### Cloud Bindings

提供 [spring-cloud-bindings](https://github.com/spring-cloud/spring-cloud-bindings) 集成的 `spring-ai-spring-cloud-bindings` 模块已被移除。

### BeanOutputConverter 的 JSON Schema 生成 (BeanOutputConverter JSON Schema Generation)

`BeanOutputConverter` 现在将 JSON Schema 生成委托给 `JsonSchemaGenerator`，使结构化输出转换与工具调用所使用的 JSON Schema 行为保持一致。

> ⚠️ **影响**

- 在主构造器中为可选的 Kotlin 属性（可空或声明了默认值）不再包含在 JSON Schema 的 `required` 数组中。
- 带 `@JsonProperty(required = false)` 注解的属性（包括未指定 `required` 的 `@JsonProperty` 声明）不再被视为必需。
- 生成的 schema 现在为基本类型包含 OpenAPI 风格的 `format` 提示（例如 `int` 对应 `int32`、`long` 对应 `int64`、`LocalDateTime` 对应 `date-time`），与工具调用使用的 format 约定一致。
- `BeanOutputConverter.postProcessSchema(JsonNode)` 扩展点已被移除。重写该方法自定义子类的代码将编译失败。

> 🔧 **迁移**

要自定义 JSON Schema 生成，请改为重写 `BeanOutputConverter.generateSchema()`。子类可以通过委托 `super.generateSchema()` 对默认 schema 做后处理。

<details>
<summary>查看代码</summary>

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

</details>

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

> ⚠️ **影响**

引用该常量的代码将编译失败。

> 🔧 **迁移**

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

> ⚠️ **影响**

在任何这些 builder 上调用 `.conversationId()` 的代码将编译失败。

> 🔧 **迁移**

移除 `.conversationId()` builder 调用，始终在调用时通过 advisor 上下文使用 `ChatMemory.CONVERSATION_ID` 提供会话 ID：

<details>
<summary>查看代码</summary>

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

</details>

#### 变更：`BaseChatMemoryAdvisor.getConversationId()` 签名 (Changed: `BaseChatMemoryAdvisor.getConversationId()` Signature)

默认方法 `BaseChatMemoryAdvisor.getConversationId(Map, String)` 已被 `getConversationId(Map)` 取代。

> ⚠️ **影响**

重写或调用双参数形式的自定义 advisor 实现将编译失败。

> 🔧 **迁移**

将重写和调用点更新为单参数形式。调用该方法前，确保上下文中始终包含 `ChatMemory.CONVERSATION_ID`。

```java
// Before
String conversationId = getConversationId(context, this.defaultConversationId);

// After
String conversationId = getConversationId(context); // throws if CONVERSATION_ID is absent
```

### 移除：`PromptChatMemoryAdvisor` (Removed: `PromptChatMemoryAdvisor`)

`PromptChatMemoryAdvisor` 已被移除。请使用 `MessageChatMemoryAdvisor` 作为替代。

> ⚠️ **影响**

导入或引用 `PromptChatMemoryAdvisor` 的代码将编译失败。

> 🔧 **迁移**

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

<details>
<summary>查看代码</summary>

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

</details>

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

> ⚠️ **影响**

此前接受松散类型或缺失工具参数的现有 MCP 服务器，现在可能向发送不合规参数的客户端返回校验错误。

> 🔧 **迁移**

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

> ⚠️ **影响**

将 `tool.inputSchema()` 作为 `JsonSchema` 对象使用的代码将编译失败。

> 🔧 **迁移**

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

> ⚠️ **影响**

直接在这些 builder 类型上调用 `.customizeRequest()` 的任何代码将编译失败。

> 🔧 **迁移**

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

> ⚠️ **影响**

依赖 sealed 层级保证完备性、对这些类型做穷举 `switch` 表达式的代码，没有 `default` 分支时将无法再编译。

> 🔧 **迁移**

对这些类型的任何穷举 `switch` 添加 `default` 分支：

<details>
<summary>查看代码</summary>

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

</details>

> **NOTE**：此变更不太可能影响通过注解或 Spring AI 更高层抽象与 MCP 交互的大多数 Spring AI 用户。

### `Usage` 上的统一缓存用量指标 (Unified Cache Usage Metrics on `Usage`)

`org.springframework.ai.chat.metadata.Usage` 接口新增两个默认方法 `getCacheReadInputTokens()` 和 `getCacheWriteInputTokens()`。当供应商未上报值时，两者都返回 `null`。

Anthropic、Bedrock Converse、OpenAI 和 Google GenAI 会填充它们：Anthropic 和 Bedrock 双向都填，OpenAI 和 Google 仅填充缓存读取。

此前将类型转换为原生类型、或读取供应商特定元数据键来获取这些数值的代码，可以改用接口方法。示例参见 [[008 Chat Response Metadata|提示词缓存用量指标 (Prompt Cache Usage Metrics)#_prompt_cache_usage_metrics]]。

### Anthropic 模块 (Anthropic Module)

`spring-ai-anthropic` 现在构建在 `com.anthropic:anthropic-java` 之上，替代了此前手写的 `RestClient` / `WebClient` 实现。

对大多数应用而言，该变更是透明的。Maven 构件、`spring.ai.anthropic.*` 配置以及 `AnthropicChatModel` / `AnthropicChatOptions` / `ChatClient` API 都得以保留，通过 `ChatClient` 或 `ChatModel.call(Prompt)` 编写的代码无需更新。

从 `org.springframework.ai.anthropic.api` 导入、使用 `AnthropicApi` 参数构造 `AnthropicChatModel`、或依赖旧的 `maxTokens` 默认值的代码需要注意。

> ⚠️ **影响**

- `org.springframework.ai.anthropic.api.AnthropicApi` 及其所有嵌套 record 类型（`ChatCompletionRequest`、`ContentBlock`、`Tool`、`ToolChoice*`、流式事件 record）已消失。引用它们的代码无法编译。
- 公开的 `AnthropicChatModel(AnthropicApi, AnthropicChatOptions, ...)` 构造器已消失。请使用 `AnthropicChatModel.builder()`。
- `AnthropicChatOptions#maxTokens` 默认值从 `500` 变为 `4096`。触及旧上限的响应现在会运行得更久，token 用量相应更高。
- `AnthropicCacheOptions`、`AnthropicCacheStrategy`、`AnthropicCacheTtl`、`CacheBreakpointTracker` 和 `CacheEligibilityResolver` 已从 `api`（及 `api.utils`）移出，进入根 `org.springframework.ai.anthropic` 包。
- `AnthropicCacheType`、`StreamHelper` 和 `metadata.AnthropicRateLimit` 已被移除；直接使用等价 SDK 类型（`CacheControlEphemeral`、`AsyncStreamResponse<RawMessageStreamEvent>`、`RateLimitException`）。
- `CitationDocument` 已重命名为 `AnthropicCitationDocument`。
- `com.anthropic:anthropic-java` 会传递地把 `com.squareup.okhttp3:okhttp` 带入 classpath。

> 🔧 **迁移**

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

[[115 Anthropic Migration|将 Anthropic 模块迁移到官方 Java SDK]] 涵盖了其余内容：直接 SDK 访问、流式行为、提示词缓存、引用（citations）以及被移除的类型。

#### 新的聊天选项 (New Chat Options)

`spring-ai-anthropic` 还新增四个聊天选项。每个选项的完整参考在 [[018 Anthropic|Anthropic Chat]] 中；要点如下：

| 选项 | 新增内容 |
| --- | --- |
| Thinking 展示 | `thinkingEnabled` / `thinkingAdaptive` builder 上的 `Display.SUMMARIZED` 和 `Display.OMITTED`，使 Claude 可以使用思考预算而无需展示完整推理。 |
| 服务层级 | Anthropic 优先容量层级的 `AnthropicServiceTier.AUTO` / `STANDARD_ONLY`。属性 `spring.ai.anthropic.chat.service-tier`。 |
| 内置网络搜索 | `AnthropicWebSearchTool` 让 Claude 在请求期间搜索网络。属性位于 `spring.ai.anthropic.chat.web-search-tool.*`。 |
| 推理地域 | `inferenceGeo("us")` 或 `inferenceGeo("eu")` 用于数据驻留路由。属性 `spring.ai.anthropic.chat.inference-geo`。 |

> **NOTE**：如果你是从 `1.1.x`（或 `1.0.x`）升级而来，完整的 `RestClient` → SDK 迁移指南参见 [将 Anthropic 模块迁移到官方 Java SDK](https://docs.spring.io/spring-ai/reference/api/chat/anthropic-migration.html)。
