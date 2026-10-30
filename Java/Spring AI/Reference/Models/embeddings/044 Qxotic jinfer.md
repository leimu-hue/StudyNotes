---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/jinfer-embeddings.html
status: 已完成
---

# Qxotic jinfer 嵌入 (Qxotic jinfer Embeddings)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/jinfer-embeddings.html（Spring AI 2.0.2 Reference）

[jinfer](https://qxotic.ai/jinfer) 是 [Qxotic AI](https://qxotic.ai) 项目提供的纯 JVM 推理引擎。它在你的应用 JVM 内运行 GGUF 嵌入模型与重排序模型，无需单独的推理服务器或外部服务。

Spring AI 应用通过两个类使用 jinfer：

* `JinferEmbeddingModel` 实现 Spring AI 的 `EmbeddingModel`。
* `JinferDocumentPostProcessor` 实现 RAG 的 `DocumentPostProcessor`，用本地重排序模型对检索到的文档进行重排序。参见[重排序](#重排序-reranking)。

> **注意**：jinfer 的 Spring AI 集成是由 Qxotic AI 项目维护的外部模块，不属于 Spring AI 仓库。其构件以 `com.qxotic` group 发布到 Maven Central。

## 前置条件 (Prerequisites)

jinfer 嵌入模型的要求与 [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|jinfer 对话模型]]的要求相同：

* Java 25 或更高版本。
* JVM 参数 `--add-modules jdk.incubator.vector --enable-native-access=ALL-UNNAMED`。
* Spring Boot 4.1 与 Spring AI 2.0。

模型可配置为本地 `.gguf` 路径，或配置为模型引用（model reference），例如 `Qwen/Qwen3-Embedding-0.6B-GGUF:Q8_0`。模型引用会在首次使用时下载并缓存。

### 受支持的模型 (Supported Models)

| Model | Artifact | Notes |
| --- | --- | --- |
| [Qwen3-Embedding](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF)（0.6B、4B、8B） | `jinfer-qwen3` | 经 Matryoshka 训练：输出维度可按请求缩减。 |
| [LFM2.5-Embedding-350M](https://huggingface.co/LiquidAI/LFM2.5-Embedding-350M-GGUF) | `jinfer-lfm2` | 输出维度固定。 |
| [Qwen3-Reranker](https://huggingface.co/mradermacher/Qwen3-Reranker-0.6B-GGUF) | `jinfer-qwen3` | 重排序模型。分数是 `[0, 1]` 区间内的概率。 |
| [LFM2.5-ColBERT-350M](https://huggingface.co/LiquidAI/LFM2.5-ColBERT-350M-GGUF) | `jinfer-lfm2` | 重排序模型。分数是无界的 MaxSim 求和值。 |

`jinfer-models-all` 包含所有模型家族。

## 自动配置 (Auto-configuration)

添加 jinfer Spring Boot 启动器以及你需要的模型家族。请按 [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|jinfer 对话模型]]文档中的说明导入这两个 BOM。

**Maven**

```xml
<dependency>
    <groupId>com.qxotic</groupId>
    <artifactId>jinfer-spring-ai-spring-boot-starter</artifactId>
</dependency>
<dependency>
    <groupId>com.qxotic</groupId>
    <artifactId>jinfer-qwen3</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation platform('org.springframework.ai:spring-ai-bom:2.0.1')
    implementation platform('com.qxotic:jinfer-bom:0.3.1')
    implementation 'com.qxotic:jinfer-spring-ai-spring-boot-starter'
    implementation 'com.qxotic:jinfer-qwen3'
}
```

可选的 `jam-native` 和 `jam-vector` 运行时依赖可以加速推理。参见 jinfer 对话模型文档中的「可选的矩阵乘法后端（Optional Matrix-Multiplication Backends）」一节。

### 嵌入属性 (Embedding Properties)

> **注意**：
>
> 与对话模型不同，jinfer 嵌入模型必须通过 `spring.ai.model.embedding=jinfer` 显式选择。仅配置 `spring.ai.jinfer.embedding.model` 并不会启用它。

前缀 `spring.ai.jinfer.embedding` 是 jinfer 嵌入模型的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.model.embedding | 选择嵌入提供商。将它设为 `jinfer`。 | - |
| spring.ai.jinfer.embedding.model | **必填。** 本地 GGUF 路径或模型引用，例如 `Qwen/Qwen3-Embedding-0.6B-GGUF:Q8_0`。 | - |
| spring.ai.jinfer.embedding.context-capacity | 批处理窗口，同时也是每个被嵌入文本的最大长度（以 token 计）。值越大，一次前向传播可容纳的文本越多、可接受的文本越长，但内存占用也更高。`0` 表示使用模型的上下文长度上限。 | `2048` |

```yaml
spring:
  ai:
    model:
      embedding: jinfer
    jinfer:
      embedding:
        model: Qwen/Qwen3-Embedding-0.6B-GGUF:Q8_0
        context-capacity: 2048
```

对话模型与嵌入模型可以并列配置。例如，一个 RAG 应用可以在同一个 JVM 中运行它的对话模型、嵌入模型以及一个内存型 `SimpleVectorStore`。

## 运行时选项 (Runtime Options)

`JinferEmbeddingModel` 接受 Spring AI 标准的 `EmbeddingOptions`：

* `dimensions` 会把向量截断到更小的尺寸，并再次进行 L2 归一化。这仅对经 Matryoshka 训练的模型有效：Qwen3-Embedding 接受从 32 到其原生维度的任意尺寸。输出维度固定的模型会拒绝该选项，而不是返回被截断的前缀。
* `model` 必须是已加载的模型，或未设置。每个实例都绑定到一个 GGUF 文件。

```java
EmbeddingResponse response = embeddingModel.call(
    new EmbeddingRequest(List.of("Hello World", "World is big and salvation is near"),
        EmbeddingOptions.builder().dimensions(256).build()));
```

`JinferEmbeddingModel` 以批处理方式处理输入：一次前向传播即可嵌入许多文本。因此，摄取数以百计的 RAG 分块只需要少数几次遍历，而不是每个分块一次。返回的用量（usage）中的 token 数来自模型真实的 tokenizer，而不是估算值。

`JinferEmbeddingModel` 会记录 Spring AI 标准的嵌入模型观测（observations），使用的提供商名称为 `jinfer`。

## 重排序 (Reranking)

重排序器（reranker）按每个检索到的文档是否真正回答了查询来打分，而不是按嵌入相似度打分。`JinferDocumentPostProcessor` 实现 RAG 的 `DocumentPostProcessor` 接口，并运行本地重排序模型。

### 重排序属性 (Reranking Properties)

当设置了 `spring.ai.jinfer.rerank.model` 时会创建重排序器 Bean。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.jinfer.rerank.model | 重排序器的本地 GGUF 路径或模型引用，例如 `mradermacher/Qwen3-Reranker-0.6B-GGUF:Q8_0`。设置该项即创建 Bean。 | - |
| spring.ai.jinfer.rerank.context-capacity | 查询与文档合计的最大长度（以 token 计）。`0` 表示使用模型的上下文长度上限。 | `2048` |
| spring.ai.jinfer.rerank.instruction | 提供给重排序器的任务指令。未设置时使用模型卡（model card）中的措辞。 | - |
| spring.ai.jinfer.rerank.top-k | 只保留最好的 `top-k` 个文档。`0` 表示全部保留。 | `0` |
| spring.ai.jinfer.rerank.min-score | 丢弃分数低于该值的文档。Qwen3-Reranker 的分数是概率，其中 `0.5` 表示模型会回答「是」。LFM2.5-ColBERT 的分数是无界的，因此只能用它们排序或作相对阈值。 | - |

### 在 RAG 管道中使用重排序器 (Using the Reranker in a RAG Pipeline)

把自动配置的 `DocumentPostProcessor` 加入 `RetrievalAugmentationAdvisor`：

```java
@Bean
RetrievalAugmentationAdvisor ragAdvisor(VectorStore vectorStore, DocumentPostProcessor reranker) {
    return RetrievalAugmentationAdvisor.builder()
        .documentRetriever(VectorStoreDocumentRetriever.builder()
            .vectorStore(vectorStore)
            .topK(20)                       // retrieve generously ...
            .build())
        .documentPostProcessors(reranker)   // ... then let the reranker keep the best ones
        .build();
}
```

返回的文档按从优到劣排序。每个文档的 `getScore()` 保存重排序器的相关性分数，它会替换掉来自向量存储的相似度分数。分数相同的文档保持原有顺序。一次调用中的所有文档共享已处理的查询前缀，因此查询只处理一次，而不是每个文档处理一次。

## 手动配置 (Manual Configuration)

要在不使用 Spring Boot 自动配置的情况下使用 jinfer，请依赖 `com.qxotic:jinfer-spring-ai` 以及你需要的模型家族。若要使用重排序，还要添加 `org.springframework.ai:spring-ai-rag`。

```java
try (var embeddingModel = JinferEmbeddingModel.builder()
            .model("Qwen/Qwen3-Embedding-0.6B-GGUF:Q8_0")   // or .modelPath(Path.of("embed.gguf"))
            .contextCapacity(2048)
            .build();
     var reranker = JinferDocumentPostProcessor.builder()
            .model("mradermacher/Qwen3-Reranker-0.6B-GGUF:Q8_0")
            .topK(1)
            .build()) {

    float[] vector = embeddingModel.embed("How do I reset my password?");
    System.out.println("Dimensions: " + vector.length);

    List<Document> ranked = reranker.process(new Query("How do I reset my password?"), List.of(
            new Document("Use the password reset link on the sign-in page."),
            new Document("Standard shipping takes three business days.")));
}
```

当你自行构建这些模型时，应用就拥有了它们：请使用 try-with-resources，或在关闭时关闭它们。

每个实例一次处理一个请求。若要并行处理，请构建多个实例：操作系统的页缓存会在它们之间共享内存映射的权重。另一种做法是把权重加载到由你的代码管理的 arena 中，使用 `model(loaded)` 构建，并用 `fork()` 创建额外的管道。

## 相关笔记

- [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|Qxotic jinfer 对话模型]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)|检索增强生成（RAG）]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
- [示例：单 JVM 内的本地 RAG](https://github.com/qxoticai/qxotic/tree/main/jinfer/jinfer-example-local-rag)
