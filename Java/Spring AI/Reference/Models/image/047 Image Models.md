---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/imageclient.html
status: 已完成
---

# 图像模型 (Image Models)

> 原文：https://docs.spring.io/spring-ai/reference/api/imageclient.html（Spring AI 2.0.2 Reference）

`Spring Image Model API` 被设计为一个简单且可移植的接口，用于与专门从事图像生成的各种 [AI Models](https://docs.spring.io/spring-ai/reference/api/concepts.html#_models) 进行交互，让开发者只需最少的代码改动就能在不同图像相关模型之间切换。
这一设计与 Spring 的模块化和可互换性理念一致，确保开发者可以快速让应用适配与图像处理相关的不同 AI 能力。

此外，借助 `ImagePrompt`（输入封装）和 `ImageResponse`（输出处理）等配套类的支持，Image Model API 统一了与专用于图像生成的 AI 模型之间的通信。
它管理了请求准备和响应解析的复杂性，为图像生成功能提供了直接且简化的 API 交互。

Spring Image Model API 构建在 Spring AI 的 `Generic Model API` 之上，提供了图像特定的抽象与实现。

## API 概览 (API Overview)

本节提供 Spring Image Model API 接口及相关类的指南。

## 图像模型 (Image Model)

这里是 [ImageModel](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/image/ImageModel.java) 接口的定义：

```java
@FunctionalInterface
public interface ImageModel extends Model<ImagePrompt, ImageResponse> {

	ImageResponse call(ImagePrompt request);

}
```

### 图像提示词 (ImagePrompt)

[ImagePrompt](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/image/ImagePrompt.java) 是一个 `ModelRequest`，它封装了一组 [ImageMessage](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/image/ImageMessage.java) 对象以及可选的模型请求选项。
下面的清单展示了 `ImagePrompt` 类的截断版本，省略了构造函数和其他工具方法：

```java
public class ImagePrompt implements ModelRequest<List<ImageMessage>> {

    private final List<ImageMessage> messages;

	private ImageOptions imageModelOptions;

    @Override
	public List<ImageMessage> getInstructions() {...}

	@Override
	public ImageOptions getOptions() {...}

    // constructors and utility methods omitted
}
```

#### 图像消息 (ImageMessage)

`ImageMessage` 类封装了要使用的文本，以及该文本在影响生成图像时应具有的权重。对于支持权重的模型，权重可以为正或负。

```java
public class ImageMessage {

	private String text;

	private Float weight;

    public String getText() {...}

	public Float getWeight() {...}

   // constructors and utility methods omitted
}
```

#### 图像选项 (ImageOptions)

表示可以传递给图像生成模型的选项。`ImageOptions` 接口继承自 `ModelOptions` 接口，用于定义少量可移植的、可传递给 AI 模型的选项。

`ImageOptions` 接口定义如下：

```java
public interface ImageOptions extends ModelOptions {

	Integer getN();

	String getModel();

	Integer getWidth();

	Integer getHeight();

	String getResponseFormat(); // openai - url or base64 : stability ai byte[] or base64

}
```

此外，每个特定模型的 `ImageModel` 实现都可以拥有自己的、可传递给 AI 模型的选项。例如，OpenAI Image Generation 模型拥有自己的选项，如 `quality`、`style` 等。

这是一个强大的特性，它允许开发者在启动应用时使用特定模型的选项，然后在运行时通过 `ImagePrompt` 覆盖它们。

### 图像响应 (ImageResponse)

`ImageResponse` 类的结构如下：

```java
public class ImageResponse implements ModelResponse<ImageGeneration> {

	private final ImageResponseMetadata imageResponseMetadata;

	private final List<ImageGeneration> imageGenerations;

	@Override
	public ImageGeneration getResult() {
		// get the first result
	}

	@Override
	public List<ImageGeneration> getResults() {...}

	@Override
	public ImageResponseMetadata getMetadata() {...}

    // other methods omitted

}
```

[ImageResponse](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/image/ImageResponse.java) 类持有 AI 模型的输出，其中每个 `ImageGeneration` 实例包含单次提示词所产生的、可能是多个输出中的一个。

`ImageResponse` 类还携带一个 `ImageResponseMetadata` 对象，用于保存关于 AI 模型响应的元数据。

### 图像生成结果 (ImageGeneration)

最后，[ImageGeneration](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/image/ImageGeneration.java) 类从 `ModelResult` 扩展而来，用于表示输出响应以及关于该结果的相关元数据：

```java
public class ImageGeneration implements ModelResult<Image> {

	private ImageGenerationMetadata imageGenerationMetadata;

	private Image image;

    @Override
	public Image getOutput() {...}

	@Override
	public ImageGenerationMetadata getMetadata() {...}

    // other methods omitted

}
```

## 可用的实现 (Available Implementations)

以下模型提供商提供了 `ImageModel` 实现：

- [[Java/Spring AI/Reference/Models/image/049 OpenAI|OpenAI Image Generation]]
- [[Java/Spring AI/Reference/Models/image/050 Stability|StabilityAI Image Generation]]
- [[Java/Spring AI/Reference/Models/image/051 Google GenAI|Google GenAI Image Generation]]

## 相关笔记

- [[Java/Spring AI/Reference/Models/image/049 OpenAI|OpenAI 图像模型]]
- [[Java/Spring AI/Reference/Models/image/050 Stability|Stability 图像模型]]
- [[Java/Spring AI/Reference/Models/image/051 Google GenAI|Google GenAI 图像模型]]
- [[Java/Spring AI/Reference/Models/014 Models|模型总览]]
