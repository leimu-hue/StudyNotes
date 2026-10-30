---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-overview.html
status: 已完成
---

# MCP 注解 (MCP Annotations)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-overview.html（Spring AI 2.0.2 Reference）

Spring AI MCP 注解模块为 Java 中的[模型上下文协议（MCP）](https://github.com/modelcontextprotocol/spec)服务端和客户端提供基于注解的方法处理机制。它通过整洁的声明式方式、使用 Java 注解，简化了 MCP 服务端方法与客户端处理器的创建和注册。

MCP 注解让开发者能够使用声明式注解创建并注册 MCP 操作处理器。这种方式减少了样板代码并提升了可维护性，从而简化 MCP 服务端与客户端功能的实现。

该库构建在 [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) 之上，为实现 MCP 服务端与客户端提供更高层次的、基于注解的编程模型。

## 架构 (Architecture)

MCP 注解模块由以下部分组成：

### 服务端注解 (Server Annotations)

对于 MCP 服务端，提供以下注解：

- `@McpTool` — 实现 MCP 工具，并自动生成 JSON schema
- `@McpResource` — 通过 URI 模板提供对资源的访问
- `@McpPrompt` — 生成提示词消息
- `@McpComplete` — 提供自动补全功能

### 客户端注解 (Client Annotations)

对于 MCP 客户端，提供以下注解：

- `@McpLogging` — 处理日志消息通知
- `@McpSampling` — 处理采样请求
- `@McpElicitation` — 处理用于收集补充信息的 elicitation 请求
- `@McpProgress` — 处理长时间运行操作期间的进度通知
- `@McpToolListChanged` — 处理工具列表变更通知
- `@McpResourceListChanged` — 处理资源列表变更通知
- `@McpPromptListChanged` — 处理提示词列表变更通知

### 特殊参数与注解 (Special Parameters and Annotations)

- `McpSyncRequestContext` — 用于同步操作的特殊参数类型，提供访问 MCP 请求上下文的统一接口，包括原始请求、服务端 exchange（用于有状态操作）、传输上下文（用于无状态操作），以及用于日志、进度、采样、elicitation 和 roots 访问的便捷方法。该参数会被自动注入，并从 JSON schema 生成中排除。**支持于 Complete、Prompt、Resource 和 Tool 方法。**
- `McpAsyncRequestContext` — 用于异步操作的特殊参数类型，提供与 `McpSyncRequestContext` 相同的统一接口，但返回类型为响应式（基于 Mono）。该参数会被自动注入，并从 JSON schema 生成中排除。**支持于 Complete、Prompt、Resource 和 Tool 方法。**
- `McpTransportContext` — 用于无状态操作的特殊参数类型，提供对传输级上下文的轻量访问，不具备完整的服务端 exchange 功能。该参数会被自动注入，并从 JSON schema 生成中排除
- `@McpProgressToken` — 标记方法参数以接收请求中的进度 token。该参数会被自动注入，并从生成的 JSON schema 中排除。**注意**：使用 `McpSyncRequestContext` 或 `McpAsyncRequestContext` 时，可以通过 `ctx.request().progressToken()` 访问进度 token，而不必使用该注解。
- `McpMeta` — 特殊参数类型，提供对 MCP 请求、通知和结果中元数据的访问。该参数会被自动注入，并从参数数量限制与 JSON schema 生成中排除。**注意**：使用 `McpSyncRequestContext` 或 `McpAsyncRequestContext` 时，可通过 `ctx.requestMeta()` 获取元数据。
- `MetaProvider` — 需要实现的接口，用于为工具、提示词和资源声明提供 `_meta` 字段数据。通过 `@McpTool`、`@McpPrompt` 和 `@McpResource` 的 `metaProvider` 属性引用。

## 入门 (Getting Started)

### 依赖 (Dependencies)

在项目中添加 MCP 注解依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-mcp-annotations</artifactId>
</dependency>
```

当你使用任何 MCP 启动器时，MCP 注解会被自动包含：

- `spring-ai-starter-mcp-client`
- `spring-ai-starter-mcp-client-webflux`
- `spring-ai-starter-mcp-server`
- `spring-ai-starter-mcp-server-webflux`
- `spring-ai-starter-mcp-server-webmvc`

### 配置 (Configuration)

使用 MCP 启动器时，注解扫描默认启用。你可以通过以下属性配置扫描行为：

#### 客户端注解扫描器 (Client Annotation Scanner)

```yaml
spring:
  ai:
    mcp:
      client:
        annotation-scanner:
          enabled: true  # Enable/disable annotation scanning
```

#### 服务端注解扫描器 (Server Annotation Scanner)

```yaml
spring:
  ai:
    mcp:
      server:
        annotation-scanner:
          enabled: true  # Enable/disable annotation scanning
```

## 快速示例 (Quick Example)

下面是一个使用 MCP 注解创建计算器工具的简单示例：

```java
@Component
public class CalculatorTools {

    @McpTool(name = "add", description = "Add two numbers together")
    public int add(
            @McpToolParam(description = "First number", required = true) int a,
            @McpToolParam(description = "Second number", required = true) int b) {
        return a + b;
    }

    @McpTool(name = "multiply", description = "Multiply two numbers")
    public double multiply(
            @McpToolParam(description = "First number", required = true) double x,
            @McpToolParam(description = "Second number", required = true) double y) {
        return x * y;
    }
}
```

以及一个处理日志的简单客户端处理器：

```java
@Component
public class LoggingHandler {

    @McpLogging(clients = "my-server")
    public void handleLoggingMessage(LoggingMessageNotification notification) {
        System.out.println("Received log: " + notification.level() + 
                          " - " + notification.data());
    }
}
```

在 Spring Boot 自动配置下，这些带注解的 Bean 会被自动检测，并注册到 MCP 服务端或客户端。

## 文档 (Documentation)

- [[Java/Spring AI/Reference/MCP/077 MCP Client Annotations|客户端注解]] — 客户端侧注解的详细指南
- [[Java/Spring AI/Reference/MCP/078 MCP Server Annotations|服务端注解]] — 服务端侧注解的详细指南
- [[Java/Spring AI/Reference/MCP/079 MCP Special Parameters|特殊参数]] — 特殊参数类型指南
- [[Java/Spring AI/Reference/MCP/080 MCP Annotations Examples|示例]] — 完整的示例与用例

## 其他资源 (Additional Resources)

- [[Java/Spring AI/Reference/MCP/069 MCP Overview|MCP 概览]]
- [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters|MCP 客户端启动器]]
- [[Java/Spring AI/Reference/MCP/071 MCP Server Boot Starters|MCP 服务端启动器]]
- [模型上下文协议规范](https://modelcontextprotocol.github.io/specification/)

## 相关笔记

- [[Java/Spring AI/Reference/MCP/078 MCP Server Annotations]]
- [[Java/Spring AI/Reference/MCP/077 MCP Client Annotations]]
- [[Java/Spring AI/Reference/MCP/079 MCP Special Parameters]]
- [[Java/Spring AI/Reference/MCP/080 MCP Annotations Examples]]
