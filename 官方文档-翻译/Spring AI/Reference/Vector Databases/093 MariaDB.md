---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/mariadb.html
status: 已完成
---

# MariaDB (MariaDB)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/mariadb.html（Spring AI 2.1.0 Reference）

本节将引导你配置 `MariaDBVectorStore`，以存储文档嵌入并执行相似度搜索。

[MariaDB Vector](https://mariadb.org/projects/mariadb-vector/) 是 MariaDB 11.7 的一部分，能够存储并搜索机器学习生成的嵌入。它使用向量索引提供高效的向量相似度搜索能力，同时支持余弦相似度和欧氏距离度量。

## 前提条件 (Prerequisites)

* 一个运行中的 MariaDB（11.7+）实例。有以下可选方案：
  * [Docker](https://hub.docker.com/_/mariadb) 镜像
  * [MariaDB Server](https://mariadb.org/download/)
  * [MariaDB SkySQL](https://mariadb.com/products/skysql/)
* 如有需要，一个用于 [[032 Embedding Models|EmbeddingModel]] 的 API key，以生成由 `MariaDBVectorStore` 存储的嵌入。

## 自动配置 (Auto-Configuration)

> **注意**：Spring AI 自动配置与启动器模块的 artifact 名称发生了重大变化。更多信息请参见[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 MariaDB 向量存储提供了 Spring Boot 自动配置。要启用它，请把以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-mariadb</artifactId>
</dependency>
```

或添加到 Gradle `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-mariadb'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

该向量存储实现可以为你初始化所需的模式，但你必须显式启用——在相应的构造器中指定 `initializeSchema` 布尔值，或者在 `application.properties` 文件中设置 `...initialize-schema=true`。

> **注意**：这是一项破坏性变更！在早期版本的 Spring AI 中，模式初始化是默认发生的。

此外，你还需要一个配置好的 `EmbeddingModel` Bean。更多信息参见 [[032 Embedding Models|EmbeddingModel]] 一节。

例如，要使用 [[042 OpenAI|OpenAI EmbeddingModel]]，请添加以下依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或快照仓库添加到你的构建文件中。

现在你可以在应用中自动装配 `MariaDBVectorStore`：

```java
@Autowired VectorStore vectorStore;

// ...

List<Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to MariaDB
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration Properties)

要连接 MariaDB 并使用 `MariaDBVectorStore`，你需要提供实例的访问细节。简单的配置可以通过 Spring Boot 的 `application.yml` 提供：

```yaml
spring:
  datasource:
    url: jdbc:mariadb://localhost/db
    username: myUser
    password: myPassword
  ai:
    vectorstore:
      mariadb:
        initialize-schema: true
        distance-type: COSINE
        dimensions: 1536
```

> **提示**：如果你通过 [Docker Compose](https://docs.spring.io/spring-boot/reference/features/dev-services.html#features.dev-services.docker-compose) 或 [Testcontainers](https://docs.spring.io/spring-boot/reference/features/dev-services.html#features.dev-services.testcontainers) 把 MariaDB Vector 作为 Spring Boot 开发时服务运行，则无需配置 URL、用户名和密码，因为它们由 Spring Boot 自动配置。

以 `spring.ai.vectorstore.mariadb.*` 开头的属性用于配置 `MariaDBVectorStore`：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.mariadb.initialize-schema` | 是否初始化所需模式 | `false` |
| `spring.ai.vectorstore.mariadb.distance-type` | 搜索距离类型。使用 `COSINE`（默认）或 `EUCLIDEAN`。如果向量已归一化为长度 1，可使用 `EUCLIDEAN` 以获得最佳性能。 | `COSINE` |
| `spring.ai.vectorstore.mariadb.dimensions` | 嵌入维度。如果未显式指定，将从提供的 `EmbeddingModel` 中获取维度。 | `1536` |
| `spring.ai.vectorstore.mariadb.remove-existing-vector-store-table` | 启动时删除已有的向量存储表。 | `false` |
| `spring.ai.vectorstore.mariadb.schema-name` | 向量存储模式名 | `null` |
| `spring.ai.vectorstore.mariadb.table-name` | 向量存储表名 | `vector_store` |
| `spring.ai.vectorstore.mariadb.schema-validation` | 启用模式名与表名校验，确保它们是合法且已存在的对象。 | `false` |

> **提示**：如果你配置了自定义的模式名和/或表名，请考虑通过设置 `spring.ai.vectorstore.mariadb.schema-validation=true` 启用模式校验。这可确保名称正确，并降低 SQL 注入攻击的风险。

## 手动配置 (Manual Configuration)

除了使用 Spring Boot 自动配置，你也可以手动配置 MariaDB 向量存储。为此需要把以下依赖添加到你的项目中：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>

<dependency>
    <groupId>org.mariadb.jdbc</groupId>
    <artifactId>mariadb-java-client</artifactId>
    <scope>runtime</scope>
</dependency>

<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-mariadb-store</artifactId>
</dependency>
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

然后使用 builder 模式创建 `MariaDBVectorStore` Bean：

```java
@Bean
public VectorStore vectorStore(JdbcTemplate jdbcTemplate, EmbeddingModel embeddingModel) {
    return MariaDBVectorStore.builder(jdbcTemplate, embeddingModel)
        .dimensions(1536)                      // Optional: defaults to 1536
        .distanceType(MariaDBDistanceType.COSINE) // Optional: defaults to COSINE
        .schemaName("mydb")                    // Optional: defaults to null
        .vectorTableName("custom_vectors")     // Optional: defaults to "vector_store"
        .contentFieldName("text")             // Optional: defaults to "content"
        .embeddingFieldName("embedding")      // Optional: defaults to "embedding"
        .idFieldName("doc_id")                // Optional: defaults to "id"
        .metadataFieldName("meta")           // Optional: defaults to "metadata"
        .initializeSchema(true)               // Optional: defaults to false
        .schemaValidation(true)              // Optional: defaults to false
        .removeExistingVectorStoreTable(false) // Optional: defaults to false
        .maxDocumentBatchSize(10000)         // Optional: defaults to 10000
        .build();
}

// This can be any EmbeddingModel implementation
@Bean
public EmbeddingModel embeddingModel() {
    return new OpenAiEmbeddingModel(OpenAiEmbeddingOptions.builder().apiKey(System.getenv("OPENAI_API_KEY")).build());
}
```

## 元数据过滤 (Metadata Filtering)

你可以在 MariaDB 向量存储上使用通用的、可移植的[[084 Vector Databases|元数据过滤器]]。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("The World")
        .topK(TOP_K)
        .similarityThreshold(SIMILARITY_THRESHOLD)
        .filterExpression("author in ['john', 'jill'] && article_type == 'blog'").build());
```

或者以编程方式使用 `Filter.Expression` DSL：

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();

vectorStore.similaritySearch(SearchRequest.builder()
    .query("The World")
    .topK(TOP_K)
    .similarityThreshold(SIMILARITY_THRESHOLD)
    .filterExpression(b.and(
        b.in("author", "john", "jill"),
        b.eq("article_type", "blog")).build()).build());
```

> **注意**：这些过滤表达式会自动转换为等价的 MariaDB JSON path 表达式。

## 相似度分数 (Similarity Scores)

MariaDB 向量存储会为相似度搜索返回的文档自动计算相似度分数。这些分数提供了一个归一化的度量，表示每篇文档与你的搜索查询匹配的紧密程度。

### 分数计算 (Score Calculation)

相似度分数使用公式 `score = 1.0 - distance` 计算，其中：

* Score：一个介于 `0.0` 与 `1.0` 之间的值，`1.0` 表示完全相似，`0.0` 表示不相似
* Distance：使用配置的距离类型（`COSINE` 或 `EUCLIDEAN`）计算出的原始距离值

这意味着距离越小（越相似）的文档得分越高，使结果更易于直观解读。

### 访问分数 (Accessing Scores)

你可以通过 `getScore()` 方法访问每篇文档的相似度分数：

```java
List<Document> results = vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("Spring AI")
        .topK(5)
        .build());

for (Document doc : results) {
    double score = doc.getScore();  // Value between 0.0 and 1.0
    System.out.println("Document: " + doc.getText());
    System.out.println("Similarity Score: " + score);
}
```

### 搜索结果排序 (Search Results Ordering)

搜索结果会按相似度分数降序自动排序（分数最高的在前）。这确保最相关的文档出现在结果的最前面。

### 距离元数据 (Distance Metadata)

除相似度分数外，原始距离值仍然可以在文档元数据中获取：

```java
for (Document doc : results) {
    double score = doc.getScore();
    float distance = (Float) doc.getMetadata().get("distance");

    System.out.println("Score: " + score + ", Distance: " + distance);
}
```

### 相似度阈值 (Similarity Threshold)

在搜索请求中使用相似度阈值时，请把阈值指定为分数值（`0.0` 到 `1.0`），而不是距离：

```java
List<Document> results = vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("Spring AI")
        .topK(10)
        .similarityThreshold(0.8)  // Only return documents with score >= 0.8
        .build());
```

这让阈值取值保持一致且直观——值越高意味着搜索限制越严格，只返回高度相似的文档。

## 访问原生客户端 (Accessing the Native Client)

MariaDB 向量存储实现通过 `getNativeClient()` 方法提供对底层原生 JDBC 客户端（`JdbcTemplate`）的访问：

```java
MariaDBVectorStore vectorStore = context.getBean(MariaDBVectorStore.class);
Optional<JdbcTemplate> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    JdbcTemplate jdbc = nativeClient.get();
    // Use the native client for MariaDB-specific operations
}
```

原生客户端让你可以使用 MariaDB 特有的功能与操作，这些可能并未通过 `VectorStore` 接口暴露出来。

## Upsert 支持 (Upsert support) — 2.1 新增

`MariaDBVectorStore` 实现了 `upsert(List<EmbeddedDocument>)`，因此你可以把文档连同在别处计算的嵌入向量一起写入，而不必让存储做嵌入。再次写入相同 id 会替换已有行的内容、元数据和嵌入向量，因此用稳定 id 重跑不会产生重复。

- id 列是 `UUID`，因此 id 必须是 UUID。
- 向量维度取自配置的 `dimensions`，或从已有嵌入列的 `VECTOR(n)` 类型读取，因此不会调用嵌入模型。
- 对带向量索引的表的并发写入可能因 MariaDB 死锁错误失败（即使 id 不同），请重试此类失败的写入。

详见 [[084 Vector Databases|写入用户提供的嵌入向量 (Writing User-Supplied Embeddings)]]。

## 相关笔记

- [[084 Vector Databases]]
- [[042 OpenAI]]
- [[099 PGVector]]
