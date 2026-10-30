---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs.html
status: 已完成
---

# 向量数据库总览 (Vector Databases)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs.html（Spring AI 2.0.2 Reference）

向量数据库（Vector Database）是一种专用类型的数据库，在 AI 应用中扮演着不可或缺的角色。

在向量数据库中，查询方式与传统关系型数据库不同。它们执行的不是精确匹配，而是相似度搜索（similarity search）。当给定一个向量作为查询时，向量数据库会返回与该查询向量“相似”的向量。关于这种相似度在高层次上如何计算，详见[理解向量相似度](https://docs.spring.io/spring-ai/reference/api/vectordbs/understand-vectordbs.html#vectordbs-similarity)。

向量数据库用于把你的数据与 AI 模型集成起来。使用它的第一步是把数据加载到向量数据库中。之后，当要用户查询发送给 AI 模型时，会先检索出一组相似的文档。这些文档随后作为用户问题的上下文，与用户查询一起发送给 AI 模型。这种技术称为[[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)|检索增强生成（RAG）]]。

以下各节介绍 Spring AI 用于适配多种向量数据库实现的接口，以及一些高层次的使用示例。最后一节旨在揭开向量数据库中相似度搜索底层方法的神秘面纱。

## API 概览 (API Overview)

本节是 Spring AI 框架中 `VectorStore` 接口及其相关类的使用指南。

Spring AI 通过 `VectorStore` 接口及其只读对等接口 `VectorStoreRetriever`，提供了一套用于与向量数据库交互的抽象 API。

### VectorStoreRetriever 接口 (VectorStoreRetriever Interface)

Spring AI 提供了一个只读接口 `VectorStoreRetriever`，它仅暴露文档检索功能：

```java
@FunctionalInterface
public interface VectorStoreRetriever {

    List<Document> similaritySearch(SearchRequest request);

    default List<Document> similaritySearch(String query) {
        return this.similaritySearch(SearchRequest.builder().query(query).build());
    }
}
```

这个函数式接口面向的用例是：你只需要从向量存储中检索文档，而不执行任何变更操作。它遵循最小权限原则，只暴露文档检索所必需的功能。

### VectorStore 接口 (VectorStore Interface)

`VectorStore` 接口继承 `VectorStoreRetriever`，并增加了变更能力：

```java
public interface VectorStore extends DocumentWriter, VectorStoreRetriever {

    default String getName() {
		return this.getClass().getSimpleName();
	}

    void add(List<Document> documents);

    void delete(List<String> idList);

    void delete(Filter.Expression filterExpression);

    default void delete(String filterExpression) { ... }

    default <T> Optional<T> getNativeClient() {
		return Optional.empty();
	}
}
```

`VectorStore` 接口同时组合了读操作与写操作，允许你向向量数据库中添加、删除和搜索文档。

### SearchRequest 构建器 (SearchRequest Builder)

```java
public class SearchRequest {

	public static final double SIMILARITY_THRESHOLD_ACCEPT_ALL = 0.0;

	public static final int DEFAULT_TOP_K = 4;

	private String query = "";

	private int topK = DEFAULT_TOP_K;

	private double similarityThreshold = SIMILARITY_THRESHOLD_ACCEPT_ALL;

	@Nullable
	private Filter.Expression filterExpression;

    public static Builder from(SearchRequest originalSearchRequest) {
		return builder().query(originalSearchRequest.getQuery())
			.topK(originalSearchRequest.getTopK())
			.similarityThreshold(originalSearchRequest.getSimilarityThreshold())
			.filterExpression(originalSearchRequest.getFilterExpression());
	}

	public static class Builder {

		private final SearchRequest searchRequest = new SearchRequest();

		public Builder query(String query) {
			Assert.notNull(query, "Query can not be null.");
			this.searchRequest.query = query;
			return this;
		}

		public Builder topK(int topK) {
			Assert.isTrue(topK >= 0, "TopK should be positive.");
			this.searchRequest.topK = topK;
			return this;
		}

		public Builder similarityThreshold(double threshold) {
			Assert.isTrue(threshold >= 0 && threshold <= 1, "Similarity threshold must be in [0,1] range.");
			this.searchRequest.similarityThreshold = threshold;
			return this;
		}

		public Builder similarityThresholdAll() {
			this.searchRequest.similarityThreshold = 0.0;
			return this;
		}

		public Builder filterExpression(@Nullable Filter.Expression expression) {
			this.searchRequest.filterExpression = expression;
			return this;
		}

		public Builder filterExpression(@Nullable String textExpression) {
			this.searchRequest.filterExpression = (textExpression != null)
					? new FilterExpressionTextParser().parse(textExpression) : null;
			return this;
		}

		public SearchRequest build() {
			return this.searchRequest;
		}

	}

	public String getQuery() {...}
	public int getTopK() {...}
	public double getSimilarityThreshold() {...}
	public Filter.Expression getFilterExpression() {...}
}

```

要向向量数据库插入数据，请把它封装在 `Document` 对象中。`Document` 类封装来自数据源（如 PDF 或 Word 文档）的内容，包含以字符串表示的文本，还包含键值对形式的元数据，其中包括文件名等细节。

插入向量数据库时，文本内容会使用向量嵌入模型（embedding model）转换为数值数组，即 `float[]`，称为向量嵌入（vector embeddings）。诸如 [Word2Vec](https://en.wikipedia.org/wiki/Word2vec)、[GLoVE](https://en.wikipedia.org/wiki/GloVe_(machine_learning))、[BERT](https://en.wikipedia.org/wiki/BERT_(language_model)) 或 OpenAI 的 `text-embedding-ada-002` 等嵌入模型，用于把单词、句子或段落转换为这些向量嵌入。

向量数据库的职责是存储这些嵌入并支持对它们进行相似度搜索，它本身并不生成嵌入。要创建向量嵌入，应使用 `EmbeddingModel`。

接口中的 `similaritySearch` 方法允许检索与给定查询字符串相似的文档。这些方法可以通过以下参数进行微调：

* `k`：一个整数，指定要返回的相似文档的最大数量。这通常称为“top K”搜索，或“K 近邻”（KNN）。
* `threshold`：一个 0 到 1 之间的双精度值，值越接近 1 表示相似度越高。默认情况下，如果你设置阈值为 0.75，那么只有相似度高于该值的文档才会被返回。
* `Filter.Expression`：用于传入流畅式 DSL（领域特定语言）表达式的类，其作用类似于 SQL 中的 `where` 子句，但它仅作用于 `Document` 的元数据键值对。
* `filterExpression`：基于 ANTLR4 的外部 DSL，接受字符串形式的过滤表达式。例如，对于 `country`、`year`、`isActive` 这样的元数据键，可以使用类似下面的表达式：`country == 'UK' && year >= 2020 && isActive == true.`

关于 `Filter.Expression` 的更多信息，见[元数据过滤器](#元数据过滤器-metadata-filters)一节。

## 模式初始化 (Schema Initialization)

有些向量存储需要在投入使用前初始化其后端模式（schema）。默认情况下，它不会为你自动初始化。你必须显式启用：传入适当的构造器参数（布尔值），或者在使用 Spring Boot 时，在 `application.properties` 或 `application.yml` 中把相应的 `initialize-schema` 属性设置为 `true`。具体属性名请查看你所用向量存储的文档。

## 批处理策略 (Batching Strategy)

使用向量存储时，往往需要对大量文档执行嵌入。虽然一次性调用嵌入所有文档看起来很简单，但这种做法可能带来问题。嵌入模型以 token 为单位处理文本，并且有最大 token 限制，通常称为上下文窗口大小（context window size）。该限制约束了单次嵌入请求所能处理的文本量。试图在一次调用中嵌入过多 token，可能导致错误或嵌入被截断。

为应对 token 限制，Spring AI 实现了批处理策略（batching strategy）。该策略把大批文档拆分为能够适配嵌入模型最大上下文窗口的较小批次。批处理不仅解决了 token 限制问题，还能提升性能并更高效地利用 API 速率限制。

Spring AI 通过 `BatchingStrategy` 接口提供该功能，它允许根据文档的 token 数将其按子批次处理。

核心 `BatchingStrategy` 接口定义如下：

```java
public interface BatchingStrategy {
    List<List<Document>> batch(List<Document> documents);
}
```

该接口定义了单一方法 `batch`，它接收文档列表并返回文档批次列表。

### 默认实现 (Default Implementation)

Spring AI 提供了一个名为 `TokenCountBatchingStrategy` 的默认实现。该策略根据文档的 token 数进行分批，确保每个批次不超过计算得出的最大输入 token 数。

`TokenCountBatchingStrategy` 的关键特性：

1. 以 [OpenAI 的最大输入 token 数](https://platform.openai.com/docs/guides/embeddings/embedding-models)（8191）作为默认上限。
2. 包含一个预留百分比（默认 10%），为潜在开销提供缓冲。
3. 实际最大输入 token 数按如下公式计算：`actualMaxInputTokenCount = originalMaxInputTokenCount * (1 - RESERVE_PERCENTAGE)`

该策略会估算每个文档的 token 数，在不超出最大输入 token 数的前提下将它们分组为批次，如果单个文档超出该限制则抛出异常。

你也可以自定义 `TokenCountBatchingStrategy`，以更好地满足特定需求。这可以通过在 Spring Boot 的 `@Configuration` 类中以自定义参数创建新实例来实现。

下面是一个创建自定义 `TokenCountBatchingStrategy` Bean 的示例：

```java
@Configuration
public class EmbeddingConfig {
    @Bean
    public BatchingStrategy customTokenCountBatchingStrategy() {
        return new TokenCountBatchingStrategy(
            EncodingType.CL100K_BASE,  // Specify the encoding type
            8000,                      // Set the maximum input token count
            0.1                        // Set the reserve percentage
        );
    }
}
```

在此配置中：

1. `EncodingType.CL100K_BASE`：指定用于分词（tokenization）的编码类型。该编码类型由 `JTokkitTokenCountEstimator` 使用，以准确估算 token 数。
2. `8000`：设置最大输入 token 数。该值应小于或等于你的嵌入模型的最大上下文窗口大小。
3. `0.1`：设置预留百分比，即从最大输入 token 数中预留的 token 比例。这为处理过程中 token 数可能增长提供了缓冲。

默认情况下，该构造器使用 `Document.DEFAULT_CONTENT_FORMATTER` 进行内容格式化，使用 `MetadataMode.NONE` 处理元数据。如果你需要自定义这些参数，可以使用带额外参数的全量构造器。

定义之后，这个自定义的 `TokenCountBatchingStrategy` Bean 会被应用中的 `EmbeddingModel` 实现自动使用，替代默认策略。

`TokenCountBatchingStrategy` 内部使用 `TokenCountEstimator`（具体为 `JTokkitTokenCountEstimator`）来计算 token 数，以实现高效分批。这确保了基于指定编码类型的准确 token 估算。

此外，`TokenCountBatchingStrategy` 还提供了灵活性，允许你传入自己的 `TokenCountEstimator` 接口实现。该特性使你能够使用针对特定需求定制的 token 计数策略。例如：

```java
TokenCountEstimator customEstimator = new YourCustomTokenCountEstimator();
TokenCountBatchingStrategy strategy = new TokenCountBatchingStrategy(
		this.customEstimator,
    8000,  // maxInputTokenCount
    0.1,   // reservePercentage
    Document.DEFAULT_CONTENT_FORMATTER,
    MetadataMode.NONE
);
```

### 配合自动截断使用 (Working with Auto-Truncation)

某些嵌入模型（例如 Vertex AI 文本嵌入）支持 `auto_truncate` 特性。启用后，模型会静默截断超过最大长度的文本输入并继续处理；禁用时，对于过大的输入会抛出明确的错误。

在配合批处理策略使用自动截断时，你必须把批处理策略的输入 token 数配置得远高于模型的实际最大值。这样可以避免批处理策略因大文档而抛出异常，让嵌入模型在内部处理截断。

#### 自动截断的配置 (Configuration for Auto-Truncation)

启用自动截断时，请把批处理策略的最大输入 token 数设置得远高于模型的实际限制。这样可以避免批处理策略因大文档而抛出异常，让嵌入模型在内部处理截断。

下面是一个使用 Vertex AI 配合自动截断、并自定义 `BatchingStrategy` 后在 `PgVectorStore` 中使用的配置示例：

```java
@Configuration
public class AutoTruncationEmbeddingConfig {

    @Bean
    public VertexAiTextEmbeddingModel vertexAiEmbeddingModel(
            VertexAiEmbeddingConnectionDetails connectionDetails) {

        VertexAiTextEmbeddingOptions options = VertexAiTextEmbeddingOptions.builder()
                .model(VertexAiTextEmbeddingOptions.DEFAULT_MODEL_NAME)
                .autoTruncate(true)  // Enable auto-truncation
                .build();

        return new VertexAiTextEmbeddingModel(connectionDetails, options);
    }

    @Bean
    public BatchingStrategy batchingStrategy() {
        // Only use a high token limit if auto-truncation is enabled in your embedding model.
        // Set a much higher token count than the model actually supports
        // (e.g., 132,900 when Vertex AI supports only up to 20,000)
        return new TokenCountBatchingStrategy(
                EncodingType.CL100K_BASE,
                132900,  // Artificially high limit
                0.1      // 10% reserve
        );
    }

    @Bean
    public VectorStore vectorStore(JdbcTemplate jdbcTemplate, EmbeddingModel embeddingModel, BatchingStrategy batchingStrategy) {
        return PgVectorStore.builder(jdbcTemplate, embeddingModel)
            // other properties omitted here
            .build();
    }
}
```

在此配置中：

1. 嵌入模型启用了自动截断，使其能够优雅地处理超长输入。
2. 批处理策略使用了人为设置的高 token 上限（132,900），远大于模型的实际限制（20,000）。
3. 向量存储使用了配置好的嵌入模型和自定义的 `BatchingStrategy` Bean。

#### 为什么这样做有效 (Why This Works)

这种方案之所以有效，是因为：

1. `TokenCountBatchingStrategy` 会检查是否有单个文档超出配置的最大值，若有则抛出 `IllegalArgumentException`。
2. 通过在批处理策略中设置非常高的上限，我们确保这项检查永远不会失败。
3. 超出模型限制的文档或批次会被嵌入模型的自动截断特性静默截断并处理。

#### 最佳实践 (Best Practices)

使用自动截断时：

- 把批处理策略的最大输入 token 数设为至少比模型实际限制大 5-10 倍，以避免批处理策略过早抛出异常。
- 监控日志，留意嵌入模型输出的截断警告（注意：并非所有模型都会记录截断事件）。
- 考虑静默截断对嵌入质量带来的影响。
- 用样本文档进行测试，确保截断后的嵌入仍满足你的要求。
- 为未来的维护者记录该配置，因为它属于非标准用法。

> **小心**：自动截断虽然能避免错误，但可能导致嵌入不完整。长文档末尾的重要信息可能会丢失。如果你的应用要求所有内容都被嵌入，请在嵌入前把文档拆分为更小的分块。

#### Spring Boot 自动配置 (Spring Boot Auto-Configuration)

如果你使用 Spring Boot 自动配置，必须提供一个自定义的 `BatchingStrategy` Bean 来覆盖 Spring AI 自带的默认实现：

```java
@Bean
public BatchingStrategy customBatchingStrategy() {
    // This bean will override the default BatchingStrategy
    return new TokenCountBatchingStrategy(
            EncodingType.CL100K_BASE,
            132900,  // Much higher than model's actual limit
            0.1
    );
}
```

该 Bean 一旦出现在应用上下文中，就会自动替换所有向量存储使用的默认批处理策略。

### 自定义实现 (Custom Implementation)

虽然 `TokenCountBatchingStrategy` 提供了健壮的默认实现，你仍可以定制批处理策略以满足特定需求。这可以通过 Spring Boot 的自动配置来完成。

要定制批处理策略，请在你的 Spring Boot 应用中定义一个 `BatchingStrategy` Bean：

```java
@Configuration
public class EmbeddingConfig {
    @Bean
    public BatchingStrategy customBatchingStrategy() {
        return new CustomBatchingStrategy();
    }
}
```

这个自定义的 `BatchingStrategy` 随后会被应用中的 `EmbeddingModel` 实现自动使用。

> **注意**：Spring AI 支持的向量存储都配置为使用默认的 `TokenCountBatchingStrategy`。

## VectorStore 实现 (VectorStore Implementations)

以下是 `VectorStore` 接口的可用实现：

* [[Java/Spring AI/Reference/Vector Databases/085 Azure AI Service|Azure 向量搜索]] - [Azure](https://learn.microsoft.com/en-us/azure/search/vector-search-overview) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/088 Apache Cassandra|Apache Cassandra]] - [Apache Cassandra](https://cassandra.apache.org/doc/latest/cassandra/vector-search/overview.html) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/089 Chroma|Chroma 向量存储]] - [Chroma](https://www.trychroma.com/) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/091 Elasticsearch|Elasticsearch 向量存储]] - [Elasticsearch](https://www.elastic.co/) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/092 GemFire|GemFire 向量存储]] - [GemFire](https://tanzu.vmware.com/content/blog/vmware-gemfire-vector-database-extension) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/093 MariaDB|MariaDB 向量存储]] - [MariaDB](https://mariadb.com/) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/094 Milvus|Milvus 向量存储]] - [Milvus](https://milvus.io/) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/095 MongoDB Atlas|MongoDB Atlas 向量存储]] - [MongoDB Atlas](https://www.mongodb.com/atlas/database) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/096 Neo4j|Neo4j 向量存储]] - [Neo4j](https://neo4j.com/) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/097 OpenSearch|OpenSearch 向量存储]] - [OpenSearch](https://opensearch.org/platform/search/vector-database.html) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/098 Oracle|Oracle 向量存储]] - [Oracle Database](https://docs.oracle.com/en/database/oracle/oracle-database/23/vecse/overview-ai-vector-search.html) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/099 PGVector|PgVector 存储]] - [PostgreSQL/PGVector](https://github.com/pgvector/pgvector) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/100 Pinecone|Pinecone 向量存储]] - [Pinecone](https://www.pinecone.io/) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/101 Qdrant|Qdrant 向量存储]] - [Qdrant](https://www.qdrant.tech/) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/102 Redis|Redis 向量存储]] - [Redis](https://redis.io/) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/103 Typesense|Typesense 向量存储]] - [Typesense](https://typesense.org/docs/0.24.0/api/vector-search.html) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/104 Weaviate|Weaviate 向量存储]] - [Weaviate](https://weaviate.io/) 向量存储。
* [[Java/Spring AI/Reference/Vector Databases/105 S3 Vector Store|S3 向量存储]] - [AWS S3](https://aws.amazon.com/s3/features/vectors/) 向量存储。
* [SimpleVectorStore](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-vector-store/src/main/java/org/springframework/ai/vectorstore/SimpleVectorStore.java) - 一个简单的向量存储实现，仅适用于测试目的。

> **注意**：Azure Cosmos DB 向量存储支持以外部模块形式提供，由 Azure Cosmos DB 团队维护。更多信息参见 https://azurecosmosdb.github.io/spring-ai/docs/index.html。

> **警告**：`SimpleVectorStore` 实现并非为生产环境设计，只应用于测试或演示目的。

未来版本可能会支持更多实现。

如果你有希望 Spring AI 支持的向量数据库，请在 GitHub 上提 issue，更好的做法是提交包含实现的 pull request。

每种 `VectorStore` 实现的相关信息见本章各小节。

## 示例用法 (Example Usage)

要计算向量数据库的嵌入，你需要选择与所使用的上层 AI 模型相匹配的嵌入模型。

例如，对于 OpenAI 的 ChatGPT，我们使用 `OpenAiEmbeddingModel` 和名为 `text-embedding-ada-002` 的模型。

OpenAI 的 Spring Boot 启动器自动配置会在 Spring 应用上下文中提供一个 `EmbeddingModel` 实现，以便依赖注入。

### 写入向量存储 (Writing to a Vector Store)

把数据加载到向量存储的典型用法是放在类似批处理的任务中：先把数据加载到 Spring AI 的 `Document` 类，然后调用 `VectorStore` 接口的 `add` 方法。

给定一个表示 JSON 文件（其中含有我们想加载到向量数据库的数据）的 `String` 源文件引用，我们使用 Spring AI 的 `JsonReader` 加载 JSON 中的特定字段，它会把这些字段切分成小块，然后把这些小块传给向量存储实现。`VectorStore` 实现会计算嵌入，并把 JSON 与嵌入一起存入向量数据库：

```java
@Autowired
VectorStore vectorStore;

void load(String sourceFile) {
    JsonReader jsonReader = new JsonReader(new FileSystemResource(sourceFile),
            "price", "name", "shortDescription", "description", "tags");
    List<Document> documents = jsonReader.get();
    this.vectorStore.add(documents);
}
```

### 从向量存储读取 (Reading from a Vector Store)

之后，当用户问题被传入 AI 模型时，会执行相似度搜索以检索相似文档，然后这些文档被“塞入”提示词中，作为用户问题的上下文。

对于只读操作，你可以使用 `VectorStore` 接口，也可以使用职责更聚焦的 `VectorStoreRetriever` 接口：

```java
@Autowired
VectorStoreRetriever retriever; // Could also use VectorStore here

String question = "<question from user>";
List<Document> similarDocuments = retriever.similaritySearch(question);

// Or with more specific search parameters
SearchRequest request = SearchRequest.builder()
    .query(question)
    .topK(5)                       // Return top 5 results
    .similarityThreshold(0.7)      // Only return results with similarity score >= 0.7
    .build();

List<Document> filteredDocuments = retriever.similaritySearch(request);
```

还可以向 `similaritySearch` 方法传入额外选项，用于定义返回多少篇文档以及相似度搜索的阈值。

### 读写操作分离 (Separation of Read and Write Operations)

使用分离的接口可以清晰地界定哪些组件需要写权限、哪些只需要读权限：

```java
// Write operations in a service that needs full access
@Service
class DocumentIndexer {
    private final VectorStore vectorStore;

    DocumentIndexer(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    public void indexDocuments(List<Document> documents) {
        vectorStore.add(documents);
    }
}

// Read-only operations in a service that only needs retrieval
@Service
class DocumentRetriever {
    private final VectorStoreRetriever retriever;

    DocumentRetriever(VectorStoreRetriever retriever) {
        this.retriever = retriever;
    }

    public List<Document> findSimilar(String query) {
        return retriever.similaritySearch(query);
    }
}
```

这种关注点分离通过把变更操作的访问权限限制为只授予真正需要它的组件，有助于构建更易维护、更安全的应用。

## 使用 VectorStoreRetriever 执行检索操作 (Retrieval Operations with VectorStoreRetriever)

`VectorStoreRetriever` 接口提供向量存储的只读视图，仅暴露相似度搜索功能。它遵循最小权限原则，在 RAG（检索增强生成）应用中尤其有用——这类场景下你只需要检索文档，而不需要修改底层数据。

### 使用 VectorStoreRetriever 的好处 (Benefits of Using VectorStoreRetriever)

1. **关注点分离**：清晰地把读操作与写操作分开。
2. **接口隔离**：只需要检索功能的客户端不会接触到变更方法。
3. **函数式接口**：对于简单用例，可以用 lambda 表达式或方法引用来实现。
4. **减少依赖**：只需要执行搜索的组件无需依赖完整的 `VectorStore` 接口。

### 示例用法 (Example Usage)

当你只需要执行相似度搜索时，可以直接使用 `VectorStoreRetriever`：

```java
@Service
public class DocumentRetrievalService {

    private final VectorStoreRetriever retriever;

    public DocumentRetrievalService(VectorStoreRetriever retriever) {
        this.retriever = retriever;
    }

    public List<Document> findSimilarDocuments(String query) {
        return retriever.similaritySearch(query);
    }

    public List<Document> findSimilarDocumentsWithFilters(String query, String country) {
        SearchRequest request = SearchRequest.builder()
            .query(query)
            .topK(5)
            .filterExpression("country == '" + country + "'")
            .build();

        return retriever.similaritySearch(request);
    }
}
```

在这个示例中，服务只依赖 `VectorStoreRetriever` 接口，从而明确表示它只执行检索操作，不会修改向量存储。

### 与 RAG 应用集成 (Integration with RAG Applications)

`VectorStoreRetriever` 接口在 RAG 应用中特别有用，因为这类场景需要检索相关文档来为 AI 模型提供上下文：

```java
@Service
public class RagService {

    private final VectorStoreRetriever retriever;
    private final ChatModel chatModel;

    public RagService(VectorStoreRetriever retriever, ChatModel chatModel) {
        this.retriever = retriever;
        this.chatModel = chatModel;
    }

    public String generateResponse(String userQuery) {
        // Retrieve relevant documents
        List<Document> relevantDocs = retriever.similaritySearch(userQuery);

        // Extract content from documents to use as context
        String context = relevantDocs.stream()
            .map(Document::getContent)
            .collect(Collectors.joining("\n\n"));

        // Generate response using the retrieved context
        String prompt = "Context information:\n" + context + "\n\nUser query: " + userQuery;
        return chatModel.generate(prompt);
    }
}
```

这种模式让 RAG 应用中的检索组件与生成组件实现了清晰分离。

## 元数据过滤器 (Metadata Filters)

本节介绍你可以用于查询结果的各种过滤器。

### 过滤字符串 (Filter String)

你可以把类似 SQL 的过滤表达式作为 `String` 传给某个 `similaritySearch` 重载方法。

请看以下示例：

* `"country == 'BG'"`
* `"genre == 'drama' && year >= 2020"`
* `"genre in ['comedy', 'documentary', 'drama']"`

### Filter.Expression

你可以使用提供流畅式 API 的 `FilterExpressionBuilder` 创建 `Filter.Expression` 实例。一个简单示例如下：

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();
Expression expression = this.b.eq("country", "BG").build();
```

你可以使用以下运算符构建复杂的表达式：

```text
EQUALS: '=='
MINUS : '-'
PLUS: '+'
GT: '>'
GE: '>='
LT: '<'
LE: '<='
NE: '!='
```

你可以使用以下运算符组合表达式：

```text
AND: 'AND' | 'and' | '&&';
OR: 'OR' | 'or' | '||';
```

考虑以下示例：

```java
Expression exp = b.and(b.eq("genre", "drama"), b.gte("year", 2020)).build();
```

你还可以使用以下运算符：

```text
IN: 'IN' | 'in';
NIN: 'NIN' | 'nin';
NOT: 'NOT' | 'not';
```

考虑以下示例：

```java
Expression exp = b.and(b.in("genre", "drama", "documentary"), b.not(b.lt("year", 2020))).build();
```

你还可以使用以下运算符：

```text
IS: 'IS' | 'is';
NULL: 'NULL' | 'null';
NOT NULL: 'NOT NULL' | 'not null';
```

考虑以下示例：

```java
Expression exp = b.and(b.isNull("year")).build();
Expression exp = b.and(b.isNotNull("year")).build();
```

> **注意**：`IS NULL` 和 `IS NOT NULL` 尚未在所有向量存储中实现。

### 对共享索引进行分区 (Partitioning a Shared Index)

单个向量存储常常被许多逻辑文档组共享——例如，一个索引同时保存多个客户、项目或知识库的内容。`VectorStore` 作用于整个索引，并根据相似度和你提供的过滤器返回或移除文档，因此过滤表达式就是选择你想要处理的那个分组的手段。

做法是：写入时为每个文档打上标识其分组的元数据标记，然后在搜索和删除时应用相匹配的过滤器：

```java
// When writing, record the group the document belongs to.
Document document = new Document(content, Map.of("group", groupId));
vectorStore.add(List.of(document));

// When searching, select documents from that group.
List<Document> results = vectorStore.similaritySearch(SearchRequest.builder()
    .query(query)
    .filterExpression("group == '" + groupId + "'")
    .build());

// When deleting by filter, target the same group.
Filter.Expression scoped = new FilterExpressionBuilder().eq("group", groupId).build();
vectorStore.delete(scoped);
```

以下几条实践可以让各组保持清晰隔离：

* 在写入时就把标识元数据添加到每个文档，这样后续始终可以基于它过滤。
* 在搜索和删除时一致地应用相应过滤器，使操作只影响预期的分组。

## 从向量存储删除文档 (Deleting Documents from Vector Store)

向量存储接口提供了多种删除文档的方法，允许你按特定文档 ID 或使用过滤表达式来移除数据。

### 按文档 ID 删除 (Delete by Document IDs)

最简单的删除方式就是提供文档 ID 列表：

```java
void delete(List<String> idList);
```

该方法会移除所有 ID 与所提供列表中某项匹配的文档。如果列表中有某个 ID 在存储中不存在，它会被忽略。

**示例用法**

```java
// Create and add document
Document document = new Document("The World is Big",
    Map.of("country", "Netherlands"));
vectorStore.add(List.of(document));

// Delete document by ID
vectorStore.delete(List.of(document.getId()));
```

### 按过滤表达式删除 (Delete by Filter Expression)

对于更复杂的删除条件，你可以使用过滤表达式：

```java
void delete(Filter.Expression filterExpression);
```

该方法接受一个 `Filter.Expression` 对象，它定义应删除哪些文档的条件。当你需要根据文档的元数据属性删除文档时，它特别有用。

**示例用法**

```java
// Create test documents with different metadata
Document bgDocument = new Document("The World is Big",
    Map.of("country", "Bulgaria"));
Document nlDocument = new Document("The World is Big",
    Map.of("country", "Netherlands"));

// Add documents to the store
vectorStore.add(List.of(bgDocument, nlDocument));

// Delete documents from Bulgaria using filter expression
Filter.Expression filterExpression = new Filter.Expression(
    Filter.ExpressionType.EQ,
    new Filter.Key("country"),
    new Filter.Value("Bulgaria")
);
vectorStore.delete(filterExpression);

// Verify deletion with search
SearchRequest request = SearchRequest.builder()
    .query("World")
    .filterExpression("country == 'Bulgaria'")
    .build();
List<Document> results = vectorStore.similaritySearch(request);
// results will be empty as Bulgarian document was deleted
```

### 按字符串过滤表达式删除 (Delete by String Filter Expression)

为方便起见，你也可以使用基于字符串的过滤表达式删除文档：

```java
void delete(String filterExpression);
```

该方法会在内部把提供的字符串过滤器转换为 `Filter.Expression` 对象。当你以字符串形式持有过滤条件时，它很有用。

**示例用法**

```java
// Create and add documents
Document bgDocument = new Document("The World is Big",
    Map.of("country", "Bulgaria"));
Document nlDocument = new Document("The World is Big",
    Map.of("country", "Netherlands"));
vectorStore.add(List.of(bgDocument, nlDocument));

// Delete Bulgarian documents using string filter
vectorStore.delete("country == 'Bulgaria'");

// Verify remaining documents
SearchRequest request = SearchRequest.builder()
    .query("World")
    .topK(5)
    .build();
List<Document> results = vectorStore.similaritySearch(request);
// results will only contain the Netherlands document
```

### 调用删除 API 时的错误处理 (Error Handling When Calling the Delete API)

所有删除方法在出错时都可能抛出异常：

最佳实践是把删除操作包裹在 try-catch 块中：

**示例用法**

```java
try {
    vectorStore.delete("country == 'Bulgaria'");
}
catch (Exception  e) {
    logger.error("Invalid filter expression", e);
}
```

### 文档版本管理用例 (Document Versioning Use Case)

一个常见场景是管理文档版本：你需要在移除旧版本的同时上传新版本。下面展示如何使用过滤表达式处理这一需求：

**示例用法**

```java
// Create initial document (v1) with version metadata
Document documentV1 = new Document(
    "AI and Machine Learning Best Practices",
    Map.of(
        "docId", "AIML-001",
        "version", "1.0",
        "lastUpdated", "2024-01-01"
    )
);

// Add v1 to the vector store
vectorStore.add(List.of(documentV1));

// Create updated version (v2) of the same document
Document documentV2 = new Document(
    "AI and Machine Learning Best Practices - Updated",
    Map.of(
        "docId", "AIML-001",
        "version", "2.0",
        "lastUpdated", "2024-02-01"
    )
);

// First, delete the old version using filter expression
Filter.Expression deleteOldVersion = new Filter.Expression(
    Filter.ExpressionType.AND,
    new Filter.Expression(
        Filter.ExpressionType.EQ,
        new Filter.Key("docId"),
        new Filter.Value("AIML-001")
    ),
    new Filter.Expression(
        Filter.ExpressionType.EQ,
        new Filter.Key("version"),
        new Filter.Value("1.0")
    )
);
vectorStore.delete(deleteOldVersion);

// Add the new version
vectorStore.add(List.of(documentV2));

// Verify only v2 exists
SearchRequest request = SearchRequest.builder()
    .query("AI and Machine Learning")
    .filterExpression("docId == 'AIML-001'")
    .build();
List<Document> results = vectorStore.similaritySearch(request);
// results will contain only v2 of the document
```

你也可以用字符串过滤表达式完成同样的事情：

**示例用法**

```java
// Delete old version using string filter
vectorStore.delete("docId == 'AIML-001' AND version == '1.0'");

// Add new version
vectorStore.add(List.of(documentV2));
```

### 删除文档时的性能考量 (Performance Considerations While Deleting Documents)

* 当你确切知道要移除哪些文档时，按 ID 列表删除通常更快。
* 基于过滤器的删除可能需要扫描索引以找到匹配的文档；不过这一点因向量存储实现而异。
* 大批量删除操作应分批执行，以免压垮系统。
* 当基于文档属性删除时，考虑使用过滤表达式，而不是先收集 ID。

## 理解向量 (Understanding Vectors)

[理解向量](https://docs.spring.io/spring-ai/reference/api/vectordbs/understand-vectordbs.html)

## 相关笔记

- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)]]
- [[Java/Spring AI/Reference/082 ETL Pipeline]]
- [[Java/Spring AI/Reference/Vector Databases/085 Azure AI Service]]
- [[Java/Spring AI/Reference/Vector Databases/099 PGVector]]
- [[Java/Spring AI/Reference/Vector Databases/094 Milvus]]
