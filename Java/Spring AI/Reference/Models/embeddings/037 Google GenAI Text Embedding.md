---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/google-genai-embeddings-text.html
status: 已完成
---

# Google GenAI 文本嵌入 (Google GenAI Text Embedding)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/google-genai-embeddings-text.html（Spring AI 2.0.2 Reference）

[Google GenAI 嵌入 API](https://ai.google.dev/gemini-api/docs/embeddings)通过 Gemini Developer API 或 Vertex AI 使用 Google 的嵌入模型来生成文本嵌入。本文介绍如何使用 Google GenAI 文本嵌入 API 创建文本嵌入。

Google GenAI 文本嵌入 API 使用稠密向量（dense vector）表示。与倾向于把单词直接映射为数字的稀疏向量不同，稠密向量旨在更好地表示一段文本的含义。在生成式 AI 中使用稠密向量嵌入的好处是：你不必再寻找直接的单词或语法匹配，而是能更好地检索与查询含义一致的段落，即使这些段落使用的语言不同。

> **注意**：
>
> 目前，Google GenAI SDK 仅支持文本嵌入。多模态嵌入支持尚在等待中，待 SDK 提供后即会加入。

该实现提供两种认证模式：

- **Gemini Developer API**：使用 API key，适合快速原型开发与开发调试
- **Vertex AI**：使用 Google Cloud 凭证，适合具备企业级特性的生产部署

## 前置条件 (Prerequisites)

从以下认证方式中选择一种：

### 方式 1：Gemini Developer API（API Key）(Option 1: Gemini Developer API (API Key))

- 从 [Google AI Studio](https://aistudio.google.com/app/apikey) 获取 API key
- 将 API key 设置为环境变量，或写入应用属性

### 方式 2：Vertex AI（Google Cloud）(Option 2: Vertex AI (Google Cloud))

- 安装适用于你操作系统的 [gcloud](https://cloud.google.com/sdk/docs/install) CLI。
- 运行以下命令进行认证。把 `PROJECT_ID` 替换为你的 Google Cloud 项目 ID，把 `ACCOUNT` 替换为你的 Google Cloud 用户名。

```bash
gcloud config set project <PROJECT_ID> &&
gcloud auth application-default login <ACCOUNT>
```

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 构件发布在 Maven Central 和 Spring Snapshot 仓库中。请参考[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把这些仓库添加到构建系统。

为便于依赖管理，Spring AI 提供了一个 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建系统。

## 自动配置 (Auto-configuration)

> **注意**：
>
> Spring AI 自动配置、启动器模块的构件名称已有重大变化。更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Google GenAI 嵌入模型提供 Spring Boot 自动配置。要启用它，请在项目的 Maven `pom.xml` 文件中添加以下依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-google-genai-embedding</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-google-genai-embedding'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

### 嵌入属性 (Embedding Properties)

#### 连接属性 (Connection Properties)

前缀 `spring.ai.google.genai.embedding` 用作属性前缀，让你连接到 Google GenAI 嵌入 API。

> **注意**：
>
> 连接属性与 Google GenAI 对话（Chat）模块共用。如果你同时使用对话与嵌入，只需配置一次连接，既可以使用 `spring.ai.google.genai` 前缀（用于对话），也可以使用 `spring.ai.google.genai.embedding` 前缀（用于嵌入）。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.google.genai.embedding.api-key   | Gemini Developer API 的 API key。提供后，客户端会使用 Gemini Developer API 而不是 Vertex AI。 |  - |
| spring.ai.google.genai.embedding.project-id   | Google Cloud Platform 项目 ID（Vertex AI 模式必需） |  - |
| spring.ai.google.genai.embedding.location   | Google Cloud 区域（Vertex AI 模式必需） |  - |
| spring.ai.google.genai.embedding.credentials-uri   | Google Cloud 凭证的 URI。提供后会用它创建用于认证的 `GoogleCredentials` 实例。 |  - |

> **注意**：
>
> 现在，嵌入自动配置的启用与禁用通过前缀为 `spring.ai.model.embedding` 的顶层属性进行配置。
>
> 启用：`spring.ai.model.embedding.text=google-genai`（默认即启用）
>
> 禁用：`spring.ai.model.embedding.text=none`（或任何不匹配 `google-genai` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

#### 文本嵌入属性 (Text Embedding Properties)

前缀 `spring.ai.google.genai.embedding.text` 是用于配置 Google GenAI 文本嵌入模型实现的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.model.embedding.text | 启用 Google GenAI 嵌入 API 模型。 | google-genai |
| spring.ai.google.genai.embedding.text.model | 要使用的 [Google GenAI 文本嵌入模型](https://ai.google.dev/gemini-api/docs/models/gemini#text-embedding)。受支持的模型包括 `text-embedding-004` 和 `text-multilingual-embedding-002` | text-embedding-004 |
| spring.ai.google.genai.embedding.text.task-type | 预期下游应用类型，用于帮助模型生成更高质量的嵌入。可用的 [task-types](https://ai.google.dev/api/embeddings#tasktype)：`RETRIEVAL_QUERY`、`RETRIEVAL_DOCUMENT`、`SEMANTIC_SIMILARITY`、`CLASSIFICATION`、`CLUSTERING`、`QUESTION_ANSWERING`、`FACT_VERIFICATION`  | `RETRIEVAL_DOCUMENT` |
| spring.ai.google.genai.embedding.text.title | 可选标题，仅当 `task_type=RETRIEVAL_DOCUMENT` 时有效。  | - |
| spring.ai.google.genai.embedding.text.dimensions | 输出嵌入应具有的维度数。模型版本 004 及更高版本支持。你可以用该参数减小嵌入尺寸，例如为优化存储。  | - |
| spring.ai.google.genai.embedding.text.auto-truncate | 设为 `true` 时，输入文本会被截断。设为 `false` 时，如果输入文本超过模型支持的最大长度，则返回错误。  | true |

## 示例控制器 (Sample Controller)

在 [start.spring.io](https://start.spring.io/) 上[创建](https://start.spring.io/)一个新的 Spring Boot 项目，并把你 pom（或 gradle）依赖中添加 `spring-ai-starter-model-google-genai-embedding`。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，用于启用并配置 Google GenAI 嵌入模型：

### 使用 Gemini Developer API（API Key）(Using Gemini Developer API (API Key))

```properties
spring.ai.google.genai.embedding.api-key=YOUR_API_KEY
spring.ai.google.genai.embedding.text.model=text-embedding-004
```

### 使用 Vertex AI (Using Vertex AI)

```properties
spring.ai.google.genai.embedding.project-id=YOUR_PROJECT_ID
spring.ai.google.genai.embedding.location=YOUR_PROJECT_LOCATION
spring.ai.google.genai.embedding.text.model=text-embedding-004
```

这会创建一个 `GoogleGenAiTextEmbeddingModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用嵌入模型生成嵌入。

```java
@RestController
public class EmbeddingController {

    private final EmbeddingModel embeddingModel;

    @Autowired
    public EmbeddingController(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }

    @GetMapping("/ai/embedding")
    public Map embed(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        EmbeddingResponse embeddingResponse = this.embeddingModel.embedForResponse(List.of(message));
        return Map.of("embedding", embeddingResponse);
    }
}
```

## 手动配置 (Manual Configuration)

[GoogleGenAiTextEmbeddingModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-google-genai-embedding/src/main/java/org/springframework/ai/google/genai/text/GoogleGenAiTextEmbeddingModel.java) 实现了 `EmbeddingModel`。

在项目的 Maven `pom.xml` 文件中添加 `spring-ai-google-genai-embedding` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-google-genai-embedding</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-google-genai-embedding'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

接下来，创建一个 `GoogleGenAiTextEmbeddingModel` 并用它进行文本嵌入：

### 使用 API Key (Using API Key)

```java
GoogleGenAiEmbeddingConnectionDetails connectionDetails =
    GoogleGenAiEmbeddingConnectionDetails.builder()
        .apiKey(System.getenv("GOOGLE_API_KEY"))
        .build();

GoogleGenAiTextEmbeddingOptions options = GoogleGenAiTextEmbeddingOptions.builder()
    .model(GoogleGenAiTextEmbeddingOptions.DEFAULT_MODEL_NAME)
    .taskType(TaskType.RETRIEVAL_DOCUMENT)
    .build();

var embeddingModel = new GoogleGenAiTextEmbeddingModel(connectionDetails, options);

EmbeddingResponse embeddingResponse = embeddingModel
	.embedForResponse(List.of("Hello World", "World is big and salvation is near"));
```

### 使用 Vertex AI (Using Vertex AI)

```java
GoogleGenAiEmbeddingConnectionDetails connectionDetails =
    GoogleGenAiEmbeddingConnectionDetails.builder()
        .projectId(System.getenv("GOOGLE_CLOUD_PROJECT"))
        .location(System.getenv("GOOGLE_CLOUD_LOCATION"))
        .build();

GoogleGenAiTextEmbeddingOptions options = GoogleGenAiTextEmbeddingOptions.builder()
    .model(GoogleGenAiTextEmbeddingOptions.DEFAULT_MODEL_NAME)
    .taskType(TaskType.RETRIEVAL_DOCUMENT)
    .build();

var embeddingModel = new GoogleGenAiTextEmbeddingModel(connectionDetails, options);

EmbeddingResponse embeddingResponse = embeddingModel
	.embedForResponse(List.of("Hello World", "World is big and salvation is near"));
```

## 任务类型 (Task Types)

Google GenAI 嵌入 API 支持不同的任务类型，以便针对特定用例优化嵌入：

- `RETRIEVAL_QUERY`：针对检索系统中的搜索查询优化
- `RETRIEVAL_DOCUMENT`：针对检索系统中的文档优化
- `SEMANTIC_SIMILARITY`：针对衡量文本之间的语义相似度优化
- `CLASSIFICATION`：针对文本分类任务优化
- `CLUSTERING`：针对相似文本聚类优化
- `QUESTION_ANSWERING`：针对问答系统优化
- `FACT_VERIFICATION`：针对事实核查任务优化

使用不同任务类型的示例：

```java
// For indexing documents
GoogleGenAiTextEmbeddingOptions docOptions = GoogleGenAiTextEmbeddingOptions.builder()
    .model("text-embedding-004")
    .taskType(TaskType.RETRIEVAL_DOCUMENT)
    .title("Product Documentation")  // Optional title for documents
    .build();

// For search queries
GoogleGenAiTextEmbeddingOptions queryOptions = GoogleGenAiTextEmbeddingOptions.builder()
    .model("text-embedding-004")
    .taskType(TaskType.RETRIEVAL_QUERY)
    .build();
```

## 维度缩减 (Dimension Reduction)

对于模型版本 004 及更高版本，你可以减小嵌入维度以优化存储：

```java
GoogleGenAiTextEmbeddingOptions options = GoogleGenAiTextEmbeddingOptions.builder()
    .model("text-embedding-004")
    .dimensions(256)  // Reduce from default 768 to 256 dimensions
    .build();
```

## 从 Vertex AI 文本嵌入迁移 (Migration from Vertex AI Text Embeddings)

如果你目前正在使用 Vertex AI 文本嵌入实现（`spring-ai-vertex-ai-embedding`），可以以最小的改动迁移到 Google GenAI：

关键差异：

1. **SDK**：Google GenAI 使用新的 `com.google.genai.Client`，而不是 Vertex AI SDK
2. **认证**：同时支持 API key 和 Google Cloud 凭证（Vertex AI 模式）
3. **包名（Package Names）**：类位于 `org.springframework.ai.google.genai.text`，而不是 `org.springframework.ai.vertexai.embedding`
4. **属性前缀（Property Prefix）**：使用 `spring.ai.google.genai.embedding`，而不是 `spring.ai.vertex.ai.embedding`
5. **连接详情（Connection Details）**：使用 `GoogleGenAiEmbeddingConnectionDetails`，而不是 `VertexAiEmbeddingConnectionDetails`

Google GenAI 既支持用 API key 进行快速原型开发，也支持通过 Google Cloud 凭证以 Vertex AI 进行生产部署。

## 相关笔记

- [[Java/Spring AI/Reference/Models/embeddings/045 VertexAI Text Embedding|VertexAI 文本嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)|检索增强生成（RAG）]]
