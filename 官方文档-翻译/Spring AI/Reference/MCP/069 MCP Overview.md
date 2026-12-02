---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-overview.html
status: 已完成
---

# MCP 概览 (MCP Overview)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-overview.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **modern MCP 连接**：两个 Streamable-HTTP starter 的连接都可以使用 MCP 2026-07-28（“modern”）协议修订版；新增 Modern 服务端启动器（Modern STDIO：`spring-ai-starter-mcp-server` + `spring.ai.mcp.server.stdio=true`；Modern WebMVC：`spring-ai-starter-mcp-server-webmvc`；Modern WebFlux：`spring-ai-starter-mcp-server-webflux`，均需 `spring.ai.mcp.server.protocol=MODERN`）。
> - 2.1 为 modern MCP 连接新增异步客户端类型；modern 服务端支持异步 API 类型。
> - **补全归属变更（2.1.0-RC2 → GA）**：modern 服务端的 completion 不再由独立的 `List<SyncCompletionRegistration>` Bean / `McpSyncCompletionRepository` 提供，而是归属于其提示或资源模板（`withCompletionHandler`）。

> **提示**：**刚接触 MCP？** 请先阅读 [[109 Getting Started with MCP|MCP 入门]]指南，其中提供了快速介绍和动手示例。

[模型上下文协议](https://modelcontextprotocol.org/docs/concepts/architecture)（Model Context Protocol，MCP）是一个标准化协议，使 AI 模型能够以结构化方式与外部工具和资源交互。可以把它看作 AI 模型与现实世界之间的桥梁——让模型通过一致的接口访问数据库、API、文件系统和其他外部服务。它支持多种传输机制，以便在不同环境中保持灵活性。

[MCP Java SDK](https://modelcontextprotocol.io/sdk/java/mcp-overview) 提供了模型上下文协议的 Java 实现，通过同步和异步两种通信模式，实现与 AI 模型和工具的标准化交互。

Spring AI 全面拥抱 MCP，通过专用的启动器（Boot Starter）和 MCP Java 注解（Annotation）提供完整支持，让构建能够无缝连接外部系统的复杂 AI 应用变得前所未有的简单。这意味着 Spring 开发者可以参与 MCP 生态的两端——既可以构建消费 MCP 服务端的 AI 应用，也可以创建把基于 Spring 的服务暴露给更广泛 AI 社区的 MCP 服务端。你还可以使用 [Spring Initializer](https://start.spring.io) 引导生成带 MCP 支持的 AI 应用骨架。

## MCP Java SDK 架构 (MCP Java SDK Architecture)

> **提示**：本节概述 [MCP Java SDK 架构](https://modelcontextprotocol.io/sdk/java/mcp-overview)。有关 Spring AI 的 MCP 集成，请参阅下文的 Spring AI MCP 启动器章节。

Java 版 MCP 实现遵循三层架构，通过分离关注点来提升可维护性和灵活性：

![MCP 栈架构](https://docs.spring.io/spring-ai/reference/_images/mcp/mcp-stack.svg)

### 客户端/服务端层（顶层）(Client/Server Layer (Top))

顶层处理主要的应用逻辑和协议操作：

- **McpClient** — 管理客户端操作与服务端连接
- **McpServer** — 处理服务端协议操作与客户端请求
- 这两个组件都利用下层的会话层进行通信管理

### 会话层（中间层）(Session Layer (Middle))

中间层管理通信模式并维护连接状态：

- **McpSession** — 核心会话管理接口
- **McpClientSession** — 客户端专属会话实现
- **McpServerSession** — 服务端专属会话实现

### 传输层（底层）(Transport Layer (Bottom))

底层处理实际的消息传输与序列化：

- **McpTransport** — 管理 JSON-RPC 消息的序列化与反序列化
- 支持多种传输实现（STDIO、HTTP/SSE、Streamable-HTTP 等）
- 为所有更高层通信提供基础

**MCP 客户端 (MCP Client)**

MCP 客户端是模型上下文协议（MCP）架构中的关键组件，负责建立并管理与 MCP 服务端的连接。它实现协议的客户端侧，处理以下内容：

- 协议版本协商，以确保与服务端兼容
- 能力协商，以确定可用特性
- 消息传输与 JSON-RPC 通信
- 工具发现与执行
- 资源访问与管理
- 提示词系统交互
- 可选特性：
  - Roots 管理
  - Sampling 支持
- 同步与异步操作
- 传输选项：
  - 基于 Stdio 的传输，用于基于进程的通信
  - 基于 Java HttpClient 的 SSE 客户端传输
  - 用于响应式 HTTP 流式的 WebFlux SSE 客户端传输

![Java MCP 客户端架构](https://docs.spring.io/spring-ai/reference/_images/mcp/java-mcp-client-architecture.jpg)

**MCP 服务端 (MCP Server)**

MCP 服务端是模型上下文协议（MCP）架构中的基础组件，向客户端提供工具、资源和能力。它实现协议的服务端侧，负责：

- 服务端协议操作实现
  - 工具暴露与发现
  - 基于 URI 的资源管理
  - 提示词模板提供与处理
  - 与客户端的能力协商
  - 结构化日志与通知
- 并发客户端连接管理
- 同步与异步 API 支持
- 传输实现：
  - Stdio、Streamable-HTTP、Stateless Streamable-HTTP、SSE

![Java MCP 服务端架构](https://docs.spring.io/spring-ai/reference/_images/mcp/java-mcp-server-architecture.jpg)

关于使用底层 MCP 客户端/服务端 API 的详细实现指导，请参阅 [MCP Java SDK 文档](https://modelcontextprotocol.io/sdk/java/mcp-overview)。若希望使用 Spring Boot 进行简化配置，请使用下文介绍的 MCP 启动器。

## Spring AI MCP 集成 (Spring AI MCP Integration)

Spring AI 通过以下 Spring Boot 启动器提供 MCP 集成：

### 客户端启动器 (Client Starters)

- `spring-ai-starter-mcp-client` — 核心启动器，提供 `STDIO`、基于 Servlet 的 `Streamable-HTTP`、`Stateless Streamable-HTTP` 以及 `SSE` 支持
- `spring-ai-starter-mcp-client-webflux` — 基于 WebFlux 的 `Streamable-HTTP`、`Stateless Streamable-HTTP` 和 `SSE` 传输实现

详见 [[070 MCP Client Boot Starters|MCP 客户端启动器]]。

### 服务端启动器 (Server Starters)

详见 [[071 MCP Server Boot Starters|MCP 服务端启动器]]。

#### STDIO

| 服务端类型 | 依赖 | 属性 |
| --- | --- | --- |
| [[072 STDIO and SSE MCP Servers]]（标准输入/输出，STDIO） | `spring-ai-starter-mcp-server` | `spring.ai.mcp.server.stdio=true` |

#### WebMVC

| 服务端类型 | 依赖 | 属性 |
| --- | --- | --- |
| [[072 STDIO and SSE MCP Servers]]（SSE WebMVC） | `spring-ai-starter-mcp-server-webmvc` | `spring.ai.mcp.server.protocol=SSE` 或留空 |
| [[073 Streamable-HTTP MCP Servers]]（Streamable-HTTP WebMVC） | `spring-ai-starter-mcp-server-webmvc` | `spring.ai.mcp.server.protocol=STREAMABLE` |
| [[074 Stateless Streamable-HTTP MCP Servers]]（Stateless Streamable-HTTP WebMVC） | `spring-ai-starter-mcp-server-webmvc` | `spring.ai.mcp.server.protocol=STATELESS` |

#### WebFlux（响应式）(WebFlux (Reactive))

| 服务端类型 | 依赖 | 属性 |
| --- | --- | --- |
| [[072 STDIO and SSE MCP Servers]]（SSE WebFlux） | `spring-ai-starter-mcp-server-webflux` | `spring.ai.mcp.server.protocol=SSE` 或留空 |
| [[073 Streamable-HTTP MCP Servers]]（Streamable-HTTP WebFlux） | `spring-ai-starter-mcp-server-webflux` | `spring.ai.mcp.server.protocol=STREAMABLE` |
| [[074 Stateless Streamable-HTTP MCP Servers]]（Stateless Streamable-HTTP WebFlux） | `spring-ai-starter-mcp-server-webflux` | `spring.ai.mcp.server.protocol=STATELESS` |

## Spring AI MCP 注解 (Spring AI MCP Annotations)

除了以编程方式配置 MCP 客户端和服务端之外，Spring AI 还通过 [[076 MCP Annotations|MCP 注解]]模块，为 MCP 服务端和客户端提供基于注解的方法处理机制。这种方式使用 Java 注解构建整洁的声明式编程模型，简化了 MCP 操作的创建与注册。

MCP 注解模块使开发者能够：

- 使用简单的注解创建 MCP 工具、资源和提示词
- 以声明式方式处理客户端侧的通知与请求
- 减少样板代码并提升可维护性
- 为工具参数自动生成 JSON schema
- 访问特殊参数和上下文信息

核心特性包括：

- [[078 MCP Server Annotations|服务端注解]]：`@McpTool`、`@McpResource`、`@McpPrompt`、`@McpComplete`
- [[077 MCP Client Annotations|客户端注解]]：`@McpLogging`、`@McpSampling`、`@McpElicitation`、`@McpProgress`
- [[079 MCP Special Parameters|特殊参数]]：`McpSyncServerExchange`、`McpAsyncServerExchange`、`McpTransportContext`、`McpMeta`
- **自动发现**：注解扫描，支持可配置的包包含/排除
- **Spring Boot 集成**：与 MCP 启动器无缝集成

## 升级到 Spring AI 2.0 (Upgrading to Spring AI 2.0)

从 **Spring AI 2.0** 开始，Spring 专属的 MCP 传输实现（`mcp-spring-webflux` 和 `mcp-spring-webmvc`）不再由 MCP Java SDK 发布，而是移入了 Spring AI 项目本身。这是一项破坏性变更，直接引用这些传输构件（artifact）或类的应用需要更新依赖与导入。

### Maven 依赖 Group ID 变更 (Maven Dependency Group ID Change)

`mcp-spring-webflux` 和 `mcp-spring-webmvc` 构件已从 `io.modelcontextprotocol.sdk` group 迁移到 `org.springframework.ai`。

**变更前（MCP Java SDK < 1.0.x 且 Spring AI < 2.0.x）**

```xml
<dependency>
    <groupId>io.modelcontextprotocol.sdk</groupId>
    <artifactId>mcp-spring-webflux</artifactId>
</dependency>

<dependency>
    <groupId>io.modelcontextprotocol.sdk</groupId>
    <artifactId>mcp-spring-webmvc</artifactId>
</dependency>
```

**变更后（MCP Java SDK >= 1.0.x 且 Spring AI >= 2.0.x）**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>mcp-spring-webflux</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>mcp-spring-webmvc</artifactId>
</dependency>
```

> **注意**：使用 `spring-ai-bom` 或 Spring AI 启动器依赖（`spring-ai-starter-mcp-server-webflux`、`spring-ai-starter-mcp-server-webmvc`、`spring-ai-starter-mcp-client-webflux`）时，**无需显式指定版本**——BOM 会自动管理。

### Java 包迁移 (Java Package Relocation)

所有传输类都已迁移到 `org.springframework.ai` 包下。

**服务端传输类**

| 类 | 旧包（MCP SDK） | 新包（Spring AI） |
| --- | --- | --- |
| `WebFluxSseServerTransportProvider` | `io.modelcontextprotocol.server.transport` | `org.springframework.ai.mcp.server.webflux.transport` |
| `WebFluxStreamableServerTransportProvider` | `io.modelcontextprotocol.server.transport` | `org.springframework.ai.mcp.server.webflux.transport` |
| `WebFluxStatelessServerTransport` | `io.modelcontextprotocol.server.transport` | `org.springframework.ai.mcp.server.webflux.transport` |
| `WebMvcSseServerTransportProvider` | `io.modelcontextprotocol.server.transport` | `org.springframework.ai.mcp.server.webmvc.transport` |
| `WebMvcStreamableServerTransportProvider` | `io.modelcontextprotocol.server.transport` | `org.springframework.ai.mcp.server.webmvc.transport` |
| `WebMvcStatelessServerTransport` | `io.modelcontextprotocol.server.transport` | `org.springframework.ai.mcp.server.webmvc.transport` |

**客户端传输类**

| 类 | 旧包（MCP SDK） | 新包（Spring AI） |
| --- | --- | --- |
| `WebFluxSseClientTransport` | `io.modelcontextprotocol.client.transport` | `org.springframework.ai.mcp.client.webflux.transport` |
| `WebClientStreamableHttpTransport` | `io.modelcontextprotocol.client.transport` | `org.springframework.ai.mcp.client.webflux.transport` |

**导入更新示例**

```java
// Before
import io.modelcontextprotocol.server.transport.WebFluxSseServerTransportProvider;
import io.modelcontextprotocol.server.transport.WebMvcSseServerTransportProvider;
import io.modelcontextprotocol.client.transport.WebFluxSseClientTransport;
import io.modelcontextprotocol.client.transport.WebClientStreamableHttpTransport;

// After
import org.springframework.ai.mcp.server.webflux.transport.WebFluxSseServerTransportProvider;
import org.springframework.ai.mcp.server.webmvc.transport.WebMvcSseServerTransportProvider;
import org.springframework.ai.mcp.client.webflux.transport.WebFluxSseClientTransport;
import org.springframework.ai.mcp.client.webflux.transport.WebClientStreamableHttpTransport;
```

### MCP SDK 版本要求 (MCP SDK Version Requirement)

Spring AI 2.0 要求 **MCP Java SDK 1.0.0**（RC1 或更高版本）。SDK 版本已从 `0.18.x` 提升到 `1.0.x` 发行线。请相应更新 BOM 或显式版本。

### Spring Boot 自动配置用户 (Spring Boot Auto-configuration Users)

如果你**完全依赖** Spring AI 启动器提供的 Spring Boot 自动配置，则**无需**修改任何 Java 代码。自动配置已在内部更新为引用新的包。你只需按上文所述更新 `pom.xml`/`build.gradle` 中的依赖坐标。

## 其他资源 (Additional Resources)

- [[076 MCP Annotations|MCP 注解文档]]
- [[070 MCP Client Boot Starters|MCP 客户端启动器文档]]
- [[071 MCP Server Boot Starters|MCP 服务端启动器文档]]
- [MCP 工具类文档](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-helpers.html)
- [模型上下文协议规范](https://modelcontextprotocol.github.io/specification/)

## 相关笔记

- [[109 Getting Started with MCP]]
- [[070 MCP Client Boot Starters]]
- [[071 MCP Server Boot Starters]]
- [[076 MCP Annotations]]
