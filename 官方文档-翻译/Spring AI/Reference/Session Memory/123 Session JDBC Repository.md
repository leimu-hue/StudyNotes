---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/session/jdbc.html
status: 已完成
---

# JDBC 存储库 (JDBC Repository)

> 原文：https://docs.spring.io/spring-ai/reference/api/session/jdbc.html（Spring AI 2.1.0 Reference）

`spring-ai-session-jdbc` 把会话存储在关系型数据库中。开箱即用支持 PostgreSQL、MySQL、MariaDB、Microsoft SQL Server 和 H2。

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-session-jdbc</artifactId>
</dependency>
```

## 表 (Tables)

```
AI_SESSION          session metadata: id, created_at, expires_at, metadata JSON, event_version
AI_SESSION_INDEX    the indexed metadata attributes: session_id, attr_name, attr_value (FK → AI_SESSION)
AI_SESSION_EVENT    the event log, ordered by a database-assigned seq (FK → AI_SESSION, ON DELETE CASCADE)
```

日志是只追加的：压缩追加一个按事件 id 指明活动视图的 `COMPACTION` 行，绝不更新或删除行。

## Schema

Schema 脚本在 classpath 上。每个受支持的数据库都有一个方言（从数据库元数据检测）和一个脚本：

| 数据库 | 方言 (Dialect) | 脚本 |
| --- | --- | --- |
| PostgreSQL | `PostgresJdbcSessionRepositoryDialect` | `org/springframework/ai/session/jdbc/schema-postgresql.sql` |
| MySQL、MariaDB | `MysqlJdbcSessionRepositoryDialect` | `org/springframework/ai/session/jdbc/schema-mysql.sql` |
| Microsoft SQL Server（2016 及以上） | `SqlServerJdbcSessionRepositoryDialect` | `org/springframework/ai/session/jdbc/schema-sqlserver.sql` |
| H2 | `H2JdbcSessionRepositoryDialect` | `org/springframework/ai/session/jdbc/schema-h2.sql` |

其他数据库在启动时以 `IllegalStateException` 被拒绝；要用别的数据库，请实现 `JdbcSessionRepositoryDialect` 并传给 builder。

使用自动配置时，`initialize-schema` 在启动时执行脚本。否则请用 Spring Boot 的 SQL 初始化（`spring.sql.init.schema-locations=classpath:org/springframework/ai/session/jdbc/schema-postgresql.sql`），或把脚本拷入你的迁移工具。脚本可安全重复执行。

## 手动装配 Bean (Manual bean setup)

```java
@Bean
SessionRepository sessionRepository(DataSource dataSource) {
    return JdbcSessionRepository.builder()
        .dataSource(dataSource)                               // the dialect is detected
        .build();
}

@Bean
SessionService sessionService(SessionRepository sessionRepository) {
    return DefaultSessionService.builder().sessionRepository(sessionRepository).build();
}
```

Builder 接受可选覆盖：

```java
JdbcSessionRepository.builder()
    .dataSource(dataSource)
    .dialect(new PostgresJdbcSessionRepositoryDialect())      // an explicit dialect
    .transactionManager(transactionManager)                   // a transaction manager of your own
    .jsonMapper(jsonMapper)                                   // the JSON serialization of metadata and payloads
    .indexedAttributes(Set.of("tenant"))                      // besides the principal name
    .build();
```

## 设计说明 (Design notes)

**事件序列化**：一个事件存四列：`event_type`、`message_type`（携带消息的事件的 `MessageType`，否则 `NULL`）、`message_content`（该消息的纯文本，单独成列以便存储搜索）和 `payload`（JSON，永不为 `NULL`）。会话与事件的 `metadata` 列也是 JSON，同样永不为 `NULL`；由早期脚本创建的可空表需要补上该约束。带消息的事件其 payload 持有消息有序的 Spring AI `MessagePart` 及其元数据，用部件自身的多态 JSON 序列化，因此媒体、工具调用、工具结果和提供商签名的推理都能完整往返。对任何其他事件类型，它持有 `SessionEvent.getPayload()`。`SessionEventCodec` 定义了该形态，你自己的存储可以保持一致。

**幂等追加**：`appendEvent` 在插入前于会话行锁下查询事件 id。同一会话已存储的 id 是重试的追加、是空操作；属于其他会话的 id 被拒绝。先检查而不是依赖唯一约束冲突，可以避免重放把调用方周边事务标记为 rollback-only，或在 PostgreSQL 上、以及 SQL Server 上开启 `XACT_ABORT ON` 时直接中止事务。`saveIfAbsent` 出于同样原因在这两个数据库上避免冲突：PostgreSQL 的 `INSERT ... ON CONFLICT DO NOTHING` 和 SQL Server 的 insert-only `MERGE` 通过更新计数报告已存在的 id。

**乐观并发**：`AI_SESSION` 的 `event_version` 列在每次追加新事件和每次成功的 `appendEvents` 时推进。`appendEvents` 在插入前用 `UPDATE … WHERE event_version = ?` 认领版本，因此两个并发压缩不可能都落下边界。`appendEvent` 也会先在同一行锁下递增版本，因此压缩绝不会漏掉正在追加的事件：事件的 `seq` 只在压缩提交后才分配，它以“边界之后追加”的身份进入视图。

> 🖼️ 原文配图：一次压缩与并发追加（`session/session-jdbc-append-sequence.svg`）。

**活动视图**：带视图标志的读取选取会话最新的 `COMPACTION` 行，用一次查询取回它指明的行加上边界之后的所有行（按 `seq` 排序），交给 `EventFilter.apply` 按视图顺序排列并过滤、开窗。

**窗口**：`lastN` 窗口是 `ORDER BY seq DESC LIMIT ?`，SQL Server 上是 `OFFSET 0 ROWS FETCH NEXT ? ROWS ONLY`。当窗口落在轮次中间时，一次有界的附加查询取回最近的前置用户消息与窗口之间的行（由 `(session_id, seq)` 索引服务），因此窗口保持轮次完整。每次读视图前读取的会话最新边界由 `(session_id, event_type, seq)` 索引服务。

**键区分大小写**：MySQL 和 MariaDB 上 id 与索引列使用 `utf8mb4_bin` 排序规则，SQL Server 上使用 `Latin1_General_100_BIN2`，因此 `findByMetadata` 和 id 查找区分大小写，与其他数据库一致。这三个数据库比较键时忽略尾部空格，因此会话 id 或事件 id 不能只靠尾部空格相区分：`abc` 与 `abc` 加一个空格在那里是同一 id，在 PostgreSQL 和 H2 上则是不同 id。`findByMetadata` 不受影响，因为它会对查询返回的会话再比较整个值。

**索引属性**：每次保存时，存储库把键被配置为索引的元数据条目（总是包括 `SessionAttributes.PRINCIPAL_NAME`）拷贝到 `AI_SESSION_INDEX`，每个属性一行，取值的前 512 个字符；随后对查询返回的会话比较整个值，因此该行是前缀索引而非匹配结果。`findByMetadata(name, value)` 是对该表的一次查询加对其结果的精确匹配。

**`synthetic` 列**单独存储，而不只放在 metadata JSON 中，因此 `excludeSynthetic` 是 SQL 谓词而非进程内扫描。

**搜索**：`searchEvents` 是对会话消息行的一次查询：每个关键词一个 `LOWER(COALESCE(message_content, '')) LIKE LOWER(?) ESCAPE '!'` 谓词，用 `OR` 或 `AND` 连接，按 `seq` 排序。数据库对两侧做小写折叠，因此同一套规则折叠关键词和文本。关键词被两个 `%` 包裹绑定，`!`、`%`、`_` 被转义（SQL Server 上 `[` 也转义），因此它按字面文本匹配。分页从第一个匹配开始读：查询被限制到该页及其之前的页，存储库保留该页。没有文本索引：搜索扫描单个会话的行，由 `(session_id, seq)` 索引界定。方言可以用 `getKeywordPredicate()` 和 `toKeywordParameter(keyword)` 修改谓词和绑定值。

## 自动配置 (Auto-configuration)

Starter（`spring-ai-starter-model-session-jdbc`）随 Spring Boot 的 JDBC starter 带来两个自动配置。`JdbcSessionRepositoryAutoConfiguration` 在存在单个 `DataSource` Bean 时创建 `JdbcSessionRepository`；`SessionServiceAutoConfiguration` 在单个 `SessionRepository` Bean（不论其实现）之上创建 `DefaultSessionService`。两者都使用 `@ConditionalOnMissingBean`：声明自己的同类型 Bean 后自动配置退让。当应用的单一 `PlatformTransactionManager` 与该 `DataSource` 同源（JDBC 或 JPA，或 JTA）时，存储库在其中执行写入；使用其他管理器（例如消息中间件或文档存储的）时，它使用自己的 `DataSourceTransactionManager`。`SessionServiceDecorator` Bean 可以包装自动配置的服务，用于授权这类横切关注点，而无需后处理每个 `SessionService` Bean。

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `spring.ai.session.time-to-live` | `60d` | 服务创建的、自身未指定存活时间的会话的存活时间；任意 `Duration`，如 `2h`、`30d`。 |
| `spring.ai.session.allow-system-messages` | `false` | 是否允许在会话中存储 `SystemMessage`；参见 [[121 Session System Messages\|系统消息 (System Messages)]]。 |
| `spring.ai.session.repository.jdbc.initialize-schema` | `embedded` | schema 脚本何时运行：`embedded`（H2 等嵌入式数据库）、`always` 或 `never`。 |
| `spring.ai.session.repository.jdbc.schema` | `classpath:org/springframework/ai/session/jdbc/schema-@@platform@@.sql` | schema 脚本；`@@platform@@` 解析为检测到的数据库。 |
| `spring.ai.session.repository.jdbc.platform` | 自动检测 | 覆盖用于解析 `@@platform@@` 的平台检测。 |
| `spring.ai.session.repository.jdbc.continue-on-error` | `true` | schema 脚本失败时是否继续启动。 |
| `spring.ai.session.repository.jdbc.indexed-attributes` | 空 | 除 principal name 外建立索引的元数据键，使 `findByMetadata` 能对它们作出回答。 |

## 实现自己的存储库 (Implementing a repository)

存储实现 `SessionRepository` 遵循一条规则：后端负责选择（selection），核心负责解释（interpretation）。过滤和开窗是后端的工作，因为它们的成本随日志增长；压缩的含义由核心决定，并以纯写入交给后端。

- **读取把过滤下推**：`findEvents(sessionId, filter)` 在查询中评估类型、合成标志和窗口。`EventFilter.apply(events)` 是针对以列表保存的日志的参考实现；存储表达不了的部分用它。视图读取取回最新边界指明的行加上边界之后的行，交给 `EventFilter.apply` 投影、过滤和开窗。`lastN` 窗口保持轮次完整，如[[118 Session Event Filtering#窗口保持轮次完整-windows-keep-turns-whole|过滤器页面]]所述。
- **搜索也可以下推**：`searchEvents(sessionId, query)` 的默认实现读取日志并运行 `EventQuery.apply(events)`。当存储能在查询中匹配文本时覆盖它，并与参考实现保持一致：整个日志、仅消息事件、绝不含合成事件、最早的在前。
- **事件只有一种持久化形态**：`SessionEventCodec` 把事件编码为类型、消息类型、文本和 JSON payload，并可解码回来。
- **压缩是一次追加**：`appendEvents(sessionId, events, expectedVersion)` 以一次带版本校验的写入追加边界及其摘要事件，版本过期时返回 `false`。已有事件绝不移动、改变或消失；`CompactionBoundary.project(log)` 是参考投影。
- **`findByMetadata` 是唯一有作用域的查找**：每个存储都为 `SessionAttributes.PRINCIPAL_NAME` 建索引。

`spring-ai-test` 提供 `AbstractSessionRepositoryContractTests`，即内存、H2、PostgreSQL、MySQL、MariaDB 和 SQL Server 存储库都运行的测试套件。继承它并返回你的存储库：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-test</artifactId>
    <scope>test</scope>
</dependency>
```

```java
class MySessionRepositoryContractTests extends AbstractSessionRepositoryContractTests {

    @Override
    protected SessionRepository createRepository() {
        return new MySessionRepository(/* a fresh or emptied store */);
    }

}
```

它覆盖幂等追加、版本规则、并发创建下的 `saveIfAbsent`、过期清理、每种过滤条件和窗口，以及全部压缩规则：版本过期下的原子追加、被拒绝的 id、边界定义的视图（含链式边界）。

## 相关笔记

- [[116 Session Memory]]
- [[117 Session Concepts]]
- [[124 Session Extension Points]]
- [[108 Testcontainers]]
