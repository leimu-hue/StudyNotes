---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/qdrant.html
status: 已完成
---

# Qdrant (Qdrant)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/qdrant.html（Spring AI 2.0.2 Reference）

本节带你完成把 Qdrant `VectorStore` 配置为存储文档向量嵌入并执行相似度搜索的全过程。

[Qdrant](https://www.qdrant.tech/) 是一个开源的高性能向量搜索引擎/数据库。它使用 HNSW（Hierarchical Navigable Small World，分层可导航小世界）算法执行高效的 k-NN 搜索操作，并针对基于元数据的查询提供高级过滤能力。

## 前提条件 (Prerequisites)

* Qdrant 实例：按 Qdrant 文档中的[安装说明](https://qdrant.tech/documentation/guides/installation/)搭建一个 Qdrant 实例。
* 如果需要，为 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 准备 API key，用于生成由 `QdrantVectorStore` 存储的向量嵌入。

> **注意**：建议提前以合适的维度与配置[创建](https://qdrant.tech/documentation/concepts/collections/#create-a-collection) Qdrant 集合。如果集合未被创建，`QdrantVectorStore` 会尝试使用 `Cosine` 相似度以及所配置 `EmbeddingModel` 的维度来创建一个。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Qdrant Vector Store 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-qdrant</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-qdrant'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与配置选项。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或 Snapshot 仓库添加到你的构建文件。

向量存储实现可以替你初始化所需的模式，但你必须通过在 builder 中指定 `initializeSchema` 布尔值，或在 `application.properties` 文件中设置 `...initialize-schema=true` 来显式启用。

> **注意**：这是一个破坏性变更！在早期版本的 Spring AI 中，该模式初始化默认就会执行。

此外，你还需要一个已配置好的 `EmbeddingModel` Bean。更多信息请参阅 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 一节。

现在你可以在应用中自动装配 `QdrantVectorStore` 作为向量存储。

```java
@Autowired VectorStore vectorStore;

// ...

List<Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to Qdrant
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration Properties)

要连接到 Qdrant 并使用 `QdrantVectorStore`，你需要提供实例的访问详细信息。通过 Spring Boot 的 `application.yml` 可以提供简单配置：

```yaml
spring:
  ai:
    vectorstore:
      qdrant:
        host: <qdrant host>
        port: <qdrant grpc port>
        api-key: <qdrant api key>
        collection-name: <collection name>
        content-field-name: <content field name>
        use-tls: false
        initialize-schema: true
```

以 `spring.ai.vectorstore.qdrant.*` 开头的属性用于配置 `QdrantVectorStore`：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.qdrant.host` | Qdrant 服务器的主机 | `localhost` |
| `spring.ai.vectorstore.qdrant.port` | Qdrant 服务器的 gRPC 端口 | `6334` |
| `spring.ai.vectorstore.qdrant.api-key` | 用于鉴权的 API key | - |
| `spring.ai.vectorstore.qdrant.collection-name` | 要使用的集合名称 | `vector_store` |
| `spring.ai.vectorstore.qdrant.content-field-name` | 在 Qdrant payload 中存储文档内容的字段名。当与使用不同字段名（例如 "page_content"、"text"、"content"）的既有集合集成时很有用。 | `doc_content` |
| `spring.ai.vectorstore.qdrant.use-tls` | 是否使用 TLS（HTTPS） | `false` |
| `spring.ai.vectorstore.qdrant.initialize-schema` | 是否初始化模式 | `false` |

## 手动配置 (Manual Configuration)

如果不使用 Spring Boot 自动配置，你也可以手动配置 Qdrant 向量存储。为此需要把 `spring-ai-qdrant-store` 添加到项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-qdrant-store</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-qdrant-store'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

创建 Qdrant 客户端 Bean：

```java
@Bean
public QdrantClient qdrantClient() {
    QdrantGrpcClient.Builder grpcClientBuilder =
        QdrantGrpcClient.newBuilder(
            "<QDRANT_HOSTNAME>",
            <QDRANT_GRPC_PORT>,
            <IS_TLS>);
    grpcClientBuilder.withApiKey("<QDRANT_API_KEY>");

    return new QdrantClient(grpcClientBuilder.build());
}
```

然后使用 builder 模式创建 `QdrantVectorStore` Bean：

```java
@Bean
public VectorStore vectorStore(QdrantClient qdrantClient, EmbeddingModel embeddingModel) {
    return QdrantVectorStore.builder(qdrantClient, embeddingModel)
        .collectionName("custom-collection")     // Optional: defaults to "vector_store"
        .contentFieldName("page_content")        // Optional: defaults to "doc_content"
        .initializeSchema(true)                  // Optional: defaults to false
        .batchingStrategy(new TokenCountBatchingStrategy()) // Optional: defaults to TokenCountBatchingStrategy
        .build();
}

// This can be any EmbeddingModel implementation
@Bean
public EmbeddingModel embeddingModel() {
    return new OpenAiEmbeddingModel(OpenAiEmbeddingOptions.builder().apiKey(System.getenv("OPENAI_API_KEY")).build());
}
```

## 与既有集合配合使用 (Working with Existing Collections)

把 Spring AI 与已存在的 Qdrant 集合集成时，你可能需要配置内容字段名，使其与已经在用的模式匹配。

默认情况下，`QdrantVectorStore` 把文档内容存储在名为 `doc_content` 的字段中。然而，既有集合可能使用不同的命名约定，例如 `page_content`、`text`、`content` 或其他自定义名称。

### 使用自定义内容字段名 (Using Custom Content Field Names)

你可以配置内容字段名，使其与既有集合的模式匹配：

**通过属性配置：**

```yaml
spring:
  ai:
    vectorstore:
      qdrant:
        collection-name: my_existing_collection
        content-field-name: page_content  # Match existing schema
```

**以编程方式：**

```java
@Bean
public VectorStore vectorStore(QdrantClient qdrantClient, EmbeddingModel embeddingModel) {
    return QdrantVectorStore.builder(qdrantClient, embeddingModel)
        .collectionName("my_existing_collection")
        .contentFieldName("text")  // Use existing field name
        .initializeSchema(false)   // Don't recreate existing schema
        .build();
}
```

## 元数据过滤 (Metadata Filtering)

你也可以在 Qdrant 向量存储上使用通用的、可移植的[[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|元数据过滤]]。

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

> **注意**：这些（可移植的）过滤表达式会被自动转换为 Qdrant 专有的[过滤表达式](https://qdrant.tech/documentation/concepts/filtering/)。

## 访问原生客户端 (Accessing the Native Client)

Qdrant Vector Store 实现通过 `getNativeClient()` 方法提供对底层原生 Qdrant 客户端（`QdrantClient`）的访问：

```java
QdrantVectorStore vectorStore = context.getBean(QdrantVectorStore.class);
Optional<QdrantClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    QdrantClient client = nativeClient.get();
    // Use the native client for Qdrant-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 Qdrant 专有特性与操作。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)]]
