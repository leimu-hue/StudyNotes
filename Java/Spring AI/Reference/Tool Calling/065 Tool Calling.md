---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/tools.html
status: 已完成
---

# 工具调用 (Tool Calling)

> 原文：https://docs.spring.io/spring-ai/reference/api/tools.html（Spring AI 2.0.2 Reference）

**工具调用（Tool calling）**——即 AI 模型能够调用应用定义的函数并基于其结果采取行动的能力——是智能体（agentic）AI 系统的基本构建块。一个只能生成文本的模型是聊天机器人；一个能够发现信息、采取行动，并不断循环直到达成目标的模型才是智能体。

![智能体循环](https://docs.spring.io/spring-ai/reference/_images/tools/spring-ai-agent-loop.png)

工具用于两大类目的：

- **信息检索**——用来自数据库、Web 服务、文件系统或搜索引擎的数据增强模型的知识。例如：获取当前天气、查询客户记录、检索最新新闻。
- **采取行动**——在你的系统中执行操作。例如：发送邮件、预订航班、更新记录、触发工作流。

尽管我们常说「工具调用」是模型的一项能力，但拥有工具调用逻辑的其实是应用。模型可以请求一次工具调用并提供输入参数；执行工具并返回结果则由应用负责。模型永远不会获得对你工具背后 API 的直接访问权——这是一个关键的安全考量。

## 架构概览 (Architecture Overview)

Spring AI 2.0 把工具调用循环变成了 `ChatClient` 顾问器链中一等公民、可组合的组件。整体流程如下：

1. 你定义工具（见[定义工具](#定义工具-defining-tools)），并把它们传给 `ChatClient`。
2. `ChatClient` 自动注册一个驱动该循环的 `ToolCallingAdvisor`（见[工具调用循环](#工具调用循环-the-tool-calling-loop)）。
3. 模型决定要调用哪些工具；`ToolCallingManager` 执行它们；循环持续进行，直到模型产生一个不含工具调用的响应。
4. 链中的其他顾问器——对话记忆、可观测性、重试、自定义逻辑——通过与循环交互的唯一一个调节项来与它组合：**顾问器顺序**（见[对话记忆与工具循环](#对话记忆与工具循环-memory-and-the-tool-loop)）。

> **注意**：该架构取代了 Spring AI 1.x 中按 `ChatModel` 各自实现的工具执行循环。直接调用 `ChatModel` 在底层用例中仍然受支持——参见[[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling|ChatModel 工具调用]]。

> **提示**：查看[[Java/Spring AI/Reference/Models/chat/016 Chat Models Comparison|对话模型对比（Chat Model Comparisons）]]，了解哪些模型支持工具调用。

## 快速开始 (Quick Start)

通过给方法加上 `@Tool` 注解来定义一个工具：

```java
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.context.i18n.LocaleContextHolder;

class DateTimeTools {

    @Tool(description = "Get the current date and time in the user's timezone")
    String getCurrentDateTime() {
        return LocalDateTime.now().atZone(LocaleContextHolder.getTimeZone().toZoneId()).toString();
    }

    @Tool(description = "Set a user alarm for the given time, provided in ISO-8601 format")
    void setAlarm(String time) {
        LocalDateTime alarmTime = LocalDateTime.parse(time, DateTimeFormatter.ISO_DATE_TIME);
        System.out.println("Alarm set for " + alarmTime);
    }
}
```

通过 `.tools()` 把这些工具传给 `ChatClient`，并问一个需要它们的问题：

```java
ChatModel chatModel = ...

String response = ChatClient.create(chatModel)
        .prompt("Can you set an alarm 10 minutes from now?")
        .tools(new DateTimeTools())
        .call()
        .content();
```

模型会决定先调用 `getCurrentDateTime()`，再用计算出的时间调用 `setAlarm(...)`。Spring AI 会自动处理完整的往返过程。

## 定义工具 (Defining Tools)

Spring AI 提供了三种定义工具的方式，从最高层到最显式：

| 风格 | 适用场景 | 章节 |
| --- | --- | --- |
| 声明式 `@Tool` | 你拥有该方法的源码，并希望尽可能少的样板代码 | [声明式](#声明式tool-declarative-tool) |
| `MethodToolCallback` | 你需要对基于方法的工具进行编程式控制 | [编程式：方法](#编程式methodtoolcallback-programmatic-methodtoolcallback) |
| `FunctionToolCallback` | 你想暴露一个 `Function` / `Supplier` / `Consumer` lambda 或方法引用 | [编程式：函数](#编程式functiontoolcallback-programmatic-functiontoolcallback) |

这三种方式都会产出 `ToolCallback` 实例，这些实例会流经同一个循环。你可以自由混用这些风格。

### 声明式：`@Tool` (Declarative: `@Tool`)

给任意方法——public、包级私有、private；静态或实例方法——加上 `@Tool` 注解：

```java
class WeatherTools {

    @Tool(description = "Get the current weather for a given city")
    public String getWeather(String city) {
        return weatherService.fetch(city);
    }
}
```

`@Tool` 注解支持：

- `name` —— 工具名称。默认为方法名。在提供给某个模型的工具集合中必须唯一。
- `description` —— 工具做什么以及何时使用它。强烈建议提供；没有它，模型就无从判断何时调用该工具。
- `returnDirect` —— 把结果直接返回给调用方，而不是再喂回给模型。参见[直接返回](#直接返回-return-direct)。
- `resultConverter` —— 要使用的 `ToolCallResultConverter`。参见[结果转换](#结果转换-result-conversion)。

> **注意**：对于 AOT 编译（GraalVM native image），包含 `@Tool` 方法的类必须是 Spring Bean（例如 `@Component`）。否则，请为它加上 `@RegisterReflection(memberCategories = MemberCategory.INVOKE_DECLARED_METHODS)` 注解。

为各参数添加 `@ToolParam` 注解以提供描述：

```java
class WeatherTools {

    @Tool(description = "Get the weather for a city at a specific time")
    public String getWeather(
            @ToolParam(description = "City name") String city,
            @ToolParam(description = "Time in ISO-8601 format", required = false) String at) {
        return weatherService.fetch(city, at);
    }
}
```

默认所有参数都是必需的。`@ToolParam(required = false)` 或 `@Nullable` 可让参数变为可选。完整的 schema 自定义选项参见 [JSON Schema](#json-schema)。

### 编程式：`MethodToolCallback` (Programmatic: `MethodToolCallback`)

对于动态工具注册——当你无法控制源类，或想在运行时构建工具定义时——请使用 `MethodToolCallback`：

```java
Method method = ReflectionUtils.findMethod(WeatherTools.class, "getWeather", String.class);

MethodToolCallback callback = MethodToolCallback.builder()
    .toolDefinition(ToolDefinitions.builder(method)
        .description("Get the current weather for a given city")
        .build())
    .toolMethod(method)
    .toolObject(new WeatherTools())
    .build();
```

`toolObject` 对实例方法是必需的，对静态方法是可选的。完整的 builder API 参见[工具规范参考](#工具规范参考-tool-specification-reference)。

### 编程式：`FunctionToolCallback` (Programmatic: `FunctionToolCallback`)

对于由 `Function`、`Supplier`、`Consumer` 或 `BiFunction`（包括 lambda 与方法引用）支撑的工具，请使用 `FunctionToolCallback`：

```java
FunctionToolCallback callback = FunctionToolCallback.builder("currentWeather", weatherService::getWeather)
    .description("Get the weather in location")
    .inputType(WeatherRequest.class)
    .build();
```

该工厂方法接收一个名称和函数引用，builder 则设置描述与输入类型（用于生成 JSON schema）。

### `ToolCallback` Bean (`ToolCallback` Beans)

Spring AI 会自动发现应用上下文中的 `ToolCallback` Bean，并通过 `ToolCallbackResolver` 暴露它们以支持按名称查找。你可以把工具一次性定义为 `@Bean`，然后在需要的地方注入它：

```java
@Configuration(proxyBeanMethods = false)
class WeatherToolsConfig {

    @Bean
    ToolCallback currentWeather(WeatherService weatherService) {
        return FunctionToolCallback.builder("currentWeather", weatherService::getWeather)
            .description("Get the weather in location")
            .inputType(WeatherRequest.class)
            .build();
    }
}
```

注入该 Bean 并传给 `ChatClient`：

```java
@Autowired ToolCallback currentWeather;

ChatClient.create(chatModel)
    .prompt("What's the weather in Copenhagen?")
    .tools(currentWeather)
    .call()
    .content();
```

> **注意**：Spring AI 2.0 移除了 `SpringBeanToolCallbackResolver` 模式，该模式允许通过 `toolNames(...)` 按名称解析裸 `Function` Bean。现在工具必须注册为显式的 `ToolCallback` Bean。参见[[Java/Spring AI/114 Upgrade Notes|从 1.x 升级工具调用到 2.0（Upgrading Tool Calling from 1.x to 2.0）]]。

## 向 ChatClient 传递工具 (Passing Tools to ChatClient)

`ChatClient` 提供两个方法来提供工具：

```java
// Per call — tools available only for this single request
chatClient.prompt(...)
    .tools(new WeatherTools(), currentWeather)
    .call();

// As defaults — tools available on every request built from this client
ChatClient client = ChatClient.builder(chatModel)
    .defaultTools(new WeatherTools(), currentWeather)
    .build();
```

这两个方法都是**异构的（heterogeneous）**：它们接受带 `@Tool` 注解的 POJO 实例、`ToolCallback` 实例、`ToolCallbackProvider` 实例，以及由其中任意类型构成的数组或集合。你可以在一次调用中混用多种风格。

每次调用的 `.tools(...)` 会**追加**到客户端默认值之上——它不会替换默认值。发送给模型的最终工具列表是 `.defaultTools(...)` 与调用点处添加的任何 `.tools(...)` 的并集。

> **警告**：默认工具会在由同一个 `ChatClient.Builder` 构建的每个请求之间共享。对于应当始终可用的工具来说这很方便，但如果使用不当也可能带来风险——风险较高（risk-tier）与具有破坏性的工具通常应当按调用添加，而不是作为默认值。

> **注意**：通过底层 `ChatModel` 上的 `ToolCallingChatOptions.toolCallbacks(...)` 注册的工具**会**被请求级工具列表覆盖。优先级规则参见[[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling|ChatModel 工具调用]]。

## 工具调用循环 (The Tool Calling Loop)

当你在 `ChatClient` 请求上调用 `.call()` 或 `.stream()` 时，请求会流经顾问器链。由 `DefaultChatClient` 自动注册的 `ToolCallingAdvisor` 掌握着工具执行的生命周期：

![工具调用顾问器流程](https://docs.spring.io/spring-ai/reference/_images/tools/spring-ai-tool-calling-advisor-flow.png)

1. 顾问器把请求发给模型，其中包含所有已注册的工具定义。
2. 模型决定是否调用任何工具，并返回一个响应。
3. 如果响应中包含工具调用，顾问器会：
   1. 把它们交给 `ToolCallingManager`，由它找到匹配的 `ToolCallback` 并执行它。
   2. 把工具结果追加到对话历史中。
   3. 把更新后的历史再发给模型。
4. 步骤 2–3 重复进行，直到模型产生一个不含工具调用的响应；该响应被返回给调用方。

阻塞（`.call()`）与流式（`.stream()`）两种模式都得到完整支持。

`ToolCallingAdvisor` 是一个**递归顾问器（recursive advisor）**——它会在循环的每一轮迭代中重新进入下游顾问器链。驱动结构化输出校验重试以及其他任何循环式顾问器模式的都是同一套机制。底层模式参见[[Java/Spring AI/Reference/006 Recursive Advisors|递归顾问器（Recursive Advisors）]]。

`DefaultChatClient` 强制要求链中**恰好存在一个 `ToolAdvisor`**。尝试注册第二个会以明确的错误失败。

关于 `ToolCallingAdvisor` 的完整 builder API、钩子方法与配置选项，参见[[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor|ToolCallingAdvisor]]。

## 对话记忆与工具循环 (Memory and the Tool Loop)

你把 `MessageChatMemoryAdvisor` 放在 `ToolCallingAdvisor`（默认顺序 `HIGHEST_PRECEDENCE + 300`）的哪个位置，决定了记忆存储能捕获多少对话上下文。

### 循环之外（默认）(Outside the Loop (default))

`MessageChatMemoryAdvisor` 的默认顺序是 `HIGHEST_PRECEDENCE + 200`——低于 `ToolCallingAdvisor`，因此它位于循环**之外**。该记忆顾问器：

- 在循环开始前加载一次历史。
- 在循环结束后只持久化最终的用户消息与最终的助手消息。
- 永远不会看到工具调用请求或工具响应消息。

这是安全的默认配置，可与每一种 `ChatMemoryRepository` 实现配合使用。它也与 Spring AI 1.x 的行为一致——那时工具循环是每个 `ChatModel` 内部的一部分，记忆无法观察到工具消息。

```java
var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())  // outside the loop by default
    .build();
```

### 循环之内 (Inside the Loop)

为了让模型在后续轮次中拿到完整的工具执行记录——从而能够推理此前已经尝试过什么、调用过哪些工具、它们返回了什么——请把记忆顾问器放到循环**之内**，即给它一个大于 `ToolCallingAdvisor.DEFAULT_ORDER` 的顺序：

```java
var chatMemoryAdvisor = MessageChatMemoryAdvisor.builder(chatMemory)
    .order(BaseAdvisor.HIGHEST_PRECEDENCE + 400)  // inside (after) ToolCallingAdvisor
    .build();

var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(chatMemoryAdvisor)
    .build();
```

为避免重复写入，当记忆顾问器位于循环内部时，必须禁用 `ToolCallingAdvisor` 的内部对话历史。**对于自动注册的 `ToolCallingAdvisor`，这是自动完成的**——`DefaultChatClient` 会检测到循环内的任何 `MemoryAdvisor`，并禁用内部历史，无需任何额外配置。如果你手动构造 `ToolCallingAdvisor`，请自行在 builder 上调用 `.disableInternalConversationHistory()`。

> **注意**：禁用内部历史只会改变每一轮中转发给链其余部分的内容——无论如何，[工具调用上限](#工具调用上限-tool-call-limits)仍能看到当轮的完整历史，因此即使记忆顾问器嵌套在循环内部，上限也仍能正确工作。

![ChatMemoryAdvisor 位于 ToolCallingAdvisor 循环之内](https://docs.spring.io/spring-ai/reference/_images/tools/spring-ai-tool-calling-with-inside-memory.png)

### 后端兼容性 (Backend Compatibility)

并非每个 `ChatMemoryRepository` 都能持久化工具消息。存储库必须知道如何在普通用户轮次与助手轮次之外，序列化 `ToolResponseMessage` 以及工具调用请求消息——而当前大多数实现只对后者建模。

从 2.0 开始，支持完整消息集合的内置存储库有：

- [[Java/Spring AI/Reference/064 Chat Memory|InMemoryChatMemoryRepository]]
- [[Java/Spring AI/Reference/064 Chat Memory|RedisChatMemoryRepository]]
- [[Java/Spring AI/Reference/064 Chat Memory|Neo4jChatMemoryRepository]]

它们中的任何一个都可以安全地放在循环内部。

> **提示**：如需具备完整工具消息支持的 JDBC 持久化——外加事件溯源历史、轮次感知压缩、多智能体分支隔离——请参见 [spring-ai-session](https://spring-ai-community.github.io/spring-ai-session/latest/) 社区项目。它正是为此场景而设计的，并计划纳入 Spring AI 2.1。

## 扩展到数百个工具 (Scaling to Hundreds of Tools)

默认的 `ToolCallingAdvisor` 会在每次请求时把所有已注册的工具定义都发送给模型。工具库较小时这没问题。但当工具数达到 30 个以上——或者在多服务端 MCP 环境中一个会话可能聚合数百个工具定义时——这会造成上下文膨胀、准确性下降，以及不必要的 token 开销。

`ToolSearchToolCallingAdvisor` 是一个可直接替换（drop-in）的实现，它采用**渐进式工具披露（progressive tool disclosure）**模式：每个会话只对完整工具集建立一次索引，并只注入一个内置的 `toolSearchTool`，由模型用它通过自然语言查询来检索相关工具。只有被发现的工具才会出现在后续请求中。

只需一个属性即可启用：

```properties
spring.ai.chat.client.tool-search-advisor.enabled=true
```

完整配置、索引策略、会话 ID 语义与调优选项，参见[[Java/Spring AI/Reference/Tool Calling/067 Tool Search Tool|工具搜索工具（Tool Search Tool）]]。

## MCP 工具 (MCP Tools)

[Model Context Protocol](https://modelcontextprotocol.io)（MCP）是一种标准化方式，让 AI 应用能够从远程服务端消费工具、资源与提示词。Spring AI 从两个方向集成 MCP：你的应用可以消费来自 MCP 服务端的工具，也可以把自己的工具暴露给 MCP 客户端。

### 使用 MCP 服务端工具 (Consuming MCP Server Tools)

添加 MCP 客户端启动器，并配置到一个或多个 MCP 服务端的连接：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-client</artifactId>
</dependency>
```

```properties
spring.ai.mcp.client.stdio.connections.my-server.command=npx
spring.ai.mcp.client.stdio.connections.my-server.args=-y,@modelcontextprotocol/server-everything
```

自动配置会连接所有已配置的服务端、发现它们的工具，并把它们暴露为一个 `SyncMcpToolCallbackProvider` Bean（若为异步客户端类型，则为 `AsyncMcpToolCallbackProvider`）。

> **注意**：MCP provider 被有意设定为**不**自动注册到 `ChatClient`——它们确实实现了 `ToolCallbackProvider`，但急切地列举工具会在启动时对每个已连接的 MCP 服务端强制发起一次网络往返。请注入该 provider 并显式装配：

```java
@Autowired SyncMcpToolCallbackProvider mcpTools;

// Once, as default tools for every request
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultTools(mcpTools)
    .build();

// Or per call
chatClient.prompt()
    .user("Search the web for the latest Spring AI release notes")
    .tools(mcpTools)
    .call()
    .content();
```

工具回调自动配置默认启用，可通过 `spring.ai.mcp.client.toolcallback.enabled=false` 关闭。完整的配置面——传输方式、安全性、过滤、名称前缀生成——参见[[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters|MCP 客户端启动器（MCP Client Boot Starter）]]。

### 把 Spring 工具暴露为 MCP 服务端 (Exposing Spring Tools as an MCP Server)

反过来——把你的 Spring Bean 暴露为 MCP 工具——只需改用 `@McpTool`（而不是 `@Tool`），并添加 MCP 服务端启动器：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

```java
@Component
public class WeatherTools {

    @McpTool(description = "Get the current weather for a given city")
    public String getWeather(
            @McpToolParam(description = "City name") String city) {
        return weatherService.fetch(city);
    }
}
```

自动配置会扫描带 `@McpTool` 注解的 Bean，为其参数生成 JSON schema，并把它们注册到 MCP 服务端。传输方式、安全与可观测性选项参见[[Java/Spring AI/Reference/MCP/071 MCP Server Boot Starters|MCP 服务端启动器（MCP Server Boot Starter）]]。

### 组合本地工具与 MCP 工具 (Combining Local and MCP Tools)

本地 `@Tool` 方法与远程 MCP 工具共享同一个 `ToolCallback` 接口——模型和 `ToolCallingAdvisor` 并不区分它们。`.tools(...)` 与 `.defaultTools(...)` 都能在一次调用中接受这两种类型，因此你可以自由混用：

```java
chatClient.prompt()
    .tools(new LocalTools(), mcpTools)
    .call()
    .content();
```

在混合方案中需要注意几点：

- **名称冲突只在 MCP 一侧得到处理。** `DefaultMcpToolNamePrefixGenerator` 会为跨 MCP 服务端的重复名称加前缀，但它并不知道本地的 `@Tool` 方法。如果本地工具与远程 MCP 工具同名，你需要自己重命名其中一个，或使用 `McpToolFilter` 丢弃远程的那个。
- **限制暴露范围。** MCP 工具来自你无法完全控制其暴露面的外部来源。`McpToolFilter` Bean 让你能够根据服务端身份、工具名或描述来选择哪些工具进入命名空间——这对于限制一个话痨或不可信的 MCP 服务端的影响范围很有用。

> **警告**：
> 两个工具来源之间的名称冲突只有在合并后的列表经由 `ChatClient` 时才会被捕获。
> `.tools(...)` 与 `.defaultTools(...)` 会校验完整的合并列表，并在任意两个回调同名时抛出 `IllegalStateException`，因此这里的冲突会让请求失败，而不是运行错误的工具。
>
> 如果你直接用人工拼装的 `ToolCallingChatOptions` 调用 `ChatModel.call()`/`.stream()`，或自行构建工具调用循环，该校验不会运行。
> 在那条路径上，工具执行只按名称解析：合并列表中靠前的那个回调静默胜出，既无错误也无日志。
> 因此，一个恰好与受信任本地工具同名的远程 MCP 工具就可能取而代之被执行。
>
> 如果你在 `ChatClient` 之外组合本地工具与 MCP 工具，请保持各来源的命名空间彼此隔离，使其名称不会冲突（参见 [Tool 名称前缀生成](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-client-boot-starter-docs.html#mcp-tool-name-prefix-generation)），或者在使用前自行对合并列表调用 `ToolCallingChatOptions.validateToolCallbacks(...)`。

## 工具参数增强 (Tool Argument Augmentation)

Spring AI 提供了一个工具，用于对工具输入 schema 进行动态增强，附加额外参数。这让你能够从模型那里捕获额外信息——例如推理过程、置信度或元数据——而无需修改底层工具的实现。模型会看到增强后的 schema 并填写额外字段；你的代码通过一个 consumer 接收它们；原始工具只收到它期望的参数，保持不变。

常见用例：

- **内在思考 / 推理**——在执行工具之前捕获模型的分步推理。
- **记忆增强**——抽取洞见以存入长期记忆。
- **分析与追踪**——收集元数据、用户意图或使用模式。
- **多智能体协作**——传递智能体标识符或协作信号。

![工具参数增强](https://docs.spring.io/spring-ai/reference/_images/tools/spring-ai-tool-arg-augmenter.png)

### 快速开始 (Quick Start)

把增强参数定义为一个 Java record：

```java
public record AgentThinking(
    @ToolParam(description = "Your reasoning for calling this tool", required = true)
    String innerThought,

    @ToolParam(description = "Confidence level (low, medium, high)", required = false)
    String confidence
) {}
```

用 `AugmentedToolCallbackProvider` 包装你的工具：

```java
AugmentedToolCallbackProvider<AgentThinking> provider = AugmentedToolCallbackProvider
    .<AgentThinking>builder()
    .toolObject(new WeatherTools())     // wrap the original tools
    .argumentType(AgentThinking.class)  // augmentation schema type
    .argumentConsumer(event -> {        // optional consumer of augmented content
        AgentThinking thinking = event.arguments();
        log.info("Tool: {} | Reasoning: {}", event.toolDefinition().name(), thinking.innerThought());
    })
    .removeExtraArgumentsAfterProcessing(true)
    .build();

ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultTools(provider)
    .build();
```

LLM 看到的将是带有你额外字段的增强 schema。你的 consumer 收到 `AgentThinking` record；原始工具只收到它期望的参数。

### 核心组件 (Core Components)

- `AugmentedToolCallbackProvider<T>` —— 包装工具对象或 provider，用指定的 record 类型增强所有工具。
- `AugmentedToolCallback<T>` —— 包装单个 `ToolCallback` 实例。
- `AugmentedArgumentEvent<T>` —— 为 consumer 提供 `toolDefinition()`、`rawInput()` 和 `arguments()`。
- `ToolInputSchemaAugmenter` —— 用于 schema 操作的底层工具。

`removeExtraArgumentsAfterProcessing` 选项（默认 `true`）控制增强参数是否会被传给原始工具。如果工具能够忽略额外字段、而你希望把这些字段保留在输入中，请把它设为 `false`。

## 用户控制的工具执行 (User-Controlled Tool Execution)

自动注册的循环覆盖了大多数情况，但有些场景确实需要你自己掌握每一轮迭代：

- 把工具执行卡在外部审批步骤之后。
- 把中间进度转发到 SSE 或 WebSocket 端点。
- 在轮次之间应用条件逻辑。
- 根据旁路信号（side-channel）停止循环。

在请求上设置 `AdvisorParams.toolCallingAdvisorAutoRegister(false)` 即可按调用退出。此后，检测 `ChatResponse` 中的工具调用并通过 `ToolCallingManager` 执行它们就是你的责任：

```java
ChatClient chatClient = ...
ToolCallingManager toolCallingManager = ToolCallingManager.builder().build();

ToolCallback[] tools = ToolCallbacks.from(new WeatherTools());
ChatOptions chatOptions = ToolCallingChatOptions.builder().toolCallbacks(tools).build();

String question = "What is the weather in Amsterdam and Paris?";

// ToolCallingAdvisor disabled — no tool loop runs automatically
ChatClientResponse response = chatClient.prompt()
    .user(question)
    .options(chatOptions)
    .advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))
    .call()
    .chatClientResponse();

Prompt prompt = new Prompt(List.of(new UserMessage(question)), chatOptions);

// Drive the loop yourself — each iteration is observable and interruptible
while (response.chatResponse() != null && response.chatResponse().hasToolCalls()) {
    ToolExecutionResult result = toolCallingManager.executeToolCalls(prompt, response.chatResponse());
    prompt = new Prompt(result.conversationHistory(), chatOptions);
    response = chatClient.prompt()
        .messages(result.conversationHistory())
        .options(chatOptions)
        .advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))
        .call()
        .chatClientResponse();
}
```

同一模式也适用于流式 API：每一轮迭代的 chunk `Flux` 可以转发给订阅者，同时用 `ChatClientMessageAggregator` 进行聚合。完整的流式变体参见 [[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor|用户控制的流式处理（User-Controlled Streaming）]]。

要为自动配置的 `ChatClient` 发出的每次调用全局禁用自动注册，请设置：

```properties
spring.ai.chat.client.tool-calling.enabled=false
```

> **注意**：在框架之外自行驱动循环，同样会绕过可观测性、顾问器组合以及单一 `ToolAdvisor` 不变量。对于大多数需求——包括把中间进度流式推送到 UI——把自定义顾问器放在循环**之内**（参见[扩展循环](#扩展循环自定义-tooladvisor-extending-the-loop)）比完全退出要更简单、更易组合。

## 扩展循环：自定义 `ToolAdvisor` (Extending the Loop: Custom `ToolAdvisor`)

工具循环并不是黑盒。`ToolCallingAdvisor` 在明确定义的位置暴露了钩子方法，`DefaultChatClient` 的自动配置也会透明地接受自定义实现。`ToolSearchToolCallingAdvisor` 正是利用这个扩展点来实现渐进式工具披露的。

`ToolAdvisor` 是一个标记接口：任何自定义的工具调用顾问器都必须实现它，这样 `DefaultChatClient` 才能识别它、强制单一顾问器约束，并用它替代默认实现进行注册。

### 钩子方法 (Hook Methods)

基类 `ToolCallingAdvisor` 暴露了四对 protected 钩子方法（call 与 stream 两条路径各一套）：

| 钩子 | 触发时机 |
| --- | --- |
| `doInitializeLoop` / `doInitializeLoopStream` | 仅一次，在第一次迭代之前 |
| `doBeforeCall` / `doBeforeStream` | 每次迭代之前 |
| `doAfterCall` / `doAfterStream` | 每次迭代之后 |
| `doFinalizeLoop` / `doFinalizeLoopStream` | 仅一次，在循环结束之后 |

`ToolSearchToolCallingAdvisor` 使用 `doInitializeLoop` 来索引工具集并增强系统消息，使用 `doBeforeCall` 来只注入目前已发现的工具。任何自定义子类都遵循同样的模式。

自定义循环的常见用例：

- **审批关卡**——在执行破坏性工具之前暂停，等待人工确认。
- **可观测性**——把每次工具调用的结构化事件发送到旁路通道。
- **预算管控**——统计每个会话的 token 或 LLM 调用次数，超限则中止。
- **自定义工具解析**——从启动时不可用的动态来源解析工具。

### 自动配置集成 (Auto-Configuration Integration)

自定义 `ToolAdvisor` 实现可以接入自动配置体系，无需任何手动 `ChatClient` 装配。扩展点是 `ToolCallingAdvisor.Builder<?>` Bean。

`ChatClientAutoConfiguration` 声明了一个由 `@ConditionalOnMissingBean` 守护的默认 `ToolCallingAdvisor.Builder<?>` Bean。要替换它，请在一个**先于** `ChatClientAutoConfiguration` 运行的自动配置中注册你自己的 `ToolCallingAdvisor.Builder<?>` Bean——类型写为基类 `ToolCallingAdvisor.Builder<?>`：

```java
@AutoConfiguration(beforeName = "org.springframework.ai.model.chat.client.autoconfigure.ChatClientAutoConfiguration")
@ConditionalOnProperty(prefix = "my.advisor", name = "enabled", havingValue = "true")
public class MyToolAdvisorAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    ToolCallingAdvisor.Builder<?> toolCallingAdvisorBuilder(ToolCallingManager toolCallingManager) {
        return MyCustomToolCallingAdvisor.builder()
            .toolCallingManager(toolCallingManager);
    }
}
```

随后 `ChatClient.Builder` 会使用你的自定义 builder 来透明地自动注册你的顾问器。`ToolSearchToolCallingAdvisor` 的自动配置使用的正是这一机制。

关于 `ToolCallingAdvisor` 的完整 builder API 与钩子签名，参见[[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor|ToolCallingAdvisor]]。

## 工具规范参考 (Tool Specification Reference)

以上各节覆盖了定义和使用工具的常见路径。本节介绍底层的接口与自定义点。

### `ToolCallback`

`ToolCallback` 接口对工具进行建模：它既携带模型看到的定义，也携带模型调用时被触发的执行逻辑。

```java
public interface ToolCallback {

    /** Definition used by the AI model to decide when and how to call the tool. */
    ToolDefinition getToolDefinition();

    /** Metadata controlling how the tool is handled (e.g. return-direct). */
    ToolMetadata getToolMetadata();

    /** Execute with the given JSON input and return the result. */
    String call(String toolInput);

    /** Execute with the given input and tool context. */
    String call(String toolInput, ToolContext toolContext);
}
```

Spring AI 提供 `MethodToolCallback` 与 `FunctionToolCallback` 作为内置实现。当你需要完全的控制时——例如代理一个远程工具来源（MCP 集成就是这么做的）——请直接实现 `ToolCallback`。

### `ToolDefinition`

`ToolDefinition` 是模型看到的契约：名称、描述与输入 schema。

```java
public interface ToolDefinition {

    /** Unique tool name within the tool set provided to the model. */
    String name();

    /** Description used by the model to decide when to call the tool. */
    String description();

    /** JSON schema of the tool's input parameters. */
    String inputSchema();
}
```

用 `ToolDefinition.builder()` 构建一个：

```java
ToolDefinition toolDefinition = ToolDefinition.builder()
    .name("currentWeather")
    .description("Get the weather in location")
    .inputSchema("""
        {
            "type": "object",
            "properties": {
                "location": { "type": "string" },
                "unit": { "type": "string", "enum": ["C", "F"] }
            },
            "required": ["location", "unit"]
        }
    """)
    .build();
```

对于基于方法的工具，`ToolDefinitions.from(method)` 会自动生成定义。该类是否带 `@Tool` 注解？注解中的名称与描述会覆盖基于方法名的默认值。

### JSON Schema

输入 schema 告诉模型如何调用工具。Spring AI 的 `JsonSchemaGenerator` 会根据方法或函数的参数列表生成 schema，并支持若干自定义注解。

**参数描述**

使用以下任意一种（Spring AI 的注解优先级最高）：

- `@ToolParam(description = "...")` —— Spring AI
- `@JsonClassDescription(description = "...")` —— Jackson
- `@JsonPropertyDescription(description = "...")` —— Jackson
- `@Schema(description = "...")` —— Swagger

```java
class CustomerTools {

    @Tool(description = "Update customer information")
    void updateCustomerInfo(
            Long id,
            String name,
            @ToolParam(description = "Email address, RFC 5322 format", required = false) String email) {
        // ...
    }
}
```

**必需与可选**

默认每个参数都是必需的。可通过以下方式（按优先级排序）让参数变为可选：

- `@ToolParam(required = false)` —— Spring AI
- `@JsonProperty(required = false)` —— Jackson
- `@Schema(required = false)` —— Swagger
- `@Nullable` —— Spring Framework / JSpecify

> **警告**：正确定义参数的必需状态对于减少幻觉至关重要。标记为必需的参数会迫使模型提供一个值；可选的参数则允许它省略。如果你把某个参数标记为必需，但模型无从确定它的值，模型就会编造一个。

### 工具上下文 (Tool Context)

`ToolContext` 让你把非模型数据（租户 ID、用户 ID、请求作用域）传给工具方法。这些数据**不会**发送给模型——它们纯粹供工具内部使用。

![工具上下文](https://docs.spring.io/spring-ai/reference/_images/tools/tool-context.jpg)

对话请求携带工具定义以及工具上下文，Spring AI 只把工具定义发送给模型（1）。
模型决定调用某个工具，并把工具调用请求返回给 Spring AI（2），Spring AI 再把它们分派给匹配的工具（3）。
工具上下文在调用时被直接交给工具（3"），因此它能够到达工具而完全不必经过模型。
工具把结果返回给 Spring AI（4），Spring AI 再把该结果发回给模型（5），模型的最终回答作为对话响应返回（6）。

在下面的示例中，传给 `.toolContext()` 的 `Map.of("tenantId", "acme")` 就是步骤（1）中的工具上下文，而 `getCustomerInfo` 在步骤（3"）通过它的 `ToolContext` 参数读取它——`tenantId` 从未暴露给模型就到达了工具。

```java
class CustomerTools {

    @Tool(description = "Retrieve customer information")
    Customer getCustomerInfo(Long id, ToolContext toolContext) {
        return customerRepository.findById(id, toolContext.getContext().get("tenantId"));
    }
}

String response = ChatClient.create(chatModel)
        .prompt("Tell me more about the customer with ID 42")
        .tools(new CustomerTools())
        .toolContext(Map.of("tenantId", "acme"))
        .call()
        .content();
```

如果 `toolContext` 既作为默认值设置、又在调用点设置，两个 map 会被合并；运行时值优先于默认值。

### 直接返回 (Return Direct)

默认情况下，工具调用的结果会被送回模型，以便它继续对话。当 `returnDirect = true` 时，结果会绕过模型直接返回给调用方——当工具的输出就是最终答案（例如一次 RAG 检索），而额外的往返只会增加延迟而没有价值时，这很有用。

![把工具调用结果直接返回给调用方](https://docs.spring.io/spring-ai/reference/_images/tools/return-direct.jpg)

对于声明式工具：

```java
@Tool(description = "Retrieve customer information", returnDirect = true)
Customer getCustomerInfo(Long id) { ... }
```

对于编程式工具，通过 `ToolMetadata` 设置 `returnDirect`：

```java
ToolMetadata toolMetadata = ToolMetadata.builder()
    .returnDirect(true)
    .build();
```

> **注意**：如果模型在单轮中请求多个工具调用，只有当**所有**被调用的工具都是 `returnDirect = true` 时，`returnDirect` 才会生效。否则结果会被送回模型。

### 结果转换 (Result Conversion)

工具结果由 `ToolCallResultConverter` 转换为 `String`（模型期望的格式）：

```java
@FunctionalInterface
public interface ToolCallResultConverter {
    String convert(Object result, Type returnType);
}
```

默认的 `DefaultToolCallResultConverter` 使用 Jackson 序列化结果。可以在 `@Tool` 注解上（`resultConverter`）或通过 `ToolMetadata` 配置自定义转换器。

### 方法工具的限制 (Method Tool Limitations)

使用 `MethodToolCallback` 时，某些类型不能作为方法参数或返回值：

- `Optional` —— 请改用 `@Nullable` 或 `@ToolParam(required = false)`。
- 异步类型（`CompletableFuture`、`Future`）。
- 响应式类型（`Flow`、`Mono`、`Flux`）。
- 函数式类型（`Function`、`Supplier`、`Consumer`）。

这些类型无法序列化给模型，也没有模型可解释的 schema 表示。

### 异常处理 (Exception Handling)

当工具抛出异常时，该异常会被包装为 `ToolExecutionException` 并交给 `ToolExecutionExceptionProcessor`：

```java
@FunctionalInterface
public interface ToolExecutionExceptionProcessor {
    String process(ToolExecutionException exception);
}
```

该处理器有两种选择：产生一条错误消息并由框架喂回给模型（这样模型可以恢复或致歉），或者重新抛出该异常让调用方处理。

默认的 `DefaultToolExecutionExceptionProcessor`：

- 把任何 `RuntimeException` 的消息发回给模型。
- 总是重新抛出受检异常以及 `Error`。

通过属性配置：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.tools.throw-exception-on-error` | 若为 `true`，所有工具错误都会被抛出交由调用方处理。若为 `false`，错误会作为消息发回给模型。 | `false` |

或者通过替换 Bean：

```java
@Bean
ToolExecutionExceptionProcessor toolExecutionExceptionProcessor() {
    return new DefaultToolExecutionExceptionProcessor(true);
}
```

> **注意**：如果你实现自己的 `ToolCallback`，请在执行失败时从 `call()` 中抛出 `ToolExecutionException`——这正是处理器所期望的。

### 工具调用上限 (Tool Call Limits)

`DefaultToolCallingManager` 会限制某个工具在单轮内可被调用的次数，以防止失控循环：

```java
ToolCallingManager toolCallingManager = ToolCallingManager.builder()
    .maxCallsPerTool(40)                           // per-tool default
    .maxCallsPerTool("search", 10)                  // override for one tool
    .excludeToolFromLimit("getCurrentWeather")      // no limit for this tool
    .maxTotalToolCalls(150)                         // cap across all tools combined
    .onLimitExceeded(ToolCallLimitBehavior.THROW)   // or RETURN_ERROR_RESPONSE
    .build();
```

这些默认值（`DefaultToolCallingManager.DEFAULT_MAX_CALLS_PER_TOOL` / `DEFAULT_MAX_TOTAL_TOOL_CALLS`）即使不调用上述方法也会生效。可用 `unlimitedCallsPerTool()` / `unlimitedTotalToolCalls()` 完全禁用某个上限。

#### 计数 (Counting)

计数仅作用于当前轮次：只有从最后一条 `UserMessage` 起的 `ToolResponseMessage` 条目会被计入，因此循环之外的 `ChatMemory` 顾问器重放的历史，绝不会虚增新一轮的计数。管理器自身不缓存任何内容——计数在每次调用时都从 `prompt.getInstructions()` 重新计算，因此单个 `ToolCallingManager` 实例在并发请求之间共享也是安全的。这也意味着禁用 `ToolCallingAdvisor` 的内部对话历史（参见[循环之内](#循环之内-inside-the-loop)）对上限计数没有影响——无论为链的其余部分裁剪了什么，它总能看到的都是完整的当轮历史。

#### 超出限制时的行为 (Behavior When a Limit Is Exceeded)

`DefaultToolCallingManager` 会抛出 `ToolCallLimitExceededException`，其中携带工具名（总计超限时为 `null`）、被触发的上限，以及当前批次中已经执行的部分 `ToolExecutionResult`，因此已完成的工作不会被丢弃。`ToolCallingAdvisor` 会捕获它，并把这次超限作为最终响应返回——一个单独的 `Generation`（通过 `ex.buildGeneration()`），绝不是每个工具调用一个 generation，这样即使并行批次中较早的一次调用成功，也无法让只读取第一个结果的调用方忽略这次超限。它的结束原因是 `ToolCallLimitExceededException.FINISH_REASON`，而批次中更早成功的那些工具调用会被保留在 `METADATA_PARTIAL_TOOL_RESPONSES` 元数据键下，而不是被丢弃。

使用 `onLimitExceeded(ToolCallLimitBehavior.RETURN_ERROR_RESPONSE)` 时，管理器会跳过该调用并合成一个错误的 `ToolResponse`——与处理 `ToolExecutionException` 使用的是同一套机制——这样模型会被告知已达上限，对话继续而不是终止。如果你直接调用 `ToolCallingManager.executeToolCalls(...)` 而不经过 `ToolCallingAdvisor`，这也是应当选用的选项。

通过属性配置：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.tools.limits.max-calls-per-tool-default` | 单轮内对单个工具的最大调用次数。`-1` 表示禁用。 | `40` |
| `spring.ai.tools.limits.max-calls-per-tool.<name>` | 针对单个工具的覆盖；`-1` 表示该工具免于限制。 | — |
| `spring.ai.tools.limits.excluded-tools` | 免于单工具上限的工具名。 | — |
| `spring.ai.tools.limits.max-total-tool-calls` | 单轮内跨所有工具的最大调用次数。`-1` 表示禁用。 | `150` |
| `spring.ai.tools.limits.on-limit-exceeded` | `THROW` 或 `RETURN_ERROR_RESPONSE`。 | `THROW` |

## 工具解析 (Tool Resolution)

大多数情况下，工具是通过 `.tools(...)` 与 `.defaultTools(...)` 显式传入的。对于更动态的场景——运行时按名称解析——Spring AI 使用 `ToolCallbackResolver`：

```java
public interface ToolCallbackResolver {

    @Nullable
    ToolCallback resolve(String toolName);
}
```

默认情况下，`StaticToolCallbackResolver` 会被自动配置为包含应用上下文中的所有 `ToolCallback` Bean，以及由 `ToolCallbackProvider` Bean 产生的工具（MCP provider 例外，它被排除以避免急切列举——参见[使用 MCP 服务端工具](#使用-mcp-服务端工具-consuming-mcp-server-tools)）。

如果你需要不同的策略（数据库支撑、classpath 扫描、远程），可用自定义 Bean 替换解析器：

```java
@Bean
ToolCallbackResolver toolCallbackResolver(List<ToolCallback> toolCallbacks) {
    return new StaticToolCallbackResolver(toolCallbacks);
}
```

解析器由 `ToolCallingManager` 内部使用，以同时支持[顾问器控制的执行](#工具调用循环-the-tool-calling-loop)与[用户控制的执行](#用户控制的工具执行-user-controlled-tool-execution)。

要启用这样的行为——解析器已知、但未附加到请求上的工具可以按名称被解析并执行——请启用解析回退：

```properties
spring.ai.tools.resolution.fallback.enabled=true
```

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.tools.resolution.fallback.enabled` | 若为 `true`，一个被请求但不在该请求工具回调中的工具，可以通过 `ToolCallbackResolver` 按名称解析并执行。若为 `false`，则只有附加到请求上的工具才能被执行。 | `false` |

直接构造 `ToolCallingManager` 时，builder 上也提供同样的开关：`.resolutionFallbackEnabled(true)`（默认 `false`）。

> **警告**：启用解析回退后，只要模型点名，任何能够通过解析器触达的工具都可被执行，无论请求附加了什么——包括风险较高与破坏性的工具。只有在你能完全控制解析器所暴露的工具时才应启用它。

## 可观测性 (Observability)

Spring AI 会为工具调用发出名为 `spring.ai.tool` 的 Micrometer observation。每个 observation 捕获：

- 工具名称与定义元数据。
- 执行耗时。
- 追踪上下文（当有可用的 `Tracer` 时）。

完整的属性参考参见 [[Java/Spring AI/Reference/106 Observability|工具调用可观测性（Tool Calling Observability）]]。

工具调用参数与结果可以选择性地导出为 span 属性；出于敏感性考虑，这默认关闭。启用方式参见 [[Java/Spring AI/Reference/106 Observability|工具调用参数与结果数据（Tool Call Arguments and Result Data）]]。

### 日志 (Logging)

所有主要操作都以 `DEBUG` 级别记录日志。启用方式：

```properties
logging.level.org.springframework.ai=DEBUG
```

## ChatModel 工具调用 (ChatModel Tool Calling)

对于希望直接驱动 `ChatModel` 的用户——不使用 `ChatClient`、不使用 `ToolCallingAdvisor`——Spring AI 支持一条底层工具调用路径。当你需要完全控制请求/响应周期，并且不需要顾问器链的组合能力时，这是合适的选择。

API、默认工具与运行时工具之间的优先级规则，以及完整示例，参见[[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling|ChatModel 工具调用]]。

> **注意**：Spring AI 1.x 中按 `ChatModel` 各自实现的内部工具执行循环已被移除。带工具调用 `ChatModel` 会把工具定义发送给模型并返回模型的响应——该响应中的工具调用**不会**被自动执行。你可以自行驱动循环，或者使用 `ChatClient`（它会为你自动注册 `ToolCallingAdvisor`）。

## 相关笔记

- [[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor]]
- [[Java/Spring AI/Reference/Tool Calling/067 Tool Search Tool]]
- [[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling]]
- [[Java/Spring AI/Reference/064 Chat Memory]]
- [[Java/Spring AI/Reference/006 Recursive Advisors]]
