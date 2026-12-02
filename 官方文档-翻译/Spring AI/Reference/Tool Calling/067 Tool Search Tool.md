---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/tools/tool-search-tool.html
status: 已完成
---

# 工具搜索工具 (Tool Search Tool)

> 原文：https://docs.spring.io/spring-ai/reference/api/tools/tool-search-tool.html（Spring AI 2.1.0 Reference）

随着 AI 智能体接入越来越多的服务——Slack、GitHub、Jira、MCP 服务端——工具库会迅速膨胀。一个典型的多服务端配置很容易聚合出 50 个以上的工具，在任何对话开始之前就消耗 **55,000 以上 token**。当模型面对 30 个以上名称相似的工具时，工具选择准确率也会下降。

`ToolSearchToolCallingAdvisor` 通过用一个实现**渐进式工具披露（progressive tool disclosure）**模式的组件替换默认的 `ToolCallingAdvisor` 来解决这个问题：工具定义不再预先全部下发，而是按需逐步暴露给模型。在 OpenAI、Anthropic 和 Gemini 上的基准测试显示，在保持访问大型工具目录能力的同时可实现 **34–64% 的 token 减少**——测量数据与方法论见 [Smart Tool Selection 博客文章](https://spring.io/blog/2025/12/11/spring-ai-tool-search-tools-tzolov)。

本页是该顾问器、其 `ToolIndex` 策略、配置以及 Spring Boot 自动配置的参考。关于该顾问器在更宽泛工具调用架构中的概念性位置，参见[[065 Tool Calling|扩展到数百个工具（Scaling to Hundreds of Tools）]]。

## 工作原理 (How It Works)

![工具搜索工具调用流程](https://docs.spring.io/spring-ai/reference/_images/tools/spring-ai-tool-search-tool-calling-flow.png)

`ToolSearchToolCallingAdvisor` 扩展了 `ToolCallingAdvisor`，并覆盖了循环的初始化钩子与按迭代钩子。运行时流程如下：

1. **索引（Indexing）**——会话开始时，所有已注册工具都会被索引到配置的 `ToolIndex` 中。**不会向模型发送任何工具定义。**
2. **初始请求（Initial request）**——发给 LLM 的第一个请求只包含内置的 `toolSearchTool` 定义。
3. **发现调用（Discovery call）**——当模型需要某项能力时，它用自然语言查询调用 `toolSearchTool`。
4. **搜索与展开（Search & expand）**——`ToolIndex` 找到匹配的工具；它们的定义会被追加到对话中，供下一轮迭代使用。
5. **工具调用（Tool invocation）**——模型此时已具备相关定义，于是发起一次普通的工具调用。
6. **工具执行（Tool execution）**——`ToolCallingManager` 执行被发现的工具并返回其结果。
7. **响应（Response）**——模型使用工具结果生成最终答案。

被索引的工具集按会话划分作用域（参见[会话作用域](#会话作用域-session-scoping)）；并发对话拥有彼此隔离的索引。

## 适用场景 (When to Use)

**适合使用：**

- 向 `ChatClient` 注册了 10 个以上的工具。
- 每次请求的工具定义消耗超过 10K token。
- 多服务端 MCP 配置，聚合后的工具目录很大。
- 在大型工具集下出现工具选择准确性问题的症状。

**继续使用默认 `ToolCallingAdvisor` 的情况：**

- 你的工具库很小（少于 10 个工具）。
- 所有工具在每个会话中都会被频繁使用。
- 工具定义非常紧凑（搜索往返的开销会超过节省的 token）。

## 安装 (Installation)

使用 Spring Boot 启动器是最简单的配置方式（包含 Lucene 与自动配置）：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-tool-search-advisor</artifactId>
</dependency>
```

**Gradle**

```gradle
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-tool-search-advisor'
}
```

或者直接使用库进行手动配置：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-tool-search-advisor</artifactId>
</dependency>
```

**Gradle**

```gradle
dependencies {
    implementation 'org.springframework.ai:spring-ai-tool-search-advisor'
}
```

## 快速开始 (Quick Start)

最快的路径是自动配置——参见下文的 [Spring Boot 自动配置](#spring-boot-自动配置-spring-boot-auto-configuration)。手动装配方式如下：

```java
// 1. Configure a ToolIndex (semantic, keyword, or regex)
@Bean
ToolIndex toolIndex(VectorStore vectorStore) {
    return new VectorToolIndex(vectorStore);
}

// 2. Build the advisor
var toolSearchAdvisor = ToolSearchToolCallingAdvisor.builder()
    .toolIndex(toolIndex)
    .maxResults(5)
    .build();

// 3. Register with ChatClient — tools are indexed but NOT sent to the LLM up front
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultTools(new MyTools())
    .defaultAdvisors(toolSearchAdvisor)
    .build();

// 4. Make a request — supply a session ID via the advisor context
String answer = chatClient.prompt("Help me plan what to wear today in Amsterdam")
    .advisors(a -> a.param(MemoryAdvisor.CONVERSATION_ID, "user-42-session"))
    .call()
    .content();
```

## 会话作用域 (Session Scoping)

`ToolSearchToolCallingAdvisor` **按会话**索引工具。会话 ID 决定了一个请求能看到哪个工具索引——这实现了多租户与多对话隔离。

调用方必须在每次请求中都提供会话 ID。默认情况下，顾问器从顾问器上下文中以 `MemoryAdvisor.CONVERSATION_ID` 键读取会话 ID：

```java
chatClient.prompt()
    .advisors(a -> a.param(MemoryAdvisor.CONVERSATION_ID, "user-42-session"))
    .user("...")
    .call()
    .content();
```

如果你的应用已经在另一个键下传递会话标识符——例如 `tenantId` 或 `userId`——请通过 `sessionIdKeyName(...)`（或对应的属性）修改查找键：

```java
var advisor = ToolSearchToolCallingAdvisor.builder()
    .toolIndex(toolIndex)
    .sessionIdKeyName("tenantId")
    .build();
```

> **注意**：如果记忆顾问器已按对话 ID 配置（配合 `SessionAdvisors` 或已弃用的 `MessageChatMemoryAdvisor` 的标准模式），那么同一个键已经在上下文中了——借助这套记忆配置，你「免费」获得了会话作用域。

## 搜索策略 (Search Strategies)

`ToolIndex` 接口抽象了搜索实现。开箱提供了四种策略：

| 策略 | 实现 | 最适合 |
| --- | --- | --- |
| **语义（Semantic）** | `VectorToolIndex` | 自然语言查询、模糊匹配、新颖表述——当调用方描述自己需要什么而非点名工具时 |
| **关键词（Keyword）** | `LuceneToolIndex` | 精确词项匹配、快速检索、已知词汇表 |
| **正则（Regex）** | `RegexToolIndex` | 工具名模式（例如 `get_*_data`）；无依赖的轻量默认项 |
| **决策（Decision）** | `DecisionToolIndex` | 从自然语言请求中挑出合适的工具，没有合适工具时拒绝返回；需要一个 `DecisionModel` |

### `VectorToolIndex`（语义）(`VectorToolIndex` (Semantic))

使用基于向量嵌入的相似度搜索。当调用方用自然语言描述需求时最为合适。

```java
@Bean
ToolIndex vectorToolIndex(VectorStore vectorStore) {
    return new VectorToolIndex(vectorStore);
}
```

需要一个 `VectorStore` Bean（例如通过 `spring-ai-starter-vector-store-pgvector`）。工具名与描述会在索引时被向量化；来自 `toolSearchTool` 的查询也会被向量化，并返回 top-K 匹配。

### `LuceneToolIndex`（关键词）(`LuceneToolIndex` (Keyword))

使用 Apache Lucene 进行基于关键词的搜索。速度快，不需要向量嵌入模型。

```java
@Bean
ToolIndex luceneToolIndex() {
    return new LuceneToolIndex();          // default minimum score 0.25
    // return new LuceneToolIndex(0.4f);   // custom minimum score threshold
}
```

低于最低分数阈值的命中会被静默丢弃。提高阈值会更严格；降低阈值会更宽松。

### `RegexToolIndex`（模式）(`RegexToolIndex` (Pattern))

使用正则模式匹配工具名。当工具名遵循严格的命名约定（例如 `get_*`、`*_database_*`）时很有用。零额外依赖。

```java
@Bean
ToolIndex regexToolIndex() {
    return new RegexToolIndex();
}
```

当未显式配置 `tool-index-type` 时，这是默认索引。

## 配置 (Configuration)

`ToolSearchToolCallingAdvisor.Builder` 继承自 `ToolCallingAdvisor.Builder`，并新增了搜索相关的选项。继承的设置参见[[066 ToolCallingAdvisor|ToolCallingAdvisor 的 Builder 选项]]。

| 选项 | 说明 | 默认值 |
| --- | --- | --- |
| `toolIndex(ToolIndex)` | 要使用的搜索实现。 | **必需** |
| `maxResults(Integer)` | 每次 `toolSearchTool` 调用返回的最大工具引用数。为 `null` 时由 LLM 决定（内置工具描述中提示为 5）。 | `null` |
| `systemMessageSuffix(String)` | 追加到系统消息的自定义提示词后缀，用于指示模型如何使用 `toolSearchTool`。 | 内置模板（见 `DEFAULT_SYSTEM_PROMPT_SUFFIX.md`） |
| `referenceToolNameAccumulation(boolean)` | 为 `true` 时，此前所有 `toolSearchTool` 调用中发现的工具名会被累积并注入。为 `false` 时，只使用最近一轮的结果（包括该轮中所有并行的 `toolSearchTool` 调用）。 | `true` |
| `sessionIdKeyName(String)` | 用于查找对话/会话 ID 的顾问器上下文键。 | `MemoryAdvisor.CONVERSATION_ID` |
| `evictionStrategy(ToolIndexEvictionStrategy)` | 决定何时释放会话工具索引。参见[索引逐出](#索引逐出-index-eviction)。 | `LruEvictionStrategy(1000)` |

## `ToolIndex` API

`ToolIndex` 接口及其配套类型（`ToolSearchRequest`、`ToolSearchResponse`、`ToolReference`）位于 `spring-ai-tool-search-tool` 模块的 `org.springframework.ai.tool.toolsearch` 包下。内置实现（`LuceneToolIndex`、`VectorToolIndex`、`RegexToolIndex`）也在这个模块中。

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-tool-search-tool</artifactId>
</dependency>
```

```java
public interface ToolIndex {

    void indexTool(String sessionId, ToolReference toolReference);

    /** Default implementation loops over indexTool. */
    void indexTools(String sessionId, List<ToolReference> toolReferences);

    ToolSearchResponse search(ToolSearchRequest request);

    void clearIndex(String sessionId);
}
```

每个操作都以 `sessionId` 划分作用域。当你需要自定义搜索策略时——例如带基于角色过滤的数据库支撑目录，或一个带缓存的远程工具注册表——请直接实现 `ToolIndex`。

### `DecisionToolIndex`（决策）(`DecisionToolIndex` (Decision)) — 2.1 新增

使用[[125 Decision Models|决策模型 (decision model)]]从请求中挑出合适的工具，而不是匹配关键词或嵌入向量。当请求与工具描述共享的词汇很少、或“不返回任何工具”好过“返回错误工具”时最合适。

关键词和向量索引总是返回最接近的匹配，哪怕没有工具能处理该请求；`DecisionToolIndex` 可以什么都不返回。每次搜索它在一次调用中问模型两个问题：

- 哪个工具最符合该请求？
- 这些工具中到底有没有符合该请求的？

如果模型对第二个答案的置信度低于适用性阈值（applicability threshold），搜索不返回任何工具。

```java
@Bean
ToolIndex decisionToolIndex(DecisionModel decisionModel) {
    return DecisionToolIndex.builder(decisionModel)
            .applicabilityThreshold(0.5)   // how confident the model must be that some tool fits
            .minimumRelevance(0.0)         // drop tools with a lower probability
            .build();
}
```

| Builder 方法 | 默认值 | 说明 |
| --- | --- | --- |
| `applicabilityThreshold(double)` | `0.5` | 模型必须有多确定“至少有一个工具符合”才返回工具。低于此值时不返回任何工具。当调用错误工具比不调用更糟时调高它。 |
| `minimumRelevance(double)` | `0.0` | 工具需要的最低概率。为零时，模型给出概率大于零的每个工具都会返回。 |
| `options(DecisionOptions)` | 模型的默认值 | 随每次模型调用发送的选项，例如模型名称。 |

每个返回的工具都带有模型给出的概率作为其 `relevanceScore()`。模型选中的工具排在最前，除非其概率低于 `minimumRelevance` 否则返回；其余工具按概率排序，只返回概率大于零的。因此一个明确的请求返回的工具往往少于 `maxResults`（默认十个）。

例如 “bill Acme Corp for last month” 能找到 `createInvoice`，尽管它与工具不共享任何词；而 “what is the capital of Peru” 不返回任何工具。

还有几点需要知道：

- 请求上的 `categoryFilter` 把搜索限制在名称或描述包含它的工具上，没有工具匹配时被忽略。
- 当会话只有一个工具时，只问模型该工具是否符合，该概率即其得分。
- 未知或空的会话不调用模型就返回空。
- 模型拒答时不返回任何工具。

每次搜索都会把会话中的所有工具发给模型。这对几十个工具效果良好，但提示词随每个工具增长。有数百个工具时，请先用更廉价的索引（如 `VectorToolIndex`）初筛，再让 `DecisionToolIndex` 从候选中挑选。

**相关配置属性**：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.chat.client.tool-search-advisor.tool-index-type` | `ToolIndex` 实现：`regex`、`lucene`、`vector` 或 `decision`。 | `regex` |
| `spring.ai.chat.client.tool-search-advisor.decision.applicability-threshold` | 决策模型必须有多确定“至少一个工具符合”才返回工具。适用于 `tool-index-type=decision`。 | `0.5` |
| `spring.ai.chat.client.tool-search-advisor.decision.minimum-relevance` | 工具需要的最低概率。适用于 `tool-index-type=decision`。 | `0.0` |

只在模型确定有工具符合时才返回工具的决策索引配置示例（需要 `DecisionModel` Bean）：

```properties
spring.ai.chat.client.tool-search-advisor.enabled=true
spring.ai.chat.client.tool-search-advisor.tool-index-type=decision
spring.ai.chat.client.tool-search-advisor.decision.applicability-threshold=0.7
```

另见 [[129 Tool Call Confirmation#工具搜索-tool-search-tool|工具调用确认：工具搜索工具]]——披露的工具需要人工确认时暂停循环。

## 索引逐出 (Index Eviction)

按会话的工具索引会占用内存。`ToolIndexEvictionStrategy` 决定何时释放它们。

默认情况下（`LruEvictionStrategy(1000)`），最多保留 1,000 个活跃会话，一旦超过该上限就逐出最近最少使用的会话。调用 `advisor.evictSession(sessionId)` 可以主动释放某个会话（例如在登出时）。

逐出在每次请求时惰性评估——不需要后台线程。

提供了五种内置策略：

| 策略 | 行为 |
| --- | --- |
| `LruEvictionStrategy(maxSessions)`（**默认**） | 一旦活跃会话数超过 `maxSessions`，就逐出最近最少使用的会话。 |
| `NeverEvictStrategy.INSTANCE` | 永不自动逐出；索引会一直保留，直到显式调用 `evictSession()`。 |
| `AlwaysEvictStrategy.INSTANCE` | 在每次请求前清空会话索引，强制每轮重新完整索引。适用于测试，或工具集每次请求都会变化的情况。 |
| `TtlEvictionStrategy(duration)` | 逐出最近访问时间超过指定 TTL 的会话。 |
| `CompositeEvictionStrategy(strategies...)` | 委托给多个策略；只要**任一**委托策略要求逐出，就逐出该会话。 |

```java
// Default: LRU cap of 1000 sessions — no configuration needed
var advisor = ToolSearchToolCallingAdvisor.builder()
    .toolIndex(toolIndex)
    .build();

// Never evict — manage session lifetime yourself
var advisor = ToolSearchToolCallingAdvisor.builder()
    .toolIndex(toolIndex)
    .evictionStrategy(NeverEvictStrategy.INSTANCE)
    .build();

// Always evict — re-index every request (useful for testing)
var advisor = ToolSearchToolCallingAdvisor.builder()
    .toolIndex(toolIndex)
    .evictionStrategy(AlwaysEvictStrategy.INSTANCE)
    .build();

// LRU with custom cap
var advisor = ToolSearchToolCallingAdvisor.builder()
    .toolIndex(toolIndex)
    .evictionStrategy(new LruEvictionStrategy(200))
    .build();

// Evict sessions idle for more than 30 minutes
var advisor = ToolSearchToolCallingAdvisor.builder()
    .toolIndex(toolIndex)
    .evictionStrategy(new TtlEvictionStrategy(Duration.ofMinutes(30)))
    .build();

// Combine: TTL + LRU cap
var advisor = ToolSearchToolCallingAdvisor.builder()
    .toolIndex(toolIndex)
    .evictionStrategy(new CompositeEvictionStrategy(
        new TtlEvictionStrategy(Duration.ofMinutes(30)),
        new LruEvictionStrategy(200)))
    .build();
```

## Spring Boot 自动配置 (Spring Boot Auto-Configuration)

`spring-ai-starter-tool-search-advisor` 启动器提供了零样板代码的配置方式。用一个属性即可启用：

```properties
spring.ai.chat.client.tool-search-advisor.enabled=true
```

启用后，自动配置会：

- 注册一个类型为 `ToolCallingAdvisor.Builder<?>` 的 `ToolSearchToolCallingAdvisor.Builder` Bean。借助默认 builder 上的 `@ConditionalOnMissingBean` 守护，它会透明地替换默认的 `ToolCallingAdvisor`——你的 `ChatClient` 无需任何代码改动。底层机制参见[[065 Tool Calling|自定义 ToolAdvisor：自动配置集成]]。
- 自动注册一个 `ToolIndex` Bean，除非你的应用显式声明了一个。

### `ToolIndex` 自动选择 (`ToolIndex` Auto-Selection)

设置 `spring.ai.chat.client.tool-search-advisor.tool-index-type` 来选择实现：

| 取值 | 实现 | 要求 |
| --- | --- | --- |
| `regex`（**默认**） | `RegexToolIndex` | 无额外依赖 |
| `lucene` | `LuceneToolIndex` | classpath 上有 `org.apache.lucene:lucene-core`（启动器已捆绑） |
| `vector` | `VectorToolIndex` | 应用上下文中有一个 `VectorStore` Bean |

应用声明的自定义 `ToolIndex` Bean 始终优先——`@ConditionalOnMissingBean` 会跳过自动配置的那个。

### 配置属性参考 (Configuration Properties Reference)

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.chat.client.tool-search-advisor.enabled` | 启用该顾问器。为 `true` 时替换默认的 `ToolCallingAdvisor`。 | `false` |
| `spring.ai.chat.client.tool-search-advisor.tool-index-type` | `ToolIndex` 实现：`regex`、`lucene` 或 `vector`。 | `regex` |
| `spring.ai.chat.client.tool-search-advisor.max-results` | 每次搜索调用返回的最大工具引用数。`null` 使用内置默认值。 | `null` |
| `spring.ai.chat.client.tool-search-advisor.system-message-suffix` | 追加到系统消息的自定义提示词后缀。`null` 使用内置模板。 | `null` |
| `spring.ai.chat.client.tool-search-advisor.reference-tool-name-accumulation` | 为 `true` 时跨所有搜索轮次累积工具名；为 `false` 时只保留最近一轮（含该轮内所有并行调用）。 | `true` |
| `spring.ai.chat.client.tool-search-advisor.session-id-key-name` | 携带对话/会话 ID 的顾问器上下文键。 | `chat_memory_conversation_id` |
| `spring.ai.chat.client.tool-search-advisor.advisor-order` | 该顾问器在顾问器链中的位置。 | `HIGHEST_PRECEDENCE + 300` |
| `spring.ai.chat.client.tool-search-advisor.eviction.lru-max-sessions` | LRU 逐出策略保留的最大活跃会话数。 | `1000` |
| `spring.ai.chat.client.tool-search-advisor.eviction.ttl` | 空闲会话的 TTL。设置后，将使用 LRU+TTL 的复合策略。接受 `java.time.Duration` 字符串（例如 `30m`、`1h`）。 | `null` |
| `spring.ai.chat.client.tool-search-advisor.lucene.min-score-threshold` | 命中被纳入所需的最低 Lucene 分数。仅在 `tool-index-type=lucene` 时生效。 | `0.25` |

### 配置示例 (Example Configurations)

**Lucene，自定义阈值与 TTL 逐出：**

```properties
spring.ai.chat.client.tool-search-advisor.enabled=true
spring.ai.chat.client.tool-search-advisor.tool-index-type=lucene
spring.ai.chat.client.tool-search-advisor.lucene.min-score-threshold=0.4
spring.ai.chat.client.tool-search-advisor.eviction.ttl=30m
```

**向量搜索（需要 `VectorStore` Bean）：**

```properties
spring.ai.chat.client.tool-search-advisor.enabled=true
spring.ai.chat.client.tool-search-advisor.tool-index-type=vector
```

**多租户部署的自定义会话 ID 键：**

```properties
spring.ai.chat.client.tool-search-advisor.enabled=true
spring.ai.chat.client.tool-search-advisor.tool-index-type=vector
spring.ai.chat.client.tool-search-advisor.session-id-key-name=tenantId
```

## 参见 (See Also)

- [[065 Tool Calling|工具调用：扩展到数百个工具]]——概念性概述
- [[066 ToolCallingAdvisor|ToolCallingAdvisor]]——基类与继承的 builder 选项
- [Smart Tool Selection：34–64% 的 token 节省](https://spring.io/blog/2025/12/11/spring-ai-tool-search-tools-tzolov)（2025 年 12 月）——基准测试与方法论
- [[110 Dynamic Tool Discovery|动态工具发现指南]]——完整示例

## 相关笔记

- [[065 Tool Calling]]
- [[066 ToolCallingAdvisor]]
- [[068 ChatModel Tool Calling]]
- [[110 Dynamic Tool Discovery]]
