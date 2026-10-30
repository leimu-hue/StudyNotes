---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/pinecone.html
status: 已完成
---

# Pinecone (Pinecone)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/pinecone.html（Spring AI 2.0.2 Reference）

本节带你完成把 Pinecone `VectorStore` 配置为存储文档向量嵌入并执行相似度搜索的全过程。

[Pinecone](https://www.pinecone.io/) 是一个流行的云端向量数据库，可以高效地存储和搜索向量。

## 前提条件 (Prerequisites)

1. Pinecone 账号：开始之前，先注册一个 [Pinecone 账号](https://app.pinecone.io/)。
2. Pinecone 项目：注册完成后，生成 API key 并创建索引。这些信息在配置时需要用到。
3. 用于计算文档向量嵌入的 `EmbeddingModel` 实例。有多个可选方案：
- 如果需要，为 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 准备 API key，用于生成由 `PineconeVectorStore` 存储的向量嵌入。

要配置 `PineconeVectorStore`，请从你的 Pinecone 账号收集以下信息：

* Pinecone API Key
* Pinecone 索引名称
* Pinecone 命名空间（Namespace）

> **注意**：这些信息可以在 Pinecone UI 门户中获取。所有当前的 Pinecone 套餐（包括免费的 Starter 套餐）都支持命名空间；每个 serverless 索引的命名空间上限取决于你的套餐。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Pinecone Vector Store 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-pinecone</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-pinecone'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或 Snapshot 仓库添加到你的构建文件。

此外，你还需要一个已配置好的 `EmbeddingModel` Bean。更多信息请参阅 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 一节。

下面是所需 Bean 的一个示例：

```java
@Bean
public EmbeddingModel embeddingModel() {
    // Can be any other EmbeddingModel implementation.
    return new OpenAiEmbeddingModel(OpenAiEmbeddingOptions.builder().apiKey(System.getenv("OPENAI_API_KEY")).build());
}
```

要连接到 Pinecone，你需要提供实例的访问详细信息。简单配置既可以通过 Spring Boot 的 `application.properties` 提供，

```properties
spring.ai.vectorstore.pinecone.api-key=<your api key>
spring.ai.vectorstore.pinecone.index-name=<your index name>

# API key if needed, e.g. OpenAI
spring.ai.openai.api.key=<api-key>
```

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与配置选项。

现在你可以在应用中自动装配 Pinecone Vector Store 并使用它：

```java
@Autowired VectorStore vectorStore;

// ...

List <Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = this.vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration properties)

你可以在 Spring Boot 配置中使用以下属性来自定义 Pinecone 向量存储。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.pinecone.api-key` | Pinecone API Key | - |
| `spring.ai.vectorstore.pinecone.index-name` | Pinecone 索引名称 | - |
| `spring.ai.vectorstore.pinecone.namespace` | Pinecone 命名空间 | - |
| `spring.ai.vectorstore.pinecone.content-field-name` | 用于存储原始文本内容的 Pinecone 元数据字段名。 | `document_content` |
| `spring.ai.vectorstore.pinecone.distance-metadata-field-name` | 用于存储计算所得距离的 Pinecone 元数据字段名。 | `distance` |
| `spring.ai.vectorstore.pinecone.server-side-timeout` |  | 20 sec. |

## 元数据过滤 (Metadata filtering)

你可以在 Pinecone 向量存储上使用通用的、可移植的[[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|元数据过滤]]。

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
        b.in("author","john", "jill"),
        b.eq("article_type", "blog")).build()).build());
```

> **注意**：这些过滤表达式会被转换为等价的 Pinecone 过滤器。

## 手动配置 (Manual Configuration)

如果你更愿意手动配置 `PineconeVectorStore`，可以使用 `PineconeVectorStore#Builder`。

把这些依赖添加到项目中：

* OpenAI：计算向量嵌入时必需。

```xml
<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

* Pinecone

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-pinecone-store</artifactId>
</dependency>
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

### 示例代码 (Sample Code)

要在应用中配置 Pinecone，可以使用以下设置：

```java
@Bean
public VectorStore pineconeVectorStore(EmbeddingModel embeddingModel) {
    return PineconeVectorStore.builder(embeddingModel)
            .apiKey(PINECONE_API_KEY)
            .indexName(PINECONE_INDEX_NAME)
            .namespace(PINECONE_NAMESPACE)
            .contentFieldName(CUSTOM_CONTENT_FIELD_NAME) // optional field to store the original content. Defaults to `document_content`
            .build();
}
```

在你的主代码中创建一些文档：

```java
List<Document> documents = List.of(
	new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
	new Document("The World is Big and Salvation Lurks Around the Corner"),
	new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));
```

把文档添加到 Pinecone：

```java
vectorStore.add(documents);
```

最后，检索与查询相似的文档：

```java
List<Document> results = vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

如果一切顺利，你应该能检索到包含文本 "Spring AI rocks!!" 的那个文档。

## 访问原生客户端 (Accessing the Native Client)

Pinecone Vector Store 实现通过 `getNativeClient()` 方法提供对底层原生 Pinecone 客户端（`Pinecone`）的访问：

```java
PineconeVectorStore vectorStore = context.getBean(PineconeVectorStore.class);
Optional<Pinecone> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    Pinecone client = nativeClient.get();
    // Use the native client for Pinecone-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 Pinecone 专有特性与操作。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models]]
- [[Java/Spring AI/Reference/Models/embeddings/042 OpenAI]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)]]
