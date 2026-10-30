---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/testing.html
status: 已完成
---

# 模型评估 (Model Evaluation)

> 原文：https://docs.spring.io/spring-ai/reference/api/testing.html（Spring AI 2.0.2 Reference）

测试 AI 应用需要评估生成的内容，以确保 AI 模型没有产生幻觉响应。

评估响应的一种方法是使用 AI 模型本身来做评估。请选择最适合做评估的 AI 模型，它未必与用于生成响应的模型相同。

Spring AI 用于评估响应的接口是 `Evaluator`，其定义如下：

```java
@FunctionalInterface
public interface Evaluator {
    EvaluationResponse evaluate(EvaluationRequest evaluationRequest);
}
```

评估的输入是 `EvaluationRequest`，其定义如下：

```java
public class EvaluationRequest {

	private final String userText;

	private final List<Content> dataList;

	private final String responseContent;

	public EvaluationRequest(String userText, List<Content> dataList, String responseContent) {
		this.userText = userText;
		this.dataList = dataList;
		this.responseContent = responseContent;
	}

  ...
}
```

- `userText`：来自用户的原始输入，类型为 `String`。
- `dataList`：上下文数据，例如来自检索增强生成、被追加到原始输入之上的数据。
- `responseContent`：AI 模型的响应内容，类型为 `String`。

## 相关性评估器 (Relevancy Evaluator)

`RelevancyEvaluator` 是 `Evaluator` 接口的一个实现，用于评估 AI 生成响应相对于所提供上下文的相关性。该评估器通过判断 AI 模型的响应在给定检索上下文的情况下是否与用户输入相关，来帮助评估 RAG 流程的质量。

评估基于用户输入、AI 模型的响应以及上下文信息。它使用一个提示词模板来询问 AI 模型：该响应是否与用户输入和上下文相关。

下面是 `RelevancyEvaluator` 使用的默认提示词模板：

```none
Your task is to evaluate if the response for the query
is in line with the context information provided.

You have two options to answer. Either YES or NO.

Answer YES, if the response for the query
is in line with context information otherwise NO.

Query:
{query}

Response:
{response}

Context:
{context}

Answer:
```

> **注意**：你可以通过 `.promptTemplate()` builder 方法提供自己的 `PromptTemplate` 对象来自定义提示词模板。详情参见[自定义模板](#自定义模板-custom-template)。

## 在集成测试中的用法 (Usage in Integration Tests)

下面是一个在集成测试中使用 `RelevancyEvaluator` 的示例，它使用 `RetrievalAugmentationAdvisor` 验证一个 RAG 流程的结果：

```java
@Test
void evaluateRelevancy() {
    String question = "Where does the adventure of Anacletus and Birba take place?";

    RetrievalAugmentationAdvisor ragAdvisor = RetrievalAugmentationAdvisor.builder()
        .documentRetriever(VectorStoreDocumentRetriever.builder()
            .vectorStore(pgVectorStore)
            .build())
        .build();

    ChatResponse chatResponse = ChatClient.builder(chatModel).build()
        .prompt(question)
        .advisors(ragAdvisor)
        .call()
        .chatResponse();

    EvaluationRequest evaluationRequest = new EvaluationRequest(
        // The original user question
        question,
        // The retrieved context from the RAG flow
        chatResponse.getMetadata().get(RetrievalAugmentationAdvisor.DOCUMENT_CONTEXT),
        // The AI model's response
        chatResponse.getResult().getOutput().getText()
    );

    RelevancyEvaluator evaluator = new RelevancyEvaluator(ChatClient.builder(chatModel));

    EvaluationResponse evaluationResponse = evaluator.evaluate(evaluationRequest);

    assertThat(evaluationResponse.isPass()).isTrue();
}
```

你可以在 Spring AI 项目中找到若干集成测试，它们使用 `RelevancyEvaluator` 来测试 `QuestionAnswerAdvisor`（参见[测试](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-integration-tests/src/test/java/org/springframework/ai/integration/tests/client/advisor/QuestionAnswerAdvisorIT.java)）与 `RetrievalAugmentationAdvisor`（参见[测试](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-integration-tests/src/test/java/org/springframework/ai/integration/tests/client/advisor/RetrievalAugmentationAdvisorIT.java)）的功能。

### 自定义模板 (Custom Template)

`RelevancyEvaluator` 使用默认模板提示 AI 模型进行评估。你可以通过 `.promptTemplate()` builder 方法提供自己的 `PromptTemplate` 对象来自定义该行为。

自定义的 `PromptTemplate` 可以使用任意 `TemplateRenderer` 实现（默认使用基于 [StringTemplate](https://www.stringtemplate.org/) 引擎的 `StPromptTemplate`）。重要要求是模板必须包含以下占位符：

- 一个 `query` 占位符，用于接收用户问题。
- 一个 `response` 占位符，用于接收 AI 模型的响应。
- 一个 `context` 占位符，用于接收上下文信息。

## 事实核查评估器 (FactCheckingEvaluator)

FactCheckingEvaluator 是 Evaluator 接口的另一个实现，用于评估 AI 生成响应相对于所提供上下文的事实准确性。该评估器通过验证某个给定陈述（claim）是否被所提供的上下文（document）逻辑支撑，来帮助检测并减少 AI 输出中的幻觉。

'claim' 与 'document' 会被呈现给 AI 模型进行评估。市面上有专门为此目的设计的更小、更高效的 AI 模型，例如 Bespoke 的 Minicheck，与 GPT-4 这类旗舰模型相比，它有助于降低执行这些检查的成本。Minicheck 也可以通过 Ollama 使用。

### 用法 (Usage)

FactCheckingEvaluator 的构造器接收一个 ChatClient.Builder 作为参数：

```java
public FactCheckingEvaluator(ChatClient.Builder chatClientBuilder) {
  this.chatClientBuilder = chatClientBuilder;
}
```

该评估器使用以下提示词模板进行事实核查：

```none
Document: {document}
Claim: {claim}
```

其中 `{document}` 是上下文信息，`{claim}` 是要被评估的 AI 模型响应。

### 示例 (Example)

下面是一个使用基于 Ollama 的 ChatModel（具体为 Bespoke-Minicheck 模型）配合 FactCheckingEvaluator 的示例：

```java
@Test
void testFactChecking() {
  // Set up the Ollama API
  OllamaApi ollamaApi = new OllamaApi("http://localhost:11434");

  ChatModel chatModel = new OllamaChatModel(ollamaApi,
				OllamaChatOptions.builder().model(BESPOKE_MINICHECK).numPredict(2).temperature(0.0d).build())


  // Create the FactCheckingEvaluator
  var factCheckingEvaluator = new FactCheckingEvaluator(ChatClient.builder(chatModel));

  // Example context and claim
  String context = "The Earth is the third planet from the Sun and the only astronomical object known to harbor life.";
  String claim = "The Earth is the fourth planet from the Sun.";

  // Create an EvaluationRequest
  EvaluationRequest evaluationRequest = new EvaluationRequest(context, Collections.emptyList(), claim);

  // Perform the evaluation
  EvaluationResponse evaluationResponse = factCheckingEvaluator.evaluate(evaluationRequest);

  assertFalse(evaluationResponse.isPass(), "The claim should not be supported by the context");

}
```

## 相关笔记

- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Reference/005 Advisors]]
- [[Java/Spring AI/Guides/111 LLM-as-a-Judge Evaluation]]
