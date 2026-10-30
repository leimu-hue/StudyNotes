---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/milvus.html
status: 已完成
---

# Milvus (Milvus)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/milvus.html（Spring AI 2.0.2 Reference）

[Milvus](https://milvus.io/) 是一个开源向量数据库，在数据科学与机器学习领域获得了广泛关注。其突出特性之一是强大的向量索引与查询支持。Milvus 采用最先进的前沿算法加速搜索过程，即使在处理大规模数据集时，检索相似向量也极为高效。

## 前提条件 (Prerequisites)

* 一个运行中的 Milvus 实例。有以下可选方案：
  * [Milvus Standalone](https://milvus.io/docs/install_standalone-docker.md)：Docker、Operator、Helm、DEB/RPM、Docker Compose。
  * [Milvus Cluster](https://milvus.io/docs/install_cluster-milvusoperator.md)：Operator、Helm。
* 如有需要，一个用于 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 的 API key，以生成由 `MilvusVectorStore` 存储的嵌入。

## 依赖 (Dependencies)

> **注意**：Spring AI 自动配置与启动器模块的 artifact 名称发生了重大变化。更多信息请参见[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

然后把你项目的 Milvus VectorStore 启动器依赖添加进来：

```xml
<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-starter-vector-store-milvus</artifactId>
</dependency>
```

或添加到 Gradle `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-milvus'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或快照仓库添加到你的构建文件中。

该向量存储实现可以为你初始化所需的模式，但你必须显式启用——在相应的构造器中指定 `initializeSchema` 布尔值，或者在 `application.properties` 文件中设置 `...initialize-schema=true`。

> **注意**：这是一项破坏性变更！在早期版本的 Spring AI 中，模式初始化是默认发生的。

该向量存储还需要一个 `EmbeddingModel` 实例来计算文档的嵌入。你可以从可用的 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel 实现]]中挑选一个。

要连接并配置 `MilvusVectorStore`，你需要提供实例的访问细节。简单的配置既可以通过 Spring Boot 的 `application.yml` 提供：

```yaml
spring:
	ai:
		vectorstore:
			milvus:
				client:
					host: "localhost"
					port: 19530
					username: "root"
					password: "milvus"
				databaseName: "default"
				collectionName: "vector_store"
				embeddingDimension: 1536
				indexType: IVF_FLAT
				metricType: COSINE
```

> **提示**：查看[配置参数](#milvus-vectorstore-配置属性-milvus-vectorstore-properties)列表，了解默认值与可用的配置选项。

现在你可以在应用中自动装配 Milvus 向量存储并使用它：

```java
@Autowired VectorStore vectorStore;

// ...

List <Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to Milvus Vector Store
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = this.vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

### 手动配置 (Manual Configuration)

除了使用 Spring Boot 自动配置，你也可以手动配置 `MilvusVectorStore`。请把以下依赖添加到你的项目中：

```xml
<dependency>
	<groupId>org.springframework.ai</groupId>
	<artifactId>spring-ai-milvus-store</artifactId>
</dependency>
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

要在应用中配置 `MilvusVectorStore`，可以使用以下设置：

```java
	@Bean
	public VectorStore vectorStore(MilvusServiceClient milvusClient, EmbeddingModel embeddingModel) {
		return MilvusVectorStore.builder(milvusClient, embeddingModel)
				.collectionName("test_vector_store")
				.databaseName("default")
				.indexType(IndexType.IVF_FLAT)
				.metricType(MetricType.COSINE)
				.batchingStrategy(new TokenCountBatchingStrategy())
				.initializeSchema(true)
				.build();
	}

	@Bean
	public MilvusServiceClient milvusClient() {
		return new MilvusServiceClient(ConnectParam.newBuilder()
			.withAuthorization("minioadmin", "minioadmin")
			.withUri(milvusContainer.getEndpoint())
			.build());
	}
```

## 元数据过滤 (Metadata filtering)

你可以在 Milvus 存储上使用通用的、可移植的[元数据过滤器](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_metadata_filters)。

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

> **注意**：这些过滤表达式会被转换为等价的 Milvus 过滤器。

> **注意**：从搜索结果读回元数据时，数值会使用 Gson 反序列化。整数值返回为 `Long`，小数值返回为 `Double`。把整数元数据字段直接强转为 `Double` 的代码应改为使用 `Long` 或 `Number` 父类型。

## 使用 MilvusSearchRequest (Using MilvusSearchRequest)

`MilvusSearchRequest` 继承 `SearchRequest`，允许你使用 Milvus 特有的搜索参数，例如原生的表达式与搜索参数 JSON。

```java
MilvusSearchRequest request = MilvusSearchRequest.milvusBuilder()
    .query("sample query")
    .topK(5)
    .similarityThreshold(0.7)
    .nativeExpression("metadata[\"age\"] > 30") // Overrides filterExpression if both are set
    .filterExpression("age <= 30") // Ignored if nativeExpression is set
    .searchParamsJson("{\"nprobe\":128}")
    .build();
List results = vectorStore.similaritySearch(request);
```

这在使用 Milvus 特有的搜索特性时提供了更大的灵活性。

## `MilvusSearchRequest` 中 `nativeExpression` 与 `searchParamsJson` 的重要性 (Importance of `nativeExpression` and `searchParamsJson` in `MilvusSearchRequest`)

这两个参数提升了 Milvus 搜索的精度，并确保查询性能最优：

**nativeExpression**：借助 Milvus 原生的过滤表达式启用额外的过滤能力。[Milvus 过滤](https://milvus.io/docs/boolean.md)

示例：

```java
MilvusSearchRequest request = MilvusSearchRequest.milvusBuilder()
    .query("sample query")
    .topK(5)
    .nativeExpression("metadata['category'] == 'science'")
    .build();
```

**searchParamsJson**：在使用 Milvus 默认索引 `IVF_FLAT` 时，对调优搜索行为至关重要。[Milvus 向量索引](https://milvus.io/docs/index.md?tab=floating)

默认情况下，`IVF_FLAT` 需要设置 `nprobe` 才能获得准确结果。如果未指定，`nprobe` 默认为 `1`，这可能导致召回率很差，甚至搜索不到任何结果。

示例：

```java
MilvusSearchRequest request = MilvusSearchRequest.milvusBuilder()
    .query("sample query")
    .topK(5)
    .searchParamsJson("{\"nprobe\":128}")
    .build();
```

使用 `nativeExpression` 可确保高级过滤能力，而 `searchParamsJson` 可避免因 `nprobe` 默认值过低而导致的无效搜索。

## Milvus VectorStore 配置属性 (Milvus VectorStore properties)

你可以在 Spring Boot 配置中使用以下属性来自定义 Milvus 向量存储。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| spring.ai.vectorstore.milvus.database-name | 要使用的 Milvus 数据库名。 | default |
| spring.ai.vectorstore.milvus.collection-name | 用于存储向量的 Milvus collection 名称 | vector_store |
| spring.ai.vectorstore.milvus.partition-name | 用于限定插入、删除与搜索操作范围的既有 Milvus 分区名。未设置或为空时，使用 Milvus 默认行为。 | - |
| spring.ai.vectorstore.milvus.initialize-schema | 是否初始化 Milvus 后端 | false |
| spring.ai.vectorstore.milvus.embedding-dimension | 要存入 Milvus collection 的向量维度。 | 1536 |
| spring.ai.vectorstore.milvus.index-type | 为 Milvus collection 创建的索引类型。 | IVF_FLAT |
| spring.ai.vectorstore.milvus.metric-type | 为 Milvus collection 使用的度量类型。 | COSINE |
| spring.ai.vectorstore.milvus.index-parameters | 为 Milvus collection 使用的索引参数。 | {"nlist":1024} |
| spring.ai.vectorstore.milvus.id-field-name | 该 collection 的 ID 字段名 | doc_id |
| spring.ai.vectorstore.milvus.auto-id | 布尔标志，表示 ID 字段是否使用 auto-id | false |
| spring.ai.vectorstore.milvus.content-field-name | 该 collection 的内容字段名 | content |
| spring.ai.vectorstore.milvus.metadata-field-name | 该 collection 的元数据字段名 | metadata |
| spring.ai.vectorstore.milvus.embedding-field-name | 该 collection 的嵌入字段名 | embedding |
| spring.ai.vectorstore.milvus.client.host | 主机名或地址。 | localhost |
| spring.ai.vectorstore.milvus.client.port | 连接端口。 | 19530 |
| spring.ai.vectorstore.milvus.client.uri | Milvus 实例的 uri | - |
| spring.ai.vectorstore.milvus.client.token | 用作标识与认证用途的 token。 | - |
| spring.ai.vectorstore.milvus.client.connect-timeout-ms | 客户端 channel 的连接超时值。超时值必须大于零。 | 10000 |
| spring.ai.vectorstore.milvus.client.keep-alive-time-ms | 客户端 channel 的 keep-alive 时间值。该值必须大于零。 | 55000 |
| spring.ai.vectorstore.milvus.client.keep-alive-timeout-ms | 客户端 channel 的 keep-alive 超时值。超时值必须大于零。 | 20000 |
| spring.ai.vectorstore.milvus.client.rpc-deadline-ms | 愿意等待服务器回复的截止时间。设置了截止时间后，客户端在遇到网络波动引起的快速 RPC 失败时会等待。截止时间值必须大于或等于零。 | 0 |
| spring.ai.vectorstore.milvus.client.client-key-path | 用于 tls 双向认证的 client.key 路径，仅在 "secure" 为 true 时生效 | - |
| spring.ai.vectorstore.milvus.client.client-pem-path | 用于 tls 双向认证的 client.pem 路径，仅在 "secure" 为 true 时生效 | - |
| spring.ai.vectorstore.milvus.client.ca-pem-path | 用于 tls 双向认证的 ca.pem 路径，仅在 "secure" 为 true 时生效 | - |
| spring.ai.vectorstore.milvus.client.server-pem-path | 用于 tls 单向认证的 server.pem 路径，仅在 "secure" 为 true 时生效。 | - |
| spring.ai.vectorstore.milvus.client.server-name | 设置用于 SSL 主机名检查的目标名称覆盖值，仅在 "secure" 为 True 时生效。注意：该值会传给 grpc.ssl_target_name_override | - |
| spring.ai.vectorstore.milvus.client.secure | 为该连接启用安全授权，设为 True 可启用 TLS。 | false |
| spring.ai.vectorstore.milvus.client.idle-timeout-ms | 客户端 channel 的空闲超时值。超时值必须大于零。 | 24h |
| spring.ai.vectorstore.milvus.client.username | 该连接的用户名与密码。 | root |
| spring.ai.vectorstore.milvus.client.password | 该连接的密码。 | milvus |

## 启动 Milvus 存储 (Starting Milvus Store)

在 `src/test/resources/` 文件夹内运行：

```bash
docker-compose up
```

清理环境：

```bash
docker-compose down; rm -Rf ./volumes
```

然后连接到向量存储：http://localhost:19530，或管理界面 http://localhost:9001（用户：`minioadmin`，密码：`minioadmin`）

## 故障排除 (Troubleshooting)

如果 Docker 提示资源不足，请执行：

```bash
docker system prune --all --force --volumes
```

## 访问原生客户端 (Accessing the Native Client)

Milvus 向量存储实现通过 `getNativeClient()` 方法提供对底层原生 Milvus 客户端（`MilvusServiceClient`）的访问：

```java
MilvusVectorStore vectorStore = context.getBean(MilvusVectorStore.class);
Optional<MilvusServiceClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    MilvusServiceClient client = nativeClient.get();
    // Use the native client for Milvus-specific operations
}
```

原生客户端让你可以使用 Milvus 特有的功能与操作，这些可能并未通过 `VectorStore` 接口暴露出来。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models]]
- [[Java/Spring AI/Reference/Vector Databases/101 Qdrant]]
