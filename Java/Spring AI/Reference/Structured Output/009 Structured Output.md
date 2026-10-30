---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/structured-output.html
status: 已完成
---

# 结构化输出 (Structured Output)

> 原文：https://docs.spring.io/spring-ai/reference/api/structured-output.html（Spring AI 2.0.2 Reference）

大语言模型是「文本进、文本出」的系统。当下游代码需要基于某个字段进行路由、持久化某个值，或根据结果进行分支判断时，这段文本就必须变成一个带类型的记录（typed record）。**结构化输出 (Structured Output)** 正是弥合这一鸿沟的桥梁：引导模型生成符合给定 schema 的文本，再由应用将其解析回带类型的对象，代码库中的其余部分就可以像对待任何其他领域类型一样对待它。

Spring AI 直接通过 [[Java/Spring AI/Reference/004 Chat Client API|`ChatClient`]] 流式（fluent）API 上的 `.entity(…​)` 暴露结构化输出能力。你只需为期望返回的数据形状定义一个 Java 类型，Spring AI 会处理其余部分：从你的类型生成 JSON schema，指示模型遵守该 schema，并将响应反序列化到你的类型。

本页介绍高层的 `ChatClient` 使用路径。关于可靠性开关和更底层的 API，参见：

- [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction|Schema 校验与自校正 (Schema Validation & Self-Correction)]] —— 使用 `validateSchema()` 检测格式错误的输出并自动重试。
- [[Java/Spring AI/Reference/Structured Output/011 Provider-Native Structured Output|提供商原生结构化输出 (Provider-Native Structured Output)]] —— 使用 `useProviderStructuredOutput()` 在提供商 API 层面强制约束 schema。
- [[Java/Spring AI/Reference/Structured Output/012 Output Converters|输出转换器 (Output Converters)]] —— 更底层的 `StructuredOutputConverter` API、内置转换器，以及自定义/非 JSON 转换器。

## 类型化响应 (Typed Response)

为期望返回的形状定义一个 Java record：

```java
record ActorsFilms(String actor, List<String> movies) {}
```

让 `ChatClient` 来填充它。不要用 `.content()` 来结束调用——`.content()` 返回的是原始文本回复——而是用 `.entity(…​)` 结束并传入目标类型：

```java
ActorsFilms films = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class);
```

结果是一个带类型的 `ActorsFilms`，可以直接传递给代码的其他部分：

```java
films.actor();     // "Tom Hanks"
films.movies();    // ["Forrest Gump", "Cast Away", ...]
```

在幕后，Spring AI 做了三件事：schema 生成器将你的 `ActorsFilms` record 转换为 JSON schema，该 schema 被追加到 prompt 的系统上下文（system context）中，模型返回的 JSON 答案则交给类型转换器（type converter）解析回你的 record。

![Structured Output Basic Flow](https://docs.spring.io/spring-ai/reference/_images/structured-output-basic.png)

这在 Spring AI 支持的每一个模型上都能工作——它没有任何提供商特定的内容。

> **说明**：`.entity(…​)` 仅可用于 `.call()`。类型化解析需要完整的响应，因此在流式路径上不可用（`.stream()` 返回的是文本块，而不是类型化对象）。本页的所有变体都适用——`Class`、`ParameterizedTypeReference`、自定义转换器，无论是否带可靠性开关。

默认调用 `.entity(…​)` 不提供任何保证。模型只是被*要求*生成符合 schema 的 JSON，而不是被*强制*。大多数时候它会遵守；有时它会多返回一个字段、漏掉一个必需字段，或者把 JSON 包裹在散文里，导致解析器抛出异常。下面两个开关正是为了解决这个问题。

## 泛型：列表、Map 及其他 (Generic Types: Lists, Maps, and Beyond)

`.entity(Class)` 用于具体类。对于泛型——如 `List<ActorsFilms>`、`Map<String, ActorsFilms>`——请使用 `ParameterizedTypeReference`：

```java
List<ActorsFilms> films = chatClient.prompt()
    .user("Generate filmographies for three random actors.")
    .call()
    .entity(new ParameterizedTypeReference<List<ActorsFilms>>() {});
```

## 可靠性开关：`EntityParamSpec` (Reliability Switches)

所有 `.entity(…​)`（以及 `.responseEntity(…​)`）重载方法都接受一个可选的 `Consumer<EntityParamSpec>`，它可以启用两个相互独立、可组合的行为。

### 不因格式错误输出而失败：`validateSchema()` (Don't Fail on Malformed Output)

`validateSchema()` 会开启一个自校正的重试循环：Spring AI 会按照实体的 schema 校验响应，如果校验失败，具体的错误信息会被追加到 prompt 中并重新发起调用——默认最多尝试 3 次。

```java
ActorsFilms films = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class, spec -> spec.validateSchema());
```

关于重试循环的工作原理以及如何自定义，参见 [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction|Schema 校验与自校正 (Schema Validation & Self-Correction)]]。

### 更强的上游保证：`useProviderStructuredOutput()` (Stronger Upstream Guarantees)

`useProviderStructuredOutput()` 会将 schema 作为 API 级别的约束发送给提供商，由提供商的运行时来强制执行 schema 的符合性，而不是依赖 prompt 指令。

```java
ActorsFilms films = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class, spec -> spec.useProviderStructuredOutput());
```

这要求底层模型支持原生结构化输出。关于受支持的提供商及其限制，参见 [[Java/Spring AI/Reference/Structured Output/011 Provider-Native Structured Output|提供商原生结构化输出 (Provider-Native Structured Output)]]。

### 同时使用两者 (Combining Both)

这两个开关解决的是不同的问题，并且可以自然地组合使用：

```java
ActorsFilms films = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class, spec -> spec
        .useProviderStructuredOutput()
        .validateSchema());
```

`useProviderStructuredOutput()` 通过在 API 层面约束模型，把格式错误输出的可能性降到最低；`validateSchema()` 则捕获剩余的情况——提供商的边界情况、推理模型（reasoning model）的怪癖——并自动加以纠正。当下游代码无法容忍形状漂移（shape drift）时，可以同时使用两者。

## 获取完整响应 (Getting the Full Response)

`.entity(…​)` 只返回解析后的对象。如果你还需要底层的 `ChatResponse`——例如 token 用量、可观测性元数据，或实体之外的任何其他信息——请使用 `.responseEntity(…​)`：

```java
ResponseEntity<ChatResponse, ActorsFilms> result = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .responseEntity(ActorsFilms.class);

ActorsFilms films = result.entity();
ChatResponse raw = result.response();
long totalTokens = raw.getMetadata().getUsage().getTotalTokens();
```

它具有与 `.entity(…​)` 相同的一组重载方法——`Class`、`ParameterizedTypeReference`、自定义 `StructuredOutputConverter`，以及 `EntityParamSpec` consumer 全部适用。

## 自定义与非 JSON 输出 (Custom and Non-JSON Output)

当内置的 JSON 解析不够用时——例如模型把 JSON 包裹在 markdown 围栏中，或者你需要 YAML、CSV 等非 JSON 格式——请向 `.entity(…​)` 传入你自己的 `StructuredOutputConverter<T>`。参见 [[Java/Spring AI/Reference/Structured Output/012 Output Converters|输出转换器 (Output Converters)]]。

## 速查表 (Cheat Sheet)

| 需求 | 用法 |
| --- | --- |
| 默认——适用于所有提供商 | `.entity(Type.class)` |
| `List<T>`、`Map<K,V>` 等泛型类型 | `.entity(new ParameterizedTypeReference<…​>() {})` |
| 不因格式错误输出而失败 | `.entity(Type.class, spec → spec.validateSchema())` |
| 来自提供商的更强上游保证 | `.entity(Type.class, spec → spec.useProviderStructuredOutput())` |
| 两者兼得——请求约束 + 响应重试 | `.entity(Type.class, spec → spec.useProviderStructuredOutput().validateSchema())` |
| 需要与实体一起获取 token 用量/元数据 | `.responseEntity(…​)`（相同的重载方法） |
| 模型把 JSON 包裹在 markdown 围栏中，或使用非 JSON 格式 | 实现 [[Java/Spring AI/Reference/Structured Output/012 Output Converters|`StructuredOutputConverter<T>`]] 并传入 `.entity(…​)` |
| 流式响应 | 不支持——`.entity(…​)` 仅可用于 `.call()`；`.stream()` 返回文本块，而不是类型化对象 |

> **说明**：结构化输出是一种尽力而为（best effort）的手段，用于将模型输出转换为结构化类型。模型并不保证返回所请求的结构。当正确性至关重要时，请使用 `validateSchema()` 和/或 `useProviderStructuredOutput()`。

> **说明**：`StructuredOutputConverter` 不会用于 LLM 的 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用 (Tool Calling)]]，因为该功能默认本身就提供结构化输出。

## 相关笔记

- [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction]]
- [[Java/Spring AI/Reference/Structured Output/011 Provider-Native Structured Output]]
- [[Java/Spring AI/Reference/Structured Output/012 Output Converters]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
