---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/index.html
status: 已完成
---

# 简介 (Introduction)

> 原文：https://docs.spring.io/spring-ai/reference/index.html（Spring AI 2.0.2 Reference）

![Spring AI Logo](https://docs.spring.io/spring-ai/reference/_images/spring_ai_logo_with_text.svg)

`Spring AI` 项目旨在简化集成人工智能功能的应用程序开发，避免不必要的复杂性。

该项目从 LangChain、LlamaIndex 等知名 Python 项目中汲取灵感，但 Spring AI 并非这些项目的直接移植。项目创立时秉持这样的信念：下一波生成式 AI（Generative AI）应用不会只属于 Python 开发者，而是会普及到众多编程语言之中。

| | Spring AI 解决了 AI 集成的根本挑战：`Connecting your enterprise Data and APIs with AI Models`（将企业的数据与 API 同 AI 模型连接起来）。 |
| --- | --- |

Spring AI 提供了作为开发 AI 应用基础的抽象。这些抽象拥有多种实现，能以极少的代码改动轻松替换组件。

Spring AI 提供以下功能：

- 跨 AI 提供商、面向 Chat、文本转图像（text-to-image）和 Embedding 模型的可移植（Portable）API 支持，同时提供同步与流式（Streaming）两种 API 选项，也可访问模型专属特性。
- 支持所有主流[[Java/Spring AI/Reference/Models/014 Models|AI 模型提供商]]，例如 Anthropic、OpenAI、Microsoft、Amazon、Google 和 Ollama。支持的模型类型包括：
  - [[Java/Spring AI/Reference/Models/015 Chat Models|对话补全 (Chat Completion)]]
  - [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入 (Embedding)]]
  - [[Java/Spring AI/Reference/Models/image/047 Image Models|文本转图像 (Text to Image)]]
  - [[Java/Spring AI/Reference/Models/audio/053 Transcription API|语音转写 (Audio Transcription)]]
  - [[Java/Spring AI/Reference/Models/audio/057 Text-to-Speech API|文本转语音 (Text to Speech)]]
  - [[Java/Spring AI/Reference/Models/moderation/061 Moderation Models|内容审核 (Moderation)]]
- [[Java/Spring AI/Reference/Structured Output/009 Structured Output|结构化输出 (Structured Outputs)]] — 将 AI 模型输出映射到 POJO。
- 支持所有主流[[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|向量数据库提供商]]，例如 Apache Cassandra、Azure Vector Search、Chroma、Elasticsearch、GemFire、MariaDB、Milvus、MongoDB Atlas、Neo4j、OpenSearch、Oracle、PostgreSQL/PGVector、Pinecone、Qdrant、Redis、Typesense 和 Weaviate。
- 跨 Vector Store 提供商的可移植 API，包括一种新颖的类 SQL 元数据过滤 API。
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具/函数调用 (Tools/Function Calling)]] — 允许模型请求执行客户端工具与函数，从而按需访问所需的实时信息并执行操作。
- [[Java/Spring AI/Reference/106 Observability|可观测性 (Observability)]] — 为 AI 相关操作提供洞察。
- 面向数据工程的文档摄取 [[Java/Spring AI/Reference/082 ETL Pipeline|ETL 框架]]。
- [[Java/Spring AI/Reference/083 Model Evaluation|AI 模型评估 (AI Model Evaluation)]] — 帮助评估生成内容、防范幻觉回复的工具。
- [[Java/Spring AI/Reference/MCP/069 MCP Overview|MCP (Model Context Protocol)]] — 无缝集成，用于构建消费 MCP 服务器、或将基于 Spring 的服务暴露给 AI 生态系统的 AI 应用。
- 面向 AI 模型与 Vector Store 的 Spring Boot 自动配置（Auto Configuration）与 Starter。
- [[Java/Spring AI/Reference/004 Chat Client API|ChatClient API]] — 与 AI 对话模型通信的 Fluent API，风格上与 WebClient、RestClient API 类似。
- [[Java/Spring AI/Reference/005 Advisors|Advisors API]] — 封装重复出现的生成式 AI 模式，转换发往语言模型（LLM, Language Models）以及从其返回的数据，并在不同模型与用例之间提供可移植性。
- 支持[[Java/Spring AI/Reference/004 Chat Client API|对话记忆 (Chat Conversation Memory)#_chat_memory]]与[[Java/Spring AI/Reference/004 Chat Client API|检索增强生成 (Retrieval Augmented Generation, RAG)#_retrieval_augmented_generation]]。

凭借这套功能集，你可以实现"基于文档的问答"或"与文档对话"等常见用例。

[[Java/Spring AI/002 AI Concepts|AI 概念 (AI Concepts)]] 章节从高层角度概述 AI 概念及其在 Spring AI 中的表示方式。

[[Java/Spring AI/003 Getting Started|快速入门 (Getting Started)]] 章节将演示如何创建你的第一个 AI 应用。后续章节将以代码为重点，深入讲解各组件与常见用例。

## 相关笔记

- [[Java/Spring AI/002 AI Concepts]]
- [[Java/Spring AI/003 Getting Started]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Reference/005 Advisors]]
