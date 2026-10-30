---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/gemfire.html
status: 已完成
---

# GemFire (GemFire)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/gemfire.html（Spring AI 2.0.2 Reference）

本节将引导你配置 `GemFireVectorStore`，以存储文档嵌入并执行相似度搜索。

[GemFire](https://tanzu.vmware.com/gemfire) 是一个分布式、内存中的键值存储，能以极快的速度执行读写操作。它提供高可用的并行消息队列、持续可用性和事件驱动架构，让你可以动态扩展而无需停机。随着支撑高性能实时应用的数据规模需求增长，GemFire 可以轻松线性扩展。

[GemFire VectorDB](https://docs.vmware.com/en/VMware-GemFire-VectorDB/1.0/gemfire-vectordb/overview.html) 扩展了 GemFire 的能力，作为一个多用途向量数据库，能够高效存储、检索并执行向量相似度搜索。

## 前提条件 (Prerequisites)

1. 一个启用了 GemFire VectorDB 扩展的 GemFire 集群
- [安装 GemFire VectorDB 扩展](https://docs.vmware.com/en/VMware-GemFire-VectorDB/1.0/gemfire-vectordb/install.html)

2. 一个用于计算文档嵌入的 `EmbeddingModel` Bean。更多信息参见 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 一节。一种可以在你本机本地运行的方案是 [[Java/Spring AI/Reference/Models/embeddings/041 ONNX Transformers|ONNX]] 与 all-MiniLM-L6-v2 Sentence Transformers。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置与启动器模块的 artifact 名称发生了重大变化。更多信息请参见[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

把 GemFire VectorStore 的 Spring Boot 启动器添加到项目的 Maven 构建文件 `pom.xml` 中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-gemfire</artifactId>
</dependency>
```

或添加到 Gradle `build.gradle` 文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-gemfire'
}
```

### 配置属性 (Configuration properties)

你可以在 Spring Boot 配置中使用以下属性进一步配置 `GemFireVectorStore`。

| 属性 | 默认值 |
| --- | --- |
| `spring.ai.vectorstore.gemfire.host` | localhost |
| `spring.ai.vectorstore.gemfire.port` | 8080 |
| `spring.ai.vectorstore.gemfire.initialize-schema` | `false` |
| `spring.ai.vectorstore.gemfire.index-name` | spring-ai-gemfire-store |
| `spring.ai.vectorstore.gemfire.beam-width` | 100 |
| `spring.ai.vectorstore.gemfire.max-connections` | 16 |
| `spring.ai.vectorstore.gemfire.vector-similarity-function` | COSINE |
| `spring.ai.vectorstore.gemfire.fields` | [] |
| `spring.ai.vectorstore.gemfire.buckets` | 0 |
| `spring.ai.vectorstore.gemfire.username` | null |
| `spring.ai.vectorstore.gemfire.password` | null |
| `spring.ai.vectorstore.gemfire.token` | null |

## 手动配置 (Manual Configuration)

如果只想使用 `GemFireVectorStore` 而不使用 Spring Boot 的自动配置，请把以下依赖添加到项目的 Maven `pom.xml` 中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-gemfire-store</artifactId>
</dependency>
```

Gradle 用户请把以下内容添加到 `build.gradle` 文件的 dependencies 块中，以便只使用 `GemFireVectorStore`：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-gemfire-store'
}
```

## 用法 (Usage)

下面是一个示例，它创建 `GemfireVectorStore` 实例，而不是使用自动配置：

```java
@Bean
public GemFireVectorStore vectorStore(EmbeddingModel embeddingModel) {
    return GemFireVectorStore.builder(embeddingModel)
        .host("localhost")
        .port(7071)
        .username("my-user-name")
        .password("my-password")
        .indexName("my-vector-index")
        .fields(new String[] {"country", "year", "activationDate"}) // Optional: fields for metadata filtering
        .initializeSchema(true)
        .build();
}
```

> **注意**：默认配置会连接到 `localhost:8080` 上的 GemFire 集群。

- 在你的应用中创建若干文档：

```java
List<Document> documents = List.of(
   new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("country", "UK", "year", 2020)),
   new Document("The World is Big and Salvation Lurks Around the Corner", Map.of()),
   new Document("You walk forward facing the past and you turn back toward the future.", Map.of("country", "NL", "year", 2023)));
```

- 把这些文档添加到向量存储：

```java
vectorStore.add(documents);
```

- 然后通过相似度搜索检索文档：

```java
List<Document> results = vectorStore.similaritySearch(
   SearchRequest.builder().query("Spring").topK(5).build());
```

你应该会检索到包含文本 "Spring AI rocks!!" 的文档。

你也可以用相似度阈值限制结果数量：

```java
List<Document> results = vectorStore.similaritySearch(
   SearchRequest.builder().query("Spring").topK(5)
      .similarityThreshold(0.5d).build());
```

## 元数据过滤 (Metadata Filtering)

你也可以在 GemFire VectorStore 上使用通用的、可移植的[[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|元数据过滤器]]。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(SearchRequest.builder()
        .query("The World")
        .topK(5)
        .similarityThreshold(0.7)
        .filterExpression("country == 'BG' && year >= 2020").build());
```

或者以编程方式使用 `Filter.Expression` DSL：

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();

vectorStore.similaritySearch(SearchRequest.builder()
        .query("The World")
        .topK(5)
        .similarityThreshold(0.7)
        .filterExpression(b.and(
                b.eq("country", "BG"),
                b.gte("year", 2020)).build()).build());
```

> **注意**：这些（可移植的）过滤表达式会自动转换为 GemFire VectorDB 专有的查询格式。

例如，这个可移植过滤表达式：

```sql
country == 'BG' && year >= 2020
```

会被转换为 GemFire VectorDB 专有的过滤格式：

```text
country:BG AND year:[2020 TO *]
```

GemFire VectorStore 支持范围广泛的过滤操作：

* **相等**：`country == 'BG'` → `country:BG`
* **不等**：`city != 'Sofia'` → `city: NOT Sofia`
* **大于**：`year > 2020` → `year:{2020 TO *]`
* **大于或等于**：`year >= 2020` → `year:[2020 TO *]`
* **小于**：`year < 2025` → `year:[* TO 2025}`
* **小于或等于**：`year <= 2025` → `year:[* TO 2025]`
* **IN**：`country in ['BG', 'NL']` → `country:(BG OR NL)`
* **NOT IN**：`country nin ['BG', 'NL']` → `NOT country:(BG OR NL)`
* **AND/OR**：用于组合条件的逻辑运算符
* **分组**：使用圆括号构建复杂表达式
* **日期过滤**：日期值采用 ISO 8601 格式（例如 `2024-01-07T14:29:12Z`）

> **重要**：要在 GemFire VectorStore 上使用元数据过滤，你必须在创建向量存储时指定可被过滤的元数据字段。这通过 builder 中的 `fields` 参数完成：

```java
GemFireVectorStore.builder(embeddingModel)
    .fields(new String[] {"country", "year", "activationDate"})
    .build();
```

或者通过配置属性：

```properties
spring.ai.vectorstore.gemfire.fields=country,year,activationDate
```

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/041 ONNX Transformers]]
- [[Java/Spring AI/Reference/Vector Databases/102 Redis]]
