---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/decision/systemone-decision.html
status: 已完成
---

# System One 决策模型 (System One Decision Models)

> 原文：https://docs.spring.io/spring-ai/reference/api/decision/systemone-decision.html（Spring AI 2.1.0 Reference）

Spring AI 通过 [[125 Decision Models|决策模型 (Decision Models)]] API 支持 System One 协议。决策模型从一小组已知的可能结果（例如是或否、少数类别之一、量表上的某个级别）中选出一个，并告诉你每种结果的可能性。

System One 是 [TypeSafe](https://www.typesafe.ai) 决策模型的 `POST /v1/systemone` 协议。[Laya](https://github.com/NandhaKishorM/laya)、[llmman](https://llmmanorg.github.io/) 和 [Ollama](https://ollama.com) 也服务于它，因此一个实现可与四者通用。`SystemOneDecisionModel` 构建于 `SystemOneClient` 之上——该协议的客户端，随 `spring-ai-systemone` 模块提供。

## 前提条件 (Prerequisites)

1. 一个 System One 服务端，例如：
   - TypeSafe：在 [typesafe.ai](https://www.typesafe.ai) 创建账户和 API 密钥；
   - Ollama 0.35 或更高，带 `d1-omni:600m` 这类决策模型（推荐 Ollama 0.40.4 或更高）；
   - Laya，配合 `laya-serve`；
   - llmman 0.1.497 或更高，配合 `llmman serve`。
2. `spring-ai-starter-model-systemone` 依赖（见下文“自动配置”），或用于[[#手动配置-manual-configuration|手动配置]]的 `spring-ai-systemone` 依赖。

## 自动配置 (Auto-configuration)

Spring AI 为 System One 决策模型提供 Spring Boot 自动配置。要启用它，把以下依赖加到 Maven `pom.xml` 或 Gradle `build.gradle`：

Maven：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-systemone</artifactId>
</dependency>
```

Gradle：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-systemone'
}
```

> 提示：添加 Spring AI BOM 到构建文件的方式参见 [[003 Getting Started|依赖管理 (Dependency Management)]]。

自动配置创建一个 `SystemOneClient` 和一个基于它的 `SystemOneDecisionModel`。两者都是普通 Bean：注入客户端可调用 `listModels()`，定义自己的同类型 Bean 可替换自动配置的那个。

如果你的应用不使用决策模型，用 `spring.ai.model.decision=none` 关闭其自动配置，见下文“决策属性”。

### 连接属性 (Connection Properties)

前缀 `spring.ai.systemone` 用于配置到 System One 服务端的连接。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.systemone.api-key` | API 密钥。自动配置的客户端必需（没有它就不会创建）。自定义 `SystemOneClient` Bean 或基于自建客户端的 `SystemOneDecisionModel` Bean 时不需要。 | - |
| `spring.ai.systemone.base-url` | API 根地址。指向 Laya、llmman 或协议的其他服务端。 | `+https://api.typesafe.ai+` |
| `spring.ai.systemone.timeout` | 每次尝试的读取超时。未设置时应用你应用的 `spring.http.clients.read-timeout`；客户端自建传输时为 `10s`。 | - |
| `spring.ai.systemone.retry.max-retries` | 首次尝试之后的重试次数。`0` 禁用重试。 | `2` |
| `spring.ai.systemone.retry.initial-backoff` | 首次等待时长，之后每次重试翻倍。 | `500ms` |
| `spring.ai.systemone.retry.max-backoff` | 单次等待的上限。 | `5s` |
| `spring.ai.systemone.retry.timeout` | 自首次尝试起经过该时长后不再发起新尝试。 | `30s` |

存在应用的 `RestClient.Builder` 时客户端通过它发送请求，因此你的 `RestClientCustomizer` Bean 和 `spring.http.clients` 设置（如连接超时、重定向、SSL bundle）都会生效。设置 `spring.ai.systemone.timeout` 时，客户端的请求工厂会根据 `ClientHttpRequestFactoryBuilder` 和你应用的 `spring.http.clients` 设置以该读取超时重新构建。这会替换 `RestClientCustomizer` 安装的请求工厂，因此那种情况下请不要设置该属性，改为在自己的工厂上设置超时。重试覆盖连接失败、请求超时、限流和服务端错误，限流时按服务端要求的时长等待。其他模型的 `spring.ai.retry` 属性不适用于此客户端。

### 决策属性 (Decision Properties)

> 注意：`spring.ai.model.decision` 属性启用和禁用决策自动配置。启用设 `spring.ai.model.decision=systemone`（默认值）；禁用设 `spring.ai.model.decision=none`，或任何非 `systemone` 的值。

前缀 `spring.ai.systemone.decision` 用于配置 System One 决策模型。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.model.decision` | 启用 System One 决策模型。 | `systemone` |
| `spring.ai.systemone.decision.model` | 模型名称或别名。未设置时使用 `SystemOneClient` 的默认模型：自动配置的客户端为 `jev-latest`，或你定义的客户端 Bean 的 `defaultModel(...)`。Ollama、Laya 和 llmman 没有 `jev-latest`，指向它们时请设置。 | - |
| `spring.ai.systemone.decision.provider` | 观测中记录的提供商名称，如 `laya`、`llmman`。 | `systemone` |

> 注意：当 Ollama 或 OpenAI starter 也在 classpath 上时，它们各自默认自动配置自己的决策模型。用 `spring.ai.model.decision` 选一个，或在注入点加限定符。
> 提示：可以用 `DecisionPrompt` 的[[#运行时选项-decision-options|运行时选项]]为单次调用更改模型。

## 手动配置 (Manual Configuration)

不用 starter 时，自行配置 `SystemOneDecisionModel`。把 `spring-ai-systemone` 依赖加到 Maven `pom.xml` 或 Gradle `build.gradle`：

Maven：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-systemone</artifactId>
</dependency>
```

Gradle：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-systemone'
}
```

> 提示：添加 Spring AI BOM 到构建文件的方式参见 [[003 Getting Started|依赖管理 (Dependency Management)]]。

`SystemOneClient` 持有连接设置：base URL、API 密钥、默认模型、它构建的传输的超时和重试策略。模型接收客户端，以及可选的默认选项和用于观测的提供商名称。

```java
SystemOneClient client = SystemOneClient.builder()
    .apiKey(System.getenv("SYSTEMONE_API_KEY"))
    .defaultModel("jev-latest")
    .timeout(Duration.ofSeconds(10))
    .build();

SystemOneDecisionModel decisionModel = SystemOneDecisionModel.builder(client).build();

DecisionResponse response = decisionModel.call("Where is my order? I ordered it two weeks ago.",
        Map.of("topic", ChoiceQuestion.of("What is the message about?",
                "delivery", "product", "account", "other")));
```

API 密钥是必需的。base URL 默认 `https://api.typesafe.ai`，默认模型 `jev-latest`。

| Builder 方法 | 说明 | 默认值 |
| --- | --- | --- |
| `options(SystemOneDecisionOptions)` | 默认选项。未设置模型时使用客户端的默认模型。 | 客户端的默认模型 |
| `provider(String)` | 用于观测的提供商名称，客户端指向 Ollama/Laya/llmman 时用 `ollama`、`laya`、`llmman`。 | `systemone` |
| `observationRegistry(ObservationRegistry)` | 观测调用的注册表。 | `ObservationRegistry.NOOP` |
| `observationConvention(DecisionModelObservationConvention)` | 观测遵循的约定。 | 默认约定 |

## 后端 (Backends)

所有后端使用同一协议。它们的区别在于客户端指向哪里，以及响应省略了什么。

| 后端 | 客户端 | 模型 | 差异 |
| --- | --- | --- | --- |
| TypeSafe Jev | `baseUrl` 为 `https://api.typesafe.ai`（默认）+ 你的 API 密钥 | `jev-latest`（默认）或其他 `SystemOneModel` 别名 | 参考实现。报告请求 id，成为响应 id。 |
| Ollama 0.35+ | `baseUrl` 为 `http://localhost:11434` + 任意非空 API 密钥（如 `ollama`） | 你拉取的模型，如 `d1-omni:600m`。Ollama 没有 `jev-latest`，请设置 `defaultModel(...)`。 | 无请求 id。拒绝没有文本的是/否问题。字段顺序变化时回答可能不同。首次调用时才加载模型，给该调用较长的超时。 |
| Laya 0.3.7+ | 你的 `laya-serve` 的 `baseUrl`（如 `http://localhost:8002`）+ 设置了的 `LAYA_API_KEY` | Laya 的 checkpoint 名称，如 `english`。Laya 会自动路由其他名称。 | 无请求 id。输出 token 恒为 `0`。一次只服务一个请求。 |
| llmman 0.1.497+ | `baseUrl` 为 `http://127.0.0.1:17434`（`llmman serve` 默认）+ 设置了的某个 `LLMMAN_API_KEYS`（否则任意非空密钥，如 `llmman`） | 本地 GGUF 模型，如 `gemma4`。llmman 没有 `jev-latest`，请设置 `defaultModel(...)`。 | 无请求 id。输出 token 恒为 `0`。 |

> 提示：对 Ollama 而言，[[126 Ollama Decision Models|`OllamaDecisionModel`]] 使用同一协议，并额外提供 Spring Boot 自动配置和模型拉取。

后端使用不同的模型，因此答案会有差异。从一个后端迁移到另一个时，请重新校验你的阈值。

设置提供商名称以便在观测中区分后端：

```java
SystemOneClient ollama = SystemOneClient.builder()
    .baseUrl("http://localhost:11434")
    .apiKey("ollama")
    .defaultModel("d1-omni:600m")
    .timeout(Duration.ofSeconds(60))
    .retryTemplate(SystemOneRetryUtils.noRetryTemplate())
    .build();

SystemOneDecisionModel decisionModel = SystemOneDecisionModel.builder(ollama)
    .provider("ollama")
    .build();
```

## 运行时选项 (Runtime Options)

`SystemOneDecisionOptions` 持有模型名称——这是协议为每个请求接受的唯一设置。可通过在提示词上设置选项为单次调用更改它：

```java
DecisionResponse response = decisionModel.call(DecisionPrompt.builder()
    .text("My new headphones arrived yesterday, but the left side doesn't work. Can I get my money back?")
    .question("defect", YesNoQuestion.builder()
        .text("Does the customer report a defect?")
        .whenYes("Part of the item does not work as it should")
        .whenNo("The item works, and the message is about something else")
        .build())
    .question("topic", ChoiceQuestion.builder()
        .text("What is the message about?")
        .option("delivery", "Where an order is, or when it will arrive")
        .option("product", "A problem with an item the customer received")
        .option("account", "Login, address or payment details")
        .option("other", "None of the above")
        .build())
    .question("satisfaction", ScoreQuestion.of("How satisfied is the customer?", "unhappy", "neutral", "happy"))
    .options(SystemOneDecisionOptions.builder()
        .model("jev-preview")
        .build())
    .build());

boolean defect = response.getYesNo("defect").isYes();
String topic = response.getChoice("topic").getValue();
int satisfaction = response.getScore("satisfaction").getNearestLevel();
```

可移植的 `DecisionOptions` 同样有效。超时、重试策略和请求头是 `SystemOneClient` 的设置，作用于每次调用。

## 支持的特性 (Supported Features)

| 特性 | 支持 | 说明 |
| --- | --- | --- |
| 文本输入 | 是 | |
| 文本+图片 | 否 | System One 只对文本做决策，输入中含图片会让调用失败。 |
| 字段输入 | 是 | 用 `LinkedHashMap` 保持字段顺序。 |
| 对话输入 | 是 | 工具调用和工具结果被发送，推理不发送。 |
| 概率 | 是 | 三种问题都支持。 |
| 置信度 | 是 | 适用于选择和评分答案。置信度为 `0` 可能表示服务端未报告。 |
| 拒答 | 否 | |
| 响应 id | 视后端而定 | 只有 TypeSafe Jev 报告，见“后端”。 |

## 请求映射 (Request Mapping)

每个问题按其名称成为请求 `questions` 的一个条目。

| Spring AI 问题 | System One 问题 | 说明 |
| --- | --- | --- |
| `YesNoQuestion` | `noul` | 设置时，`whenYes`/`whenNo` 作为 `true`/`false` 标准发送。 |
| `ChoiceQuestion` | `choice` | 每个选项成为一个标准：选项名为名，其描述或 `null`。 |
| `ScoreQuestion` | `score` | 每个级别从低到高成为一个标准：其标签，或带描述时的 `{"label", "description"}` 对象。 |

输入成为请求的 `state`：

- `DecisionInput.text(...)` 或仅由文本部件构成的输入：文本，按字符串；
- `DecisionInput.fields(...)`：一个 JSON 对象，字段按 map 的顺序。持有内容部件的字段取其文本；
- `DecisionInput.conversation(...)`：一个 `{"messages": [...]}` 对象，每条有内容可发的消息一个条目。每个条目含消息的 `role`、作为 `content` 的文本、作为 `tool_calls` 的工具调用、作为 `tool_results` 的工具结果。工具调用的参数是 JSON 时按嵌套对象发送。

System One 只对文本做决策。输入中任何位置的 `MediaPart` 都会让调用失败。对话中消息的推理部件和未知部件不发送。没有剩下任何可发内容的消息（例如只有推理的消息）被略去。

## 响应映射 (Response Mapping)

`noul` 答案成为 `YesNoAnswer`；`choice` 答案成为 `ChoiceAnswer`（带每个选项的概率和置信度）；`score` 答案成为 `ScoreAnswer`（带每个级别的概率和置信度）。

Spring AI 会对照提示词检查答案。为提示词没有问的问题作答、或答案种类不对，都会让调用失败；客户端不认识的答案种类同样让调用失败。

服务端未发送置信度时客户端报告 `0`，因此置信度 `0` 可能意味着没有置信度。

作答的模型和 token 用量来自响应体。服务端在 `x-typesafe-request-id` 头中发送请求 id 时，Spring AI 记录它为响应 id，可从 `response.getMetadata().getId()` 和观测键 `gen_ai.response.id` 获取。Ollama、Laya 和 llmman 不发请求 id，因此 id 为 `null`，观测中也没有该键。

错误以 `SystemOneException` 体系的异常形式出现（如 `SystemOneBadRequestException`、`SystemOneRateLimitException`），见下文“底层 SystemOneClient”。它们出现在客户端 `RetryTemplate` 的重试之后——默认重试连接失败、请求超时、限流和服务端错误两次，限流时按服务端要求的时长等待。默认策略以及自定义策略应使用的谓词和包装见 `SystemOneRetryUtils`。

## 底层 SystemOneClient (Low-level SystemOneClient)

`SystemOneClient` 是决策模型所基于的 `/v1/systemone` 协议客户端。使用 starter 时它是普通 Bean，`SystemOneDecisionModel` 是推荐用法。列出服务端的模型、或原样发送协议请求时才直接使用客户端。

### Builder

| Builder 方法 | 说明 | 默认值 |
| --- | --- | --- |
| `apiKey(String)` | API 密钥，作为 bearer token 发送。除非 `systemOneApi` 提供传输，否则必需。 | - |
| `apiKey(Supplier<String>)` | 每次请求时求值，因此轮换密钥无需重建客户端即可生效。 | - |
| `baseUrl(String)` | API 根地址。 | `+https://api.typesafe.ai+` |
| `defaultModel(String)` | 未指定模型的请求使用的模型。 | `jev-latest` |
| `timeout(Duration)` | 客户端构建的传输的读取超时。自供传输时不生效。 | `10s` |
| `retryTemplate(RetryTemplate)` | 瞬时故障如何重试。默认策略及自定义策略组件见 `SystemOneRetryUtils`。 | `SystemOneRetryUtils.defaultRetryTemplate()` |
| `headers(HttpHeaders)` | 每次请求发送的请求头。调用两次会发送两组。`Authorization`、`Content-Type`、`Accept` 由客户端在你的之后设置。 | 无 |
| `restClientBuilder(RestClient.Builder)` | 派生 HTTP 客户端的 builder。它被克隆而非修改，因此拦截器和可观测性仍由你掌控。 | 客户端自建 |
| `systemOneApi(SystemOneApi)` | 完整装配的传输，取代其他所有传输设置。 | - |

客户端是不可变的，可在线程间安全共享。

### 发送请求 (Sending a Request)

`systemOne` 方法接受文本、map、list 或 `JsonContent` 形式的 state，问题以 map 传入。用 `SystemOneRequest.builder()` 构建的请求还可以为单次调用指定模型：

```java
SystemOneResponse response = client.systemOne(SystemOneRequest.builder()
    .state(JsonContent.object("message", "Help! My payouts have been failing for 3 days."))
    .model("jev-preview")
    .question("is_urgent", Noul.of("Does this convey urgency?"))
    .question("department", Choice.builder()
        .instructions("Which team should handle this?")
        .option("billing", "Payments, invoicing, refunds")
        .option("technical", "Bugs, outages, integrations")
        .build())
    .build());
```

服务端按发送顺序读取 state、问题和标准，顺序不同可能改变答案。`Map.of(...)` 没有顺序，因此构建多键内容请用 `JsonContent.object(...)`、builder 的 `question(...)` 调用，或 `LinkedHashMap`。

### 读取答案 (Reading the Answers)

```java
double urgency = response.noulValue("is_urgent");
String department = response.choiceValue("department");

ChoiceAnswer choice = response.choice("department");
choice.confidence();
choice.probabilityOf("billing");
choice.optionsAbove(0.1); // the options above the threshold, the likeliest first

response.usage().inputTokens();
response.requestId(); // quote it when you report a problem
```

要另一种答案的类型会抛 `SystemOneAnswerTypeException`，要响应没有的名称会抛 `SystemOneMissingAnswerException`。两者都会说明你问了哪个名称、响应有什么。

### 列出模型 (Listing the Models)

```java
for (ModelMetadata model : client.listModels()) {
    System.out.printf("%s: %s (%s)%n", model.name(), model.description(), model.releaseDate());
}
```

托管服务的别名在 `SystemOneModel` 中。响应会报告别名解析到的模型，因此请求 `jev-latest` 会带回一个固定版本。

### 错误 (Errors)

客户端的每次失败都是 `SystemOneException`，在重试之后抛出。

| 异常 | 何时 |
| --- | --- |
| `SystemOneApiException` | HTTP 错误响应。携带 `status()`、原始 `body()`、`requestId()` 和解析后的 `errorDetail()`。 |
| `SystemOneBadRequestException`、`SystemOneAuthenticationException`、`SystemOnePermissionDeniedException`、`SystemOneNotFoundException`、`SystemOneUnprocessableEntityException` | 400、401、403、404 或 422 响应。 |
| `SystemOneRateLimitException` | 429 响应。`retryAfter()` 携带服务端要求的等待时长，默认重试策略遵守它。 |
| `SystemOneInternalServerException` | 5xx 响应。`SystemOneOverloadedException` 是托管服务非标准的 529。 |
| `SystemOneApiConnectionException` | 完全没有 HTTP 响应。尝试超时时为 `SystemOneApiTimeoutException`。 |
| `SystemOneApiResponseValidationException` | 成功响应缺少客户端需要的内容，如空响应体或没有答案。 |
| `SystemOneAnswerTypeException`、`SystemOneMissingAnswerException` | 在客户端读取另一种类型的答案、或响应没有的名称时抛出。 |

## 可观测性 (Observability)

Spring AI 把这些调用作为 `decision` 操作观测，`gen_ai.system` 键为配置的提供商名称。参见 [[106 Observability#决策模型观测-decision-model|决策模型观测]]。

## 示例代码 (Example Code)

`SystemOneDecisionModelIT` 测试针对 `SYSTEMONE_BASE_URL`、`SYSTEMONE_API_KEY` 和 `SYSTEMONE_MODEL` 环境变量指向的服务端运行。它展示了三种问题，以及字段和对话输入。

## 相关笔记

- [[125 Decision Models]]
- [[126 Ollama Decision Models]]
- [[106 Observability]]
