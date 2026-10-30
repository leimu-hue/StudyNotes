---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/concepts.html
status: 已完成
---

# AI 概念 (AI Concepts)

> 原文：https://docs.spring.io/spring-ai/reference/concepts.html（Spring AI 2.0.2 Reference）

本节介绍 Spring AI 使用的核心概念。建议仔细阅读，以理解 Spring AI 的实现理念。

## 模型 (Models)

AI 模型是旨在处理和生成信息的算法，通常模拟人类的认知功能。通过学习大数据集中的模式和洞察，这些模型可以进行预测、生成文本和图像或其他输出，从而增强各行业中的应用能力。

AI 模型有很多不同的类型，各自适用于特定的用例。尽管 ChatGPT 及其生成式 AI 能力通过文本输入和输出吸引了用户，但许多模型和公司提供了多样化的输入和输出。在 ChatGPT 之前，很多人就已经对 Midjourney 和 Stable Diffusion 等文生图模型感到着迷。

下表根据输入和输出类型对若干模型进行了分类：

![Model types](https://docs.spring.io/spring-ai/reference/_images/spring-ai-concepts-model-types.jpg)

Spring AI 目前支持以语言、图像和音频作为输入输出的模型。上表中最后一行——以文本作为输入并输出数字——通常被称为文本嵌入 (embedding)，它表示 AI 模型内部使用的数据结构。Spring AI 支持嵌入 (embedding)，以启用更高级的用例。

像 GPT 这样的模型与众不同之处在于其预训练 (pre-trained) 特性，正如 GPT 中的字母 "P" 所表示的——Generative Pre-trained Transformer（生成式预训练 Transformer）。这一预训练特性使 AI 成为一种通用的开发工具，无需具备广泛的机器学习或模型训练背景。

## 提示词 (Prompts)

Prompt（提示词）是引导 AI 模型产生特定输出的语言输入的基础。对于熟悉 ChatGPT 的人来说，prompt 似乎只是输入到对话框中并发送到 API 的文本。然而，它的内涵远不止于此。在许多 AI 模型中，prompt 的文本不仅仅是一个简单的字符串。

ChatGPT 的 API 在 prompt 中包含多个文本输入，每个文本输入都被分配一个角色 (role)。例如，system 角色告诉模型如何行为，并为交互设置上下文；user 角色则是通常来自用户的输入。

创建有效的 prompt 既是一门艺术，也是一门科学。ChatGPT 是为人类对话而设计的，这与使用 SQL 之类的东西"提问"大不相同。你必须像与另一个人交谈一样与 AI 模型交流。

正是这种交互方式如此重要，"Prompt Engineering"（提示词工程）才作为一个独立的学科而出现。目前有一批不断涌现的技术来提高 prompt 的有效性。在精心打造 prompt 上投入时间，可以显著改善最终输出。

分享 prompt 已成为一种社区实践，围绕这一主题也有活跃的学术研究。以创建有效 prompt 可能有多反直觉为例（例如与 SQL 相比），[一篇近期研究论文](https://arxiv.org/abs/2205.11916)发现，最有效的 prompt 之一以短语 "Take a deep breath and work on this step by step."（深吸一口气，一步一步地做）开头。这能让你体会到语言为何如此重要。我们尚不完全了解如何最有效地利用这一技术的先前版本（如 ChatGPT 3.5），更不用说正在开发的更新版本了。

### 提示词模板 (Prompt Templates)

创建有效的 prompt 涉及建立请求的上下文，并用与用户输入相关的特定值替换请求中的部分。

这一过程使用传统的基于文本的模板引擎来创建和管理 prompt。Spring AI 为此采用了开源库 [StringTemplate](https://www.stringtemplate.org/)。

例如，考虑一个简单的 prompt 模板：

```none
Tell me a {adjective} joke about {content}.
```

在 Spring AI 中，prompt 模板可以类比为 Spring MVC 架构中的 "View"。提供一个模型对象（通常是 `java.util.Map`）来填充模板中的占位符。"渲染"后的字符串就成为提供给 AI 模型的 prompt 内容。

发送给模型的 prompt 的具体数据格式存在很大差异。prompt 最初从简单的字符串开始，后来演变为包含多条消息，其中每条消息中的每个字符串代表模型的一个不同角色。

## 嵌入 (Embeddings)

Embedding（嵌入）是文本、图像或视频的数字表示，能够捕获输入之间的关系。

Embedding 通过把文本、图像和视频转换为浮点数数组（称为向量 (vector)）来工作。这些向量被设计用来捕获文本、图像和视频的含义。embedding 数组的长度被称为向量的维度 (dimensionality)。

通过计算两段文本的向量表示之间的数值距离，应用程序可以判断用于生成 embedding 向量的对象之间的相似度。

![Embeddings](https://docs.spring.io/spring-ai/reference/_images/spring-ai-embeddings.jpg)

作为探索 AI 的 Java 开发者，你没有必要理解这些向量表示背后的复杂数学理论或具体实现。只需对其在 AI 系统中的作用和功能有基本的了解就足够了，特别是当你把 AI 功能集成到应用程序中时。

Embedding 在检索增强生成 (Retrieval Augmented Generation, RAG) 模式等实际应用中的相关性尤其突出。它使数据能够被表示为语义空间 (semantic space) 中的点——类似于欧几里得几何中的二维空间，但维度更高。这意味着，就像欧氏几何平面上的点可以根据坐标远近一样，在语义空间中，点的接近程度反映了语义的相似程度。关于相似主题的句子在这个多维空间中会被放置在更近的位置，就像图中彼此靠近的点一样。这种接近性有助于文本分类、语义搜索甚至产品推荐等任务，因为它能让 AI 根据概念在这个扩展语义版图中的"位置"来辨别和归类相关概念。

你可以把这个语义空间想象成一个向量。

## 令牌 (Tokens)

Token（令牌）是 AI 模型工作方式的基本构建块。在输入时，模型把单词转换为 token；在输出时，再把 token 转换回单词。

在英语中，一个 token 大约对应 75% 的单词。作为参考，莎士比亚全集约 900,000 个单词，对应大约 120 万个 token。

![Tokens](https://docs.spring.io/spring-ai/reference/_images/spring-ai-concepts-tokens.png)

也许更重要的是：Token = 金钱。在托管 AI 模型的语境中，你的费用由使用的 token 数量决定。输入和输出都计入总 token 数。

此外，模型受 token 上限的限制，该上限限制了单次 API 调用中处理的文本量。这个阈值通常被称为"上下文窗口" (context window)。模型不会处理超出此限制的文本。

例如，ChatGPT3 的上限为 4K token，而 GPT4 提供多种选择，如 8K、16K 和 32K。Anthropic 的 Claude AI 模型具有 100K token 上限，Meta 的最新研究则产出了 1M token 上限的模型。

为了用 GPT4 总结莎士比亚全集，你需要设计软件工程策略，把数据切分并在模型的上下文窗口限制内呈现数据。Spring AI 项目可以帮助你完成这项任务。

## 结构化输出 (Structured Output)

AI 模型的输出传统上以 `java.lang.String` 形式到达，即使你要求回复以 JSON 返回也是如此。它可能是正确的 JSON，但并不是 JSON 数据结构，只是一个字符串。此外，在 prompt 中要求"返回 JSON"也不是 100% 精确的。

这一复杂性催生了一个专门的领域：创建能够产生预期输出的 prompt，然后把得到的简单字符串转换为可用于应用集成的数据结构。

![Structured Output Converter Architecture](https://docs.spring.io/spring-ai/reference/_images/structured-output-architecture.jpg)

[[Java/Spring AI/Reference/Structured Output/009 Structured Output|结构化输出转换]] 采用精心打造的 prompt，通常需要与模型多次交互才能达到期望的格式。

## 把你的数据与 API 带给 AI 模型 (Bringing Your Data & APIs to the AI Model)

如何让 AI 模型具备它未经训练的信息？

请注意，GPT 3.5/4.0 的数据集只延伸到 2021 年 9 月。因此，对于需要该日期之后知识的问题，模型会回答它不知道答案。一个有趣的冷知识是，这个数据集大约 650GB。

存在三种定制 AI 模型以纳入你数据的技术：

- **微调 (Fine Tuning)**：这一传统机器学习技术涉及定制模型并改变其内部权重。然而，这对机器学习专家来说是一个具有挑战性的过程，对于 GPT 这样的大型模型来说资源消耗极其巨大。此外，一些模型可能不提供此选项。
- **提示词填充 (Prompt Stuffing)**：一种更实用的替代方案是把你的数据嵌入提供给模型的 prompt 中。考虑到模型的 token 上限，需要技术把相关数据呈现在模型的上下文窗口内。这种方法被俗称为"塞满 prompt" (stuffing the prompt)。Spring AI 库帮助你实现基于"塞满 prompt"技术（又称[检索增强生成 (RAG)](#concept-rag)）的解决方案。

![Prompt stuffing](https://docs.spring.io/spring-ai/reference/_images/spring-ai-prompt-stuffing.jpg)

- **[[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|Tool Calling]]**：这一技术允许注册工具（用户自定义的服务），把大语言模型与外部系统的 API 连接起来。Spring AI 大大简化了支持工具调用所需编写的代码。

### 检索增强生成 (Retrieval Augmented Generation)

一种称为检索增强生成 (Retrieval Augmented Generation, RAG) 的技术应运而生，用于解决把相关数据纳入 prompt 以获取 AI 模型准确回答的挑战。

该方法采用批处理风格的编程模型：任务从你的文档中读取非结构化数据，对其进行转换，然后写入向量数据库 (vector database)。从高层次来看，这是一个 ETL（Extract, Transform and Load，抽取、转换和加载）管道。向量数据库用于 RAG 技术的检索部分。

作为把非结构化数据加载到向量数据库的一部分，最重要的转换之一是把原始文档切分成更小的片段。把原始文档切分成更小片段的过程有两个重要步骤：

1. 在保持内容语义边界的同时把文档切分成各部分。例如，对于包含段落和表格的文档，应避免在段落或表格中间切分；对于代码，应避免在方法实现中间切分。
2. 把文档的各部分进一步切分成大小仅为 AI 模型 token 上限一个小比例的片段。

RAG 的下一个阶段是处理用户输入。当用户的问题需要由 AI 模型回答时，该问题和所有"相似"的文档片段会被放入发送给 AI 模型的 prompt 中。这就是使用向量数据库的原因——它非常擅长查找相似内容。

![Spring AI RAG](https://docs.spring.io/spring-ai/reference/_images/spring-ai-rag.jpg)

- [[Java/Spring AI/Reference/082 ETL Pipeline|ETL Pipeline]] 提供了关于编排从数据源抽取数据并存储到结构化向量存储的流程的更多信息，确保在把数据传递给 AI 模型时其处于最适合检索的格式。
- [[Java/Spring AI/Reference/004 Chat Client API|ChatClient - RAG]] 一节解释了如何使用 `QuestionAnswerAdvisor` 在你的应用程序中启用 RAG 能力。

### 工具调用 (Tool Calling)

大语言模型 (Large Language Models, LLM) 在训练完成后即被"冻结"，导致知识过时，并且无法访问或修改外部数据。

[[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|Tool Calling]] 机制弥补了这些缺陷。它允许把你自己的服务注册为工具，把大语言模型与外部系统的 API 连接起来。这些系统可以为 LLM 提供实时数据，并代表其执行数据处理操作。

Spring AI 大大简化了支持工具调用所需编写的代码。它会替你处理工具调用的对话过程。你可以把工具作为带 `@Tool` 注解的方法提供，并通过 prompt 选项提供给模型使其可用。此外，你可以在单个 prompt 中定义并引用多个工具。

![The main sequence of actions for tool calling](https://docs.spring.io/spring-ai/reference/_images/tools/tool-calling-01.jpg)

1. 当我们想让工具对模型可用时，会把其定义包含在聊天请求中。每个工具定义由名称、描述和输入参数的 schema 组成。
2. 当模型决定调用工具时，它会发送一个包含工具名称和按照所定义 schema 建模的输入参数的响应。
3. 应用程序负责使用工具名称识别该工具，并以提供的输入参数执行它。
4. 工具调用的结果由应用程序处理。
5. 应用程序把工具调用结果发送回给模型。
6. 模型使用工具调用结果作为额外上下文生成最终响应。

关于如何结合不同 AI 模型使用此功能，请参见 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|Tool Calling]] 文档了解更多。

## 评估 AI 响应 (Evaluating AI responses)

有效地评估 AI 系统针对用户请求的输出，对于确保最终应用的准确性和实用性非常重要。一些新兴技术使得可以利用预训练模型本身来完成这一目的。

这一评估过程包括分析生成的响应是否与用户意图和查询上下文相符。相关性、连贯性和事实正确性等指标用于衡量 AI 生成响应的质量。

一种方法是把用户的请求和 AI 模型的响应都呈现给模型，询问该响应是否与所提供的数据相符。

此外，利用向量数据库中存储的信息作为补充数据可以增强评估过程，有助于判断响应的关联性。

Spring AI 项目提供了 `Evaluator` API，目前提供基本的策略来评估模型响应。有关更多信息，请参见 [[Java/Spring AI/Reference/083 Model Evaluation|Evaluation Testing]] 文档。
