---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/vertexai-embeddings-text.html
status: 已完成
---

# VertexAI 文本嵌入 (VertexAI Text Embedding)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/vertexai-embeddings-text.html（Spring AI 2.0.2 Reference）

Vertex AI 支持两类嵌入模型：文本与多模态。本文介绍如何使用 Vertex AI 的 [文本嵌入 API](https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/text-embeddings-api) 创建文本嵌入。

Vertex AI 文本嵌入 API 使用稠密向量（dense vector）表示。与倾向于把单词直接映射为数字的稀疏向量不同，稠密向量旨在更好地表示一段文本的含义。在生成式 AI 中使用稠密向量嵌入的好处是：你不必再寻找直接的单词或语法匹配，而是能更好地检索与查询含义一致的段落，即使这些段落使用的语言不同。

## 前置条件 (Prerequisites)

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

Spring AI 为 VertexAI 嵌入模型提供 Spring Boot 自动配置。要启用它，请在项目的 Maven `pom.xml` 文件中添加以下依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-vertex-ai-embedding</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-vertex-ai-embedding'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

### 嵌入属性 (Embedding Properties)

前缀 `spring.ai.vertex.ai.embedding` 用作属性前缀，让你连接到 VertexAI 嵌入 API。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.vertex.ai.embedding.project-id   |  Google Cloud Platform 项目 ID |  - |
| spring.ai.vertex.ai.embedding.location   | 区域（Region） |  - |
| spring.ai.vertex.ai.embedding.api-endpoint   | Vertex AI 嵌入 API 端点。 |  - |

> **注意**：
>
> 现在，嵌入自动配置的启用与禁用通过前缀为 `spring.ai.model.embedding` 的顶层属性进行配置。
>
> 启用：`spring.ai.model.embedding.text=vertexai`（默认即启用）
>
> 禁用：`spring.ai.model.embedding.text=none`（或任何不匹配 `vertexai` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

前缀 `spring.ai.vertex.ai.embedding.text` 是用于配置 VertexAI 文本嵌入模型实现的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.vertex.ai.embedding.text.enabled（已移除，不再有效） | 启用 Vertex AI 嵌入 API 模型。 | true |
| spring.ai.model.embedding.text | 启用 Vertex AI 嵌入 API 模型。 | vertexai |
| spring.ai.vertex.ai.embedding.text.model | 要使用的 [Vertex 文本嵌入模型](https://cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-text-embeddings#supported-models) | text-embedding-004 |
| spring.ai.vertex.ai.embedding.text.task-type | 预期下游应用类型，用于帮助模型生成更高质量的嵌入。可用的 [task-types](https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/text-embeddings-api#request_body)  | `RETRIEVAL_DOCUMENT` |
| spring.ai.vertex.ai.embedding.text.title | 可选标题，仅当 `task_type=RETRIEVAL_DOCUMENT` 时有效。  | - |
| spring.ai.vertex.ai.embedding.text.dimensions | 输出嵌入应具有的维度数。模型版本 004 及更高版本支持。你可以用该参数减小嵌入尺寸，例如为优化存储。  | - |
| spring.ai.vertex.ai.embedding.text.auto-truncate | 设为 `true` 时，输入文本会被截断。设为 `false` 时，如果输入文本超过模型支持的最大长度，则返回错误。  | true |

## 示例控制器 (Sample Controller)

在 [start.spring.io](https://start.spring.io/) 上[创建](https://start.spring.io/)一个新的 Spring Boot 项目，并把你 pom（或 gradle）依赖中添加 `spring-ai-starter-model-vertex-ai-embedding`。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，用于启用并配置 VertexAi 对话模型：

```properties
spring.ai.vertex.ai.embedding.project-id=<YOUR_PROJECT_ID>
spring.ai.vertex.ai.embedding.location=<YOUR_PROJECT_LOCATION>
spring.ai.vertex.ai.embedding.text.model=text-embedding-004
```

这会创建一个 `VertexAiTextEmbeddingModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用嵌入模型生成嵌入。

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

[VertexAiTextEmbeddingModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-vertex-ai-embedding/src/main/java/org/springframework/ai/vertexai/embedding/VertexAiTextEmbeddingModel.java) 实现了 `EmbeddingModel`。

在项目的 Maven `pom.xml` 文件中添加 `spring-ai-vertex-ai-embedding` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-vertex-ai-embedding</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-vertex-ai-embedding'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

接下来，创建一个 `VertexAiTextEmbeddingModel` 并用它进行文本生成：

```java
VertexAiEmbeddingConnectionDetails connectionDetails =
    VertexAiEmbeddingConnectionDetails.builder()
        .projectId(System.getenv(<VERTEX_AI_GEMINI_PROJECT_ID>))
        .location(System.getenv(<VERTEX_AI_GEMINI_LOCATION>))
        .build();

VertexAiTextEmbeddingOptions options = VertexAiTextEmbeddingOptions.builder()
    .model(VertexAiTextEmbeddingOptions.DEFAULT_MODEL_NAME)
    .build();

var embeddingModel = new VertexAiTextEmbeddingModel(this.connectionDetails, this.options);

EmbeddingResponse embeddingResponse = this.embeddingModel
	.embedForResponse(List.of("Hello World", "World is big and salvation is near"));
```

### 从 Google 服务账户加载凭证 (Load credentials from a Google Service Account)

要以编程方式从服务账户（Service Account）json 文件加载 `GoogleCredentials`，可以使用以下代码：

```java
GoogleCredentials credentials = GoogleCredentials.fromStream(<INPUT_STREAM_TO_CREDENTIALS_JSON>)
        .createScoped("https://www.googleapis.com/auth/cloud-platform");
credentials.refreshIfExpired();

VertexAiEmbeddingConnectionDetails connectionDetails =
    VertexAiEmbeddingConnectionDetails.builder()
        .projectId(System.getenv(<VERTEX_AI_GEMINI_PROJECT_ID>))
        .location(System.getenv(<VERTEX_AI_GEMINI_LOCATION>))
        .apiEndpoint(endpoint)
        .predictionServiceSettings(
            PredictionServiceSettings.newBuilder()
                .setEndpoint(endpoint)
                .setCredentialsProvider(FixedCredentialsProvider.create(credentials))
                .build());
```

## 相关笔记

- [[Java/Spring AI/Reference/Models/embeddings/046 VertexAI Multimodal Embedding|VertexAI 多模态嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/037 Google GenAI Text Embedding|Google GenAI 文本嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
