---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/openai-responses-chat.html
status: 已完成
---

# OpenAI Responses API

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/openai-responses-chat.html（Spring AI 2.1.0 Reference）

Spring AI 通过 `OpenAiResponsesChatModel` 支持 OpenAI 的 Responses API（`/v1/responses`）——与 [[030 OpenAI|OpenAI Chat]] 中的 Chat Completions 并列的第二个 OpenAI `ChatModel`。

Responses API 是 OpenAI 新能力落地的端点。选择它的两个理由：

- **推理与工具调用兼得**：从 GPT-5.4 起，Chat Completions 不支持在 `none` 以外的推理强度（reasoning effort）下使用工具调用，而 Responses 支持。如果你在当前旗舰模型上构建智能体，这是正确性缺口而非功能缺失。
- **推理摘要与服务端执行的工具**：Web 搜索、文件搜索、代码解释器、远程 MCP 和图像生成都在 OpenAI 自己的请求内运行，推理摘要被返回而不是隐藏。

> 重要：`OpenAiResponsesChatModel` 是**无状态**的。每次调用都发送整个 `Prompt`；从不要求 OpenAI 记住你的对话。“Responses API”在这里不等于“OpenAI 替你保存会话线程”——见下文“无状态性”。

> 重要：目前还没有聊天记忆存储库持久化消息部件，因此只有 `InMemoryChatMemoryRepository` 能完整保留对话（含推理）。记忆实现预计在 2.1.0-M2 提供。连续性丢失时对话仍可工作、答案仍正确；模型每轮从头推理。在单个工具循环内连续性总是保持的，因为聊天记忆位于循环之外。

## 前提条件 (Prerequisites)

与 [[030 OpenAI|OpenAI Chat]] 相同：通过 `spring.ai.openai.api-key` 设置 API 密钥，classpath 上有 `spring-ai-starter-model-openai` starter。

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

## 选择端点 (Selecting the endpoint)

OpenAI 是 Spring AI 的默认聊天提供商，`ChatClient` 自动配置要求恰好一个 `ChatModel` Bean，因此两个 OpenAI 端点互斥，不会同时配置。一个属性决定你得到哪个：

```properties
# chat-completions (default) | responses
spring.ai.openai.chat.api=responses
```

设为 `responses` 时，自动配置创建单个 `OpenAiResponsesChatModel` Bean，不创建 `OpenAiChatModel` Bean。连接设置仍在 `spring.ai.openai` 下。

如果你确实两者都要——比如 Chat Completions 做廉价分类、Responses 做智能体——保持属性为默认值，自行声明第二个模型：

```java
@Bean
OpenAiResponsesChatModel agentChatModel() {
	return OpenAiResponsesChatModel.builder()
		.options(OpenAiResponsesChatOptions.builder()
			.model("gpt-5-mini")
			.reasoningEffort("medium")
			.build())
		.build();
}
```

注意：第二个 `ChatModel` Bean 会让 `ChatClient` 自动配置产生歧义，请把其中一个标为 `@Primary`，或显式构建你的 `ChatClient` 实例。

## 聊天属性 (Chat properties)

前缀 `spring.ai.openai.responses` 配置该模型。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.responses.model` | 使用的模型。 | `gpt-5-mini` |
| `spring.ai.openai.responses.max-output-tokens` | 生成 token 上限（含推理 token）。 | - |
| `spring.ai.openai.responses.temperature` | 采样温度。 | - |
| `spring.ai.openai.responses.top-p` | 核采样（nucleus sampling）。 | - |
| `spring.ai.openai.responses.reasoning-effort` | `none`、`minimal`、`low`、`medium` 或 `high`。 | - |
| `spring.ai.openai.responses.reasoning-summary` | `auto`、`concise` 或 `detailed`。 | - |
| `spring.ai.openai.responses.verbosity` | `low`、`medium` 或 `high`。 | - |
| `spring.ai.openai.responses.strict` | 工具 schema 是否按 strict 发送。 | `false` |
| `spring.ai.openai.responses.parallel-tool-calls` | 模型是否可一次请求多个工具。 | - |
| `spring.ai.openai.responses.max-tool-calls` | 单个响应的工具调用上限。 | - |
| `spring.ai.openai.responses.tool-choice` | `auto`、`none`、`required`，或指名函数/托管工具类型的 JSON 对象。 | - |
| `spring.ai.openai.responses.include` | 额外响应字段，如 `web_search_call.results`。 | - |
| `spring.ai.openai.responses.truncation` | `auto` 在上下文溢出时丢弃条目，`disabled` 则失败。 | - |
| `spring.ai.openai.responses.service-tier` | 处理层级。 | - |
| `spring.ai.openai.responses.prompt-cache-key` | 提示词缓存的缓存键。 | - |
| `spring.ai.openai.responses.safety-identifier` | 稳定、不可识别的终端用户 id。 | - |
| `spring.ai.openai.responses.metadata` | 附加到响应的任意键值对。 | - |
| `spring.ai.openai.responses.extra-body` | 额外请求体属性。 | - |
| `spring.ai.openai.responses.hosted-tools.web-search.enabled` | 启用服务端 Web 搜索。 | `false` |
| `spring.ai.openai.responses.hosted-tools.web-search.search-context-size` | `low`、`medium` 或 `high`。 | - |
| `spring.ai.openai.responses.hosted-tools.web-search.allowed-domains` | 把结果限制在这些域名。 | - |
| `spring.ai.openai.responses.hosted-tools.file-search.vector-store-ids` | 要搜索的向量库；设置即启用该工具。 | - |
| `spring.ai.openai.responses.hosted-tools.file-search.max-num-results` | 最大结果数。 | - |
| `spring.ai.openai.responses.hosted-tools.code-interpreter.enabled` | 启用服务端 Python 执行。 | `false` |
| `spring.ai.openai.responses.hosted-tools.image-generation.enabled` | 启用服务端图像生成。 | `false` |

连接属性（`api-key`、`base-url`、`timeout`、`max-retries`、`proxy`、`custom-headers`、Microsoft Foundry 和 GitHub Models 标志）与其他 OpenAI 模型共享 `spring.ai.openai` 下的配置，也可以在 `spring.ai.openai.responses` 下按模型覆盖。

所有这些也可以通过 `OpenAiResponsesChatOptions` 按请求设置：

```java
ChatResponse response = chatModel.call(new Prompt("Plan a two-day trip to Rome.",
		OpenAiResponsesChatOptions.builder()
			.model("gpt-5-mini")
			.reasoningEffort("medium")
			.reasoningSummary("auto")
			.maxOutputTokens(1024)
			.build()));
```

## 无状态性 (Statelessness)

Spring AI 目前只实现 Responses API 的无状态模式。因此每次请求都发送 `store: false`，且不可配置。两个原因，都是正确性问题而非偏好：

- 没有东西需要 OpenAI 保留。对话活在 `Prompt` 里，既不支持 `previous_response_id` 也不支持服务端会话，存储的响应只是一个没人读的副本。
- 这是推理回放（reasoning replay）得以成立的前提。`store: true` 时 OpenAI 把推理留在服务端供 `previous_response_id` 寻址，不返回任何可回传的推理，于是 `include: ["reasoning.encrypted_content"]` 一无所获，连续性被静默丢失。

因此响应不由 OpenAI 代 Spring AI 保留；你组织的数据保留设置对请求本身仍然适用。

## 助手轮次的无损回放 (Lossless replay of assistant turns)

推理模型把它的思维链作为**不透明的加密块**返回，你无法阅读。要让模型的思路跨越一次工具调用或后续轮次保持连贯，下一个请求必须把这个块原样交还。丢弃它不会报错——只是答案更差、token 更多、重复劳动。

因此一个完整的助手轮次不是一条消息，而是一份带类型的条目记录（transcript）：一个 reasoning 条目，然后是它产生的函数调用，然后是一条文本消息。这份记录就是助手消息有序的 `List<MessagePart>`，每个条目一个部件，于是交错顺序得以保留，加密块随它所属的推理一起旅行：

| 输出条目 | 消息部件 |
| --- | --- |
| `reasoning` | `ReasoningPart`，其 `payload()` 是 `OpaquePayload("openai.responses", "encrypted_content", <blob>)` |
| `message` | `TextPart` |
| `function_call` | `ToolCallPart`，其 `ToolCall.id()` 是 `call_id` |
| 有结果的 `image_generation_call` | `MediaPart`，也可通过 `getMedia()` 看到 |
| 其他任何条目，包括 SDK 尚未建模的条目类型 | `UnknownPart`，原样持有该条目 |

下一个请求中，每个部件按部件顺序还原为它来源的条目。条目 id、条目状态和助手消息 `phase` 放在部件的 `attributes()` 里随行，因为没有它们条目无法重建。

有两样东西被有意不回放：上一个助手轮次的引用 `annotations`（在生成元数据上仍可读，但对模型无用），以及生成的媒体（API 没有对应的输入条目）。

推理部件只在其负载来自本提供商时才回放，`ReasoningPart.replayableTo("openai.responses")` 报告这一点。Responses API 拒绝没有它自己加密内容的推理，因此由 Anthropic 或 Bedrock 产生的推理部件、或负载在途中丢失的部件，会以 `DEBUG` 日志跳过而不是发过去被拒。轮次照常走完；模型只是从头推理。

## 工具调用 (Tool calling)

应用侧工具与 `OpenAiChatModel` 完全一样，通过 `ToolCallingAdvisor` 工作。模型自己不运行工具循环。

```java
String answer = ChatClient.create(chatModel)
	.prompt()
	.advisors(ToolCallingAdvisor.builder().build())
	.tools(new WeatherTools())
	.user("What is the weather in Paris?")
	.call()
	.content();
```

两个行为是该端点特有的：

- **工具 schema 按非 strict 发送**，除非你设置 `strict`。省略该标志时 Responses API 会尝试 strict 模式，而 Spring AI 生成的 schema 常常不满足它，因此显式发送能让工具在两个 OpenAI 模型上行为一致。
- **服务端执行的工具绝不表现为工具调用**：它们在生成元数据的 `openai.responses.hosted_tool_calls` 键下报告，因此 `ToolCallingAdvisor` 绝不会去找名为 `web_search` 的本地回调。

## 服务端执行的工具 (Server-executed tools)

这些在 OpenAI 的请求内运行；你的应用没有任何东西要执行。

```java
var options = OpenAiResponsesChatOptions.builder()
	.model("gpt-5-mini")
	.hostedTools(
			new HostedTool.WebSearch("high", List.of("spring.io")),
			HostedTool.FileSearch.of("vs_abc123"),
			HostedTool.CodeInterpreter.of(),
			HostedTool.Mcp.of("my-server", "https://mcp.example.com"),
			HostedTool.ImageGeneration.of())
	.build();
```

`HostedTool.Raw` 是为 OpenAI 先于 Spring AI 提供类型定义而发布的工具准备的逃生舱：

```java
new HostedTool.Raw(Map.of("type", "local_shell"))
```

Web 和文件搜索的引用（citations）落在生成元数据的 `annotations` 键下。生成的图片以 `Media` 到达助手消息，标注条目报告的 `output_format`。

MCP 审批往返尚未实现，因此 `HostedTool.Mcp` 在构造时拒绝 `requireApproval = "always"`：`mcp_approval_request` 会让轮次在工具运行前结束。请使用 `never`。

## 推理 (Reasoning)

```java
var options = OpenAiResponsesChatOptions.builder()
	.model("gpt-5-mini")
	.reasoningEffort("medium")
	.reasoningSummary("auto")
	.build();

ChatResponse response = chatModel.call(new Prompt("...", options));
String summary = response.getResult().getMetadata().get(OpenAiResponsesMetadata.REASONING_CONTENT);
```

OpenAI 从不返回原始推理文本——只有摘要和加密块。推理 token 计数可通过原生用量对象获取：`response.getMetadata().getUsage().getNativeUsage()`。

Spring AI 总是在请求中添加 `include: ["reasoning.encrypted_content"]`。这是该模型仅有的两个框架级默认值之一，且是出于正确性：没有返回的加密块，回放推理轮次是不可能的，而不只是降级。另一个是上文所述的非 strict 工具 schema。

## 结构化输出 (Structured output)

`ChatClient.entity()` 照常工作。底层把 `response_format` 变为 `text.format`。

```java
ActorFilms films = ChatClient.create(chatModel)
	.prompt("Generate the filmography for a random actor.")
	.call()
	.entity(ActorFilms.class);
```

## 多模态输入 (Multimodal input)

支持图片（URL 或字节）和 PDF。

```java
var media = Media.builder()
	.mimeType(MimeTypeUtils.IMAGE_PNG)
	.data(new ClassPathResource("/chart.png"))
	.build();

String description = ChatClient.create(chatModel)
	.prompt()
	.user(user -> user.text("Explain this chart.").media(media))
	.call()
	.content();
```

该端点不支持音频输入输出，并以明确的报错拒绝；音频请使用 `OpenAiChatModel`。

## 类型化访问轮次记录 (Typed access to the turn transcript)

想要记录而非扁平化消息时，读取部件：

```java
ChatResponse response = chatModel.call(new Prompt("..."));
AssistantMessage message = response.getResult().getOutput();

for (MessagePart part : message.getParts()) {
	if (part instanceof ReasoningPart reasoning) {
		System.out.println("thought: " + reasoning.summary());
	}
	else if (part instanceof ToolCallPart toolCall) {
		System.out.println("calls: " + toolCall.toolCall().name());
	}
	else if (part instanceof UnknownPart hostedTool) {
		System.out.println("ran server-side: " + hostedTool.kind());
	}
}
```

`getReasoning()`、`getToolCalls()`、`getMedia()` 和 `getText()` 是同一列表之上的视图，因此熟悉的访问器继续可用。没有 OpenAI 专有的 `AssistantMessage` 子类：部件是提供商中立的，这正是流式聚合或聊天记忆往返之后回放仍能工作的原因。

## 元数据参考 (Metadata reference)

助手消息不携带元数据。一轮在其部件之外报告的一切描述的是一个响应而非消息，因此它们住在生成元数据和响应元数据上；消息元数据被某些聊天记忆存储库持久化、被另一些丢弃，这让它成为任何重要之物的错误去处。这与 `OpenAiChatModel` 不同——后者把 `id`、`role`、`finishReason`、`refusal`、`annotations` 和 `reasoningContent` 发布在消息上。下面的键在适用处沿用那些名称，因此替换 Bean 只改变你从哪里读取它们。

生成元数据，用 `response.getResult().getMetadata()` 读取：

| 键 | 含义 |
| --- | --- |
| `getFinishReason()` | `STOP`、`TOOL_CALLS`、`LENGTH` 或 `CONTENT_FILTER`，通过类型化访问器而非键 |
| `openai.responses.status` | `completed`、`incomplete`、`failed` 等 |
| `openai.responses.incomplete_reason` | `max_output_tokens` 或 `content_filter` |
| `openai.responses.hosted_tool_calls` | 服务端执行的工具调用，`{type, id, status}` 条目 |
| `refusal` | 模型的拒答文本，或空字符串 |
| `annotations` | 附加到生成文本的引用 |
| `reasoningContent` | 推理摘要，每个 reasoning 条目一行 |

`reasoningContent` 是扁平化视图，发布在 `OpenAiChatModel` 与 DeepSeek 使用的同名键下。权威形态是 `ReasoningPart`：它把每个推理条目单独保留、放在它所解释的工具调用之间，并携带回放所需的加密内容。

`openai.responses.hosted_tool_calls` 总结单个请求内的活动，下一轮没有需要回放的东西；每个条目的权威副本是它映射到的 `UnknownPart`，原样持有该条目。

`annotations` 键与 `OpenAiChatModel` 只是同名。本模型发布 `List<Map<String, Object>>`；`OpenAiChatModel` 发布 OpenAI SDK 自己的注解对象。转换条目类型的代码在互换 Bean 时需要调整。

响应元数据，用 `response.getMetadata()` 读取：

| 键 | 含义 |
| --- | --- |
| `getId()` | 响应的 `resp_...` id，通过类型化访问器 |
| `openai.responses.created_at` | 响应创建时间（epoch 秒） |
| `openai.responses.status` | `completed`、`incomplete`、`failed` 等 |
| `openai.responses.incomplete_reason` | `max_output_tokens` 或 `content_filter` |

注意：流式聚合期间 `response.getMetadata()` 由固定字段集重建，因此 `openai.responses.*` 键出现在每个流式分片上、但不在聚合后的响应上。`getId()`、`getModel()` 和 `getUsage()` 可在聚合后存活。

Finish reason：`STOP`、`TOOL_CALLS`、`LENGTH`（因 `max_output_tokens` 而不完整）和 `CONTENT_FILTER`。`failed` 响应抛出 `OpenAiResponsesException`，而不是返回空答案。

## 限制 (Limitations)

| 领域 | 行为 |
| --- | --- |
| `n`、停止序列、频率与存在惩罚、`seed`、`logit_bias`、`topK` | 无 Responses 等价物。每个选项警告一次并忽略。 |
| 音频输入输出 | 端点不支持，以明确报错拒绝。 |
| 服务端会话状态 | 未实现；见“无状态性”。 |
| `store` | 总是发送 `false` 且不可配置，因为存储的响应不返回可回放的推理。见“无状态性”。 |
| 后台执行、上下文压缩、MCP 审批、WebSocket 模式 | 未实现。 |
| 与基于 store 的聊天记忆之间的推理连续性 | 丢失，因为尚无存储库持久化消息部件。`InMemoryChatMemoryRepository` 和工具循环内可保留。见“无损回放”。 |
| OpenAI 兼容后端（vLLM、Ollama、LiteLLM、网关） | 常实现 `/v1/chat/completions` 而非 `/v1/responses`。Chat Completions 因此仍是默认值。 |
| GitHub Models | GitHub Models 不支持 Responses API。 |

## 从 Chat Completions 迁移 (Migrating from Chat Completions)

1. 设置 `spring.ai.openai.chat.api=responses`。
2. 把选项属性从 `spring.ai.openai.chat.*` 移到 `spring.ai.openai.responses.*`。多数名称沿用；`max-tokens` 变为 `max-output-tokens`，`response-format`/`verbosity` 从你的角度不变。
3. 删掉任何 `n`、停止序列、惩罚、`seed`、`logit_bias` 设置——在这里被忽略。
4. 把对 `id`、`role`、`finishReason`、`refusal`、`annotations`、`reasoningContent` 的读取从助手消息元数据移到 `response.getResult().getMetadata()`。本模型在消息上不发布任何东西；见“元数据参考”。
5. 如果你依赖跨轮次的推理连续性，对照“无损回放”中的表格检查你的聊天记忆存储库。目前只有 `InMemoryChatMemoryRepository` 能保留它。
6. 删掉任何 `store` 设置。该端点总是发送 `store=false`；如果你曾依赖 OpenAI 保留 Chat Completions 输出，这里不再如此。
7. 把请求期的 `OpenAiChatOptions` 换成 `OpenAiResponsesChatOptions`。`OpenAiChatOptions` builder 会像其他提供商的选项一样合并进本模型：`model`、`temperature`、`top-p`、`max-tokens` 和工具能延续，但 `reasoningEffort`、`responseFormat`、`toolChoice` 等 OpenAI 专有设置不会。
8. `ChatClient` 代码、advisor、`.tools()` 和 `.entity()` 无需改动。

## 相关笔记

- [[030 OpenAI]]
- [[015 Chat Models]]
- [[115 Anthropic Migration]]
- [[114 Upgrade Notes]]
