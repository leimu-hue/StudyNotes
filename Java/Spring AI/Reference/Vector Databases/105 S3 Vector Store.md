---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/s3-vector-store.html
status: 已完成
---

# S3 向量存储 (S3 Vector Store)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/s3-vector-store.html（Spring AI 2.0.2 Reference）

本节带你完成把 `S3VectorStore` 配置为存储文档向量嵌入并执行相似度搜索的全过程。

[AWS S3 Vector Store](https://aws.amazon.com/s3/features/vectors/) 是一种无服务器对象存储，支持在大规模下存储和查询向量。

[S3 Vector Store API](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors.html) 扩展了 AWS S3 Bucket 的核心功能，让你可以把 S3 用作向量数据库：

* 在哈希或 JSON 文档中存储向量及关联元数据
* 检索向量
* 执行向量搜索

## 前提条件 (Prerequisites)

1. 一个 S3 Vector Store Bucket
- [如何创建 S3 Vector Bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-buckets-create.html)

2. 用于计算文档向量嵌入的 `EmbeddingModel` 实例。有多个可选方案：
- 如果需要，为 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 准备 API key，用于生成由 `S3VectorStore` 存储的向量嵌入。

## 自动配置 (Auto-configuration)

Spring AI 为 S3 Vector Store 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-s3</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-s3'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或 Snapshot 仓库添加到你的构建文件。

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与配置选项。

此外，你还需要一个已配置好的 `EmbeddingModel` Bean。更多信息请参阅 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 一节。

现在你可以在应用中自动装配 `S3VectorStore` 作为向量存储。

```java
@Autowired VectorStore vectorStore;

// ...

List <Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to S3 Vector Store Bucket
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = this.vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration Properties)

要连接到 AWS S3 Vector Store 并使用 `S3VectorStore`，你需要创建一个 `S3VectorsClient` 的 `Bean`，并且必须为它提供正确的凭证（Credentials）和区域（Region）。

以 `spring.ai.vectorstore.s3.*` 开头的属性用于配置 `S3VectorStore`：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.s3.index-name` | 存储向量的索引名称 | `spring-ai-index` |
| `spring.ai.vectorstore.s3.vector-bucket-name` | 向量所在 bucket 的名称 | `my-vector-bucket-on-aws` |

## 元数据过滤 (Metadata Filtering)

你也可以在 S3 Vector Store 上使用通用的、可移植的[[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|元数据过滤]]。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(SearchRequest.builder()
        .query("The World")
        .topK(TOP_K)
        .similarityThreshold(SIMILARITY_THRESHOLD)
        .filterExpression("country in ['UK', 'NL'] && year >= 2020").build());
```

或者以编程方式使用 `Filter.Expression` DSL：

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();

vectorStore.similaritySearch(SearchRequest.builder()
        .query("The World")
        .topK(TOP_K)
        .similarityThreshold(SIMILARITY_THRESHOLD)
        .filterExpression(b.and(
                b.in("country", "UK", "NL"),
                b.gte("year", 2020)).build()).build());
```

> **注意**：这些（可移植的）过滤表达式会被自动转换为 [AWS SDK Java V2 的 Filter Document 对象](https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/core/document/Document.html)。

例如，这个可移植的过滤表达式：

```sql
country in ['UK', 'NL'] && year >= 2020
```

会被转换成 S3 Vector Store 的过滤格式：

```json
{"$and": [{"country": {"$in": ["UK", "NL"]}}, {"year": {"$gte": 2020}}]}
```

### 基于过滤器的删除 (Filter-based Deletion)

你也可以通过过滤表达式删除文档：

```java
vectorStore.delete("country in ['UK', 'NL'] && year >= 2020");
```

或以编程方式：

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();

vectorStore.delete(b.and(
        b.in("country", "UK", "NL"),
        b.gte("year", 2020)).build());
```

> **注意**：S3 Vectors 没有提供服务端的按过滤器删除 API。基于过滤器的删除会列出索引中的所有向量（分页，每页 500 个），并在本地对过滤表达式求值。对于大型索引，该操作的开销与已存储向量的总数成正比。

## 手动配置 (Manual Configuration)

如果不使用 Spring Boot 自动配置，你也可以手动配置 S3 Vector Store。为此需要把 `spring-ai-s3-vector-store` 添加到项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-s3-vector-store</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-s3-vector-store'
}
```

然后使用 builder 模式创建 `S3VectorStore` Bean：

```java
@Bean
VectorStore s3VectorStore(S3VectorsClient s3VectorsClient, EmbeddingModel embeddingModel) {
    S3VectorStore.Builder builder = new S3VectorStore.Builder(s3VectorsClient, embeddingModel); // Required a must
    builder.indexName(properties.getIndexName()) // Required indexName must be specified
            .vectorBucketName(properties.getVectorBucketName()) // Required vectorBucketName must be specified
            .filterExpressionConverter(yourConverter);  // Optional if you want to override default filterConverter
    return builder.build();
	}

// This can be any EmbeddingModel implementation
@Bean
public EmbeddingModel embeddingModel() {
    return new OpenAiEmbeddingModel(OpenAiEmbeddingOptions.builder().apiKey(System.getenv("OPENAI_API_KEY")).build());
}
```

## 访问原生客户端 (Accessing the Native Client)

S3 Vector Store 实现提供对底层原生 `S3VectorsClient` 客户端的访问：

```java
S3VectorStore vectorStore = context.getBean(S3VectorStore.class);
Optional<S3VectorsClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    S3VectorsClient s3Client = nativeClient.get();
    // Use the native client for S3-Vector-Store-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 S3 Vector Store 专有特性与操作。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)]]
