---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/observability/index.html
status: 已完成
---

# 可观测性 (Observability)

> 原文：https://docs.spring.io/spring-ai/reference/observability/index.html（Spring AI 2.1.0 Reference）

Spring AI 建立在 Spring 生态的可观测性特性之上，用于提供对 AI 相关操作的洞察。它为核心组件提供指标（metrics）与追踪（tracing）能力：`ChatClient`（包括 `Advisor`）、`ChatModel`、`EmbeddingModel`、`ImageModel` 和 `VectorStore`。

要启用应用中的指标与追踪支持，请参阅 [Spring Boot Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html) 与 [Spring Boot Tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html) 文档。

> **注意**：低基数（low-cardinality）键会被加入指标与追踪，而高基数（high-cardinality）键只会被加入追踪。

## Chat Client

当调用 ChatClient 的 `call()` 或 `stream()` 操作时，会记录 `spring.ai.chat.client` observation。它们度量执行调用所耗费的时间，并传播相关的追踪信息。

**低基数键（Low Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.operation.name` | 始终为 `framework`。 |
| `gen_ai.system` | 始终为 `spring_ai`。 |
| `spring.ai.chat.client.stream` | 对话模型响应是否为流式——`true or false` |
| `spring.ai.kind` | Spring AI 中框架 API 的类型：`chat_client`。 |

**高基数键（High Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `spring.ai.chat.client.advisors` | 已配置的 chat client 顾问器列表。 |
| `spring.ai.chat.client.conversation.id` | 使用对话记忆时该对话的标识符。 |
| `spring.ai.chat.client.tool.names` | 传给 chat client 的工具名称。 |

### 提示词与补全数据 (Prompt and Completion Data)

`ChatClient` 的提示词与补全数据通常很大，并且可能包含敏感信息。基于这些原因，它们默认不会被导出。

Spring AI 支持记录提示词与补全数据，以帮助调试和排查问题。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.chat.client.observations.log-prompt` | 是否记录 chat client 提示词内容。 | `false` |
| `spring.ai.chat.client.observations.log-completion` | 是否记录 chat client 补全内容。 | `false` |

> **警告**：如果你启用了 chat client 提示词与补全数据的日志记录，就存在暴露敏感或私密信息的风险。请务必小心！

### Chat Client 顾问器 (Chat Client Advisors)

当一个顾问器被执行时会记录 `spring.ai.advisor` observation。它们度量在顾问器中耗费的时间（包括内部顾问器所耗费的时间），并传播相关的追踪信息。

**低基数键（Low Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.operation.name` | 始终为 `framework`。 |
| `gen_ai.system` | 始终为 `spring_ai`。 |
| `spring.ai.advisor.name` | 顾问器的名称。 |
| `spring.ai.kind` | Spring AI 中框架 API 的类型：`advisor`。 |

**高基数键（High Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `spring.ai.advisor.order` | 顾问器在顾问器链中的顺序。 |

## Chat Model

> **注意**：
> OpenAI 与 Anthropic 对话模型**确实**会发出 HTTP 层 observation（chat-model 层 + HTTP 层），只有一个 OpenAI 流式调用特有的限制。
> HTTP 层 observation 携带 HTTP 方法、URI、状态码，并在传输线路上向 下游服务（AI 网关、代理、OpenAI 兼容的推理服务器）传播 `traceparent`。
>
> 对于同步调用以及 Anthropic 的流式调用，`okhttp.requests` span 会被正确地嵌套在 `gen_ai.client.operation` span 之下。
> 对于 OpenAI 的流式调用，HTTP span 会被记录，但**不会**成为 chat-model span 的子 span——该 SDK 的异步流式路径在调用 Spring AI 的 HTTP 客户端之前会跳转到 `ForkJoinPool.commonPool()`，从而在该边界处丢掉了调用线程的 observation 上下文。
>
> 详情参见 [OpenAI 对话文档](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html#_observability) 与 [Anthropic 对话文档](https://docs.spring.io/spring-ai/reference/api/chat/anthropic-chat.html#_observability)。

调用 ChatModel 的 `call` 或 `stream` 方法时会记录 `gen_ai.client.operation` observation。它们度量方法完成所耗费的时间，并传播相关的追踪信息。

> **重要**：`gen_ai.client.token.usage` 指标度量的是一次模型调用所使用的输入与输出 token 数量。

**低基数键（Low Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.operation.name` | 正在执行的操作名称。 |
| `gen_ai.system` | 由客户端插桩（instrumentation）识别出的模型提供商。 |
| `gen_ai.request.model` | 请求所发往的模型名称。 |
| `gen_ai.response.model` | 生成响应的模型名称。 |

**高基数键（High Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.request.frequency_penalty` | 模型请求的 frequency penalty 设置。 |
| `gen_ai.request.max_tokens` | 模型为某次请求生成的最大 token 数量。 |
| `gen_ai.request.presence_penalty` | 模型请求的 presence penalty 设置。 |
| `gen_ai.request.stop_sequences` | 模型用于停止继续生成 token 的序列列表。 |
| `gen_ai.request.stream` | 请求是否以流式模式发出。仅当为 `true` 时存在。 |
| `gen_ai.request.temperature` | 模型请求的 temperature 设置。 |
| `gen_ai.request.top_k` | 模型请求的 top_k 采样设置。 |
| `gen_ai.request.top_p` | 模型请求的 top_p 采样设置。 |
| `gen_ai.response.finish_reasons` | 模型停止生成 token 的原因，与所收到的每个 generation 相对应。 |
| `gen_ai.response.id` | AI 响应的唯一标识符。 |
| `gen_ai.usage.cache_creation.input_tokens` | 写入提供商管理的缓存的输入 token 数量。 |
| `gen_ai.usage.cache_read.input_tokens` | 从提供商管理的缓存中提供的输入 token 数量。 |
| `gen_ai.usage.input_tokens` | 模型输入（提示词）中使用的 token 数量。 |
| `gen_ai.usage.output_tokens` | 模型输出（补全）中使用的 token 数量。 |
| `gen_ai.usage.total_tokens` | 模型交互中使用的 token 总数。 |
| `spring.ai.model.request.tool.names` | 请求中提供给模型的工具定义列表。 |

> **注意**：关于度量用户 token，上表列出的是 observation 追踪中出现的值。请使用 `ChatModel` 提供的指标名 `gen_ai.client.token.usage`。

### Chat 提示词与补全数据 (Chat Prompt and Completion Data)

chat 提示词与补全数据通常很大，并且可能包含敏感信息。基于这些原因，它们默认不会被导出。

Spring AI 支持记录 chat 提示词与补全数据，这在排查问题场景中很有用。当追踪可用时，日志会包含追踪信息，以便更好地关联。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.chat.observations.log-prompt` | 记录提示词内容。`true` 或 `false` | `false` |
| `spring.ai.chat.observations.log-completion` | 记录补全内容。`true` 或 `false` | `false` |
| `spring.ai.chat.observations.include-error-logging` | 在 observation 中包含错误日志。`true` 或 `false` | `false` |

> **警告**：如果你启用了 chat 提示词与补全数据的日志记录，就存在暴露敏感或私密信息的风险。请务必小心！

## 工具调用 (Tool Calling)

在对话模型交互的上下文中执行工具调用时，会记录 `spring.ai.tool` observation。它们度量工具调用完成所耗费的时间，并传播相关的追踪信息。

**低基数键（Low Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.operation.name` | 正在执行的操作名称。始终为 `execute_tool`。 |
| `gen_ai.system` | 负责该操作的提供商。始终为 `spring_ai`。 |
| `spring.ai.kind` | Spring AI 执行的操作类型。始终为 `tool_call`。 |
| `spring.ai.tool.definition.name` | 工具的名称。 |
| `spring.ai.tool.type` | 工具的类型。默认是 `function`。 |

**高基数键（High Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `spring.ai.tool.definition.description` | 工具的说明。 |
| `spring.ai.tool.definition.schema` | 用于调用该工具的参数 schema。 |
| `spring.ai.tool.call.id` | 由对话模型识别出的工具调用 ID。 |
| `spring.ai.tool.call.arguments` | 工具调用的输入参数。（仅在启用时） |
| `spring.ai.tool.call.result` | 工具调用执行的结果。（仅在启用时） |

### 工具调用参数与结果数据 (Tool Call Arguments and Result Data)

工具调用的输入参数与结果默认不会被导出，因为它们可能包含敏感信息。

Spring AI 支持把工具调用参数与结果数据作为 span 属性导出。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.tools.observations.include-content` | 在 observation 中包含工具调用内容。`true` 或 `false` | `false` |

> **警告**：如果你启用了在 observation 中包含工具调用参数与结果，就存在暴露敏感或私密信息的风险。请务必小心！

## EmbeddingModel

> **注意**：目前，可观测性特性仅支持以下 AI 模型提供商的 `EmbeddingModel` 实现：Mistral AI、Ollama 和 OpenAI。未来版本将支持更多 AI 模型提供商。

在嵌入模型方法调用上会记录 `gen_ai.client.operation` observation。它们度量方法完成所耗费的时间，并传播相关的追踪信息。

> **重要**：`gen_ai.client.token.usage` 指标度量的是一次模型调用所使用的输入与输出 token 数量。

**低基数键（Low Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.operation.name` | 正在执行的操作名称。 |
| `gen_ai.system` | 由客户端插桩识别出的模型提供商。 |
| `gen_ai.request.model` | 请求所发往的模型名称。 |
| `gen_ai.response.model` | 生成响应的模型名称。 |

**高基数键（High Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.request.embedding.dimensions` | 生成的输出向量嵌入所具有的维度数。 |
| `gen_ai.usage.input_tokens` | 模型输入中使用的 token 数量。 |
| `gen_ai.usage.total_tokens` | 模型交互中使用的 token 总数。 |

> **注意**：关于度量用户 token，上表列出的是 observation 追踪中出现的值。请使用 `EmbeddingModel` 提供的指标名 `gen_ai.client.token.usage`。

## 图像模型 (Image Model)

> **注意**：目前，可观测性特性仅支持以下 AI 模型提供商的 `ImageModel` 实现：OpenAI、Stability AI。未来版本将支持更多 AI 模型提供商。

在图像模型方法调用上会记录 `gen_ai.client.operation` observation。它们度量方法完成所耗费的时间，并传播相关的追踪信息。

**低基数键（Low Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.operation.name` | 正在执行的操作名称。 |
| `gen_ai.system` | 由客户端插桩识别出的模型提供商。 |
| `gen_ai.request.model` | 请求所发往的模型名称。 |

**高基数键（High Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.request.image.response_format` | 生成图像返回时所采用的格式。 |
| `gen_ai.request.image.size` | 要生成的图像尺寸（例如 `1024x1024`）。 |
| `gen_ai.request.image.style` | 要生成的图像风格。 |

### 图像提示词数据 (Image Prompt Data)

图像提示词数据通常很大，并且可能包含敏感信息。基于这些原因，它默认不会被导出。

Spring AI 支持记录图像提示词数据，这在排查问题场景中很有用。当追踪可用时，日志会包含追踪信息，以便更好地关联。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.image.observations.log-prompt` | 记录图像提示词内容。`true` 或 `false` | `false` |

> **警告**：如果你启用了图像提示词数据的日志记录，就存在暴露敏感或私密信息的风险。请务必小心！

## 文本转语音模型 (Text-to-Speech Model)

> **注意**：目前，可观测性特性仅支持以下 AI 模型提供商的 `TextToSpeechModel` 实现：OpenAI、ElevenLabs、Google GenAI。

在文本转语音模型方法调用上会记录 `gen_ai.client.operation` observation，`call` 与 `stream` 都包括在内（一次流式调用是一个 observation，从订阅开始到流结束）。它们度量方法完成所耗费的时间，并传播相关的追踪信息。

**低基数键（Low Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.operation.name` | 正在执行的操作名称：`text_to_speech`。 |
| `gen_ai.system` | 由客户端插桩识别出的模型提供商。 |
| `gen_ai.request.model` | 请求所发往的模型名称。 |

**高基数键（High Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.request.audio.voice` | 用于合成语音的嗓音。 |
| `gen_ai.request.audio.response_format` | 合成音频返回时所采用的格式。 |
| `gen_ai.request.audio.speed` | 合成语音的速度。 |
| `gen_ai.request.stream` | 请求是否以流式模式发出。仅当为 `true` 时存在。 |

### 文本转语音文本数据 (Text-to-Speech Text Data)

给到模型的文本可能包含敏感信息，因此默认不会被导出。返回的音频则从不被导出。

Spring AI 支持记录该文本，这在排查问题场景中很有用。当追踪可用时，日志会包含追踪信息，以便更好地关联。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.audio.speech.observations.log-text` | 记录给到文本转语音模型的文本。`true` 或 `false` | `false` |

> **警告**：如果你启用了文本转语音文本的日志记录，就存在暴露敏感或私密信息的风险。请务必小心！

## 转录模型 (Transcription Model)

> **注意**：目前，可观测性特性仅支持以下 AI 模型提供商的 `TranscriptionModel` 实现：OpenAI、Google GenAI。

在转录模型方法调用上会记录 `gen_ai.client.operation` observation，`call` 与 `stream` 都包括在内。它们度量方法完成所耗费的时间，并传播相关的追踪信息。

**低基数键（Low Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.operation.name` | 正在执行的操作名称：`transcription`。 |
| `gen_ai.system` | 由客户端插桩识别出的模型提供商。 |
| `gen_ai.request.model` | 请求所发往的模型名称。 |

**高基数键（High Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `gen_ai.request.stream` | 请求是否以流式模式发出。仅当为 `true` 时存在。 |

给到模型的音频从不会被描述（其名称会是调用者机器上的一个路径），也从不被 observation 处理器读取，因为它可能是模型只能消费一次的流。

### 转录文本数据 (Transcript Data)

转录模型返回的转录文本通常属于个人数据，因此默认不会被导出。

Spring AI 支持记录该转录文本，这在排查问题场景中很有用。当追踪可用时，日志会包含追踪信息，以便更好地关联。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.audio.transcription.observations.log-transcript` | 记录转录模型返回的转录文本。`true` 或 `false` | `false` |

> **警告**：如果你启用了转录文本的日志记录，就存在暴露敏感或私密信息的风险。请务必小心！

## 向量存储 (Vector Stores)

Spring AI 中所有向量存储实现都经过插桩，以通过 Micrometer 提供指标与分布式追踪数据。

在与向量存储交互时会记录 `db.vector.client.operation` observation。它们度量 `query`、`add`、`upsert` 和 `delete` 操作所耗费的时间，并传播相关的追踪信息。

**低基数键（Low Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `db.operation.name` | 正在执行的操作或命令名称。取值为 `add`、`upsert`、`delete` 或 `query` 之一。 |
| `db.system` | 由客户端插桩识别出的数据库管理系统（DBMS）产品。取值为 `pg_vector`、`azure`、`cassandra`、`chroma`、`elasticsearch`、`milvus`、`neo4j`、`opensearch`、`qdrant`、`redis`、`typesense`、`weaviate`、`pinecone`、`oracle`、`mongodb`、`gemfire`、`simple` 之一。 |
| `spring.ai.kind` | Spring AI 中框架 API 的类型：`vector_store`。 |

**高基数键（High Cardinality Keys）**

| 名称 | 说明 |
| --- | --- |
| `db.collection.name` | 数据库中集合（表、容器）的名称。 |
| `db.namespace` | 数据库名称，在服务器地址与端口范围内完全限定。 |
| `db.search.similarity_metric` | 相似度搜索中使用的度量方式。 |
| `db.vector.dimension_count` | 向量的维度。 |
| `db.vector.field_name` | 向量的 name 字段（例如某个字段名）。 |
| `db.vector.query.content` | 正在执行的搜索查询的内容。 |
| `db.vector.query.filter` | 搜索查询中使用的元数据过滤器。 |
| `db.vector.query.response.documents` | 相似度搜索查询返回的文档。可选。 |
| `db.vector.query.similarity_threshold` | 接受所有搜索分数的相似度阈值。阈值 0.0 表示接受任何相似度，或禁用相似度阈值过滤。阈值 1.0 表示要求精确匹配。 |
| `db.vector.query.top_k` | 查询返回的最相似向量 top-k 数量。 |

### 响应数据 (Response Data)

向量搜索响应数据通常很大，并且可能包含敏感信息。基于这些原因，它默认不会被导出。

Spring AI 支持记录向量搜索响应数据，这在排查问题场景中很有用。当追踪可用时，日志会包含追踪信息，以便更好地关联。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.vectorstore.observations.log-query-response` | 记录向量存储查询响应内容。`true` 或 `false` | `false` |

> **警告**：如果你启用了向量搜索响应数据的日志记录，就存在暴露敏感或私密信息的风险。请务必小心！

## 更多指标参考 (More Metrics Reference)

本节记录 Spring AI 各组件所发出的指标在 Prometheus 中的呈现形式。

### 指标命名约定 (Metric Naming Conventions)

Spring AI 使用 Micrometer。基础指标名使用点号（例如 `gen_ai.client.operation`），Prometheus 导出时会转换为下划线并加上标准后缀：

- **Timers** → `<base>_seconds_count`、`<base>_seconds_sum`、`<base>_seconds_max`，以及（在支持时）`<base>_active_count`
- **Counters** → `<base>_total`（单调递增）

> **注意**：
> 下面展示基础指标名如何展开为 Prometheus 时间序列。
>
> | 基础指标名 | 导出的时间序列 |
> | --- | --- |
> | `gen_ai.client.operation` | `gen_ai_client_operation_seconds_count`<br>`gen_ai_client_operation_seconds_sum`<br>`gen_ai_client_operation_seconds_max`<br>`gen_ai_client_operation_active_count` |
> | `db.vector.client.operation` | `db_vector_client_operation_seconds_count`<br>`db_vector_client_operation_seconds_sum`<br>`db_vector_client_operation_seconds_max`<br>`db_vector_client_operation_active_count` |

#### 参考 (References)

- OpenTelemetry —— [Semantic Conventions for Generative AI (overview)](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- Micrometer —— [Naming Meters](https://docs.micrometer.io/micrometer/reference/concepts/naming.html)

### Chat Client 指标 (Chat Client Metrics)

| 指标名称 | 类型 | 单位 | 说明 |
| --- | --- | --- | --- |
| `gen_ai_chat_client_operation_seconds_sum` | Timer | seconds | 在 ChatClient 操作（call/stream）中耗费的总时间 |
| `gen_ai_chat_client_operation_seconds_count` | Counter | count | 已完成的 ChatClient 操作数量 |
| `gen_ai_chat_client_operation_seconds_max` | Gauge | seconds | 观测到的 ChatClient 操作最大耗时 |
| `gen_ai_chat_client_operation_active_count` | Gauge | count | 当前正在执行中的 ChatClient 操作数量 |

**活动 vs 已完成**：`*_active_count` 展示在途调用；`_seconds_*` 系列只反映已完成的调用。

### Chat Model 指标（模型提供商执行）(Chat Model Metrics (Model provider execution))

| 指标名称 | 类型 | 单位 | 说明 |
| --- | --- | --- | --- |
| `gen_ai_client_operation_seconds_sum` | Timer | seconds | 执行对话模型操作的总时间 |
| `gen_ai_client_operation_seconds_count` | Counter | count | 已完成的对话模型操作数量 |
| `gen_ai_client_operation_seconds_max` | Gauge | seconds | 观测到的对话模型操作最大耗时 |
| `gen_ai_client_operation_active_count` | Gauge | count | 当前正在执行中的对话模型操作数量 |

#### Token 用量 (Token Usage)

| 指标名称 | 类型 | 单位 | 说明 |
| --- | --- | --- | --- |
| `gen_ai_client_token_usage_total` | Counter | tokens | 消耗的 token 总数，按 token 类型打标签 |

#### 标签 (Labels)

| 标签 | 含义 |
| --- | --- |
| `gen_ai_token_type=input` | 发送给模型的提示词 token |
| `gen_ai_token_type=output` | 模型返回的补全 token |
| `gen_ai_token_type=total` | 输入 + 输出 |

### 向量存储指标 (Vector Store Metrics)

| 指标名称 | 类型 | 单位 | 说明 |
| --- | --- | --- | --- |
| `db_vector_client_operation_seconds_sum` | Timer | seconds | 在向量存储操作（add/upsert/delete/query）中耗费的总时间 |
| `db_vector_client_operation_seconds_count` | Counter | count | 已完成的向量存储操作数量 |
| `db_vector_client_operation_seconds_max` | Gauge | seconds | 观测到的向量存储操作最大耗时 |
| `db_vector_client_operation_active_count` | Gauge | count | 当前正在执行中的向量存储操作数量 |

#### 标签 (Labels)

| 标签 | 含义 |
| --- | --- |
| `db_operation_name` | 操作类型（`add`、`upsert`、`delete`、`query`） |
| `db_system` | 向量数据库/提供商（`redis`、`chroma`、`pgvector` 等） |
| `spring_ai_kind` | `vector_store` |

### 理解活动与已完成 (Understanding Active vs Completed)

- **活动（Active，`*_active_count`）**——进行中操作的瞬时 gauge（并发度/负载）。
- **已完成（Completed，`*_seconds_sum|count|max`）**——已结束操作的统计量：
  - `_seconds_sum / _seconds_count` → 平均延迟
  - `_seconds_max` → 自上次抓取以来的最高水位（受 registry 行为影响）

## 决策模型 (Decision Model) — 2.1 新增

`gen_ai.client.operation` 观测记录在决策模型方法调用上，操作名为 `decision`。它们度量方法完成所耗费的时间并传播相关追踪信息。带多个问题的一个请求就是一次操作：其时长和 token 用量只记录一次。决策请求不携带生成参数，因此不记录任何生成参数。

低基数键 (Low Cardinality Keys)：

| 名称 | 说明 |
| --- | --- |
| `gen_ai.operation.name` | 正在执行的操作名称，恒为 `decision`。 |
| `gen_ai.system` | 客户端 instrumentation 识别的模型提供商。 |
| `gen_ai.request.model` | 请求发往的模型名称。 |
| `gen_ai.response.model` | 生成响应的模型名称。 |

高基数键 (High Cardinality Keys)：

| 名称 | 说明 |
| --- | --- |
| `gen_ai.response.id` | AI 响应的唯一标识（提供商报告时）。 |
| `gen_ai.usage.input_tokens` | 模型输入使用的 token 数。 |
| `gen_ai.usage.output_tokens` | 模型输出使用的 token 数。 |
| `gen_ai.usage.total_tokens` | 模型交互使用的总 token 数。 |

> 重要：`gen_ai.client.token.usage` 指标度量单次模型调用使用的输入与输出 token 数（官方在聊天、语音合成、转录各节均新增了此说明）。

## 相关笔记

- [[065 Tool Calling]]
- [[004 Chat Client API]]
- [[084 Vector Databases]]
- [[015 Chat Models]]
- [[082 ETL Pipeline]]
