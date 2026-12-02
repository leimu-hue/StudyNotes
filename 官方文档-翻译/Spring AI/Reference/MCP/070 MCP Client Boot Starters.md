---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html
status: 已完成
---

# MCP 客户端启动器 (MCP Client Boot Starters)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **Modern 连接 (Modern Connections)**：连接可使用 2026-07-28（“modern”）协议修订版，相关属性：`spring.ai.mcp.client.streamable-http.connections.[name].protocol`、`client-scope`、`listen`，以及 `spring.ai.mcp.client.modern.call-timeout`、`spring.ai.mcp.client.modern.unreachable-cool-down`、`spring.ai.mcp.client.request-timeout`。
> - modern 客户端创建时不联系服务端，因此 `spring.ai.mcp.client.initialized` 不适用；除非连接设置了 `listen=true`，启动时不会向 modern 服务端发送任何内容。
> - 2.1 为 modern MCP 连接新增**异步客户端类型**（`spring.ai.mcp.client.type=ASYNC`，适用于非阻塞的响应式应用；默认仍为 `SYNC`）。

Spring AI MCP（模型上下文协议）客户端启动器（MCP Client Boot Starter）为 Spring Boot 应用中的 MCP 客户端功能提供自动配置。它支持同步与异步两种客户端实现，并提供多种传输选项。

MCP 客户端启动器提供：

- 多客户端实例管理
- 自动初始化客户端（若启用）
- 支持多种具名传输（STDIO、Http/SSE 和 Streamable HTTP）
- 与 Spring AI 的工具执行框架集成
- 工具过滤能力，可选择性地包含/排除工具
- 可自定义的工具名前缀生成，以避免命名冲突
- 完善的生命周期管理，应用上下文关闭时自动清理资源
- 通过自定义器（customizer）自定义客户端创建

## 启动器 (Starters)

### 标准 MCP 客户端 (Standard MCP Client)

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-client</artifactId>
</dependency>
```

标准启动器通过 `STDIO`（进程内）、`SSE`、`Streamable-HTTP` 和 `Stateless Streamable-HTTP` 传输同时连接一个或多个 MCP 服务端。SSE 和 Streamable-Http 传输使用基于 JDK HttpClient 的传输实现。每连接一个 MCP 服务端都会创建一个新的 MCP 客户端实例。你可以选择 `SYNC` 或 `ASYNC` 类型的 MCP 客户端（注意：不能混用同步与异步客户端）。对于生产部署，我们建议使用基于 WebFlux 的 SSE 与 StreamableHttp 连接，即 `spring-ai-starter-mcp-client-webflux`。

### WebFlux 客户端 (WebFlux Client)

WebFlux 启动器提供与标准启动器类似的功能，但使用基于 WebFlux 的 Streamable-Http、Stateless Streamable-Http 和 SSE 传输实现。

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-client-webflux</artifactId>
</dependency>
```

## 配置属性 (Configuration Properties)

### 通用属性 (Common Properties)

通用属性以 `spring.ai.mcp.client` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `enabled` | 启用/禁用 MCP 客户端 | `true` |
| `name` | MCP 客户端实例的名称 | `spring-ai-mcp-client` |
| `version` | MCP 客户端实例的版本 | `1.0.0` |
| `initialized` | 是否在创建时初始化客户端 | `true` |
| `request-timeout` | MCP 客户端请求的超时时长 | `20s` |
| `type` | 客户端类型（SYNC 或 ASYNC）。所有客户端必须是同步或异步之一，不支持混用 | `SYNC` |
| `root-change-notification` | 为所有客户端启用/禁用根（root）变更通知 | `true` |
| `toolcallback.enabled` | 启用/禁用 MCP 工具回调与 Spring AI 工具执行框架的集成 | `true` |

### MCP 注解属性 (MCP Annotations Properties)

MCP 客户端注解（MCP Client Annotations）提供了使用 Java 注解以声明式方式实现 MCP 客户端处理器的能力。客户端 mcp-annotations 属性以 `spring.ai.mcp.client.annotation-scanner` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `enabled` | 启用/禁用 MCP 客户端注解自动扫描 | `true` |

### Stdio 传输属性 (Stdio Transport Properties)

标准输入/输出（Standard I/O）传输的属性以 `spring.ai.mcp.client.stdio` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `servers-configuration` | 包含 JSON 格式 MCP 服务端配置的资源 | - |
| `connections` | 具名 stdio 连接配置的 Map | - |
| `connections.[name].command` | 为 MCP 服务端执行的命令 | - |
| `connections.[name].args` | 命令参数列表 | - |
| `connections.[name].env` | 服务端进程的环境变量 Map | - |

配置示例：

```yaml
spring:
  ai:
    mcp:
      client:
        stdio:
          root-change-notification: true
          connections:
            server1:
              command: /path/to/server
              args:
                - --port=8080
                - --mode=production
              env:
                API_KEY: your-api-key
                DEBUG: "true"
```

或者，你可以使用外部 JSON 文件（[Claude Desktop 格式](https://modelcontextprotocol.io/quickstart/user)）配置 stdio 连接：

```yaml
spring:
  ai:
    mcp:
      client:
        stdio:
          servers-configuration: classpath:mcp-servers.json
```

Claude Desktop 格式如下所示：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/username/Desktop",
        "/Users/username/Downloads"
      ]
    }
  }
}
```

### Windows STDIO 配置 (Windows STDIO Configuration)

> **重要**：在 Windows 上，`npx`、`npm` 和 `node` 等命令是以**批处理文件**（`.cmd`）形式实现的，而不是原生可执行文件。Java 的 `ProcessBuilder` 无法直接执行批处理文件，需要 `cmd.exe /c` 包装器。

#### 为什么 Windows 需要特殊处理 (Why Windows Needs Special Handling)

当 Java 的 `ProcessBuilder`（在 `StdioClientTransport` 内部使用）尝试在 Windows 上启动进程时，它只能执行：

- 原生可执行文件（`.exe` 文件）
- `cmd.exe` 可用的系统命令

像 `npx.cmd`、`npm.cmd`，甚至 `python.cmd`（来自 Microsoft Store）这样的 Windows 批处理文件，都需要 `cmd.exe` shell 才能执行。

#### 解决方案：cmd.exe 包装器 (Solution: cmd.exe Wrapper)

用 `cmd.exe /c` 包装批处理文件命令：

**Windows 配置：**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "cmd.exe",
      "args": [
        "/c",
        "npx",
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\username\\Desktop"
      ]
    }
  }
}
```

**Linux/macOS 配置：**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/Users/username/Desktop"
      ]
    }
  }
}
```

#### 跨平台编程式配置 (Cross-Platform Programmatic Configuration)

对于需要跨平台工作、又不想维护多份配置文件的应用程序，可在 Spring Boot 应用中使用操作系统检测：

```java
@Bean(destroyMethod = "close")
@ConditionalOnMissingBean(McpSyncClient.class)
public McpSyncClient mcpClient() {
    ServerParameters stdioParams;

    if (isWindows()) {
        // Windows: cmd.exe /c npx approach
        var winArgs = new ArrayList<>(Arrays.asList(
            "/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "target"));
        stdioParams = ServerParameters.builder("cmd.exe")
                .args(winArgs)
                .build();
    } else {
        // Linux/Mac: direct npx approach
        stdioParams = ServerParameters.builder("npx")
                .args("-y", "@modelcontextprotocol/server-filesystem", "target")
                .build();
    }

    return McpClient.sync(new StdioClientTransport(stdioParams, McpJsonDefaults.getMapper()))
            .requestTimeout(Duration.ofSeconds(10))
            .build()
            .initialize();
}

private static boolean isWindows() {
    return System.getProperty("os.name").toLowerCase().contains("win");
}
```

> **注意**：使用 `@Bean` 进行编程式配置时，请添加 `@ConditionalOnMissingBean(McpSyncClient.class)`，以避免与来自 JSON 文件的自动配置产生冲突。

#### 路径注意事项 (Path Considerations)

**相对路径**（推荐，可移植性更好）：

```json
{
  "command": "cmd.exe",
  "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "target"]
}
```

MCP 服务端会基于应用的工作目录解析相对路径。

**绝对路径**（Windows 需要使用反斜杠或转义的正斜杠）：

```json
{
  "command": "cmd.exe",
  "args": ["/c", "npx", "-y", "@modelcontextprotocol/server-filesystem", "C:\\Users\\username\\project\\target"]
}
```

#### 常见需要 cmd.exe 的 Windows 批处理文件 (Common Windows Batch Files Requiring cmd.exe)

- `npx.cmd`、`npm.cmd` — Node 包管理器
- `python.cmd` — Python（Microsoft Store 安装版本）
- `pip.cmd` — Python 包管理器
- `mvn.cmd` — Maven 包装器
- `gradle.cmd` — Gradle 包装器
- 自定义 `.cmd` 或 `.bat` 脚本

#### 参考实现 (Reference Implementation)

参见 [Spring AI Examples - Filesystem](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/filesystem)，其中提供了一套完整的跨平台 MCP 客户端实现，可自动检测操作系统并相应地配置客户端。

### Streamable-HTTP 传输属性 (Streamable-HTTP Transport Properties)

用于连接 Streamable-HTTP 与 Stateless Streamable-HTTP MCP 服务端。

Streamable-HTTP 传输的属性以 `spring.ai.mcp.client.streamable-http` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `connections` | 具名 Streamable-HTTP 连接配置的 Map | - |
| `connections.[name].url` | 与 MCP 服务端进行 Streamable-Http 通信的基础 URL 端点 | - |
| `connections.[name].endpoint` | 连接所使用的 streamable-http 端点（作为 URL 后缀） | `/mcp` |

配置示例：

```yaml
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            server1:
              url: http://localhost:8080
            server2:
              url: http://otherserver:8081
              endpoint: /custom-sse
```

### SSE 传输属性 (SSE Transport Properties)

服务器发送事件（Server-Sent Events，SSE）传输的属性以 `spring.ai.mcp.client.sse` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `connections` | 具名 SSE 连接配置的 Map | - |
| `connections.[name].url` | 与 MCP 服务端进行 SSE 通信的基础 URL 端点 | - |
| `connections.[name].sse-endpoint` | 连接所使用的 sse 端点（作为 URL 后缀） | `/sse` |

配置示例：

```yaml
spring:
  ai:
    mcp:
      client:
        sse:
          connections:
            # Simple configuration using default /sse endpoint
            server1:
              url: http://localhost:8080
            # Custom SSE endpoint
            server2:
              url: http://otherserver:8081
              sse-endpoint: /custom-sse
            # Complex URL with path and token (like MCP Hub)
            mcp-hub:
              url: http://localhost:3000
              sse-endpoint: /mcp-hub/sse/cf9ec4527e3c4a2cbb149a85ea45ab01
            # SSE endpoint with query parameters
            api-server:
              url: https://api.example.com
              sse-endpoint: /v1/mcp/events?token=abc123&format=json
```

#### URL 拆分指南 (URL Splitting Guidelines)

当你拿到一个完整的 SSE URL 时，应将其拆分为基础 URL 和端点路径：

| 完整 URL | 配置 |
| --- | --- |
| `http://localhost:3000/mcp-hub/sse/token123` | `url: http://localhost:3000`<br>`sse-endpoint: /mcp-hub/sse/token123` |
| `https://api.service.com/v2/events?key=secret` | `url: https://api.service.com`<br>`sse-endpoint: /v2/events?key=secret` |
| `http://localhost:8080/sse` | `url: http://localhost:8080`<br>`sse-endpoint: /sse`（或省略以使用默认值） |

#### SSE 连接问题排查 (Troubleshooting SSE Connections)

*404 Not Found 错误：*

- 检查 URL 拆分：确保基础 `url` 只包含协议（scheme）、主机和端口
- 检查 `sse-endpoint` 是否以 `/` 开头，且包含完整路径与查询参数
- 直接在浏览器或 curl 中测试完整 URL，确认其可访问

### Streamable Http 传输属性 (Streamable Http Transport Properties)

Streamable Http 传输的属性以 `spring.ai.mcp.client.streamable-http` 为前缀：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `connections` | 具名 Streamable Http 连接配置的 Map | - |
| `connections.[name].url` | 与 MCP 服务端进行 Streamable-Http 通信的基础 URL 端点 | - |
| `connections.[name].endpoint` | 连接所使用的 streamable-http 端点（作为 URL 后缀） | `/mcp` |

配置示例：

```yaml
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            server1:
              url: http://localhost:8080
            server2:
              url: http://otherserver:8081
              endpoint: /custom-sse
```

## 特性 (Features)

### 同步/异步客户端类型 (Sync/Async Client Types)

启动器支持两种客户端类型：

- 同步（Synchronous）——默认客户端类型（`spring.ai.mcp.client.type=SYNC`），适合传统的请求-响应模式与阻塞操作

> **注意**：`SYNC` 客户端只会注册同步的 MCP 注解方法，异步方法将被忽略。

- 异步（Asynchronous）——适合采用非阻塞操作的响应式应用，通过 `spring.ai.mcp.client.type=ASYNC` 配置

> **注意**：`ASYNC` 客户端只会注册异步的 MCP 注解方法，同步方法将被忽略。

### 客户端作用域与会话边界 (Client Scope and Session Boundaries)

自动配置的 `McpSyncClient` 与 `McpAsyncClient` Bean 是应用级单例。每个已配置的 MCP 服务端连接对应创建一个客户端 Bean，该 Bean 被应用所服务的每个请求共享。

每个客户端代表一个 MCP 协议会话。会话在整个生命周期内都附着在该客户端 Bean 上，只有当服务端终止会话（HTTP 404）或客户端被关闭时才会被替换。

> **警告**：**MCP 会话并不是按用户划分的边界。**
>
> 通过 `transportContextProvider(...)`、`McpSyncHttpClientRequestCustomizer` 或 `WebClient` 的 `ExchangeFilterFunction` 传播的按请求凭证是按请求应用的，并且确实会以调用者身份到达服务端。但其底层的 MCP 协议会话仍由该客户端 Bean 的所有调用者共享。多用户应用应当考虑以下事项：
>
> - `initialize` 与 `tools/list` 交互只发生一次，且使用的是客户端连接时能获得的身份，而不是之后真正调用工具的用户的身份。
> - 任何仅以 MCP 会话为键的服务端状态都会被该客户端 Bean 的所有用户共享。
> - 由服务端发起的交互（如 sampling 和 elicitation）会到达同一条共享流，并且不携带任何按用户的归属信息。
>
> 不要在连接的任何一侧把 MCP 会话当作用户或租户边界。

这一点是否重要，取决于你所连接的 MCP 服务端。对于无状态服务端，共享客户端没有问题；对于有状态服务端，若它对每个请求都依据所提供的 token 进行授权，且不在会话上保留对用户有意义的状态，也是可以的。出现以下情况时应考虑为每个用户或每个租户使用独立会话：

- 服务端按身份过滤 `tools/list`、资源或提示词，因为发现过程只执行一次，之后每个用户看到的都是第一个调用者的视图。
- 服务端在会话上保留对用户有意义的状态，例如工作目录、订阅、分页游标或缓存上下文。
- 你使用了 sampling 或 elicitation，并且需要把这些服务端发起的请求归属到具体用户。
- 服务端按会话进行审计或限流，或你的部署要求租户之间不共享协议会话。
- 你无法确认第三方服务端如何处理其会话。

需要为每个用户或每个租户使用独立 MCP 协议会话的应用，必须自行管理该生命周期：为每个主体（principal）创建一个传输和客户端，并在该主体的工作完成时关闭它们。自动配置的 Bean 不适合这种场景，Spring AI 也不提供按用户的客户端池化。关于以编程方式构建客户端，参见 [[075 MCP Security|MCP 安全]]中的「绕过 Spring AI 自动配置」（Working Around Spring AI Autoconfiguration）一节。

### 客户端自定义 (Client Customization)

自动配置通过回调接口提供了丰富的客户端 spec 自定义能力。这些自定义器让你可以配置 MCP 客户端行为的各个方面，从请求超时到事件处理与消息处理。

#### 自定义类型 (Customization Types)

可用的自定义选项如下：

- **请求配置（Request Configuration）** — 设置自定义请求超时
- [**自定义 Sampling 处理器**](https://modelcontextprotocol.io/specification/2025-06-18/client/sampling) — 服务端通过客户端请求 LLM 采样（`completions` 或 `generations`）的标准化方式。该流程让客户端保持对模型访问、选择和权限的控制，同时使服务端能够利用 AI 能力——且服务端无需 API key。
- [**文件系统（Roots）访问**](https://modelcontextprotocol.io/specification/2025-06-18/client/roots) — 客户端向服务端暴露文件系统 `roots` 的标准化方式。Roots 定义了服务端可以在文件系统中的哪些边界内操作，使服务端了解其可访问哪些目录和文件。服务端可以向支持该能力的客户端请求 roots 列表，并在列表变更时收到通知。
- [**Elicitation 处理器**](https://modelcontextprotocol.io/specification/2025-06-18/client/elicitation) — 服务端在交互过程中通过客户端向用户请求补充信息的标准化方式。
- **事件处理器（Event Handlers）** — 客户端用于在特定服务端事件发生时得到通知的处理器：
  - 工具变更通知 — 当可用的服务端工具列表变更时
  - 资源变更通知 — 当可用的服务端资源列表变更时
  - 提示词变更通知 — 当可用的服务端提示词列表变更时
  - [**日志处理器**](https://modelcontextprotocol.io/specification/2025-06-18/server/utilities/logging) — 服务端向客户端发送结构化日志消息的标准化方式
  - [**进度处理器**](https://modelcontextprotocol.io/specification/2025-06-18/basic/utilities/progress) — 服务端向客户端发送结构化进度消息的标准化方式

客户端可通过设置最小日志级别来控制日志详细程度。

#### 客户端自定义示例 (Client Customization Example)

你可以根据应用需求，为同步客户端实现 `McpCustomizer<McpClient.SyncSpec>`，或为异步客户端实现 `McpCustomizer<McpClient.AsyncSpec>`。

**Sync：**

```java
@Component
public class CustomMcpSyncClientCustomizer implements McpClientCustomizer<McpClient.SyncSpec> {
    @Override
    public void customize(String serverConfigurationName, McpClient.SyncSpec spec) {

        // Customize the request timeout configuration
        spec.requestTimeout(Duration.ofSeconds(30));

        // Sets the root URIs that this client can access.
        spec.roots(roots);

        // Sets a custom sampling handler for processing message creation requests.
        spec.sampling((CreateMessageRequest messageRequest) -> {
            // Handle sampling
            CreateMessageResult result = ...
            return result;
        });

        // Sets a custom elicitation handler for processing elicitation requests.
        spec.elicitation((ElicitRequest request) -> {
          // handle elicitation
          return new ElicitResult(ElicitResult.Action.ACCEPT, Map.of("message", request.message()));
        });

        // Adds a consumer to be notified when progress notifications are received.
        spec.progressConsumer((ProgressNotification progress) -> {
         // Handle progress notifications
        });

        // Adds a consumer to be notified when the available tools change, such as tools
        // being added or removed.
        spec.toolsChangeConsumer((List<McpSchema.Tool> tools) -> {
            // Handle tools change
        });

        // Adds a consumer to be notified when the available resources change, such as resources
        // being added or removed.
        spec.resourcesChangeConsumer((List<McpSchema.Resource> resources) -> {
            // Handle resources change
        });

        // Adds a consumer to be notified when the available prompts change, such as prompts
        // being added or removed.
        spec.promptsChangeConsumer((List<McpSchema.Prompt> prompts) -> {
            // Handle prompts change
        });

        // Adds a consumer to be notified when logging messages are received from the server.
        spec.loggingConsumer((McpSchema.LoggingMessageNotification log) -> {
            // Handle log messages
        });
    }
}
```

**Async：**

```java
@Component
public class CustomMcpAsyncClientCustomizer implements McpClientCustomizer<McpClient.AsyncSpec> {
    @Override
    public void customize(String serverConfigurationName, McpClient.AsyncSpec spec) {
        // Customize the async client configuration
        spec.requestTimeout(Duration.ofSeconds(30));
    }
}
```

`serverConfigurationName` 参数是正被应用该自定义器、并为之创建 MCP 客户端的服务端配置名称。

MCP 客户端自动配置会自动检测并应用应用上下文中找到的所有自定义器。

### 传输支持 (Transport Support)

自动配置支持多种传输类型：

- 标准输入/输出（Stdio，由 `spring-ai-starter-mcp-client` 和 `spring-ai-starter-mcp-client-webflux` 激活）
- （HttpClient）HTTP/SSE 与 Streamable-HTTP（由 `spring-ai-starter-mcp-client` 激活）
- （WebFlux）HTTP/SSE 与 Streamable-HTTP（由 `spring-ai-starter-mcp-client-webflux` 激活）

### 工具过滤 (Tool Filtering)

MCP 客户端启动器通过 `McpToolFilter` 接口支持对已发现工具进行过滤。这让你可以基于自定义条件（例如 MCP 连接信息或工具属性）选择性地包含或排除工具。

要实现工具过滤，请创建一个实现 `McpToolFilter` 接口的 Bean：

```java
@Component
public class CustomMcpToolFilter implements McpToolFilter {

    @Override
    public boolean test(McpConnectionInfo connectionInfo, McpSchema.Tool tool) {
        // Filter logic based on connection information and tool properties
        // Return true to include the tool, false to exclude it

        // Example: Exclude tools from a specific client
        if (connectionInfo.clientInfo().name().equals("restricted-client")) {
            return false;
        }

        // Example: Only include tools with specific names
        if (tool.name().startsWith("allowed_")) {
            return true;
        }

        // Example: Filter based on tool description or other properties
        if (tool.description() != null &&
            tool.description().contains("experimental")) {
            return false;
        }

        return true; // Include all other tools by default
    }
}
```

`McpConnectionInfo` record 提供对以下内容的访问：

- `clientCapabilities` — MCP 客户端的能力
- `clientInfo` — MCP 客户端的信息（名称和版本）
- `initializeResult` — 来自 MCP 服务端的初始化结果

该过滤器会被自动检测，并同时应用于同步和异步的 MCP 工具回调提供者。若未提供自定义过滤器，默认包含所有已发现的工具。

> **注意**：应用上下文中只应定义一个 `McpToolFilter` Bean。如果需要多个过滤器，请将它们合并为单个组合过滤实现。

### 工具名前缀生成 (Tool Name Prefix Generation)

MCP 客户端启动器通过 `McpToolNamePrefixGenerator` 接口支持可自定义的工具名前缀生成。该特性通过为工具名添加唯一前缀，帮助在集成来自多个 MCP 服务端的工具时避免命名冲突。

默认情况下，若未提供自定义的 `McpToolNamePrefixGenerator` Bean，启动器使用 `DefaultMcpToolNamePrefixGenerator`，它可确保所有 MCP 客户端连接中的工具名唯一。该默认生成器：

- 跟踪所有已有连接与工具名以确保唯一性
- 通过将非字母数字字符替换为下划线来格式化工具名（例如 `my-tool` 变为 `my_tool`）
- 当在不同连接之间检测到重复工具名时，添加计数器前缀（例如 `alt_1_toolName`、`alt_2_toolName`）
- 是线程安全的，并保持幂等性——相同的（客户端、服务端、工具）组合始终得到相同的唯一名称
- 确保最终名称不超过 64 个字符（必要时从开头截断）

例如：

- 工具 `search` 首次出现 → `search`
- 来自不同连接的工具 `search` 第二次出现 → `alt_1_search`
- 含特殊字符的工具 `my-special-tool` → `my_special_tool`

你可以通过提供自己的实现来自定义该行为：

```java
@Component
public class CustomToolNamePrefixGenerator implements McpToolNamePrefixGenerator {

    @Override
    public String prefixedToolName(McpConnectionInfo connectionInfo, Tool tool) {
        // Custom logic to generate prefixed tool names

        // Example: Use server name and version as prefix
        String serverName = connectionInfo.initializeResult().serverInfo().name();
        String serverVersion = connectionInfo.initializeResult().serverInfo().version();
        return serverName + "_v" + serverVersion.replace(".", "_") + "_" + tool.name();
    }
}
```

`McpConnectionInfo` record 提供关于 MCP 连接的完整信息：

- `clientCapabilities` — MCP 客户端的能力
- `clientInfo` — MCP 客户端的信息（名称、标题和版本）
- `initializeResult` — 来自 MCP 服务端的初始化结果，包含服务端信息

#### 内置前缀生成器 (Built-in Prefix Generators)

框架提供若干内置前缀生成器：

- `DefaultMcpToolNamePrefixGenerator` — 通过跟踪重复项并在需要时添加计数器前缀来确保工具名唯一（若未提供自定义 Bean 则默认使用）
- `McpToolNamePrefixGenerator.noPrefix()` — 返回不带任何前缀的工具名（若多个服务端提供同名工具，可能导致冲突）

要完全禁用前缀处理并使用原始工具名（在使用多个 MCP 服务端时不推荐），请把无前缀生成器注册为 Bean：

```java
@Configuration
public class McpConfiguration {

    @Bean
    public McpToolNamePrefixGenerator mcpToolNamePrefixGenerator() {
        return McpToolNamePrefixGenerator.noPrefix();
    }
}
```

前缀生成器会被自动检测，并通过 Spring 的 `ObjectProvider` 机制同时应用于同步和异步的 MCP 工具回调提供者。若未提供自定义生成器 Bean，则自动使用 `DefaultMcpToolNamePrefixGenerator`。

> **警告**：在多个 MCP 服务端场景下使用 `McpToolNamePrefixGenerator.noPrefix()` 时，重复的工具名会导致 `IllegalStateException`。默认的 `DefaultMcpToolNamePrefixGenerator` 通过自动为重复工具名添加唯一前缀来避免此问题。

> **注意**：该生成器只对 MCP 连接之间的名称去重，无法感知本地 `@Tool` 方法。关于本地/远程工具名称冲突的场景以及哪些调用路径实际会防护该问题，参见 [[065 Tool Calling|工具调用]]中的「组合本地工具与 MCP 工具」（Combining Local and MCP Tools）一节。

### 工具上下文到 MCP Meta 的转换器 (Tool Context to MCP Meta Converter)

MCP 客户端启动器通过 `ToolContextToMcpMetaConverter` 接口，支持把 Spring AI 的 [[065 Tool Calling|ToolContext]] 自定义转换为 MCP 工具调用元数据。该特性允许你把附加上下文信息（例如 user id、secrets token）作为元数据，与 LLM 生成的调用参数一起传递。

例如，你可以把 MCP 的 `progressToken` 放到工具上下文中，传入 [MCP 进度流程](https://modelcontextprotocol.io/specification/2025-06-18/basic/utilities/progress#progress-flow)，以跟踪长时间运行操作的进度：

```java
ChatModel chatModel = ...

String response = ChatClient.create(chatModel)
        .prompt("Tell me more about the customer with ID 42")
        .toolContext(Map.of("progressToken", "my-progress-token"))
        .call()
        .content();
```

默认情况下，若未提供自定义转换器 Bean，启动器使用 `ToolContextToMcpMetaConverter.defaultConverter()`，它会：

- 过滤掉 MCP exchange 键（`McpToolUtils.TOOL_CONTEXT_MCP_EXCHANGE_KEY`）
- 过滤掉值为 null 的条目
- 将其余所有上下文条目作为元数据透传

你可以通过提供自己的实现来自定义该行为：

```java
@Component
public class CustomToolContextToMcpMetaConverter implements ToolContextToMcpMetaConverter {

    @Override
    public Map<String, Object> convert(ToolContext toolContext) {
        if (toolContext == null || toolContext.getContext() == null) {
            return Map.of();
        }

        // Custom logic to convert tool context to MCP metadata
        Map<String, Object> metadata = new HashMap<>();

        // Example: Add custom prefix to all keys
        for (Map.Entry<String, Object> entry : toolContext.getContext().entrySet()) {
            if (entry.getValue() != null) {
                metadata.put("app_" + entry.getKey(), entry.getValue());
            }
        }

        // Example: Add additional metadata
        metadata.put("timestamp", System.currentTimeMillis());
        metadata.put("source", "spring-ai");

        return metadata;
    }
}
```

#### 内置转换器 (Built-in Converters)

框架提供内置转换器：

- `ToolContextToMcpMetaConverter.defaultConverter()` — 过滤掉 MCP exchange 键与 null 值（若未提供自定义 Bean 则默认使用）
- `ToolContextToMcpMetaConverter.noOp()` — 返回空 Map，实际上禁用上下文到元数据的转换

要完全禁用上下文到元数据的转换：

```java
@Configuration
public class McpConfiguration {

    @Bean
    public ToolContextToMcpMetaConverter toolContextToMcpMetaConverter() {
        return ToolContextToMcpMetaConverter.noOp();
    }
}
```

该转换器会被自动检测，并通过 Spring 的 `ObjectProvider` 机制同时应用于同步和异步的 MCP 工具回调。若未提供自定义转换器 Bean，则自动使用默认转换器。

### 禁用 MCP ToolCallback 自动配置 (Disable the MCP ToolCallback Auto-Configuration)

MCP ToolCallback 自动配置默认启用，但可以通过 `spring.ai.mcp.client.toolcallback.enabled=false` 属性禁用。

禁用后，不会再基于可用的 MCP 工具创建 `ToolCallbackProvider` Bean。

## MCP 客户端注解 (MCP Client Annotations)

MCP 客户端启动器会自动检测并注册用于处理各种 MCP 客户端操作的注解方法：

- **@McpLogging** — 处理来自 MCP 服务端的日志消息通知
- **@McpSampling** — 处理来自 MCP 服务端针对 LLM 补全的采样请求
- **@McpElicitation** — 处理用于从用户收集补充信息的 elicitation 请求
- **@McpProgress** — 处理长时间运行操作的进度通知
- **@McpToolListChanged** — 处理服务端工具列表变更通知
- **@McpResourceListChanged** — 处理服务端资源列表变更通知
- **@McpPromptListChanged** — 处理服务端提示词列表变更通知

用法示例：

```java
@Component
public class McpClientHandlers {

    @McpLogging(clients = "server1")
    public void handleLoggingMessage(LoggingMessageNotification notification) {
        System.out.println("Received log: " + notification.level() +
                          " - " + notification.data());
    }

    @McpSampling(clients = "server1")
    public CreateMessageResult handleSamplingRequest(CreateMessageRequest request) {
        // Process the request and generate a response
        String response = generateLLMResponse(request);

        return CreateMessageResult.builder(Role.ASSISTANT, response, "gpt-4")
            .build();
    }

    @McpProgress(clients = "server1")
    public void handleProgressNotification(ProgressNotification notification) {
        double percentage = notification.progress() * 100;
        System.out.println(String.format("Progress: %.2f%% - %s",
            percentage, notification.message()));
    }

    @McpToolListChanged(clients = "server1")
    public void handleToolListChanged(List<McpSchema.Tool> updatedTools) {
        System.out.println("Tool list updated: " + updatedTools.size() + " tools available");
        // Update local tool registry
        toolRegistry.updateTools(updatedTools);
    }
}
```

这些注解同时支持同步和异步实现，并且可以通过 `clients` 参数针对特定客户端进行配置：

```java
@McpLogging(clients = "server1")
public void handleServer1Logs(LoggingMessageNotification notification) {
    // Handle logs from specific server
    logToFile("server1.log", notification);
}

@McpSampling(clients = "server1")
public Mono<CreateMessageResult> handleAsyncSampling(CreateMessageRequest request) {
    return Mono.fromCallable(() -> {
        String response = generateLLMResponse(request);
        return CreateMessageResult.builder(Role.ASSISTANT, response, "gpt-4")
            .build();
    }).subscribeOn(Schedulers.boundedElastic());
}
```

关于所有可用注解及其使用模式的详细信息，请参阅 [[077 MCP Client Annotations|MCP 客户端注解]]文档。

## 使用示例 (Usage Example)

在项目中添加相应的启动器依赖，并在 `application.properties` 或 `application.yml` 中配置客户端：

```yaml
spring:
  ai:
    mcp:
      client:
        enabled: true
        name: my-mcp-client
        version: 1.0.0
        request-timeout: 30s
        type: SYNC  # or ASYNC for reactive applications
        sse:
          connections:
            server1:
              url: http://localhost:8080
            server2:
              url: http://otherserver:8081
        streamable-http:
          connections:
            server3:
              url: http://localhost:8083
              endpoint: /mcp
        stdio:
          root-change-notification: false
          connections:
            server1:
              command: /path/to/server
              args:
                - --port=8080
                - --mode=production
              env:
                API_KEY: your-api-key
                DEBUG: "true"
```

MCP 客户端 Bean 会被自动配置，并可供注入：

```java
@Autowired
private List<McpSyncClient> mcpSyncClients;  // For sync client

// OR

@Autowired
private List<McpAsyncClient> mcpAsyncClients;  // For async client
```

当启用工具回调（默认行为）时，所有 MCP 客户端注册的 MCP 工具会以 `ToolCallbackProvider` 实例的形式提供：

```java
@Autowired
private SyncMcpToolCallbackProvider toolCallbackProvider;
ToolCallback[] toolCallbacks = toolCallbackProvider.getToolCallbacks();
```

## 示例应用 (Example Applications)

- [Brave Web Search Chatbot](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/web-search/brave-chatbot) — 一个使用模型上下文协议与 Web 搜索服务端交互的聊天机器人。
- [Default MCP Client Starter](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/client-starter/starter-default-client) — 使用默认 `spring-ai-starter-mcp-client` MCP 客户端启动器的简单示例。
- [WebFlux MCP Client Starter](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/client-starter/starter-webflux-client) — 使用 `spring-ai-starter-mcp-client-webflux` MCP 客户端启动器的简单示例。

## 其他资源 (Additional Resources)

- [Spring AI 文档](https://docs.spring.io/spring-ai/reference/)
- [模型上下文协议规范](https://modelcontextprotocol.github.io/specification/)
- [Spring Boot 自动配置](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.developing-auto-configuration)

## 相关笔记

- [[069 MCP Overview]]
- [[077 MCP Client Annotations]]
- [[075 MCP Security]]
- [[065 Tool Calling]]
