---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat-memory.html
status: 已完成
---

# 对话记忆 (Chat Memory)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat-memory.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**：自 Spring AI 2.1 起，`ChatMemory` API（含 `MessageWindowChatMemory`、`ChatMemoryRepository` 及 JDBC/Cassandra/Neo4j/MongoDB/Redis 存储库与自动配置）及 `MessageChatMemoryAdvisor` 已弃用，计划在 3.0.0 移除，由**会话记忆（Session Memory）**取代。本文其余部分描述的仍是现有 API 的行为。迁移方案见下文「[迁移到会话记忆 (Migrating to Session Memory)](#迁移到会话记忆-migrating-to-session-memory)」一节及 [[114 Upgrade Notes|升级说明]]。

大语言模型（LLM）是无状态的，也就是说它们不会保留此前交互的信息。当你想在多次交互之间维持上下文或状态时，这会成为一项限制。为解决这个问题，Spring AI 提供了对话记忆（chat memory）能力，让你能够在与 LLM 的多次交互之间存储和检索信息。

`ChatMemory` 抽象允许你实现多种类型的记忆以支持不同的用例。消息的底层存储由 `ChatMemoryRepository` 负责，它的唯一职责就是存储和检索消息。保留哪些消息、何时删除它们，由 `ChatMemory` 实现自行决定。策略示例包括：保留最近 N 条消息、保留某段时间内的消息，或保留到某个 token 上限为止的消息。

在选择记忆类型之前，理解对话记忆（chat memory）与对话历史（chat history）之间的区别至关重要。

- **对话记忆（Chat Memory）**：大语言模型为在整段对话中维持上下文感知而保留并使用的信息。
- **对话历史（Chat History）**：完整的对话历史，包括用户与模型之间交换的所有消息。

`ChatMemory` 抽象是为管理**对话记忆**而设计的。它允许你存储和检索与当前对话上下文相关的消息。然而，它并不最适合存储**对话历史**。如果你需要保留所有已交换消息的完整记录，应考虑使用不同的方案，例如依赖 Spring Data 来高效存储和检索完整的对话历史。

## 快速开始 (Quick Start)

Spring AI 会自动配置一个 `ChatMemory` Bean，你可以直接在应用中使用它。默认情况下，它使用内存存储库来存储消息（`InMemoryChatMemoryRepository`），并使用 `MessageWindowChatMemory` 实现来管理对话历史。如果已经配置了其他存储库（例如 Cassandra、JDBC 或 Neo4j），Spring AI 会改用那一个。

```java
@Autowired
ChatMemory chatMemory;
```

接下来的各节将更详细地介绍 Spring AI 中可用的不同记忆类型与存储库。

## 使用对话 ID (Working with Conversation IDs)

每一次对话记忆操作都以某个对话 ID 作为键。`ChatMemory` 和 `ChatMemoryRepository` 抽象使用该标识符来决定读取、追加或删除哪一段对话，并且它必须始终被显式提供。

对话 ID 是唯一用于界定一段对话作用域的东西。消息的存储和检索都严格针对所提供的那个对话 ID，因此如何分配这些 ID，决定了各次交互是被归到同一组还是彼此隔离。

在多用户应用中，应让对话 ID 对每个用户（如果单个用户可以有多个对话，则对每个对话）唯一，这样每个用户的消息都会留在自己的对话中。一种常见做法是在服务端根据当前用户或会话推导出该 ID，而不是使用固定或共享的值：

```java
// Build the conversation ID from the current user/session so each
// user's messages are kept in their own conversation.
String conversationId = currentUser.getId() + ":" + httpSession.getId();

chatClient.prompt()
    .user(userInput)
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
    .call()
    .content();
```

随着应用规模增长，以下做法有助于让对话保持有条理：

- 为每个用户分配不同的对话 ID；当单个用户可以持有多个对话时，则为每个对话分配不同的 ID。
- 在服务端根据用户或会话推导出对话 ID，而不是在多个用户之间复用同一个固定值。
- 在列举或删除对话时，只针对属于当前用户的对话 ID 操作，而不是跨所有对话 ID 操作。

## 记忆类型 (Memory Types)

`ChatMemory` 抽象允许你实现多种类型的记忆以适配不同用例。记忆类型的选择会显著影响应用的性能与行为。本节介绍 Spring AI 提供的内置记忆类型及其特性。

### 消息窗口对话记忆 (Message Window Chat Memory)

`MessageWindowChatMemory` 维护一个不超过指定最大条数的滑动消息窗口。当消息数量超过该上限时，较旧的消息会被逐出，同时始终保留 `SystemMessage` 实例。默认窗口大小为 20 条消息。

```java
MessageWindowChatMemory memory = MessageWindowChatMemory.builder()
    .maxMessages(10)
    .build();
```

这是 Spring AI 自动配置 `ChatMemory` Bean 时使用的默认消息类型。

#### 按轮次边界逐出 (Turn-boundary eviction)

当需要逐出时，`MessageWindowChatMemory` 总是删除完整的轮次（turn），而不会从轮次中间截断。一个**轮次**从一条 `UserMessage` 开始，包含其后的所有助手回复、工具调用与工具响应，直到下一条 `UserMessage` 为止。如果原始的逐出点落在非用户消息上（例如工具调用交互过程中间的一条助手回复），则切割点会向后推进到下一条 `UserMessage`，以保证保留下来的窗口始终从一个完整的轮次开始。

这意味着 `maxMessages` 是所存储消息数量的**上界**——当需要对齐到下一个轮次边界时，实际条数可能略少一些。

> **注意**：如果 `maxMessages` 小于单个完整轮次（例如一个超过窗口大小的多步工具调用交互），则所有非系统消息都可能被逐出，直到再添加一条新的 `UserMessage`。请把 `maxMessages` 设置得足够宽裕，至少能容纳你用例中的一个代表性轮次。

## 记忆存储 (Memory Storage)

Spring AI 提供了 `ChatMemoryRepository` 抽象用于存储对话记忆。本节介绍 Spring AI 提供的内置存储库及其用法，但你也可以在需要时实现自己的存储库。

### 内存存储库 (In-Memory Repository)

`InMemoryChatMemoryRepository` 使用 `ConcurrentHashMap` 在内存中存储消息。

默认情况下，如果尚未配置其他存储库，Spring AI 会自动配置一个类型为 `InMemoryChatMemoryRepository` 的 `ChatMemoryRepository` Bean，你可以直接在应用中使用它。

```java
@Autowired
ChatMemoryRepository chatMemoryRepository;
```

如果你更愿意手动创建 `InMemoryChatMemoryRepository`，可以这样做：

```java
ChatMemoryRepository repository = new InMemoryChatMemoryRepository();
```

### JdbcChatMemoryRepository

`JdbcChatMemoryRepository` 是一个内置实现，使用 JDBC 把消息存储到关系型数据库中。它开箱即支持多种数据库，适用于需要对对话记忆进行持久化存储的应用。

消息按升序（从最旧到最新）检索，这正是 LLM 对话历史所期望的格式。顺序由一个 `sequence_id` 列维护，该列记录每条消息在其对话中的位置。每条消息还会存储一个创建 `timestamp`，它以 `java.time.Instant` 的形式暴露在消息元数据的 `JdbcChatMemoryRepository.CONVERSATION_TS` 键下，因此应用可以展示消息的创建时间。

> **警告**：**`JdbcChatMemoryRepository` 不支持工具调用消息。**
> 包含工具调用的 `AssistantMessage` 实例以及 `ToolResponseMessage` 实例会在保存时被静默过滤掉，不会出现在检索到的对话历史中。
> 如果你的应用使用了工具调用，请考虑 [Spring AI Session](https://spring-ai-community.github.io/spring-ai-session/latest/) 项目以及 [JDBC session store](https://spring-ai-community.github.io/spring-ai-session/latest/session-jdbc/)，它们能正确持久化所有消息类型。

首先，向你的项目添加以下依赖：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-chat-memory-repository-jdbc</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-chat-memory-repository-jdbc'
}
```

Spring AI 为 `JdbcChatMemoryRepository` 提供了自动配置，你可以直接在应用中使用它。

```java
@Autowired
JdbcChatMemoryRepository chatMemoryRepository;

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

如果你更愿意手动创建 `JdbcChatMemoryRepository`，可以通过提供一个 `JdbcTemplate` 实例和一个 `JdbcChatMemoryRepositoryDialect` 来完成：

```java
ChatMemoryRepository chatMemoryRepository = JdbcChatMemoryRepository.builder()
    .jdbcTemplate(jdbcTemplate)
    .dialect(new PostgresChatMemoryRepositoryDialect())
    .build();

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

#### 读取消息时间戳 (Reading Message Timestamps)

每条存储的消息都会记录其创建时间。该时间戳以 `java.time.Instant` 的形式出现在消息元数据的 `JdbcChatMemoryRepository.CONVERSATION_TS` 键下，这对于在 UI 中展示消息时间很有用：

```java
List<Message> messages = chatMemory.get(conversationId);
for (Message message : messages) {
    Instant createdAt = (Instant) message.getMetadata().get(JdbcChatMemoryRepository.CONVERSATION_TS);
}
```

当对话再次被保存时，该时间戳会被保留，因此在整个对话生命周期内，消息都会保持其原始创建时间。

#### 支持的数据库与方言抽象 (Supported Databases and Dialect Abstraction)

Spring AI 通过方言抽象支持多种关系型数据库。以下数据库开箱即支持：

- PostgreSQL
- MySQL / MariaDB
- SQL Server
- HSQLDB
- Oracle Database

使用 `JdbcChatMemoryRepositoryDialect.from(DataSource)` 时，可以从 JDBC URL 自动检测正确的方言。你也可以通过实现 `JdbcChatMemoryRepositoryDialect` 接口来扩展对其他数据库的支持。

#### 配置属性 (Configuration Properties)

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.chat.memory.repository.jdbc.initialize-schema` | 控制何时初始化 schema。取值：`embedded`（默认）、`always`、`never`。 | `embedded` |
| `spring.ai.chat.memory.repository.jdbc.schema` | 用于初始化表的 schema 脚本位置。支持 `classpath:` URL 和平台占位符。 | `classpath:org/springframework/ai/chat/memory/repository/jdbc/schema-@@platform@@.sql` |
| `spring.ai.chat.memory.repository.jdbc.platform` | 当使用 `@@platform@@` 占位符时，初始化脚本中所使用的平台。 | *自动检测* |

#### Schema 初始化 (Schema Initialization)

自动配置会在启动时使用针对你的数据库的厂商专用 SQL 脚本自动创建 `SPRING_AI_CHAT_MEMORY` 表。默认情况下，schema 初始化只对嵌入式数据库（H2、HSQL、Derby 等）运行。

> **注意**：从 2.0.0 开始，schema 在原有的 `timestamp` 列（现在通过消息元数据暴露）之外，新增了一个用于决定消息顺序的 `sequence_id` 列。升级已有应用需要添加这一新列；迁移步骤请参见[[114 Upgrade Notes|升级说明（Upgrade Notes）]]。

你可以使用 `spring.ai.chat.memory.repository.jdbc.initialize-schema` 属性控制 schema 初始化：

```properties
spring.ai.chat.memory.repository.jdbc.initialize-schema=embedded # Only for embedded DBs (default)
spring.ai.chat.memory.repository.jdbc.initialize-schema=always   # Always initialize
spring.ai.chat.memory.repository.jdbc.initialize-schema=never    # Never initialize (useful with Flyway/Liquibase)
```

要覆盖 schema 脚本位置，请使用：

```properties
spring.ai.chat.memory.repository.jdbc.schema=classpath:/custom/path/schema-mysql.sql
```

#### 扩展方言 (Extending Dialects)

要增加对新数据库的支持，请实现 `JdbcChatMemoryRepositoryDialect` 接口，并提供用于选择、插入和删除消息的 SQL。然后即可把你的自定义方言传给存储库 builder。

```java
ChatMemoryRepository chatMemoryRepository = JdbcChatMemoryRepository.builder()
    .jdbcTemplate(jdbcTemplate)
    .dialect(new MyCustomDbDialect())
    .build();
```

### CassandraChatMemoryRepository

`CassandraChatMemoryRepository` 使用 Apache Cassandra 存储消息。它适用于需要对对话记忆进行持久化存储的应用，尤其是对可用性、持久性、可伸缩性有要求，以及希望利用存活时间（TTL，time-to-live）特性的场景。

`CassandraChatMemoryRepository` 采用时间序列式 schema，会保留所有历史对话窗口的记录，这对治理与审计很有价值。建议把存活时间设置为某个值，例如三年。

消息按时间戳升序（从最旧到最新）检索，这正是 LLM 对话历史所期望的格式。

要使用 `CassandraChatMemoryRepository`，首先向你的项目添加依赖：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-chat-memory-repository-cassandra</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-chat-memory-repository-cassandra'
}
```

Spring AI 为 `CassandraChatMemoryRepository` 提供了自动配置，你可以直接在应用中使用它。

```java
@Autowired
CassandraChatMemoryRepository chatMemoryRepository;

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

如果你更愿意手动创建 `CassandraChatMemoryRepository`，可以通过提供一个 `CassandraChatMemoryRepositoryConfig` 实例来完成：

```java
ChatMemoryRepository chatMemoryRepository = CassandraChatMemoryRepository
    .create(CassandraChatMemoryRepositoryConfig.builder().withCqlSession(cqlSession));

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

#### 配置属性 (Configuration Properties)

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.cassandra.contactPoints` | 用于发起集群发现的主机 | `127.0.0.1` |
| `spring.cassandra.port` | 要连接的 Cassandra 原生协议端口 | `9042` |
| `spring.cassandra.localDatacenter` | 要连接的 Cassandra 数据中心 | `datacenter1` |
| `spring.ai.chat.memory.cassandra.time-to-live` | 写入 Cassandra 的消息的存活时间（TTL） | |
| `spring.ai.chat.memory.cassandra.keyspace` | Cassandra keyspace | `springframework` |
| `spring.ai.chat.memory.cassandra.messages-column` | 用于存储消息的 Cassandra 列名 | `springframework` |
| `spring.ai.chat.memory.cassandra.table` | Cassandra 表名 | `ai_chat_memory` |
| `spring.ai.chat.memory.cassandra.initialize-schema` | 是否在启动时初始化 schema。 | `true` |

#### Schema 初始化 (Schema Initialization)

自动配置会自动创建 `ai_chat_memory` 表。

你可以通过把属性 `spring.ai.chat.memory.repository.cassandra.initialize-schema` 设置为 `false` 来禁用 schema 初始化。

> **警告**：**`CassandraChatMemoryRepository` 不支持工具调用消息。**
> 包含工具调用的 `AssistantMessage` 实例以及 `ToolResponseMessage` 实例会在保存时被静默过滤掉，不会出现在检索到的对话历史中。
> 如果你的应用使用了工具调用，请考虑 [Spring AI Session](https://spring-ai-community.github.io/spring-ai-session/latest/) 项目以及 [JDBC session store](https://spring-ai-community.github.io/spring-ai-session/latest/session-jdbc/)，它们能正确持久化所有消息类型。

### Neo4j ChatMemoryRepository

`Neo4jChatMemoryRepository` 是一个内置实现，使用 Neo4j 在属性图数据库中以节点和关系的形式存储对话消息。它适用于希望利用 Neo4j 图能力来实现对话记忆持久化的应用。

消息按消息索引升序（从最旧到最新）检索，这正是 LLM 对话历史所期望的格式。

首先，向你的项目添加以下依赖：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-chat-memory-repository-neo4j</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-chat-memory-repository-neo4j'
}
```

Spring AI 为 `Neo4jChatMemoryRepository` 提供了自动配置，你可以直接在应用中使用它。

```java
@Autowired
Neo4jChatMemoryRepository chatMemoryRepository;

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

如果你更愿意手动创建 `Neo4jChatMemoryRepository`，可以通过提供一个 Neo4j `Driver` 实例来完成：

```java
ChatMemoryRepository chatMemoryRepository = Neo4jChatMemoryRepository.builder()
    .driver(driver)
    .build();

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

#### 配置属性 (Configuration Properties)

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.chat.memory.repository.neo4j.session-label` | 存储会话的节点标签 | `Session` |
| `spring.ai.chat.memory.repository.neo4j.message-label` | 存储消息的节点标签 | `Message` |
| `spring.ai.chat.memory.repository.neo4j.tool-call-label` | 存储工具调用（例如助手消息中的工具调用）的节点标签 | `ToolCall` |
| `spring.ai.chat.memory.repository.neo4j.metadata-label` | 存储消息元数据的节点标签 | `Metadata` |
| `spring.ai.chat.memory.repository.neo4j.tool-response-label` | 存储工具响应的节点标签 | `ToolResponse` |
| `spring.ai.chat.memory.repository.neo4j.media-label` | 存储与消息关联的媒体内容的节点标签 | `Media` |

> **注意**：标签值必须是合法的 Neo4j 标识符：必须以字母或下划线开头，并且只能包含字母、数字或下划线。提供不符合这些要求的值会导致应用启动时抛出 `IllegalArgumentException`。

#### 索引初始化 (Index Initialization)

Neo4j 存储库会自动确保为对话 ID 和消息索引创建索引以优化性能。如果你使用自定义标签，也会为这些标签创建索引。无需进行 schema 初始化，但应确保你的 Neo4j 实例对应用可访问。

### CosmosDBChatMemoryRepository

`CosmosDBChatMemoryRepository` 对话记忆存储库支持以外部模块的形式提供，由 Azure Cosmos DB 团队维护。更多信息请参见[相关文档](https://azurecosmosdb.github.io/spring-ai/docs/chat-memory.html)。

### MongoChatMemoryRepository

`MongoChatMemoryRepository` 是一个内置实现，使用 MongoDB 存储消息。它适用于需要灵活、面向文档的数据库来持久化对话记忆的应用。

消息按时间戳升序（从最旧到最新）检索，这正是 LLM 对话历史所期望的格式。所有对话记忆存储库实现的这一排序行为都是一致的。

> **警告**：**`MongoChatMemoryRepository` 不支持工具调用消息。**
> 包含工具调用的 `AssistantMessage` 实例以及 `ToolResponseMessage` 实例会在保存时被静默过滤掉，不会出现在检索到的对话历史中。
> 如果你的应用使用了工具调用，请考虑 [Spring AI Session](https://spring-ai-community.github.io/spring-ai-session/latest/) 项目以及 [JDBC session store](https://spring-ai-community.github.io/spring-ai-session/latest/session-jdbc/)，它们能正确持久化所有消息类型。

首先，向你的项目添加以下依赖：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-chat-memory-repository-mongodb</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-chat-memory-repository-mongodb'
}
```

Spring AI 为 `MongoChatMemoryRepository` 提供了自动配置，你可以直接在应用中使用它。

```java
@Autowired
MongoChatMemoryRepository chatMemoryRepository;

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

如果你更愿意手动创建 `MongoChatMemoryRepository`，可以通过提供一个 `MongoTemplate` 实例来完成：

```java
ChatMemoryRepository chatMemoryRepository = MongoChatMemoryRepository.builder()
    .mongoTemplate(mongoTemplate)
    .build();

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

#### 配置属性 (Configuration Properties)

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.chat.memory.repository.mongo.create-indices` | 是否应在启动时自动创建或重建索引。注意：修改 TTL 值会删除 TTL 索引并重新创建它。 | `false` |
| `spring.ai.chat.memory.repository.mongo.ttl` | 写入 MongoDB 的消息的存活时间（TTL），单位为秒。若未设置，消息将无限期存储。 | `0` |

#### 集合初始化 (Collection Initialization)

自动配置会在启动时自动创建 `ai_chat_memory` 集合（如果它尚不存在）。

### RedisChatMemoryRepository

`RedisChatMemoryRepository` 是一个内置实现，使用 Redis Stack（配合 Redis Query Engine 与 RedisJSON）存储对话消息。它适用于需要高性能、低延迟的对话记忆持久化，并可选支持 TTL（存活时间）以及高级查询能力的应用。

该存储库把消息以 JSON 文档的形式存储，并创建搜索索引以实现高效查询。它还通过 `AdvancedRedisChatMemoryRepository` 接口提供扩展查询能力，可按内容、类型、时间范围和元数据搜索消息。

消息按时间戳升序（从最旧到最新）检索，这正是 LLM 对话历史所期望的格式。

首先，向你的项目添加以下依赖：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-chat-memory-repository-redis</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-chat-memory-repository-redis'
}
```

Spring AI 为 `RedisChatMemoryRepository` 提供了自动配置，你可以直接在应用中使用它。

```java
@Autowired
RedisChatMemoryRepository chatMemoryRepository;

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

如果你更愿意手动创建 `RedisChatMemoryRepository`，可以通过提供一个 `RedisClient` 客户端来完成：

```java
RedisClient jedisClient = RedisClient.builder().hostAndPort("localhost", 6379).build();

ChatMemoryRepository chatMemoryRepository = RedisChatMemoryRepository.builder()
    .jedisClient(jedisClient)
    .indexName("my-chat-index")
    .keyPrefix("my-chat:")
    .timeToLive(Duration.ofHours(24))
    .build();

ChatMemory chatMemory = MessageWindowChatMemory.builder()
    .chatMemoryRepository(chatMemoryRepository)
    .maxMessages(10)
    .build();
```

#### 配置属性 (Configuration Properties)

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.chat.memory.repository.redis.host` | Redis 服务器主机 | `localhost` |
| `spring.ai.chat.memory.repository.redis.port` | Redis 服务器端口 | `6379` |
| `spring.ai.chat.memory.repository.redis.username` | Redis ACL 用户名 | *无* |
| `spring.ai.chat.memory.repository.redis.password` | Redis 服务器密码 | *无* |
| `spring.ai.chat.memory.repository.redis.index-name` | Redis 搜索索引的名称 | `chat-memory-idx` |
| `spring.ai.chat.memory.repository.redis.key-prefix` | 对话记忆条目的键前缀 | `chat-memory:` |
| `spring.ai.chat.memory.repository.redis.time-to-live` | 对话记忆条目的存活时间（例如 `24h`、`30d`） | *无过期* |
| `spring.ai.chat.memory.repository.redis.initialize-schema` | 是否在启动时初始化 Redis schema | `true` |
| `spring.ai.chat.memory.repository.redis.max-conversation-ids` | 返回的最大对话 ID 数量 | `1000` |
| `spring.ai.chat.memory.repository.redis.max-messages-per-conversation` | 每段对话返回的最大消息数 | `1000` |

#### 高级查询 (Advanced Querying)

`RedisChatMemoryRepository` 还实现了 `AdvancedRedisChatMemoryRepository`，它提供扩展查询能力：

```java
// Cast to access advanced features
AdvancedRedisChatMemoryRepository advancedRepo = (AdvancedRedisChatMemoryRepository) chatMemoryRepository;

// Find messages by type across all conversations
List<MessageWithConversation> userMessages = advancedRepo.findByType(MessageType.USER, 100);

// Find messages containing specific content
List<MessageWithConversation> results = advancedRepo.findByContent("Spring AI", 50);

// Find messages within a time range
List<MessageWithConversation> recentMessages = advancedRepo.findByTimeRange(
    conversationId,
    Instant.now().minus(Duration.ofHours(1)),
    Instant.now(),
    100
);

// Find messages by metadata
List<MessageWithConversation> priorityMessages = advancedRepo.findByMetadata("priority", "high", 50);

// Execute custom Redis queries
List<MessageWithConversation> customResults = advancedRepo.executeQuery("@type:USER @content:Redis", 100);
```

#### 元数据字段索引 (Metadata Field Indexing)

为了能够对自定义元数据字段进行高效查询，你可以配置元数据字段定义：

```properties
spring.ai.chat.memory.repository.redis.metadata-fields[0].name=priority
spring.ai.chat.memory.repository.redis.metadata-fields[0].type=tag
spring.ai.chat.memory.repository.redis.metadata-fields[1].name=score
spring.ai.chat.memory.repository.redis.metadata-fields[1].type=numeric
spring.ai.chat.memory.repository.redis.metadata-fields[2].name=category
spring.ai.chat.memory.repository.redis.metadata-fields[2].type=tag
```

支持的字段类型包括：`tag`（用于精确匹配过滤）、`text`（用于全文搜索）和 `numeric`（用于范围查询）。

#### Schema 初始化 (Schema Initialization)

自动配置会在启动时自动创建 Redis 搜索索引（如果它尚不存在）。你可以通过设置 `spring.ai.chat.memory.repository.redis.initialize-schema=false` 来禁用该行为。

#### 环境要求 (Requirements)

- Redis Stack 7.0 或更高版本（包含 Redis Query Engine 与 RedisJSON 模块）
- Jedis 客户端库（已作为依赖包含在内）

## Chat Client 中的对话记忆 (Memory in Chat Client)

使用 `ChatClient` API 时，你可以提供一个 `ChatMemory` 实现，以在多次交互之间维持对话上下文。

Spring AI 提供了若干内置的 Advisor（顾问器），你可以根据需要使用它们来配置 `ChatClient` 的记忆行为。

> **警告**：目前，执行工具调用时与大语言模型交换的中间消息不会存入记忆。这是当前实现的限制，将在未来版本中解决。如果你需要存储这些消息，请参阅[[065 Tool Calling|用户控制的工具执行（User Controlled Tool Execution）]]相关说明。

- `MessageChatMemoryAdvisor`。该顾问器使用所提供的 `ChatMemory` 实现来管理对话记忆。在每次交互时，它从记忆中检索对话历史，并作为一组消息将其包含进提示词中。
- `VectorStoreChatMemoryAdvisor`。该顾问器使用所提供的 `VectorStore` 实现来管理对话记忆。在每次交互时，它从向量存储中检索对话历史，并以纯文本形式追加到系统消息中。

例如，如果你想把 `MessageWindowChatMemory` 与 `MessageChatMemoryAdvisor` 一起使用，可以按如下方式配置：

```java
ChatMemory chatMemory = MessageWindowChatMemory.builder().build();

ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
    .build();
```

当对 `ChatClient` 发起调用时，记忆将由 `MessageChatMemoryAdvisor` 自动管理。对话历史将根据指定的对话 ID 从记忆中检索。

> **重要**：`ChatMemory.CONVERSATION_ID` 参数对所有 memory advisor 都是**必需的**。省略该参数的调用会在运行时抛出 `IllegalArgumentException`。不存在默认对话 ID。

```java
String conversationId = "007";

chatClient.prompt()
    .user("Do I have license to code?")
    .advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))
    .call()
    .content();
```

### VectorStoreChatMemoryAdvisor

#### 自定义模板 (Custom Template)

`VectorStoreChatMemoryAdvisor` 使用一个默认模板，把检索到的对话记忆增强到系统消息中。你可以通过 `.promptTemplate()` builder 方法提供自己的 `PromptTemplate` 对象来自定义该行为。

> **注意**：这里提供的 `PromptTemplate` 自定义的是该顾问器如何把检索到的记忆与系统消息合并。这与在 `ChatClient` 自身上配置 `TemplateRenderer`（使用 `.templateRenderer()`）不同，后者影响的是顾问器运行**之前**对初始用户/系统提示词内容的渲染。关于客户端级模板渲染的更多细节，参见[[004 Chat Client API|ChatClient 提示词模板（ChatClient Prompt Templates）]]。

自定义的 `PromptTemplate` 可以使用任意 `TemplateRenderer` 实现（默认使用基于 [StringTemplate](https://www.stringtemplate.org/) 引擎的 `StPromptTemplate`）。重要要求是模板必须包含以下两个占位符：

- 一个 `instructions` 占位符，用于接收原始系统消息。
- 一个 `long_term_memory` 占位符，用于接收检索到的对话记忆。

## Chat Model 中的对话记忆 (Memory in Chat Model)

如果你是直接使用 `ChatModel` 而不是 `ChatClient`，可以显式地管理记忆：

```java
// Create a memory instance
ChatMemory chatMemory = MessageWindowChatMemory.builder().build();
String conversationId = "007";

// First interaction
UserMessage userMessage1 = new UserMessage("My name is James Bond");
chatMemory.add(conversationId, userMessage1);
ChatResponse response1 = chatModel.call(new Prompt(chatMemory.get(conversationId)));
chatMemory.add(conversationId, response1.getResult().getOutput());

// Second interaction
UserMessage userMessage2 = new UserMessage("What is my name?");
chatMemory.add(conversationId, userMessage2);
ChatResponse response2 = chatModel.call(new Prompt(chatMemory.get(conversationId)));
chatMemory.add(conversationId, response2.getResult().getOutput());

// The response will contain "James Bond"
```

## 迁移到会话记忆 (Migrating to Session Memory)

> 译注：本节为 2.1 新增内容，原文为官方迁移指南 “Migrating to Session Memory”（https://docs.spring.io/spring-ai/reference/upgrading/session-memory.html）。

会话记忆（session memory）取代了 `ChatMemory` API。会话（session）把对话保存为只追加的事件日志（append-only log of events），提示词由日志的一个视图构建，因此窗口化（windowing）或压缩（compaction）永远不会丢失已说过的内容，也永远不会把一轮对话拆开。

| 对话记忆 (Chat memory) | 会话记忆 (Session memory) |
| --- | --- |
| `MessageChatMemoryAdvisor.builder(chatMemory)` | `SessionAdvisors.builder(sessionService)`（来自 `spring-ai-session-advisor`） |
| `ChatMemory.CONVERSATION_ID` | `MemoryAdvisor.CONVERSATION_ID`（同一个键），或 `SessionAdvisors.session(conversationId)` |
| `MessageWindowChatMemory`、`maxMessages` | 记忆 advisor 上的窗口、`EventFilter.lastN`，或压缩（compaction） |
| `chatMemory.get(id)`、`add(id, messages)`、`clear(id)` | `sessionService.getActiveMessages(id)`、`appendMessage(id, message)`、`delete(id)`；需先创建会话（`findOrCreate`） |
| `ChatMemoryRepository`、`InMemoryChatMemoryRepository` | `SessionRepository`、`InMemorySessionRepository` |
| `JdbcChatMemoryRepository`、`spring-ai-starter-model-chat-memory-repository-jdbc` | `JdbcSessionRepository`、`spring-ai-starter-model-session-jdbc`：PostgreSQL、MySQL、MariaDB、Microsoft SQL Server 和 H2 |
| Cassandra、Neo4j、MongoDB、Redis 存储库；HSQLDB、Oracle、SQLite 方言 | 暂无对应的会话实现；计划在 3.0.0 之前提供（届时这些模块将被移除）。在此之前，可以自行实现 `SessionRepository` 并用 `spring-ai-test` 中的 `AbstractSessionRepositoryContractTests` 自检，方言则实现 `JdbcSessionRepositoryDialect` |

上下文键保持不变，因此设置 `ChatMemory.CONVERSATION_ID` 的请求可以不变地到达会话 advisor：

```java
// Before
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
    .build();

// After
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(SessionAdvisors.builder(sessionService).build())
    .build();

chatClient.prompt()
    .user("Hello")
    .advisors(SessionAdvisors.session(conversationId))
    .call()
    .content();
```

classpath 上有 `spring-ai-starter-model-session-jdbc` 时，`SessionService` 会基于应用的 `DataSource` 自动配置。

两种存储不共享表：保存在 `SPRING_AI_CHAT_MEMORY` 中的对话不会被会话记忆读取。

## 相关笔记

- [[116 Session Memory]]（2.1 新增：会话记忆总览）
- [[004 Chat Client API]]
- [[005 Advisors]]
- [[065 Tool Calling]]
- [[081 Retrieval Augmented Generation (RAG)]]
- [[114 Upgrade Notes]]
