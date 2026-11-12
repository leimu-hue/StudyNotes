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

## 入门

- [[001 Introduction|Introduction（简介）]]
- [[002 AI Concepts|AI Concepts（AI 概念）]]
- [[003 Getting Started|Getting Started（快速上手）]]
- [[114 Upgrade Notes|Upgrade Notes（升级说明）]]
- [[115 Anthropic Migration|Anthropic 模块迁移到官方 Java SDK]]

## Reference

### Chat Client 与提示

- [[004 Chat Client API|Chat Client API（对话客户端 API）]]
- [[005 Advisors|Advisors（顾问器）]]
- [[006 Recursive Advisors|Recursive Advisors（递归顾问器）]]
- [[007 Prompts|Prompts（提示词）]]
- [[008 Chat Response Metadata|Chat Response Metadata（对话响应元数据）]]

### 结构化输出

- [[009 Structured Output|Structured Output（结构化输出）]]
- [[010 Schema Validation and Self-Correction|Schema Validation & Self-Correction（模式校验与自我纠错）]]
- [[011 Provider-Native Structured Output|Provider-Native Structured Output（提供商原生结构化输出）]]
- [[012 Output Converters|Output Converters（输出转换器）]]

### 多模态

- [[013 Multimodality|Multimodality（多模态）]]

### 模型 (Models)

- [[014 Models|Models（模型总览）]]
- [[015 Chat Models|Chat Models（对话模型）]]
- [[016 Chat Models Comparison|Chat Models Comparison（对话模型对比）]]
- [[017 Amazon Bedrock Converse|Amazon Bedrock Converse]]
- [[018 Anthropic|Anthropic]]
- [[019 Azure OpenAI|Azure OpenAI（对话）]]
- [[020 DeepSeek|DeepSeek]]
- [[021 Docker Model Runner|Docker Model Runner]]
- [[022 Google GenAI|Google GenAI（对话）]]
- [[023 Groq|Groq]]
- [[024 Mistral AI|Mistral AI（对话）]]
- [[025 MiniMax|MiniMax]]
- [[026 NVIDIA|NVIDIA]]
- [[027 Ollama|Ollama（对话）]]
- [[028 Perplexity AI|Perplexity AI]]
- [[029 OCI Generative AI|OCI Generative AI]]
- [[030 OpenAI|OpenAI（对话）]]
- [[031 Qxotic jinfer|Qxotic jinfer]]

#### 向量嵌入模型 (Embeddings)

- [[032 Embedding Models|Embedding Models（嵌入模型）]]
- [[033 Amazon Bedrock|Amazon Bedrock（嵌入总览）]]
- [[034 Amazon Bedrock Cohere|Bedrock Cohere 嵌入]]
- [[035 Amazon Bedrock Titan|Bedrock Titan 嵌入]]
- [[036 Azure OpenAI|Azure OpenAI（嵌入）]]
- [[037 Google GenAI Text Embedding|Google GenAI 文本嵌入]]
- [[038 Mistral AI|Mistral AI（嵌入）]]
- [[039 OCI GenAI|OCI GenAI（嵌入）]]
- [[040 Ollama|Ollama（嵌入）]]
- [[041 ONNX Transformers|ONNX Transformers（嵌入）]]
- [[042 OpenAI|OpenAI（嵌入）]]
- [[043 PostgresML|PostgresML（嵌入）]]
- [[044 Qxotic jinfer|Qxotic jinfer（嵌入）]]
- [[045 VertexAI Text Embedding|VertexAI 文本嵌入]]
- [[046 VertexAI Multimodal Embedding|VertexAI 多模态嵌入]]

#### 图像模型 (Image)

- [[047 Image Models|Image Models（图像模型）]]
- [[048 Azure OpenAI|Azure OpenAI（图像）]]
- [[049 OpenAI|OpenAI（图像）]]
- [[050 Stability|Stability（图像）]]
- [[051 Google GenAI|Google GenAI（图像）]]

#### 音频模型 (Audio)

- [[052 Audio Models|Audio Models（音频模型）]]
- [[053 Transcription API|Transcription API（语音转录 API）]]
- [[054 Azure OpenAI Transcription|Azure OpenAI 转录]]
- [[055 OpenAI Transcription|OpenAI 转录]]
- [[056 Qxotic jinfer Transcription|Qxotic jinfer 转录]]
- [[057 Text-to-Speech API|Text-to-Speech API（语音合成 API）]]
- [[058 OpenAI Speech|OpenAI 语音合成]]
- [[059 ElevenLabs Speech|ElevenLabs 语音合成]]
- [[060 Qxotic jinfer Speech|Qxotic jinfer 语音合成]]

#### 内容审核模型 (Moderation)

- [[061 Moderation Models|Moderation Models（内容审核模型）]]
- [[062 OpenAI Moderation|OpenAI 内容审核]]
- [[063 Mistral AI Moderation|Mistral AI 内容审核]]

### 对话记忆与工具

- [[064 Chat Memory|Chat Memory（对话记忆）]]
- [[065 Tool Calling|Tool Calling（工具调用）]]
- [[066 ToolCallingAdvisor|ToolCallingAdvisor]]
- [[067 Tool Search Tool|Tool Search Tool（工具搜索工具）]]
- [[068 ChatModel Tool Calling|ChatModel Tool Calling]]

### MCP（模型上下文协议）

- [[069 MCP Overview|MCP Overview（MCP 概览）]]
- [[070 MCP Client Boot Starters|MCP Client Boot Starters（MCP 客户端启动器）]]
- [[071 MCP Server Boot Starters|MCP Server Boot Starters（MCP 服务端启动器）]]
- [[072 STDIO and SSE MCP Servers|STDIO and SSE MCP Servers]]
- [[073 Streamable-HTTP MCP Servers|Streamable-HTTP MCP Servers]]
- [[074 Stateless Streamable-HTTP MCP Servers|Stateless Streamable-HTTP MCP Servers]]
- [[075 MCP Security|MCP Security（MCP 安全，WIP）]]
- [[076 MCP Annotations|MCP Annotations（MCP 注解）]]
- [[077 MCP Client Annotations|MCP 客户端注解]]
- [[078 MCP Server Annotations|MCP 服务端注解]]
- [[079 MCP Special Parameters|MCP 特殊参数]]
- [[080 MCP Annotations Examples|MCP 注解示例]]

### RAG 与评估

- [[081 Retrieval Augmented Generation (RAG)|Retrieval Augmented Generation（RAG，检索增强生成）]]
- [[082 ETL Pipeline|ETL Pipeline（文档摄取 ETL 框架）]]
- [[083 Model Evaluation|Model Evaluation（模型评估）]]

### 向量数据库

- [[084 Vector Databases|Vector Databases（向量数据库总览）]]
- [[085 Azure AI Service|Azure AI Service]]
- [[086 Azure Cosmos DB|Azure Cosmos DB]]
- [[087 Amazon Bedrock Knowledge Base|Amazon Bedrock Knowledge Base]]
- [[088 Apache Cassandra|Apache Cassandra]]
- [[089 Chroma|Chroma]]
- [[090 Couchbase|Couchbase]]
- [[091 Elasticsearch|Elasticsearch]]
- [[092 GemFire|GemFire]]
- [[093 MariaDB|MariaDB]]
- [[094 Milvus|Milvus]]
- [[095 MongoDB Atlas|MongoDB Atlas]]
- [[096 Neo4j|Neo4j]]
- [[097 OpenSearch|OpenSearch]]
- [[098 Oracle|Oracle]]
- [[099 PGVector|PGVector]]
- [[100 Pinecone|Pinecone]]
- [[101 Qdrant|Qdrant]]
- [[102 Redis|Redis]]
- [[103 Typesense|Typesense]]
- [[104 Weaviate|Weaviate]]
- [[105 S3 Vector Store|S3 Vector Store]]

### 可观测性与开发工具

- [[106 Observability|Observability（可观测性）]]
- [[107 Development-time Services|Development-time Services（开发时服务）]]
- [[108 Testcontainers|Testcontainers（容器化测试）]]

## Guides（指南）

- [[109 Getting Started with MCP|Getting Started with MCP（MCP 入门）]]
- [[110 Dynamic Tool Discovery|Dynamic Tool Discovery（动态工具发现）]]
- [[111 LLM-as-a-Judge Evaluation|LLM-as-a-Judge Evaluation（LLM 评委评估）]]
- [[112 Prompt Engineering Patterns|Prompt Engineering Patterns（提示工程模式）]]
- [[113 Building Effective Agents|Building Effective Agents（构建高效 Agent）]]

## 外部资源（未翻译，原链接）

- [Awesome Spring AI](https://github.com/spring-ai-community/awesome-spring-ai) — 社区资源合集
- [Building agents with Spring AI by AWS](https://catalog.workshops.aws/java-spring-ai-agents) — AWS 实战工作坊
- [Building agents with Spring AI and AgentCore by AWS](https://catalog.workshops.aws/java-spring-ai-agentcore) — AWS AgentCore 工作坊
- [Spring AI for Beginners by Microsoft](https://github.com/microsoft/Spring-AI-for-Beginners) — 微软入门课程
