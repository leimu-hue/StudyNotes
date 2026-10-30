---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/apache-cassandra.html
status: 已完成
---

# Apache Cassandra (Apache Cassandra)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/apache-cassandra.html（Spring AI 2.0.2 Reference）

本节将引导你配置 `CassandraVectorStore`，以存储文档嵌入并执行相似度搜索。

## 什么是 Apache Cassandra？(What is Apache Cassandra?)

[Apache Cassandra®](https://cassandra.apache.org) 是一款真正的开源分布式数据库，以线性可扩展性、久经验证的容错能力和低延迟著称，是承载关键事务型数据的理想平台。

它的向量相似度搜索（VSS）基于 JVector 库，可确保一流的性能与相关性。

在 Apache Cassandra 中进行向量搜索非常简单：

```sql
SELECT content FROM table ORDER BY content_vector ANN OF query_embedding;
```

更多文档可[在此处](https://cassandra.apache.org/doc/latest/cassandra/getting-started/vector-search-quickstart.html)阅读。

该 Spring AI 向量存储既可服务于全新的 RAG 应用，也能改造并叠加在现有数据与表之上。

该存储也可用于既有数据库中的非 RAG 用例，例如语义搜索、地理位置邻近搜索等。

该存储会根据自身配置自动创建或增强模式。如果你不希望修改模式，可通过 `initializeSchema` 配置该存储。

使用 spring-boot-autoconfigure 时，遵循 Spring Boot 标准，`initializeSchema` 默认为 `false`，你必须显式启用模式创建/修改——在 `application.properties` 文件中设置 `...initialize-schema=true`。

## 什么是 JVector？(What is JVector?)

[JVector](https://github.com/jbellis/jvector) 是一个纯 Java 的嵌入式向量搜索引擎。

它相对于其他 HNSW 向量相似度搜索实现的突出之处在于：

* 算法快。JVector 使用受 DiskANN 及相关研究启发的最先进图算法，提供高召回率与低延迟。
* 实现快。JVector 使用 Panama SIMD API 加速索引构建与查询。
* 内存高效。JVector 使用乘积量化（product quantization）压缩向量，使它们能在搜索期间常驻内存。
* 磁盘感知。JVector 的磁盘布局设计为在查询时只产生最低必要的 iops。
* 并发。索引构建至少能线性扩展到 32 个线程。线程翻倍，构建时间减半。
* 增量式。你可以在构建索引的同时查询索引。添加向量与能在搜索结果中找到它之间没有延迟。
* 易于嵌入。API 的设计便于嵌入，由在生产中使用它的人打造。

## 前提条件 (Prerequisites)

1. 一个用于计算文档嵌入的 `EmbeddingModel` 实例。这通常配置为 Spring Bean。有多种可选方案：

- `Transformers Embedding` - 在本地环境中计算嵌入。默认通过 ONNX 与 all-MiniLM-L6-v2 Sentence Transformers 实现，开箱即用。
- 如果你想使用 OpenAI 的向量嵌入 - 使用 OpenAI 嵌入端点。你需要在 [OpenAI 注册](https://platform.openai.com/signup)创建账户，并在 [API Keys](https://platform.openai.com/account/api-keys) 生成 api-key token。
- 还有更多选择，参见 `Embeddings API` 文档。

2. 一个 Apache Cassandra 实例，版本从 5.0-beta1 起
   a. [DIY 快速入门](https://cassandra.apache.org/_/quickstart.html)
   b. 如需托管方案，[Astra DB](https://astra.datastax.com/) 提供了可观的免费套餐。

## 依赖 (Dependencies)

> **注意**：Spring AI 自动配置与启动器模块的 artifact 名称发生了重大变化。更多信息请参见[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

> **提示**：关于依赖管理，我们建议使用 Spring AI BOM，具体说明见[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节。

把这些依赖添加到你的项目中：

* 仅使用 Cassandra 向量存储：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-cassandra-store</artifactId>
</dependency>
```

* 或者，RAG 应用所需的一切（使用默认的 ONNX 嵌入模型）：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-cassandra</artifactId>
</dependency>
```

## 配置属性 (Configuration Properties)

你可以在 Spring Boot 配置中使用以下属性来自定义 Apache Cassandra 向量存储。

| 属性 | 默认值 |
| --- | --- |
| `spring.ai.vectorstore.cassandra.keyspace` | springframework |
| `spring.ai.vectorstore.cassandra.table` | ai_vector_store |
| `spring.ai.vectorstore.cassandra.initialize-schema` | false |
| `spring.ai.vectorstore.cassandra.index-name` | |
| `spring.ai.vectorstore.cassandra.content-column-name` | content |
| `spring.ai.vectorstore.cassandra.embedding-column-name` | embedding |
| `spring.ai.vectorstore.cassandra.fixed-thread-pool-executor-size` | 16 |

## 用法 (Usage)

### 基本用法 (Basic Usage)

以 Spring Bean 的形式创建 `CassandraVectorStore` 实例：

```java
@Bean
public VectorStore vectorStore(CqlSession session, EmbeddingModel embeddingModel) {
    return CassandraVectorStore.builder(embeddingModel)
        .session(session)
        .keyspace("my_keyspace")
        .table("my_vectors")
        .build();
}
```

拿到向量存储实例后，你就可以添加文档并执行搜索：

```java
// Add documents
vectorStore.add(List.of(
    new Document("1", "content1", Map.of("key1", "value1")),
    new Document("2", "content2", Map.of("key2", "value2"))
));

// Search with filters
List<Document> results = vectorStore.similaritySearch(
    SearchRequest.builder().query("search text")
        .topK(5)
        .similarityThreshold(0.7)
        .filterExpression("metadata.key1 == 'value1'")
        .build()
);
```

### 高级配置 (Advanced Configuration)

对于更复杂的用例，你可以在 Spring Bean 中配置额外设置：

```java
@Bean
public VectorStore vectorStore(CqlSession session, EmbeddingModel embeddingModel) {
    return CassandraVectorStore.builder(embeddingModel)
        .session(session)
        .keyspace("my_keyspace")
        .table("my_vectors")
        // Configure primary keys
        .partitionKeys(List.of(
            new SchemaColumn("id", DataTypes.TEXT),
            new SchemaColumn("category", DataTypes.TEXT)
        ))
        .clusteringKeys(List.of(
            new SchemaColumn("timestamp", DataTypes.TIMESTAMP)
        ))
        // Add metadata columns with optional indexing
        .addMetadataColumns(
            new SchemaColumn("category", DataTypes.TEXT, SchemaColumnTags.INDEXED),
            new SchemaColumn("score", DataTypes.DOUBLE)
        )
        // Customize column names
        .contentColumnName("text")
        .embeddingColumnName("vector")
        // Performance tuning
        .fixedThreadPoolExecutorSize(32)
        // Schema management
        .initializeSchema(true)
        // Custom batching strategy
        .batchingStrategy(new TokenCountBatchingStrategy())
        .build();
}
```

### 连接配置 (Connection Configuration)

配置 Cassandra 连接有两种方式：

* 使用注入的 `CqlSession`（推荐）：

```java
@Bean
public VectorStore vectorStore(CqlSession session, EmbeddingModel embeddingModel) {
    return CassandraVectorStore.builder(embeddingModel)
        .session(session)
        .keyspace("my_keyspace")
        .table("my_vectors")
        .build();
}
```

* 在 builder 中直接使用连接细节：

```java
@Bean
public VectorStore vectorStore(EmbeddingModel embeddingModel) {
    return CassandraVectorStore.builder(embeddingModel)
        .contactPoint(new InetSocketAddress("localhost", 9042))
        .localDatacenter("datacenter1")
        .keyspace("my_keyspace")
        .build();
}
```

### 元数据过滤 (Metadata Filtering)

你可以在 `CassandraVectorStore` 上使用通用的、可移植的元数据过滤器。元数据列要可被搜索，必须要么是主键，要么建立了 SAI 索引。要让非主键列建立索引，请用 `SchemaColumnTags.INDEXED` 配置该元数据列。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(
    SearchRequest.builder().query("The World")
        .topK(5)
        .filterExpression("country in ['UK', 'NL'] && year >= 2020").build());
```

或者以编程方式使用表达式 DSL：

```java
Filter.Expression f = new FilterExpressionBuilder()
    .and(
        f.in("country", "UK", "NL"), 
        f.gte("year", 2020)
    ).build();

vectorStore.similaritySearch(
    SearchRequest.builder().query("The World")
        .topK(5)
        .filterExpression(f).build());
```

这些可移植的过滤表达式会自动转换为 [CQL 查询](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/index.html)。

## 高级示例：基于 Wikipedia 数据集的向量存储 (Advanced Example: Vector Store on top of Wikipedia Dataset)

下面的示例演示如何在既有模式上使用该存储。这里我们使用 [colbert-wikipedia-data](https://github.com/datastax-labs/colbert-wikipedia-data) 项目中的模式，该项目附带完整的、已为你向量化好的 wikipedia 数据集。

首先，在 Cassandra 数据库中创建模式：

```bash
wget https://s.apache.org/colbert-wikipedia-schema-cql -O colbert-wikipedia-schema.cql
cqlsh -f colbert-wikipedia-schema.cql
```

然后用 builder 模式配置该存储：

```java
@Bean
public VectorStore vectorStore(CqlSession session, EmbeddingModel embeddingModel) {
    List<SchemaColumn> partitionColumns = List.of(
        new SchemaColumn("wiki", DataTypes.TEXT),
        new SchemaColumn("language", DataTypes.TEXT),
        new SchemaColumn("title", DataTypes.TEXT)
    );

    List<SchemaColumn> clusteringColumns = List.of(
        new SchemaColumn("chunk_no", DataTypes.INT),
        new SchemaColumn("bert_embedding_no", DataTypes.INT)
    );

    List<SchemaColumn> extraColumns = List.of(
        new SchemaColumn("revision", DataTypes.INT),
        new SchemaColumn("id", DataTypes.INT)
    );

    return CassandraVectorStore.builder()
        .session(session)
        .embeddingModel(embeddingModel)
        .keyspace("wikidata")
        .table("articles")
        .partitionKeys(partitionColumns)
        .clusteringKeys(clusteringColumns)
        .contentColumnName("body")
        .embeddingColumnName("all_minilm_l6_v2_embedding")
        .indexName("all_minilm_l6_v2_ann")
        .initializeSchema(false)
        .addMetadataColumns(extraColumns)
        .primaryKeyTranslator((List<Object> primaryKeys) -> {
            if (primaryKeys.isEmpty()) {
                return "test§¶0";
            }
            return String.format("%s§¶%s", primaryKeys.get(2), primaryKeys.get(3));
        })
        .documentIdTranslator((id) -> {
            String[] parts = id.split("§¶");
            String title = parts[0];
            int chunk_no = parts.length > 1 ? Integer.parseInt(parts[1]) : 0;
            return List.of("simplewiki", "en", title, chunk_no, 0);
        })
        .build();
}

@Bean
public EmbeddingModel embeddingModel() {
    // default is ONNX all-MiniLM-L6-v2 which is what we want
    return new TransformersEmbeddingModel();
}
```

### 加载完整的 Wikipedia 数据集 (Loading the Complete Wikipedia Dataset)

要加载完整的 wikipedia 数据集：

1. 从 https://s.apache.org/simplewiki-sstable-tar 下载 `simplewiki-sstable.tar`（这会花一些时间，文件有几十 GB）

2. 加载数据：

```bash
tar -xf simplewiki-sstable.tar -C ${CASSANDRA_DATA}/data/wikidata/articles-*/
nodetool import wikidata articles ${CASSANDRA_DATA}/data/wikidata/articles-*/
```

> **注意**：
> * 如果该表中已有数据，执行 `tar` 时请检查压缩包中的文件不会覆盖已有的 sstable。
> * `nodetool import` 的替代方案是直接重启 Cassandra。
> * 如果索引出现任何失败，它们会自动重建。

## 访问原生客户端 (Accessing the Native Client)

Cassandra 向量存储实现通过 `getNativeClient()` 方法提供对底层原生 Cassandra 客户端（`CqlSession`）的访问：

```java
CassandraVectorStore vectorStore = context.getBean(CassandraVectorStore.class);
Optional<CqlSession> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    CqlSession session = nativeClient.get();
    // Use the native client for Cassandra-specific operations
}
```

原生客户端让你可以使用 Cassandra 特有的功能与操作，这些可能并未通过 `VectorStore` 接口暴露出来。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Vector Databases/099 PGVector]]
- [[Java/Spring AI/Reference/Models/embeddings/041 ONNX Transformers]]
