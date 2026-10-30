---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/usage-handling.html
status: 已完成
---

# 聊天响应元数据 (Chat Response Metadata)

> 原文：https://docs.spring.io/spring-ai/reference/api/usage-handling.html（Spring AI 2.0.2 Reference）

使用 AI（例如 OpenAI 的 ChatGPT）会消耗资源，并产生由 AI 提供商根据通过 API 对 AI 发起的用量和请求而返回的指标。消耗通常表现为在特定时间段（例如每月）内发起的请求数或使用的 token 数，AI 提供商据此衡量消耗并重置限额。你注册时所选的 AI 提供商套餐会直接决定你的速率限制（Rate Limit）。例如，点击相应链接即可查阅 OpenAI 的[速率限制](https://platform.openai.com/docs/guides/rate-limits?context=tier-free)与[定价方案](https://openai.com/pricing#language-models)的详细信息。

为帮助深入洞察你的 AI（模型）消耗与总体使用情况，Spring AI 提供了一个 API，用于内省（introspect）AI 提供商在其 API 中返回的元数据（Metadata）。

Spring AI 定义了 3 种主要类型来检查这些指标：`ChatResponseMetadata`、`RateLimit` 和 `Usage`。所有这些类型都可以通过 AI 请求发出并返回的 `ChatResponse` 以编程方式访问。

## ChatResponseMetadata

当通过 AI 提供商的 API 发起 AI 请求并返回 AI 响应时，Spring AI 会自动创建一个 `ChatResponseMetadata` 实例。你可以使用以下方式从 `ChatResponse` 中访问 AI 提供商的元数据：

从 `ChatResponse` 中访问 `ChatResponseMetadata`

```java
ChatResponse response = chatModel.call(prompt);

ChatResponseMetadata metadata = response.getMetadata();

String id = metadata.getId();
String model = metadata.getModel();
RateLimit rateLimit = metadata.getRateLimit();
Usage usage = metadata.getUsage();
PromptMetadata promptMetadata = metadata.getPromptMetadata();
```

你可以设想：以自动化、智能化且实时的方式，对使用 AI 的 Spring 应用实施速率限制，或者限制影响 token 用量的 `Prompt` 大小。最基本的做法是简单地收集这些指标，以监控和报告你的消耗情况。

## 速率限制 (Rate Limit)

`RateLimit` 接口提供访问 AI 提供商在实际发起 AI 请求时返回的 API 使用情况信息的途径。

`RateLimit` 接口

```java
interface RateLimit {

	Long getRequestsLimit();

	Long getRequestsRemaining();

	Duration getRequestsReset();

	Long getTokensLimit();

	Long getTokensRemaining();

	Duration getTokensReset();

}
```

`requestsLimit` 和 `requestsRemaining` 可以告诉你：基于注册时所选的 AI 提供商套餐，你在给定时间段内总共可以发起多少 AI 请求，以及你的剩余额度。`requestsReset` 返回一个 `Duration`，表示在时间段到期、并依据所选套餐重置限额之前的剩余时间。`tokensLimit`、`tokensRemaining` 和 `tokensReset` 的方法类似，但关注的是 token 的限制、余额与重置。

从 `ChatResponseMetadata` 中访问 `RateLimit`

```java
RateLimit rateLimit = metadata.getRateLimit();

Long tokensRemaining = rateLimit.getTokensRemaining();

// do something interesting with the RateLimit metadata
```

像 [OpenAI](https://platform.openai.com/docs/guides/rate-limits/rate-limits-in-headers) 这样的 AI 提供商会在其 REST API 响应的 HTTP 头部中返回速率限制信息。当模型实现映射了这些头部时，它们就会通过 `RateLimit` 暴露出来。

各模型实现的支持情况有所不同。当速率限制信息不可用时，`getRateLimit()` 返回一个 `EmptyRateLimit`，其访问器返回零值而不是 `null`。使用 `instanceof EmptyRateLimit` 可以区分「速率限制缺失」与「真实的零值」。

## 用量 (Usage)

`Usage` 数据可以从 `ChatResponseMetadata` 对象中获取。`Usage` 接口定义如下：

`Usage` 接口

```java
interface Usage {

	Integer getPromptTokens();

	Integer getCompletionTokens();

	default Integer getTotalTokens() { ... }

	Object getNativeUsage();

}
```

方法名不言自明：它们告诉你 AI 处理 `Prompt` 并生成响应所需的 token 数。`totalTokens` 是 `promptTokens` 与 `completionTokens` 之和。Spring AI 默认会计算该值，而 OpenAI 等提供商也会在 AI 响应中返回该信息。

### 与 ChatModel 配合使用 (Using with ChatModel)

下面是一个完整示例，展示如何使用 OpenAI 的 ChatModel 追踪用量：

```java
@SpringBootConfiguration
public class Configuration {

	@Bean
	public OpenAiChatModel openAiChatModel() {
		return OpenAiChatModel.builder()
			.options(OpenAiChatOptions.builder()
				.apiKey(System.getenv("OPENAI_API_KEY"))
				.build())
			.build();
	}

}

@Service
public class ChatService {

	private final OpenAiChatModel chatModel;

	public ChatService(OpenAiChatModel chatModel) {
		this.chatModel = chatModel;
	}

	public void demonstrateUsage() {
		// Create a chat prompt
		Prompt prompt = new Prompt("What is the weather like today?");

		// Get the chat response
		ChatResponse response = this.chatModel.call(prompt);

		// Access the usage information
		Usage usage = response.getMetadata().getUsage();

		// Get standard usage metrics
		System.out.println("Prompt Tokens: " + usage.getPromptTokens());
		System.out.println("Completion Tokens: " + usage.getCompletionTokens());
		System.out.println("Total Tokens: " + usage.getTotalTokens());

		// Access native OpenAI usage data with detailed token information
		if (usage.getNativeUsage() instanceof com.openai.models.completions.CompletionUsage nativeUsage) {

			// Detailed prompt token information
			nativeUsage.promptTokensDetails().ifPresent(details -> {
				System.out.println("Prompt Tokens Details:");
				details.audioTokens().ifPresent(tokens -> System.out.println("- Audio Tokens: " + tokens));
				details.cachedTokens().ifPresent(tokens -> System.out.println("- Cached Tokens: " + tokens));
			});

			// Detailed completion token information
			nativeUsage.completionTokensDetails().ifPresent(details -> {
				System.out.println("Completion Tokens Details:");
				details.reasoningTokens().ifPresent(tokens -> System.out.println("- Reasoning Tokens: " + tokens));
				details.acceptedPredictionTokens().ifPresent(tokens -> System.out.println("- Accepted Prediction Tokens: " + tokens));
				details.audioTokens().ifPresent(tokens -> System.out.println("- Audio Tokens: " + tokens));
				details.rejectedPredictionTokens().ifPresent(tokens -> System.out.println("- Rejected Prediction Tokens: " + tokens));
			});
		}
	}
}
```

### 与 ChatClient 配合使用 (Using with ChatClient)

如果你正在使用 `ChatClient`，可以通过 `ChatResponse` 对象访问用量信息：

```java
ChatResponse response = chatClient.prompt("What is the weather like today?")
		.call()
		.chatResponse();

Usage usage = response.getMetadata().getUsage();
```

## 提示词缓存用量指标 (Prompt Cache Usage Metrics)

对于支持提示词缓存（prompt caching）的提供商，`Usage` 接口提供统一的缓存指标访问方式，无需进行提供商特定的类型转换：

```java
Usage usage = response.getMetadata().getUsage();

// Unified cache metrics — works across all providers
Long cacheReadTokens = usage.getCacheReadInputTokens();
Long cacheWriteTokens = usage.getCacheWriteInputTokens();

if (cacheReadTokens != null && cacheReadTokens > 0) {
	System.out.println("Cache hit: " + cacheReadTokens + " tokens read from cache");
}
if (cacheWriteTokens != null && cacheWriteTokens > 0) {
	System.out.println("Cache write: " + cacheWriteTokens + " tokens written to cache");
}
```

对于不支持提示词缓存的提供商，这些方法返回 `null`。

下表展示了各提供商的提示词缓存指标支持情况：

| 提供商 | 缓存读取 Token | 缓存写入 Token |
| --- | --- | --- |
| Anthropic | 支持 | 支持（`cacheCreationInputTokens`） |
| AWS Bedrock | 支持 | 支持 |
| OpenAI | 支持（`cachedTokens`） | 不支持 |
| Google Gemini | 支持（`cachedContentTokenCount`） | 不支持 |
| DeepSeek | 不支持 | 不支持 |
| Mistral | 不支持 | 不支持 |
| Ollama | 不支持 | 不支持 |
| Qxotic jinfer | 支持 | 不支持 |

> 如需提供商特定的详细缓存指标（例如 Gemini 中按模态划分的缓存明细），请使用 `getNativeUsage()` 访问提供商的原生用量对象。

## 多步流程中的累计用量 (Cumulative Usage Across Multi-Step Flows)

当响应通过多步流程（例如工具调用循环）产生时，`getUsage()` 报告的是该次交互中**所有**模型调用的**累计** token 用量，而不仅仅是最后一次调用。例如，触发一次工具调用的 `ChatClient` 对话至少会发起两次模型调用，返回的 `getUsage()` 反映的是这些调用之和。

```java
ChatResponse response = chatClient.prompt("What is the weather in Paris?")
		.tools(new WeatherTools())
		.call()
		.chatResponse();

// Cumulative across all model calls in the tool-calling loop
Usage usage = response.getMetadata().getUsage();
int totalTokens = usage.getTotalTokens();
```

累计总量由 `org.springframework.ai.support.UsageCalculator` 计算，它会累加标准 token 计数以及统一的缓存指标（`getCacheReadInputTokens()` / `getCacheWriteInputTokens()`）。

> 提供商特定的原生用量对象无法跨响应合并。因此，当用量在多个模型调用之间聚合后（例如在工具调用循环之后），`getNativeUsage()` 将返回 `null`；它仅在单次调用响应中保留。如果你需要提供商的原生用量对象，请从单独的 `ChatModel` 调用中读取，而不是从多步 `ChatClient` 交互中读取。

## 相关笔记

- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Reference/007 Prompts]]
- [[Java/Spring AI/Reference/Models/015 Chat Models]]
- [[Java/Spring AI/Reference/Structured Output/009 Structured Output]]
