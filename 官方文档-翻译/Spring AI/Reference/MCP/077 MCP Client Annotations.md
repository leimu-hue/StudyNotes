---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-client.html
status: 已完成
---

# MCP 客户端注解 (MCP Client Annotations)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-client.html（Spring AI 2.1.0 Reference）

MCP 客户端注解（MCP Client Annotations）提供了使用 Java 注解以声明式方式实现 MCP 客户端处理器的能力。这些注解简化了服务端通知以及客户端侧操作的处理。

> **重要**：**所有 MCP 客户端注解都必须包含 `clients` 参数**，用于把处理器关联到特定的 MCP 客户端连接。`clients` 的值必须与应用属性中配置的连接名称一致。

## 客户端注解 (Client Annotations)

### @McpLogging

`@McpLogging` 注解用于处理来自 MCP 服务端的日志消息通知。

#### 基本用法 (Basic Usage)

```java
@Component
public class LoggingHandler {

    @McpLogging(clients = "my-mcp-server")
    public void handleLoggingMessage(LoggingMessageNotification notification) {
        System.out.println("Received log: " + notification.level() + 
                          " - " + notification.data());
    }
}
```

#### 使用单独参数 (With Individual Parameters)

```java
@McpLogging(clients = "my-mcp-server")
public void handleLoggingWithParams(LoggingLevel level, String logger, String data) {
    System.out.println(String.format("[%s] %s: %s", level, logger, data));
}
```

### @McpSampling

`@McpSampling` 注解用于处理来自 MCP 服务端针对 LLM 补全的采样请求。

#### 同步实现 (Synchronous Implementation)

```java
@Component
public class SamplingHandler {

    @McpSampling(clients = "llm-server")
    public CreateMessageResult handleSamplingRequest(CreateMessageRequest request) {
        // Process the request and generate a response
        String response = generateLLMResponse(request);
        
        return CreateMessageResult.builder(Role.ASSISTANT, response, "gpt-4")
            .build();
    }
}
```

#### 异步实现 (Asynchronous Implementation)

```java
@Component
public class AsyncSamplingHandler {

    @McpSampling(clients = "llm-server")
    public Mono<CreateMessageResult> handleAsyncSampling(CreateMessageRequest request) {
        return Mono.fromCallable(() -> {
            String response = generateLLMResponse(request);

            return CreateMessageResult.builder(Role.ASSISTANT, response, "gpt-4")
                .build();
        }).subscribeOn(Schedulers.boundedElastic());
    }
}
```

### @McpElicitation

`@McpElicitation` 注解用于处理从用户处收集补充信息的 elicitation 请求。

#### 基本用法 (Basic Usage)

```java
@Component
public class ElicitationHandler {

    @McpElicitation(clients = "interactive-server")
    public ElicitResult handleElicitationRequest(ElicitRequest request) {
        // Present the request to the user and gather input
        Map<String, Object> userData = presentFormToUser(request.requestedSchema());
        
        if (userData != null) {
            return new ElicitResult(ElicitResult.Action.ACCEPT, userData);
        } else {
            return new ElicitResult(ElicitResult.Action.DECLINE, null);
        }
    }
}
```

#### 带用户交互 (With User Interaction)

```java
@McpElicitation(clients = "interactive-server")
public ElicitResult handleInteractiveElicitation(ElicitRequest request) {
    Map<String, Object> schema = request.requestedSchema();
    Map<String, Object> userData = new HashMap<>();
    
    // Check what information is being requested
    if (schema != null && schema.containsKey("properties")) {
        @SuppressWarnings("unchecked")
        Map<String, Object> properties = (Map<String, Object>) schema.get("properties");
        
        // Gather user input based on schema
        if (properties.containsKey("name")) {
            userData.put("name", promptUser("Enter your name:"));
        }
        if (properties.containsKey("email")) {
            userData.put("email", promptUser("Enter your email:"));
        }
        if (properties.containsKey("preferences")) {
            userData.put("preferences", gatherPreferences());
        }
    }
    
    return new ElicitResult(ElicitResult.Action.ACCEPT, userData);
}
```

#### 异步 Elicitation (Async Elicitation)

```java
@McpElicitation(clients = "interactive-server")
public Mono<ElicitResult> handleAsyncElicitation(ElicitRequest request) {
    return Mono.fromCallable(() -> {
        // Async user interaction
        Map<String, Object> userData = asyncGatherUserInput(request);
        return new ElicitResult(ElicitResult.Action.ACCEPT, userData);
    }).timeout(Duration.ofSeconds(30))
      .onErrorReturn(new ElicitResult(ElicitResult.Action.CANCEL, null));
}
```

### @McpProgress

`@McpProgress` 注解用于处理长时间运行操作的进度通知。

#### 基本用法 (Basic Usage)

```java
@Component
public class ProgressHandler {

    @McpProgress(clients = "my-mcp-server")
    public void handleProgressNotification(ProgressNotification notification) {
        double percentage = notification.progress() * 100;
        System.out.println(String.format("Progress: %.2f%% - %s", 
            percentage, notification.message()));
    }
}
```

#### 使用单独参数 (With Individual Parameters)

```java
@McpProgress(clients = "my-mcp-server")
public void handleProgressWithDetails(
        String progressToken, 
        double progress, 
        Double total, 
        String message) {
    
    if (total != null) {
        System.out.println(String.format("[%s] %.0f/%.0f - %s", 
            progressToken, progress, total, message));
    } else {
        System.out.println(String.format("[%s] %.2f%% - %s", 
            progressToken, progress * 100, message));
    }
    
    // Update UI progress bar
    updateProgressBar(progressToken, progress);
}
```

#### 客户端专属进度 (Client-Specific Progress)

```java
@McpProgress(clients = "long-running-server")
public void handleLongRunningProgress(ProgressNotification notification) {
    // Track progress for specific server
    progressTracker.update("long-running-server", notification);
    
    // Send notifications if needed
    if (notification.progress() >= 1.0) {
        notifyCompletion(notification.progressToken());
    }
}
```

### @McpToolListChanged

`@McpToolListChanged` 注解用于处理服务端工具列表发生变更时的通知。

#### 基本用法 (Basic Usage)

```java
@Component
public class ToolListChangedHandler {

    @McpToolListChanged(clients = "tool-server")
    public void handleToolListChanged(List<McpSchema.Tool> updatedTools) {
        System.out.println("Tool list updated: " + updatedTools.size() + " tools available");
        
        // Update local tool registry
        toolRegistry.updateTools(updatedTools);
        
        // Log new tools
        for (McpSchema.Tool tool : updatedTools) {
            System.out.println("  - " + tool.name() + ": " + tool.description());
        }
    }
}
```

#### 异步处理 (Async Handling)

```java
@McpToolListChanged(clients = "tool-server")
public Mono<Void> handleAsyncToolListChanged(List<McpSchema.Tool> updatedTools) {
    return Mono.fromRunnable(() -> {
        // Process tool list update asynchronously
        processToolListUpdate(updatedTools);
        
        // Notify interested components
        eventBus.publish(new ToolListUpdatedEvent(updatedTools));
    }).then();
}
```

#### 客户端专属工具更新 (Client-Specific Tool Updates)

```java
@McpToolListChanged(clients = "dynamic-server")
public void handleDynamicServerToolUpdate(List<McpSchema.Tool> updatedTools) {
    // Handle tools from a specific server that frequently changes its tools
    dynamicToolManager.updateServerTools("dynamic-server", updatedTools);
    
    // Re-evaluate tool availability
    reevaluateToolCapabilities();
}
```

### @McpResourceListChanged

`@McpResourceListChanged` 注解用于处理服务端资源列表发生变更时的通知。

#### 基本用法 (Basic Usage)

```java
@Component
public class ResourceListChangedHandler {

    @McpResourceListChanged(clients = "resource-server")
    public void handleResourceListChanged(List<McpSchema.Resource> updatedResources) {
        System.out.println("Resources updated: " + updatedResources.size());
        
        // Update resource cache
        resourceCache.clear();
        for (McpSchema.Resource resource : updatedResources) {
            resourceCache.register(resource);
        }
    }
}
```

#### 带资源分析 (With Resource Analysis)

```java
@McpResourceListChanged(clients = "resource-server")
public void analyzeResourceChanges(List<McpSchema.Resource> updatedResources) {
    // Analyze what changed
    Set<String> newUris = updatedResources.stream()
        .map(McpSchema.Resource::uri)
        .collect(Collectors.toSet());
    
    Set<String> removedUris = previousUris.stream()
        .filter(uri -> !newUris.contains(uri))
        .collect(Collectors.toSet());
    
    if (!removedUris.isEmpty()) {
        handleRemovedResources(removedUris);
    }
    
    // Update tracking
    previousUris = newUris;
}
```

### @McpPromptListChanged

`@McpPromptListChanged` 注解用于处理服务端提示词列表发生变更时的通知。

#### 基本用法 (Basic Usage)

```java
@Component
public class PromptListChangedHandler {

    @McpPromptListChanged(clients = "prompt-server")
    public void handlePromptListChanged(List<McpSchema.Prompt> updatedPrompts) {
        System.out.println("Prompts updated: " + updatedPrompts.size());
        
        // Update prompt catalog
        promptCatalog.updatePrompts(updatedPrompts);
        
        // Refresh UI if needed
        if (uiController != null) {
            uiController.refreshPromptList(updatedPrompts);
        }
    }
}
```

#### 异步处理 (Async Processing)

```java
@McpPromptListChanged(clients = "prompt-server")
public Mono<Void> handleAsyncPromptUpdate(List<McpSchema.Prompt> updatedPrompts) {
    return Flux.fromIterable(updatedPrompts)
        .flatMap(prompt -> validatePrompt(prompt))
        .collectList()
        .doOnNext(validPrompts -> {
            promptRepository.saveAll(validPrompts);
        })
        .then();
}
```

## Spring Boot 集成 (Spring Boot Integration)

在 Spring Boot 自动配置下，客户端处理器会被自动检测并注册：

```java
@SpringBootApplication
public class McpClientApplication {
    public static void main(String[] args) {
        SpringApplication.run(McpClientApplication.class, args);
    }
}

@Component
public class MyClientHandlers {

    @McpLogging(clients = "my-server")
    public void handleLogs(LoggingMessageNotification notification) {
        // Handle logs
    }

    @McpSampling(clients = "my-server")
    public CreateMessageResult handleSampling(CreateMessageRequest request) {
        // Handle sampling
    }

    @McpProgress(clients = "my-server")
    public void handleProgress(ProgressNotification notification) {
        // Handle progress
    }
}
```

自动配置将：

1. 扫描带有 MCP 客户端注解的 Bean
2. 创建相应的规格
3. 将它们注册到 MCP 客户端
4. 同时支持同步和异步实现
5. 通过客户端专属处理器处理多个客户端

## 配置属性 (Configuration Properties)

配置客户端注解扫描器与客户端连接：

```yaml
spring:
  ai:
    mcp:
      client:
        type: SYNC  # or ASYNC
        annotation-scanner:
          enabled: true
        # Configure client connections - the connection names become clients values
        sse:
          connections:
            my-server:  # This becomes the clients
              url: http://localhost:8080
            tool-server:  # Another clients
              url: http://localhost:8081
        stdio:
          connections:
            local-server:  # This becomes the clients
              command: /path/to/mcp-server
              args:
                - --mode=production
```

> **重要**：注解中的 `clients` 参数必须与配置中定义的连接名一致。在上面的示例中，合法的 `clients` 值为：`"my-server"`、`"tool-server"` 和 `"local-server"`。

## 与 MCP 客户端一起使用 (Usage with MCP Client)

带注解的处理器会自动与 MCP 客户端集成：

```java
@Autowired
private List<McpSyncClient> mcpClients;

// The clients will automatically use your annotated handlers based on clients
// No manual registration needed - handlers are matched to clients by name
```

对于每个 MCP 客户端连接，`clients` 匹配的处理器都会被自动注册，并在相应事件发生时被调用。

## 其他资源 (Additional Resources)

- [[076 MCP Annotations|MCP 注解概览]]
- [[078 MCP Server Annotations|服务端注解]]
- [[079 MCP Special Parameters|特殊参数]]
- [[070 MCP Client Boot Starters|MCP 客户端启动器]]

## 2.1 变更提示（modern 连接上的客户端注解）

同一批方法也服务使用 MCP 2026-07-28（“modern”）协议修订版的连接，因此一个方法可以同时应答旧版和 modern 服务端：

- 在 modern 连接上，`@McpElicitation` 与 `@McpProgress` 方法按每次工具调用设置，可以接受该调用的 `ToolContext` 作为附加参数（见 [[079 MCP Special Parameters|ToolContext]]）。
- `@McpToolListChanged`、`@McpPromptListChanged`、`@McpResourceListChanged` 方法会为设置了 `listen=true` 的 modern 连接调用。
- `@McpSampling` 与 `@McpLogging` 方法不会为 modern 连接调用，因为 modern 客户端既不支持 sampling 也不支持 logging。
- 详情参见 [[070 MCP Client Boot Starters|Modern Connections]]。

## 相关笔记

- [[076 MCP Annotations]]
- [[078 MCP Server Annotations]]
- [[079 MCP Special Parameters]]
- [[070 MCP Client Boot Starters]]
