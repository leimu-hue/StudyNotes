---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/decision/openai-decision.html
status: 已完成
---

# OpenAI 决策模型 (OpenAI Decision Models)

> 原文：https://docs.spring.io/spring-ai/reference/api/decision/openai-decision.html（Spring AI 2.1.0 Reference）

Spring AI 通过 [[125 Decision Models|决策模型 (Decision Models)]] API 支持 [OpenAI Decisions API](https://developers.openai.com/api/reference/resources/decisions/methods/create)。决策模型从一小组已知的可能结果（例如是或否、少数类别之一、量表上的某个级别）中选出一个，并告诉你每种结果的可能性。

`OpenAiDecisionModel` 使用 Decisions API，一个与 chat completions 分离的端点。默认使用 `gpt-6-luna` 模型。

## 前提条件 (Prerequisites)

1. 创建 OpenAI 账户并获取 API 密钥：在 [OpenAI 注册页](https://platform.openai.com/signup) 注册，在 [API Keys 页面](https://platform.openai.com/account/api-keys) 创建密钥。
2. 按下文“自动配置”所述，把 Spring AI OpenAI starter 加入项目。

## 自动配置 (Auto-configuration)

Spring AI 为 OpenAI 决策模型提供 Spring Boot 自动配置。要启用它，把以下依赖加到 Maven `pom.xml` 或 Gradle `build.gradle`：

Maven：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

Gradle：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}
```

> 提示：添加 Spring AI BOM 到构建文件的方式参见 [[003 Getting Started|依赖管理 (Dependency Management)]]。

如果你的应用不使用决策模型，用 `spring.ai.model.decision=none` 关闭其自动配置，见下文“决策属性”。

### 连接属性 (Connection Properties)

前缀 `spring.ai.openai` 用于配置到 OpenAI 的连接。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.base-url` | 连接的 URL。 | `+https://api.openai.com+` |
| `spring.ai.openai.api-key` | API 密钥。 | - |
| `spring.ai.openai.organization-id` | 请求使用的组织（如有）。 | - |
| `spring.ai.openai.timeout` | OpenAI 客户端的请求超时。 | `60s` |
| `spring.ai.openai.max-retries` | OpenAI 客户端的最大重试次数。 | `3` |
| `spring.ai.openai.proxy` | OpenAI 客户端的代理设置。 | - |
| `spring.ai.openai.custom-headers` | 添加到 OpenAI 客户端请求的自定义 HTTP 头。 | 空 |
| `spring.ai.openai.connection-pool-metrics-enabled` | 是否为 OkHttp 客户端启用连接池指标。 | `false` |

### 决策属性 (Decision Properties)

> 注意：`spring.ai.model.decision` 属性启用和禁用决策自动配置。启用设 `spring.ai.model.decision=openai`（默认值）；禁用设 `spring.ai.model.decision=none`，或任何非 `openai` 的值。

前缀 `spring.ai.openai.decision` 用于配置 OpenAI 决策模型。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.model.decision` | 启用 OpenAI 决策模型。 | `openai` |
| `spring.ai.openai.decision.base-url` | 连接的 URL。 | `+https://api.openai.com+` |
| `spring.ai.openai.decision.api-key` | API 密钥。 | - |
| `spring.ai.openai.decision.organization-id` | 请求使用的组织（如有）。 | - |
| `spring.ai.openai.decision.model` | 使用的决策模型名称。 | `gpt-6-luna` |
| `spring.ai.openai.decision.safety-identifier` | 终端用户的稳定标识符，发送给 OpenAI 用于检测滥用。 | - |

> 注意：`spring.ai.openai.decision.base-url`、`spring.ai.openai.decision.api-key` 和 `spring.ai.openai.decision.organization-id` 设置后优先于通用的 `spring.ai.openai.*`。当你对不同模型使用不同 OpenAI 账户时很有用。
> 提示：可以用 `DecisionPrompt` 的[[#运行时选项-decision-options|运行时选项]]为单次调用更改 `spring.ai.openai.decision.model` 和 `spring.ai.openai.decision.safety-identifier`。

## 运行时选项 (Runtime Options)

`OpenAiDecisionOptions` 持有决策调用的设置。启动时模型使用 `spring.ai.openai.decision` 属性的设置。可通过在提示词上设置选项为单次调用更改其中一部分：

```java
DecisionResponse response = openAiDecisionModel.call(DecisionPrompt.builder()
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
    .options(OpenAiDecisionOptions.builder()
        .model("gpt-6-luna")
        .safetyIdentifier("user-12345")
        .build())
    .build());

boolean defect = response.getYesNo("defect").isYes();
String topic = response.getChoice("topic").getValue();
int satisfaction = response.getScore("satisfaction").getNearestLevel();
```

只改模型时，可移植的 `DecisionOptions` 也有效。

在提示词上可以设置 `model`、`safetyIdentifier`、`timeout`、`customHeaders` 和 `deploymentName`。其他设置（如 `baseUrl`、`apiKey`、`organizationId`、`maxRetries`、`proxy`）在模型构建时配置客户端，对提示词无效。

> 注意：`deploymentName` 以及 Microsoft Foundry 和 GitHub Models 设置是为与其他 OpenAI 模型保持一致而存在。这些平台是否提供 Decisions API 请查阅其文档。

## 支持的特性 (Supported Features)

| 特性 | 支持 | 说明 |
| --- | --- | --- |
| 文本输入 | 是 | |
| 文本+图片 | 是 | 仅图片，且仅内联数据，不支持托管 URL。见下文“请求映射”。 |
| 字段输入 | 是 | |
| 对话输入 | 是 | 工具调用和工具结果按文本发送，推理不发送。 |
| 概率 | 是 | 三种问题都支持。 |
| 置信度 | 是 | 适用于选择和评分答案。 |
| 拒答 | 是 | OpenAI 可以拒绝回答某个问题、同时回答其他问题。 |
| 响应 id | 是 | `x-request-id` 头中的请求 id。 |

## 请求映射 (Request Mapping)

每个问题按其名称成为请求 `questions` 的一个条目。

| Spring AI 问题 | OpenAI 问题类型 | 说明 |
| --- | --- | --- |
| `YesNoQuestion` | `predicate` | API 没有存放标准的字段。设置时，`whenYes`/`whenNo` 会作为 `Answer "yes" if: ...` 与 `Answer "no" if: ...` 行加入指令。 |
| `ChoiceQuestion` | `choice` | 每个选项成为一个 choice，带其取值和描述。当选项无法覆盖所有输入时，OpenAI 推荐提供一个兜底选项（如 `other`）。 |
| `ScoreQuestion` | `score` | 每个级别成为一个 level，带其标签和描述。 |

只含文本的输入按字符串发送。其他输入作为一条用户消息发送，由以下部分按顺序构成：

- `DecisionInput.content(...)`：其内容部件；
- `DecisionInput.fields(...)`：每个字段一个文本部件，形如 `name: value`（map 和 list 以 JSON 表示）。持有内容部件的字段变成一个 `name:` 文本部件，后跟那些部件；
- `DecisionInput.conversation(...)`：每条消息的部件，位于消息角色之后。工具调用和工具结果成为额外文本行，图片在其出现处成为图片部件。

推理部件不发送。支持的内容部件是 `TextPart` 和 `MediaPart`，唯一支持的媒体是图片。

Decisions API 只接受内联 base64 data URL 形式的图片，不接受托管 URL。请以字节数组或 `Resource` 提供图片，例如 `MediaPart.of(new Media(MimeTypeUtils.IMAGE_PNG, new ClassPathResource("photo.png")))`。持有托管 URL 的 `Media` 会被拒绝。

## 响应映射 (Response Mapping)

`predicate` 答案成为 `YesNoAnswer`，`choice` 答案成为 `ChoiceAnswer`，`score` 答案成为 `ScoreAnswer`。被拒问题得到 `RefusalAnswer`。

作答的模型和 token 用量来自响应体。用量包含缓存读取和缓存写入的输入 token。

Decisions API 不在响应体中返回 id。Spring AI 改为把 `x-request-id` 头中的请求 id 记录为响应 id。可从 `response.getMetadata().getId()` 和观测键 `gen_ai.response.id` 获取。就某次决策联系 OpenAI 时请使用该 id。

## 可观测性 (Observability)

Spring AI 把这些调用作为 `decision` 操作观测，`gen_ai.system` 键为 `openai`。参见 [[106 Observability#决策模型观测-decision-model|决策模型观测]]。

## 示例控制器 (Sample Controller)

Starter 创建一个可注入到你的类中的 `DecisionModel` Bean。下面是一个用它为客户消息分类的简单 `@RestController`：

```java
@RestController
public class DecisionController {

    private final DecisionModel decisionModel;

    public DecisionController(DecisionModel decisionModel) {
        this.decisionModel = decisionModel;
    }

    @GetMapping("/ai/decision")
    public Map<String, Object> triage(@RequestParam(value = "message",
            defaultValue = "Where is my order? I ordered it two weeks ago.") String message) {
        DecisionResponse response = this.decisionModel.call(DecisionPrompt.builder()
            .text(message)
            .question("defect", YesNoQuestion.of("Does the customer report a defect?"))
            .question("topic", ChoiceQuestion.of("What is the message about?",
                    "delivery", "product", "account", "other"))
            .build());
        return Map.of("defect", response.getYesNo("defect").isYes(),
                "topic", response.getChoice("topic").getValue());
    }

}
```

## 手动配置 (Manual Configuration)

不用 Spring Boot 时，可以自行配置 `OpenAiDecisionModel`。把 `spring-ai-openai` 依赖加到 Maven `pom.xml` 或 Gradle `build.gradle`：

Maven：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-openai</artifactId>
</dependency>
```

Gradle：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-openai'
}
```

> 提示：添加 Spring AI BOM 到构建文件的方式参见 [[003 Getting Started|依赖管理 (Dependency Management)]]。

然后创建 `OpenAiDecisionModel`，用它为客户消息分类：

```java
OpenAiDecisionModel decisionModel = OpenAiDecisionModel.builder()
    .options(OpenAiDecisionOptions.builder()
        .apiKey(System.getenv("OPENAI_API_KEY"))
        .model("gpt-6-luna")
        .build())
    .build();

DecisionResponse response = decisionModel.call("Where is my order? I ordered it two weeks ago.",
        Map.of("topic", ChoiceQuestion.of("What is the message about?",
                "delivery", "product", "account", "other")));
```

### 自定义 HTTP 客户端 (Customizing the HTTP Client)

Spring AI 底层使用官方 `openai-java` SDK，并通过 `SpringAiOpenAiHttpClient.Builder` 构建的自定义 OkHttp 客户端配置其 HTTP 传输。你可以暴露一个或多个 `OpenAiHttpClientBuilderCustomizer` Bean，在底层 `OkHttpClient` 创建前拦截该 builder。每个定制器收到的 builder 与所有 OpenAI 模型（chat、embedding、image、audio、moderation）使用的相同，因此定制统一生效。

```java
@FunctionalInterface
public interface OpenAiHttpClientBuilderCustomizer {
    void customize(SpringAiOpenAiHttpClient.Builder builder);
}
```

典型用例包括：

- 注册 OkHttp `Interceptor`（认证、传播请求头、自定义日志）；
- 替换 dispatcher 的 `ExecutorService`（例如让异步 I/O 走虚拟线程）；
- 配置代理、SSL、主机名校验，或 builder 暴露的连接池大小。

存在多个定制器时，它们按 `@Order`/`Ordered` 顺序在 Spring AI 自身默认值之后应用，因此用户代码胜出。

通过 `OpenAi*Model.Builder` 手动装配模型时也有同样的钩子：

```java
var chatModel = OpenAiChatModel.builder()
    .options(OpenAiChatOptions.builder().model("gpt-4o").build())
    .httpClientBuilderCustomizer(myCustomizer)
    .build();
```

## 示例代码 (Example Code)

`OpenAiDecisionModelIT` 测试中有更多 OpenAI 决策模型用法示例。

## 相关笔记

- [[125 Decision Models]]
- [[126 Ollama Decision Models]]
- [[030 OpenAI]]
- [[106 Observability]]
