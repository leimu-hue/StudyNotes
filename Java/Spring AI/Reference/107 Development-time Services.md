---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/docker-compose.html
status: 已完成
---

# 开发时服务 (Development-time Services)

> 原文：https://docs.spring.io/spring-ai/reference/api/docker-compose.html（Spring AI 2.0.2 Reference）

Spring AI 提供了 Spring Boot 自动配置，用于建立到通过 Docker Compose 运行的模型服务或向量存储的连接。要启用它，请把以下依赖添加到项目 Maven 的 `pom.xml` 文件中：

```xml
<dependency>
   <groupId>org.springframework.ai</groupId>
   <artifactId>spring-ai-spring-boot-docker-compose</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-spring-boot-docker-compose'
}
```

> **提示**：请参阅[[Java/Spring AI/003 Getting Started|依赖管理（Dependency Management）]]一节，把 Spring AI BOM 添加到你的构建文件中。

## 服务连接 (Service Connections)

`spring-ai-spring-boot-docker-compose` 模块提供了以下服务连接工厂：

| 连接详情 | 匹配条件 |
| --- | --- |
| `AwsOpenSearchConnectionDetails` | 名为 `localstack/localstack` 的容器 |
| `ChromaConnectionDetails` | 名为 `chromadb/chroma`、`ghcr.io/chroma-core/chroma` 的容器 |
| `MilvusServiceClientConnectionDetails` | 名为 `milvusdb/milvus` 的容器 |
| `OllamaConnectionDetails` | 名为 `ollama/ollama` 的容器 |
| `OpenSearchConnectionDetails` | 名为 `opensearchproject/opensearch` 的容器 |
| `QdrantConnectionDetails` | 名为 `qdrant/qdrant` 的容器 |
| `TypesenseConnectionDetails` | 名为 `typesense/typesense` 的容器 |
| `WeaviateConnectionDetails` | 名为 `semitechnologies/weaviate`、`cr.weaviate.io/semitechnologies/weaviate` 的容器 |
| `McpSseClientConnectionDetails` | 名为 `docker/mcp-gateway` 的容器 |

更多服务连接由 Spring Boot 的 `spring-boot-docker-compose` 模块提供。完整列表请参阅 [Docker Compose 支持](https://docs.spring.io/spring-boot/reference/features/dev-services.html#features.dev-services.docker-compose)文档页面。

## 相关笔记

- [[Java/Spring AI/Reference/108 Testcontainers]]
- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/003 Getting Started]]
