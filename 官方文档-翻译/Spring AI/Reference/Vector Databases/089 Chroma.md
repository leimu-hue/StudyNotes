---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/chroma.html
status: 已完成
---

# Chroma (Chroma)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/chroma.html（Spring AI 2.1.0 Reference）

本节将引导你配置 Chroma `VectorStore`，以存储文档嵌入并执行相似度搜索。

[Chroma](https://docs.trychroma.com/) 是开源嵌入数据库。它为你提供存储文档嵌入、内容与元数据的工具，并能在这些嵌入之上进行搜索，包括元数据过滤。

## 前提条件 (Prerequisites)

1. 能够访问 ChromaDB。兼容 [Chroma Cloud](https://trychroma.com/signup)，或者附录中的[本地运行 Chroma、搭建本地 ChromaDB](#本地运行-chroma-run-chroma-locally)一节展示了如何用 Docker 容器在本地搭建数据库。
   - 对于 Chroma Cloud：你需要从 Chroma Cloud 控制台获取 API key、租户名（tenant name）和数据库名（database name）。
   - 对于本地 ChromaDB：除启动容器外无需其他配置。

2. 用于计算文档嵌入的 `EmbeddingModel` 实例。有多种可选方案：
- 如有需要，一个用于 [[032 Embedding Models|EmbeddingModel]] 的 API key，以便生成由 `ChromaVectorStore` 存储的嵌入。

启动时，若尚未准备就绪，`ChromaVectorStore` 会创建所需的集合（collection）。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置与启动器模块的 artifact 名称发生了重大变化。更多信息请参见[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Chroma 向量存储提供了 Spring Boot 自动配置。要启用它，请把以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-chroma</artifactId>
</dependency>
```

或添加到 Gradle `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-chroma'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或快照仓库添加到你的构建文件中。

该向量存储实现可以为你初始化所需的模式，但你必须显式启用——在相应的构造器中指定 `initializeSchema` 布尔值，或者在 `application.properties` 文件中设置 `...initialize-schema=true`。

> **注意**：这是一项破坏性变更！在早期版本的 Spring AI 中，模式初始化是默认发生的。

此外，你还需要一个配置好的 `EmbeddingModel` Bean。更多信息参见 [[032 Embedding Models|EmbeddingModel]] 一节。

下面是一个所需 Bean 的示例：

```java
@Bean
public EmbeddingModel embeddingModel() {
    // Can be any other EmbeddingModel implementation.
    return new OpenAiEmbeddingModel(OpenAiEmbeddingOptions.builder().apiKey(System.getenv("OPENAI_API_KEY")).build());
}
```

要连接 Chroma，你需要提供实例的访问细节。简单的配置既可以通过 Spring Boot 的 `application.properties` 提供：

```properties
# Chroma Vector Store connection properties
spring.ai.vectorstore.chroma.client.host=<your Chroma instance host>  // for Chroma Cloud: api.trychroma.com
spring.ai.vectorstore.chroma.client.port=<your Chroma instance port> // for Chroma Cloud: 443
spring.ai.vectorstore.chroma.client.key-token=<your access token (if configure)> // for Chroma Cloud: use the API key
spring.ai.vectorstore.chroma.client.username=<your username (if configure)>
spring.ai.vectorstore.chroma.client.password=<your password (if configure)>

# Chroma Vector Store tenant and database properties (required for Chroma Cloud)
spring.ai.vectorstore.chroma.tenant-name=<your tenant name> // default: SpringAiTenant
spring.ai.vectorstore.chroma.database-name=<your database name> // default: SpringAiDatabase

# Chroma Vector Store collection properties
spring.ai.vectorstore.chroma.initialize-schema=<true or false>
spring.ai.vectorstore.chroma.collection-name=<your collection name>

# Chroma Vector Store configuration properties

# OpenAI API key if the OpenAI auto-configuration is used.
spring.ai.openai.api.key=<OpenAI Api-key>
```

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与可用的配置选项。

现在你可以在应用中自动装配 Chroma 向量存储并使用它：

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

你可以在 Spring Boot 配置中使用以下属性来自定义该向量存储。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.chroma.client.host` | 服务端连接主机 | http://localhost |
| `spring.ai.vectorstore.chroma.client.port` | 服务端连接端口 | `8000` |
| `spring.ai.vectorstore.chroma.client.key-token` | 访问 token（如果已配置） | - |
| `spring.ai.vectorstore.chroma.client.username` | 访问用户名（如果已配置） | - |
| `spring.ai.vectorstore.chroma.client.password` | 访问密码（如果已配置） | - |
| `spring.ai.vectorstore.chroma.tenant-name` | 租户（Chroma Cloud 必需） | `SpringAiTenant` |
| `spring.ai.vectorstore.chroma.database-name` | 数据库名（Chroma Cloud 必需） | `SpringAiDatabase` |
| `spring.ai.vectorstore.chroma.collection-name` | 集合名 | `SpringAiCollection` |
| `spring.ai.vectorstore.chroma.initialize-schema` | 是否初始化所需模式（不存在时创建租户/数据库/集合） | `false` |

> **注意**：对于使用[静态 API Token 认证](https://docs.trychroma.com/usage-guide#static-api-token-authentication)保护的 ChromaDB，请使用 `ChromaApi#withKeyToken(<Your Token Credentials>)` 方法设置凭证。示例可参考 `ChromaWhereIT`。

对于使用[基本认证](https://docs.trychroma.com/usage-guide#basic-authentication)保护的 ChromaDB，请使用 `ChromaApi#withBasicAuth(<your user>, <your password>)` 方法设置凭证。示例可参考 `BasicAuthChromaWhereIT`。

### Chroma Cloud 配置 (Chroma Cloud Configuration)

对于 Chroma Cloud，你需要提供 Chroma Cloud 实例中的租户名与数据库名。下面是一个配置示例：

```properties
# Chroma Cloud connection
spring.ai.vectorstore.chroma.client.host=api.trychroma.com
spring.ai.vectorstore.chroma.client.port=443
spring.ai.vectorstore.chroma.client.key-token=<your-chroma-cloud-api-key>

# Chroma Cloud tenant and database (required)
spring.ai.vectorstore.chroma.tenant-name=<your-tenant-id>
spring.ai.vectorstore.chroma.database-name=<your-database-name>

# Collection configuration
spring.ai.vectorstore.chroma.collection-name=my-collection
spring.ai.vectorstore.chroma.initialize-schema=true
```

> **注意**：对于 Chroma Cloud：
> - 主机应为 `api.trychroma.com`
> - 端口应为 `443`（HTTPS）
> - 必须通过 `key-token` 提供你的 API key
> - 租户名与数据库名必须与你的 Chroma Cloud 配置一致
> - 设置 `initialize-schema=true` 可在集合不存在时自动创建（它不会重建已存在的租户/数据库）

## 元数据过滤 (Metadata filtering)

你也可以在 Chroma 向量存储上使用通用的、可移植的[元数据过滤器](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_metadata_filters)。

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
                            b.in("john", "jill"),
                            b.eq("article_type", "blog")).build()).build());
```

> **注意**：这些（可移植的）过滤表达式会自动转换为 Chroma 专有的 `where` [过滤表达式](https://docs.trychroma.com/usage-guide#using-where-filters)。

例如，这个可移植过滤表达式：

```sql
author in ['john', 'jill'] && article_type == 'blog'
```

会被转换为 Chroma 专有格式：

```json
{"$and":[
	{"author": {"$in": ["john", "jill"]}},
	{"article_type":{"$eq":"blog"}}]
}
```

## 手动配置 (Manual Configuration)

如果你更愿意手动配置 Chroma 向量存储，可以在 Spring Boot 应用中创建 `ChromaVectorStore` Bean。

把这些依赖添加到你的项目中：
* Chroma 向量存储：

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-chroma-store</artifactId>
</dependency>
```

* OpenAI：计算嵌入所需。你也可以使用任何其他嵌入模型实现。

```xml
<dependency>
 <groupId>org.springframework.ai</groupId>
 <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

### 示例代码 (Sample Code)

创建一个带有正确 ChromaDB 授权配置的 `RestClient.Builder` 实例，并用它创建 `ChromaApi` 实例：

```java
@Bean
public RestClient.Builder builder() {
    return RestClient.builder().requestFactory(new SimpleClientHttpRequestFactory());
}


@Bean
public ChromaApi chromaApi(RestClient.Builder restClientBuilder) {
   String chromaUrl = "http://localhost:8000";
   ChromaApi chromaApi = new ChromaApi(chromaUrl, restClientBuilder);
   return chromaApi;
}
```

把 Spring Boot OpenAI 启动器添加到项目中来集成 OpenAI 的向量嵌入。它为你提供 Embeddings 客户端的一个实现：

```java
@Bean
public VectorStore chromaVectorStore(EmbeddingModel embeddingModel, ChromaApi chromaApi) {
 return ChromaVectorStore.builder(chromaApi, embeddingModel)
    .tenantName("your-tenant-name") // default: SpringAiTenant
    .databaseName("your-database-name") // default: SpringAiDatabase
    .collectionName("TestCollection")
    .initializeSchema(true)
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

把文档添加到向量存储：

```java
vectorStore.add(documents);
```

最后，检索与查询相似的文档：

```java
List<Document> results = vectorStore.similaritySearch("Spring");
```

如果一切顺利，你应该检索到包含文本 "Spring AI rocks!!" 的文档。

### 本地运行 Chroma (Run Chroma Locally)

```shell
docker run -it --rm --name chroma -p 8000:8000 ghcr.io/chroma-core/chroma:1.0.0
```

这会在 <http://localhost:8000/api/v1> 启动一个 chroma 存储。

## Upsert 支持 (Upsert support) — 2.1 新增

`ChromaVectorStore` 实现了 `upsert(List<EmbeddedDocument>)`，因此你可以把文档连同在别处计算的嵌入向量一起写入，而不必让存储做嵌入。再次写入相同 id 会替换已有文档，因此用稳定 id 重跑不会产生重复。

Chroma 会用它看到的第一个嵌入向量固定新集合的向量维度——无论是写入还是搜索查询。存储从集合读取该维度，因此只有在首次写入或搜索之后才能校验向量维度。请确保发往空集合的第一个向量维度正确，因为 Chroma 会保留它并拒绝其他维度。

Chroma 无法在单次写入中替换文档的元数据。存储会先读取每个 id 已存储的键，然后在写入中移除新元数据未包含的键。如果两个写入者同时 upsert 同一 id，文本和嵌入向量由最后写入者胜出，但另一个写入者添加的元数据键可能残留。不同 id 的 upsert 不受影响。

详见 [[084 Vector Databases|写入用户提供的嵌入向量 (Writing User-Supplied Embeddings)]]。

## 相关笔记

- [[084 Vector Databases]]
- [[032 Embedding Models]]
- [[099 PGVector]]
