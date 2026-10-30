---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/weaviate.html
status: 已完成
---

# Weaviate (Weaviate)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/weaviate.html（Spring AI 2.0.2 Reference）

本节带你完成把 Weaviate VectorStore 配置为存储文档向量嵌入并执行相似度搜索的全过程。

[Weaviate](https://weaviate.io/) 是一个开源的向量数据库，让你可以存储来自你所喜爱机器学习模型的数据对象和向量嵌入，并无缝扩展到数十亿个数据对象。它提供存储文档向量嵌入、内容与元数据的工具，并能通过这些向量嵌入进行搜索，包括元数据过滤。

## 前提条件 (Prerequisites)

* 一个正在运行的 Weaviate 实例。可选方式：
    * [Weaviate 云服务](https://console.weaviate.cloud/)（需要创建账号并获取 API key）
    * [Docker 容器](https://weaviate.io/developers/weaviate/installation/docker)
* 如果需要，为 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 准备 API key，用于生成由 `WeaviateVectorStore` 存储的向量嵌入。

## 依赖 (Dependencies)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

把 Weaviate Vector Store 依赖添加到项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-weaviate-store</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-weaviate-store'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

## 配置 (Configuration)

要连接到 Weaviate 并使用 `WeaviateVectorStore`，你需要提供实例的访问详细信息。配置可以通过 Spring Boot 的 `application.properties` 提供：

```properties
spring.ai.vectorstore.weaviate.host=<host_of_your_weaviate_instance>
spring.ai.vectorstore.weaviate.scheme=<http_or_https>
spring.ai.vectorstore.weaviate.api-key=<your_api_key>
# API key if needed, e.g. OpenAI
spring.ai.openai.api-key=<api-key>
```

如果你更愿意用环境变量传递 API key 等敏感信息，有多种选择：

### 选项 1：使用 Spring Expression Language（SpEL）(Option 1: Using Spring Expression Language (SpEL))

你可以使用自定义环境变量名，并在应用配置中引用它们：

```yaml
# In application.yml
spring:
  ai:
    vectorstore:
      weaviate:
        host: ${WEAVIATE_HOST}
        scheme: ${WEAVIATE_SCHEME}
        api-key: ${WEAVIATE_API_KEY}
    openai:
      api-key: ${OPENAI_API_KEY}
```

```bash
# In your environment or .env file
export WEAVIATE_HOST=<host_of_your_weaviate_instance>
export WEAVIATE_SCHEME=<http_or_https>
export WEAVIATE_API_KEY=<your_api_key>
export OPENAI_API_KEY=<api-key>
```

### 选项 2：以编程方式访问环境变量 (Option 2: Accessing Environment Variables Programmatically)

另一种方式是在 Java 代码中访问环境变量：

```java
String weaviateApiKey = System.getenv("WEAVIATE_API_KEY");
String openAiApiKey = System.getenv("OPENAI_API_KEY");
```

> **注意**：如果你选择编写 shell 脚本管理环境变量，请务必在启动应用之前通过 "sourcing" 该文件来执行它，即 `source <your_script_name>.sh`。

## 自动配置 (Auto-configuration)

Spring AI 为 Weaviate Vector Store 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-weaviate</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-weaviate'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

请查看向量存储的[配置参数](#weaviatevectorstore-属性-weaviatevectorstore-properties)列表，了解默认值与配置选项。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或 Snapshot 仓库添加到你的构建文件。

此外，你还需要一个已配置好的 `EmbeddingModel` Bean。更多信息请参阅 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 一节。

下面是所需 Bean 的一个示例：

```java
@Bean
public EmbeddingModel embeddingModel() {
    // Retrieve API key from a secure source or environment variable
    String apiKey = System.getenv("OPENAI_API_KEY");

    // Can be any other EmbeddingModel implementation
    return new OpenAiEmbeddingModel(OpenAiEmbeddingOptions.builder().apiKey(apiKey).build());
}
```

现在你可以在应用中自动装配 `WeaviateVectorStore` 作为向量存储。

## 手动配置 (Manual Configuration)

除了使用 Spring Boot 自动配置，你也可以用 builder 模式手动配置 `WeaviateVectorStore`：

```java
@Bean
public WeaviateClient weaviateClient() {
    return new WeaviateClient(new Config("http", "localhost:8080"));
}

@Bean
public VectorStore vectorStore(WeaviateClient weaviateClient, EmbeddingModel embeddingModel) {
    return WeaviateVectorStore.builder(weaviateClient, embeddingModel)
        .options(options)                              // Optional: use custom options
        .consistencyLevel(ConsistentLevel.QUORUM)      // Optional: defaults to ConsistentLevel.ONE
        .filterMetadataFields(List.of(                 // Optional: fields that can be used in filters
            MetadataField.text("country"),
            MetadataField.number("year")))
        .build();
}
```

## 元数据过滤 (Metadata filtering)

你也可以在 Weaviate 向量存储上使用通用的、可移植的[[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|元数据过滤]]。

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

> **注意**：这些（可移植的）过滤表达式会被自动转换为 Weaviate 专有的 [where 过滤器](https://weaviate.io/developers/weaviate/api/graphql/filters)。

例如，这个可移植的过滤表达式：

```sql
country in ['UK', 'NL'] && year >= 2020
```

会被转换成 Weaviate GraphQL 专有的过滤格式：

```none
operator: And
operands:
    [{
        operator: Or
        operands:
            [{
                path: ["meta_country"]
                operator: Equal
                valueText: "UK"
            },
            {
                path: ["meta_country"]
                operator: Equal
                valueText: "NL"
            }]
    },
    {
        path: ["meta_year"]
        operator: GreaterThanEqual
        valueNumber: 2020
    }]
```

## 在 Docker 中运行 Weaviate (Run Weaviate in Docker)

要快速搭建一个本地 Weaviate 实例，可以在 Docker 中运行它：

```bash
docker run -it --rm --name weaviate \
    -e AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true \
    -e PERSISTENCE_DATA_PATH=/var/lib/weaviate \
    -e QUERY_DEFAULTS_LIMIT=25 \
    -e DEFAULT_VECTORIZER_MODULE=none \
    -e CLUSTER_HOSTNAME=node1 \
    -p 8080:8080 \
    semitechnologies/weaviate:1.31.22
```

这会启动一个可通过 http://localhost:8080 访问的 Weaviate 实例。

## WeaviateVectorStore 属性 (WeaviateVectorStore properties)

你可以在 Spring Boot 配置中使用以下属性来自定义 Weaviate 向量存储。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.weaviate.host` | Weaviate 服务器的主机 | localhost:8080 |
| `spring.ai.vectorstore.weaviate.scheme` | 连接协议 | http |
| `spring.ai.vectorstore.weaviate.api-key` | 用于鉴权的 API key | |
| `spring.ai.vectorstore.weaviate.object-class` | 用于存储文档的类名。 | SpringAiWeaviate |
| `spring.ai.vectorstore.weaviate.content-field-name` | 内容字段名 | content |
| `spring.ai.vectorstore.weaviate.meta-field-prefix` | 元数据字段前缀 | meta_ |
| `spring.ai.vectorstore.weaviate.consistency-level` | 在一致性与速度之间期望的权衡 | ConsistentLevel.ONE |
| `spring.ai.vectorstore.weaviate.filter-field` | 配置可用于过滤的元数据字段。格式：spring.ai.vectorstore.weaviate.filter-field.<field-name>=<field-type> | |

> **提示**：对象类名应大写字母开头，字段名应小写字母开头。参见[数据对象概念](https://weaviate.io/developers/weaviate/concepts/data#data-object-concepts)。

## 访问原生客户端 (Accessing the Native Client)

Weaviate Vector Store 实现通过 `getNativeClient()` 方法提供对底层原生 Weaviate 客户端（`WeaviateClient`）的访问：

```java
WeaviateVectorStore vectorStore = context.getBean(WeaviateVectorStore.class);
Optional<WeaviateClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    WeaviateClient client = nativeClient.get();
    // Use the native client for Weaviate-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 Weaviate 专有特性与操作。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)]]
