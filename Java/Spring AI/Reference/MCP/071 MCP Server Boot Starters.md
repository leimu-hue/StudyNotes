---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-server-boot-starter-docs.html
status: 已完成
---

# MCP 服务端启动器 (MCP Server Boot Starters)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-server-boot-starter-docs.html（Spring AI 2.0.2 Reference）

[模型上下文协议（MCP）服务端](https://modelcontextprotocol.io/docs/learn/server-concepts)是通过标准化协议接口向 AI 应用暴露特定能力的程序。每个服务端都为特定领域提供聚焦的功能。

Spring AI MCP 服务端启动器（MCP Server Boot Starter）为在 Spring Boot 应用中搭建 [MCP 服务端](https://modelcontextprotocol.io/docs/learn/server-concepts)提供自动配置。它们使 MCP 服务端能力与 Spring Boot 的自动配置系统无缝集成。

MCP 服务端启动器提供：

- MCP 服务端组件（包括工具、资源和提示词）的自动配置
- 对多种 MCP 协议版本的支持，包括 STDIO、SSE、Streamable-HTTP 和无状态服务端
- 对同步与异步操作模式的支持
- 多种传输层选项
- 灵活的工具、资源和提示词定义方式
- 变更通知能力
- 基于注解的服务端开发，自动扫描并注册 Bean，详见 [[Java/Spring AI/Reference/MCP/078 MCP Server Annotations|MCP 服务端注解]]

> **警告**：基于 HTTP 的服务端传输（SSE、Streamable-HTTP 和无状态）默认暴露一个**未认证**的 JSON-RPC 端点。这些启动器自身不施加任何认证或授权，因此任何能访问该端点的客户端都可以列出并调用所有已注册的工具、资源和提示词。在把 MCP 服务端暴露到 localhost 之外之前，你必须在其前面设置安全边界。详情参见下文「保护 MCP 服务端」一节。
>
> 这不适用于 `STDIO` 传输，后者在进程内运行，无法通过网络访问。

## MCP 服务端启动器 (MCP Server Boot Starters)

MCP 服务端支持多种协议与传输机制。请使用专用的启动器和正确的 `spring.ai.mcp.server.protocol` 属性来配置你的服务端：

### STDIO

| 服务端类型 | 依赖 | 属性 |
| --- | --- | --- |
| [[Java/Spring AI/Reference/MCP/072 STDIO and SSE MCP Servers]]（标准输入/输出，STDIO） | `spring-ai-starter-mcp-server` | `spring.ai.mcp.server.stdio=true` |

### WebMVC

| 服务端类型 | 依赖 | 属性 |
| --- | --- | --- |
| [[Java/Spring AI/Reference/MCP/072 STDIO and SSE MCP Servers]]（SSE WebMVC）*（自 2.0.0 起已弃用，请改用 STREAMABLE）* | `spring-ai-starter-mcp-server-webmvc` | `spring.ai.mcp.server.protocol=SSE` |
| [[Java/Spring AI/Reference/MCP/073 Streamable-HTTP MCP Servers]]（Streamable-HTTP WebMVC） | `spring-ai-starter-mcp-server-webmvc` | `spring.ai.mcp.server.protocol=STREAMABLE` |
| [[Java/Spring AI/Reference/MCP/074 Stateless Streamable-HTTP MCP Servers]]（无状态 WebMVC） | `spring-ai-starter-mcp-server-webmvc` | `spring.ai.mcp.server.protocol=STATELESS` |

### WebFlux（响应式）(WebFlux (Reactive))

| 服务端类型 | 依赖 | 属性 |
| --- | --- | --- |
| [[Java/Spring AI/Reference/MCP/072 STDIO and SSE MCP Servers]]（SSE WebFlux）*（自 2.0.0 起已弃用，请改用 STREAMABLE）* | `spring-ai-starter-mcp-server-webflux` | `spring.ai.mcp.server.protocol=SSE` |
| [[Java/Spring AI/Reference/MCP/073 Streamable-HTTP MCP Servers]]（Streamable-HTTP WebFlux） | `spring-ai-starter-mcp-server-webflux` | `spring.ai.mcp.server.protocol=STREAMABLE` |
| [[Java/Spring AI/Reference/MCP/074 Stateless Streamable-HTTP MCP Servers]]（无状态 WebFlux） | `spring-ai-starter-mcp-server-webflux` | `spring.ai.mcp.server.protocol=STATELESS` |

## 服务端能力 (Server Capabilities)

根据服务端与传输类型的不同，MCP 服务端可以支持多种能力，例如：

- **工具（Tools）** — 允许服务端暴露可被语言模型调用的工具
- **资源（Resources）** — 提供服务端向客户端暴露资源的标准化方式
- **提示词（Prompts）** — 提供服务端向客户端暴露提示词模板的标准化方式
- **工具类/补全（Utility/Completions）** — 提供服务端为提示词和资源 URI 提供参数自动补全建议的标准化方式
- **工具类/日志（Utility/Logging）** — 提供服务端向客户端发送结构化日志消息的标准化方式
- **工具类/进度（Utility/Progress）** — 通过通知消息对长时间运行操作进行可选的进度跟踪
- **工具类/Ping（Utility/Ping）** — 可选的健康检查机制，供服务端上报自身状态

所有能力默认启用。禁用某项能力会阻止服务端向客户端注册并暴露相应特性。

## 服务端协议 (Server Protocols)

MCP 提供多种协议类型，包括：

- [[Java/Spring AI/Reference/MCP/072 STDIO and SSE MCP Servers|**STDIO**]] — 进程内协议（例如服务端运行在宿主应用内部）。通信通过标准输入和标准输出进行。要启用 `STDIO`，请设置 `spring.ai.mcp.server.stdio=true`。
- [[Java/Spring AI/Reference/MCP/072 STDIO and SSE MCP Servers|**SSE**]] — 服务器发送事件协议，用于实时更新。服务端作为独立进程运行，可以处理多个客户端连接。
- [[Java/Spring AI/Reference/MCP/073 Streamable-HTTP MCP Servers|**Streamable-HTTP**]] — [Streamable HTTP 传输](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#streamable-http)允许 MCP 服务端作为独立进程运行，使用 HTTP POST 和 GET 请求处理多个客户端连接，并可选地使用服务器发送事件（SSE）流式传输多条服务端消息。它取代了 SSE 传输。要启用 `STREAMABLE` 协议，请设置 `spring.ai.mcp.server.protocol=STREAMABLE`。
- [[Java/Spring AI/Reference/MCP/074 Stateless Streamable-HTTP MCP Servers|**Stateless**]] — 无状态 MCP 服务端面向简化部署场景，请求之间不维护会话状态。它们非常适合微服务架构和云原生部署。要启用 `STATELESS` 协议，请设置 `spring.ai.mcp.server.protocol=STATELESS`。

## 保护 MCP 服务端 (Securing the MCP Server)

MCP 服务端传输在设计上有意不涉及认证：自动配置只负责接好端点，并不强制执行认证或授权。与任何其他 Spring Web 端点一样，保护基于 HTTP 的 MCP 服务端（SSE、Streamable-HTTP 或无状态）是你需要在其前面添加的独立安全层的职责——传输本身并不提供该保护。安全库的例子包括 Spring Security 与 [MCP Security](https://github.com/spring-ai-community/mcp-security)。

> **重要**：在默认配置下，MCP 端点（默认 `POST /mcp`）接受所有请求，任何可访问网络的客户端都能在无凭证的情况下枚举并调用你注册的工具、资源和提示词。请把注册某个工具、资源或提示词视为暴露它的决定，并在部署到 localhost 之外前先保护好该端点。

## 同步/异步服务端 API 选项 (Sync/Async Server API Options)

MCP 服务端 API 支持命令式（即同步）和响应式（例如异步）两种编程模型。

- **同步服务端（Synchronous Server）** — 默认的服务端类型，使用 `McpSyncServer` 实现。它面向应用中直接的请求-响应模式。要启用该服务端类型，请在配置中设置 `spring.ai.mcp.server.type=SYNC`。启用后，它会自动处理同步工具规格的配置。

> **注意**：`SYNC` 服务端只会注册同步的 MCP 注解方法，异步方法将被忽略。

- **异步服务端（Asynchronous Server）** — 异步服务端实现使用 `McpAsyncServer`，针对非阻塞操作进行了优化。要启用该服务端类型，请为应用配置 `spring.ai.mcp.server.type=ASYNC`。该服务端类型会自动配置带内置 Project Reactor 支持的异步工具规格。

> **注意**：`ASYNC` 服务端只会注册异步的 MCP 注解方法，同步方法将被忽略。

## MCP 服务端注解 (MCP Server Annotations)

MCP 服务端启动器为基于注解的服务端开发提供完整支持，让你使用声明式 Java 注解而非手动配置来创建 MCP 服务端。

### 关键注解 (Key Annotations)

- **[[Java/Spring AI/Reference/MCP/078 MCP Server Annotations|@McpTool]]** — 将方法标记为 MCP 工具，并自动生成 JSON schema
- **[[Java/Spring AI/Reference/MCP/078 MCP Server Annotations|@McpResource]]** — 通过 URI 模板提供对资源的访问
- **[[Java/Spring AI/Reference/MCP/078 MCP Server Annotations|@McpPrompt]]** — 为 AI 交互生成提示词消息
- **[[Java/Spring AI/Reference/MCP/078 MCP Server Annotations|@McpComplete]]** — 为提示词提供自动补全功能

### 特殊参数 (Special Parameters)

注解系统支持提供附加上下文的特殊参数类型，详见 [[Java/Spring AI/Reference/MCP/079 MCP Special Parameters|MCP 特殊参数]]：

- **`McpMeta`** — 访问来自 MCP 请求的元数据
- **`@McpProgressToken`** — 接收长时间运行操作的进度 token
- **`McpSyncServerExchange`/`McpAsyncServerExchange`** — 用于高级操作的完整服务端上下文
- **`McpTransportContext`** — 用于无状态操作的轻量级上下文
- **`CallToolRequest`** — 为灵活工具提供动态 schema 支持

### 简单示例 (Simple Example)

```java
@Component
public class CalculatorTools {

    @McpTool(name = "add", description = "Add two numbers together")
    public int add(
            @McpToolParam(description = "First number", required = true) int a,
            @McpToolParam(description = "Second number", required = true) int b) {
        return a + b;
    }

    @McpResource(uri = "config://{key}", name = "Configuration")
    public String getConfig(String key) {
        return configData.get(key);
    }
}
```

### 向 McpTransportContext 添加数据 (Adding data to McpTransportContext)

默认情况下，`McpTransportContext` 是空的（`McpTransportContext.EMPTY`）。这是有意设计，以保持 MCP 服务端与传输方式无关。

如果你需要在工具中获取传输相关的元数据（例如 HTTP 头、远端主机等），请在传输提供者上配置 `TransportContextExtractor`。

对于 WebMVC：

```java
@Bean
public WebMvcStreamableServerTransportProvider transport() {
    return WebMvcStreamableServerTransportProvider.builder()
        .contextExtractor(serverRequest -> {
            String authorization = serverRequest.headers().firstHeader("Authorization");
            return McpTransportContext.create(Map.of("authorization", authorization));
        })
        .build();
}
```

对于 WebFlux（响应式）：

```java
@Bean
public WebFluxStreamableServerTransportProvider transport() {
    return WebFluxStreamableServerTransportProvider.builder()
        .contextExtractor(serverRequest -> {
            String authorization = serverRequest.headers().firstHeader("Authorization");
            return McpTransportContext.create(Map.of("authorization", authorization));
        })
        .build();
}
```

配置完成后，即可在工具中通过 `McpSyncRequestContext`（或 `McpAsyncRequestContext`）访问该上下文。

```java
@McpTool
public String accessProtectedResource(McpSyncRequestContext requestContext) {
    McpTransportContext context = requestContext.transportContext();
    String authorization = (String) context.get("authorization");

    return "Successfully accessed protected resource.";
}
```

### 自动配置 (Auto-Configuration)

在 Spring Boot 自动配置下，带注解的 Bean 会被自动检测并注册：

```java
@SpringBootApplication
public class McpServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(McpServerApplication.class, args);
    }
}
```

自动配置将：

1. 扫描带有 MCP 注解的 Bean
2. 创建相应的规格（specification）
3. 将它们注册到 MCP 服务端
4. 根据配置同时处理同步和异步实现

### 配置属性 (Configuration Properties)

配置服务端注解扫描器：

```yaml
spring:
  ai:
    mcp:
      server:
        type: SYNC  # or ASYNC
        annotation-scanner:
          enabled: true
```

### 其他资源 (Additional Resources)

- [[Java/Spring AI/Reference/MCP/078 MCP Server Annotations|服务端注解参考]] — 服务端注解的完整指南
- [[Java/Spring AI/Reference/MCP/079 MCP Special Parameters|特殊参数]] — 高级参数注入
- [[Java/Spring AI/Reference/MCP/080 MCP Annotations Examples|示例]] — 完整的示例与用例

## 示例应用 (Example Applications)

- [Weather Server (SSE WebFlux)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/weather/starter-webflux-server) — 使用 WebFlux 传输的 Spring AI MCP 服务端启动器示例
- [Weather Server (STDIO)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/weather/starter-stdio-server) — 使用 STDIO 传输的 Spring AI MCP 服务端启动器示例
- [Weather Server Manual Configuration](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/weather/manual-webflux-server) — 不使用自动配置、而是使用 Java SDK 手动配置服务端的 Spring AI MCP 服务端启动器示例
- Streamable-HTTP WebFlux/WebMVC 示例 — TODO
- 无状态 WebFlux/WebMVC 示例 — TODO

## 其他资源 (Additional Resources)

- [[Java/Spring AI/Reference/MCP/078 MCP Server Annotations|MCP 服务端注解]] — 使用注解进行声明式服务端开发
- [[Java/Spring AI/Reference/MCP/079 MCP Special Parameters|特殊参数]] — 高级参数注入与上下文访问
- [[Java/Spring AI/Reference/MCP/080 MCP Annotations Examples|MCP 注解示例]] — 完整的示例与用例
- [Spring AI 文档](https://docs.spring.io/spring-ai/reference/)
- [模型上下文协议规范](https://modelcontextprotocol.io/specification)
- [Spring Boot 自动配置](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.developing-auto-configuration)

## 相关笔记

- [[Java/Spring AI/Reference/MCP/069 MCP Overview]]
- [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters]]
- [[Java/Spring AI/Reference/MCP/078 MCP Server Annotations]]
- [[Java/Spring AI/Reference/MCP/075 MCP Security]]
