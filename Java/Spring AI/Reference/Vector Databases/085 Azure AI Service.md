---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/vectordbs/azure.html
status: 已完成
---

# Azure AI 搜索 (Azure AI Service)

> 原文：https://docs.spring.io/spring-ai/reference/api/vectordbs/azure.html（Spring AI 2.0.2 Reference）

本节将带你配置 `AzureVectorStore`，使用 Azure AI 搜索服务存储文档嵌入并执行相似度搜索。

[Azure AI 搜索](https://azure.microsoft.com/en-us/products/ai-services/ai-search/)是一个功能丰富的云端托管信息检索系统，属于微软更大 AI 平台的一部分。除其他特性外，它允许用户基于向量存储与检索来查询信息。

## 前提条件 (Prerequisites)

1. Azure 订阅：使用任何 Azure 服务都需要一个 [Azure 订阅](https://azure.microsoft.com/en-us/free/)。
2. Azure AI 搜索服务：创建一个 [AI 搜索服务](https://portal.azure.com/#create/Microsoft.Search)。服务创建后，在 `Settings` 下的 `Keys` 部分获取管理员 apiKey，并在 `Overview` 下的 `Url` 字段获取端点。
3. （可选）Azure OpenAI 服务：创建一个 Azure [OpenAI 服务](https://portal.azure.com/#create/Microsoft.AIServicesOpenAI)。**注意：** 你可能需要填写单独的表格才能获得 Azure Open AI 服务的访问权限。服务创建后，在 `Resource Management` 下的 `Keys and Endpoint` 部分获取端点与 apiKey。

## 配置 (Configuration)

启动时，如果你显式启用了相关配置——在构造器中把 `initialize-schema` 布尔属性设为 `true`，或者在使用 Spring Boot 时于 `application.properties` 中设置 `...initialize-schema=true`——`AzureVectorStore` 可以尝试在你的 AI 搜索服务实例中创建一个新索引。

> **注意**：这是一项破坏性变更！在早期版本的 Spring AI 中，模式初始化是默认发生的。

或者，你也可以手动创建索引。

要设置 `AzureVectorStore`，你需要上面“前提条件”中获取的设置值以及你的索引名：

* Azure AI 搜索端点
* Azure AI 搜索密钥
* （可选）Azure OpenAI API 端点
* （可选）Azure OpenAI API 密钥

你可以把这些值作为操作系统环境变量提供。

```bash
export AZURE_AI_SEARCH_API_KEY=<My AI Search API Key>
export AZURE_AI_SEARCH_ENDPOINT=<My AI Search Index>
export OPENAI_API_KEY=<My Azure AI API Key> (Optional)
```

> **注意**：你可以用任何支持 Embeddings 接口的合法 OpenAI 实现来替换 Azure Open AI 实现。例如，你可以改用 Spring AI 的 Open AI 或 `TransformersEmbedding` 实现来做向量嵌入，而不是 Azure 实现。

## 依赖 (Dependencies)

> **注意**：Spring AI 自动配置与启动器模块的 artifact 名称发生了重大变化。更多信息请参见[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

把这些依赖添加到你的项目中：

### 1. 选择一种向量嵌入接口实现。你可以从以下选项中选择：

**OpenAI 向量嵌入**

```xml
<dependency>
   <groupId>org.springframework.ai</groupId>
   <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

**Azure AI 向量嵌入**

```xml
<dependency>
 <groupId>org.springframework.ai</groupId>
 <artifactId>spring-ai-starter-model-azure-openai</artifactId>
</dependency>
```

**本地 Sentence Transformers 向量嵌入**

```xml
<dependency>
 <groupId>org.springframework.ai</groupId>
 <artifactId>spring-ai-starter-model-transformers</artifactId>
</dependency>
```

### 2. Azure (AI Search) 向量存储

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-azure-store</artifactId>
</dependency>
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件中。

## 配置属性 (Configuration Properties)

你可以在 Spring Boot 配置中使用以下属性来自定义 Azure 向量存储。

| 属性 | 默认值 |
| --- | --- |
| `spring.ai.vectorstore.azure.url` | |
| `spring.ai.vectorstore.azure.api-key` | |
| `spring.ai.vectorstore.azure.use-keyless-auth` | false |
| `spring.ai.vectorstore.azure.initialize-schema` | false |
| `spring.ai.vectorstore.azure.index-name` | spring_ai_azure_vector_store |
| `spring.ai.vectorstore.azure.default-top-k` | 4 |
| `spring.ai.vectorstore.azure.default-similarity-threshold` | 0.0 |
| `spring.ai.vectorstore.azure.content-field-name` | content |
| `spring.ai.vectorstore.azure.embedding-field-name` | embedding |
| `spring.ai.vectorstore.azure.metadata-field-name` | metadata |

## 示例代码 (Sample Code)

要在应用中配置 Azure `SearchIndexClient`，你可以使用以下代码：

```java
@Bean
public SearchIndexClient searchIndexClient() {
  return new SearchIndexClientBuilder().endpoint(System.getenv("AZURE_AI_SEARCH_ENDPOINT"))
    .credential(new AzureKeyCredential(System.getenv("AZURE_AI_SEARCH_API_KEY")))
    .buildClient();
}
```

要创建向量存储，你可以注入上面示例中创建的 `SearchIndexClient` Bean，以及 Spring AI 库提供的、实现了所需 Embeddings 接口的 `EmbeddingModel`，然后使用以下代码：

```java
@Bean
public VectorStore vectorStore(SearchIndexClient searchIndexClient, EmbeddingModel embeddingModel) {

  return AzureVectorStore.builder(searchIndexClient, embeddingModel)
    .initializeSchema(true)
    // Define the metadata fields to be used
    // in the similarity search filters.
    .filterMetadataFields(List.of(MetadataField.text("country"), MetadataField.int64("year"),
            MetadataField.date("activationDate")))
    .defaultTopK(5)
    .defaultSimilarityThreshold(0.7)
    .indexName("spring-ai-document-index")
    .build();
}
```

> **注意**：你必须为过滤表达式中用到的每个元数据键显式列出所有元数据字段名与类型。上面的列表中注册了可过滤的元数据字段：`TEXT` 类型的 `country`、`INT64` 类型的 `year`，以及 `BOOLEAN` 类型的 `active`。

如果可过滤的元数据字段有新增条目，你必须用这些元数据重新上传/更新文档。

在你的主代码中创建一些文档：

```java
List<Document> documents = List.of(
	new Document("Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!! Spring AI rocks!!", Map.of("country", "BG", "year", 2020)),
	new Document("The World is Big and Salvation Lurks Around the Corner"),
	new Document("You walk forward facing the past and you turn back toward the future.", Map.of("country", "NL", "year", 2023)));
```

把文档添加到向量存储：

```java
vectorStore.add(documents);
```

最后，检索与查询相似的文档：

```java
List<Document> results = vectorStore.similaritySearch(
    SearchRequest.builder()
      .query("Spring")
      .topK(5).build());
```

如果一切顺利，你应该检索到包含文本 "Spring AI rocks!!" 的文档。

### 元数据过滤 (Metadata filtering)

你也可以在 `AzureVectorStore` 上使用通用的、可移植的[元数据过滤器](https://docs.spring.io/spring-ai/reference/api/vectordbs.html#_metadata_filters)。

例如，你可以使用文本表达式语言：

```java
vectorStore.similaritySearch(
   SearchRequest.builder()
      .query("The World")
      .topK(TOP_K)
      .similarityThreshold(SIMILARITY_THRESHOLD)
      .filterExpression("country in ['UK', 'NL'] && year >= 2020").build());
```

或者以编程方式使用表达式 DSL：

```java
FilterExpressionBuilder b = new FilterExpressionBuilder();

vectorStore.similaritySearch(
    SearchRequest.builder()
      .query("The World")
      .topK(TOP_K)
      .similarityThreshold(SIMILARITY_THRESHOLD)
      .filterExpression(b.and(
         b.in("country", "UK", "NL"),
         b.gte("year", 2020)).build()).build());
```

这些可移植的过滤表达式会自动转换为 Azure 搜索专有的 [OData 过滤器](https://learn.microsoft.com/en-us/azure/search/search-query-odata-filter)。例如，下面的可移植过滤表达式：

```sql
country in ['UK', 'NL'] && year >= 2020
```

会被转换为以下 Azure OData [过滤表达式](https://learn.microsoft.com/en-us/azure/search/search-query-odata-filter)：

```graphql
$filter search.in(meta_country, 'UK,NL', ',') and meta_year ge 2020
```

## 自定义字段名 (Custom Field Names)

默认情况下，Azure 向量存储使用 Azure AI 搜索索引中的以下字段名：

* `content` - 用于文档文本
* `embedding` - 用于向量嵌入
* `metadata` - 用于文档元数据

不过，当与使用不同字段名的既有 Azure AI 搜索索引配合使用时，你可以配置自定义字段名以匹配你的索引模式。这样你就能把 Spring AI 集成到已有索引中，而无需修改它们。

### 使用场景 (Use Cases)

自定义字段名在以下情况下特别有用：

* **与已有索引集成**：你的组织已经有采用既定字段命名约定的 Azure AI 搜索索引（例如 `chunk_text`、`vector`、`meta_data`）。
* **遵循命名规范**：你的团队遵循与默认值不同的特定命名约定。
* **从其他系统迁移**：你正在从另一个向量数据库或搜索系统迁移，希望保持字段名一致。

### 通过属性配置 (Configuration via Properties)

你可以使用 Spring Boot 应用属性配置自定义字段名：

```properties
spring.ai.vectorstore.azure.url=${AZURE_AI_SEARCH_ENDPOINT}
spring.ai.vectorstore.azure.api-key=${AZURE_AI_SEARCH_API_KEY}
spring.ai.vectorstore.azure.index-name=my-existing-index
spring.ai.vectorstore.azure.initialize-schema=false

# Custom field names to match existing index schema
spring.ai.vectorstore.azure.content-field-name=chunk_text
spring.ai.vectorstore.azure.embedding-field-name=vector
spring.ai.vectorstore.azure.metadata-field-name=meta_data
```

> **重要**：使用带自定义字段名的既有索引时，请设置 `initialize-schema=false`，以防 Spring AI 尝试用默认模式创建新索引。

### 通过 Builder API 配置 (Configuration via Builder API)

或者，你也可以用 builder API 以编程方式配置自定义字段名：

```java
@Bean
public VectorStore vectorStore(SearchIndexClient searchIndexClient, EmbeddingModel embeddingModel) {

	return AzureVectorStore.builder(searchIndexClient, embeddingModel)
		.indexName("my-existing-index")
		.initializeSchema(false) // Don't create schema - use existing index
		// Configure custom field names to match existing index
		.contentFieldName("chunk_text")
		.embeddingFieldName("vector")
		.metadataFieldName("meta_data")
		.filterMetadataFields(List.of(
			MetadataField.text("category"),
			MetadataField.text("source")))
		.build();
}
```

### 完整示例：使用已有索引 (Complete Example: Working with Existing Index)

下面是一个完整示例，展示如何让 Spring AI 与使用自定义字段名的既有 Azure AI 搜索索引配合工作：

```java
@Configuration
public class VectorStoreConfig {

	@Bean
	public SearchIndexClient searchIndexClient() {
		return new SearchIndexClientBuilder()
			.endpoint(System.getenv("AZURE_AI_SEARCH_ENDPOINT"))
			.credential(new AzureKeyCredential(System.getenv("AZURE_AI_SEARCH_API_KEY")))
			.buildClient();
	}

	@Bean
	public VectorStore vectorStore(SearchIndexClient searchIndexClient,
			EmbeddingModel embeddingModel) {

		return AzureVectorStore.builder(searchIndexClient, embeddingModel)
			.indexName("production-documents-index")
			.initializeSchema(false) // Use existing index
			// Map to existing index field names
			.contentFieldName("document_text")
			.embeddingFieldName("text_vector")
			.metadataFieldName("document_metadata")
			// Define filterable metadata fields from existing schema
			.filterMetadataFields(List.of(
				MetadataField.text("department"),
				MetadataField.int64("year"),
				MetadataField.date("created_date")))
			.defaultTopK(10)
			.defaultSimilarityThreshold(0.75)
			.build();
	}
}
```

之后你就可以像平常一样使用该向量存储：

```java
// Search using the existing index with custom field names
List<Document> results = vectorStore.similaritySearch(
	SearchRequest.builder()
		.query("artificial intelligence")
		.topK(5)
		.filterExpression("department == 'Engineering' && year >= 2023")
		.build());

// The results contain documents with text from the 'document_text' field
results.forEach(doc -> System.out.println(doc.getText()));
```

### 用自定义字段名创建新索引 (Creating New Index with Custom Field Names)

你也可以通过设置 `initializeSchema=true` 来用自定义字段名创建新索引：

```java
@Bean
public VectorStore vectorStore(SearchIndexClient searchIndexClient,
		EmbeddingModel embeddingModel) {

	return AzureVectorStore.builder(searchIndexClient, embeddingModel)
		.indexName("new-custom-index")
		.initializeSchema(true) // Create new index with custom field names
		.contentFieldName("text_content")
		.embeddingFieldName("content_vector")
		.metadataFieldName("doc_metadata")
		.filterMetadataFields(List.of(
			MetadataField.text("category"),
			MetadataField.text("author")))
		.build();
}
```

这会用你的自定义字段名创建一个新的 Azure AI 搜索索引，让你从一开始就建立自己的命名约定。

## 访问原生客户端 (Accessing the Native Client)

Azure 向量存储实现通过 `getNativeClient()` 方法提供对底层原生 Azure 搜索客户端（`SearchClient`）的访问：

```java
AzureVectorStore vectorStore = context.getBean(AzureVectorStore.class);
Optional<SearchClient> nativeClient = vectorStore.getNativeClient();

if (nativeClient.isPresent()) {
    SearchClient client = nativeClient.get();
    // Use the native client for Azure Search-specific operations
}
```

原生客户端让你可以使用 Azure 搜索特有的功能与操作，这些可能并未通过 `VectorStore` 接口暴露出来。

## 相关笔记

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/Reference/Models/embeddings/036 Azure OpenAI]]
- [[Java/Spring AI/Reference/Vector Databases/086 Azure Cosmos DB]]
