---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html
status: 已完成
---

# MCP 2026-07-28 ("Modern") 服务端 (Modern MCP Server Boot Starters)

> 原文：https://docs.spring.io/spring-ai/reference/api/mcp/mcp-modern-server-boot-starter-docs.html（Spring AI 2.1.0 Reference）

MCP 服务端 Boot starter 可以通过一个实现了 [2026-07-28 MCP 规范修订版](https://modelcontextprotocol.io/specification/2026-07-28) 的服务端，暴露你的工具、资源、提示词和补全。该修订版是协议的重新设计：

- 它是**无状态**的：没有 initialize 握手、没有会话。每个请求在其 `_meta` 块中携带协议版本和客户端能力，客户端通过 `server/discover` 了解服务端提供什么。
- 它**只用 POST**：请求以 JSON 文档应答，或在处理器于结果之前推送进度通知时以短生命周期的 `text/event-stream` 应答。
- 服务端发起的输入（elicitation、sampling、roots）是**多往返请求（MRTR）**：处理器以 `InputRequiredResult` 应答，客户端带着收集到的 `inputResponses` 和服务端密封的 `requestState` 重试同一调用。
- List-changed 和 resource-updated 通知通过专用的 `subscriptions/listen` 流投递。
- Ping 以及调用内 elicitation 或 sampling 不复存在。
- 日志已弃用且按请求：服务端只能在“客户端请求了日志”的那个请求的流上发送日志消息，见下文“迁移说明”。

通过 `spring.ai.mcp.server.protocol=MODERN` 选择 modern 服务端，可用于 WebMVC、WebFlux 和 STDIO。你在其他协议下使用的同一批注解 Bean 和 `ToolCallback` 原样提供服务。

> 注意：modern 服务端要求 MCP Java SDK `2.2.0` 系列或更高。两种 API 类型都支持：`spring.ai.mcp.server.type=SYNC`（默认）服务阻塞式 handler 方法，`type=ASYNC` 服务响应式方法，见“异步 API 类型”。

### WebMVC 服务端

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

```yaml
spring:
  ai:
    mcp:
      server:
        protocol: MODERN
        modern:
          mcp-endpoint: /mcp
```

### WebFlux 服务端

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webflux</artifactId>
</dependency>
```

```yaml
spring:
  ai:
    mcp:
      server:
        protocol: MODERN
```

### STDIO 服务端

```yaml
spring:
  ai:
    mcp:
      server:
        protocol: MODERN
        stdio: true
```

## 配置属性 (Configuration Properties)

通用属性（`spring.ai.mcp.server.name`、`version`、`instructions`、`type`、`capabilities.*`、`tool-callback-converter`、`tool-response-mime-type`）和 MCP 注解扫描属性与其他协议下的行为一致。`spring.ai.mcp.server.type` 选择编程模型：`SYNC`（默认）注册 `McpSync*` 原语和内存存储库，`ASYNC` 注册其 `McpAsync*` 孪生。

`spring.ai.mcp.server.tool-callback-converter=false` 阻止 `ToolCallback` Bean 被暴露为 MCP 工具。它不影响 `@McpTool`、`@McpResource`、`@McpPrompt` 或 `@McpComplete` 方法——那些由注解扫描属性 `spring.ai.mcp.server.annotation-scanner.enabled` 控制。`spring.ai.mcp.server.expose-mcp-client-tools=true` 会重新暴露应用 MCP 客户端的工具；对 modern 客户端连接，请先阅读 [[070 MCP Client Boot Starters|关于重新暴露工具的警告]]。

以下属性是 modern 服务端特有的。`mcp-endpoint`、`keep-alive-interval` 和 `max-request-size` 只适用于 WebMVC 和 WebFlux 传输，不适用于 STDIO。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.mcp.server.modern.mcp-endpoint` | 服务端监听的 HTTP 端点（仅 POST）。 | `/mcp` |
| `spring.ai.mcp.server.modern.supported-versions` | `_meta` 中接受、并由 `server/discover` 公布的协议版本。 | `2026-07-28` |
| `spring.ai.mcp.server.modern.discover-ttl` | 客户端可缓存 `server/discover` 结果的时长。0 禁用缓存。 | `0` |
| `spring.ai.mcp.server.modern.discover-cache-scope` | 谁可复用缓存的 `server/discover` 结果：`PRIVATE` 或 `PUBLIC`。 | `PRIVATE` |
| `spring.ai.mcp.server.modern.list-ttl` | 客户端可缓存 `tools/list`、`prompts/list`、`resources/list`、`resources/templates/list` 结果的时长。 | `0` |
| `spring.ai.mcp.server.modern.list-cache-scope` | 谁可复用缓存的列表结果。 | `PRIVATE` |
| `spring.ai.mcp.server.modern.page-size` | 内存存储库每页返回的最大条目数。不设置则一页返回全部。 | 不设置 |
| `spring.ai.mcp.server.modern.keep-alive-interval` | 流式响应上 keep-alive 注释的间隔。0 禁用。 | `30s` |
| `spring.ai.mcp.server.modern.max-request-size` | 接受的最大请求体大小。 | `16MB` |
| `spring.ai.mcp.server.modern.request-state-secret` | 用于密封多往返 `requestState` 的密钥，至少 32 字节。负载均衡器后的每个实例都要设置相同的值。未设置时使用每实例随机密钥，重试必须到达同一实例。 | - |
| `spring.ai.mcp.server.modern.request-state-ttl` | 密封的 `requestState` 的有效期。 | `10m`（SDK 默认） |
| `spring.ai.mcp.server.modern.subscriptions` | 是否提供 `subscriptions/listen`。 | `true` |
| `spring.ai.mcp.server.modern.resource-subscribe` | 服务端是否公布按资源订阅（`resources.subscribe`）。 | `false` |

## 编程模型 (Programming Model)

### 工具、资源、提示词与补全 (Tools, Resources, Prompts and Completions)

带 `@McpTool`、`@McpResource`、`@McpPrompt`、`@McpComplete` 方法的 Bean，以及 `ToolCallback`、`ToolCallbackProvider` Bean，其暴露方式与无状态服务端上完全一致。方法保留其返回类型。用旧版 `McpSchema` 类型标注的结果在出口处转换为 modern schema，因此同一组 Bean 可同时服务两代服务端。

转换是兼容下限而非上限。每个原语也直接接受 modern 类型，且原样透传：

| 原语 | modern 参数 | modern 返回类型 |
| --- | --- | --- |
| `@McpTool` | `McpModernRequestContext`、`McpRequestContext`、`McpSyncNotifier`、`CallToolRequest` | `CallToolOutcome`（`CallToolResult` 或 `InputRequiredResult`） |
| `@McpResource` | `McpModernRequestContext`、`McpRequestContext`、`McpSyncNotifier`、`ReadResourceRequest` | `ReadResourceOutcome`（带 `ttlMs` 与 `cacheScope` 的 `ReadResourceResult`，或 `InputRequiredResult`） |
| `@McpPrompt` | `McpModernRequestContext`、`McpRequestContext`、`McpSyncNotifier`、`GetPromptRequest` | `GetPromptOutcome`（`GetPromptResult` 或 `InputRequiredResult`） |
| `@McpComplete` | `McpModernRequestContext`、`McpRequestContext`、`CompleteRequest` | `CompleteResult` |

`type=ASYNC` 下通知器是 `McpAsyncNotifier`，每个返回类型都可以包在 `Mono` 里；见“异步 API 类型”。

凡是某个特性没有旧版等价物，就使用 modern 类型：任何原语上的多往返请求，以及资源读取上的按响应缓存提示。

缓存提示是静态的资源可以直接在注解上设置。`ttlMs`（默认 `0`，不可缓存）和 `cacheScope`（默认 `PRIVATE`）会应用到回调转换的每个旧版返回值。返回 modern `ReadResourceResult` 的方法保留它自己构建的提示。在旧版服务端上这些属性被忽略并在启动时告警。

```java
@McpResource(uri = "catalog://products", ttlMs = 60_000, cacheScope = CacheScope.PUBLIC)
public String products() {
    return catalog.asJson();
}
```

```java
@McpResource(uri = "catalog://products", name = "products", description = "Product catalog")
public ReadResourceResult products(String uri) {
    return ReadResourceResult.builder(List.of(TextResourceContents.builder(uri, loadCatalog()).build()))
        .ttlMs(60_000)
        .cacheScope(CacheScope.PUBLIC)
        .build();
}
```

基于会话的服务端的双向参数（`McpSyncServerExchange`、`McpSyncRequestContext`）不可用，因为没有可回调的会话。声明它们的方法会被跳过并告警。

### 请求上下文 (Request Context)

工具、资源、提示词或补全方法可以声明 `McpModernRequestContext` 参数。它提供对协议版本、客户端能力与 info、请求 `_meta`、进度 token、传输上下文和多往返字段的访问。其中没有任何东西会阻塞，因此同一个类型服务同步和异步方法；`McpModernSyncRequestContext` 是它的别名，同步方法可以改用它。声明上下文不改变响应形态：方法仍以纯 JSON 结果应答。

### 进度与流式响应 (Progress and Streaming Responses)

在 modern 协议上，处理器选择其响应的形态——单个结果，或以结果结尾的通知流——服务端绝不把一种变成另一种。注解方法通过签名做同样的选择：声明 SDK `McpSyncNotifier` 参数的工具、资源或提示词方法以流式响应（`text/event-stream`）提供服务，它推送的通知在结果之前到达客户端。没有该参数的方法就是纯结果，无论还声明了什么。补全方法总是纯结果，不能声明通知器。

```java
@McpTool(name = "index", description = "Indexes the given paths")
public String index(McpSyncNotifier notifier, @McpToolParam(description = "paths") List<String> paths) {
    for (int i = 0; i < paths.size(); i++) {
        notifier.progress(i + 1, (double) paths.size(), paths.get(i));
        index(paths.get(i));
    }
    return "Indexed " + paths.size() + " paths";
}
```

> 注意：形态由签名固定，而不是由请求决定：声明了通知器的方法每次调用都以 `text/event-stream` 应答，正如返回 `McpSyncResponse.streaming` 的 SDK handler。只有请求在 `_meta` 中携带了 `progressToken` 时进度通知才会被投递；`McpModernRequestContext.progressToken()` 可知是否有，没有它时流中只有结果。只在方法确实报告进度的地方声明通知器。

### 多往返请求 (Multi Round-Trip Requests)

要向客户端索取输入，从工具、资源或提示词方法返回 `InputRequiredResult`。客户端带着答案重试调用，答案通过上下文的 `inputResponses()` 和 `inputResponse(key, type)` 暴露；后者在客户端尚未回答的首次调用返回 `null`。你附加的 `requestState` 由服务端密封并在重试时验证，因此无法篡改。

```java
@McpTool(name = "book", description = "Books a table")
public CallToolOutcome book(McpModernRequestContext ctx, @McpToolParam(description = "guests") int guests) {
    ElicitResult confirmation = ctx.inputResponse("confirm", ElicitResult.class);
    if (confirmation == null) {
        return InputRequiredResult.builder()
            .elicit("confirm", ElicitFormRequest.builder("Book a table for " + guests + "?",
                    Map.of("type", "object", "properties", Map.of("ok", Map.of("type", "boolean")))).build())
            .requestState("guests=" + guests)
            .build();
    }
    boolean booked = confirmation.action() == ElicitResult.Action.ACCEPT
            && Boolean.TRUE.equals(confirmation.content().get("ok"));
    return CallToolResult.builder().addContent(TextContent.builder(booked ? "Booked" : "Not booked").build()).build();
}
```

elicitation 的答案是 `ElicitResult`，因此方法在行动前检查其 action：用户也可能拒绝或取消。

只需要原始字段的方法可以改为声明 modern 请求类型（`CallToolRequest`、`ReadResourceRequest` 或 `GetPromptRequest`）。

### 必需的客户端能力 (Required Client Capabilities)

modern 客户端在每个请求中声明其能力，服务端只能索取请求声明了其能力的输入。在 `@McpTool`、`@McpResource` 或 `@McpPrompt` 的 `requiredCapabilities` 中声明方法离不开的能力：

```java
@McpTool(name = "summarize", description = "Asks the client's model for a summary",
        requiredCapabilities = McpClientCapability.SAMPLING)
public CallToolOutcome summarize(McpModernRequestContext ctx) {
    ...
}
```

服务端在方法运行前检查该属性，对缺少任何所需能力的请求以 JSON-RPC 错误 `-32021 Missing required client capability` 应答，并列出缺失项。方法不运行，声明 `McpSyncNotifier` 的方法也不会打开流。

方法可以不用的输入无需声明：只在 `ctx.clientCapabilities()` 声明了它（如 `supportsSampling()`）时才索取，否则回退。

返回 `InputRequiredResult` 来索取未声明能力的方法仍会得到 `-32021`，但要到它运行之后。某方法首次发生这种情况时，会有一条建议使用该属性的警告。声明了 `requiredCapabilities` 却返回无法承载 `InputRequiredResult` 的类型的方法，在启动时被警告。该属性覆盖 roots、sampling 以及表单和 URL elicitation；依赖 `experimental` 或扩展能力的方法请用 SDK `ClientCapabilities` 编程式注册。旧版服务端像忽略资源缓存提示一样忽略该属性并告警。

### 异步 API 类型 (The Asynchronous API Type)

`spring.ai.mcp.server.type=ASYNC` 把注解方法、存储库和 `ToolCallback` 适配器切换到其响应式孪生。方法可以返回 `Mono`、`CompletableFuture` 或 `CompletionStage`，或同步模型接受的任何返回类型（modern 或旧版）的 `Publisher`。

一个 MCP 请求只有一个结果，这决定了流的规则。声明返回 `Flux` 的方法在启动时被拒绝；请返回结果的 `Mono`，例如 `Mono<List<String>>` 或 `Mono<CompleteResult>`。声明返回 `Publisher` 或 `Object` 的方法按其返回值解析，因此两者背后的 `Mono` 是单值，而发出多个元素的 publisher 会让调用失败而不是丢元素。工具把失败报告为错误结果，资源、提示词或补全以 `-32603` 应答。

方法通过声明 SDK `McpAsyncNotifier` 推送进度，其方法返回 `Mono<Void>`；与 `McpSyncNotifier` 一样，仅该参数就让响应成为流。请求上下文是同一个 `McpModernRequestContext`。

```java
@McpTool(name = "index", description = "Indexes the given paths")
public Mono<String> index(McpAsyncNotifier notifier, @McpToolParam(description = "paths") List<String> paths) {
    return Flux.range(0, paths.size())
        .concatMap(i -> notifier.progress(i + 1, (double) paths.size(), paths.get(i)).then(index(paths.get(i))))
        .then(Mono.just("Indexed " + paths.size() + " paths"));
}
```

纯阻塞式返回类型在异步服务端上也被接受。方法随后经 `McpModernAsyncUtils.fromBlocking` 运行：请求以阻塞方式被服务时（WebMVC 传输）在调用线程上运行，否则在 Reactor 的 `boundedElastic` 调度器上运行，因此 WebFlux 事件循环绝不被阻塞。`ToolCallback` Bean 以同样方式包装。反过来，同步服务端会跳过带异步返回类型（`Mono`、`Flux` 或其他 `Publisher`、`CompletionStage`）的方法并告警。声明了另一种编程模型的通知器的方法同样被跳过并告警，在直接构建其回调时被拒绝。

异步服务端从异步存储库提供相同的原语：`McpAsyncToolRepository`、`McpAsyncResourceRepository`、`McpAsyncPromptRepository`，默认由 `InMemoryAsyncToolRepository`、`InMemoryAsyncResourceRepository`、`InMemoryAsyncPromptRepository` 支撑，并由下文所述的 `McpAsyncTool`、`AsyncResourceRegistration`、`AsyncResourceTemplateRegistration`、`McpAsyncPrompt` 列表 Bean 供给。类型属性只挑选这些默认值：任一形态的存储库 Bean 都可在任一类型上提供服务，这让 `type=SYNC` 的应用可以从非阻塞存储库提供某个原语。同一原语的同步和异步存储库 Bean 各一个会让应用启动失败。存储库只读取自己形态的列表 Bean。另一种类型的列表 Bean（例如 `type=ASYNC` 上的 `List<McpSyncTool>`）在内存存储库服务该原语时会让应用启动失败。与应用定义的另一形态存储库并存时（例如 `type=ASYNC` 上的注解方法旁边有 `McpSyncToolRepository` Bean），服务端启动并记录警告，因为这样的存储库可能是有意提供自己的目录。

> 注意：两种类型的传输相同。`type=ASYNC` 下 WebFlux 传输端到端非阻塞；WebMVC 传输在容器线程上订阅并等待结果（与同步 handler 相同），因此那里 `McpRequestContext.isBlocking()` 为 `true`。

### 运行时变更与订阅 (Runtime Changes and Subscriptions)

每个原语由一个 SDK 存储库 Bean 提供服务：`McpSyncToolRepository`、`McpSyncResourceRepository`、`McpSyncPromptRepository`。存储库列出定义，并把定义连同其 handler 一起查找：`McpSyncTool`、`McpSyncPrompt`、`McpSyncResource` 是 SDK 的“定义+handler”配对，服务端自行校验请求并派发到 handler。除非你自己定义该类型的 Bean，否则自动配置为每个原语注册一个内存存储库（`InMemorySyncToolRepository`、`InMemorySyncResourceRepository`、`InMemorySyncPromptRepository`）以及支撑 `subscriptions/listen` 的 `McpChangeFeed`。注入内存存储库可在运行时增删原语；匹配的 list-changed 通知会广播给监听的客户端。调用 `InMemorySyncResourceRepository.resourceUpdated(uri)` 可通知订阅者资源变更。`type=ASYNC` 下内存存储库是 `InMemoryAsyncToolRepository`、`InMemoryAsyncResourceRepository`、`InMemoryAsyncPromptRepository`，带有相同的 `add`、`remove`、`resourceUpdated(uri)` 方法。

#### 原语列表 Bean (The Primitive List Beans)

注解方法和 `ToolCallback` Bean 不会直接到达服务端。自动配置把它们发布为 SDK 原语类型的列表 Bean，内存存储库由这些列表构建。列表是扫描侧与存储库侧之间的契约：你自己定义的存储库可以基于同样的列表构建（如下文“按调用方过滤”中的包装器），你自己定义的列表 Bean 会并入内存存储库。

| Bean 类型 | 来源 | 消费方 |
| --- | --- | --- |
| `List<McpSyncTool>` | `@McpTool` 方法（Bean `modernTools`）、`ToolCallback` 与 `ToolCallbackProvider` Bean（Bean `modernSyncTools`） | `InMemorySyncToolRepository` |
| `List<SyncResourceRegistration>` | 带普通 URI 的 `@McpResource` 方法（Bean `modernResources`） | `InMemorySyncResourceRepository` |
| `List<SyncResourceTemplateRegistration>` | 带 URI 模板的 `@McpResource` 方法（Bean `modernResourceTemplates`） | `InMemorySyncResourceRepository` |
| `List<McpSyncPrompt>` | `@McpPrompt` 方法（Bean `modernPrompts`） | `InMemorySyncPromptRepository` |

`SyncResourceRegistration` 和 `SyncResourceTemplateRegistration` 把资源或模板定义与它的 `McpSyncResource` 配对（后者自身不带定义）。`type=ASYNC` 下契约相同，只是换成异步孪生：`List<McpAsyncTool>`（Bean `modernAsyncTools` 和 `modernAsyncToolCallbacks`）、`List<AsyncResourceRegistration>`（`modernAsyncResources`）、`List<AsyncResourceTemplateRegistration>`（`modernAsyncResourceTemplates`）、`List<McpAsyncPrompt>`（`modernAsyncPrompts`），由 `InMemoryAsync*Repository` Bean 消费。每种列表类型可以有多个 Bean，因此请像下面的示例那样以 `ObjectProvider<List<McpSyncTool>>` 注入并展平。

```java
@Autowired InMemorySyncToolRepository tools;

void addLater() {
    tools.add(McpSyncTool.of(
        Tool.builder("late", Map.of("type", "object")).description("Added at runtime").build(),
        (ctx, request) -> McpSyncResponse.result(
            CallToolResult.builder().addContent(TextContent.builder("late").build()).build())));
}
```

#### 补全 (Completions)

补全没有自己的列表 Bean 和存储库。补全处理器随它所补全的提示词或资源模板一起旅行，提示词和资源存储库据此服务 `completion/complete`。每个 `@McpComplete` 方法挂到它指名的 `@McpPrompt` 方法或 `@McpResource` 模板上，找不到时应用启动失败；静态资源没有变量，因此指名其 URI 同样失败。其提示词或模板方法被跳过的补全（例如 `type=SYNC` 上带异步返回类型的方法）也会被跳过并告警。一个方法补全其提示词或模板的每个参数，参数名从 `CompleteRequest.argument().name()` 读取。

代码定义的提示词或模板通过 `withCompletionHandler` 拿到处理器，在 `McpSyncPrompt` 或 `SyncResourceTemplateRegistration` 上（及其异步孪生）：

```java
@Bean
List<SyncResourceTemplateRegistration> cityResources() {
    return List.of(SyncResourceTemplateRegistration
        .of(ResourceTemplate.builder("weather://{city}", "weather").build(), this::readWeather)
        .withCompletionHandler((ctx, request) -> CompleteResult.of(
            new CompleteResult.Completion(cities.startingWith(request.argument().value())))));
}
```

服务端对不认识的提示词或模板、以及提示词或模板未声明的参数以 `-32602` 应答；没有处理器的提示词或模板返回空值。`spring.ai.mcp.server.capabilities.completion=false` 以 `completionSupported(false)` 构建内存提示词和资源存储库，服务端随后既不公布 `completions` 也不应答 `completion/complete`。

> 注意：按 Spring AI 2.1.0-RC2 方式注册补全的应用请参见 [[114 Upgrade Notes|升级说明]]中的“Modern MCP 服务端”一节。

#### 按调用方过滤 (Filtering per Caller)

要在不放弃注解目录的前提下给每个调用方看不同的子集，定义自己的存储库 Bean：用自动配置本会使用的同一批列表 Bean 构建内存存储库并包装它。由于存在 `McpSyncToolRepository` Bean，自动配置的内存存储库退让。过滤 `list` 并从 `find` 返回 `null` 的包装器会完全隐藏一个原语：它不被列出，对它的调用、读取或获取以 `Unknown tool`、`Unknown resource`、`Unknown prompt`（`-32602`）应答，如同原语不存在。包装器通过 `McpRequestContext` 收到的传输上下文是空的，除非有 `McpTransportContextExtractor<ServerRequest>` Bean 填充它（见“自定义服务端与传输”）。下面的示例用 `McpTransportContexts.header(ctx, name)` 读取 `X-Role`，因此需要一个复制该请求头的提取器：

```java
@Bean
McpTransportContextExtractor<ServerRequest> roleHeaderExtractor() {
    return request -> McpTransportContexts.fromHeaders(List.of("X-Role"), request.headers().asHttpHeaders()::get);
}
```

请求头的可信度取决于设置它的东西：客户端可以发送任意 `X-Role`，因此这样的过滤器应该放在网关或“认证调用方后覆写请求头”的安全过滤器之后。

```java
@Bean
McpSyncToolRepository toolRepository(ObjectProvider<List<McpSyncTool>> tools, McpChangeFeed changes) {
    McpSyncToolRepository inMemory = InMemorySyncToolRepository.builder()
        .tools(tools.stream().flatMap(List::stream).toList())
        .changeBroadcaster(changes)
        .build();
    return new McpSyncToolRepository() {

        @Override
        public ToolsPage list(McpRequestContext ctx, String cursor) {
            ToolsPage page = inMemory.list(ctx, cursor);
            List<Tool> allowed = page.tools().stream().filter(tool -> allowed(ctx, tool)).toList();
            return new ToolsPage(allowed, page.nextCursor(), page.ttlMs(), CacheScope.PRIVATE);
        }

        @Override
        public McpSyncTool find(McpRequestContext ctx, String name) {
            McpSyncTool tool = inMemory.find(ctx, name);
            return tool != null && allowed(ctx, tool.definition()) ? tool : null;
        }

        private boolean allowed(McpRequestContext ctx, Tool tool) {
            return "admin".equals(McpTransportContexts.header(ctx, "x-role")) || !tool.name().startsWith("admin_");
        }
    };
}
```

`ObjectProvider` 收集每个 `List<McpSyncTool>` Bean，因此包装器既服务注解工具也服务 `ToolCallback`。依赖调用方的列表必须以 `cacheScope: private` 返回（如上），让共享缓存绝不会把一个调用方的视图端给另一个。在存储库分页之后才过滤页面的包装器可能返回短页；请在分页前过滤，或不设置 `spring.ai.mcp.server.modern.page-size` 让所有内容一页返回。`subscriptions/listen` 上的资源订阅由 SDK 匹配、不咨询存储库，因此被隐藏资源的更新通知仍会到达订阅其 URI 的客户端。要按调用方收窄它们，请在 `McpServerCustomizer<McpServer.Builder>` 中用 `restrictSubscriptions(...)` 设置 `SubscriptionRestriction`。

> 重要：`supportsCompletion()` 以及资源存储库上的 `findTemplate` 是 SDK 接口的默认方法，因此提示词或资源包装器必须委托它们，否则会静默关闭补全。相应地，包装器从 `find` 隐藏的提示词、或从 `findTemplate` 隐藏的模板，也会对补全隐藏。

#### 自定义存储库 (Custom Repositories)

要用自己的存储（数据库、远程目录、工具网关）支撑某个原语，实现 SDK 存储库接口并定义为 Bean。接口有两个方法 `list` 和 `find`；资源存储库另有 `listTemplates` 和 `supportsSubscribe`，且 `find(ctx, uri)` 同时服务已列出的资源和模板匹配。提示词和资源存储库只在 `supportsCompletion()` 返回 `true` 时服务 `completion/complete`。提示词的补全处理器来自 `find` 返回的 `McpSyncPrompt`，资源模板的补全处理器来自 `findTemplate(ctx, uriTemplate)` 返回的 `McpSyncResourceTemplate`。`supportsCompletion()` 和 `findTemplate` 是默认关闭补全的默认方法，因此补全提示词的提示词存储库要覆盖 `supportsCompletion()`，补全模板的资源存储库两者都要覆盖。该原语的内存存储库退让，原语列表不再为它收集，于是你的存储库是唯一事实来源。其他原语的存储库不受影响。页面的 `ttlMs` 和 `cacheScope` 留 `null` 时取自 `spring.ai.mcp.server.modern.list-ttl` 和 `list-cache-scope`。

```java
@Component
public class CatalogToolRepository implements McpSyncToolRepository {

    private final ToolCatalog catalog;

    public CatalogToolRepository(ToolCatalog catalog) {
        this.catalog = catalog;
    }

    @Override
    public ToolsPage list(McpRequestContext ctx, String cursor) {
        ToolCatalog.Page page = catalog.page(tenant(ctx), cursor, 100);
        return new ToolsPage(page.tools(), page.nextCursor(), null, CacheScope.PRIVATE);
    }

    @Override
    public McpSyncTool find(McpRequestContext ctx, String name) {
        ToolCatalog.Entry entry = catalog.find(tenant(ctx), name);   // definition + handler, on call
        return entry != null ? McpSyncTool.of(entry.tool(), entry::call) : null;
    }

    private String tenant(McpRequestContext ctx) {
        return McpTransportContexts.header(ctx, "x-tenant");
    }
}
```

`McpSyncTool` 或 `McpSyncPrompt` 还可以用 `of(definition, requiredCapabilities, handler)` 声明它离不开的客户端能力——`requiredCapabilities` 属性的编程式对应物；服务端在 handler 运行前以 `-32021` 应答未声明它们的客户端。`McpSyncResource` 用 `of(requiredCapabilities, handler)` 接受它们，`SyncResourceRegistration.of(resource, requiredCapabilities, handler)` 和 `SyncResourceTemplateRegistration.of(...)` 对注册的资源同样如此。实现某个异步 SDK 接口（`McpAsyncToolRepository`、`McpAsyncResourceRepository`、`McpAsyncPromptRepository`）的存储库以同样方式在任一 `type` 上提供服务；其 `list` 和 `find` 返回 `Mono`，空的 `find` 表示“未找到”。

### 自定义服务端与传输 (Customizing the Server and the Transport)

- `McpServer.Builder` 可在服务端构建前用 `McpServerCustomizer<McpServer.Builder>` 定制。用它添加扩展特性或替换 request state 编解码器。
- 传输构建器可用 `McpServerCustomizer<WebMvcModernServerTransport.Builder>` 和 `McpServerCustomizer<WebFluxMcpTransport.Builder>` 定制。
- 所有匹配的定制器 Bean 都会被应用，按 `@Order` 或 `Ordered` 排序。
- `RequestStateCodec` Bean 替换由属性配置的 HMAC 编解码器。
- HTTP 传输默认用 SDK 的 `DefaultServerTransportSecurityValidator` 校验每个请求的请求头，它不允许任何 origin，因此对携带 `Origin` 头的请求（例如来自浏览器页面的请求）一律以 `403` 应答。`ServerHttpHeaderValidator` Bean 可替换它，例如用允许的 origin 和 host 构建的 `DefaultServerTransportSecurityValidator`，或 `ServerHttpHeaderValidator.NOOP` 关闭检查。
- handler、存储库和 `ToolCallback` 看到的 `McpTransportContext` 默认为空：除非应用放入，任何请求头、cookie 或凭据都不会到达它们。`McpTransportContextExtractor<ServerRequest>` Bean 从传入请求派生上下文；`McpTransportContexts.fromHeaders(names, request.headers().asHttpHeaders()::get)` 把指定请求头复制到 `McpTransportContexts.HEADERS` 下，`McpTransportContexts.header(ctx, name)` 从那里读取。在 WebMVC 上，提取器也是只解析一次调用方（例如从 `ServerRequest.principal()`）并存储 principal 而非原始请求头的地方。在 WebFlux 上提取器运行在事件循环中且 `ServerRequest.principal()` 返回 `Mono`，因此无法在不阻塞的情况下在那里解析 principal。要把密封的 `requestState` 也绑定到该 principal，请定义用 `HmacRequestStateCodec.builder().principalExtractor(...)` 构建的 `RequestStateCodec` Bean；自动配置的编解码器只把状态绑定到方法和原语。
- 传输就是普通的 `WebMvcModernServerTransport` 和 `WebFluxMcpTransport` Bean，需要更多控制时可以从 `McpRequestManager` 手动构建。

## 迁移说明 (Migration Notes)

与基于会话的服务端相比：

- `ctx.elicit(...)`、`ctx.sample(...)`、`ctx.roots()`、`ctx.ping()` 没有直接等价物。elicitation、sampling 和 roots 是多往返请求；`ping` 已消失。
- 日志已弃用且按请求：客户端通过请求 `_meta` 的 `io.modelcontextprotocol/logLevel` 键选择加入，`McpModernRequestContext.requestMeta()` 暴露它。声明了通知器的方法随后可以在该请求的流上用 `notifier.notify(McpSchema.METHOD_NOTIFICATION_MESSAGE, new McpSchema.LoggingMessageParams(...))` 发送日志消息。
- 进度需要流式响应，方法通过声明 `McpSyncNotifier`（`type=ASYNC` 下为 `McpAsyncNotifier`）选择加入；`McpModernRequestContext` 只携带请求数据。
- 支持 `type=ASYNC`：响应式方法返回 `Mono`，阻塞式方法被移出事件循环；见“异步 API 类型”。
- 客户端必须发送与请求体一致的 `Mcp-Method`、`MCP-Protocol-Version` 请求头，以及 `tools/call`、`prompts/get`、`resources/read` 的 `Mcp-Name` 请求头。不一致的请求以 JSON-RPC 错误 `-32020` 被拒绝。
- `server/discover` 取代 `initialize`；其缓存提示和列表缓存提示由上文属性控制。

## 相关笔记

- [[069 MCP Overview]]
- [[070 MCP Client Boot Starters]]
- [[071 MCP Server Boot Starters]]
- [[114 Upgrade Notes]]
