---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-stateless-server-boot-starter-docs.html
status: 已完成
---

# 无状态 Streamable-HTTP MCP 服务端 (Stateless Streamable-HTTP MCP Servers)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-stateless-server-boot-starter-docs.html（Spring AI 2.0.2 Reference）

无状态 Streamable-HTTP MCP 服务端面向简化部署场景，请求之间不维护会话状态。这类服务端非常适合微服务架构和云原生部署。

> **提示**：设置 `spring.ai.mcp.server.protocol=STATELESS` 属性。

> **提示**：使用 [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters|Streamable-HTTP 客户端]]连接无状态服务端。

> **注意**：无状态服务端不支持向 MCP 客户端发送消息请求（例如 elicitation、sampling、ping）。

## 无状态 WebMVC 服务端 (Stateless WebMVC Server)

使用 `spring-ai-starter-mcp-server-webmvc` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

并将 `spring.ai.mcp.server.protocol` 属性设为 `STATELESS`。

```none
spring.ai.mcp.server.protocol=STATELESS
```

- 使用 Spring MVC 传输的无状态运行
- 无会话状态管理
- 简化的部署模型
- 针对云原生环境优化

## 无状态 WebFlux 服务端 (Stateless WebFlux Server)

使用 `spring-ai-starter-mcp-server-webflux` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webflux</artifactId>
</dependency>
```

并将 `spring.ai.mcp.server.protocol` 属性设为 `STATELESS`。

- 使用 WebFlux 传输的响应式无状态运行
- 无会话状态管理
- 非阻塞的请求处理
- 针对高吞吐场景优化

## 配置属性 (Configuration Properties)

### 通用属性 (Common Properties)

所有通用属性都以 `spring.ai.mcp.server` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `enabled` | 启用/禁用无状态 MCP 服务端 | `true` |
| `protocol` | MCP 服务端协议 | 必须设为 `STATELESS` 才能启用无状态服务端 |
| `tool-callback-converter` | 启用/禁用把 Spring AI `ToolCallback` 转换为 MCP 工具规格 | `true` |
| `name` | 用于标识的服务端名称 | `mcp-server` |
| `version` | 服务端版本 | `1.0.0` |
| `instructions` | 用于客户端交互的可选指令 | `null` |
| `type` | 服务端类型（SYNC/ASYNC） | `SYNC` |
| `capabilities.resource` | 启用/禁用资源能力 | `true` |
| `capabilities.tool` | 启用/禁用工具能力 | `true` |
| `capabilities.prompt` | 启用/禁用提示词能力 | `true` |
| `capabilities.completion` | 启用/禁用补全能力 | `true` |
| `expose-mcp-client-tools` | 是否把下游 MCP 工具（由 MCP 客户端提供）重新暴露为本 MCP 服务端的工具 | `false` |
| `tool-response-mime-type` | 按工具名指定响应 MIME 类型 | `-` |
| `request-timeout` | 请求超时时长 | `20 seconds` |

### MCP 注解属性 (MCP Annotations Properties)

MCP 服务端注解（MCP Server Annotations）提供了使用 Java 注解以声明式方式实现 MCP 服务端处理器的能力。

服务端 mcp-annotations 属性以 `spring.ai.mcp.server.annotation-scanner` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `enabled` | 启用/禁用 MCP 服务端注解自动扫描 | `true` |

### 无状态连接属性 (Stateless Connection Properties)

所有连接属性都以 `spring.ai.mcp.server.stateless` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `mcp-endpoint` | 自定义 MCP 端点路径 | `/mcp` |
| `disallow-delete` | 禁止删除操作 | `false` |

## 特性与能力 (Features and Capabilities)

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
public List<McpStatelessServerFeatures.SyncToolSpecification> myTools(...) {
    List<McpStatelessServerFeatures.SyncToolSpecification> tools = ...
    return tools;
}
```

自动配置会自动从以下来源检测并注册所有工具回调：

- 单个 `ToolCallback` Bean
- `ToolCallback` Bean 列表
- `ToolCallbackProvider` Bean

工具会按名称去重，每个工具名以第一次出现的为准。

> **提示**：你可以通过把 `tool-callback-converter` 设为 `false` 来禁用对所有工具回调的自动检测与注册。

> **注意**：工具上下文支持（Tool Context Support）不适用于无状态服务端。

### [资源 (Resources)](https://modelcontextprotocol.io/specification/2025-03-26/server/resources/)

提供服务端向客户端暴露资源的标准化方式。

- 静态和动态资源规格
- 可选的变更通知
- 支持资源模板
- 同步/异步资源规格之间的自动转换
- 通过 Spring Bean 自动配置资源规格：

```java
@Bean
public List<McpStatelessServerFeatures.SyncResourceSpecification> myResources(...) {
    var systemInfoResource = McpSchema.Resource.builder(...);
    var resourceSpecification = new McpStatelessServerFeatures.SyncResourceSpecification(systemInfoResource, (context, request) -> {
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
public List<McpStatelessServerFeatures.SyncPromptSpecification> myPrompts() {
    var prompt = McpSchema.Prompt.builder("greeting").description("A friendly greeting prompt")
        .arguments(List.of(McpSchema.PromptArgument.builder("name").description("The name to greet").required(true).build())).build();

    var promptSpecification = new McpStatelessServerFeatures.SyncPromptSpecification(prompt, (context, getPromptRequest) -> {
        String nameArgument = (String) getPromptRequest.arguments().get("name");
        if (nameArgument == null) { nameArgument = "friend"; }
        var userMessage = PromptMessage.builder(Role.USER, TextContent.builder("Hello " + nameArgument + "! How can I assist you today?").build()).build();
        return GetPromptResult.builder(List.of(userMessage)).description("A personalized greeting message").build();
    });

    return List.of(promptSpecification);
}
```

### [补全 (Completion)](https://modelcontextprotocol.io/specification/2025-03-26/server/utilities/completion/)

提供服务端向客户端暴露补全能力的标准化方式。

- 同时支持同步和异步补全规格
- 通过 Spring Bean 自动注册：

```java
@Bean
public List<McpStatelessServerFeatures.SyncCompletionSpecification> myCompletions() {
    var completion = new McpStatelessServerFeatures.SyncCompletionSpecification(
        McpSchema.PromptReference.builder("code-completion").title("Provides code completion suggestions").build(),
        (exchange, request) -> {
            // Implementation that returns completion suggestions
            return new McpSchema.CompleteResult(List.of("python", "pytorch", "pyside"), 10, true);
        }
    );

    return List.of(completion);
}
```

## 使用示例 (Usage Examples)

### 无状态服务端配置 (Stateless Server Configuration)

```yaml
spring:
  ai:
    mcp:
      server:
        protocol: STATELESS
        name: stateless-mcp-server
        version: 1.0.0
        type: ASYNC
        instructions: "This stateless server is optimized for cloud deployments"
        streamable-http:          
          mcp-endpoint: /api/mcp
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
- [[Java/Spring AI/Reference/MCP/073 Streamable-HTTP MCP Servers]]
- [[Java/Spring AI/Reference/MCP/072 STDIO and SSE MCP Servers]]
- [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters]]
