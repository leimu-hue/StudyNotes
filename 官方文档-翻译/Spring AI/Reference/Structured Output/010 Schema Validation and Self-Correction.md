---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/structured-output/validation.html
status: 已完成
---

# 模式校验与自我纠错 (Schema Validation & Self-Correction)

> 原文：https://docs.spring.io/spring-ai/reference/api/structured-output/validation.html（Spring AI 2.1.0 Reference）

默认的 [[009 Structured Output|`.entity(...)`]] 调用只是**请求**（ask）模型生成与 schema 匹配的 JSON，而无法**强制**（force）它这么做。当模型返回一个多余字段、遗漏一个必需字段，或用散文把 JSON 包裹起来时，解析器就会抛出异常。

处理格式错误输出的最简单方式是检测到它并重试。Spring AI 通过 `EntityParamSpec` consumer 上的一个开关自动完成这件事：

```java
ActorsFilms films = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class, spec -> spec.validateSchema());
```

## 自我纠错循环的工作方式 (How the Self-Correcting Loop Works)

`spec -> spec.validateSchema()` consumer 会开启一个自我纠错的重试循环：

1. 模型返回响应。
2. Spring AI 按照目标类型的 JSON schema 校验该响应。
3. 如果校验通过，你就拿回带类型的 record。
4. 如果校验失败，校验错误（例如 "missing required field `actor`"、"expected `array`, got `string`"）会被追加到用户提示词中，然后重新发起调用——默认最多尝试 3 次。

模型在每次重试时都能看到**具体的**错误，因此第二次尝试并不是盲目重试：模型知道哪里错了，并能够纠正它。

![结构化输出自我纠错循环](https://docs.spring.io/spring-ai/reference/_images/structured-output-self-correction.png)

这由 `StructuredOutputValidationAdvisor` 提供支持，它是一个[[006 Recursive Advisors|递归顾问器（recursive advisor）]]，在你调用 `validateSchema()` 时自动注册。你无需装配任何东西；这个开关本身就是全部配置。

> **注意**：`validateSchema()` 生效时不支持流式（Streaming）。该顾问器需要完整响应才能进行校验。

## 自定义顾问器 (Customizing the Advisor)

`StructuredOutputValidationAdvisor` 默认使用 **3 次重试尝试**，并使用 Spring AI 默认的 `JsonMapper`。要进行自定义——例如更多尝试次数、预先提供的 schema，或不同的 mapper——请自行构建实例并注册到 `ChatClient` 上。显式注册的顾问器会替换自动注册的那个：

```java
var validationAdvisor = StructuredOutputValidationAdvisor.builder()
    .outputType(ActorsFilms.class)
    .maxRepeatAttempts(5)
    .build();

ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(validationAdvisor)
    .build();
```

该顾问器可以通过 `outputType`（schema 自动推导）或 `outputJsonSchema`（预先提供的 schema 字符串）来配置；这两个选项互斥。

```java
var validationAdvisor = StructuredOutputValidationAdvisor.builder()
    .outputJsonSchema(myConverter.getJsonSchema())
    .build();
```

关键行为：

- 从期望的输出类型推导出 JSON schema，或接受预先提供的 schema 字符串。
- 使用 JSON Schema `DRAFT_2020_12` 对 LLM 响应进行校验。
- 校验失败时重试调用（默认：最多 3 次尝试）。
- 在重试时把校验错误信息追加到提示词中，帮助模型自我纠错。
- 在每次校验尝试中累积 token 用量，因此返回的 `ChatResponse` 报告的是所有重试的累计用量，而不仅仅是最后一次尝试的用量（参见“多步骤流程中的累计用量”（Cumulative Usage Across Multi-Step Flows））。
- 可选支持自定义的 `JsonMapper`。

关于该顾问器背后的递归顾问器机制，详见 `StructuredOutputValidationAdvisor`。

## 与提供商原生输出组合使用 (Combining with Provider-Native Output)

`validateSchema()` 是一种**响应侧**（response-side）的安全网——它在事后捕获糟糕的输出并重试。[[011 Provider-Native Structured Output|`useProviderStructuredOutput()`]] 则是一种互补的**请求侧**（request-side）约束。两者可以自然组合：

```java
ActorsFilms films = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorsFilms.class, spec -> spec
        .useProviderStructuredOutput()
        .validateSchema());
```

这在原生强制只部分生效的提供商边界场景中尤其有用——例如 Ollama 推理模型可能输出纯文本的推理轨迹而不是 JSON。参见“已知限制”（Known Limitations）。

## 2.1 行为补充

`StructuredOutputValidationAdvisor` 在以下情形不做校验、也不重试：

- **原样返回非模型输出的响应**：工具调用，以及 guardrail advisor 的拒答。guardrail 用 `GuardrailRefusal.FINISH_REASON` finish reason 标记其拒答，此时 `entity(...)` 抛出携带拒答内容的 `GuardrailRefusalException`，而不是转换失败。详见 [[005 Advisors|Advisors]] 与 [[129 Tool Call Confirmation|工具调用确认]]。
- **不重试被安全过滤器或模型拒答打断的响应**，因为校验错误并不是它无效的原因（参见 [[004 Chat Client API|Finish Reason 类别 (Finish Reason Categories)]]）。

## 相关笔记

- [[009 Structured Output]]
- [[011 Provider-Native Structured Output]]
- [[012 Output Converters]]
- [[006 Recursive Advisors]]
