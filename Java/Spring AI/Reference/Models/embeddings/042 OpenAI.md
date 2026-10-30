---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/openai-embeddings.html
status: 已完成
---

# OpenAI 嵌入 (OpenAI Embeddings)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/openai-embeddings.html（Spring AI 2.0.2 Reference）

Spring AI 支持 OpenAI 的文本嵌入模型。OpenAI 的文本嵌入衡量文本字符串之间的相关性。嵌入是由浮点数组成的向量（列表）。两个向量之间的距离衡量它们的相关程度。距离小意味着相关度高，距离大意味着相关度低。

> **注意**：
>
> 从 `2.0.0-M5` 版本起，Spring AI 在底层对所有 OpenAI 模型使用官方 `openai-java` SDK。这一迁移预期是无缝的，对现有使用 OpenAI API 属性和 builder 的用户没有破坏性变更。如果你发现问题，请在 [Spring AI GitHub Issues](https://github.com/spring-projects/spring-ai/issues) 向我们报告。

## 前置条件 (Prerequisites)

你需要创建一个 OpenAI API 才能访问 OpenAI 嵌入模型。

在 [OpenAI 注册页面](https://platform.openai.com/signup)创建账户，并在 [API Keys 页面](https://platform.openai.com/account/api-keys)生成 token。

Spring AI 项目定义了一个名为 `spring.ai.openai.api-key` 的配置属性，你应把它设置为你从 openai.com 获取的 `API Key` 值。

你可以在 `application.properties` 文件中设置该配置属性：

```properties
spring.ai.openai.api-key=<your-openai-api-key>
```

为了在处理 API key 这类敏感信息时增强安全性，你可以使用 Spring 表达式语言（SpEL）引用环境变量：

```yaml
# In application.yml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
```

```bash
# In your environment or .env file
export OPENAI_API_KEY=<your-openai-api-key>
```

你也可以在应用代码中以编程方式设置该配置：

```java
// Retrieve API key from a secure source or environment variable
String apiKey = System.getenv("OPENAI_API_KEY");
```

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 构件发布在 Maven Central 和 Spring Snapshot 仓库中。请参考[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把这些仓库添加到构建系统。

为便于依赖管理，Spring AI 提供了一个 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建系统。

## 自动配置 (Auto-configuration)

> **注意**：
>
> Spring AI 自动配置、启动器模块的构件名称已有重大变化。更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenAI 嵌入模型提供 Spring Boot 自动配置。要启用它，请在项目的 Maven `pom.xml` 文件中添加以下依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

### 嵌入属性 (Embedding Properties)

#### 重试属性 (Retry Properties)

前缀 `spring.ai.retry` 用作属性前缀，让你配置 OpenAI 嵌入模型的重试机制。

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

前缀 `spring.ai.openai` 用作属性前缀，让你连接到 OpenAI。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.openai.base-url   | 要连接的 URL |  `https://api.openai.com` |
| spring.ai.openai.api-key    | API Key           |  - |
| spring.ai.openai.organization-id | 可选，你可以指定 API 请求使用哪个组织。 |  - |
| spring.ai.openai.project-id      | 可选，你可以指定 API 请求使用哪个项目。 |  - |
| spring.ai.openai.timeout | OpenAI 客户端的请求超时时间。 |  60 sec. |
| spring.ai.openai.max-retries | OpenAI 客户端的最大重试次数。 |  3 |
| spring.ai.openai.proxy | OpenAI 客户端的代理（proxy）设置。 |  - |
| spring.ai.openai.custom-headers | 要添加到 OpenAI 客户端请求的自定义 HTTP 头。 |  empty |
| spring.ai.openai.connection-pool-metrics-enabled | 是否为底层 OkHttp 客户端启用连接池指标。 |  false |

> **提示**：对于属于多个组织（或通过旧的用户 API key 访问其项目）的用户，可以选择指定 API 请求使用哪个组织和项目。这些 API 请求的用量会计入所指定的组织和项目。

#### 配置属性 (Configuration Properties)

> **注意**：
>
> 现在，嵌入自动配置的启用与禁用通过前缀为 `spring.ai.model.embedding` 的顶层属性进行配置。
>
> 启用：`spring.ai.model.embedding=openai`（默认即启用）
>
> 禁用：`spring.ai.model.embedding=none`（或任何不匹配 `openai` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

前缀 `spring.ai.openai.embedding` 是用于配置 OpenAI 的 `EmbeddingModel` 实现的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.model.embedding | 启用 OpenAI 嵌入模型。  | openai |
| spring.ai.openai.embedding.base-url   | 可选，覆盖 `spring.ai.openai.base-url`，为嵌入提供专属 URL | - |
| spring.ai.openai.embedding.api-key    | 可选，覆盖 `spring.ai.openai.api-key`，为嵌入提供专属 api-key  | - |
| spring.ai.openai.embedding.organization-id | 可选，你可以指定 API 请求使用哪个组织。 |  - |
| spring.ai.openai.embedding.project-id      | 可选，你可以指定 API 请求使用哪个项目。 |  - |
| spring.ai.openai.embedding.metadata-mode      | 文档内容提取模式。      | EMBED |
| spring.ai.openai.embedding.model      | 要使用的模型      | text-embedding-ada-002（其他选项：text-embedding-3-large、text-embedding-3-small） |
| spring.ai.openai.embedding.encoding-format   | 返回嵌入的格式。可以是 `float` 或 `base64`。  | - |
| spring.ai.openai.embedding.user   | 代表最终用户的唯一标识符，可帮助 OpenAI 监控和检测滥用行为。  | - |
| spring.ai.openai.embedding.dimensions   | 输出嵌入应具有的维度数。仅在 `text-embedding-3` 及更高版本模型中受支持。  | - |
| spring.ai.openai.embedding.extra-body   | 要发送给 OpenAI 兼容提供商的额外请求体属性。  | - |

> **注意**：你可以为 `ChatModel` 和 `EmbeddingModel` 实现覆盖通用的 `spring.ai.openai.base-url` 与 `spring.ai.openai.api-key`。如果设置了 `spring.ai.openai.embedding.base-url` 和 `spring.ai.openai.embedding.api-key` 属性，它们优先于通用属性。同样，如果设置了 `spring.ai.openai.chat.base-url` 和 `spring.ai.openai.chat.api-key` 属性，它们也优先于通用属性。当你希望为不同模型和不同模型端点使用不同的 OpenAI 账户时，这一点很有用。

> **提示**：所有以 `spring.ai.openai.embedding` 为前缀的属性，都可以在运行时通过在 `EmbeddingRequest` 调用中添加请求专属的[嵌入选项](#运行时选项-runtime-options)来覆盖。

## 运行时选项 (Runtime Options)

[OpenAiEmbeddingOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiEmbeddingOptions.java) 提供 OpenAI 配置，例如要使用的模型等。

默认选项也可以通过 `spring.ai.openai.embedding.options` 属性配置。

在启动时，使用 `OpenAiEmbeddingModel` 构造函数设置所有嵌入请求所使用的默认选项。在运行时，你可以使用 `OpenAiEmbeddingOptions` 实例作为 `EmbeddingRequest` 的一部分来覆盖默认选项。

例如，为某个特定请求覆盖默认模型名称：

```java
EmbeddingResponse embeddingResponse = embeddingModel.call(
    new EmbeddingRequest(List.of("Hello World", "World is big and salvation is near"),
        OpenAiEmbeddingOptions.builder()
            .model("Different-Embedding-Model-Deployment-Name")
        .build()));
```

## 示例控制器 (Sample Controller)

这会创建一个 `EmbeddingModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用该 `EmbeddingModel` 实现。

```properties
spring.ai.openai.api-key=YOUR_API_KEY
spring.ai.openai.embedding.model=text-embedding-ada-002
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
        EmbeddingResponse embeddingResponse = this.embeddingModel.embedForResponse(List.of(message));
        return Map.of("embedding", embeddingResponse);
    }
}
```

## 手动配置 (Manual Configuration)

如果你不使用 Spring Boot，可以手动配置 OpenAI 嵌入模型。为此，请在项目的 Maven `pom.xml` 文件中添加 `spring-ai-openai` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-openai'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

> **注意**：`spring-ai-openai` 依赖同时也提供对 `OpenAiChatModel` 的访问。关于 `OpenAiChatModel` 的更多信息，请参阅 [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI Chat Client]] 一节。

接下来，创建一个 `OpenAiEmbeddingModel` 实例，并用它计算两段输入文本之间的相似度：

```java
var embeddingModel = new OpenAiEmbeddingModel(
        MetadataMode.EMBED,
        OpenAiEmbeddingOptions.builder()
                .apiKey(System.getenv("OPENAI_API_KEY"))
                .model("text-embedding-ada-002")
                .user("user-6")
                .build());

EmbeddingResponse embeddingResponse = this.embeddingModel
        .embedForResponse(List.of("Hello World", "World is big and salvation is near"));
```

`OpenAiEmbeddingOptions` 提供嵌入请求的配置信息。api 与选项类提供 `builder()`，便于轻松创建选项。

## 自定义 HTTP 客户端 (Customizing the HTTP Client)

Spring AI 在底层使用官方 `openai-java` SDK，并用由 `SpringAiOpenAiHttpClient.Builder` 构建的自定义 OkHttp 客户端来配置其 HTTP 传输。你可以在底层 `OkHttpClient` 创建之前拦截该 builder——只需暴露一个或多个 `OpenAiHttpClientBuilderCustomizer` Bean。每个自定义器（customizer）都会收到所有 OpenAI 模型（chat、embedding、image、audio、moderation）共用的同一个 builder，因此定制会一致地生效。

```java
@FunctionalInterface
public interface OpenAiHttpClientBuilderCustomizer {
    void customize(SpringAiOpenAiHttpClient.Builder builder);
}
```

典型用例包括：

* 注册 OkHttp `Interceptor` 实例（认证、透传头、自定义日志）；
* 替换调度器 `ExecutorService`（例如把异步 I/O 路由到虚拟线程）；
* 配置代理、SSL、主机名校验，或 builder 暴露的连接池大小。

当存在多个自定义器时，它们会按 `@Order` / `Ordered` 顺序、在 Spring AI 自身默认配置之后应用，因此用户代码具有更高优先级。

通过 `OpenAi*Model.Builder` 手动装配模型时，也提供同样的钩子：

```java
var chatModel = OpenAiChatModel.builder()
    .options(OpenAiChatOptions.builder().model("gpt-4o").build())
    .httpClientBuilderCustomizer(myCustomizer)
    .build();
```

## 相关笔记

- [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI 对话模型]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
- [[Java/Spring AI/Reference/Models/embeddings/036 Azure OpenAI|Azure OpenAI 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/038 Mistral AI|Mistral AI 嵌入]]
