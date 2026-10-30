---
created: 2026-10-28
updated: 2026-10-30
tags:
  - spring-ai
  - java
  - 目录
source: https://docs.spring.io/spring-ai/reference/index.html
status: 已完成
---

# Spring AI 参考文档目录

Spring AI 2.0.2 官方参考文档（[英文原文](https://docs.spring.io/spring-ai/reference/index.html)）的中文翻译合集，按原文档结构组织。每个笔记均包含 front-matter 元信息（创建/更新日期、标签、原文链接）与正文翻译；代码块保留英文原样。

全量 115 篇笔记已覆盖官方导航中的全部页面（入门、Reference、Models 各提供商、MCP、RAG/ETL、Vector Databases、Observability、Testcontainers、Guides 等）。

## 入门

- [[Java/Spring AI/001 Introduction|Introduction（简介）]]
- [[Java/Spring AI/002 AI Concepts|AI Concepts（AI 概念）]]
- [[Java/Spring AI/003 Getting Started|Getting Started（快速上手）]]
- [[Java/Spring AI/114 Upgrade Notes|Upgrade Notes（升级说明）]]
- [[Java/Spring AI/Reference/Models/chat/115 Anthropic Migration|Anthropic 模块迁移到官方 Java SDK]]

## Reference

### Chat Client 与提示

- [[Java/Spring AI/Reference/004 Chat Client API|Chat Client API（对话客户端 API）]]
- [[Java/Spring AI/Reference/005 Advisors|Advisors（顾问器）]]
- [[Java/Spring AI/Reference/006 Recursive Advisors|Recursive Advisors（递归顾问器）]]
- [[Java/Spring AI/Reference/007 Prompts|Prompts（提示词）]]
- [[Java/Spring AI/Reference/008 Chat Response Metadata|Chat Response Metadata（对话响应元数据）]]

### 结构化输出

- [[Java/Spring AI/Reference/Structured Output/009 Structured Output|Structured Output（结构化输出）]]
- [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction|Schema Validation & Self-Correction（模式校验与自我纠错）]]
- [[Java/Spring AI/Reference/Structured Output/011 Provider-Native Structured Output|Provider-Native Structured Output（提供商原生结构化输出）]]
- [[Java/Spring AI/Reference/Structured Output/012 Output Converters|Output Converters（输出转换器）]]

### 多模态

- [[Java/Spring AI/Reference/013 Multimodality|Multimodality（多模态）]]

### 模型 (Models)

- [[Java/Spring AI/Reference/Models/014 Models|Models（模型总览）]]
- [[Java/Spring AI/Reference/Models/015 Chat Models|Chat Models（对话模型）]]
- [[Java/Spring AI/Reference/Models/chat/016 Chat Models Comparison|Chat Models Comparison（对话模型对比）]]
- [[Java/Spring AI/Reference/Models/chat/017 Amazon Bedrock Converse|Amazon Bedrock Converse]]
- [[Java/Spring AI/Reference/Models/chat/018 Anthropic|Anthropic]]
- [[Java/Spring AI/Reference/Models/chat/019 Azure OpenAI|Azure OpenAI（对话）]]
- [[Java/Spring AI/Reference/Models/chat/020 DeepSeek|DeepSeek]]
- [[Java/Spring AI/Reference/Models/chat/021 Docker Model Runner|Docker Model Runner]]
- [[Java/Spring AI/Reference/Models/chat/022 Google GenAI|Google GenAI（对话）]]
- [[Java/Spring AI/Reference/Models/chat/023 Groq|Groq]]
- [[Java/Spring AI/Reference/Models/chat/024 Mistral AI|Mistral AI（对话）]]
- [[Java/Spring AI/Reference/Models/chat/025 MiniMax|MiniMax]]
- [[Java/Spring AI/Reference/Models/chat/026 NVIDIA|NVIDIA]]
- [[Java/Spring AI/Reference/Models/chat/027 Ollama|Ollama（对话）]]
- [[Java/Spring AI/Reference/Models/chat/028 Perplexity AI|Perplexity AI]]
- [[Java/Spring AI/Reference/Models/chat/029 OCI Generative AI|OCI Generative AI]]
- [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI（对话）]]
- [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|Qxotic jinfer]]

#### 向量嵌入模型 (Embeddings)

- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|Embedding Models（嵌入模型）]]
- [[Java/Spring AI/Reference/Models/embeddings/033 Amazon Bedrock|Amazon Bedrock（嵌入总览）]]
- [[Java/Spring AI/Reference/Models/embeddings/034 Amazon Bedrock Cohere|Bedrock Cohere 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/035 Amazon Bedrock Titan|Bedrock Titan 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/036 Azure OpenAI|Azure OpenAI（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/037 Google GenAI Text Embedding|Google GenAI 文本嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/038 Mistral AI|Mistral AI（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/039 OCI GenAI|OCI GenAI（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/040 Ollama|Ollama（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/041 ONNX Transformers|ONNX Transformers（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/042 OpenAI|OpenAI（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/043 PostgresML|PostgresML（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/044 Qxotic jinfer|Qxotic jinfer（嵌入）]]
- [[Java/Spring AI/Reference/Models/embeddings/045 VertexAI Text Embedding|VertexAI 文本嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/046 VertexAI Multimodal Embedding|VertexAI 多模态嵌入]]

#### 图像模型 (Image)

- [[Java/Spring AI/Reference/Models/image/047 Image Models|Image Models（图像模型）]]
- [[Java/Spring AI/Reference/Models/image/048 Azure OpenAI|Azure OpenAI（图像）]]
- [[Java/Spring AI/Reference/Models/image/049 OpenAI|OpenAI（图像）]]
- [[Java/Spring AI/Reference/Models/image/050 Stability|Stability（图像）]]
- [[Java/Spring AI/Reference/Models/image/051 Google GenAI|Google GenAI（图像）]]

#### 音频模型 (Audio)

- [[Java/Spring AI/Reference/Models/audio/052 Audio Models|Audio Models（音频模型）]]
- [[Java/Spring AI/Reference/Models/audio/053 Transcription API|Transcription API（语音转录 API）]]
- [[Java/Spring AI/Reference/Models/audio/054 Azure OpenAI Transcription|Azure OpenAI 转录]]
- [[Java/Spring AI/Reference/Models/audio/055 OpenAI Transcription|OpenAI 转录]]
- [[Java/Spring AI/Reference/Models/audio/056 Qxotic jinfer Transcription|Qxotic jinfer 转录]]
- [[Java/Spring AI/Reference/Models/audio/057 Text-to-Speech API|Text-to-Speech API（语音合成 API）]]
- [[Java/Spring AI/Reference/Models/audio/058 OpenAI Speech|OpenAI 语音合成]]
- [[Java/Spring AI/Reference/Models/audio/059 ElevenLabs Speech|ElevenLabs 语音合成]]
- [[Java/Spring AI/Reference/Models/audio/060 Qxotic jinfer Speech|Qxotic jinfer 语音合成]]

#### 内容审核模型 (Moderation)

- [[Java/Spring AI/Reference/Models/moderation/061 Moderation Models|Moderation Models（内容审核模型）]]
- [[Java/Spring AI/Reference/Models/moderation/062 OpenAI Moderation|OpenAI 内容审核]]
- [[Java/Spring AI/Reference/Models/moderation/063 Mistral AI Moderation|Mistral AI 内容审核]]

### 对话记忆与工具

- [[Java/Spring AI/Reference/064 Chat Memory|Chat Memory（对话记忆）]]
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|Tool Calling（工具调用）]]
- [[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor|ToolCallingAdvisor]]
- [[Java/Spring AI/Reference/Tool Calling/067 Tool Search Tool|Tool Search Tool（工具搜索工具）]]
- [[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling|ChatModel Tool Calling]]

### MCP（模型上下文协议）

- [[Java/Spring AI/Reference/MCP/069 MCP Overview|MCP Overview（MCP 概览）]]
- [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters|MCP Client Boot Starters（MCP 客户端启动器）]]
- [[Java/Spring AI/Reference/MCP/071 MCP Server Boot Starters|MCP Server Boot Starters（MCP 服务端启动器）]]
- [[Java/Spring AI/Reference/MCP/072 STDIO and SSE MCP Servers|STDIO and SSE MCP Servers]]
- [[Java/Spring AI/Reference/MCP/073 Streamable-HTTP MCP Servers|Streamable-HTTP MCP Servers]]
- [[Java/Spring AI/Reference/MCP/074 Stateless Streamable-HTTP MCP Servers|Stateless Streamable-HTTP MCP Servers]]
- [[Java/Spring AI/Reference/MCP/075 MCP Security|MCP Security（MCP 安全，WIP）]]
- [[Java/Spring AI/Reference/MCP/076 MCP Annotations|MCP Annotations（MCP 注解）]]
- [[Java/Spring AI/Reference/MCP/077 MCP Client Annotations|MCP 客户端注解]]
- [[Java/Spring AI/Reference/MCP/078 MCP Server Annotations|MCP 服务端注解]]
- [[Java/Spring AI/Reference/MCP/079 MCP Special Parameters|MCP 特殊参数]]
- [[Java/Spring AI/Reference/MCP/080 MCP Annotations Examples|MCP 注解示例]]

### RAG 与评估

- [[Java/Spring AI/Reference/081 Retrieval Augmented Generation (RAG)|Retrieval Augmented Generation（RAG，检索增强生成）]]
- [[Java/Spring AI/Reference/082 ETL Pipeline|ETL Pipeline（文档摄取 ETL 框架）]]
- [[Java/Spring AI/Reference/083 Model Evaluation|Model Evaluation（模型评估）]]

### 向量数据库

- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|Vector Databases（向量数据库总览）]]
- [[Java/Spring AI/Reference/Vector Databases/085 Azure AI Service|Azure AI Service]]
- [[Java/Spring AI/Reference/Vector Databases/086 Azure Cosmos DB|Azure Cosmos DB]]
- [[Java/Spring AI/Reference/Vector Databases/087 Amazon Bedrock Knowledge Base|Amazon Bedrock Knowledge Base]]
- [[Java/Spring AI/Reference/Vector Databases/088 Apache Cassandra|Apache Cassandra]]
- [[Java/Spring AI/Reference/Vector Databases/089 Chroma|Chroma]]
- [[Java/Spring AI/Reference/Vector Databases/090 Couchbase|Couchbase]]
- [[Java/Spring AI/Reference/Vector Databases/091 Elasticsearch|Elasticsearch]]
- [[Java/Spring AI/Reference/Vector Databases/092 GemFire|GemFire]]
- [[Java/Spring AI/Reference/Vector Databases/093 MariaDB|MariaDB]]
- [[Java/Spring AI/Reference/Vector Databases/094 Milvus|Milvus]]
- [[Java/Spring AI/Reference/Vector Databases/095 MongoDB Atlas|MongoDB Atlas]]
- [[Java/Spring AI/Reference/Vector Databases/096 Neo4j|Neo4j]]
- [[Java/Spring AI/Reference/Vector Databases/097 OpenSearch|OpenSearch]]
- [[Java/Spring AI/Reference/Vector Databases/098 Oracle|Oracle]]
- [[Java/Spring AI/Reference/Vector Databases/099 PGVector|PGVector]]
- [[Java/Spring AI/Reference/Vector Databases/100 Pinecone|Pinecone]]
- [[Java/Spring AI/Reference/Vector Databases/101 Qdrant|Qdrant]]
- [[Java/Spring AI/Reference/Vector Databases/102 Redis|Redis]]
- [[Java/Spring AI/Reference/Vector Databases/103 Typesense|Typesense]]
- [[Java/Spring AI/Reference/Vector Databases/104 Weaviate|Weaviate]]
- [[Java/Spring AI/Reference/Vector Databases/105 S3 Vector Store|S3 Vector Store]]

### 可观测性与开发工具

- [[Java/Spring AI/Reference/106 Observability|Observability（可观测性）]]
- [[Java/Spring AI/Reference/107 Development-time Services|Development-time Services（开发时服务）]]
- [[Java/Spring AI/Reference/108 Testcontainers|Testcontainers（容器化测试）]]

## Guides（指南）

- [[Java/Spring AI/Guides/109 Getting Started with MCP|Getting Started with MCP（MCP 入门）]]
- [[Java/Spring AI/Guides/110 Dynamic Tool Discovery|Dynamic Tool Discovery（动态工具发现）]]
- [[Java/Spring AI/Guides/111 LLM-as-a-Judge Evaluation|LLM-as-a-Judge Evaluation（LLM 评委评估）]]
- [[Java/Spring AI/Guides/112 Prompt Engineering Patterns|Prompt Engineering Patterns（提示工程模式）]]
- [[Java/Spring AI/Guides/113 Building Effective Agents|Building Effective Agents（构建高效 Agent）]]

## 外部资源（未翻译，原链接）

- [Awesome Spring AI](https://github.com/spring-ai-community/awesome-spring-ai) — 社区资源合集
- [Building agents with Spring AI by AWS](https://catalog.workshops.aws/java-spring-ai-agents) — AWS 实战工作坊
- [Building agents with Spring AI and AgentCore by AWS](https://catalog.workshops.aws/java-spring-ai-agentcore) — AWS AgentCore 工作坊
- [Spring AI for Beginners by Microsoft](https://github.com/microsoft/Spring-AI-for-Beginners) — 微软入门课程
