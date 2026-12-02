---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html
status: 已完成
---

# PGVector (PGVector)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **`distance` 成为保留元数据键**：`PgVectorStore` 把计算出的相似度距离写入文档元数据 `distance`（`DocumentMetadata.DISTANCE`）；若文档自身已有 `distance` 键，不再覆盖而是保留原值并记录 `WARN`。请改用 `Document.getScore()`（返回 `1.0 - distance`）读取相似度；领域字段建议避开 `distance` 命名。
> - 启动时先查找已存在的表再询问嵌入模型，且不校验声明为普通 `vector` 的列（向量维度改由存储决定）。

本节带你完成把 PGvector `VectorStore` 配置为存储文档向量嵌入并执行相似度搜索的全过程。

[PGvector](https://github.com/pgvector/pgvector) 是 PostgreSQL 的开源扩展，可对机器学习生成的向量嵌入进行存储和搜索。它提供多种能力，让用户既能找出精确最近邻，也能找出近似最近邻。它被设计为可以与其他 PostgreSQL 特性（包括索引与查询）无缝配合工作。

## 前提条件 (Prerequisites)

首先，你需要访问一个已启用 `vector`、`hstore` 和 `uuid-ossp` 扩展的 PostgreSQL 实例。

> **提示**：你可以通过 [Docker Compose](https://docs.spring.io/spring-ai/reference/api/docker-compose.html) 或 [Testcontainers](https://docs.spring.io/spring-ai/reference/api/testcontainers.html) 把 PGvector 数据库作为 Spring Boot dev service 运行。另一种方式是通过文末[在本地搭建 Postgres/PGVector](#在本地运行-postgres--pgvector-数据库-run-postgres--pgvector-db-locally) 附录，用 Docker 容器在本地搭建数据库。

在启动时，如果显式启用了模式初始化特性，`PgVectorStore` 会尝试安装所需的数据库扩展，并在不存在时创建所需的 `vector_store` 表及其索引。

或者，你也可以像下面这样手动完成：

```sql
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS hstore;
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE IF NOT EXISTS vector_store (
	id uuid DEFAULT uuid_generate_v4() PRIMARY KEY,
	content text,
	metadata json,
	embedding vector(1536) // 1536 is the default embedding dimension
);

CREATE INDEX ON vector_store USING HNSW (embedding vector_cosine_ops);
```

> **提示**：如果你使用不同的维度，请把 `1536` 替换为实际的向量嵌入维度。PGvector 的 HNSW 索引最多支持 2000 维。

接下来，如果需要，为 [[032 Embedding Models|EmbeddingModel]] 准备 API key，用于生成由 `PgVectorStore` 存储的向量嵌入。

## 自动配置 (Auto-Configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

然后把 PgVectorStore 的 boot starter 依赖添加到项目中：

```xml
<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-starter-vector-store-pgvector</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-pgvector'
}
```

向量存储实现可以替你初始化所需的模式，但你必须通过在合适的构造函数中指定 `initializeSchema` 布尔值，或在 `application.properties` 文件中设置 `...initialize-schema=true` 来显式启用。

> **注意**：这是一个破坏性变更！在早期版本的 Spring AI 中，该模式初始化默认就会执行。

向量存储还需要一个 `EmbeddingModel` 实例来计算文档的向量嵌入。你可以从可用的 [[032 Embedding Models|EmbeddingModel 实现]]中选择一个。

例如，要使用 [[042 OpenAI|OpenAI EmbeddingModel]]，请把下面的依赖添加到项目中：

```xml
<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或 Snapshot 仓库添加到你的构建文件。

要连接并配置 `PgVectorStore`，你需要提供实例的访问详细信息。通过 Spring Boot 的 `application.yml` 可以提供简单配置。

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/postgres
    username: postgres
    password: postgres
  ai:
    vectorstore:
      pgvector:
        index-type: HNSW
        distance-type: COSINE_DISTANCE
        dimensions: 1536
        max-document-batch-size: 10000 # Optional: Maximum number of documents per batch
```

> **提示**：如果你通过 [Docker Compose](https://docs.spring.io/spring-boot/reference/features/dev-services.html#features.dev-services.docker-compose) 或 [Testcontainers](https://docs.spring.io/spring-boot/reference/features/dev-services.html#features.dev-services.testcontainers) 把 PGvector 作为 Spring Boot dev service 运行，则无需配置 URL、用户名和密码，因为 Spring Boot 会自动配置它们。

> **提示**：请查看[配置参数](#配置属性-configuration-properties)列表，了解默认值与配置选项。

现在你可以在应用中自动装配 `VectorStore` 并使用它：

```java
@Autowired VectorStore vectorStore;

// ...

List<Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to PGVector
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = this.vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration properties)

你可以在 Spring Boot 配置中使用以下属性来自定义 PGVector 向量存储。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.pgvector.index-type` | 最近邻搜索索引类型。可选值：`NONE`——精确最近邻搜索；`IVFFlat`——索引把向量划分成多个列表，然后只搜索与查询向量最接近的那些列表的子集，构建时间更短、内存占用比 HNSW 少，但查询性能（在速度与召回率的权衡上）较低；`HNSW`——创建多层图，构建时间更长、内存占用比 IVFFlat 多，但查询性能更好。它没有 IVFFlat 那样的训练步骤，因此即使表中没有任何数据也能创建索引。 | HNSW |
| `spring.ai.vectorstore.pgvector.distance-type` | 搜索距离类型。默认为 `COSINE_DISTANCE`。但如果向量被归一化为长度 1，可使用 `EUCLIDEAN_DISTANCE` 或 `NEGATIVE_INNER_PRODUCT` 以获得最佳性能。 | COSINE_DISTANCE |
| `spring.ai.vectorstore.pgvector.dimensions` | 向量嵌入维度。若未显式指定，PgVectorStore 会从所提供的 `EmbeddingModel` 中获取维度。维度在建表时设置到嵌入列上。如果修改了维度，也必须重新创建 `vector_store` 表。 | - |
| `spring.ai.vectorstore.pgvector.remove-existing-vector-store-table` | 启动时删除已存在的 `vector_store` 表。 | false |
| `spring.ai.vectorstore.pgvector.initialize-schema` | 是否初始化所需的模式 | false |
| `spring.ai.vectorstore.pgvector.schema-name` | 向量存储的模式名称 | `public` |
| `spring.ai.vectorstore.pgvector.table-name` | 向量存储的表名称 | `vector_store` |
| `spring.ai.vectorstore.pgvector.schema-validation` | 启用模式名与表名校验，确保它们是合法且已存在的对象。 | false |
| `spring.ai.vectorstore.pgvector.max-document-batch-size` | 单批次中处理的最大文档数量。 | 10000 |

> **提示**：如果你配置了自定义的模式名和/或表名，请考虑通过设置 `spring.ai.vectorstore.pgvector.schema-validation=true` 来启用模式校验。这可确保名称的正确性，并降低 SQL 注入攻击的风险。

## 元数据过滤 (Metadata filtering)

你可以在 PgVector 向量存储上使用通用的、可移植的[[084 Vector Databases|元数据过滤]]。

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

> **注意**：这些过滤表达式会被转换为 PostgreSQL JSON path 表达式，以实现高效的元数据过滤。

## 手动配置 (Manual Configuration)

如果不使用 Spring Boot 自动配置，你也可以手动配置 `PgVectorStore`。为此需要把 PostgreSQL 连接和 `JdbcTemplate` 自动配置依赖添加到项目中：

```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>

<dependency>
	<groupId>org.postgresql</groupId>
	<artifactId>postgresql</artifactId>
	<scope>runtime</scope>
</dependency>

<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-pgvector-store</artifactId>
</dependency>
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

要在应用中配置 PgVector，可以使用以下设置：

```java
@Bean
public VectorStore vectorStore(JdbcTemplate jdbcTemplate, EmbeddingModel embeddingModel) {
    return PgVectorStore.builder(jdbcTemplate, embeddingModel)
        .dimensions(1536)                    // Optional: defaults to model dimensions or 1536
        .distanceType(COSINE_DISTANCE)       // Optional: defaults to COSINE_DISTANCE
        .indexType(HNSW)                     // Optional: defaults to HNSW
        .initializeSchema(true)              // Optional: defaults to false
        .schemaName("public")                // Optional: defaults to "public"
        .vectorTableName("vector_store")     // Optional: defaults to "vector_store"
        .maxDocumentBatchSize(10000)         // Optional: defaults to 10000
        .build();
}
```

## 在本地运行 Postgres & PGVector 数据库 (Run Postgres & PGVector DB locally)

```bash
docker run -it --rm --name postgres -p 5432:5432 -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres pgvector/pgvector
```

你可以像这样连接到该服务器：

```bash
psql -U postgres -h localhost -p 5432
```

## 访问原生客户端 (Accessing the Native Client)

PGVector Store 实现通过 `getNativeClient()` 方法提供对底层原生 JDBC 客户端（`JdbcTemplate`）的访问：

```java
PgVectorStore vectorStore = context.getBean(PgVectorStore.class);
Optional<JdbcTemplate> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    JdbcTemplate jdbc = nativeClient.get();
    // Use the native client for PostgreSQL-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 PostgreSQL 专有特性与操作。

## 相关笔记

- [[084 Vector Databases]]
- [[032 Embedding Models]]
- [[042 OpenAI]]
- [[107 Development-time Services]]
