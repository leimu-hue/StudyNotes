---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
  - 目录
source: https://docs.spring.io/spring-ai/reference/index.html
status: 已完成
---

# Spring AI 参考文档目录

Spring AI 2.0.2 官方参考文档（[英文原文](https://docs.spring.io/spring-ai/reference/index.html)）的中文翻译合集，按原文档结构组织。每个笔记均包含 front-matter 元信息（创建/更新日期、标签、原文链接）与正文翻译；代码块保留英文原样。

## 入门

- [[Java/Spring AI/Introduction|Introduction（简介）]]
- [[Java/Spring AI/AI Concepts|AI Concepts（AI 概念）]]
- [[Java/Spring AI/Getting Started|Getting Started（快速上手）]]
- [[Java/Spring AI/Upgrade Notes|Upgrade Notes（升级说明）]]

## Reference

### Chat Client 与提示

- [[Java/Spring AI/Reference/Chat Client API|Chat Client API（对话客户端 API）]]
- [[Java/Spring AI/Reference/Advisors|Advisors（顾问器）]]
- [[Java/Spring AI/Reference/Recursive Advisors|Recursive Advisors（递归顾问器）]]
- [[Java/Spring AI/Reference/Prompts|Prompts（提示词）]]
- [[Java/Spring AI/Reference/Chat Response Metadata|Chat Response Metadata（对话响应元数据）]]

### 结构化输出

- [[Java/Spring AI/Reference/Structured Output/Structured Output|Structured Output（结构化输出）]]
- [[Java/Spring AI/Reference/Structured Output/Schema Validation and Self-Correction|Schema Validation & Self-Correction（模式校验与自我纠错）]]
- [[Java/Spring AI/Reference/Structured Output/Provider-Native Structured Output|Provider-Native Structured Output（提供商原生结构化输出）]]
- [[Java/Spring AI/Reference/Structured Output/Output Converters|Output Converters（输出转换器）]]

### 多模态

- [[Java/Spring AI/Reference/Multimodality|Multimodality（多模态）]]

### 模型 (Models)

- [[Java/Spring AI/Reference/Models/Models|Models（模型总览）]]
- [[Java/Spring AI/Reference/Models/Chat Models|Chat Models（对话模型）]]
- [[Java/Spring AI/Reference/Models/chat/Chat Models Comparison|Chat Models Comparison（对话模型对比）]]
- [[Java/Spring AI/Reference/Models/chat/Amazon Bedrock Converse|Amazon Bedrock Converse]]
- [[Java/Spring AI/Reference/Models/chat/Anthropic|Anthropic]]
- [[Java/Spring AI/Reference/Models/chat/Azure OpenAI|Azure OpenAI（对话）]]
- [[Java/Spring AI/Reference/Models/chat/DeepSeek|DeepSeek]]
- [[Java/Spring AI/Reference/Models/chat/Docker Model Runner|Docker Model Runner]]
- [[Java/Spring AI/Reference/Models/chat/Google GenAI|Google GenAI（对话）]]
- [[Java/Spring AI/Reference/Models/chat/Groq|Groq]]
- [[Java/Spring AI/Reference/Models/chat/Mistral AI|Mistral AI（对话）]]
- [[Java/Spring AI/Reference/Models/chat/MiniMax|MiniMax]]
- [[Java/Spring AI/Reference/Models/chat/NVIDIA|NVIDIA]]
- [[Java/Spring AI/Reference/Models/chat/Ollama|Ollama（对话）]]
- [[Java/Spring AI/Reference/Models/chat/Perplexity AI|Perplexity AI]]
- [[Java/Spring AI/Reference/Models/chat/OCI Generative AI|OCI Generative AI]]
- [[Java/Spring AI/Reference/Models/chat/OpenAI|OpenAI（对话）]]
- [[Java/Spring AI/Reference/Models/chat/Qxotic jinfer|Qxotic jinfer]]

#### 向量嵌入模型 (Embeddings)

- [[Java/Spring AI/Reference/Models/embeddings/Embedding Models|Embedding Models（嵌入模型）]]
- [[Java/Spring AI/Reference/Models/embeddings/Amazon Bedrock|Amazon Bedrock（嵌入总览）]]
- [[Java/Spring AI/Reference/Models/embeddings/Amazon Bedrock Cohere|Bedrock Cohere 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/Amazon Bedrock Titan|Bedrock Titan 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/Azure OpenAI|Azure OpenAI（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/Google GenAI Text Embedding|Google GenAI 文本嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/Mistral AI|Mistral AI（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/OCI GenAI|OCI GenAI（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/Ollama|Ollama（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/ONNX Transformers|ONNX Transformers（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/OpenAI|OpenAI（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/PostgresML|PostgresML（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/Qxotic jinfer|Qxotic jinfer（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/VertexAI Text Embedding|VertexAI 文本嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/VertexAI Multimodal Embedding|VertexAI 多模态嵌入]]

#### 图像模型 (Image)

- [[Java/Spring AI/Reference/Models/image/Image Models|Image Models（图像模型）]]
- [[Java/Spring AI/Reference/Models/image/Azure OpenAI|Azure OpenAI（图像）]]
- [[Java/Spring AI/Reference/Models/image/OpenAI|OpenAI（图像）]]
- [[Java/Spring AI/Reference/Models/image/Stability|Stability（图像）]]
- [[Java/Spring AI/Reference/Models/image/Google GenAI|Google GenAI（图像）]]

#### 音频模型 (Audio)

- [[Java/Spring AI/Reference/Models/audio/Audio Models|Audio Models（音频模型）]]
- [[Java/Spring AI/Reference/Models/audio/Transcription API|Transcription API（语音转录 API）]]
- [[Java/Spring AI/Reference/Models/audio/Azure OpenAI Transcription|Azure OpenAI 转录]]
- [[Java/Spring AI/Reference/Models/audio/OpenAI Transcription|OpenAI 转录]]
- [[Java/Spring AI/Reference/Models/audio/Qxotic jinfer Transcription|Qxotic jinner 转录]]
- [[Java/Spring AI/Reference/Models/audio/Text-to-Speech API|Text-to-Speech API（语音合成 API）]]
- [[Java/Spring AI/Reference/Models/audio/OpenAI Speech|OpenAI 语音合成]]
- [[Java/Spring AI/Reference/Models/audio/ElevenLabs Speech|ElevenLabs 语音合成]]
- [[Java/Spring AI/Reference/Models/audio/Qxotic jinfer Speech|Qxotic jinfer 语音合成]]

#### 内容审核模型 (Moderation)

- [[Java/Spring AI/Reference/Models/moderation/Moderation Models|Moderation Models（内容审核模型）]]
- [[Java/Spring AI/Reference/Models/moderation/OpenAI Moderation|OpenAI 内容审核]]
- [[Java/Spring AI/Reference/Models/moderation/Mistral AI Moderation|Mistral AI 内容审核]]

### 对话记忆与工具

- [[Java/Spring AI/Reference/Chat Memory|Chat Memory（对话记忆）]]
- [[Java/Spring AI/Reference/Tool Calling/Tool Calling|Tool Calling（工具调用）]]
- [[Java/Spring AI/Reference/Tool Calling/ToolCallingAdvisor|ToolCallingAdvisor]]
- [[Java/Spring AI/Reference/Tool Calling/Tool Search Tool|Tool Search Tool（工具搜索工具）]]
- [[Java/Spring AI/Reference/Tool Calling/ChatModel Tool Calling|ChatModel Tool Calling]]

### MCP（模型上下文协议）

- [[Java/Spring AI/Reference/MCP/MCP Overview|MCP Overview（MCP 概览）]]
- [[Java/Spring AI/Reference/MCP/MCP Client Boot Starters|MCP Client Boot Starters（MCP 客户端启动器）]]
- [[Java/Spring AI/Reference/MCP/MCP Server Boot Starters|MCP Server Boot Starters（MCP 服务端启动器）]]
- [[Java/Spring AI/Reference/MCP/STDIO and SSE MCP Servers|STDIO and SSE MCP Servers]]
- [[Java/Spring AI/Reference/MCP/Streamable-HTTP MCP Servers|Streamable-HTTP MCP Servers]]
- [[Java/Spring AI/Reference/MCP/Stateless Streamable-HTTP MCP Servers|Stateless Streamable-HTTP MCP Servers]]
- [[Java/Spring AI/Reference/MCP/MCP Security|MCP Security（MCP 安全，WIP）]]
- [[Java/Spring AI/Reference/MCP/MCP Annotations|MCP Annotations（MCP 注解）]]
- [[Java/Spring AI/Reference/MCP/MCP Client Annotations|MCP 客户端注解]]
- [[Java/Spring AI/Reference/MCP/MCP Server Annotations|MCP 服务端注解]]
- [[Java/Spring AI/Reference/MCP/MCP Special Parameters|MCP 特殊参数]]
- [[Java/Spring AI/Reference/MCP/MCP Annotations Examples|MCP 注解示例]]

### RAG 与评估

- [[Java/Spring AI/Reference/Retrieval Augmented Generation (RAG)|Retrieval Augmented Generation（RAG，检索增强生成）]]
- [[Java/Spring AI/Reference/ETL Pipeline|ETL Pipeline（文档摄取 ETL 框架）]]
- [[Java/Spring AI/Reference/Model Evaluation|Model Evaluation（模型评估）]]

### 向量数据库

- [[Java/Spring AI/Reference/Vector Databases/Vector Databases|Vector Databases（向量数据库总览）]]
- [[Java/Spring AI/Reference/Vector Databases/Azure AI Service|Azure AI Service]]
- [[Java/Spring AI/Reference/Vector Databases/Azure Cosmos DB|Azure Cosmos DB]]
- [[Java/Spring AI/Reference/Vector Databases/Amazon Bedrock Knowledge Base|Amazon Bedrock Knowledge Base]]
- [[Java/Spring AI/Reference/Vector Databases/Apache Cassandra|Apache Cassandra]]
- [[Java/Spring AI/Reference/Vector Databases/Chroma|Chroma]]
- [[Java/Spring AI/Reference/Vector Databases/Couchbase|Couchbase]]
- [[Java/Spring AI/Reference/Vector Databases/Elasticsearch|Elasticsearch]]
- [[Java/Spring AI/Reference/Vector Databases/GemFire|GemFire]]
- [[Java/Spring AI/Reference/Vector Databases/MariaDB|MariaDB]]
- [[Java/Spring AI/Reference/Vector Databases/Milvus|Milvus]]
- [[Java/Spring AI/Reference/Vector Databases/MongoDB Atlas|MongoDB Atlas]]
- [[Java/Spring AI/Reference/Vector Databases/Neo4j|Neo4j]]
- [[Java/Spring AI/Reference/Vector Databases/OpenSearch|OpenSearch]]
- [[Java/Spring AI/Reference/Vector Databases/Oracle|Oracle]]
- [[Java/Spring AI/Reference/Vector Databases/PGVector|PGVector]]
- [[Java/Spring AI/Reference/Vector Databases/Pinecone|Pinecone]]
- [[Java/Spring AI/Reference/Vector Databases/Qdrant|Qdrant]]
- [[Java/Spring AI/Reference/Vector Databases/Redis|Redis]]
- [[Java/Spring AI/Reference/Vector Databases/Typesense|Typesense]]
- [[Java/Spring AI/Reference/Vector Databases/Weaviate|Weaviate]]
- [[Java/Spring AI/Reference/Vector Databases/S3 Vector Store|S3 Vector Store]]

### 可观测性与开发工具

- [[Java/Spring AI/Reference/Observability|Observability（可观测性）]]
- [[Java/Spring AI/Reference/Development-time Services|Development-time Services（开发时服务）]]
- [[Java/Spring AI/Reference/Testcontainers|Testcontainers（容器化测试）]]

## Guides（指南）

- [[Java/Spring AI/Guides/Getting Started with MCP|Getting Started with MCP（MCP 入门）]]
- [[Java/Spring AI/Guides/Dynamic Tool Discovery|Dynamic Tool Discovery（动态工具发现）]]
- [[Java/Spring AI/Guides/LLM-as-a-Judge Evaluation|LLM-as-a-Judge Evaluation（LLM 评委评估）]]
- [[Java/Spring AI/Guides/Prompt Engineering Patterns|Prompt Engineering Patterns（提示工程模式）]]
- [[Java/Spring AI/Guides/Building Effective Agents|Building Effective Agents（构建高效 Agent）]]

## 外部资源（未翻译，原链接）

- [Awesome Spring AI](https://github.com/spring-ai-community/awesome-spring-ai) — 社区资源合集
- [Building agents with Spring AI by AWS](https://catalog.workshops.aws/java-spring-ai-agents) — AWS 实战工作坊
- [Building agents with Spring AI and AgentCore by AWS](https://catalog.workshops.aws/java-spring-ai-agentcore) — AWS AgentCore 工作坊
- [Spring AI for Beginners by Microsoft](https://github.com/microsoft/Spring-AI-for-Beginners) — 微软入门课程
