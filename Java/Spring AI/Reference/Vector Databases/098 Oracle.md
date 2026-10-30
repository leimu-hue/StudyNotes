---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/oracle.html
status: 已完成
---

# Oracle (Oracle)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/oracle.html（Spring AI 2.0.2 Reference）

Oracle Database 23ai（23.4+）的 [AI Vector Search](https://docs.oracle.com/en/database/oracle/oracle-database/23/vecse/overview-ai-vector-search.html) 能力以 Spring AI `VectorStore` 的形式提供，帮助你存储文档向量嵌入并执行相似度搜索。当然，其他所有特性同样可用。

> **提示**：文末「在本地运行 Oracle Database 23ai」附录展示了如何用轻量级 Docker 容器启动数据库。

## 自动配置 (Auto-Configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

首先把 Oracle Vector Store 的 boot starter 依赖添加到项目中：

```xml
<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-starter-vector-store-oracle</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-oracle'
}
```

如果你希望该向量存储替你初始化模式，则需要在合适的构造函数中把 `initializeSchema` 布尔参数传为 true，或在 `application.properties` 文件中设置 `...initialize-schema=true`。

> **注意**：这是一个破坏性变更！在早期版本的 Spring AI 中，该模式初始化默认就会执行。

向量存储还需要一个 `EmbeddingModel` 实例来计算文档的向量嵌入。你可以从可用的 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel 实现]]中选择一个。

例如，要使用 [[Java/Spring AI/Reference/Models/embeddings/042 OpenAI|OpenAI EmbeddingModel]]，请把下面的依赖添加到项目中：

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

要连接并配置 `OracleVectorStore`，你需要提供数据库的访问详细信息。简单配置既可以通过 Spring Boot 的 `application.yml` 提供：

```yaml
spring:
  datasource:
    url: jdbc:oracle:thin:@//localhost:1521/freepdb1
    username: mlops
    password: mlops
  ai:
    vectorstore:
      oracle:
        index-type: IVF
        distance-type: COSINE
        dimensions: 1536
```

> **提示**：请查看下文的「配置属性」列表，了解默认值与配置选项。

现在你可以在应用中自动装配 `OracleVectorStore` 并使用它：

```java
@Autowired VectorStore vectorStore;

// ...

List<Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to Oracle Vector Store
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = this.vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 配置属性 (Configuration properties)

你可以在 Spring Boot 配置中使用以下属性来自定义 `OracleVectorStore`。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.oracle.index-type` | 最近邻搜索索引类型。可选值：`NONE`——精确最近邻搜索；`IVF`——倒排扁平文件（Inverted Flat File）索引，构建时间更短、内存占用比 HNSW 少，但查询性能（在速度与召回率的权衡上）较低；`HNSW`——创建多层图，构建时间更长、内存占用比 IVF 多，但查询性能更好。 | NONE |
| `spring.ai.vectorstore.oracle.distance-type` | 搜索距离类型，可选 `COSINE`（默认）、`DOT`、`EUCLIDEAN`、`EUCLIDEAN_SQUARED` 和 `MANHATTAN`。注意：如果向量已归一化，可使用 `DOT` 或 `COSINE` 以获得最佳性能。 | COSINE |
| `spring.ai.vectorstore.oracle.forced-normalization` | 允许在插入之前以及相似度搜索之前启用向量归一化（若为 true）。小心：要使用向量数据库的「搜索请求相似度阈值」能力，必须把它设为 true。注意：如果向量已归一化，可使用 `DOT` 或 `COSINE` 以获得最佳性能。 | false |
| `spring.ai.vectorstore.oracle.dimensions` | 向量嵌入维度。若未显式指定，`OracleVectorStore` 将允许最大值：65535。维度在建表时设置到嵌入列上。如果修改了维度，也必须重新创建表。 | 65535 |
| `spring.ai.vectorstore.oracle.remove-existing-vector-store-table` | 启动时删除已存在的表。 | false |
| `spring.ai.vectorstore.oracle.initialize-schema` | 是否初始化所需的模式。 | false |
| `spring.ai.vectorstore.oracle.search-accuracy` | 在存在索引时表示请求的目标精度。默认禁用。需要提供 [1,100] 范围内的整数来覆盖默认索引精度（95）。使用较低精度会执行近似相似度搜索，在速度与精度之间做权衡。 | -1（`DEFAULT_SEARCH_ACCURACY`） |

## 元数据过滤 (Metadata filtering)

你可以在 `OracleVectorStore` 上使用通用的、可移植的 [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|元数据过滤器]]。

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

> **注意**：这些过滤表达式会被转换为等价的 `OracleVectorStore` 过滤器。

## 手动配置 (Manual Configuration)

如果不使用 Spring Boot 自动配置，你也可以手动配置 `OracleVectorStore`。为此需要把 Oracle JDBC 驱动和 `JdbcTemplate` 自动配置依赖添加到项目中：

```xml
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>

<dependency>
	<groupId>com.oracle.database.jdbc</groupId>
	<artifactId>ojdbc11</artifactId>
	<scope>runtime</scope>
</dependency>

<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-oracle-store</artifactId>
</dependency>
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

要在应用中配置 `OracleVectorStore`，可以使用以下设置：

```java
@Bean
public VectorStore vectorStore(JdbcTemplate jdbcTemplate, EmbeddingModel embeddingModel) {
    return OracleVectorStore.builder(jdbcTemplate, embeddingModel)
        .tableName("my_vectors")
        .indexType(OracleVectorStoreIndexType.IVF)
        .distanceType(OracleVectorStoreDistanceType.COSINE)
        .dimensions(1536)
        .searchAccuracy(95)
        .initializeSchema(true)
        .build();
}
```

## 在本地运行 Oracle Database 23ai (Run Oracle Database 23ai locally)

```bash
docker run --rm --name oracle23ai -p 1521:1521 -e APP_USER=mlops -e APP_USER_PASSWORD=mlops -e ORACLE_PASSWORD=mlops gvenzl/oracle-free:23-slim
```

然后你可以使用以下命令连接数据库：

```bash
sql mlops/mlops@localhost/freepdb1
```

## 访问原生客户端 (Accessing the Native Client)

Oracle Vector Store 实现通过 `getNativeClient()` 方法提供对底层原生 Oracle 客户端（`OracleConnection`）的访问：

```java
OracleVectorStore vectorStore = context.getBean(OracleVectorStore.class);
Optional<OracleConnection> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    OracleConnection connection = nativeClient.get();
    // Use the native client for Oracle-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 Oracle 专有特性与操作。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models]]
- [[Java/Spring AI/Reference/Models/embeddings/042 OpenAI]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)]]
