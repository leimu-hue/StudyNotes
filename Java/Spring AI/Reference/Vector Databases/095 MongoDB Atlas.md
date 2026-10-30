---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/mongodb.html
status: 已完成
---

# MongoDB Atlas (MongoDB Atlas)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/mongodb.html（Spring AI 2.0.2 Reference）

本节带你完成把 MongoDB Atlas 配置为向量存储（Vector Store）并在 Spring AI 中使用它的全过程。

## 什么是 MongoDB Atlas？(What is MongoDB Atlas?)

[MongoDB Atlas](https://www.mongodb.com/products/platform/atlas-database) 是 MongoDB 提供的全托管云数据库，可在 AWS、Azure 和 GCP 上使用。Atlas 支持对 MongoDB 文档数据进行原生向量搜索和全文搜索。

[MongoDB Atlas Vector Search](https://www.mongodb.com/products/platform/atlas-vector-search) 让你可以把向量嵌入（embedding）存储在 MongoDB 文档中、创建向量搜索索引，并使用近似最近邻算法（Hierarchical Navigable Small Worlds，分层可导航小世界）执行 KNN 搜索。你可以在 MongoDB 聚合阶段的 `$vectorSearch` 聚合操作符中对向量嵌入执行搜索。

## 前提条件 (Prerequisites)

* 一个运行 MongoDB 6.0.11、7.0.2 或更高版本的 Atlas 集群。要开始使用 MongoDB Atlas，可以按[这里](https://www.mongodb.com/docs/atlas/getting-started/)的说明操作。请确保你的 IP 地址已加入 Atlas 项目的[访问列表](https://www.mongodb.com/docs/atlas/security/ip-access-list/#std-label-access-list)。
* 一个已启用 Vector Search 且正在运行的 MongoDB Atlas 实例
* 已配置向量搜索索引的集合（collection）
* 包含 id（string）、content（string）、metadata（document）和 embedding（vector）字段的集合模式（schema）
* 对索引与集合操作具有适当的访问权限

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 MongoDB Atlas Vector Store 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-mongodb-atlas</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-mongodb-atlas'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或 Snapshot 仓库添加到你的构建文件。

向量存储实现可以替你初始化所需的模式，但你必须通过在 `application.properties` 文件中设置 `spring.ai.vectorstore.mongodb.initialize-schema=true` 来显式启用。你也可以选择关闭初始化，改用 MongoDB Atlas UI、Atlas Administration API 或 Atlas CLI 手动创建索引——当索引需要高级映射或额外配置时，这会很有用。

> **注意**：这是一个破坏性变更！在早期版本的 Spring AI 中，该模式初始化默认就会执行。

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与配置选项。

此外，你还需要一个已配置好的 `EmbeddingModel` Bean。更多信息请参阅 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 一节。

现在你可以在应用中自动装配 `MongoDBAtlasVectorStore` 作为向量存储：

```java
@Autowired VectorStore vectorStore;

// ...

List<Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to MongoDB Atlas
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration Properties)

要连接到 MongoDB Atlas 并使用 `MongoDBAtlasVectorStore`，你需要提供实例的访问详细信息。通过 Spring Boot 的 `application.yml` 可以提供简单配置：

```yaml
spring:
  data:
    mongodb:
      uri: <mongodb atlas connection string>
      database: <database name>
  ai:
    vectorstore:
      mongodb:
        initialize-schema: true
        collection-name: custom_vector_store
        index-name: custom_vector_index
        path-name: custom_embedding
        metadata-fields-to-filter: author,year
```

以 `spring.ai.vectorstore.mongodb.*` 开头的属性用于配置 `MongoDBAtlasVectorStore`：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.mongodb.initialize-schema` | 是否初始化所需的模式 | `false` |
| `spring.ai.vectorstore.mongodb.collection-name` | 存储向量的集合名称 | `vector_store` |
| `spring.ai.vectorstore.mongodb.index-name` | 向量搜索索引的名称 | `vector_index` |
| `spring.ai.vectorstore.mongodb.path-name` | 向量存储的路径 | `embedding` |
| `spring.ai.vectorstore.mongodb.metadata-fields-to-filter` | 可用于过滤的元数据字段的逗号分隔列表 | 空列表 |

## 手动配置 (Manual Configuration)

如果不使用 Spring Boot 自动配置，你也可以手动配置 MongoDB Atlas 向量存储。为此需要把 `spring-ai-mongodb-atlas-store` 添加到项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-mongodb-atlas-store</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-mongodb-atlas-store'
}
```

创建 `MongoTemplate` Bean：

```java
@Bean
public MongoTemplate mongoTemplate() {
    return new MongoTemplate(MongoClients.create("<mongodb atlas connection string>"), "<database name>");
}
```

然后使用 builder 模式创建 `MongoDBAtlasVectorStore` Bean：

```java
@Bean
public VectorStore vectorStore(MongoTemplate mongoTemplate, EmbeddingModel embeddingModel) {
    return MongoDBAtlasVectorStore.builder(mongoTemplate, embeddingModel)
        .collectionName("custom_vector_store")           // Optional: defaults to "vector_store"
        .vectorIndexName("custom_vector_index")          // Optional: defaults to "vector_index"
        .pathName("custom_embedding")                    // Optional: defaults to "embedding"
        .numCandidates(500)                             // Optional: defaults to 200
        .metadataFieldsToFilter(List.of("author", "year")) // Optional: defaults to empty list
        .initializeSchema(true)                         // Optional: defaults to false
        .batchingStrategy(new TokenCountBatchingStrategy()) // Optional: defaults to TokenCountBatchingStrategy
        .build();
}

// This can be any EmbeddingModel implementation
@Bean
public EmbeddingModel embeddingModel() {
    return new OpenAiEmbeddingModel(OpenAiEmbeddingOptions.builder().apiKey(System.getenv("OPENAI_API_KEY")).build());
}
```

## 元数据过滤 (Metadata Filtering)

你也可以在 MongoDB Atlas 上使用通用的、可移植的[[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|元数据过滤]]。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(SearchRequest.builder()
        .query("The World")
        .topK(5)
        .similarityThreshold(0.7)
        .filterExpression("author in ['john', 'jill'] && article_type == 'blog'").build());
```

或者以编程方式使用 `Filter.Expression` DSL：

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();

vectorStore.similaritySearch(SearchRequest.builder()
        .query("The World")
        .topK(5)
        .similarityThreshold(0.7)
        .filterExpression(b.and(
                b.in("author", "john", "jill"),
                b.eq("article_type", "blog")).build()).build());
```

> **注意**：这些（可移植的）过滤表达式会被自动转换为 MongoDB Atlas 专有的过滤表达式。

例如，这个可移植的过滤表达式：

```sql
author in ['john', 'jill'] && article_type == 'blog'
```

会被转换成 MongoDB Atlas 专有的过滤格式：

```json
{
  "$and": [
    {
      "$or": [
        { "metadata.author": "john" },
        { "metadata.author": "jill" }
      ]
    },
    {
      "metadata.article_type": "blog"
    }
  ]
}
```

## 教程与代码示例 (Tutorials and Code Examples)

要开始使用 Spring AI 与 MongoDB：

* 参见[Spring AI 集成入门指南](https://www.mongodb.com/docs/atlas/atlas-vector-search/ai-integrations/spring-ai/#std-label-spring-ai)。
* 关于使用 Spring AI 与 MongoDB 演示检索增强生成（RAG）的完整代码示例，请参考这份[详细教程](https://www.mongodb.com/developer/languages/java/retrieval-augmented-generation-spring-ai/)。

## 访问原生客户端 (Accessing the Native Client)

MongoDB Atlas Vector Store 实现通过 `getNativeClient()` 方法提供对底层原生 MongoDB 客户端（`MongoClient`）的访问：

```java
MongoDBAtlasVectorStore vectorStore = context.getBean(MongoDBAtlasVectorStore.class);
Optional<MongoClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    MongoClient client = nativeClient.get();
    // Use the native client for MongoDB-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 MongoDB 专有特性与操作。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)]]
