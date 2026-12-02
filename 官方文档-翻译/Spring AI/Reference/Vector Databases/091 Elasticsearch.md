---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/elasticsearch.html
status: 已完成
---

# Elasticsearch (Elasticsearch)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/elasticsearch.html（Spring AI 2.1.0 Reference）

本节将引导你配置 Elasticsearch `VectorStore`，以存储文档嵌入并执行相似度搜索。

[Elasticsearch](https://www.elastic.co/elasticsearch) 是一个基于 Apache Lucene 库的开源搜索与分析引擎。

## 前提条件 (Prerequisites)

一个运行中的 Elasticsearch 实例。有以下可选方案：

* [Docker](https://hub.docker.com/_/elasticsearch/)
* [自管理 Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html#elasticsearch-install-packages)
* [Elastic Cloud](https://www.elastic.co/cloud/elasticsearch-service/signup?page=docs&placement=docs-body)

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置与启动器模块的 artifact 名称发生了重大变化。更多信息请参见[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Elasticsearch 向量存储提供了 Spring Boot 自动配置。要启用它，请把以下依赖添加到项目的 Maven `pom.xml` 或 Gradle `build.gradle` 构建文件中：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-elasticsearch</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-elasticsearch'
}
```

> **注意**：对于 3.3.0 之前的 spring-boot 版本，必须显式添加版本大于 8.13.3 的 `elasticsearch-java` 依赖，否则所使用的旧版本将与执行的查询不兼容：

**Maven**

```xml
<dependency>
    <groupId>co.elastic.clients</groupId>
    <artifactId>elasticsearch-java</artifactId>
    <version>8.13.3</version>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'co.elastic.clients:elasticsearch-java:8.13.3'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或快照仓库添加到你的构建文件中。

该向量存储实现可以为你初始化所需的模式，但你必须显式启用——在相应的构造器中指定 `initializeSchema` 布尔值，或者在 `application.properties` 文件中设置 `...initialize-schema=true`。或者你也可以选择不初始化，而是用 Elasticsearch 客户端手动创建索引；当索引需要高级映射或额外配置时，这种做法很有用。

> **注意**：这是一项破坏性变更！在早期版本的 Spring AI 中，模式初始化是默认发生的。

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与可用的配置选项。这些属性也可以通过配置 `ElasticsearchVectorStoreOptions` Bean 来设置。

此外，你还需要一个配置好的 `EmbeddingModel` Bean。更多信息参见 [[032 Embedding Models|EmbeddingModel]] 一节。

现在你可以在应用中把 `ElasticsearchVectorStore` 作为向量存储自动装配。

```java
@Autowired VectorStore vectorStore;

// ...

List <Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to Elasticsearch
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = this.vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration Properties)

要连接 Elasticsearch 并使用 `ElasticsearchVectorStore`，你需要提供实例的访问细节。简单的配置既可以通过 Spring Boot 的 `application.yml` 提供：

```yaml
spring:
  elasticsearch:
    uris: <elasticsearch instance URIs>
    username: <elasticsearch username>
    password: <elasticsearch password>
  ai:
    vectorstore:
      elasticsearch:
        initialize-schema: true
        index-name: custom-index
        dimensions: 1536
        similarity: cosine
```

以 `spring.elasticsearch.*` 开头的 Spring Boot 属性用于配置 Elasticsearch 客户端：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.elasticsearch.connection-timeout` | 与 Elasticsearch 通信时使用的连接超时。 | `1s` |
| `spring.elasticsearch.password` | 与 Elasticsearch 认证所用的密码。 | - |
| `spring.elasticsearch.username` | 与 Elasticsearch 认证所用的用户名。 | - |
| `spring.elasticsearch.uris` | 要使用的 Elasticsearch 实例的逗号分隔列表。 | `http://localhost:9200` |
| `spring.elasticsearch.path-prefix` | 添加到每个发往 Elasticsearch 请求路径上的前缀。 | - |
| `spring.elasticsearch.restclient.sniffer.delay-after-failure` | 失败后调度的嗅探（sniff）执行的延迟。 | `1m` |
| `spring.elasticsearch.restclient.sniffer.interval` | 连续常规嗅探执行之间的间隔。 | `5m` |
| `spring.elasticsearch.restclient.ssl.bundle` | SSL bundle 名称。 | - |
| `spring.elasticsearch.socket-keep-alive` | 是否在客户端与 Elasticsearch 之间启用 socket keep alive。 | `false` |
| `spring.elasticsearch.socket-timeout` | 与 Elasticsearch 通信时使用的 socket 超时。 | `30s` |

以 `spring.ai.vectorstore.elasticsearch.*` 开头的属性用于配置 `ElasticsearchVectorStore`：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.elasticsearch.initialize-schema` | 是否初始化所需模式 | `false` |
| `spring.ai.vectorstore.elasticsearch.index-name` | 用于存储向量的索引名 | `spring-ai-document-index` |
| `spring.ai.vectorstore.elasticsearch.dimensions` | 向量中的维度数 | `1536` |
| `spring.ai.vectorstore.elasticsearch.similarity` | 要使用的相似度函数 | `cosine` |
| `spring.ai.vectorstore.elasticsearch.embedding-field-name` | 用于搜索的向量字段名 | `embedding` |

可用的相似度函数如下：

* `cosine` - 默认值，适合大多数用例。度量向量之间的余弦相似度。
* `l2_norm` - 向量之间的欧氏距离。值越小表示相似度越高。
* `dot_product` - 对归一化向量（例如 OpenAI 嵌入）性能最佳。

关于每一项的更多细节，参见 Elasticsearch 文档中关于[稠密向量（dense vector）](https://www.elastic.co/guide/en/elasticsearch/reference/master/dense-vector.html#dense-vector-params)的内容。

## 元数据过滤 (Metadata Filtering)

你也可以在 Elasticsearch 上使用通用的、可移植的[[084 Vector Databases|元数据过滤器]]。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(SearchRequest.builder()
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

> **注意**：这些（可移植的）过滤表达式会自动转换为 Elasticsearch 专有的 [Query string query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html)。

例如，这个可移植过滤表达式：

```sql
author in ['john', 'jill'] && 'article_type' == 'blog'
```

会被转换为 Elasticsearch 专有的过滤格式：

```text
(metadata.author:john OR jill) AND metadata.article_type:blog
```

## 手动配置 (Manual Configuration)

除了使用 Spring Boot 自动配置，你也可以手动配置 Elasticsearch 向量存储。这样做需要把 `spring-ai-elasticsearch-store` 添加到你的项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-elasticsearch-store</artifactId>
</dependency>
```

或添加到 Gradle `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-elasticsearch-store'
}
```

创建一个 Elasticsearch `Rest5Client` Bean。关于自定义 `Rest5Client` 配置的更深入信息，请阅读 [Elasticsearch 文档](https://www.elastic.co/guide/en/elasticsearch/client/java-api-client/current/java-rest-low-usage-initialization.html)。

```java
@Bean
public Rest5Client restClient() {
    return Rest5Client.builder(new HttpHost("<host>", 9200, "http"))
        .setDefaultHeaders(new Header[]{
            new BasicHeader("Authorization", "Basic <encoded username and password>")
        })
        .build();
}
```

然后使用 builder 模式创建 `ElasticsearchVectorStore` Bean：

```java
@Bean
public VectorStore vectorStore(Rest5Client restClient, EmbeddingModel embeddingModel) {
    ElasticsearchVectorStoreOptions options = new ElasticsearchVectorStoreOptions();
    options.setIndexName("custom-index");    // Optional: defaults to "spring-ai-document-index"
    options.setSimilarity(COSINE);           // Optional: defaults to COSINE
    options.setDimensions(1536);             // Optional: defaults to model dimensions or 1536

    return ElasticsearchVectorStore.builder(restClient, embeddingModel)
        .options(options)                     // Optional: use custom options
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

## 访问原生客户端 (Accessing the Native Client)

Elasticsearch 向量存储实现通过 `getNativeClient()` 方法提供对底层原生 Elasticsearch 客户端（`ElasticsearchClient`）的访问：

```java
ElasticsearchVectorStore vectorStore = context.getBean(ElasticsearchVectorStore.class);
Optional<ElasticsearchClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    ElasticsearchClient client = nativeClient.get();
    // Use the native client for Elasticsearch-specific operations
}
```

原生客户端让你可以使用 Elasticsearch 特有的功能与操作，这些可能并未通过 `VectorStore` 接口暴露出来。

## Upsert 支持 (Upsert support) — 2.1 新增

`ElasticsearchVectorStore` 实现了 `upsert(List<EmbeddedDocument>)`，因此你可以把文档连同在别处计算的嵌入向量一起写入，而不必让存储做嵌入。再次写入相同 id 会替换已有行，因此用稳定 id 重跑不会产生重复。

详见 [[084 Vector Databases|写入用户提供的嵌入向量 (Writing User-Supplied Embeddings)]]。

## 相关笔记

- [[084 Vector Databases]]
- [[032 Embedding Models]]
- [[097 OpenSearch]]
