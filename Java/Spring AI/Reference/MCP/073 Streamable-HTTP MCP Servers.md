---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-streamable-http-server-boot-starter-docs.html
status: 已完成
---

# Streamable-HTTP MCP 服务端 (Streamable-HTTP MCP Servers)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-streamable-http-server-boot-starter-docs.html（Spring AI 2.0.2 Reference）

[Streamable HTTP 传输](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#streamable-http)允许 MCP 服务端作为独立进程运行，使用 HTTP POST 和 GET 请求处理多个客户端连接，并可选地使用服务器发送事件（SSE）流式传输多条服务端消息。它取代了 SSE 传输。

这些服务端随规范版本 [2025-03-26](https://modelcontextprotocol.io/specification/2025-03-26) 引入，非常适合需要就工具、资源或提示词的动态变更通知客户端的应用。

> **提示**：设置 `spring.ai.mcp.server.protocol=STREAMABLE` 属性。

> **提示**：使用 [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters|Streamable-HTTP 客户端]]连接 Streamable-HTTP 服务端。

## Streamable-HTTP WebMVC 服务端 (Streamable-HTTP WebMVC Server)

使用 `spring-ai-starter-mcp-server-webmvc` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

并将 `spring.ai.mcp.server.protocol` 属性设为 `STREAMABLE`。

- 通过 Spring MVC Streamable 传输提供完整的 MCP 服务端能力
- 支持工具、资源、提示词、补全、日志、进度、ping、根变更等能力
- 持久连接管理

## Streamable-HTTP WebFlux 服务端 (Streamable-HTTP WebFlux Server)

使用 `spring-ai-starter-mcp-server-webflux` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webflux</artifactId>
</dependency>
```

并将 `spring.ai.mcp.server.protocol` 属性设为 `STREAMABLE`。

- 使用 WebFlux Streamable 传输的响应式 MCP 服务端
- 支持工具、资源、提示词、补全、日志、进度、ping、根变更等能力
- 非阻塞的持久连接管理

## 配置属性 (Configuration Properties)

### 通用属性 (Common Properties)

所有通用属性都以 `spring.ai.mcp.server` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `enabled` | 启用/禁用 streamable MCP 服务端 | `true` |
| `protocol` | MCP 服务端协议 | 必须设为 `STREAMABLE` 才能启用 streamable 服务端 |
| `tool-callback-converter` | 启用/禁用把 Spring AI `ToolCallback` 转换为 MCP 工具规格 | `true` |
| `name` | 用于标识的服务端名称 | `mcp-server` |
| `version` | 服务端版本 | `1.0.0` |
| `instructions` | 用于客户端交互的可选指令 | `null` |
| `type` | 服务端类型（SYNC/ASYNC） | `SYNC` |
| `capabilities.resource` | 启用/禁用资源能力 | `true` |
| `capabilities.tool` | 启用/禁用工具能力 | `true` |
| `capabilities.prompt` | 启用/禁用提示词能力 | `true` |
| `capabilities.completion` | 启用/禁用补全能力 | `true` |
| `resource-change-notification` | 启用资源变更通知 | `true` |
| `prompt-change-notification` | 启用提示词变更通知 | `true` |
| `tool-change-notification` | 启用工具变更通知 | `true` |
| `expose-mcp-client-tools` | 是否把下游 MCP 工具（由 MCP 客户端提供）重新暴露为本 MCP 服务端的工具 | `false` |
| `tool-response-mime-type` | 按工具名指定响应 MIME 类型 | `-` |
| `request-timeout` | 请求超时时长 | `20 seconds` |

### MCP 注解属性 (MCP Annotations Properties)

MCP 服务端注解（MCP Server Annotations）提供了使用 Java 注解以声明式方式实现 MCP 服务端处理器的能力。

服务端 mcp-annotations 属性以 `spring.ai.mcp.server.annotation-scanner` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `enabled` | 启用/禁用 MCP 服务端注解自动扫描 | `true` |

### Streamable-HTTP 属性 (Streamable-HTTP Properties)

所有 streamable-HTTP 属性都以 `spring.ai.mcp.server.streamable-http` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `mcp-endpoint` | 自定义 MCP 端点路径 | `/mcp` |
| `keep-alive-interval` | 连接保活间隔 | `null`（禁用） |
| `disallow-delete` | 禁止删除操作 | `false` |

## 特性与能力 (Features and Capabilities)

MCP 服务端支持四种主要能力类型，可分别启用或禁用：

- **工具（Tools）** — 使用 `spring.ai.mcp.server.capabilities.tool=true|false` 启用/禁用工具能力
- **资源（Resources）** — 使用 `spring.ai.mcp.server.capabilities.resource=true|false` 启用/禁用资源能力
- **提示词（Prompts）** — 使用 `spring.ai.mcp.server.capabilities.prompt=true|false` 启用/禁用提示词能力
- **补全（Completions）** — 使用 `spring.ai.mcp.server.capabilities.completion=true|false` 启用/禁用补全能力

所有能力默认启用。禁用某项能力会阻止服务端向客户端注册并暴露相应特性。

MCP 服务端启动器允许服务端向客户端暴露工具、资源和提示词。它会根据服务端类型，自动把注册为 Spring Bean 的自定义能力处理器转换为同步/异步规格：

### [工具 (Tools)](https://modelcontextprotocol.io/specification/2025-03-26/server/tools)

允许服务端暴露可被语言模型调用的工具。MCP 服务端启动器提供：

- 变更通知支持
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|Spring AI 工具]]会根据服务端类型自动转换为同步/异步规格
- 通过 Spring Bean 自动配置工具规格：

```java
@Bean
public ToolCallbackProvider myTools(...) {
    List<ToolCallback> tools = ...
    return ToolCallbackProvider.from(tools);
}
```

或使用底层 API：

```java
@Bean
public List<McpServerFeatures.SyncToolSpecification> myTools(...) {
    List<McpServerFeatures.SyncToolSpecification> tools = ...
    return tools;
}
```

自动配置会自动从以下来源检测并注册所有工具回调：

- 单个 `ToolCallback` Bean
- `ToolCallback` Bean 列表
- `ToolCallbackProvider` Bean

工具会按名称去重，每个工具名以第一次出现的为准。

> **提示**：你可以通过把 `tool-callback-converter` 设为 `false` 来禁用对所有工具回调的自动检测与注册。

#### 工具上下文支持 (Tool Context Support)

支持 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|ToolContext]]，从而可以把上下文信息传入工具调用。它包含一个位于 `exchange` 键下的 `McpSyncServerExchange` 实例，可通过 `McpToolUtils.getMcpExchange(toolContext)` 访问。参见这个[示例](https://github.com/spring-projects/spring-ai-examples/blob/3fab8483b8deddc241b1e16b8b049616604b7767/model-context-protocol/sampling/mcp-weather-webmvc-server/src/main/java/org/springframework/ai/mcp/sample/server/WeatherService.java#L59-L126)，其中演示了 `exchange.loggingNotification(...)` 和 `exchange.createMessage(...)` 的用法。

### [资源 (Resources)](https://modelcontextprotocol.io/specification/2025-03-26/server/resources/)

提供服务端向客户端暴露资源的标准化方式。

- 静态和动态资源规格
- 可选的变更通知
- 支持资源模板
- 同步/异步资源规格之间的自动转换
- 通过 Spring Bean 自动配置资源规格：

```java
@Bean
public List<McpServerFeatures.SyncResourceSpecification> myResources(...) {
    var systemInfoResource = McpSchema.Resource.builder(...);
    var resourceSpecification = new McpServerFeatures.SyncResourceSpecification(systemInfoResource, (exchange, request) -> {
        try {
            var systemInfo = Map.of(...);
            String jsonContent = new JsonMapper().writeValueAsString(systemInfo);
            return McpSchema.ReadResourceResult.builder(
                    List.of(McpSchema.TextResourceContents.builder(request.uri(), jsonContent).mimeType("application/json").build())).build();
        }
        catch (Exception e) {
            throw new RuntimeException("Failed to generate system info", e);
        }
    });

    return List.of(resourceSpecification);
}
```

### [提示词 (Prompts)](https://modelcontextprotocol.io/specification/2025-03-26/server/prompts/)

提供服务端向客户端暴露提示词模板的标准化方式。

- 变更通知支持
- 模板版本管理
- 同步/异步提示词规格之间的自动转换
- 通过 Spring Bean 自动配置提示词规格：

```java
@Bean
public List<McpServerFeatures.SyncPromptSpecification> myPrompts() {
    var prompt = McpSchema.Prompt.builder("greeting").description("A friendly greeting prompt")
        .arguments(List.of(McpSchema.PromptArgument.builder("name").title("The name to greet").required(true).build())).build();

    var promptSpecification = new McpServerFeatures.SyncPromptSpecification(prompt, (exchange, getPromptRequest) -> {
        String nameArgument = (String) getPromptRequest.arguments().get("name");
        if (nameArgument == null) { nameArgument = "friend"; }
        var userMessage = PromptMessage.builder(Role.USER, TextContent.builder("Hello " + nameArgument + "! How can I assist you today?").build()).build();
        return GetPromptResult.builder(List.of(userMessage)).description("A personalized greeting message").build();
    });

    return List.of(promptSpecification);
}
```

### [补全 (Completions)](https://modelcontextprotocol.io/specification/2025-03-26/server/utilities/completion/)

提供服务端向客户端暴露补全能力的标准化方式。

- 同时支持同步和异步补全规格
- 通过 Spring Bean 自动注册：

```java
@Bean
public List<McpServerFeatures.SyncCompletionSpecification> myCompletions() {
    var completion = new McpServerFeatures.SyncCompletionSpecification(
        McpSchema.PromptReference.builder( "code-completion").title("Provides code completion suggestions").build(),
        (exchange, request) -> {
            // Implementation that returns completion suggestions
            return new McpSchema.CompleteResult(List.of("python", "pytorch", "pyside"), 10, true);
        }
    );

    return List.of(completion);
}
```

### [日志 (Logging)](https://modelcontextprotocol.io/specification/2025-03-26/server/utilities/logging/)

提供服务端向客户端发送结构化日志消息的标准化方式。在工具、资源、提示词或补全调用处理器内部，使用所提供的 `McpSyncServerExchange`/`McpAsyncServerExchange` `exchange` 对象发送日志消息：

```java
(exchange, request) -> {
        exchange.loggingNotification(LoggingMessageNotification.builder(LoggingLevel.INFO, "This is a test log message")
            .logger("test-logger")
            .build());
}
```

在 MCP 客户端上，你可以注册 [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters|日志消费者]]来处理这些消息：

```java
mcpClientSpec.loggingConsumer((McpSchema.LoggingMessageNotification log) -> {
    // Handle log messages
});
```

### [进度 (Progress)](https://modelcontextprotocol.io/specification/2025-03-26/basic/utilities/progress)

提供服务端向客户端发送进度更新的标准化方式。在工具、资源、提示词或补全调用处理器内部，使用所提供的 `McpSyncServerExchange`/`McpAsyncServerExchange` `exchange` 对象发送进度通知：

```java
(exchange, request) -> {
        exchange.progressNotification(ProgressNotification.builder("test-progress-token", 0.25)
            .total(1.0)
            .message("tool call in progress")
            .build());
}
```

MCP 客户端可以接收进度通知并相应地更新其 UI，为此需要注册一个进度消费者。

```java
mcpClientSpec.progressConsumer((McpSchema.ProgressNotification progress) -> {
    // Handle progress notifications
});
```

### [根列表变更 (Root List Changes)](https://modelcontextprotocol.io/specification/2025-03-26/client/roots#root-list-changes)

当 roots 发生变化时，支持 `listChanged` 的客户端会发送根变更通知。

- 支持监控根变更
- 为响应式应用自动转换为异步消费者
- 可通过 Spring Bean 进行可选注册

```java
@Bean
public BiConsumer<McpSyncServerExchange, List<McpSchema.Root>> rootsChangeHandler() {
    return (exchange, roots) -> {
        logger.info("Registering root resources: {}", roots);
    };
}
```

### [Ping](https://modelcontextprotocol.io/specification/2025-03-26/basic/utilities/ping/)

Ping 机制用于服务端验证其客户端是否仍然存活。在工具、资源、提示词或补全调用处理器内部，使用所提供的 `McpSyncServerExchange`/`McpAsyncServerExchange` `exchange` 对象发送 ping 消息：

```java
(exchange, request) -> {
        exchange.ping();
}
```

### 保活 (Keep Alive)

服务端可以选择性地定期向已连接的客户端发送 ping，以验证连接健康状态。

默认情况下保活是禁用的。要启用保活，请在配置中设置 `keep-alive-interval` 属性：

```yaml
spring:
  ai:
    mcp:
      server:
        streamable-http:
          keep-alive-interval: 30s
```

> **注意**：目前对于 streamable-http 服务端，保活机制仅适用于[监听来自服务端的消息（SSE）](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#listening-for-messages-from-the-server)连接。

## 使用示例 (Usage Examples)

### Streamable HTTP 服务端配置 (Streamable HTTP Server Configuration)

```yaml
# Using spring-ai-starter-mcp-server-streamable-webmvc
spring:
  ai:
    mcp:
      server:
        protocol: STREAMABLE
        name: streamable-mcp-server
        version: 1.0.0
        type: SYNC
        instructions: "This streamable server provides real-time notifications"
        resource-change-notification: true
        tool-change-notification: true
        prompt-change-notification: true
        streamable-http:
          mcp-endpoint: /api/mcp
          keep-alive-interval: 30s
```

### 创建带 MCP 服务端的 Spring Boot 应用 (Creating a Spring Boot Application with MCP Server)

```java
@Service
public class WeatherService {

    @Tool(description = "Get weather information by city name")
    public String getWeather(String cityName) {
        // Implementation
    }
}

@SpringBootApplication
public class McpServerApplication {

    private static final Logger logger = LoggerFactory.getLogger(McpServerApplication.class);

    public static void main(String[] args) {
        SpringApplication.run(McpServerApplication.class, args);
    }

	@Bean
	public ToolCallbackProvider weatherTools(WeatherService weatherService) {
		return MethodToolCallbackProvider.builder().toolObjects(weatherService).build();
	}
}
```

自动配置会把工具回调自动注册为 MCP 工具。你可以有多个产生 `ToolCallback` 的 Bean，自动配置会把它们合并起来。

## 相关笔记

- [[Java/Spring AI/Reference/MCP/071 MCP Server Boot Starters]]
- [[Java/Spring AI/Reference/MCP/072 STDIO and SSE MCP Servers]]
- [[Java/Spring AI/Reference/MCP/074 Stateless Streamable-HTTP MCP Servers]]
- [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters]]
