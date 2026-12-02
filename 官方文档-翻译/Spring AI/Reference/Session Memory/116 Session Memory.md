---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/session.html
status: 已完成
---

# 会话记忆 (Session Memory)

> 原文：https://docs.spring.io/spring-ai/reference/api/session.html（Spring AI 2.1.0 Reference）

会话记忆（session memory）把一段对话保存为只追加的事件日志（append-only log of events），并从该日志的一个视图（view）构建模型看到的提示词。[[064 Chat Memory|对话记忆 (Chat Memory)]] 为每个对话 id 存储一个扁平的消息列表，而会话（session）在其之上补充了智能体在长对话中所需要的东西：

- **结构化事件（Structured events）**：每条消息都是一个 `SessionEvent`，带有 id、时间戳、所属会话和元数据；其他事件类型把同一日志中发生的事情也记录下来。
- **感知轮次的压缩（Turn-aware compaction）**：触发器（trigger）决定历史何时增长得过大，策略（strategy）决定什么离开视图——始终在轮次边界上进行，因此模型永远不会看到没有结果的工具调用、或没有问题的回答。压缩从不修改日志：它追加一个边界（boundary），定义从那时起的视图。
- **存储 SPI（A repository SPI）**：`SessionRepository` 有面向测试的内存实现和面向生产的 JDBC 实现；你自己的存储可以通过同一套契约测试。

会话即是状态；在其上运行的东西不是。带会话 advisor 的 `ChatClient` 就是这样一个运行时（harness）：它读取视图、调用模型、追加发生的事情，自己不保留任何状态，因此一轮可以由任意实例运行，下一轮由另一个实例运行。另一个 harness（例如你自己的循环）通过同一个 `SessionService` 在同一会话上运行。后续能力都建立在这一分离之上：会话将承载它的状态——正在运行的轮次、等待决策的轮次——而每个 harness 都以同样的方式读取和设置它。

## 模块 (Modules)

| 模块 | 构件 (Artifact) | 内容 |
| --- | --- | --- |
| Session | `spring-ai-session` | 核心：`Session`、`SessionEvent`、`SessionService`、带 `InMemorySessionRepository` 的 `SessionRepository`、`EventFilter` 与压缩（含 `ChatModelSummarizer`）。不依赖 `ChatClient`。 |
| Session Advisor | `spring-ai-session-advisor` | `ChatClient` 集成：`SessionMemoryAdvisor`、`SessionTurnAdvisor` 和 `SessionAdvisors`。 |
| JDBC Session | `spring-ai-session-jdbc` | 面向 PostgreSQL、MySQL、MariaDB、Microsoft SQL Server 和 H2 的 `JdbcSessionRepository`，附 schema 脚本。 |
| 自动配置 (Auto-configuration) | `spring-ai-autoconfigure-model-session`、`spring-ai-autoconfigure-model-session-jdbc` | `SessionService` 与 `JdbcSessionRepository` Bean 及其属性。 |
| Starter | `spring-ai-starter-model-session-jdbc` | 以上全部，外加 Spring Boot 的 JDBC starter。 |

## 快速开始 (Quick Start)

添加 starter：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-session-jdbc</artifactId>
</dependency>
```

classpath 上有 `DataSource` 时，Spring Boot 会创建 `JdbcSessionRepository` 和 `SessionService` Bean，从数据库元数据检测 SQL 方言，并初始化嵌入式数据库的 schema。开发阶段使用 PostgreSQL 或 MySQL 时，用 `spring.ai.session.repository.jdbc.initialize-schema=always` 初始化 schema。

把 advisor 接入 `ChatClient`，并在每次调用时传入会话 id：

```java
@Bean
ChatClient chatClient(ChatModel chatModel, SessionService sessionService) {
    return ChatClient.builder(chatModel)
        .defaultAdvisors(SessionAdvisors.builder(sessionService)
            .compaction(new TurnCountTrigger(20), WindowCompactionStrategy.builder().lastTurns(10).build())
            .build())
        .build();
}

String answer = chatClient.prompt()
    .user("Hello!")
    .advisors(SessionAdvisors.session("session-abc"))
    .call()
    .content();
```

尚不存在的会话在首次使用时创建。每次调用都必须提供会话 id：没有回退默认值，因为共享的默认会话会静默地合并不同用户的历史。

不用 Spring Boot、或在测试中，可以基于内存存储库构建服务：

```java
SessionService sessionService = DefaultSessionService.builder()
    .sessionRepository(InMemorySessionRepository.builder().build())
    .build();
```

> 注意：`InMemorySessionRepository` 仅供测试和演示：会话在重启后丢失，且不跨实例共享。

## 下一步 (Where to go next)

- [[117 Session Concepts|概念 (Concepts)]]：会话、事件、轮次、活动视图和 `SessionService` API。
- [[118 Session Event Filtering|事件过滤 (Event Filtering)]]：一次读取返回什么，以及为什么窗口保持轮次完整。
- [[119 Session Compaction|压缩 (Compaction)]]：触发器、窗口策略、摘要（summarization）以及一次压缩如何被记录。
- [[120 Session Recall|回忆 (Recall)]]：日志上的关键词搜索，以及把它交给模型的 `conversation_search` 工具。
- [[121 Session System Messages|系统消息 (System Messages)]]：为什么系统提示词是配置，以及存储它的开关。
- [[122 Session ChatClient Integration|ChatClient 集成 (ChatClient Integration)]]：各 advisor、它们的上下文键以及它们存储什么。
- [[123 Session JDBC Repository|JDBC 存储库 (JDBC Repository)]]：表、方言、自动配置属性，以及如何编写自己的存储库。
- [[124 Session Extension Points|扩展点 (Extension Points)]]：自定义事件类型、由日志派生的状态、围绕会话 advisor 的 advisor，以及被装饰的服务。

## 相关笔记

- [[064 Chat Memory]]
- [[114 Upgrade Notes]]
- [[004 Chat Client API]]
- [[005 Advisors]]
