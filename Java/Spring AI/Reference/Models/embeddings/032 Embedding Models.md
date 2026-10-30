---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings.html
status: 已完成
---

# 向量嵌入模型 (Embedding Models)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings.html（Spring AI 2.0.2 Reference）

向量嵌入（Embeddings）是文本、图像或视频的数值表示，它捕捉了各个输入之间的关系。

向量嵌入的工作原理是把文本、图像和视频转换成由浮点数组成的数组，也就是向量（vectors）。这些向量旨在捕捉文本、图像与视频的含义。嵌入数组的长度称为向量的维度（dimensionality）。

通过计算两段文本的向量表示之间的数值距离，应用就能判断用于生成嵌入向量的两个对象之间的相似度。

`EmbeddingModel` 接口旨在与 AI 和机器学习中的向量嵌入模型进行直接集成。它的主要功能是把文本转换成数值向量，也就是通常所说的向量嵌入。这些向量嵌入对于语义分析、文本分类等各种任务至关重要。

`EmbeddingModel` 接口的设计围绕两个主要目标：

* **可移植性（Portability）**：该接口确保可以轻松适配各种向量嵌入模型。它让开发者能够以最小的代码改动在不同嵌入技术或模型之间切换。这一设计契合 Spring 模块化与可互换性的理念。

* **简单性（Simplicity）**：`EmbeddingModel` 简化了把文本转换为向量嵌入的过程。通过提供 `embed(String text)` 和 `embed(Document document)` 这类直接的方法，它消除了处理原始文本数据和嵌入算法的复杂性。这一设计选择让开发者（尤其是刚接触 AI 的开发者）更容易在应用中使用向量嵌入，而无需深入底层机制。

## API 概览 (API Overview)

向量嵌入模型 API 构建在通用的 [Spring AI Model API](https://github.com/spring-projects/spring-ai/tree/main/spring-ai-model/src/main/java/org/springframework/ai/model) 之上，后者是 Spring AI 库的一部分。因此，`EmbeddingModel` 接口扩展了 `Model` 接口，该接口提供了一组用于与 AI 模型交互的标准方法。`EmbeddingRequest` 和 `EmbeddingResponse` 类分别从 `ModelRequest` 和 `ModelResponse` 扩展而来，用于封装向量嵌入模型的输入与输出。

反过来，向量嵌入 API 会被更高层的组件用来为特定的嵌入模型（例如 OpenAI、Titan、Ollie 等）实现向量嵌入模型。

下图展示了向量嵌入 API 及其与 Spring AI Model API、向量嵌入模型之间的关系：

![Embeddings API](https://docs.spring.io/spring-ai/reference/_images/embeddings-api.jpg)

### EmbeddingModel

本节介绍 `EmbeddingModel` 接口及相关类。

```java
public interface EmbeddingModel extends Model<EmbeddingRequest, EmbeddingResponse> {

	@Override
	EmbeddingResponse call(EmbeddingRequest request);


	/**
	 * Embeds the given document's content into a vector.
	 * @param document the document to embed.
	 * @return the embedded vector.
	 */
	float[] embed(Document document);

	/**
	 * Extracts the text content from a Document to be used for embedding.
	 * By default, returns Document.getText(). Implementations that support
	 * MetadataMode should override this to return
	 * Document.getFormattedContent(MetadataMode) so that metadata is
	 * included in the text sent to the embedding API.
	 */
	default String getEmbeddingContent(Document document) {
		return document.getText();
	}

	/**
	 * Embeds the given text into a vector.
	 * @param text the text to embed.
	 * @return the embedded vector.
	 */
	default float[] embed(String text) {
		Assert.notNull(text, "Text must not be null");
		return this.embed(List.of(text)).iterator().next();
	}

	/**
	 * Embeds a batch of texts into vectors.
	 * @param texts list of texts to embed.
	 * @return list of list of embedded vectors.
	 */
	default List<float[]> embed(List<String> texts) {
		Assert.notNull(texts, "Texts must not be null");
		return this.call(new EmbeddingRequest(texts, EmbeddingOptions.EMPTY))
			.getResults()
			.stream()
			.map(Embedding::getOutput)
			.toList();
	}

	/**
	 * Embeds a batch of texts into vectors and returns the {@link EmbeddingResponse}.
	 * @param texts list of texts to embed.
	 * @return the embedding response.
	 */
	default EmbeddingResponse embedForResponse(List<String> texts) {
		Assert.notNull(texts, "Texts must not be null");
		return this.call(new EmbeddingRequest(texts, EmbeddingOptions.EMPTY));
	}

	/**
	 * @return the number of dimensions of the embedded vectors. It is generative
	 * specific.
	 */
	default int dimensions() {
		return embed("Test String").size();
	}

}
```

各个 `embed` 方法提供了多种把文本转换为向量嵌入的选项，可处理单个字符串、结构化的 `Document` 对象或一批文本。

为了对文本进行向量嵌入，接口提供了多个快捷方法，包括 `embed(String text)` 方法，它接收单个字符串并返回对应的嵌入向量。所有快捷方法都围绕 `call` 方法实现，`call` 是调用嵌入模型的主要方法。

`getEmbeddingContent(Document)` 方法控制着在向量嵌入之前如何从 `Document` 中提取文本。默认情况下它返回 `Document.getText()`，但支持 `MetadataMode` 的嵌入模型实现（例如 OpenAI 或 Mistral AI）会覆盖该方法，改为返回 `Document.getFormattedContent(MetadataMode)`，从而确保在已配置的情况下，文档元数据会包含在发送给嵌入 API 的文本中。向量存储（Vector Store）所依赖的批量嵌入流程会使用该方法。

通常，向量嵌入会返回一组浮点数列表，以数值向量格式表示嵌入。

`embedForResponse` 方法提供更完整的输出，可能包含关于嵌入的额外信息。

`dimensions` 方法是一个便利工具，帮助开发者快速确定嵌入向量的尺寸，这对于理解嵌入空间以及后续处理步骤都很重要。

#### EmbeddingRequest

`EmbeddingRequest` 是一个 `ModelRequest`，接收一组文本对象以及可选的嵌入请求选项。下面列出 `EmbeddingRequest` 类的截断版本，省略了构造函数和其他工具方法：

```java
public class EmbeddingRequest implements ModelRequest<List<String>> {
	private final List<String> inputs;
	private final EmbeddingOptions options;
	// other methods omitted
}
```

#### EmbeddingResponse

`EmbeddingResponse` 类的结构如下：

```java
public class EmbeddingResponse implements ModelResponse<Embedding> {

	private List<Embedding> embeddings;
	private EmbeddingResponseMetadata metadata = new EmbeddingResponseMetadata();
	// other methods omitted
}
```

`EmbeddingResponse` 类保存 AI 模型的输出，其中每个 `Embedding` 实例都包含针对单个文本输入的结果向量数据。

`EmbeddingResponse` 类还携带一个 `EmbeddingResponseMetadata`，即关于 AI 模型响应的元数据。

#### Embedding

`Embedding` 表示单个嵌入向量。

```java
public class Embedding implements ModelResult<float[]> {
	private float[] embedding;
	private Integer index;
	private EmbeddingResultMetadata metadata;
	// other methods omitted
}
```

## 可用实现 (Available Implementations)

在内部，各种 `EmbeddingModel` 实现使用不同的底层库和 API 来完成向量嵌入任务。以下是 `EmbeddingModel` 实现中部分可用的实现：

* [[Java/Spring AI/Reference/Models/embeddings/042 OpenAI|Spring AI OpenAI Embeddings]]
* [[Java/Spring AI/Reference/Models/embeddings/040 Ollama|Spring AI Ollama Embeddings]]
* [[Java/Spring AI/Reference/Models/embeddings/041 ONNX Transformers|Spring AI Transformers (ONNX) Embeddings]]
* [[Java/Spring AI/Reference/Models/embeddings/044 Qxotic jinfer|Qxotic jinfer Embeddings]]（JVM 内本地推理）
* [[Java/Spring AI/Reference/Models/embeddings/043 PostgresML|Spring AI PostgresML Embeddings]]
* [[Java/Spring AI/Reference/Models/embeddings/034 Amazon Bedrock Cohere|Spring AI Bedrock Cohere Embeddings]]
* [[Java/Spring AI/Reference/Models/embeddings/035 Amazon Bedrock Titan|Spring AI Bedrock Titan Embeddings]]
* [[Java/Spring AI/Reference/Models/embeddings/045 VertexAI Text Embedding|Spring AI VertexAI Embeddings]]
* [[Java/Spring AI/Reference/Models/embeddings/038 Mistral AI|Spring AI Mistral AI Embeddings]]

## 相关笔记

- [[Java/Spring AI/Reference/Models/embeddings/042 OpenAI|OpenAI 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/040 Ollama|Ollama 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/033 Amazon Bedrock|Amazon Bedrock 嵌入总览]]
- [[Java/Spring AI/Reference/Models/014 Models|模型总览]]
- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)|检索增强生成（RAG）]]
