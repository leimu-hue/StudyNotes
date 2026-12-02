---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/decision.html
status: 已完成
---

# 决策模型 (Decision Models)

> 原文：https://docs.spring.io/spring-ai/reference/api/decision.html（Spring AI 2.1.0 Reference）

应用中的许多决策只有一小组已知的可能结果：是或否、少数类别之一、或量表上的某个级别。你可以问聊天模型，但它回答的是自由文本，你还得自己把文本转换成可靠的“是/否”。决策模型（decision model）正是为这些决策而生。你描述可能的结果，模型选出一个，并告诉你每种结果的可能性。

这让决策模型非常适合分类（classification），例如按主题给客户消息分类并分派到正确的团队。它们也很适合做 guardrail（护栏），例如在提示词注入到达聊天模型之前拦住它，或找出检索文档不支持的聊天回答。它们还能帮上日常业务逻辑，例如判断客户是否在报告产品损坏、或客户有多满意。

决策模型通常比你问同样问题的聊天模型更快、更便宜。它报告每种结果的可能性，因此你的应用可以决定模型必须有多确定才依答案行事。

决策模型仍然是机器学习模型，而不是规则引擎：它的答案不是确定性的，也可能出错。对每个决策，想想答案错了会怎样。当错误代价高昂时，让人工复核答案或使用安全的默认值。

## 快速开始 (Quick Start)

从[[#可用实现-available-implementations|可用实现]]中选一个，添加它的 Spring Boot starter。试用决策模型最快的方式是 Ollama：它跑在你自己的机器上，不需要 API 密钥。安装 Ollama 0.40.4 或更高版本、启动它，然后把 Spring AI Ollama starter 加入项目：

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

然后拉取 `d1-omni:600m`（Ollama 集成的默认决策模型）：

```shellscript
ollama pull d1-omni:600m
```

Spring AI 也可以在启动时替你拉取模型：`spring.ai.ollama.init.pull-model-strategy=when_missing`，详情参见 [[126 Ollama Decision Models#自动拉取模型-auto-pulling-models|自动拉取模型 (Auto-pulling Models)]]。

Starter 会创建一个 `DecisionModel` Bean。注入它并向它提问：

```java
@Service
class SupportTriage {

    private final DecisionModel decisionModel;

    SupportTriage(DecisionModel decisionModel) {
        this.decisionModel = decisionModel;
    }

    void triage() {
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
            .build());

        boolean defect = response.getYesNo("defect").isYes();
        String topic = response.getChoice("topic").getValue();
        int satisfaction = response.getScore("satisfaction").getNearestLevel();
    }

}
```

提示词就客户消息提出三个命名问题，每种问题各一个。响应为每个问题给出一个答案。本页其余部分解释各个组成部分，各提供商页面使用相同的示例。

## 提问 (Asking Questions)

`DecisionPrompt` 持有输入、要对输入提出的问题，以及可选的调用设置。

> 🖼️ 原文配图：提示词及其输入种类、问题种类（`decision/decision-request-classes.svg`）。

当你只有一个文本和一两个问题时，`call(String, Map)` 更简短，因为不需要构建提示词：

```java
DecisionResponse response = decisionModel.call("Where is my order? I ordered it two weeks ago.",
        Map.of("topic", ChoiceQuestion.of("What is the message about?",
                "delivery", "product", "account", "other")));
```

### 问题 (Questions)

问题有三种，每个提供商都支持全部三种。

| 问题 | 询问什么 | 答案 |
| --- | --- | --- |
| `YesNoQuestion` | 某事是否为真。可选的 `whenYes` 和 `whenNo` 标准说明什么算“是”、什么算“否”。 | `YesNoAnswer`，带“是”的概率。 |
| `ChoiceQuestion` | 所提供选项中哪个符合输入。每个选项有名称，可选描述。 | `ChoiceAnswer`，带选中的选项；提供商报告时还带每个选项的概率。 |
| `ScoreQuestion` | 有序量表中哪个级别符合输入，例如 `unhappy`、`neutral`、`happy`。每个级别有标签，可选描述。 | `ScoreAnswer`，带期望级别；提供商报告时还带每个级别的概率。 |

`DecisionQuestion` 和 `DecisionAnswer` 是密封接口（sealed interface）。对问题或答案做 `switch` 可以覆盖每一种，编译器会检查没有遗漏。

以下技巧有助于获得更可靠的答案：

- **按代码接下来做什么来选问题种类**：代码走两条路之一时用 `YesNoQuestion`，走多条路之一时用 `ChoiceQuestion`，需要一个级别（如优先级）时用 `ScoreQuestion`。
- **当名称本身有多种理解时加上描述**：示例中单独的 `product` 选项可能指任何与产品有关的问题，所以它的描述说明它指“客户收到的商品出了问题”。`whenYes`/`whenNo` 标准对是/否问题起到同样的作用。
- **多问几个窄问题，而不是一个宽问题**：提供商对一次调用的每个问题都针对同一输入作答，因此第三个问题的成本远低于第三次调用，且每个答案保有各自的阈值。
- **只发送决策需要的内容**：一条短消息或几个相关字段，比整份客户档案或长对话给出更清晰的答案。
- **在依赖它们之前用真实输入试一试**，包括难以判定的输入。如果概率始终接近 `0.5`、或分散在多个选项上，就改一改措辞再试。

答案按与问题相同的顺序返回。`Map.of(...)` 没有顺序，因此顺序对你重要时，请把问题逐个加到 builder，或使用 `LinkedHashMap`。

### 输入 (Inputs)

输入是问题所指向的对象。`DecisionInput` 提供三种输入，`DecisionPrompt` builder 对每种都有对应方法。

| 输入 | 用于 |
| --- | --- |
| `text(String)` | 纯文本，例如一条客户消息。带图片的文本请用 `content(MessagePart...)`，它接受与聊天消息相同的内容部件，例如 `TextPart` 后跟 `MediaPart`。 |
| `fields(Map)` | 由命名字段构成的输入，例如一条客户消息加上客户订单的相关数字。模型带着名称看到每个值，因此知道每个值的含义。值可以是字符串、数字、布尔、null、map 和 list。顶层字段也可以持有内容部件（如图片）。用 `LinkedHashMap` 保持字段顺序。 |
| `conversation(List<Message>)` | 一段对话，由 `ChatModel` 接受的相同 `Message` 类型构成。用于检查一次交流，例如最后一条助手回答是否正确。 |

对任何输入种类，`call(DecisionInput, Map)` 与 `call(String, Map)` 用法相同：

```java
Map<String, Object> customer = new LinkedHashMap<>();
customer.put("message", "This is the third time my order arrives late.");
customer.put("orders", 12);
customer.put("late_deliveries", 3);

DecisionResponse repeated = decisionModel.call(DecisionInput.fields(customer),
        Map.of("repeated", YesNoQuestion.of("Does the customer say that the problem happened before?")));

// expected: no, because the assistant talks about the delivery date, not about returns
DecisionResponse answered = decisionModel.call(
        DecisionInput.conversation(List.of(
            new UserMessage("Can I return the headphones?"),
            new AssistantMessage("Your order will arrive on Friday."))),
        Map.of("answered", YesNoQuestion.of("Does the last assistant message answer the user's question?")));
```

并非每个提供商都支持每种输入或内容部件（如图片），详情见各提供商页面。

### 选项 (Options)

`DecisionOptions` 持有调用的设置，例如使用的模型。设置在提示词上可为单次调用更改模型的默认设置。例如用 Ollama 为某次调用换用更大的模型：

```java
DecisionPrompt prompt = DecisionPrompt.builder()
    .text("Where is my order? I ordered it two weeks ago.")
    .question("topic", ChoiceQuestion.of("What is the message about?",
            "delivery", "product", "account", "other"))
    .options(DecisionOptions.builder().model("d1-omni:2b").build())
    .build();
```

选项是不可变的。`mutate()` 返回一个从其取值出发的 builder，`combineWith(...)` 把另一个 builder 设置的取值设置到某个 builder 上。模型正是这样合并它的默认设置与提示词的设置：提示词的设置只更改它们所设置的部分，其余沿用模型的默认设置。每个提供商有自己的选项类，含更多设置，见其页面。

## 读取答案 (Reading Answers)

`DecisionResponse` 为每个问题持有一个答案，以及调用的元数据。

> 🖼️ 原文配图：响应及其元数据、答案种类（`decision/decision-response-classes.svg`）。

用问题的名字和对应种类的方法获取答案：`getYesNo(name)`、`getChoice(name)` 或 `getScore(name)`。`getAnswer(name, Class)` 对任何种类的答案同样有效。`hasAnswer(name)` 表示响应是否有该问题的答案（包括拒答）。

### 是/否答案 (Yes/No Answers)

`YesNoAnswer` 带“是”的概率，通过 `getProbability()` 获取。`isYes()` 在概率至少为 `0.5` 时回答“是”。用 `isYes(double)` 可以自选阈值：

```java
// open a repair ticket automatically only when the model is very sure
boolean defect = response.getYesNo("defect").isYes(0.9);
```

### 选择答案 (Choice Answers)

`ChoiceAnswer` 带选中的选项，通过 `getValue()` 获取。提供商报告时还带每个选项的概率：

- `getProbability()`：选中选项的概率；
- `getProbability(option)`：任意选项的概率；
- `getRankedOptions()`：全部选项，按可能性从高到低。

如果选中选项只比第二名可能性高一点点，说明消息不清晰。这种情况交给人处理可能更好。

`ChoiceAnswer` 总会给出一个选项名，哪怕没有一个合适。当“以上都不是”是真实结果时，请在选择题旁边再问一个 `YesNoQuestion`。

### 评分答案 (Score Answers)

`ScoreAnswer` 有三种读取结果的方式：

- `getNearestLevel()`：最可能级别的位置，从 `0` 开始。**用这个来据以行动**。若两个级别可能性相同，返回更接近期望级别的那个。
- `getValue()`：期望级别，即按概率加权的平均级别。它是介于 `0` 和（级别数减一）之间的小数。例如 `1.5` 表示模型在第二和第三级别之间摇摆。
- `getRoundedLevel()`：期望级别四舍五入到最近的级别。

提供商报告时，`getProbabilities()` 还给出每个级别的概率。没有概率、或没有一个大于零时，`getNearestLevel()` 返回与 `getRoundedLevel()` 相同的级别。

期望级别可能是模型认为不太可能的级别：

```java
// probabilities 0.5, 0, 0.5 over the levels unhappy, neutral, happy
ScoreAnswer satisfaction = response.getScore("satisfaction");
satisfaction.getNearestLevel();  // 0, unhappy: as likely as happy and as close to 1.0, so the first one wins
satisfaction.getValue();         // 1.0, the average level weighted by the probabilities
satisfaction.getRoundedLevel();  // 1, neutral, which has no probability at all
```

### 概率与置信度 (Probabilities and Confidence)

概率是模型给每个可能结果的取值。它们不保证答案正确，也不能跨模型、或跨措辞不同的问题比较。请用你应用的真实例子测试模型来选择阈值，并在更换模型后重新测试。

`ChoiceAnswer` 和 `ScoreAnswer` 还有 `getConfidence()`：提供商自己对整个答案确定程度的估计，介于 `0` 和 `1` 之间。提供商不报告时为 `null`。

### 拒答 (Refusals)

提供商可以拒绝回答某个问题、同时回答其他问题。该问题得到 `RefusalAnswer`，`response.isRefused(name)` 对它返回 `true`。各种类的方法（如 `getYesNo(name)`）对被拒问题抛出 `IllegalStateException`。拒答不会让调用失败。

### 元数据 (Metadata)

`response.getMetadata()` 含调用的 token 用量。提供商报告时还含响应 id 和作答的模型。

## 可用实现 (Available Implementations)

- [[126 Ollama Decision Models|Ollama 决策模型 (Ollama Decision Models)]]
- [[127 OpenAI Decision Models|OpenAI 决策模型 (OpenAI Decision Models)]]
- [[128 System One Decision Models|System One 决策模型 (System One Decision Models)]]，适用于 TypeSafe、Laya、llmman 和 Ollama

## 可观测性 (Observability)

Spring AI 以与其他模型调用相同的方式观测决策模型调用：使用 `gen_ai.client.operation` 观测，操作名为 `decision`。参见 [[106 Observability#决策模型观测-decision-model|决策模型观测 (Decision Model observability)]]。

## 在 Spring AI 中的使用 (Usage in Spring AI)

Spring AI 的其他特性也使用决策模型。

- 在 [[081 Retrieval Augmented Generation (RAG)|RAG 流程]]中，`DecisionDocumentReranker` 通过询问“每个文档是否回答了查询”对检索到的文档排序；`DecisionDocumentFilter` 在文档进入提示词之前检查提示词注入、矛盾和相关性。
- 在 [[067 Tool Search Tool|工具搜索 (tool search)]]中，`DecisionToolIndex` 挑选能处理某请求的工具，或报告没有工具可用。

## 相关笔记

- [[126 Ollama Decision Models]]
- [[127 OpenAI Decision Models]]
- [[128 System One Decision Models]]
- [[106 Observability]]
- [[114 Upgrade Notes]]
