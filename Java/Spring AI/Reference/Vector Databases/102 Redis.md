---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/redis.html
status: 已完成
---

# Redis (Redis)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/redis.html（Spring AI 2.0.2 Reference）

本节带你完成把 `RedisVectorStore` 配置为存储文档向量嵌入并执行相似度搜索的全过程。

[Redis](https://redis.io) 是一个开源（BSD 许可）的内存数据结构存储，可用作数据库、缓存、消息代理和流处理引擎。Redis 提供字符串、哈希、列表、集合、带范围查询的有序集合、位图、hyperloglog、地理空间索引以及流等数据结构。

[Redis Search and Query](https://redis.io/docs/interact/search-and-query/) 扩展了 Redis OSS 的核心功能，让你可以把 Redis 用作向量数据库：

* 在哈希或 JSON 文档中存储向量及关联元数据
* 检索向量
* 执行向量相似度搜索（KNN）
* 执行带半径阈值的范围向量搜索
* 对 TEXT 字段执行全文搜索
* 支持多种距离度量（COSINE、L2、IP）和向量算法（HNSW、FLAT）

## 前提条件 (Prerequisites)

1. 一个 Redis Stack 实例
- [Redis Cloud](https://app.redislabs.com/#/)（推荐）
- [Docker](https://hub.docker.com/r/redis/redis-stack) 镜像 _redis/redis-stack:latest_

2. 用于计算文档向量嵌入的 `EmbeddingModel` 实例。有多个可选方案：
- 如果需要，为 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 准备 API key，用于生成由 `RedisVectorStore` 存储的向量嵌入。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Redis Vector Store 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-redis</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-redis'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

> **提示**：请参阅[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把 Maven Central 和/或 Snapshot 仓库添加到你的构建文件。

向量存储实现可以替你初始化所需的模式，但你必须通过在合适的构造函数中指定 `initializeSchema` 布尔值，或在 `application.properties` 文件中设置 `...initialize-schema=true` 来显式启用。

> **注意**：这是一个破坏性变更！在早期版本的 Spring AI 中，该模式初始化默认就会执行。

请查看向量存储的[配置参数](#配置属性-configuration-properties)列表，了解默认值与配置选项。

此外，你还需要一个已配置好的 `EmbeddingModel` Bean。更多信息请参阅 [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|EmbeddingModel]] 一节。

现在你可以在应用中自动装配 `RedisVectorStore` 作为向量存储。

```java
@Autowired VectorStore vectorStore;

// ...

List <Document> documents = List.of(
    new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("meta1", "meta1")),
    new Document("The World is Big and Salvation Lurks Around the Corner"),
    new Document("You walk forward facing the past and you turn back toward the future.", Map.of("meta2", "meta2")));

// Add the documents to Redis
vectorStore.add(documents);

// Retrieve documents similar to a query
List<Document> results = this.vectorStore.similaritySearch(SearchRequest.builder().query("Spring").topK(5).build());
```

要在自动配置的 Redis 模式中包含自定义元数据字段，请定义一个 `List<RedisVectorStore.MetadataField>` Bean：

```java
@Bean
List<RedisVectorStore.MetadataField> redisMetadataFields() {
    return List.of(RedisVectorStore.MetadataField.tag("conversationId"));
}
```

### 配置属性 (Configuration Properties)

要连接到 Redis 并使用 `RedisVectorStore`，你需要提供实例的访问详细信息。简单配置可以通过 Spring Boot 的 `application.yml` 提供，

```yaml
spring:
  data:
    redis:
      url: <redis instance url>
  ai:
    vectorstore:
      redis:
        initialize-schema: true
        index-name: custom-index
        prefix: custom-prefix
```

对于 Redis 连接配置，另一种方式是使用 Spring Boot 的 `application.properties` 提供简单配置。

```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.data.redis.username=default
spring.data.redis.password=

```

以 `spring.ai.vectorstore.redis.*` 开头的属性用于配置 `RedisVectorStore`：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.redis.initialize-schema` | 是否初始化所需的模式 | `false` |
| `spring.ai.vectorstore.redis.index-name` | 存储向量的索引名称 | `spring-ai-index` |
| `spring.ai.vectorstore.redis.prefix` | Redis 键的前缀 | `embedding:` |
| `spring.ai.vectorstore.redis.distance-metric` | 向量相似度使用的距离度量（COSINE、L2、IP） | `COSINE` |
| `spring.ai.vectorstore.redis.vector-algorithm` | 向量索引算法（HNSW、FLAT） | `HNSW` |
| `spring.ai.vectorstore.redis.hnsw-m` | HNSW：最大出向连接数 | `16` |
| `spring.ai.vectorstore.redis.hnsw-ef-construction` | HNSW：建索引期间的最大连接数 | `200` |
| `spring.ai.vectorstore.redis.hnsw-ef-runtime` | HNSW：搜索期间要考虑的连接数 | `10` |
| `spring.ai.vectorstore.redis.default-range-threshold` | 范围搜索的默认半径阈值 | `0.8` |
| `spring.ai.vectorstore.redis.text-scorer` | 文本评分算法（BM25、TFIDF、BM25STD、DISMAX、DOCSCORE） | `BM25` |

## 元数据过滤 (Metadata Filtering)

你也可以在 Redis 上使用通用的、可移植的[[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|元数据过滤]]。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(SearchRequest.builder()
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

> **注意**：这些（可移植的）过滤表达式会被自动转换为 [Redis 搜索查询](https://redis.io/docs/interact/search-and-query/query/)。

例如，这个可移植的过滤表达式：

```sql
country in ['UK', 'NL'] && year >= 2020
```

会被转换成 Redis 专有的过滤格式：

```none
@country:{UK | NL} @year:[2020 inf]
```

## 手动配置 (Manual Configuration)

如果不使用 Spring Boot 自动配置，你也可以手动配置 Redis 向量存储。为此需要把 `spring-ai-redis-store` 添加到项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-redis-store</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-redis-store'
}
```

创建 `RedisClient` Bean：

```java
@Bean
public RedisClient jedisClient() {
    return RedisClient.builder().hostAndPort("<host>", 6379).build();
}
```

然后使用 builder 模式创建 `RedisVectorStore` Bean：

```java
@Bean
public VectorStore vectorStore(RedisClient jedisClient, EmbeddingModel embeddingModel) {
    return RedisVectorStore.builder(jedisClient, embeddingModel)
        .indexName("custom-index")                // Optional: defaults to "spring-ai-index"
        .prefix("custom-prefix")                  // Optional: defaults to "embedding:"
        .contentFieldName("content")              // Optional: field for document content
        .embeddingFieldName("embedding")          // Optional: field for vector embeddings
        .vectorAlgorithm(Algorithm.HNSW)          // Optional: HNSW or FLAT (defaults to HNSW)
        .distanceMetric(DistanceMetric.COSINE)    // Optional: COSINE, L2, or IP (defaults to COSINE)
        .hnswM(16)                                // Optional: HNSW connections (defaults to 16)
        .hnswEfConstruction(200)                  // Optional: HNSW build parameter (defaults to 200)
        .hnswEfRuntime(10)                        // Optional: HNSW search parameter (defaults to 10)
        .defaultRangeThreshold(0.8)               // Optional: default radius for range searches
        .textScorer(TextScorer.BM25)              // Optional: text scoring algorithm (defaults to BM25)
        .metadataFields(                          // Optional: define metadata fields for filtering
            MetadataField.tag("country"),
            MetadataField.numeric("year"),
            MetadataField.text("description"))
        .initializeSchema(true)                   // Optional: defaults to false
        .batchingStrategy(new TokenCountBatchingStrategy()) // Optional: defaults to TokenCountBatchingStrategy
        .build();
}

// This can be any EmbeddingModel implementation
@Bean
public EmbeddingModel embeddingModel() {
    return new OpenAiEmbeddingModel(OpenAiEmbeddingOptions.builder().apiKey(System.getenv("OPENAI_API_KEY")).build());
}
```

> **注意**：对于过滤表达式中使用的任何元数据字段，你必须显式列出其全部字段名与类型（`TAG`、`TEXT` 或 `NUMERIC`）。上面的 `metadataFields` 注册了可过滤的元数据字段：`country`（类型 `TAG`）、`year`（类型 `NUMERIC`）。

## 访问原生客户端 (Accessing the Native Client)

Redis Vector Store 实现通过 `getNativeClient()` 方法提供对底层原生 Redis 客户端（`RedisClient`）的访问：

```java
RedisVectorStore vectorStore = context.getBean(RedisVectorStore.class);
Optional<RedisClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    RedisClient jedisClient = nativeClient.get();
    // Use the native client for Redis-specific operations
}
```

原生客户端让你可以使用 `VectorStore` 接口未暴露的 Redis 专有特性与操作。

## 距离度量 (Distance Metrics)

Redis Vector Store 支持三种向量相似度距离度量：

* **COSINE**：余弦相似度（默认）——度量向量之间夹角的余弦值
* **L2**：欧氏距离——度量向量之间的直线距离
* **IP**：内积——度量向量之间的点积

每种度量都会被自动归一化为 0-1 的相似度分数，其中 1 表示最相似。

```java
RedisVectorStore vectorStore = RedisVectorStore.builder(jedisClient, embeddingModel)
    .distanceMetric(DistanceMetric.COSINE)  // or L2, IP
    .build();
```

## HNSW 算法配置 (HNSW Algorithm Configuration)

Redis Vector Store 默认使用 HNSW（Hierarchical Navigable Small World，分层可导航小世界）算法来执行高效的近似最近邻搜索。你可以针对自己的具体场景调整 HNSW 参数：

```java
RedisVectorStore vectorStore = RedisVectorStore.builder(jedisClient, embeddingModel)
    .vectorAlgorithm(Algorithm.HNSW)
    .hnswM(32)                    // Maximum outgoing connections per node (default: 16)
    .hnswEfConstruction(100)      // Connections during index building (default: 200)
    .hnswEfRuntime(50)            // Connections during search (default: 10)
    .build();
```

参数指引：

* **M**：值越大召回率越高，但内存占用和索引时间也越大。典型值为 12-48。
* **EF_CONSTRUCTION**：值越大索引质量越高，但构建时间也越长。典型值为 100-500。
* **EF_RUNTIME**：值越大搜索精度越高，但延迟也越大。典型值为 10-100。

对于较小的数据集，或需要精确结果时，请改用 FLAT 算法：

```java
RedisVectorStore vectorStore = RedisVectorStore.builder(jedisClient, embeddingModel)
    .vectorAlgorithm(Algorithm.FLAT)
    .build();
```

## 文本搜索 (Text Search)

Redis Vector Store 利用 Redis Query Engine 的全文搜索特性提供文本搜索能力。这让你可以基于 TEXT 字段中的关键词与短语查找文档：

```java
// Search for documents containing specific text
List<Document> textResults = vectorStore.searchByText(
    "machine learning",   // search query
    "content",            // field to search (must be TEXT type)
    10,                   // limit
    "category == 'AI'"    // optional filter expression
);
```

文本搜索支持：

* 单词搜索
* 当 `inOrder` 为 true 时进行精确匹配的短语搜索
* 当 `inOrder` 为 false 时进行 OR 语义的基于词项的搜索
* 停用词过滤，忽略常见词
* 多种文本评分算法

在构造时配置文本搜索行为：

```java
RedisVectorStore vectorStore = RedisVectorStore.builder(jedisClient, embeddingModel)
    .textScorer(TextScorer.TFIDF)                    // Text scoring algorithm
    .inOrder(true)                                   // Match terms in order
    .stopwords(Set.of("is", "a", "the", "and"))      // Ignore common words
    .metadataFields(MetadataField.text("description")) // Define TEXT fields
    .build();
```

### 文本评分算法 (Text Scoring Algorithms)

可用的文本评分算法有：

* **BM25**：带词项饱和度的现代版 TF-IDF（默认）
* **TFIDF**：经典词频-逆文档频率
* **BM25STD**：标准化 BM25
* **DISMAX**：析取最大值
* **DOCSCORE**：文档评分

分数会被归一化到 0-1 范围，以便与向量相似度分数保持一致。

## 范围搜索 (Range Search)

范围搜索返回指定半径阈值内的所有文档，而不是固定数量的最近邻：

```java
// Search with explicit radius
List<Document> rangeResults = vectorStore.searchByRange(
    "AI and machine learning",  // query
    0.8,                        // radius (similarity threshold)
    "category == 'AI'"          // optional filter expression
);
```

你也可以在构造时设置默认范围阈值：

```java
RedisVectorStore vectorStore = RedisVectorStore.builder(jedisClient, embeddingModel)
    .defaultRangeThreshold(0.8)  // Set default threshold
    .build();

// Use default threshold
List<Document> results = vectorStore.searchByRange("query");
```

当你希望检索相似度阈值之上的所有相关文档，而不是限制为一个具体数量时，范围搜索很有用。

## 语义缓存 (Semantic Caching)

语义缓存是一种强大的优化技术，它利用 Redis 向量搜索能力，基于用户查询的*语义相似度*（而非精确字符串匹配）来缓存和检索 AI 对话响应。即使用户用不同措辞表达相似问题时，也能实现智能的响应复用。

### 为什么使用语义缓存？(Why Semantic Caching?)

传统缓存依赖精确的键匹配，当用户用不同措辞提出语义等价的问题时就会失效：

* "What is the capital of France?"
* "Tell me France's capital city"
* "Which city is the capital of France?"

这三个查询的答案相同，但传统缓存会把它们当作不同请求，导致重复的 LLM API 调用。语义缓存通过使用向量嵌入比较查询的*含义*来解决这个问题。

**收益：**

* **降低 API 成本**：避免对昂贵的 LLM API 进行重复调用
* **降低延迟**：立即返回缓存响应，而无需等待模型推理
* **提升可扩展性**：在不按比例增加 API 成本的情况下处理更高的查询量
* **响应一致性**：对语义相似的问题返回相同的答案

### 自动配置 (Auto-configuration)

Spring AI 为 Redis 语义缓存提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-redis-semantic-cache</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-redis-semantic-cache'
}
```

> **提示**：自动配置提供了一个针对语义缓存优化的默认向量嵌入模型（`redis/langcache-embed-v1`）。你可以通过提供自己的 `EmbeddingModel` Bean 来覆盖它。

### 配置属性 (Configuration Properties)

以 `spring.ai.vectorstore.redis.semantic-cache.*` 开头的属性用于配置语义缓存：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.redis.semantic-cache.enabled` | 启用或禁用语义缓存 | `true` |
| `spring.ai.vectorstore.redis.semantic-cache.host` | Redis 服务器主机 | `localhost` |
| `spring.ai.vectorstore.redis.semantic-cache.port` | Redis 服务器端口 | `6379` |
| `spring.ai.vectorstore.redis.semantic-cache.similarity-threshold` | 缓存命中的相似度阈值（0.0-1.0）。值越高要求语义匹配越接近。 | `0.95` |
| `spring.ai.vectorstore.redis.semantic-cache.index-name` | 用于缓存条目的 Redis 搜索索引名称 | `semantic-cache-index` |
| `spring.ai.vectorstore.redis.semantic-cache.prefix` | Redis 中缓存条目的键前缀 | `semantic-cache:` |

`application.yml` 中的配置示例：

```yaml
spring:
  ai:
    vectorstore:
      redis:
        semantic-cache:
          enabled: true
          host: localhost
          port: 6379
          similarity-threshold: 0.85
          index-name: my-app-cache
          prefix: "my-app:semantic-cache:"
```

### 使用 SemanticCacheAdvisor (Using the SemanticCacheAdvisor)

`SemanticCacheAdvisor` 可以与 Spring AI 的 `ChatClient` 顾问器模式无缝集成。它会自动缓存响应，并对相似查询返回缓存结果：

```java
@Autowired
private SemanticCache semanticCache;

@Autowired
private ChatModel chatModel;

public void example() {
    // Create the cache advisor
    SemanticCacheAdvisor cacheAdvisor = SemanticCacheAdvisor.builder()
        .cache(semanticCache)
        .build();

    // First query - calls the LLM and caches the response
    ChatResponse response1 = ChatClient.builder(chatModel)
        .build()
        .prompt("What is the capital of France?")
        .advisors(cacheAdvisor)
        .call()
        .chatResponse();

    // Similar query - returns cached response (no LLM call)
    ChatResponse response2 = ChatClient.builder(chatModel)
        .build()
        .prompt("Tell me the capital city of France")
        .advisors(cacheAdvisor)
        .call()
        .chatResponse();

    // response1 and response2 contain the same cached answer
}
```

该顾问器会自动：

1. 在调用 LLM 之前检查缓存中是否存在语义相似的查询
2. 当找到超过相似度阈值的匹配时返回缓存响应
3. 在 LLM 调用成功后缓存新的响应
4. 同时支持同步与流式对话操作

### 直接使用缓存 (Direct Cache Usage)

你也可以直接与 `SemanticCache` 交互，以获得更细粒度的控制：

```java
@Autowired
private SemanticCache semanticCache;

// Store a response with a query
semanticCache.set("What is the capital of France?", chatResponse);

// Store with TTL (time-to-live) for automatic expiration
semanticCache.set("What's the weather today?", weatherResponse, Duration.ofHours(1));

// Retrieve a semantically similar response
Optional<ChatResponse> cached = semanticCache.get("Tell me France's capital");

if (cached.isPresent()) {
    // Use the cached response
    String answer = cached.get().getResult().getOutput().getText();
}

// Clear all cached entries
semanticCache.clear();
```

### 手动配置 (Manual Configuration)

若需要更多控制，你可以手动配置语义缓存的各个组件：

```java
@Configuration
public class SemanticCacheConfig {

    @Bean
    public RedisClient jedisClient() {
        return RedisClient.builder().hostAndPort("localhost", 6379).build();
    }

    @Bean
    public SemanticCache semanticCache(RedisClient jedisClient, EmbeddingModel embeddingModel) {
        return DefaultSemanticCache.builder()
            .jedisClient(jedisClient)
            .embeddingModel(embeddingModel)
            .distanceThreshold(0.3)           // Lower = stricter matching
            .indexName("my-semantic-cache")
            .prefix("cache:")
            .build();
    }

    @Bean
    public SemanticCacheAdvisor semanticCacheAdvisor(SemanticCache cache) {
        return SemanticCacheAdvisor.builder()
            .cache(cache)
            .build();
    }
}
```

### 使用命名空间隔离缓存 (Cache Isolation with Namespaces)

对于多租户应用，或需要相互独立的缓存空间时，可以使用不同的索引名称来隔离缓存条目：

```java
// Create isolated caches for different users or contexts
SemanticCache user1Cache = DefaultSemanticCache.builder()
    .jedisClient(jedisClient)
    .embeddingModel(embeddingModel)
    .indexName("user-1-cache")
    .build();

SemanticCache user2Cache = DefaultSemanticCache.builder()
    .jedisClient(jedisClient)
    .embeddingModel(embeddingModel)
    .indexName("user-2-cache")
    .build();

// Each user gets their own isolated cache space
SemanticCacheAdvisor user1Advisor = SemanticCacheAdvisor.builder()
    .cache(user1Cache)
    .build();
```

### 系统提示词隔离 (System Prompt Isolation)

`SemanticCacheAdvisor` 会基于系统提示词自动隔离缓存响应。这确保同一个用户查询在系统提示词不同的情况下返回不同的缓存响应，对于拥有多个 AI 角色或上下文相关行为多变的应用来说至关重要。

```java
SemanticCacheAdvisor cacheAdvisor = SemanticCacheAdvisor.builder()
    .cache(semanticCache)
    .build();

// Query with technical support persona
ChatResponse technicalResponse = ChatClient.builder(chatModel)
    .build()
    .prompt()
    .system("You are a technical support specialist. Provide detailed technical answers.")
    .user("How do I reset my password?")
    .advisors(cacheAdvisor)
    .call()
    .chatResponse();

// Same query with customer service persona - cache MISS (different context)
ChatResponse serviceResponse = ChatClient.builder(chatModel)
    .build()
    .prompt()
    .system("You are a friendly customer service agent. Keep responses brief and helpful.")
    .user("How do I reset my password?")
    .advisors(cacheAdvisor)
    .call()
    .chatResponse();

// Same query with technical support persona again - cache HIT
ChatResponse technicalAgain = ChatClient.builder(chatModel)
    .build()
    .prompt()
    .system("You are a technical support specialist. Provide detailed technical answers.")
    .user("How do I reset my password?")
    .advisors(cacheAdvisor)
    .call()
    .chatResponse();
// Returns the cached technical response
```

**工作原理：**

该顾问器会计算系统提示词的确定性哈希，并在存储和检索缓存响应时用它作为元数据过滤器：

* 相同的用户问题 + 相同的系统提示词 → 缓存命中
* 相同的用户问题 + 不同的系统提示词 → 缓存未命中（独立的缓存条目）
* 不带系统提示词的查询共享一个公共缓存空间

### 上下文感知缓存 API (Context-Aware Cache API)

对于高级用例，你可以直接使用上下文感知的缓存方法：

```java
// Store with explicit context hash
String contextHash = "technical-support-context";
semanticCache.set("How do I reset my password?", response, contextHash);

// Retrieve with context filtering
Optional<ChatResponse> cached = semanticCache.get("How do I reset my password?", contextHash);

// Different context hash returns empty (no match)
Optional<ChatResponse> otherContext = semanticCache.get("How do I reset my password?", "billing-context");
```

### 调整相似度阈值 (Tuning the Similarity Threshold)

相似度阈值决定一个查询必须与缓存条目多接近才算命中。阈值以 0.0 到 1.0 之间的数值表示：

* **较高的阈值（例如 0.95）**：要求语义匹配非常接近。可减少误报，但可能漏掉有效的缓存命中。
* **较低的阈值（例如 0.70）**：允许更宽泛的语义匹配。可提高缓存命中率，但可能返回相关性较差的缓存响应。

```java
// Strict matching - only very similar queries hit the cache
SemanticCache strictCache = DefaultSemanticCache.builder()
    .jedisClient(jedisClient)
    .embeddingModel(embeddingModel)
    .distanceThreshold(0.2)  // Strict (distance-based, lower = stricter)
    .build();

// Lenient matching - broader semantic similarity accepted
SemanticCache lenientCache = DefaultSemanticCache.builder()
    .jedisClient(jedisClient)
    .embeddingModel(embeddingModel)
    .distanceThreshold(0.5)  // Lenient
    .build();
```

> **提示**：先从较高的阈值（更严格的匹配）开始，再根据你的应用对语义差异的容忍度逐步降低它。

### TTL 与缓存过期 (TTL and Cache Expiration)

可以为缓存响应配置存活时间（TTL）以实现自动过期。这对时间敏感的数据至关重要：

```java
// Cache weather data for 1 hour
semanticCache.set("What's the weather in New York?", weatherResponse, Duration.ofHours(1));

// Cache general knowledge indefinitely (no TTL)
semanticCache.set("What is photosynthesis?", scienceResponse);

// Redis automatically removes expired entries
```

### 工作原理 (How It Works)

语义缓存的运行流程如下：

1. **查询向量嵌入**：当查询到达时，使用所配置的 `EmbeddingModel` 将其转换为向量嵌入

2. **向量搜索**：Redis 执行基于范围的向量搜索（`VECTOR_RANGE`），以找出相似度阈值内的缓存条目

3. **缓存命中**：如果找到语义相似的查询，立即返回缓存的 `ChatResponse`

4. **缓存未命中**：如果没有找到匹配，查询继续交给 LLM，并把响应缓存起来供后续使用

该实现利用 Redis 高效的向量索引（HNSW 算法）实现快速相似度搜索，即使缓存规模很大也能保持高性能。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models]]
- [[Java/Spring AI/Reference/005 Advisors]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
