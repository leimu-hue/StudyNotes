---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/typesense.html
status: 已完成
---

# Typesense (Typesense)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/typesense.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.0.3 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：`TypesenseFilterExpressionConverter` 不再把过滤值序列化为 JSON：字符串值改用反引号字面量界定（`metadata.country: \`BG\``），包含反引号的值以 `IllegalArgumentException` 被拒绝，`java.util.Date` 值改以 epoch 毫秒输出（修复了此前日期过滤无法匹配的问题）。若测试中对转换结果做了精确断言需同步更新。

本节带你完成把 `TypesenseVectorStore` 配置为存储文档向量嵌入并执行相似度搜索的全过程。

[Typesense](https://typesense.org) 是一个开源的、可容忍拼写错误的搜索引擎，针对低于 50 毫秒的即时搜索进行了优化，同时提供直观的开发者体验。它提供向量搜索能力，让你可以在常规搜索数据之外存储和查询高维向量。

## 前提条件 (Prerequisites)

* 一个正在运行的 Typesense 实例。可选方式：
    * [Typesense Cloud](https://typesense.org/docs/guide/install-typesense.html)（推荐）
    * [Docker](https://hub.docker.com/r/typesense/typesense/) 镜像 _typesense/typesense:latest_
* 如果需要，为 [[032 Embedding Models|EmbeddingModel]] 准备 API key，用于生成由 `TypesenseVectorStore` 存储的向量嵌入。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Typesense Vector Store 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-typesense</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-typesense'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与配置选项。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或 Snapshot 仓库添加到你的构建文件。

向量存储实现可以替你初始化所需的模式，但你必须通过在 `application.properties` 文件中设置 `...initialize-schema=true` 来显式启用。

此外，你还需要一个已配置好的 `EmbeddingModel` Bean。更多信息请参阅 [[032 Embedding Models|EmbeddingModel]] 一节。

现在你可以在应用中自动装配 `TypesenseVectorStore` 作为向量存储：

```java
@Autowired VectorStore vectorStore;

// ...

List<Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to Typesense
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration Properties)

要连接到 Typesense 并使用 `TypesenseVectorStore`，你需要提供实例的访问详细信息。通过 Spring Boot 的 `application.yml` 可以提供简单配置：

```yaml
spring:
  ai:
    vectorstore:
      typesense:
        initialize-schema: true
        collection-name: vector_store
        embedding-dimension: 1536
        client:
          protocol: http
          host: localhost
          port: 8108
          api-key: xyz
```

以 `spring.ai.vectorstore.typesense.*` 开头的属性用于配置 `TypesenseVectorStore`：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.typesense.initialize-schema` | 是否初始化所需的模式 | `false` |
| `spring.ai.vectorstore.typesense.collection-name` | 存储向量的集合名称 | `vector_store` |
| `spring.ai.vectorstore.typesense.embedding-dimension` | 向量中的维度数量 | `1536` |
| `spring.ai.vectorstore.typesense.client.protocol` | HTTP 协议 | `http` |
| `spring.ai.vectorstore.typesense.client.host` | 主机名 | `localhost` |
| `spring.ai.vectorstore.typesense.client.port` | 端口 | `8108` |
| `spring.ai.vectorstore.typesense.client.api-key` | API Key | `xyz` |

## 手动配置 (Manual Configuration)

如果不使用 Spring Boot 自动配置，你也可以手动配置 Typesense 向量存储。为此需要把 `spring-ai-typesense-store` 添加到项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-typesense-store</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-typesense-store'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

创建 Typesense `Client` Bean：

```java
@Bean
public Client typesenseClient() {
    List<Node> nodes = new ArrayList<>();
    nodes.add(new Node("http", "localhost", "8108"));
    Configuration configuration = new Configuration(nodes, Duration.ofSeconds(5), "xyz");
    return new Client(configuration);
}
```

然后使用 builder 模式创建 `TypesenseVectorStore` Bean：

```java
@Bean
public VectorStore vectorStore(Client client, EmbeddingModel embeddingModel) {
    return TypesenseVectorStore.builder(client, embeddingModel)
        .collectionName("custom_vectors")     // Optional: defaults to "vector_store"
        .embeddingDimension(1536)            // Optional: defaults to 1536
        .initializeSchema(true)              // Optional: defaults to false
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

你也可以在 Typesense 向量存储上使用通用的、可移植的[[084 Vector Databases|元数据过滤]]。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(
    SearchRequest.builder()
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

> **注意**：这些（可移植的）过滤表达式会被自动转换为 [Typesense 搜索过滤器](https://typesense.org/docs/0.24.0/api/search.html#filter-parameters)。

例如，这个可移植的过滤表达式：

```sql
country in ['UK', 'NL'] && year >= 2020
```

会被转换成 Typesense 专有的过滤格式：

```none
country: ['UK', 'NL'] && year: >=2020
```

> **注意**：如果你检索文档的顺序与预期不符，或搜索结果不符合预期，请检查你所使用的向量嵌入模型。
>
> 向量嵌入模型可能对搜索结果产生显著影响（例如，如果你的数据是西班牙语，请确保使用西班牙语或多语言的向量嵌入模型）。

## 访问原生客户端 (Accessing the Native Client)

Typesense Vector Store 实现通过 `getNativeClient()` 方法提供对底层原生 Typesense 客户端（`Client`）的访问：

```java
TypesenseVectorStore vectorStore = context.getBean(TypesenseVectorStore.class);
Optional<Client> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    Client client = nativeClient.get();
    // Use the native client for Typesense-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 Typesense 专有特性与操作。

## 相关笔记

- [[084 Vector Databases]]
- [[032 Embedding Models]]
- [[081 Retrieval Augmented Generation (RAG)]]
