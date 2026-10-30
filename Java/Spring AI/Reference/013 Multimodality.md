---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/multimodality.html
status: 已完成
---

# 多模态 API (Multimodality API)

> 原文：https://docs.spring.io/spring-ai/reference/api/multimodality.html（Spring AI 2.0.2 Reference）

> “所有自然联系的事物，都应当结合在一起进行教学”——John Amos Comenius（约翰·阿摩司·康米纽斯），《世界图解》(Orbis Sensualium Pictus)，1658 年

人类通过多种数据输入模式，同时处理知识。我们学习的方式、我们的经历，都是多模态的。我们并非只有视觉、只有音频和只有文本。

与这些原则相反，机器学习 (Machine Learning) 常常专注于针对单一模态进行处理的专门化模型。例如，我们为语音合成 (text-to-speech) 或语音转写 (speech-to-text) 等任务开发了音频模型，为物体检测和分类等任务开发了计算机视觉模型。

然而，新一波多模态大语言模型 (multimodal large language models) 正在兴起。例如，OpenAI 的 GPT、Google 的 Gemini、Anthropic 的 Claude，以及开源的 Llama、LLaVA 和 BakLLaVA，都能接受文本、图像、音频和视频等多种输入，并通过整合这些输入来生成文本响应。

|     |     |
| --- | --- |
|     | 多模态大语言模型 (LLM) 功能使模型能够与其他模态（如图像、音频或视频）协同处理并生成文本。 |

## Spring AI 多模态

多模态 (Multimodality) 指的是模型同时理解和处理来自各种来源信息的能力，包括文本、图像、音频和其他数据格式。

Spring AI 的 Message API 提供了支持多模态 LLM 所需的全部抽象。

![Spring AI Message API](https://docs.spring.io/spring-ai/reference/_images/spring-ai-message-api.jpg)

`UserMessage` 的 `content` 字段主要用于文本输入，而可选的 `media` 字段允许添加一个或多个不同模态（如图像、音频和视频）的额外内容。`MimeType` 指定模态类型。根据所使用的 LLM 不同，`Media` 的 `data` 字段可以是作为 `Resource` 对象的原始媒体内容，也可以是内容本身的 `URI`。

|     |     |
| --- | --- |
|     | `media` 字段目前仅适用于用户输入消息（例如 `UserMessage`）。它对系统消息没有意义。包含 LLM 响应的 `AssistantMessage` 只提供文本内容。要生成非文本的媒体输出，应使用其中一个专门的单模态模型。\* |

例如，我们可以把下面这张图片（`multimodal.test.png`）作为输入，让 LLM 描述它看到的内容。

![Multimodal Test Image](https://docs.spring.io/spring-ai/reference/_images/multimodal.test.png)

对于大多数多模态 LLM，Spring AI 代码大致如下：

```java
var imageResource = new ClassPathResource("/multimodal.test.png");

var userMessage = UserMessage.builder()
    .text("Explain what do you see in this picture?") // content
    .media(new Media(MimeTypeUtils.IMAGE_PNG, this.imageResource)) // media
    .build();

ChatResponse response = chatModel.call(new Prompt(this.userMessage));
```

或者使用流式 (fluent) [[Java/Spring AI/Reference/004 Chat Client API|ChatClient]] API：

```java
String response = ChatClient.create(chatModel).prompt()
		.user(u -> u.text("Explain what do you see on this picture?")
				    .media(MimeTypeUtils.IMAGE_PNG, new ClassPathResource("/multimodal.test.png")))
		.call()
		.content();
```

并产生如下响应：

> 这是一张设计简洁的水果碗图片。碗由金属制成，弯曲的金属丝边缘形成了开放的结构，使得从各个角度都能看到水果。碗里有两根黄色的香蕉，放在看起来像红苹果的东西上面。香蕉有些过熟，果皮上的棕色斑点表明了这一点。碗的顶部有一个金属环，很可能是用作提拿的手柄。碗放在一个平坦的表面上，背景是中性颜色，可以清楚地看到碗里的水果。

Spring AI 为以下聊天模型提供多模态支持：

- [[Java/Spring AI/Reference/Models/chat/018 Anthropic|Anthropic Claude#_multi_modal_support]]
- [[Java/Spring AI/Reference/Models/chat/017 Amazon Bedrock Converse|AWS Bedrock Converse#_multimodal]]
- [[Java/Spring AI/Reference/Models/chat/024 Mistral AI|Mistral AI（例如 Mistral Pixtral 模型）#_multimodal]]
- [[Java/Spring AI/Reference/Models/chat/027 Ollama|Ollama（例如 LLaVA、BakLLaVA、Llama 模型）#_multimodal]]
- [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI（例如 GPT 模型）#_multimodal]]
- [[Java/Spring AI/Reference/Models/chat/022 Google GenAI|Google Gemini#_multimodal]]
- [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|Qxotic jinfer（例如 Gemma 4、LFM2.5-VL、Qwen 3.5 模型）#_multimodal]]

## 相关笔记

- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Reference/Models/014 Models]]
- [[Java/Spring AI/Reference/Models/chat/030 OpenAI]]
- [[Java/Spring AI/Reference/Structured Output/012 Output Converters]]
