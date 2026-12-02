---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-special-params.html
status: 已完成
---

# MCP 特殊参数 (MCP Special Parameters)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-special-params.html（Spring AI 2.1.0 Reference）

MCP 注解支持若干特殊参数类型，为带注解的方法提供附加上下文与功能。这些参数由框架自动注入，并从 JSON schema 生成中排除。

## 特殊参数类型 (Special Parameter Types)

### MetaProvider

`MetaProvider` 接口为工具、提示词和资源声明中的 `_meta` 字段提供数据。

#### 概述 (Overview)

- 以实现类的形式在 `@McpTool(metaProvider = ...)`、`@McpPrompt(metaProvider = ...)` 或 `@McpResource(metaProvider = ...)` 中引用
- 允许在启动时为工具/提示词/资源规格附加静态或计算得到的元数据
- 默认的 `DefaultMetaProvider` 返回空 Map（不附加 `_meta`）

#### 自定义 MetaProvider (Custom MetaProvider)

```java
public class MyToolMetaProvider implements MetaProvider {

    @Override
    public Map<String, Object> getMeta() {
        return Map.of(
            "version", "1.0",
            "team", "platform",
            "experimental", false
        );
    }
}

@McpTool(name = "my-tool",
         description = "Tool with metadata",
         metaProvider = MyToolMetaProvider.class)
public String myTool(@McpToolParam(description = "Input") String input) {
    return "Processed: " + input;
}
```

同样的模式适用于 `@McpPrompt` 和 `@McpResource`。

### McpMeta

`McpMeta` 类提供对 MCP 请求、通知和结果中元数据的访问。

#### 概述 (Overview)

- 作为方法参数使用时自动注入
- 从参数数量限制和 JSON schema 生成中排除
- 通过 `get(String key)` 方法提供便捷的元数据访问
- 若请求中不存在元数据，则注入一个空的 `McpMeta` 对象

#### 在工具中使用 (Usage in Tools)

```java
@McpTool(name = "contextual-tool", description = "Tool with metadata access")
public String processWithContext(
        @McpToolParam(description = "Input data", required = true) String data,
        McpMeta meta) {
    
    // Access metadata from the request
    String userId = (String) meta.get("userId");
    String sessionId = (String) meta.get("sessionId");
    String userRole = (String) meta.get("userRole");
    
    // Use metadata to customize behavior
    if ("admin".equals(userRole)) {
        return processAsAdmin(data, userId);
    } else {
        return processAsUser(data, userId);
    }
}
```

#### 在资源中使用 (Usage in Resources)

```java
@McpResource(uri = "secure-data://{id}", name = "Secure Data")
public ReadResourceResult getSecureData(String id, McpMeta meta) {
    
    String requestingUser = (String) meta.get("requestingUser");
    String accessLevel = (String) meta.get("accessLevel");
    
    // Check access permissions using metadata
    if (!"admin".equals(accessLevel)) {
        return ReadResourceResult.builder(List.of(
            TextResourceContents.builder("secure-data://" + id,
                "Access denied").mimeType("text/plain").build()
        )).build();
    }

    String data = loadSecureData(id);
    return ReadResourceResult.builder(List.of(
        TextResourceContents.builder("secure-data://" + id,
            data).mimeType("text/plain").build()
    )).build();
}
```

#### 在提示词中使用 (Usage in Prompts)

```java
@McpPrompt(name = "localized-prompt", description = "Localized prompt generation")
public GetPromptResult localizedPrompt(
        @McpArg(name = "topic", required = true) String topic,
        McpMeta meta) {
    
    String language = (String) meta.get("language");
    String region = (String) meta.get("region");
    
    // Generate localized content based on metadata
    String message = generateLocalizedMessage(topic, language, region);
    
    return GetPromptResult.builder(List.of(new PromptMessage(Role.ASSISTANT, TextContent.builder(message).build())))
        .description("Localized Prompt")
        .build();
}
```

### @McpProgressToken

`@McpProgressToken` 注解标记一个参数，用于接收来自 MCP 请求的进度 token。

#### 概述 (Overview)

- 参数类型应为 `String`
- 自动接收请求中的进度 token 值
- 从生成的 JSON schema 中排除
- 若不存在进度 token，则注入 `null`
- 用于跟踪长时间运行的操作

#### 在工具中使用 (Usage in Tools)

```java
@McpTool(name = "long-operation", description = "Long-running operation with progress")
public String performLongOperation(
        @McpProgressToken String progressToken,
        @McpToolParam(description = "Operation name", required = true) String operation,
        @McpToolParam(description = "Duration in seconds", required = true) int duration,
        McpSyncServerExchange exchange) {
    
    if (progressToken != null) {
        // Send initial progress
        exchange.progressNotification(ProgressNotification.builder(progressToken, 0.0)
            .total(1.0).message("Starting " + operation).build());

        // Simulate work with progress updates
        for (int i = 1; i <= duration; i++) {
            Thread.sleep(1000);
            double progress = (double) i / duration;

            exchange.progressNotification(ProgressNotification.builder(progressToken, progress)
                .total(1.0).message(String.format("Processing... %d%%", (int)(progress * 100))).build());
        }
    }
    
    return "Operation " + operation + " completed";
}
```

#### 在资源中使用 (Usage in Resources)

```java
@McpResource(uri = "large-file://{path}", name = "Large File Resource")
public ReadResourceResult getLargeFile(
        @McpProgressToken String progressToken,
        String path,
        McpSyncServerExchange exchange) {
    
    File file = new File(path);
    long fileSize = file.length();
    
    if (progressToken != null) {
        // Track file reading progress
        exchange.progressNotification(ProgressNotification.builder(progressToken, 0.0)
            .total(fileSize).message("Reading file").build());
    }

    String content = readFileWithProgress(file, progressToken, exchange);

    if (progressToken != null) {
        exchange.progressNotification(ProgressNotification.builder(progressToken, fileSize)
            .total(fileSize).message("File read complete").build());
    }

    return ReadResourceResult.builder(List.of(
        TextResourceContents.builder("large-file://" + path, content).mimeType("text/plain").build()
    )).build();
}
```

### McpSyncRequestContext / McpAsyncRequestContext

请求上下文对象提供对 MCP 请求信息和服务端操作的统一访问。

#### 概述 (Overview)

- 为有状态和无状态操作提供统一接口
- 作为参数使用时自动注入
- 从 JSON schema 生成中排除
- 支持日志、进度通知、采样、elicitation 和 roots 访问等高级特性
- 同时适用于有状态（server exchange）和无状态（transport context）模式

#### 上下文获取方法 (Context Getters)

`McpSyncRequestContext` 与 `McpAsyncRequestContext` 都暴露以下只读上下文：

| 方法 | 说明 |
| --- | --- |
| `request()` | 原始 MCP 请求（例如 `CallToolRequest`、`ReadResourceRequest`）。使用 `request().progressToken()` 访问进度 token。 |
| `exchange()` | 底层的服务端 exchange（`McpSyncServerExchange` / `McpAsyncServerExchange`）。仅在有状态模式下可用；无状态模式下为 `null`。 |
| `sessionId()` | 当前会话标识符。 |
| `clientInfo()` | 客户端实现信息（`Implementation`）。 |
| `clientCapabilities()` | 客户端声明的能力。 |
| `requestMeta()` | 请求 `_meta` 字段中的元数据 Map。当已经使用上下文对象时，优先使用它而不是注入 `McpMeta`。 |
| `transportContext()` | 传输级上下文（`McpTransportContext`）。 |

#### McpSyncRequestContext 特性 (McpSyncRequestContext Features)

```java
public record UserInfo(String name, String email, int age) {}

@McpTool(name = "advanced-tool", description = "Tool with full server capabilities")
public String advancedTool(
        McpSyncRequestContext context,
        @McpToolParam(description = "Input", required = true) String input) {
    
    // Send logging notification
    context.info("Processing: " + input);
    
    // Ping the client
    context.ping();
    
    // Send progress updates
    context.progress(50); // 50% complete
    
    // Check if elicitation is supported before using it
    if (context.elicitEnabled()) {
        // Request additional information from user
        StructuredElicitResult<UserInfo> elicitResult = context.elicit(
            e -> e.message("Need additional information"),
            UserInfo.class
        );
        
        if (elicitResult.action() == ElicitResult.Action.ACCEPT) {
            UserInfo userInfo = elicitResult.structuredContent();
            // Use the user information
        }
    }
    
    // Check if sampling is supported before using it
    if (context.sampleEnabled()) {
        // Request LLM sampling
        CreateMessageResult samplingResult = context.sample(
            s -> s.message("Process: " + input)
                .modelPreferences(pref -> pref.modelHints("gpt-4"))
        );
    }

    // Access client root directories (only available in stateful mode)
    if (context.rootsEnabled()) {
        ListRootsResult roots = context.roots();
        roots.roots().forEach(root -> context.info("Client root: " + root.uri()));
    }

    return "Processed with advanced features";
}
```

#### McpAsyncRequestContext 特性 (McpAsyncRequestContext Features)

```java
public record UserInfo(String name, String email, int age) {}

@McpTool(name = "async-advanced-tool", description = "Async tool with server capabilities")
public Mono<String> asyncAdvancedTool(
        McpAsyncRequestContext context,
        @McpToolParam(description = "Input", required = true) String input) {
    
    return context.info("Async processing: " + input)
        .then(context.progress(25))
        .then(context.ping())
        .flatMap(v -> {
            // Perform elicitation if supported
            if (context.elicitEnabled()) {
                return context.elicitation(UserInfo.class)
                    .map(userInfo -> "Processing for user: " + userInfo.name());
            }
            return Mono.just("Processing...");
        })
        .flatMap(msg -> {
            // Perform sampling if supported
            if (context.sampleEnabled()) {
                return context.sampling("Process: " + input)
                    .map(result -> "Completed: " + result);
            }
            return Mono.just("Completed: " + msg);
        });
}
```

### McpTransportContext

用于无状态操作的轻量级上下文。

#### 概述 (Overview)

- 提供最小上下文，不具备完整的服务端 exchange
- 用于无状态实现
- 作为参数使用时自动注入
- 从 JSON schema 生成中排除

#### 用法示例 (Usage Example)

```java
@McpTool(name = "stateless-tool", description = "Stateless tool with context")
public String statelessTool(
        McpTransportContext context,
        @McpToolParam(description = "Input", required = true) String input) {
    
    // Limited context access
    // Useful for transport-level operations
    
    return "Processed in stateless mode: " + input;
}

@McpResource(uri = "stateless://{id}", name = "Stateless Resource")
public ReadResourceResult statelessResource(
        McpTransportContext context,
        String id) {
    
    // Access transport context if needed
    String data = loadData(id);
    
    return ReadResourceResult.builder(List.of(
        TextResourceContents.builder("stateless://" + id, data).mimeType("text/plain").build()
    )).build();
}
```

### CallToolRequest

面向需要访问完整请求并使用动态 schema 的工具的特殊参数。

#### 概述 (Overview)

- 提供对完整工具请求的访问
- 支持在运行时处理动态 schema
- 自动注入，并从 schema 生成中排除
- 适合需要适配不同输入 schema 的灵活工具

#### 用法示例 (Usage Examples)

```java
@McpTool(name = "dynamic-tool", description = "Tool with dynamic schema support")
public CallToolResult processDynamicSchema(CallToolRequest request) {
    Map<String, Object> args = request.arguments();
    
    // Process based on whatever schema was provided at runtime
    StringBuilder result = new StringBuilder("Processed:\n");
    
    for (Map.Entry<String, Object> entry : args.entrySet()) {
        result.append("  ").append(entry.getKey())
              .append(": ").append(entry.getValue()).append("\n");
    }
    
    return CallToolResult.builder()
        .addTextContent(result.toString())
        .build();
}
```

#### 混合参数 (Mixed Parameters)

```java
@McpTool(name = "hybrid-tool", description = "Tool with typed and dynamic parameters")
public String processHybrid(
        @McpToolParam(description = "Operation", required = true) String operation,
        @McpToolParam(description = "Priority", required = false) Integer priority,
        CallToolRequest request) {
    
    // Use typed parameters for known fields
    String result = "Operation: " + operation;
    if (priority != null) {
        result += " (Priority: " + priority + ")";
    }
    
    // Access additional dynamic arguments
    Map<String, Object> allArgs = request.arguments();
    
    // Remove known parameters to get only additional ones
    Map<String, Object> additionalArgs = new HashMap<>(allArgs);
    additionalArgs.remove("operation");
    additionalArgs.remove("priority");
    
    if (!additionalArgs.isEmpty()) {
        result += " with " + additionalArgs.size() + " additional parameters";
    }
    
    return result;
}
```

#### 结合进度 Token (With Progress Token)

```java
@McpTool(name = "flexible-with-progress", description = "Flexible tool with progress")
public CallToolResult flexibleWithProgress(
        @McpProgressToken String progressToken,
        CallToolRequest request,
        McpSyncServerExchange exchange) {
    
    Map<String, Object> args = request.arguments();
    
    if (progressToken != null) {
        exchange.progressNotification(ProgressNotification.builder(progressToken, 0.0)
            .total(1.0).message("Processing dynamic request").build());
    }

    // Process dynamic arguments
    String result = processDynamicArgs(args);

    if (progressToken != null) {
        exchange.progressNotification(ProgressNotification.builder(progressToken, 1.0)
            .total(1.0).message("Complete").build());
    }

    return CallToolResult.builder()
        .addTextContent(result)
        .build();
}
```

## 参数注入规则 (Parameter Injection Rules)

### 自动注入 (Automatic Injection)

以下参数由框架自动注入：

1. `McpMeta` — 请求 `_meta` 字段中的元数据
2. `@McpProgressToken String` — 进度 token（若可用）
3. `McpSyncRequestContext` / `McpAsyncRequestContext` — 统一请求上下文（推荐）
4. `McpSyncServerExchange` / `McpAsyncServerExchange` — 底层服务端 exchange 上下文（仅有状态模式）
5. `McpTransportContext` — 用于无状态操作的传输上下文
6. `CallToolRequest` — 用于动态 schema 的完整工具请求（仅工具）

### Schema 生成 (Schema Generation)

特殊参数会从 JSON schema 生成中排除：

- 它们不出现在工具的输入 schema 中
- 它们不计入参数数量限制
- 它们对 MCP 客户端不可见

### Null 处理 (Null Handling)

- `McpMeta` — 永不为 null，无元数据时为空对象
- `@McpProgressToken` — 若未提供 token 则可能为 null
- 服务端 exchange — 正确配置时永不为 null
- `CallToolRequest` — 对工具方法永不为 null

## 最佳实践 (Best Practices)

### 使用 McpMeta 获取上下文 (Use McpMeta for Context)

```java
@McpTool(name = "context-aware", description = "Context-aware tool")
public String contextAware(
        @McpToolParam(description = "Data", required = true) String data,
        McpMeta meta) {
    
    // Always check for null values in metadata
    String userId = (String) meta.get("userId");
    if (userId == null) {
        userId = "anonymous";
    }
    
    return processForUser(data, userId);
}
```

### 进度 Token 判空 (Progress Token Null Checks)

```java
@McpTool(name = "safe-progress", description = "Safe progress handling")
public String safeProgress(
        @McpProgressToken String progressToken,
        @McpToolParam(description = "Task", required = true) String task,
        McpSyncServerExchange exchange) {
    
    // Always check if progress token is available
    if (progressToken != null) {
        exchange.progressNotification(ProgressNotification.builder(progressToken, 0.0)
            .total(1.0).message("Starting").build());
    }

    // Perform work...

    if (progressToken != null) {
        exchange.progressNotification(ProgressNotification.builder(progressToken, 1.0)
            .total(1.0).message("Complete").build());
    }
    
    return "Task completed";
}
```

### 选择合适的上下文 (Choose the Right Context)

- 需要统一访问请求上下文、同时支持有状态与无状态操作并享受便捷辅助方法时，使用 `McpSyncRequestContext` / `McpAsyncRequestContext`
- 只需要传输级上下文的简单无状态操作，使用 `McpTransportContext`
- 最简单的场景可以完全省略上下文参数

### 能力检查 (Capability Checking)

使用客户端特性前务必先检查能力支持情况：

```java
@McpTool(name = "capability-aware", description = "Tool that checks capabilities")
public String capabilityAware(
        McpSyncRequestContext context,
        @McpToolParam(description = "Data", required = true) String data) {
    
    // Check if elicitation is supported before using it
    if (context.elicitEnabled()) {
        // Safe to use elicitation
        var result = context.elicit(UserInfo.class);
        // Process result...
    }
    
    // Check if sampling is supported before using it
    if (context.sampleEnabled()) {
        // Safe to use sampling
        var samplingResult = context.sample("Process: " + data);
        // Process result...
    }
    
    // Note: Stateless servers do not support bidirectional operations
    // (roots, elicitation, sampling) and will return false for these checks
    
    return "Processed with capability awareness";
}
```

## 其他资源 (Additional Resources)

- [[076 MCP Annotations|MCP 注解概览]]
- [[078 MCP Server Annotations|服务端注解]]
- [[077 MCP Client Annotations|客户端注解]]
- [[080 MCP Annotations Examples|示例]]

## 2.1 变更与新增

### modern 服务端上的请求上下文

modern 服务端（`spring.ai.mcp.server.protocol=MODERN`）没有可回调的会话，因此它会跳过声明 `McpSyncRequestContext`、`McpAsyncRequestContext` 或 server exchange 的方法并告警。请改声明 `McpModernRequestContext`，进度则用 SDK 通知器，参见 [[130 Modern MCP Server Boot Starters|Request Context]]。

### ToolContext（2.1 新增）

客户端的 `@McpElicitation` 与 `@McpProgress` 方法可以接受它们所服务的工具调用的 `ToolContext`，作为附加参数。它持有应用随聊天请求传入的条目，例如 `chatClient.prompt(...).toolContext(Map.of("user", userName))`，因此 handler 知道某个请求属于哪个调用方。示例使用 `io.modelcontextprotocol.modern.McpSchema` 的 modern schema 类型；handler 也可以使用 `io.modelcontextprotocol.spec.McpSchema` 的旧版类型：

```java
@McpElicitation(clients = "tickets")
public ElicitResult confirm(ElicitFormRequest request, ToolContext toolContext) {
    String user = (String) toolContext.getContext().get("user");
    boolean confirmed = askUser(user, request.message());
    return confirmed ? ElicitResult.accept(Map.of("confirmed", true)) : ElicitResult.decline();
}
```

`ToolContext` 在使用 MCP 2026-07-28（“modern”）协议修订版的连接上设置，两种客户端类型都适用。对旧版连接（其 elicitation 请求和进度通知不与工具调用绑定）以及应用直接使用的 modern 客户端，它为 `null`。参见 [[070 MCP Client Boot Starters|Elicitation and Progress Handlers]]。

### 可注入类型顺序补充

特殊参数可注入类型顺序新增第 7 项：`ToolContext`——工具调用的工具上下文（仅客户端 `@McpElicitation` 与 `@McpProgress` 方法）。modern 服务端注入自己的类型取代第 3、4 项：`McpModernRequestContext`、SDK 的 `McpRequestContext`、`McpSyncNotifier` 或 `McpAsyncNotifier`，以及 modern 的 `CallToolRequest`、`ReadResourceRequest` 或 `GetPromptRequest`。参见 [[130 Modern MCP Server Boot Starters|Tools, Resources, Prompts and Completions]]。

## 相关笔记

- [[076 MCP Annotations]]
- [[078 MCP Server Annotations]]
- [[077 MCP Client Annotations]]
- [[080 MCP Annotations Examples]]
