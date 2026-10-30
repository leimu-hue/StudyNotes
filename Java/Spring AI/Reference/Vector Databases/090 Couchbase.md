---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/couchbase.html
status: 已完成
---

# Couchbase (Couchbase)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/couchbase.html（Spring AI 2.0.2 Reference）

本节将引导你配置 `CouchbaseSearchVectorStore`，以存储文档嵌入并使用 Couchbase 执行相似度搜索。

[Couchbase](https://docs.couchbase.com/server/current/vector-search/vector-search.html) 是一个分布式 JSON 文档数据库，具备关系型 DBMS 所期望的全部能力。除其他特性外，它允许用户基于向量存储与检索来查询信息。

## 前提条件 (Prerequisites)

一个运行中的 Couchbase 实例。有以下可选方案：

* [Docker](https://hub.docker.com/_/couchbase/)
* [Capella - Couchbase 即服务](https://cloud.couchbase.com/)
* [本地安装 Couchbase](https://www.couchbase.com/downloads/?family=couchbase-server)
* [Couchbase Kubernetes Operator](https://www.couchbase.com/downloads/?family=open-source-kubernetes)

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置与启动器模块的 artifact 名称发生了重大变化。更多信息请参见[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Couchbase 向量存储提供了 Spring Boot 自动配置。要启用它，请把以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-couchbase</artifactId>
</dependency>
```

或添加到 Gradle `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-couchbase'
}
```

> **注意**：Couchbase 向量搜索需要 Couchbase Server 7.6 或更高版本，以及 Java SDK 3.6.0 或更高版本。

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把里程碑仓库和/或快照仓库添加到你的构建文件中。

该向量存储实现可以用默认选项为你初始化配置好的 bucket、scope、collection 与搜索索引，但你必须显式启用——在相应的构造器中指定 `initializeSchema` 布尔值。

> **注意**：这是一项破坏性变更！在早期版本的 Spring AI 中，模式初始化是默认发生的。

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与可用的配置选项。

此外，你还需要一个配置好的 `EmbeddingModel` Bean。更多信息参见 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 一节。

现在你可以在应用中把 `CouchbaseSearchVectorStore` 作为向量存储自动装配。

```java
@Autowired VectorStore vectorStore;

// ...

List <Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to Couchbase
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration Properties)

要连接 Couchbase 并使用 `CouchbaseSearchVectorStore`，你需要提供实例的访问细节。配置可以通过 Spring Boot 的 `application.properties` 提供：

```properties
spring.ai.openai.api-key=<key>
spring.couchbase.connection-string=<conn_string>
spring.couchbase.username=<username>
spring.couchbase.password=<password>
```

如果你更愿意用环境变量承载密码或 API key 等敏感信息，有多种选择：

#### 选项 1：使用 Spring 表达式语言（SpEL）(Option 1: Using Spring Expression Language (SpEL))

你可以使用自定义的环境变量名，并通过 SpEL 在应用配置中引用它们：

```yaml
# In application.yml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
  couchbase:
    connection-string: ${COUCHBASE_CONN_STRING}
    username: ${COUCHBASE_USER}
    password: ${COUCHBASE_PASSWORD}
```

```bash
# In your environment or .env file
export OPENAI_API_KEY=<api-key>
export COUCHBASE_CONN_STRING=<couchbase connection string like couchbase://localhost>
export COUCHBASE_USER=<couchbase username>
export COUCHBASE_PASSWORD=<couchbase password>
```

#### 选项 2：以编程方式访问环境变量 (Option 2: Accessing Environment Variables Programmatically)

或者，你可以在 Java 代码中访问环境变量：

```java
String apiKey = System.getenv("OPENAI_API_KEY");
```

这种做法让你在命名环境变量时拥有灵活性，同时让敏感信息不进入应用配置文件。

> **注意**：如果你选择创建一个 shell 脚本以便后续使用更省事，请务必在启动应用之前先“source”该文件，即 `source <your_script_name>.sh`。

Spring Boot 针对 Couchbase Cluster 的自动配置特性会创建一个 Bean 实例，供 `CouchbaseSearchVectorStore` 使用。

以 `spring.couchbase.*` 开头的 Spring Boot 属性用于配置 Couchbase 集群实例：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.couchbase.connection-string` | Couchbase 连接字符串 | `couchbase://localhost` |
| `spring.couchbase.password` | 与 Couchbase 认证所用的密码。 | - |
| `spring.couchbase.username` | 与 Couchbase 认证所用的用户名。 | - |
| `spring.couchbase.env.io.minEndpoints` | 每个节点的最小 socket 数。 | 1 |
| `spring.couchbase.env.io.maxEndpoints` | 每个节点的最大 socket 数。 | 12 |
| `spring.couchbase.env.io.idleHttpConnectionTimeout` | HTTP 连接在被关闭并移出连接池之前可以保持空闲的时长。 | 1s |
| `spring.couchbase.env.ssl.enabled` | 是否启用 SSL 支持。若提供了 "bundle" 则自动启用，除非另有指定。 | - |
| `spring.couchbase.env.ssl.bundle` | SSL bundle 名称。 | - |
| `spring.couchbase.env.timeouts.connect` | Bucket 连接超时。 | 10s |
| `spring.couchbase.env.timeouts.disconnect` | Bucket 断开连接超时。 | 10s |
| `spring.couchbase.env.timeouts.key-value` | 针对特定键值操作的超时。 | 2500ms |
| `spring.couchbase.env.timeouts.key-value` | 针对特定键值、带持久化级别的操作的超时。 | 10s |
| `spring.couchbase.env.timeouts.key-value-durable` | 针对特定键值、带持久化级别的操作的超时。 | 10s |
| `spring.couchbase.env.timeouts.query` | SQL++ 查询操作超时。 | 75s |
| `spring.couchbase.env.timeouts.view` | 常规视图与地理空间视图操作超时。 | 75s |
| `spring.couchbase.env.timeouts.search` | 搜索服务的超时。 | 75s |
| `spring.couchbase.env.timeouts.analytics` | 分析服务的超时。 | 75s |
| `spring.couchbase.env.timeouts.management` | 管理操作的超时。 | 75s |

以 `spring.ai.vectorstore.couchbase.*` 前缀开头的属性用于配置 `CouchbaseSearchVectorStore`。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.couchbase.index-name` | 用于存储向量的索引名。 | spring-ai-document-index |
| `spring.ai.vectorstore.couchbase.bucket-name` | Couchbase Bucket 名称，即 scope 的父级。 | default |
| `spring.ai.vectorstore.couchbase.scope-name` | Couchbase scope 名称，即 collection 的父级。搜索查询将在该 scope 上下文中执行。 | _default_ |
| `spring.ai.vectorstore.couchbase.collection-name` | 用于存储 Document 的 Couchbase collection 名称。 | _default_ |
| `spring.ai.vectorstore.couchbase.dimensions` | 向量中的维度数。 | 1536 |
| `spring.ai.vectorstore.couchbase.similarity` | 要使用的相似度函数。 | `dot_product` |
| `spring.ai.vectorstore.couchbase.optimization` | 要使用的相似度函数。 | `recall` |
| `spring.ai.vectorstore.couchbase.initialize-schema` | 是否初始化所需模式 | `false` |

可用的相似度函数如下：

* l2_norm
* dot_product

可用的索引优化项如下：

* recall
* latency

关于每一项的更多细节，参见 Couchbase 文档中关于[向量搜索](https://docs.couchbase.com/server/current/search/child-field-options-reference.html)的内容。

## 元数据过滤 (Metadata Filtering)

你可以在 Couchbase 存储上使用通用的、可移植的[元数据过滤器](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_metadata_filters)。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(
    SearchRequest.builder()
    .query("The World")
    .topK(TOP_K)
    .filterExpression("author in ['john', 'jill'] && article_type == 'blog'")
    .build());
```

或者以编程方式使用 `Filter.Expression` DSL：

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();

vectorStore.similaritySearch(SearchRequest.builder()
    .query("The World")
    .topK(TOP_K)
    .filterExpression(b.and(
        b.in("author","john", "jill"),
        b.eq("article_type", "blog")).build())
    .build());
```

> **注意**：这些过滤表达式会被转换为等价的 Couchbase SQL++ 过滤器。

## 手动配置 (Manual Configuration)

除了使用 Spring Boot 自动配置，你也可以手动配置 Couchbase 向量存储。这样做需要把 `spring-ai-couchbase-store` 添加到你的项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-couchbase-store</artifactId>
</dependency>
```

或添加到 Gradle `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-couchbase-store'
}
```

创建一个 Couchbase `Cluster` Bean。关于自定义 Cluster 实例配置的更深入信息，请阅读 [Couchbase 文档](https://docs.couchbase.com/java-sdk/current/hello-world/start-using-sdk.html)。

```java
@Bean
public Cluster cluster() {
    return Cluster.connect("couchbase://localhost", "username", "password");
}

```

然后使用 builder 模式创建 `CouchbaseSearchVectorStore` Bean：

```java
@Bean
public VectorStore couchbaseSearchVectorStore(Cluster cluster,
                                              EmbeddingModel embeddingModel,
                                              Boolean initializeSchema) {
    return CouchbaseSearchVectorStore
            .builder(cluster, embeddingModel)
            .bucketName("test")
            .scopeName("test")
            .collectionName("test")
            .initializeSchema(initializeSchema)
            .build();
}

// This can be any EmbeddingModel implementation.
@Bean
public EmbeddingModel embeddingModel() {
    return OpenAiEmbeddingModel.builder()
            .options(OpenAiEmbeddingOptions.builder().apiKey(this.openaiKey).build())
            .build();
}
```

## 限制 (Limitations)

> **注意**：必须启用以下 Couchbase 服务：Data、Query、Index、Search。虽然 Data 与 Search 可能已经够用，但要支持完整的元数据过滤机制，Query 与 Index 是必需的。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models]]
- [[Java/Spring AI/Reference/Vector Databases/091 Elasticsearch]]
