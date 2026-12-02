---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/decision/ollama-decision.html
status: 已完成
---

# Ollama 决策模型 (Ollama Decision Models)

> 原文：https://docs.spring.io/spring-ai/reference/api/decision/ollama-decision.html（Spring AI 2.1.0 Reference）

借助 [Ollama](https://ollama.com/)，你可以在自己的机器上运行决策模型，并通过 [[125 Decision Models|决策模型 (Decision Models)]] API 使用它们。决策模型从一小组已知的可能结果（例如是或否、少数类别之一、量表上的某个级别）中选出一个，并告诉你每种结果的可能性。

`OllamaDecisionModel` 通过 [[128 System One Decision Models|`spring-ai-systemone`]] 模块的 `SystemOneClient` 使用 Ollama 的 [decision](https://docs.ollama.com/capabilities/decision) 端点 `/v1/systemone`。该端点与聊天分离，只有具备 `decision` 能力的模型才能使用它。

## 前提条件 (Prerequisites)

你需要能访问一个 Ollama 实例，例如：

- 在你的机器上[下载并安装 Ollama](https://ollama.com/download)。
- [[108 Testcontainers|用 Testcontainers 运行 Ollama]]。

决策端点需要较新的 Ollama 版本，推荐 Ollama 0.40.4 或更高。

从 Ollama 模型库拉取你想用的决策模型：

```shellscript
ollama pull d1-omni:600m
```

要检查某个模型是否支持决策，运行 `ollama show <model-name>`：其 capabilities 应包含 `decision`。

Spring AI 也可以在启动时替你拉取模型，见下文[[#自动拉取模型-auto-pulling-models|自动拉取模型]]。

## 自动配置 (Auto-configuration)

Spring AI 为 Ollama 决策模型提供 Spring Boot 自动配置。要启用它，把以下依赖加到 Maven `pom.xml` 或 Gradle `build.gradle`：

Maven：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-ollama</artifactId>
</dependency>
```

Gradle：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-ollama'
}
```

> 提示：添加 Spring AI BOM 到构建文件的方式参见 [[003 Getting Started|依赖管理 (Dependency Management)]]。

Starter 包含决策模型所需的 `spring-ai-systemone` 模块。如果你的应用不使用决策模型，用 `spring.ai.model.decision=none` 关闭其自动配置，见下文“决策属性”。

### 连接属性 (Connection Properties)

前缀 `spring.ai.ollama` 用于配置到 Ollama 的连接。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.ollama.base-url` | Ollama 服务端的 base URL。 | `+http://localhost:11434+` |

决策模型把请求发往与聊天、嵌入模型相同的 Ollama 服务端。Ollama 不需要 API 密钥，因此自动配置给 `SystemOneClient` 一个占位密钥。

以下属性配置 Ollama 初始化和[[#自动拉取模型-auto-pulling-models|自动拉取模型]]。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.ollama.init.pull-model-strategy` | 是否在启动时拉取模型、如何拉取。 | `never` |
| `spring.ai.ollama.init.timeout` | 拉取模型的等待时长。 | `5m` |
| `spring.ai.ollama.init.max-retries` | 拉取模型的最大重试次数。 | `0` |
| `spring.ai.ollama.init.decision.include` | 初始化是否包含决策模型。 | `true` |
| `spring.ai.ollama.init.decision.additional-models` | 除 `spring.ai.ollama.decision.model` 设置的模型外，还要拉取的决策模型。 | `[]` |

### 决策属性 (Decision Properties)

> 注意：`spring.ai.model.decision` 属性启用和禁用决策自动配置。启用设 `spring.ai.model.decision=ollama`（默认值）；禁用设 `spring.ai.model.decision=none`，或任何非 `ollama` 的值。

前缀 `spring.ai.ollama.decision` 用于配置 Ollama 决策模型。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.model.decision` | 启用 Ollama 决策模型。 | `ollama` |
| `spring.ai.ollama.decision.model` | 使用的决策模型名称。 | `d1-omni:600m` |

> 提示：可以为单次调用覆盖 `spring.ai.ollama.decision.model`，方式是给 `DecisionPrompt` 设置[[#运行时选项-decision-options|运行时选项]]。

## 运行时选项 (Runtime Options)

`OllamaDecisionOptions` 持有决策调用的设置。启动时模型使用 `spring.ai.ollama.decision` 属性的设置。可通过在提示词上设置选项为单次调用更改它们：

```java
DecisionResponse response = ollamaDecisionModel.call(DecisionPrompt.builder()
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
    .options(OllamaDecisionOptions.builder()
        .model("d1-omni:2b")
        .build())
    .build());

boolean defect = response.getYesNo("defect").isYes();
String topic = response.getChoice("topic").getValue();
int satisfaction = response.getScore("satisfaction").getNearestLevel();
```

模型名称是唯一的设置，因此可移植的 `DecisionOptions` 同样有效。

> 提示：`d1-omni:600m` 这类小决策模型非常依赖选项的描述。请像 `topic` 的选项那样，按每个选项覆盖的情形来描述它。

## 自动拉取模型 (Auto-pulling Models)

当模型在你的 Ollama 实例中不可用时，Spring AI 可以自动拉取它们。策略、超时和最大重试次数与[[027 Ollama|聊天模型]]相同。

你可以在启动时拉取更多决策模型，例如运行时才选定的模型：

```yaml
spring:
  ai:
    ollama:
      init:
        pull-model-strategy: when_missing
        decision:
          additional-models:
            - d1-omni:2b
```

若拉取策略只应作用于其他类型的模型，把决策模型排除出初始化：

```yaml
spring:
  ai:
    ollama:
      init:
        pull-model-strategy: always
        decision:
          include: false
```

> 注意：下载模型可能耗时很长，因此不建议在生产环境使用自动拉取。请提前下载好所需模型。

## 支持的特性 (Supported Features)

| 特性 | 支持 | 说明 |
| --- | --- | --- |
| 文本输入 | 是 | |
| 文本+图片 | 否 | Ollama 只对文本做决策，输入中含图片会让调用失败。 |
| 字段输入 | 是 | 字段顺序变化时模型的回答可能不同，因此请使用 `LinkedHashMap`。 |
| 对话输入 | 是 | 工具调用和工具结果会被发送，推理不会。 |
| 概率 | 是 | 三种问题都支持。 |
| 置信度 | 是 | 适用于选择和评分答案。置信度为 `0` 可能表示服务端未报告。 |
| 拒答 | 否 | |
| 响应 id | 否 | `response.getMetadata().getId()` 为 `null`。 |

## 请求与响应映射 (Request and Response Mapping)

Ollama 服务于 System One 协议，`OllamaDecisionModel` 的请求/响应映射方式与 System One 集成相同。参见 [[128 System One Decision Models|System One 页面]]的“请求映射 (Request Mapping)”与“响应映射 (Response Mapping)”。

## 可观测性 (Observability)

Spring AI 把这些调用作为 `decision` 操作观测，`gen_ai.system` 键为 `ollama`。参见 [[106 Observability#决策模型观测-decision-model|决策模型观测]]。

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

不用 Spring Boot 时，可以自行配置 `OllamaDecisionModel`。把 `spring-ai-ollama` 依赖加到 Maven `pom.xml` 或 Gradle `build.gradle`：

Maven：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-ollama</artifactId>
</dependency>
```

Gradle：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-ollama'
}
```

> 提示：添加 Spring AI BOM 到构建文件的方式参见 [[003 Getting Started|依赖管理 (Dependency Management)]]。

模型针对同一个 Ollama 服务端需要两个客户端：

- `OllamaApi`：用于拉取模型；
- `SystemOneClient`：用于发送决策请求。

Ollama 不需要 API 密钥，但 `SystemOneClient` 需要一个，因此给它任意非空值即可。

```java
OllamaApi ollamaApi = OllamaApi.builder().build();

SystemOneClient systemOneClient = SystemOneClient.builder()
    .baseUrl("http://localhost:11434")
    .apiKey("ollama")
    .build();

OllamaDecisionModel decisionModel = OllamaDecisionModel.builder()
    .ollamaApi(ollamaApi)
    .systemOneClient(systemOneClient)
    .decisionOptions(OllamaDecisionOptions.builder()
        .model("d1-omni:600m")
        .build())
    .build();

DecisionResponse response = decisionModel.call("Where is my order? I ordered it two weeks ago.",
        Map.of("topic", ChoiceQuestion.of("What is the message about?",
                "delivery", "product", "account", "other")));
```

选项未设置模型时，使用 `d1-omni:600m`。

## 示例代码 (Example Code)

`OllamaDecisionModelIT` 测试中有更多 Ollama 决策模型用法示例。

## 相关笔记

- [[125 Decision Models]]
- [[128 System One Decision Models]]
- [[027 Ollama]]
- [[108 Testcontainers]]
