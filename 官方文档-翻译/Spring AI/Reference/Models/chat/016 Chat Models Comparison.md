---
created: 2026-10-28
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/comparison.html
status: 已完成
---

# 聊天模型对比 (Chat Models Comparison)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/comparison.html（Spring AI 2.1.0 Reference）

下表对比了 Spring AI 支持的各种 Chat Model（聊天模型），并详细列出它们的能力：

- [[013 Multimodality|多模态 (Multimodality)]]：模型可处理的输入类型（如文本、图像、音频、视频）。
- [[065 Tool Calling|工具 / 函数调用 (Tools/Function Calling)]]：模型是否支持函数调用（function calling）或工具使用（tool use）。
- 流式 (Streaming)：模型是否提供流式响应。
- 重试 (Retry)：是否支持重试机制。
- [[106 Observability|可观测性 (Observability)]]：用于监控和调试的功能。
- [[011 Provider-Native Structured Output|内置 JSON (Built-in JSON)#_provider_built_in_json_mode]]：对 JSON 输出的原生支持。
- 本地部署 (Local deployment)：模型是否可以在本地运行。
- OpenAI API 兼容性 (OpenAI API Compatibility)：模型是否兼容 OpenAI 的 API。

| 提供商 | 多模态 (Multimodality) | 工具/函数 (Tools/Functions) | 流式 (Streaming) | 重试 (Retry) | 可观测性 (Observability) | 内置 JSON (Built-in JSON) | 本地 (Local) | OpenAI API 兼容 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [[018 Anthropic\|Anthropic Claude]] | 文本、PDF、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) |
| [[020 DeepSeek\|DeepSeek (OpenAI-proxy)]] | 文本 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[022 Google GenAI\|Google GenAI]] | 文本、PDF、图像、音频、视频 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) |
| [[023 Groq\|Groq (OpenAI-proxy)]] | 文本、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[024 Mistral AI\|Mistral AI]] | 文本、图像、音频 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[025 MiniMax\|MiniMax (Anthropic-proxy)]] | 文本、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[026 NVIDIA\|NVIDIA (OpenAI-proxy)]] | 文本、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[027 Ollama\|Ollama]] | 文本、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[030 OpenAI\|OpenAI]] | 输入：文本、图像、音频；输出：文本、音频 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[028 Perplexity AI\|Perplexity (OpenAI-proxy)]] | 文本 | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[031 Qxotic jinfer\|Qxotic jinfer]] | 文本、图像、音频、视频（取决于模型） | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) |
| [[017 Amazon Bedrock Converse\|Amazon Bedrock Converse]] | 文本、图像、视频、文档（pdf、html、md、docx …） | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) |

## 2.1 变更提示

官方对比表新增了 **OpenAI Responses API** 一行（[[131 OpenAI Responses API|OpenAI Responses API]]）：输入为文本、图片、PDF，输出为文本、图片；支持工具调用、结构化输出、推理，不支持音频输入/输出与图像生成。

## 相关笔记

- [[015 Chat Models]]
- [[014 Models]]
- [[004 Chat Client API]]
- [[013 Multimodality]]
