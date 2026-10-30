---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/structured-output/native.html
status: 已完成
---

# 提供方原生结构化输出 (Provider-Native Structured Output)

> 原文：https://docs.spring.io/spring-ai/reference/api/structured-output/native.html（Spring AI 2.0.2 Reference）

默认情况下，[[Java/Spring AI/Reference/Structured Output/009 Structured Output|`.entity(…)`]] 会将 JSON Schema 以文本指令的形式追加到 prompt 中。这是一种 *响应侧（response-side）* 方式：要求模型遵守格式，之后再对响应进行解析。

互补的方式是一种 *请求侧（request-side）* 约束：在 API 层面告知模型的提供方，响应必须符合某个 Schema。大多数现代提供方都支持这一点（OpenAI 的 Structured Outputs、Anthropic 的 structured output 扩展、Gemini 的 `responseSchema`、Mistral 的 `response_format`）。

Spring AI 通过 `EntityParamSpec` consumer 上的一个开关以可移植的方式暴露了该能力：

```java
ActorsFilms films = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class, spec -> spec.useProviderStructuredOutput());
```

在报文（wire）层面发生了什么变化：

- 系统提示词 (system prompt) 不再携带 JSON 格式指令（更干净、token 更少）。
- Schema 作为 API 级别的字段发送给提供方。
- 由提供方的运行时强制保证符合性——完全不会发出无效的响应。

这带来了：

- **更高的可靠性**：模型保证输出符合 Schema。
- **更干净的提示词**：无需追加格式指令。
- **更好的性能**：模型内部可以为结构化输出进行优化。

## Spring AI 如何检测支持 (How Spring AI Detects Support)

Spring AI 通过检查模型的 chat options 是否实现了 `StructuredOutputChatOptions` 接口来检测原生支持。如果没有实现，该标志会被静默忽略，调用会回退到基于 prompt 的默认方式。

## 受支持的模型 (Supported Models)

截至 Spring AI 2.0，以下提供方支持原生结构化输出。无论接入了哪一个，相同的 `.useProviderStructuredOutput()` 调用都适用：

- **OpenAI**：GPT-4o 及后续支持 JSON Schema 的模型。
- **Anthropic**：Claude 3.5 Sonnet 及后续模型。
- **Google GenAI**：Gemini 1.5 Pro 及后续模型。
- **Mistral AI**：Mistral Small 及后续支持 JSON Schema 的模型。
- **Ollama**：支持 JSON Schema 的模型（因模型而异；参见 [[#已知限制 (Known Limitations)]]）。
- **Qxotic jinfer**：所有 chat 模型。Schema 会被编译为文法（grammar）并在 token 采样期间强制执行（参见 [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|jinfer Structured Output#structured-output]]）。

## 为什么默认关闭 (Why It's Off by Default)

出于兼容性考虑。旧模型或不支持的模型会拒绝该请求，而基于 prompt 的默认方式在所有地方都能工作。

> 原生结构化输出**默认未启用**，因为不同模型和提供方之间的支持程度差异很大。只有当你需要其提供的更强 API 级别 Schema 强制时再启用它，并且务必针对你的具体模型版本进行测试。

## 已知限制 (Known Limitations)

即使在宣传支持该功能的提供方上，原生结构化输出的支持往往也是 *部分* 的——所接受的 JSON Schema 子集各不相同。`$ref`、深度嵌套数组、`allOf`/`anyOf`/`oneOf`、正则表达式模式和递归类型是常见的限制。由此可能引起的结构漂移 (shape drift) 正是 [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction|`validateSchema()`]] 擅长捕捉的。

### Ollama：模型特定的不稳定性 (Ollama: Model-Specific Instability)

并非所有 Ollama 模型都能可靠地遵守结构化输出 Schema 约束。特别是内置推理 (reasoning) 或 "thinking" 模式的模型（例如 `qwen3:8b`、`qwen3.5:9b` 及其他更新的 Qwen 变体）可能会将其内部推理轨迹作为纯文本返回，而不是结构化 JSON，导致 `BeanOutputConverter` 抛出反序列化错误，例如：

```
StreamReadException: Unrecognized token 'The': was expecting (JSON String, Number, Array, Object or token 'null', 'true' or 'false')
```

如果你在 Ollama 上遇到这种情况，请尝试其他模型（例如 `llama3.1:latest`），或回退到默认的基于 prompt 的方式。你也可以将 `useProviderStructuredOutput()` 与 `validateSchema()` 组合使用，使格式错误的响应能够自动重试：

```java
ActorsFilms films = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class, spec -> spec
        .useProviderStructuredOutput()
        .validateSchema());
```

### OpenAI：不支持顶层数组 (OpenAI: No Top-Level Array Support)

OpenAI Structured Outputs API 不接受顶层 JSON 数组作为响应 Schema（参见 [OpenAI 社区讨论](https://community.openai.com/t/support-top-level-array-in-json-schema/896048)）。在启用原生结构化输出后请求 `List<T>` 将导致 API 错误。

```java
// Does NOT work with OpenAI native structured output:
List<ActorsFilms> films = chatClient.prompt()
    .user("Generate filmographies for Tom Hanks and Bill Murray.")
    .call()
    .entity(new ParameterizedTypeReference<List<ActorsFilms>>() {},
            spec -> spec.useProviderStructuredOutput()); // fails with OpenAI
```

改为使用以下替代方案之一：

```java
// Option 1: wrap the list in a container record
record FilmographyList(List<ActorsFilms> films) {}

FilmographyList result = chatClient.prompt()
    .user("Generate filmographies for Tom Hanks and Bill Murray.")
    .call()
    .entity(FilmographyList.class, spec -> spec.useProviderStructuredOutput());
List<ActorsFilms> films = result.films();

// Option 2: use the default prompt-based approach (no native output required)
List<ActorsFilms> films = chatClient.prompt()
    .user("Generate filmographies for Tom Hanks and Bill Murray.")
    .call()
    .entity(new ParameterizedTypeReference<List<ActorsFilms>>() {});
```

默认的基于 prompt 的流程没有这种限制——不使用 `useProviderStructuredOutput()` 时，顶层数组可以正常工作。

## 全局启用 (Enabling Globally)

`useProviderStructuredOutput()` 是一个按调用 (per-call) 的开关。要为 `ChatClient` 上的每次调用启用原生结构化输出，请设置 `AdvisorParams.ENABLE_NATIVE_STRUCTURED_OUTPUT` advisor 参数——既可以作为 builder 上的默认值，也可以按请求设置：

```java
// Per request
ActorsFilms films = chatClient.prompt()
    .advisors(AdvisorParams.ENABLE_NATIVE_STRUCTURED_OUTPUT)
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class);

// Globally on the builder
@Bean
ChatClient chatClient(ChatClient.Builder builder) {
    return builder
        .defaultAdvisors(AdvisorParams.ENABLE_NATIVE_STRUCTURED_OUTPUT)
        .build();
}
```

## 提供方内置 JSON 模式 (Provider Built-in JSON Mode)

独立于 `useProviderStructuredOutput()` 之外，一些 AI 模型暴露了专门的配置选项，可以直接生成结构化（通常是 JSON）输出：

- [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI Structured Outputs#_structured_outputs]] 可以确保模型生成严格符合所提供 JSON Schema 的响应。可在 `JSON_OBJECT`（合法 JSON）或附带所供 Schema 的 `JSON_SCHEMA` 之间选择（`spring.ai.openai.chat.response-format` 选项）。
- [[Java/Spring AI/Reference/Models/chat/027 Ollama|Ollama]] 提供 `spring.ai.ollama.chat.format` 选项用于指定响应格式。当前唯一接受的值为 `json`。
- [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|Qxotic jinfer#structured-output]] 提供 `JinferChatOptions.grammar(…)` 选项，可将回复约束为任意的 [GBNF 文法](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md)。
- [[Java/Spring AI/Reference/Models/chat/024 Mistral AI|Mistral AI]] 提供 `spring.ai.mistralai.chat.response-format` 选项。将其设置为 `{ "type": "json_object" }` 可启用 JSON 模式；设置为附带 Schema 的 `{ "type": "json_schema" }` 可启用与你的 Schema 匹配的原生结构化输出。

## 相关笔记

- [[Java/Spring AI/Reference/Structured Output/009 Structured Output]]
- [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction]]
- [[Java/Spring AI/Reference/Structured Output/012 Output Converters]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
