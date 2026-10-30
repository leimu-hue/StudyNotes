---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/onnx.html
status: 已完成
---

# ONNX Transformers 嵌入 (ONNX Transformers)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/onnx.html（Spring AI 2.0.2 Reference）

`TransformersEmbeddingModel` 是一个 `EmbeddingModel` 实现，它使用选定的 [sentence transformer](https://www.sbert.net/) 在本地计算[句子嵌入（sentence embeddings）](https://www.sbert.net/examples/applications/computing-embeddings/README.html#sentence-embeddings-with-transformers)。

你可以使用任意 [HuggingFace 嵌入模型](https://huggingface.co/spaces/mteb/leaderboard)。

它使用[预训练](https://www.sbert.net/docs/pretrained_models.html)的 transformer 模型，并将其序列化为 [Open Neural Network Exchange (ONNX)](https://onnx.ai/) 格式。

运行 ONNX 模型并在 Java 中计算嵌入，依靠的是 [Deep Java Library](https://djl.ai/) 和 Microsoft 的 [ONNX Java Runtime](https://onnxruntime.ai/docs/get-started/with-java.html) 库。

## 前置条件 (Prerequisites)

要在 Java 中运行，我们需要*把 Tokenizer 和 Transformer 模型序列化*为 `ONNX` 格式。

使用 optimum-cli 序列化——一种快速实现方式是使用 [optimum-cli](https://huggingface.co/docs/optimum/exporters/onnx/usage_guides/export_a_model#exporting-a-model-to-onnx-using-the-cli) 命令行工具。下面的代码片段准备一个 Python 虚拟环境、安装所需包，并使用 `optimum-cli` 序列化（例如导出）指定模型：

```bash
python3 -m venv venv
source ./venv/bin/activate
(venv) pip install --upgrade pip
(venv) pip install optimum onnx onnxruntime sentence-transformers
(venv) optimum-cli export onnx --model sentence-transformers/all-MiniLM-L6-v2 onnx-output-folder
```

该片段把 [sentence-transformers/all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) transformer 导出到 `onnx-output-folder` 文件夹。该文件夹包含嵌入模型所使用的 `tokenizer.json` 和 `model.onnx` 文件。

除了 all-MiniLM-L6-v2，你也可以选择任意 HuggingFace transformer 标识符，或提供直接的文件路径。

## 自动配置 (Auto-configuration)

> **注意**：
>
> Spring AI 自动配置、启动器模块的构件名称已有重大变化。更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 ONNX Transformer 嵌入模型提供 Spring Boot 自动配置。要启用它，请在项目的 Maven `pom.xml` 文件中添加以下依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-transformers</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-transformers'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。并参考[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把这些仓库添加到构建系统。

要配置它，使用 `spring.ai.embedding.transformer.*` 属性。

例如，在 _application.properties_ 文件中添加以下内容，以 [intfloat/e5-small-v2](https://huggingface.co/intfloat/e5-small-v2) 文本嵌入模型来配置客户端：

```properties
spring.ai.embedding.transformer.onnx.model-uri=https://huggingface.co/intfloat/e5-small-v2/resolve/main/model.onnx
spring.ai.embedding.transformer.tokenizer.uri=https://huggingface.co/intfloat/e5-small-v2/raw/main/tokenizer.json
```

受支持属性的完整列表如下：

### 嵌入属性 (Embedding Properties)

> **注意**：
>
> 现在，嵌入自动配置的启用与禁用通过前缀为 `spring.ai.model.embedding` 的顶层属性进行配置。
>
> 启用：`spring.ai.model.embedding=transformers`（默认即启用）
>
> 禁用：`spring.ai.model.embedding=none`（或任何不匹配 `transformers` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.embedding.transformer.enabled（已移除，不再有效） | 启用 Transformer 嵌入模型。 | true |
| spring.ai.model.embedding | 启用 Transformer 嵌入模型。 | transformers |
| spring.ai.embedding.transformer.tokenizer.uri  | 由 ONNX 引擎创建的预训练 HuggingFaceTokenizer 的 URI（例如 `tokenizer.json`）。   | onnx/all-MiniLM-L6-v2/tokenizer.json |
| spring.ai.embedding.transformer.tokenizer.options  | HuggingFaceTokenizer 选项，例如 `addSpecialTokens`、`modelMaxLength`、`truncation`、`padding`、`maxLength`、`stride`、`padToMultipleOf`。留空则回退到默认值。 | empty |
| spring.ai.embedding.transformer.cache.enabled  | 启用远程资源缓存。  | true |
| spring.ai.embedding.transformer.cache.directory  | 用于缓存远程资源（例如 ONNX 模型）的目录路径   | ${java.io.tmpdir}/spring-ai-onnx-model |
| spring.ai.embedding.transformer.onnx.model-uri  | 已有的预训练 ONNX 模型。  | onnx/all-MiniLM-L6-v2/model.onnx |
| spring.ai.embedding.transformer.onnx.model-output-name | ONNX 模型的输出节点名称，将用于嵌入计算。  | last_hidden_state |
| spring.ai.embedding.transformer.onnx.gpu-device-id  | 要在其上执行的 GPU 设备 ID。仅当 >= 0 时适用，否则被忽略。（需要额外引入 `onnxruntime_gpu` 依赖） |  -1 |
| spring.ai.embedding.transformer.metadata-mode  | 指定文档内容与元数据中哪些部分会被用于计算嵌入。  |  NONE |

### 错误与特殊情况 (Errors and special cases)

> **注意**：
>
> 如果你看到类似 `Caused by: ai.onnxruntime.OrtException: Supplied array is ragged,..` 的错误，需要在 `application.properties` 中同时启用 tokenizer 的 padding，如下所示：
>
> ```properties
> spring.ai.embedding.transformer.tokenizer.options.padding=true
> ```

> **注意**：
>
> 如果你得到类似 `The generative output names don't contain expected: last_hidden_state. Consider one of the available model outputs: token_embeddings, ....` 的错误，需要按你的模型把输出名称设置为正确的值。可以参考错误消息中列出的名称。例如：
>
> ```properties
> spring.ai.embedding.transformer.onnx.model-output-name=token_embeddings
> ```

> **注意**：
>
> 如果你得到类似 `ai.onnxruntime.OrtException: Error code - ORT_FAIL - message: Deserialize tensor onnx::MatMul_10319 failed.GetFileLength for ./model.onnx_data failed:Invalid fd was supplied: -1` 的错误，说明你的模型大于 2GB，被序列化成了两个文件：`model.onnx` 和 `model.onnx_data`。
>
> `model.onnx_data` 被称为[外部数据（External Data）](https://onnx.ai/onnx/repo-docs/ExternalData.html#external-data)，它应当与 `model.onnx` 位于同一目录下。
>
> 目前唯一的变通办法是把较大的 `model.onnx_data` 复制到你运行 Boot 应用所在的文件夹。

> **注意**：
>
> 如果你得到类似 `ai.onnxruntime.OrtException: Error code - ORT_EP_FAIL - message: Failed to find CUDA shared provider` 的错误，说明你使用了 GPU 参数 `spring.ai.embedding.transformer.onnx.gpu-device-id`，但缺少 `onnxruntime_gpu` 依赖。
>
> ```xml
> <dependency>
>     <groupId>com.microsoft.onnxruntime</groupId>
>     <artifactId>onnxruntime_gpu</artifactId>
> </dependency>
> ```
>
> 请根据 CUDA 版本选择合适的 `onnxruntime_gpu` 版本（参考 [ONNX Java Runtime](https://onnxruntime.ai/docs/get-started/with-java.html)）。

## 手动配置 (Manual Configuration)

如果你不使用 Spring Boot，可以手动配置 ONNX Transformers 嵌入模型。为此，请在项目的 Maven `pom.xml` 文件中添加 `spring-ai-transformers` 依赖：

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-transformers</artifactId>
</dependency>
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

然后创建一个新的 `TransformersEmbeddingModel` 实例，并使用 `setTokenizerResource(tokenizerJsonUri)` 和 `setModelResource(modelOnnxUri)` 方法设置已导出的 `tokenizer.json` 与 `model.onnx` 文件的 URI。（支持 `classpath:`、`file:` 或 `https:` URI 方案）。

如果没有显式设置模型，`TransformersEmbeddingModel` 默认使用 [sentence-transformers/all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)：

| 指标 | 取值 |
| --- | --- |
| Dimensions  | 384 |
| Avg. performance | 58.80 |
| Speed    | 14200 sentences/sec |
| Size    | 80MB |

下面的代码片段演示如何手动使用 `TransformersEmbeddingModel`：

```java
TransformersEmbeddingModel embeddingModel = new TransformersEmbeddingModel();

// (optional) defaults to classpath:/onnx/all-MiniLM-L6-v2/tokenizer.json
embeddingModel.setTokenizerResource("classpath:/onnx/all-MiniLM-L6-v2/tokenizer.json");

// (optional) defaults to classpath:/onnx/all-MiniLM-L6-v2/model.onnx
embeddingModel.setModelResource("classpath:/onnx/all-MiniLM-L6-v2/model.onnx");

// (optional) defaults to ${java.io.tmpdir}/spring-ai-onnx-model
// Only the http/https resources are cached by default.
embeddingModel.setResourceCacheDirectory("/tmp/onnx-zoo");

// (optional) Set the tokenizer padding if you see an errors like:
// "ai.onnxruntime.OrtException: Supplied array is ragged, ..."
embeddingModel.setTokenizerOptions(Map.of("padding", "true"));

embeddingModel.afterPropertiesSet();

List<List<Double>> embeddings = this.embeddingModel.embed(List.of("Hello world", "World is big"));

```

> **注意**：如果你手动创建 `TransformersEmbeddingModel` 实例，必须在设置属性之后、使用客户端之前调用 `afterPropertiesSet()` 方法。

第一次调用 `embed()` 时会下载较大的 ONNX 模型并缓存到本地文件系统。因此第一次调用可能比平时耗时更长。使用 `#setResourceCacheDirectory(<path>)` 方法可以设置存放 ONNX 模型的本地文件夹。默认缓存文件夹是 `${java.io.tmpdir}/spring-ai-onnx-model`。

把 `TransformersEmbeddingModel` 创建为 `Bean` 更方便（也更推荐）。这样你就不必手动调用 `afterPropertiesSet()`。

```java
@Bean
public EmbeddingModel embeddingModel() {
   return new TransformersEmbeddingModel();
}
```

## 相关笔记

- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
- [[Java/Spring AI/Reference/Models/embeddings/044 Qxotic jinfer|Qxotic jinfer 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/042 OpenAI|OpenAI 嵌入]]
