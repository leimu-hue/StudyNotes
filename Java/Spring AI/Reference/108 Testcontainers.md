---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/testcontainers.html
status: 已完成
---

# Testcontainers (Testcontainers)

> 原文：https://docs.spring.io/spring-ai/reference/api/testcontainers.html（Spring AI 2.0.2 Reference）

Spring AI 提供了 Spring Boot 自动配置，用于建立到通过 Testcontainers 运行的模型服务或向量存储的连接。要启用它，请把以下依赖添加到项目 Maven 的 `pom.xml` 文件中：

```xml
<dependency>
   <groupId>org.springframework.ai</groupId>
   <artifactId>spring-ai-spring-boot-testcontainers</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-spring-boot-testcontainers'
}
```

> **提示**：请参阅[[Java/Spring AI/003 Getting Started|依赖管理（Dependency Management）]]一节，把 Spring AI BOM 添加到你的构建文件中。

## 服务连接 (Service Connections)

`spring-ai-spring-boot-testcontainers` 模块提供了以下服务连接工厂：

| 连接详情 | 匹配条件 |
| --- | --- |
| `AwsOpenSearchConnectionDetails` | 类型为 `LocalStackContainer` 的容器 |
| `ChromaConnectionDetails` | 类型为 `ChromaDBContainer` 的容器 |
| `McpSseClientConnectionDetails` | 类型为 `DockerMcpGatewayContainer` 的容器 |
| `MilvusServiceClientConnectionDetails` | 类型为 `MilvusContainer` 的容器 |
| `OllamaConnectionDetails` | 类型为 `OllamaContainer` 的容器 |
| `OpenSearchConnectionDetails` | 类型为 `OpenSearchContainer` 的容器 |
| `QdrantConnectionDetails` | 类型为 `QdrantContainer` 的容器 |
| `TypesenseConnectionDetails` | 类型为 `TypesenseContainer` 的容器 |
| `WeaviateConnectionDetails` | 类型为 `WeaviateContainer` 的容器 |

更多服务连接由 Spring Boot 的 `spring-boot-testcontainers` 模块提供。完整列表请参阅 [Testcontainers 服务连接](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html#testing.testcontainers.service-connections)文档页面。

## 相关笔记

- [[Java/Spring AI/Reference/107 Development-time Services]]
- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases]]
- [[Java/Spring AI/003 Getting Started]]
