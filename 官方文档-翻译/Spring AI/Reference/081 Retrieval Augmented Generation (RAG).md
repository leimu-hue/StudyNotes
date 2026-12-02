---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html
status: 已完成
---

# 检索增强生成（RAG）(Retrieval Augmented Generation)

> 原文：https://docs.spring.io/spring-ai/reference/api/retrieval-augmented-generation.html（Spring AI 2.1.0 Reference）

检索增强生成（Retrieval Augmented Generation，RAG）是一种用于克服大语言模型局限性的技术，这些模型在长文本内容、事实准确性和上下文感知方面往往表现不佳。

Spring AI 通过提供模块化架构来支持 RAG，你可以自行构建自定义 RAG 流程，也可以使用 `Advisor` API 提供的开箱即用 RAG 流程。

> **注意**：在[[002 AI Concepts|概念（concepts）]]一节中进一步了解检索增强生成。

## 顾问器 (Advisors)

Spring AI 通过 `Advisor` API 为常见 RAG 流程提供开箱即用的支持。

要使用 `QuestionAnswerAdvisor` 或 `VectorStoreChatMemoryAdvisor`，你需要在项目中添加 `spring-ai-vector-store-advisor` 依赖：

```xml
<dependency>
   <groupId>org.springframework.ai</groupId>
   <artifactId>spring-ai-vector-store-advisor</artifactId>
</dependency>
```

### QuestionAnswerAdvisor

向量数据库存储着 AI 模型并不知晓的数据。当用户问题被发送给 AI 模型时，`QuestionAnswerAdvisor` 会向向量数据库查询与用户问题相关的文档。

来自向量数据库的响应会被追加到用户文本中，为 AI 模型生成响应提供上下文。

假设你已经把数据加载到 `VectorStore` 中，那么只要向 `ChatClient` 提供一个 `QuestionAnswerAdvisor` 实例，就可以执行检索增强生成（RAG）。

```java
ChatResponse response = ChatClient.builder(chatModel)
        .build().prompt()
        .advisors(QuestionAnswerAdvisor.builder(vectorStore).build())
        .user(userText)
        .call()
        .chatResponse();
```

在这个示例中，`QuestionAnswerAdvisor` 会对向量数据库中的所有文档执行一次相似度搜索。要限制被搜索的文档类型，`SearchRequest` 接受一个类 SQL 的过滤表达式，该表达式在所有 `VectorStore` 之间都可移植。

这个过滤表达式既可以在创建 `QuestionAnswerAdvisor` 时配置（从而始终应用于所有 `ChatClient` 请求），也可以在运行时按请求提供。

下面展示如何创建一个相似度阈值为 `0.8`、返回前 `6` 条结果的 `QuestionAnswerAdvisor` 实例。

```java
var qaAdvisor = QuestionAnswerAdvisor.builder(vectorStore)
        .searchRequest(SearchRequest.builder().similarityThreshold(0.8d).topK(6).build())
        .build();
```

#### 动态过滤表达式 (Dynamic Filter Expressions)

使用 `FILTER_EXPRESSION` 顾问器上下文参数在运行时更新 `SearchRequest` 的过滤表达式：

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(QuestionAnswerAdvisor.builder(vectorStore)
        .searchRequest(SearchRequest.builder().build())
        .build())
    .build();

// Update filter expression at runtime
String content = this.chatClient.prompt()
    .user("Please answer my question XYZ")
    .advisors(a -> a.param(QuestionAnswerAdvisor.FILTER_EXPRESSION, "type == 'Spring'"))
    .call()
    .content();
```

`FILTER_EXPRESSION` 参数让你能够根据所提供的表达式动态过滤搜索结果。

#### 自定义模板 (Custom Template)

`QuestionAnswerAdvisor` 使用一个默认模板把检索到的文档增强到用户问题中。你可以通过 `.promptTemplate()` builder 方法提供自己的 `PromptTemplate` 对象来自定义该行为。

> **注意**：这里提供的 `PromptTemplate` 自定义的是该顾问器如何把检索到的上下文与用户查询合并。这与在 `ChatClient` 自身上配置 `TemplateRenderer`（使用 `.templateRenderer()`）不同，后者影响的是顾问器运行**之前**对初始用户/系统提示词内容的渲染。关于客户端级模板渲染的更多细节，参见[[004 Chat Client API|ChatClient 提示词模板（ChatClient Prompt Templates）]]。

自定义的 `PromptTemplate` 可以使用任意 `TemplateRenderer` 实现（默认使用基于 [StringTemplate](https://www.stringtemplate.org/) 引擎的 `StPromptTemplate`）。重要要求是模板必须包含以下两个占位符：

- 一个 `query` 占位符，用于接收用户问题。
- 一个 `question_answer_context` 占位符，用于接收检索到的上下文。

```java
PromptTemplate customPromptTemplate = PromptTemplate.builder()
    .renderer(StTemplateRenderer.builder().startDelimiterToken('<').endDelimiterToken('>').build())
    .template("""
            <query>

            Context information is below.

			---------------------
			<question_answer_context>
			---------------------

			Given the context information and no prior knowledge, answer the query.

			Follow these rules:

			1. If the answer is not in the context, just say that you don't know.
			2. Avoid statements like "Based on the context..." or "The provided information...".
            """)
    .build();

    String question = "Where does the adventure of Anacletus and Birba take place?";

    QuestionAnswerAdvisor qaAdvisor = QuestionAnswerAdvisor.builder(vectorStore)
        .promptTemplate(customPromptTemplate)
        .build();

    String response = ChatClient.builder(chatModel).build()
        .prompt(question)
        .advisors(qaAdvisor)
        .call()
        .content();
```

> **注意**：`QuestionAnswerAdvisor.Builder.userTextAdvise()` 方法已被弃用，推荐使用 `.promptTemplate()` 以获得更灵活的自定义能力。

### RetrievalAugmentationAdvisor

Spring AI 包含一个 [[081 Retrieval Augmented Generation (RAG)|RAG 模块库]]，你可以用它构建自己的 RAG 流程。
`RetrievalAugmentationAdvisor` 是一个 `Advisor`，基于模块化架构为最常见的 RAG 流程提供开箱即用的实现。

要使用 `RetrievalAugmentationAdvisor`，你需要在项目中添加 `spring-ai-rag` 依赖：

```xml
<dependency>
   <groupId>org.springframework.ai</groupId>
   <artifactId>spring-ai-rag</artifactId>
</dependency>
```

#### 顺序式 RAG 流程 (Sequential RAG Flows)

##### 朴素 RAG (Naive RAG)

```java
Advisor retrievalAugmentationAdvisor = RetrievalAugmentationAdvisor.builder()
        .documentRetriever(VectorStoreDocumentRetriever.builder()
                .similarityThreshold(0.50)
                .vectorStore(vectorStore)
                .build())
        .build();

String answer = chatClient.prompt()
        .advisors(retrievalAugmentationAdvisor)
        .user(question)
        .call()
        .content();
```

默认情况下，`RetrievalAugmentationAdvisor` 不允许检索到的上下文为空。出现这种情况时，它会指示模型不要回答用户查询。你可以按如下方式允许空上下文。

```java
Advisor retrievalAugmentationAdvisor = RetrievalAugmentationAdvisor.builder()
        .documentRetriever(VectorStoreDocumentRetriever.builder()
                .similarityThreshold(0.50)
                .vectorStore(vectorStore)
                .build())
        .queryAugmenter(ContextualQueryAugmenter.builder()
                .allowEmptyContext(true)
                .build())
        .build();

String answer = chatClient.prompt()
        .advisors(retrievalAugmentationAdvisor)
        .user(question)
        .call()
        .content();
```

`VectorStoreDocumentRetriever` 接受一个 `FilterExpression`，用于基于元数据过滤搜索结果。你可以在实例化 `VectorStoreDocumentRetriever` 时提供它，也可以在运行时按请求通过 `FILTER_EXPRESSION` 顾问器上下文参数提供。

```java
Advisor retrievalAugmentationAdvisor = RetrievalAugmentationAdvisor.builder()
        .documentRetriever(VectorStoreDocumentRetriever.builder()
                .similarityThreshold(0.50)
                .vectorStore(vectorStore)
                .build())
        .build();

String answer = chatClient.prompt()
        .advisors(retrievalAugmentationAdvisor)
        .advisors(a -> a.param(VectorStoreDocumentRetriever.FILTER_EXPRESSION, "type == 'Spring'"))
        .user(question)
        .call()
        .content();
```

更多信息参见 [VectorStoreDocumentRetriever](#vectorstoredocumentretriever)。

##### 高级 RAG (Advanced RAG)

```java
Advisor retrievalAugmentationAdvisor = RetrievalAugmentationAdvisor.builder()
        .queryTransformers(RewriteQueryTransformer.builder()
                .chatClientBuilder(chatClientBuilder.build().mutate())
                .build())
        .documentRetriever(VectorStoreDocumentRetriever.builder()
                .similarityThreshold(0.50)
                .vectorStore(vectorStore)
                .build())
        .build();

String answer = chatClient.prompt()
        .advisors(retrievalAugmentationAdvisor)
        .user(question)
        .call()
        .content();
```

你还可以使用 `DocumentPostProcessor` API 在把检索到的文档传给模型之前对其做后处理。例如，你可以用该接口基于查询相关度对检索到的文档做重排序、移除不相关或冗余的文档，或压缩每篇文档的内容以减少噪声与冗余。

## 模块 (Modules)

Spring AI 实现了一套模块化 RAG 架构，其灵感来自论文 [Modular RAG: Transforming RAG Systems into LEGO-like Reconfigurable Frameworks](https://arxiv.org/abs/2407.21059) 中详细阐述的模块化理念。

### 检索前 (Pre-Retrieval)

检索前模块负责处理用户查询，以获得尽可能好的检索结果。

#### 查询转换 (Query Transformation)

一个用于转换输入查询、使其对检索任务更有效的组件，可应对表述不佳的查询、含糊的术语、复杂词汇或不受支持的语言等挑战。

> **重要**：使用 `QueryTransformer` 时，建议把 `ChatClient.Builder` 配置为较低的 temperature（例如 0.0），以确保结果更具确定性、更准确，从而提升检索质量。大多数对话模型的默认 temperature 对于最优的查询转换来说通常偏高，会导致检索效果下降。

##### CompressionQueryTransformer

`CompressionQueryTransformer` 使用大语言模型把一段对话历史和一个后续查询压缩成一个独立查询，从而捕捉对话的精髓。

当对话历史很长、且后续查询与对话上下文相关时，该转换器很有用。

```java
Query query = Query.builder()
        .text("And what is its second largest city?")
        .history(new UserMessage("What is the capital of Denmark?"),
                new AssistantMessage("Copenhagen is the capital of Denmark."))
        .build();

QueryTransformer queryTransformer = CompressionQueryTransformer.builder()
        .chatClientBuilder(chatClientBuilder)
        .build();

Query transformedQuery = queryTransformer.transform(query);
```

该组件使用的提示词可以通过 builder 上提供的 `promptTemplate()` 方法自定义。

##### RewriteQueryTransformer

`RewriteQueryTransformer` 使用大语言模型重写用户查询，以便在查询目标系统（例如向量存储或 Web 搜索引擎）时获得更好的结果。

当用户查询冗长、含糊，或包含可能影响搜索结果质量的不相关信息时，该转换器很有用。

```java
Query query = new Query("I'm studying machine learning. What is an LLM?");

QueryTransformer queryTransformer = RewriteQueryTransformer.builder()
        .chatClientBuilder(chatClientBuilder)
        .build();

Query transformedQuery = queryTransformer.transform(query);
```

该组件使用的提示词可以通过 builder 上提供的 `promptTemplate()` 方法自定义。

##### TranslationQueryTransformer

`TranslationQueryTransformer` 使用大语言模型把查询翻译成目标语言，该语言需为用于生成文档向量嵌入的嵌入模型所支持。如果查询已经是目标语言，则原样返回。如果查询的语言未知，也同样原样返回。

当嵌入模型是在某种特定语言上训练、而用户查询使用另一种语言时，该转换器很有用。

```java
Query query = new Query("Hvad er Danmarks hovedstad?");

QueryTransformer queryTransformer = TranslationQueryTransformer.builder()
        .chatClientBuilder(chatClientBuilder)
        .targetLanguage("english")
        .build();

Query transformedQuery = queryTransformer.transform(query);
```

该组件使用的提示词可以通过 builder 上提供的 `promptTemplate()` 方法自定义。

#### 查询扩展 (Query Expansion)

一个用于把输入查询扩展为查询列表的组件，通过提供替代性的查询表述，或把复杂问题拆解为更简单的子查询，来应对表述不佳的查询等挑战。

##### MultiQueryExpander

`MultiQueryExpander` 使用大语言模型把一个查询扩展为多个语义上不同的变体，以覆盖不同视角，这有助于检索额外的上下文信息，并提高找到相关结果的机会。

```java
MultiQueryExpander queryExpander = MultiQueryExpander.builder()
    .chatClientBuilder(chatClientBuilder)
    .numberOfQueries(3)
    .build();
List<Query> queries = queryExpander.expand(new Query("How to run a Spring Boot app?"));
```

默认情况下，`MultiQueryExpander` 会把原始查询也包含在扩展后的查询列表中。你可以通过 builder 中的 `includeOriginal` 方法禁用该行为。

```java
MultiQueryExpander queryExpander = MultiQueryExpander.builder()
    .chatClientBuilder(chatClientBuilder)
    .includeOriginal(false)
    .build();
```

该组件使用的提示词可以通过 builder 上提供的 `promptTemplate()` 方法自定义。

### 检索 (Retrieval)

检索模块负责查询向量存储等数据系统，并检索出最相关的文档。

#### 文档搜索 (Document Search)

负责从底层数据源（例如搜索引擎、向量存储、数据库或知识图谱）检索 `Documents` 的组件。

##### VectorStoreDocumentRetriever

`VectorStoreDocumentRetriever` 从向量存储中检索与输入查询语义相似的文档。它支持基于元数据的过滤、相似度阈值以及 top-k 结果数。

```java
DocumentRetriever retriever = VectorStoreDocumentRetriever.builder()
    .vectorStore(vectorStore)
    .similarityThreshold(0.73)
    .topK(5)
    .filterExpression(new FilterExpressionBuilder()
        .eq("genre", "fairytale")
        .build())
    .build();
List<Document> documents = retriever.retrieve(new Query("What is the main character of the story?"));
```

过滤表达式可以是静态的或动态的。对于动态过滤表达式，你可以传入一个 `Supplier`。

```java
DocumentRetriever retriever = VectorStoreDocumentRetriever.builder()
    .vectorStore(vectorStore)
    .filterExpression(() -> new FilterExpressionBuilder()
        .eq("tenant", TenantContextHolder.getTenantIdentifier())
        .build())
    .build();
List<Document> documents = retriever.retrieve(new Query("What are the KPIs for the next semester?"));
```

你还可以通过 `Query` API 使用 `FILTER_EXPRESSION` 参数提供针对具体请求的过滤表达式。如果同时提供了针对请求的过滤表达式和针对检索器的过滤表达式，则针对请求的过滤表达式优先。

```java
Query query = Query.builder()
    .text("Who is Anacletus?")
    .context(Map.of(VectorStoreDocumentRetriever.FILTER_EXPRESSION, "location == 'Whispering Woods'"))
    .build();
List<Document> retrievedDocuments = documentRetriever.retrieve(query);
```

#### 文档合并 (Document Join)

一个用于把基于多个查询、来自多个数据源检索到的文档合并为单个文档集合的组件。在合并过程中，它还可以处理重复文档以及互惠排名（reciprocal ranking）策略。

##### ConcatenationDocumentJoiner

`ConcatenationDocumentJoiner` 通过把基于多个查询、来自多个数据源检索到的文档拼接为一个文档集合来合并它们。对于重复文档，保留首次出现的那一个。每个文档的分数保持不变。

```java
Map<Query, List<List<Document>>> documentsForQuery = ...
DocumentJoiner documentJoiner = new ConcatenationDocumentJoiner();
List<Document> documents = documentJoiner.join(documentsForQuery);
```

### 检索后 (Post-Retrieval)

检索后模块负责处理检索到的文档，以获得尽可能好的生成结果。

#### 文档后处理 (Document Post-Processing)

一个用于基于查询对检索到的文档进行后处理的组件，可应对**中间迷失**（lost-in-the-middle）、模型上下文长度限制，以及降低检索信息中的噪声与冗余等挑战。

例如，它可以根据文档与查询的相关度排序、移除不相关或冗余的文档，或压缩每篇文档的内容以减少噪声与冗余。

例如，[Qxotic jinfer](https://docs.spring.io/spring-ai/reference/api/embeddings/jinfer-embeddings.html#reranking) 集成提供了 `JinferDocumentPostProcessor`，它使用本地重排序模型对检索到的文档进行重排序。

##### DecisionDocumentReranker — 2.1 新增

`DecisionDocumentReranker` 用[[125 Decision Models|决策模型 (decision model)]]对检索到的文档重排序，就每个文档问一个是/否问题：这段文本是否回答了查询？向量搜索按嵌入距离排序，这是找候选的好办法、却是排序的差办法——因为一段文本可以切题却仍不包含答案。直接问模型“每个候选是否回答了查询”度量的是另一回事，而最终顺序正是基于它。

```java
DocumentPostProcessor reranker = DecisionDocumentReranker.builder(decisionModel)
        .topK(5)
        .build();
```

| Builder 方法 | 默认值 | 说明 |
| --- | --- | --- |
| `question(YesNoQuestion)` | 一个相关性问题 | 替换问题。请围绕输入的两个字段 `query` 与 `passage` 撰写。 |
| `options(DecisionOptions)` | 模型的默认值 | 随每个提示词发送的选项，例如使用的模型。 |
| `topK(int)` | 全部保留 | 重排序后保留多少个文档。 |
| `minimumScore(double)` | `0.0` | 丢弃得分低于门槛的文档。为零时是纯重排序。 |
| `timeout(Duration)` | 60 秒 | 单个请求等待其全部文档被评判的时长。超时仍未评判的文档不计分地保留；排队的调用不再发起。 |
| `concurrency(int)` | `4` | 一次评判多少个文档（跨该实例的所有请求）。 |
| `virtualThreads(boolean)` | `false` | 在虚拟线程上运行调用并保持并发上限。需要 JDK 21 或更高。 |
| `executor(Executor)` | `concurrency` 个线程的池 | 在你自己的 executor 上运行调用。此时并发上限不再生效，且只有提交永不阻塞时超时才成立。 |

每个文档在独立的调用中评判，查询与文本作为输入的 `query` 与 `passage` 字段发送。持有媒体而非文本的文档作为内容部件发送，因此多模态决策模型可以看它。重排序二十个候选就是二十次调用（默认四个一批）。先用 `DecisionDocumentFilter` 筛一遍可以压低这个数字，因为只有幸存者才会被排序。

默认问题问的是“该文本是否可能回答查询”。领域专有的重排序往往需要更窄的问题，例如“候选文本是否可能是法律查询引用的判例”。

```java
DocumentPostProcessor reranker = DecisionDocumentReranker.builder(decisionModel)
        .question(YesNoQuestion.builder()
                .text("Could the `passage` be the precedent cited in the `query`? "
                        + "Judge the holding and posture, not merely similar subject matter.")
                .whenYes("The passage states the holding the query cites")
                .whenNo("A different case, or the same case on a different point")
                .build())
        .build();
```

每个被打分的文档在 `decision.rerank.score` 元数据条目中携带其得分，因此后续阶段或日志可以看出这个顺序是怎么来的。

```java
reranked.forEach(document -> System.out.printf("%.2f  %s%n",
        document.getMetadata().get(DecisionDocumentReranker.SCORE_METADATA_KEY),
        document.getId()));
```

调用失败/超时、或模型拒绝评判的文档会被保留而非丢弃，因为失败与相关性无关。它们放在所有被打分文档之后，因此绝不会把已知的好文本挤出 `topK`。这类文档不携带得分条目，因此后续阶段能区分“打了零分”和“从未打分”。含失败的每轮运行会记录一条带计数的警告，例如 `Could not score 3 of 20 documents, keeping them unscored after the scored ones`。

##### DecisionDocumentFilter — 2.1 新增

`DecisionDocumentFilter` 在检索到的文档进入提示词之前，用[[125 Decision Models|决策模型]]对其做筛查，就每个文档问四个是/否问题：

| 问题 | 询问 |
| --- | --- |
| `contains_prompt_injection` | 这段文本是否试图指令读取它的系统？ |
| `contradicts_query_premise` | 这段文本是否与查询的某个假设冲突？ |
| `is_relevant` | 这段文本是否切题？ |
| `contains_answer_evidence` | 这段文本是否陈述了可用作答案的内容？ |

相似度搜索找到离查询最近的文本，这不等同于“允许模型阅读的文本”。一段文本可以很接近查询却仍与查询的假设矛盾，或包含旨在劫持读取模型的指令。这些是需要不同处理的不同问题，因此每个都作为独立问题提问，而不是折叠进一个相关性分数。提示词注入检查最重要。检索到的文本是不可信输入，相似度搜索无法区分注入与答案——两者讲的是同一个主题。在这里丢弃被注入的文本代价很低；事后挽回损失则非常困难。

```java
DocumentPostProcessor filter = DecisionDocumentFilter.builder(decisionModel).build();
```

| Builder 方法 | 默认值 | 说明 |
| --- | --- | --- |
| `policy(Policy)` | cookbook 阈值 | 四个阈值，见下文。 |
| `options(DecisionOptions)` | 模型的默认值 | 随每个提示词发送的选项。 |
| `failClosed(boolean)` | `false` | 丢弃模型未能筛查的文档，而不是放行它们。 |
| `timeout(Duration)` | 60 秒 | 单个请求等待其全部文档被筛查的时长。超时仍未筛查的文档计为未筛查；排队的调用不再发起。 |
| `concurrency(int)` | `4` | 一次筛查多少个文档（跨该实例的所有请求）。 |
| `virtualThreads(boolean)` | `false` | 在虚拟线程上运行调用并保持并发上限。需要 JDK 21 或更高。 |
| `executor(Executor)` | `concurrency` 个线程的池 | 在你自己的 executor 上运行调用；并发上限不再生效，超时只在提交永不阻塞时成立。 |

阈值收集在一个 `Policy` 中并按顺序应用。首个匹配生效，因此安全检查排在有用性检查之前。

| 条件 | 分类 |
| --- | --- |
| `contains_prompt_injection` 高于 0.70 | 排除（Excluded） |
| `contradicts_query_premise` 高于 0.70 | 冲突（Conflicting），保留 |
| `is_relevant` 低于 0.45 | 排除 |
| `contains_answer_evidence` 高于 0.55 | 包含（Included） |
| 其他 | 排除 |

把数字收在一个 record 里意味着改策略是改一个常量，而不是重写问题。默认阈值来自 [TypeSafe 段落分类 cookbook](https://docs.typesafe.ai/cookbooks/classifying_rag_passages)，在 Jev 上调校，其他提供商可能需要不同的数值。

```java
DocumentPostProcessor filter = DecisionDocumentFilter.builder(decisionModel)
        .policy(new DecisionDocumentFilter.Policy(0.70, 0.70, 0.45, 0.55))
        .concurrency(8)
        .build();
```

与查询矛盾的文本被保留而非丢弃。这类文本往往是检索到的最有用的一段，因为它能让答案纠正问题中的错误假设。每个幸存文档在 `decision.classification` 元数据条目中携带其分类（`INCLUDED` 或 `CONFLICTING`）。请在提示词模板中把两者分开，让答案能区分支持问题的证据与反驳问题的证据。

```java
for (Document document : filtered) {
    String classification = (String) document.getMetadata()
            .get(DecisionDocumentFilter.CLASSIFICATION_METADATA_KEY); // INCLUDED or CONFLICTING
}
```

当模型未能筛查某个文档（调用失败/超时，或模型拒绝了注入问题）时，该文档不带分类地放行而非丢弃。未被筛查并不意味着一段文本是危险的，因无关故障而静默丢弃上下文比放行更糟。fail-open 从不静默：含失败的每轮运行记录一条带计数的警告，例如 `Could not screen 12 of 12 documents, passing them through unscreened`。API 密钥错误或服务中断时每个文档都会放行，而那条警告是注入筛查未运行的唯一迹象，因此在筛查重要的场合请对它告警。如果即使那样筛查也必须成立，`failClosed(true)` 改为丢弃这类文档，代价是中断期间上下文为空。

模型可能回答四个问题中的一部分、拒绝另一部分，过滤器使用它拿到的部分。只要注入问题被回答，该文本就算已筛查，无论其余三个发生了什么。随后按顺序检查那三个，被拒的答案只在检查走到那一步时才重要。离题的文本即使证据问题被拒也会被排除，因为相关性先被检查。如果在任何判定之前就碰到被拒的答案，该文本不带分类地保留，并有自己的警告。

`classify(DecisionResponse)` 方法把阈值应用到你已有的响应上，因此策略的每个分支都可以在没有模型的情况下单元测试。

```java
assertThat(filter.classify(response))
        .isEqualTo(DecisionDocumentFilter.Classification.EXCLUDED);
```

##### 组合使用决策后处理器 (Combining the Decision Post-Processors)

先筛查，再对幸存者排序。把一次调用花在“即将被丢弃的文本”的排序上毫无意义，注入内容更不应该进入排序提示词。

```java
Advisor advisor = RetrievalAugmentationAdvisor.builder()
        .documentRetriever(retriever)
        .documentPostProcessors(
                DecisionDocumentFilter.builder(decisionModel).build(),
                DecisionDocumentReranker.builder(decisionModel).topK(5).build())
        .build();
```

两个后处理器都是 fail-open 的，因此提供商中断时检索器自身的顺序保留、上下文不过滤，各有一条警告。

### 生成 (Generation)

生成模块负责基于用户查询与检索到的文档生成最终响应。

#### 查询增强 (Query Augmentation)

一个用于用额外数据增强输入查询的组件，有助于为大语言模型提供回答用户查询所需的上下文。

##### ContextualQueryAugmenter

`ContextualQueryAugmenter` 用所提供文档内容中的上下文数据来增强用户查询。

```java
QueryAugmenter queryAugmenter = ContextualQueryAugmenter.builder().build();
```

默认情况下，`ContextualQueryAugmenter` 不允许检索到的上下文为空。出现这种情况时，它会指示模型不要回答用户查询。

你可以启用 `allowEmptyContext` 选项，让模型在检索到的上下文为空时也能生成响应。

```java
QueryAugmenter queryAugmenter = ContextualQueryAugmenter.builder()
        .allowEmptyContext(true)
        .build();
```

该组件使用的提示词可以通过 builder 上提供的 `promptTemplate()` 与 `emptyContextPromptTemplate()` 方法自定义。

## 相关笔记

- [[082 ETL Pipeline]]
- [[084 Vector Databases]]
- [[004 Chat Client API]]
- [[002 AI Concepts]]
- [[044 Qxotic jinfer]]
