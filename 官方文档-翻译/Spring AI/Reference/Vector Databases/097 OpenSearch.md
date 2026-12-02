---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/opensearch.html
status: 已完成
---

# OpenSearch (OpenSearch)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/opensearch.html（Spring AI 2.1.0 Reference）

本节带你完成把 `OpenSearchVectorStore` 配置为存储文档向量嵌入并执行相似度搜索的全过程。

[OpenSearch](https://opensearch.org) 是一个开源的搜索与分析引擎，最初从 Elasticsearch 分叉而来，采用 Apache License 2.0 分发。它通过简化 AI 生成资产的集成与管理，增强了 AI 应用开发。OpenSearch 支持向量搜索、词法搜索和混合搜索能力，利用先进的向量数据库功能实现低延迟查询与相似度搜索，详见[向量数据库页面](https://opensearch.org/platform/search/vector-database.html)。

[OpenSearch k-NN](https://opensearch.org/docs/latest/search-plugins/knn/index/) 功能允许用户从大型数据集中查询向量嵌入。向量嵌入（embedding）是数据对象（例如文本、图像、音频或文档）的数值表示。向量嵌入可以存储在索引中，并使用各种相似度函数进行查询。

## 前提条件 (Prerequisites)

* 一个正在运行的 OpenSearch 实例。可选方式：
    * [自管理 OpenSearch](https://opensearch.org/docs/latest/opensearch/install/index/)
    * [Amazon OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/)
* 如果需要，为 [[032 Embedding Models|EmbeddingModel]] 准备 API key，用于生成由 `OpenSearchVectorStore` 存储的向量嵌入。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenSearch Vector Store 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-opensearch</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-opensearch'
}
```

> **提示**：无论是自托管还是 Amazon OpenSearch Service，都使用同一个依赖。请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与配置选项。

此外，你还需要一个已配置好的 `EmbeddingModel` Bean。更多信息请参阅 [[032 Embedding Models|EmbeddingModel]] 一节。

现在你可以在应用中自动装配 `OpenSearchVectorStore` 作为向量存储：

```java
@Autowired VectorStore vectorStore;

// ...

List<Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to OpenSearch
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration Properties)

要连接到 OpenSearch 并使用 `OpenSearchVectorStore`，你需要提供实例的访问详细信息。通过 Spring Boot 的 `application.yml` 可以提供简单配置：

```yaml
spring:
  ai:
    vectorstore:
      opensearch:
        uris: <opensearch instance URIs>
        username: <opensearch username>
        password: <opensearch password>
        index-name: spring-ai-document-index
        initialize-schema: true
        similarity-function: cosinesimil
        read-timeout: <time to wait for response>
        connect-timeout: <time to wait until connection established>
        path-prefix: <custom path prefix>
        ssl-bundle: <name of SSL bundle>
        aws:  # Only for Amazon OpenSearch Service
          host: <aws opensearch host>
          service-name: <aws service name>
          access-key: <aws access key>
          secret-key: <aws secret key>
          region: <aws region>
```

以 `spring.ai.vectorstore.opensearch.*` 开头的属性用于配置 `OpenSearchVectorStore`：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.opensearch.uris` | OpenSearch 集群端点的 URI | - |
| `spring.ai.vectorstore.opensearch.username` | 访问 OpenSearch 集群的用户名 | - |
| `spring.ai.vectorstore.opensearch.password` | 指定用户名对应的密码 | - |
| `spring.ai.vectorstore.opensearch.index-name` | 存储向量的索引名称 | `spring-ai-document-index` |
| `spring.ai.vectorstore.opensearch.initialize-schema` | 是否初始化所需的模式 | `false` |
| `spring.ai.vectorstore.opensearch.similarity-function` | 要使用的相似度函数（cosinesimil、l1、l2、linf、innerproduct） | `cosinesimil` |
| `spring.ai.vectorstore.opensearch.use-approximate-knn` | 是否使用近似 k-NN 以获得更快的搜索。为 true 时使用基于 HNSW 的近似搜索；为 false 时使用精确的暴力 k-NN。参见[近似 k-NN](https://opensearch.org/docs/latest/search-plugins/knn/approximate-knn/) 与[精确 k-NN](https://opensearch.org/docs/latest/search-plugins/knn/knn-score-script/) | `false` |
| `spring.ai.vectorstore.opensearch.dimensions` | 向量嵌入的维度数量。在为近似 k-NN 创建索引映射时使用。若未设置，则使用向量嵌入模型的维度。 | `1536` |
| `spring.ai.vectorstore.opensearch.mapping-json` | 索引的自定义 JSON 映射。会覆盖默认的映射生成。 | - |
| `spring.ai.vectorstore.opensearch.read-timeout` | 等待对端响应的时间。0 表示无限。 | - |
| `spring.ai.vectorstore.opensearch.connect-timeout` | 等待连接建立的时间。0 表示无限。 | - |
| `spring.ai.vectorstore.opensearch.path-prefix` | OpenSearch API 端点的路径前缀。当 OpenSearch 位于使用非根路径的反向代理之后时很有用。 | - |
| `spring.ai.vectorstore.opensearch.ssl-bundle` | 在 SSL 连接情况下要使用的 SSL Bundle 名称 | - |
| `spring.ai.vectorstore.opensearch.aws.host` | OpenSearch 实例的主机名 | - |
| `spring.ai.vectorstore.opensearch.aws.service-name` | AWS 服务名称 | - |
| `spring.ai.vectorstore.opensearch.aws.access-key` | AWS access key | - |
| `spring.ai.vectorstore.opensearch.aws.secret-key` | AWS secret key | - |
| `spring.ai.vectorstore.opensearch.aws.region` | AWS region | - |

> **注意**：你可以通过 `spring.ai.vectorstore.opensearch.aws.enabled` 属性控制是否启用 AWS 专用的 OpenSearch 自动配置。
>
> - 如果该属性设置为 `false`，则启用非 AWS 的 OpenSearch 配置，即使 classpath 上存在 AWS SDK 类也是如此。这样你就可以在那些因其他服务而存在 AWS SDK 的环境中，使用自管理或第三方 OpenSearch 集群。
> - 如果 classpath 上不存在 AWS SDK 类，则始终使用非 AWS 配置。
> - 如果存在 AWS SDK 类且该属性未设置或设置为 `true`，则默认使用 AWS 专用配置。
>
> 这一回退逻辑确保用户能显式控制 OpenSearch 集成类型，避免在不需要时意外启用 AWS 专用逻辑。

> **注意**：`path-prefix` 属性允许你在 OpenSearch 运行于使用非根路径的反向代理之后时指定自定义路径前缀。例如，如果你的 OpenSearch 实例可通过 `https://example.com/opensearch/` 而不是 `https://example.com/` 访问，则应设置 `path-prefix: /opensearch`。

可用的相似度函数如下：

* `cosinesimil` - 默认值，适合大多数场景。度量向量之间的余弦相似度。
* `l1` - 向量之间的曼哈顿距离。
* `l2` - 向量之间的欧氏距离。
* `linf` - 向量之间的切比雪夫距离。

## 手动配置 (Manual Configuration)

如果不使用 Spring Boot 自动配置，你也可以手动配置 OpenSearch 向量存储。为此需要把 `spring-ai-opensearch-store` 添加到项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-opensearch-store</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-opensearch-store'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

创建 OpenSearch 客户端 Bean：

```java
@Bean
public OpenSearchClient openSearchClient() {
    RestClient restClient = RestClient.builder(
        HttpHost.create("http://localhost:9200"))
        .build();
    
    return new OpenSearchClient(new RestClientTransport(
        restClient, new JacksonJsonpMapper()));
}
```

然后使用 builder 模式创建 `OpenSearchVectorStore` Bean：

```java
@Bean
public VectorStore vectorStore(OpenSearchClient openSearchClient, EmbeddingModel embeddingModel) {
    return OpenSearchVectorStore.builder(openSearchClient, embeddingModel)
        .index("custom-index")                // Optional: defaults to "spring-ai-document-index"
        .similarityFunction("l2")             // Optional: defaults to "cosinesimil"
        .useApproximateKnn(true)              // Optional: defaults to false (exact k-NN)
        .dimensions(1536)                     // Optional: defaults to 1536 or embedding model's dimensions
        .initializeSchema(true)               // Optional: defaults to false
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

你也可以在 OpenSearch 上使用通用的、可移植的[[084 Vector Databases|元数据过滤]]。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("The World")
        .topK(TOP_K)
        .similarityThreshold(SIMILARITY_THRESHOLD)
        .filterExpression("author in ['john', 'jill'] && 'article_type' == 'blog'").build());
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

> **注意**：这些（可移植的）过滤表达式会被自动转换为 OpenSearch 专有的 [Query string query](https://opensearch.org/docs/latest/query-dsl/full-text/query-string/)。

例如，这个可移植的过滤表达式：

```sql
author in ['john', 'jill'] && 'article_type' == 'blog'
```

会被转换成 OpenSearch 专有的过滤格式：

```none
(metadata.author:john OR jill) AND metadata.article_type:blog
```

## 访问原生客户端 (Accessing the Native Client)

OpenSearch Vector Store 实现通过 `getNativeClient()` 方法提供对底层原生 OpenSearch 客户端（`OpenSearchClient`）的访问：

```java
OpenSearchVectorStore vectorStore = context.getBean(OpenSearchVectorStore.class);
Optional<OpenSearchClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    OpenSearchClient client = nativeClient.get();
    // Use the native client for OpenSearch-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 OpenSearch 专有特性与操作。

## Upsert 支持与自定义映射（2.1 新增）

### Upsert 支持 (Upsert support)

`OpenSearchVectorStore` 实现了 `upsert(List<EmbeddedDocument>)`，因此你可以把文档连同在别处计算的嵌入向量一起写入，而不必让存储做嵌入。再次写入相同 id 会替换已有文档，因此用稳定 id 重跑不会产生重复。upsert 需要 `manageDocumentIds` 为 `true`（默认值），因为关闭后 OpenSearch 自行生成 id，无法按 id 替换文档。

### `dimensions` 属性语义细化

`spring.ai.vectorstore.opensearch.dimensions` 现在是“用于校验、内置索引映射以及自定义映射中维度占位符的向量维度”：未设置时，新建的内置近似（approximate）映射使用 1536；精确（exact）映射和自定义映射占位符使用嵌入模型的维度；自定义映射中写死的维度保持不变；对已存在的索引，未设置的维度从其映射读取（不再是固定默认 `1536`）。

### 自定义映射 (Custom Mappings)

用 `mappingJson` 或 `spring.ai.vectorstore.opensearch.mapping-json` 设置的自定义映射只在存储创建索引时使用，不改变已有索引。映射中的固定维度（如 `"dimension": 4`）创建只接受四维向量的字段。如果你还配置了 `dimensions`，请把它设为相同值：它控制校验但不会改写映射中的固定维度。要让存储填入维度，写 `"dimension": %s`，它会变成配置的 `dimensions`（未配置时为嵌入模型的维度）。要在不调用嵌入模型的情况下创建索引，请显式配置 `dimensions`。

详见 [[084 Vector Databases|写入用户提供的嵌入向量 (Writing User-Supplied Embeddings)]]。

## 相关笔记

- [[084 Vector Databases]]
- [[032 Embedding Models]]
- [[081 Retrieval Augmented Generation (RAG)]]
