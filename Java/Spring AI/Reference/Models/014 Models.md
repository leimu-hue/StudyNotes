---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/index.html
status: 已完成
---

# 模型总览 (Models)

> 原文：https://docs.spring.io/spring-ai/reference/api/index.html（Spring AI 2.0.2 Reference）

## 简介 (Introduction)

Spring AI API 覆盖了广泛的功能。每一项主要特性都在其专属章节中详细说明。为便于概览，下面列出可用的关键功能：

### AI 模型 API (AI Model API)

跨 AI 提供商的便携式（portable）模型 API，涵盖 `Chat`、`Text to Image`（文本转图像）、`Audio Transcription`（音频转写）、`Text to Speech`（文本转语音）以及 `Embedding`（向量嵌入）模型。同时支持 `synchronous`（同步）与 `stream`（流式）两种 API 选项，也支持下沉到模型特定功能的访问方式。

![模型层级 (Model hierarchy)](https://docs.spring.io/spring-ai/reference/_images/model-hierarchy.jpg)

支持来自 OpenAI、Microsoft、Amazon、Google、Amazon Bedrock 等提供商的 AI 模型。

![Spring AI 对话补全客户端 (Spring AI chat completions clients)](https://docs.spring.io/spring-ai/reference/_images/spring-ai-chat-completions-clients.jpg)

### 向量存储 API (Vector Store API)

跨多个提供商的便携式向量存储 API，其中还包含一种同样便携的、类似 SQL 的元数据过滤 API（`SQL-like metadata filter API`）。支持众多向量数据库。

### 工具调用 API (Tool Calling API)

Spring AI 让 AI 模型可以轻松地把你的服务作为带有 `@Tool` 注解的方法或 POJO 形式的 `java.util.Function` 对象来调用。

![工具调用的主要动作序列 (The main sequence of actions for tool calling)](https://docs.spring.io/spring-ai/reference/_images/tools/tool-calling-01.jpg)

请参阅 Spring AI 的 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用 (Tool Calling)]] 文档。

### ChatClient API

[[Java/Spring AI/Reference/004 Chat Client API|ChatClient API]] 提供了一套用于与 AI 模型通信的流畅式（fluent）API，它符合 Spring 开发者的习惯，风格类似于 `WebClient` 或 `RestClient`。

### 顾问器 API (Advisors API)

[[Java/Spring AI/Reference/005 Advisors|Advisors API]] 封装了反复出现的生成式 AI（Generative AI）模式，对发送给语言模型（LLM）以及从语言模型返回的数据进行转换，并在不同模型与用例（例如对话记忆、工具调用、RAG）之间提供可移植性。

### MCP（模型上下文协议）(MCP (Model Context Protocol))

[[Java/Spring AI/Reference/MCP/069 MCP Overview|MCP（模型上下文协议）(MCP (Model Context Protocol))]]——为构建 AI 应用提供无缝集成：既可以消费 MCP 服务端，也可以把基于 Spring 的服务暴露给 AI 生态。

### 自动配置 (Auto Configuration)

面向 AI 模型与向量存储的 Spring Boot 自动配置与启动器（Starter）。

### ETL 数据工程 (ETL Data Engineering)

面向数据工程的 ETL 框架。它为把数据加载到向量数据库提供了基础，帮助实现检索增强生成（RAG）模式，从而让你能够把自己的数据提供给 AI 模型并纳入其响应。

![ETL 管道 (ETL pipeline)](https://docs.spring.io/spring-ai/reference/_images/etl-pipeline.jpg)

## 反馈与贡献 (Feedback and Contributions)

项目的 [GitHub discussions](https://github.com/spring-projects/spring-ai/discussions) 是提交反馈的理想场所。

## 相关笔记

- [[Java/Spring AI/Reference/Models/015 Chat Models]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling]]
- [[Java/Spring AI/Reference/Structured Output/009 Structured Output]]
- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
