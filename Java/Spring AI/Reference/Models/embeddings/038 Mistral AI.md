---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/mistralai-embeddings.html
status: 已完成
---

# Mistral AI 嵌入 (Mistral AI Embeddings)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/mistralai-embeddings.html（Spring AI 2.0.2 Reference）

Spring AI 支持 Mistral AI 的文本嵌入模型。向量嵌入是文本的向量化表示，通过在高维向量空间中的位置来捕捉段落的语义含义。Mistral AI 嵌入 API 为文本提供前沿、先进的嵌入，可用于许多 NLP 任务。

## 可用模型 (Available Models)

Mistral AI 提供两个嵌入模型，各自针对不同用例优化：

| Model | Dimensions | Use Case | Description |
| --- | --- | --- | --- |
| `mistral-embed` | 1024 | 通用文本 | 通用嵌入模型，适用于语义搜索、聚类和文本相似度任务。是自然语言内容的理想选择。 |
| `codestral-embed` | 1536 | 代码 | 专用嵌入模型，针对代码相似度、代码搜索以及基于代码仓库的检索增强生成（RAG）优化。提供为理解代码语义而专门设计的更高维嵌入。 |

选择模型时：

* 对文档、文章或用户查询这类通用文本内容，使用 `mistral-embed`
* 处理代码、技术文档或构建具备代码感知能力的 RAG 系统时，使用 `codestral-embed`

## 前置条件 (Prerequisites)

你需要创建一个 MistralAI API 才能访问 MistralAI 嵌入模型。

在 [MistralAI 注册页面](https://auth.mistral.ai/ui/registration)创建账户，并在 [API Keys 页面](https://console.mistral.ai/api-keys/)生成 token。

Spring AI 项目定义了一个名为 `spring.ai.mistralai.api-key` 的配置属性，你应把它设置为你从 console.mistral.ai 获取的 `API Key` 值。

你可以在 `application.properties` 文件中设置该配置属性：

```properties
spring.ai.mistralai.api-key=<your-mistralai-api-key>
```

为了在处理 API key 这类敏感信息时增强安全性，你可以使用 Spring 表达式语言（SpEL）引用环境变量：

```yaml
# In application.yml
spring:
  ai:
    mistralai:
      api-key: ${MISTRALAI_API_KEY}
```

```bash
# In your environment or .env file
export MISTRALAI_API_KEY=<your-mistralai-api-key>
```

你也可以在应用代码中以编程方式设置该配置：

```java
// Retrieve API key from a secure source or environment variable
String apiKey = System.getenv("MISTRALAI_API_KEY");
```

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 构件发布在 Maven Central 和 Spring Snapshot 仓库中。请参考[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把这些仓库添加到构建系统。

为便于依赖管理，Spring AI 提供了一个 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建系统。

## 自动配置 (Auto-configuration)

> **注意**：
>
> Spring AI 自动配置、启动器模块的构件名称已有重大变化。更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 MistralAI 嵌入模型提供 Spring Boot 自动配置。要启用它，请在项目的 Maven `pom.xml` 文件中添加以下依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-mistral-ai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-mistral-ai'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

### 嵌入属性 (Embedding Properties)

#### 重试属性 (Retry Properties)

前缀 `spring.ai.retry` 用作属性前缀，让你配置 Mistral AI 嵌入模型的重试机制。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.retry.max-attempts   | 最大重试次数。 |  10 |
| spring.ai.retry.backoff.initial-interval | 指数退避策略的初始休眠时长。 |  2 sec. |
| spring.ai.retry.backoff.multiplier | 退避间隔乘数。 |  5 |
| spring.ai.retry.backoff.max-interval | 最大退避时长。 |  3 min. |
| spring.ai.retry.on-client-errors | 若为 `false`，则抛出 `NonTransientAiException`，并对 `4xx` 客户端错误码不尝试重试 | false |
| spring.ai.retry.exclude-on-http-codes | 不应触发重试的 HTTP 状态码列表（例如抛出 `NonTransientAiException`）。 | empty |
| spring.ai.retry.on-http-codes | 应触发重试的 HTTP 状态码列表（例如抛出 `TransientAiException`）。 | empty |

#### 连接属性 (Connection Properties)

前缀 `spring.ai.mistralai` 用作属性前缀，让你连接到 MistralAI。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.mistralai.base-url   | 要连接的 URL |  https://api.mistral.ai |
| spring.ai.mistralai.api-key    | API Key           |  - |

#### 配置属性 (Configuration Properties)

> **注意**：
>
> 现在，嵌入自动配置的启用与禁用通过前缀为 `spring.ai.model.embedding` 的顶层属性进行配置。
>
> 启用：`spring.ai.model.embedding=mistral`（默认即启用）
>
> 禁用：`spring.ai.model.embedding=none`（或任何不匹配 `mistral` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

前缀 `spring.ai.mistralai.embedding` 是用于配置 MistralAI 的 `EmbeddingModel` 实现的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.mistralai.embedding.enabled（已移除，不再有效） | 启用 OpenAI 嵌入模型。  | true |
| spring.ai.model.embedding | 启用 OpenAI 嵌入模型。  | mistral |
| spring.ai.mistralai.embedding.base-url   | 可选，覆盖 `spring.ai.mistralai.base-url`，为嵌入提供专属 URL | - |
| spring.ai.mistralai.embedding.api-key    | 可选，覆盖 `spring.ai.mistralai.api-key`，为嵌入提供专属 api-key  | - |
| spring.ai.mistralai.embedding.metadata-mode      | 文档内容提取模式。      | EMBED |
| spring.ai.mistralai.embedding.model      | 要使用的模型      | mistral-embed |
| spring.ai.mistralai.embedding.encoding-format   | 返回嵌入的格式。可以是 `float` 或 `base64`。  | - |

> **注意**：你可以为 `ChatModel` 和 `EmbeddingModel` 实现覆盖通用的 `spring.ai.mistralai.base-url` 与 `spring.ai.mistralai.api-key`。如果设置了 `spring.ai.mistralai.embedding.base-url` 和 `spring.ai.mistralai.embedding.api-key` 属性，它们优先于通用属性。同样，如果设置了 `spring.ai.mistralai.chat.base-url` 和 `spring.ai.mistralai.chat.api-key` 属性，它们也优先于通用属性。当你希望为不同模型和不同模型端点使用不同的 MistralAI 账户时，这一点很有用。

> **提示**：所有以 `spring.ai.mistralai.embedding` 为前缀的属性，都可以在运行时通过在 `EmbeddingRequest` 调用中添加请求专属的[嵌入选项](#运行时选项-runtime-options)来覆盖。

## 运行时选项 (Runtime Options)

[MistralAiEmbeddingOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-mistral-ai/src/main/java/org/springframework/ai/mistralai/MistralAiEmbeddingOptions.java) 提供 MistralAI 配置，例如要使用的模型等。

默认选项也可以通过 `spring.ai.mistralai.embedding` 属性配置。

在启动时，使用 `MistralAiEmbeddingModel` 构造函数设置所有嵌入请求所使用的默认选项。在运行时，你可以使用 `MistralAiEmbeddingOptions` 实例作为 `EmbeddingRequest` 的一部分来覆盖默认选项。

例如，为某个特定请求覆盖默认模型名称：

```java
// Using mistral-embed for general text
EmbeddingResponse textEmbeddingResponse = embeddingModel.call(
    new EmbeddingRequest(List.of("Hello World", "World is big and salvation is near"),
        MistralAiEmbeddingOptions.builder()
            .withModel("mistral-embed")
        .build()));

// Using codestral-embed for code
EmbeddingResponse codeEmbeddingResponse = embeddingModel.call(
    new EmbeddingRequest(List.of("public class HelloWorld {}", "def hello_world():"),
        MistralAiEmbeddingOptions.builder()
            .withModel("codestral-embed")
        .build()));
```

## 示例控制器 (Sample Controller)

这会创建一个 `EmbeddingModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用该 `EmbeddingModel` 实现。

```properties
spring.ai.mistralai.api-key=YOUR_API_KEY
spring.ai.mistralai.embedding.model=mistral-embed
```

```java
@RestController
public class EmbeddingController {

    private final EmbeddingModel embeddingModel;

    @Autowired
    public EmbeddingController(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }

    @GetMapping("/ai/embedding")
    public Map embed(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        var embeddingResponse = this.embeddingModel.embedForResponse(List.of(message));
        return Map.of("embedding", embeddingResponse);
    }
}
```

## 手动配置 (Manual Configuration)

如果你不使用 Spring Boot，可以手动配置 OpenAI 嵌入模型。为此，请在项目的 Maven `pom.xml` 文件中添加 `spring-ai-mistral-ai` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-mistral-ai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-mistral-ai'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

> **注意**：`spring-ai-mistral-ai` 依赖同时也提供对 `MistralAiChatModel` 的访问。关于 `MistralAiChatModel` 的更多信息，请参阅 [[Java/Spring AI/Reference/Models/chat/024 Mistral AI|MistralAI Chat Client]] 一节。

接下来，创建一个 `MistralAiEmbeddingModel` 实例，并用它计算两段输入文本之间的相似度：

```java
var mistralAiApi = new MistralAiApi(System.getenv("MISTRAL_AI_API_KEY"));

var embeddingModel = new MistralAiEmbeddingModel(this.mistralAiApi,
        MistralAiEmbeddingOptions.builder()
                .withModel("mistral-embed")
                .withEncodingFormat("float")
                .build());

EmbeddingResponse embeddingResponse = this.embeddingModel
        .embedForResponse(List.of("Hello World", "World is big and salvation is near"));
```

`MistralAiEmbeddingOptions` 提供嵌入请求的配置信息。该选项类提供 `builder()`，便于轻松创建选项。

## 相关笔记

- [[Java/Spring AI/Reference/Models/chat/024 Mistral AI|Mistral AI 对话模型]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
- [[Java/Spring AI/Reference/Models/embeddings/042 OpenAI|OpenAI 嵌入]]
