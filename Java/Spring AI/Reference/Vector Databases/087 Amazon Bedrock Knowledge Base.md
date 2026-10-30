---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/bedrock-knowledge-base.html
status: 已完成
---

# Amazon Bedrock 知识库 (Amazon Bedrock Knowledge Base)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/bedrock-knowledge-base.html（Spring AI 2.0.2 Reference）

本节将引导你配置 Amazon Bedrock 知识库 `VectorStore`，以便针对预先配置好的知识库执行相似度搜索。

[Amazon Bedrock 知识库](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)是一项全托管的 RAG（检索增强生成）能力，允许你把基础模型连接到自己的数据源。与其他向量存储不同，Bedrock 知识库在内部处理文档摄取、分块与向量嵌入。

## 前提条件 (Prerequisites)

1. 已启用 Bedrock 访问权限的 AWS 账户
2. 一个已配置且至少同步了一个数据源的 Bedrock 知识库
3. 已配置 AWS 凭证（通过环境变量、AWS 配置文件或 IAM 角色）

> **注意**：该向量存储是只读的。文档通过知识库的数据源同步流程管理，而不是通过 `add()` 或 `delete()` 方法。

## 自动配置 (Auto-configuration)

Spring AI 为 Bedrock 知识库向量存储提供了 Spring Boot 自动配置。要启用它，请把以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-vector-store-bedrock-knowledgebase</artifactId>
</dependency>
```

或者添加到 Gradle `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-vector-store-bedrock-knowledgebase'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

> **注意**：与其他向量存储不同，Bedrock 知识库不需要 `EmbeddingModel` Bean。知识库在数据源同步期间会在内部处理向量嵌入。

要连接到你的知识库，请通过 Spring Boot 的 `application.properties` 提供知识库 ID：

```properties
spring.ai.vectorstore.bedrock-knowledge-base.knowledge-base-id=YOUR_KNOWLEDGE_BASE_ID
spring.ai.vectorstore.bedrock-knowledge-base.region=us-east-1
```

或者通过环境变量提供：

```bash
export SPRING_AI_VECTORSTORE_BEDROCK_KNOWLEDGE_BASE_KNOWLEDGE_BASE_ID=YOUR_KNOWLEDGE_BASE_ID
```

现在你可以在应用中自动装配该向量存储：

```java
@Autowired VectorStore vectorStore;

// ...

// Retrieve documents similar to a query
List<Document> results = vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("What is the return policy?")
        .topK(5)
        .build());
```

### 配置属性 (Configuration Properties)

你可以在 Spring Boot 配置中使用以下属性来自定义 Bedrock 知识库向量存储。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.bedrock-knowledge-base.knowledge-base-id` | 要查询的 Bedrock 知识库 ID | - |
| `spring.ai.vectorstore.bedrock-knowledge-base.region` | Bedrock 服务的 AWS 区域 | SDK 默认值 |
| `spring.ai.vectorstore.bedrock-knowledge-base.top-k` | 返回结果的数量 | 5 |
| `spring.ai.vectorstore.bedrock-knowledge-base.similarity-threshold` | 最低相似度分数（0.0 到 1.0） | 0.0 |
| `spring.ai.vectorstore.bedrock-knowledge-base.search-type` | 搜索类型：`SEMANTIC` 或 `HYBRID` | null（知识库默认值） |
| `spring.ai.vectorstore.bedrock-knowledge-base.reranking-model-arn` | Bedrock 重排序模型的 ARN | null（禁用） |

## 搜索类型 (Search Types)

Bedrock 知识库支持两种搜索类型：

* `SEMANTIC` - 仅向量相似度搜索（默认）
* `HYBRID` - 结合语义搜索与关键词搜索

> **注意**：`HYBRID` 搜索仅在基于 OpenSearch 的向量存储上可用。S3 Vectors、Aurora PostgreSQL 及其他向量存储类型仅支持 `SEMANTIC` 搜索。

```properties
spring.ai.vectorstore.bedrock-knowledge-base.search-type=HYBRID
```

## 重排序 (Reranking)

你可以通过启用 Bedrock 重排序模型来提升搜索相关性：

```properties
spring.ai.vectorstore.bedrock-knowledge-base.reranking-model-arn=arn:aws:bedrock:us-west-2::foundation-model/amazon.rerank-v1:0
```

可用的重排序模型：

* Amazon Rerank 1.0 - 在 us-west-2、ap-northeast-1、ca-central-1、eu-central-1 可用
* Cohere Rerank 3.5 - 需要 AWS Marketplace 订阅

## 元数据过滤 (Metadata Filtering)

你可以在 Bedrock 知识库存储上使用通用的、可移植的[元数据过滤器](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_metadata_filters)。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("travel policy")
        .topK(5)
        .similarityThreshold(0.5)
        .filterExpression("department == 'HR' && year >= 2024")
        .build());
```

或者以编程方式使用 `Filter.Expression` DSL：

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();

vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("travel policy")
        .topK(5)
        .filterExpression(b.and(
            b.eq("department", "HR"),
            b.gte("year", 2024)).build())
        .build());
```

### 支持的过滤运算符 (Supported Filter Operators)

| Spring AI | Bedrock | 说明 |
| --- | --- | --- |
| EQ | equals | 等于 |
| NE | notEquals | 不等于 |
| GT | greaterThan | 大于 |
| GTE | greaterThanOrEquals | 大于或等于 |
| LT | lessThan | 小于 |
| LTE | lessThanOrEquals | 小于或等于 |
| IN | in | 值在列表中 |
| NIN | notIn | 值不在列表中 |
| AND | andAll | 逻辑与 |
| OR | orAll | 逻辑或 |
| NOT | （取反） | 逻辑非 |

> **注意**：元数据过滤要求知识库中的文档具有元数据属性。对于 S3 数据源，请随文档一起创建 `.metadata.json` 文件。

## 手动配置 (Manual Configuration)

如果你更愿意手动配置向量存储，可以直接创建相应的 Bean。

把该依赖添加到你的项目中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-bedrock-knowledgebase-store</artifactId>
</dependency>
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

### 示例代码 (Sample Code)

```java
@Bean
public BedrockAgentRuntimeClient bedrockAgentRuntimeClient() {
    return BedrockAgentRuntimeClient.builder()
        .region(Region.US_EAST_1)
        .build();
}

@Bean
public VectorStore vectorStore(BedrockAgentRuntimeClient client) {
    return BedrockKnowledgeBaseVectorStore.builder(client, "YOUR_KNOWLEDGE_BASE_ID")
        .topK(10)
        .similarityThreshold(0.5)
        .searchType(SearchType.SEMANTIC)
        .build();
}
```

然后使用该向量存储：

```java
List<Document> results = vectorStore.similaritySearch(
    SearchRequest.builder()
        .query("What are the company holidays?")
        .topK(3)
        .build());

for (Document doc : results) {
    System.out.println("Content: " + doc.getText());
    System.out.println("Score: " + doc.getScore());
    System.out.println("Source: " + doc.getMetadata().get("source"));
}
```

## 访问原生客户端 (Accessing the Native Client)

Bedrock 知识库向量存储通过 `getNativeClient()` 方法提供对底层原生客户端的访问：

```java
BedrockKnowledgeBaseVectorStore vectorStore = context.getBean(BedrockKnowledgeBaseVectorStore.class);
Optional<BedrockAgentRuntimeClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    BedrockAgentRuntimeClient client = nativeClient.get();
    // Use the native client for Bedrock-specific operations
}
```

## 限制 (Limitations)

* **只读**：`add()` 与 `delete()` 方法会抛出 `UnsupportedOperationException`。文档通过知识库的数据源同步流程管理。
* **`HYBRID` 搜索**：仅在基于 OpenSearch 的向量存储上可用。
* **重排序可用性**：模型可用性因 AWS 区域而异。

## 支持的数据源 (Supported Data Sources)

Bedrock 知识库支持多种数据源类型。源位置会包含在文档元数据中：

| 数据源 | 元数据字段 | 示例 |
| --- | --- | --- |
| S3 | `source` | `s3://bucket/path/document.pdf` |
| Confluence | `source` | `https://confluence.example.com/page/123` |
| SharePoint | `source` | `https://sharepoint.example.com/doc/456` |
| Salesforce | `source` | `https://salesforce.example.com/record/789` |
| 网页爬虫（Web Crawler） | `source` | `https://example.com/page` |
| 自定义（Custom） | `source` | 自定义文档 ID |

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/033 Amazon Bedrock]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)]]
