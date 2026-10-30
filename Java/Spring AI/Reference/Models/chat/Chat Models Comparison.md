---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/comparison.html
status: 已完成
---

# 聊天模型对比 (Chat Models Comparison)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/comparison.html（Spring AI 2.0.2 Reference）

下表对比了 Spring AI 支持的各种 Chat Model（聊天模型），并详细列出它们的能力：

- [[Java/Spring AI/Reference/Multimodality|多模态 (Multimodality)]]：模型可处理的输入类型（如文本、图像、音频、视频）。
- [[Java/Spring AI/Reference/Tool Calling/Tool Calling|工具 / 函数调用 (Tools/Function Calling)]]：模型是否支持函数调用（function calling）或工具使用（tool use）。
- 流式 (Streaming)：模型是否提供流式响应。
- 重试 (Retry)：是否支持重试机制。
- [[Java/Spring AI/Reference/Observability|可观测性 (Observability)]]：用于监控和调试的功能。
- [[Java/Spring AI/Reference/Structured Output/Provider-Native Structured Output|内置 JSON (Built-in JSON)#_provider_built_in_json_mode]]：对 JSON 输出的原生支持。
- 本地部署 (Local deployment)：模型是否可以在本地运行。
- OpenAI API 兼容性 (OpenAI API Compatibility)：模型是否兼容 OpenAI 的 API。

| 提供商 | 多模态 (Multimodality) | 工具/函数 (Tools/Functions) | 流式 (Streaming) | 重试 (Retry) | 可观测性 (Observability) | 内置 JSON (Built-in JSON) | 本地 (Local) | OpenAI API 兼容 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [[Java/Spring AI/Reference/Models/chat/Anthropic\|Anthropic Claude]] | 文本、PDF、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) |
| [[Java/Spring AI/Reference/Models/chat/DeepSeek\|DeepSeek (OpenAI-proxy)]] | 文本 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[Java/Spring AI/Reference/Models/chat/Google GenAI\|Google GenAI]] | 文本、PDF、图像、音频、视频 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) |
| [[Java/Spring AI/Reference/Models/chat/Groq\|Groq (OpenAI-proxy)]] | 文本、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[Java/Spring AI/Reference/Models/chat/Mistral AI\|Mistral AI]] | 文本、图像、音频 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[Java/Spring AI/Reference/Models/chat/MiniMax\|MiniMax (Anthropic-proxy)]] | 文本、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[Java/Spring AI/Reference/Models/chat/NVIDIA\|NVIDIA (OpenAI-proxy)]] | 文本、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[Java/Spring AI/Reference/Models/chat/Ollama\|Ollama]] | 文本、图像 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[Java/Spring AI/Reference/Models/chat/OpenAI\|OpenAI]] | 输入：文本、图像、音频；输出：文本、音频 | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[Java/Spring AI/Reference/Models/chat/Perplexity AI\|Perplexity (OpenAI-proxy)]] | 文本 | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) |
| [[Java/Spring AI/Reference/Models/chat/Qxotic jinfer\|Qxotic jinfer]] | 文本、图像、音频、视频（取决于模型） | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) |
| [[Java/Spring AI/Reference/Models/chat/Amazon Bedrock Converse\|Amazon Bedrock Converse]] | 文本、图像、视频、文档（pdf、html、md、docx …） | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![yes](https://docs.spring.io/spring-ai/reference/_images/yes.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) | ![no](https://docs.spring.io/spring-ai/reference/_images/no.svg) |

## 相关笔记

- [[Java/Spring AI/Reference/Models/Chat Models]]
- [[Java/Spring AI/Reference/Models/Models]]
- [[Java/Spring AI/Reference/Chat Client API]]
- [[Java/Spring AI/Reference/Multimodality]]
