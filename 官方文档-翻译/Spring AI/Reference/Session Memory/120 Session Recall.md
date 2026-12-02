---
created: 2026-12-02
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/session/recall.html
status: 已完成
---

# 回忆 (Recall)

> 原文：https://docs.spring.io/spring-ai/reference/api/session/recall.html（Spring AI 2.1.0 Reference）

压缩把较旧的消息移出活动视图以保持提示词精简。它们仍在日志中。回忆（recall）就是把它们重新找出来的方式：对会话消息做关键词搜索，供你的代码使用，也通过工具交给模型使用。

## 搜索会话 (Searching a session)

`SessionService.searchEvents(id, query)` 返回 `EventQuery` 找到的消息事件，最早的在前，分页返回。

```java
// The first page of the messages that contain "invoice", ignoring case
List<SessionEvent> found = sessionService.searchEvents(id, EventQuery.keyword("invoice"));

// Messages that contain both words, from the last week, second page of 20
EventQuery query = EventQuery.builder()
    .keywords("invoice", "refund")
    .matchMode(EventQuery.MatchMode.ALL)
    .since(Instant.now().minus(7, ChronoUnit.DAYS))
    .page(1)
    .pageSize(20)
    .build();
```

| 选项 | 含义 |
| --- | --- |
| `keywords` | 一个或多个关键词，最多 20 个，每个最多 200 字符。消息文本包含该关键词（忽略大小写）即匹配。它按字面文本处理：`%`、`_`、`[` 不是通配符。 |
| `matchMode` | `ANY`（默认）匹配包含任一关键词的消息；`ALL` 匹配包含全部关键词的消息。 |
| `messageTypes` | 要搜索的消息类型；默认所有类型。 |
| `since` | 只包含该时刻（精确到微秒）及之后的事件。 |
| `page`、`pageSize` | 从 0 开始的匹配页码及其大小，默认 10、最多 100。搜索在前 1000 个匹配内分页；超出的页被拒绝。 |

这些边界让一次搜索的成本有界：存储从第一个匹配读到所请求的页。

搜索覆盖的范围与服务提示词的 [[118 Session Event Filtering|`EventFilter`]] 读取不同：

- **整个日志**：搜索能找到压缩覆盖的事件。它不看活动视图。
- **仅消息，按其文本**：其他类型的事件不被搜索。工具结果的数据在消息文本之外，因此找不到。
- **绝不含合成事件**：摘要重复了日志仍然持有的内容。
- **单个会话**：搜索绝不读取其他会话。要搜索某个用户的会话，先用 `findByMetadata(SessionAttributes.PRINCIPAL_NAME, name)` 列出，再逐个搜索。
- **ASCII 之外的字符取决于存储**：ASCII 文本在各处匹配方式一致。其他文本由数据库的排序规则（collation）决定：例如 MySQL 和 MariaDB 默认忽略重音，因此 `cafe` 在那里能找到 `café`，在 PostgreSQL 上则不能。数据库对关键词和文本都做大小写折叠，因此消息总能匹配它自己的词。

`JdbcSessionRepository` 在 SQL 中执行搜索。未实现搜索的存储库会读取会话日志并在内存中匹配，这正是 `EventQuery.apply(events)` 做的事。

## `conversation_search` 工具

`SessionRecallTools` 把同样的搜索作为工具交给模型。当模型需要已经不在其上下文中的内容时会调用它。

```java
ChatClient client = ChatClient.builder(chatModel)
    .defaultAdvisors(SessionAdvisors.builder(sessionService).build())
    .defaultTools(SessionRecallTools.builder(sessionService).build())
    .build();

String reply = client.prompt()
    .user(text)
    .advisors(SessionAdvisors.session(sessionId))
    .toolContext(Map.of(SessionRecallTools.SESSION_ID_CONTEXT_KEY, sessionId))   // <1>
    .call()
    .content();
```

1. 工具从工具上下文（tool context）读取要搜索的会话。不是 `String` 的值（例如 `UUID`）按其文本处理。advisor 参数到不了工具，因此会话 id 要传两次：给 advisor 和给工具上下文。两者使用同一个键。下文“把会话 id 给工具”展示了如何只传一次。

工具从模型接收这些参数：

| 参数 | 含义 |
| --- | --- |
| `query` | 一个或多个关键词，用逗号分隔。关键词是字面文本：`invoice, refund` 查找两个词，`invoice refund` 查找这个确切短语。 |
| `match` | `any`（默认）或 `all`。其他值返回错误文本。 |
| `page` | 匹配结果的页码，从 0 开始。 |

它以 JSON 返回一页匹配结果，最早的在前：

```json
{
  "results": [
    { "timestamp": "2026-11-11T09:30:00Z", "type": "user", "text": "Where is my invoice?" }
  ],
  "nextPage": 1
}
```

页满时会出现 `nextPage`，表示可能还有更多匹配，且搜索仍能读取该页。没有匹配时工具回答 "No results found."，后续页没有结果时回答 "No more results."。超出上述边界的查询会得到模型可据以行动的错误文本。

两个 builder 选项限制单次调用放入提示词的内容：

- `pageSize(n)`：一页的匹配数，默认 10。
- `maxTextLength(n)`：结果文本的最长长度，默认 1000 字符。更长的消息被截取为其首个关键词附近的一段摘录，截断处标 `...`。没有这个限制，搜索可能把压缩移出的内容又放回提示词。

搜索覆盖整个日志（含当前轮次），因此提出问题的消息本身也可能出现在它自己的匹配结果中。

模型绝不指定会话。工具只搜索工具上下文中的会话，别的什么都不搜，而且只读。

## 把会话 id 给工具 (Giving the tool the session id)

工具需要会话 id 位于调用的工具上下文中。有两种方式放进去。

### 每次调用都传 (Pass it on every call)

这是默认方式，如上所示：在 `advisors(SessionAdvisors.session(sessionId))` 旁边加 `toolContext(Map.of(SessionRecallTools.SESSION_ID_CONTEXT_KEY, sessionId))`。你的代码没放进去的东西不会到达工具上下文。

遗漏它的调用会以两种方式之一出错，且只在模型决定搜索时才会发生：

- 工具上下文中没有会话 id 时，工具不搜索任何内容，并告诉模型搜索不可用。
- 完全没有工具上下文时，调用以 `IllegalArgumentException` 失败：这种情况下 Spring AI 不会调用接收 `ToolContext` 的工具。

### 让轮次 advisor 添加 (Let the turn advisor add it)

设置 `sessionIdInToolContext(true)` 后，`SessionTurnAdvisor` 会把会话 id 放入它所参与的每次调用的工具上下文。这样会话 id 只传一次：

```java
ChatClient client = ChatClient.builder(chatModel)
    .defaultAdvisors(SessionAdvisors.builder(sessionService)
        .sessionIdInToolContext(true)
        .build())
    .defaultTools(SessionRecallTools.builder(sessionService).build())
    .build();

String reply = client.prompt()
    .user(text)
    .advisors(SessionAdvisors.session(sessionId))
    .call()
    .content();
```

你的代码在工具上下文中设置的会话 id 保持有效，工具上下文的其他条目也保留。该选项在轮次 advisor 上，因此需要 `SessionAdvisors` 或你自己的 `SessionTurnAdvisor`；仅有记忆 advisor 不会添加该 id。

它默认关闭，因为工具上下文并非会话工具私有。它会到达本次调用的每个工具。开启该选项有以下后果：

- **每个接收 `ToolContext` 的工具都能看到会话 id**，不只是 `conversation_search`。
- **MCP 服务端会收到它**：Spring AI 把工具上下文的条目作为工具调用的元数据（metadata）发送给 MCP 服务端。开启该选项后，模型调用的每个 MCP 工具都会把会话 id 带给其服务端。要阻止这一点，声明一个把该键排除的 `ToolContextToMcpMetaConverter` Bean：

  ```java
  @Bean
  ToolContextToMcpMetaConverter toolContextToMcpMetaConverter() {
      ToolContextToMcpMetaConverter defaults = ToolContextToMcpMetaConverter.defaultConverter();
      return toolContext -> {
          Map<String, Object> meta = new HashMap<>(defaults.convert(toolContext));
          meta.remove(SessionRecallTools.SESSION_ID_CONTEXT_KEY);
          return meta;
      };
  }
  ```

- **接收 `ToolContext` 的工具不会再因缺少工具上下文而被拒绝**：不开该选项时，Spring AI 会让到达此类工具却无工具上下文的调用失败。开了之后，工具上下文永不为空，工具会带着一个只含会话 id、不含它可能期望的其他条目的上下文运行。

前两条后果同样适用于第一种方式——从你的代码把会话 id 放进工具上下文那一刻起。区别在于那里是你代码逐次调用的选择。

## 相关笔记

- [[116 Session Memory]]
- [[117 Session Concepts]]
- [[122 Session ChatClient Integration]]
- [[065 Tool Calling]]
