---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/vertexai-embeddings-multimodal.html
status: 已完成
---

# VertexAI 多模态嵌入 (VertexAI Multimodal Embedding)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/vertexai-embeddings-multimodal.html（Spring AI 2.0.2 Reference）

> **注意**：实验性（EXPERIMENTAL）。仅用于实验目的。目前尚不兼容 `VectorStores`。

Vertex AI 支持两类嵌入模型：文本与多模态。本文介绍如何使用 Vertex AI 的 [多模态嵌入 API](https://cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-multimodal-embeddings) 创建多模态嵌入。

多模态嵌入模型会根据你提供的输入生成 1408 维向量，输入可以包含图像、文本和视频数据的组合。这些嵌入向量随后可用于图像分类、视频内容审核等后续任务。

图像嵌入向量与文本嵌入向量处于同一语义空间中，且维度相同。因此，在按文本搜索图像、或按图像搜索视频等用例中，这些向量可以互换使用。

> **注意**：VertexAI 多模态 API 施加了[以下限制](https://cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-multimodal-embeddings#api-limits)。

> **提示**：对于纯文本嵌入用例，我们建议改用 [[Java/Spring AI/Reference/Models/embeddings/045 VertexAI Text Embedding|Vertex AI 文本嵌入模型]]。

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
> 启用：`spring.ai.model.embedding.multimodal=vertexai`（默认即启用）
>
> 禁用：`spring.ai.model.embedding.multimodal=none`（或任何不匹配 `vertexai` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

前缀 `spring.ai.vertex.ai.embedding.multimodal` 是用于配置 VertexAI 多模态嵌入模型实现的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.vertex.ai.embedding.multimodal.enabled（已移除，不再有效） | 启用 Vertex AI 嵌入 API 模型。 | true |
| spring.ai.model.embedding.multimodal=vertexai | 启用 Vertex AI 嵌入 API 模型。 | vertexai |
| spring.ai.vertex.ai.embedding.multimodal.model | 可以通过以下模型获得多模态嵌入： | multimodalembedding@001 |
| spring.ai.vertex.ai.embedding.multimodal.dimensions | 指定更低维度的嵌入。默认情况下，一个嵌入请求会为一种数据类型返回 1408 维浮点向量。你也可以为文本和图像数据指定更低维度的嵌入（128、256 或 512 维浮点向量）。  | 1408 |
| spring.ai.vertex.ai.embedding.multimodal.video-start-offset-sec | 视频片段的起始偏移量（秒）。若未指定，按 max(0, endOffsetSec - 120) 计算。  | - |
| spring.ai.vertex.ai.embedding.multimodal.video-end-offset-sec | 视频片段的结束偏移量（秒）。若未指定，按 min(video length, startOffSec + 120) 计算。如果同时指定了 startOffSec 和 endOffSec，则 endOffsetSec 会被调整为 min(startOffsetSec+120, endOffsetSec)。  | - |
| spring.ai.vertex.ai.embedding.multimodal.video-interval-sec | 生成嵌入的视频间隔。`interval_sec` 的最小值为 4。若间隔小于 4，会返回 `InvalidArgumentError`。间隔的最大值没有限制。不过，如果间隔大于 min(video length, 120s)，会影响所生成嵌入的质量。默认值：16。  | - |

## 手动配置 (Manual Configuration)

[VertexAiMultimodalEmbeddingModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-vertex-ai-embedding/src/main/java/org/springframework/ai/vertexai/embedding/VertexAiMultimodalEmbeddingModel.java) 实现了 `DocumentEmbeddingModel`。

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

接下来，创建一个 `VertexAiMultimodalEmbeddingModel` 并用它生成嵌入：

```java
VertexAiEmbeddingConnectionDetails connectionDetails = 
    VertexAiEmbeddingConnectionDetails.builder()
        .projectId(System.getenv(<VERTEX_AI_GEMINI_PROJECT_ID>))
        .location(System.getenv(<VERTEX_AI_GEMINI_LOCATION>))
        .build();

VertexAiMultimodalEmbeddingOptions options = VertexAiMultimodalEmbeddingOptions.builder()
    .model(VertexAiMultimodalEmbeddingOptions.DEFAULT_MODEL_NAME)
    .build();

var embeddingModel = new VertexAiMultimodalEmbeddingModel(this.connectionDetails, this.options);

Media imageMedial = new Media(MimeTypeUtils.IMAGE_PNG, new ClassPathResource("/test.image.png"));
Media videoMedial = new Media(new MimeType("video", "mp4"), new ClassPathResource("/test.video.mp4"));

var document = new Document("Explain what do you see on this video?", List.of(this.imageMedial, this.videoMedial), Map.of());

EmbeddingResponse embeddingResponse = this.embeddingModel
	.embedForResponse(List.of("Hello World", "World is big and salvation is near"));

DocumentEmbeddingRequest embeddingRequest = new DocumentEmbeddingRequest(List.of(this.document),
        EmbeddingOptions.EMPTY);

EmbeddingResponse embeddingResponse = multiModelEmbeddingModel.call(this.embeddingRequest);

assertThat(embeddingResponse.getResults()).hasSize(3);
```

## 相关笔记

- [[Java/Spring AI/Reference/Models/embeddings/045 VertexAI Text Embedding|VertexAI 文本嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|向量数据库总览]]
