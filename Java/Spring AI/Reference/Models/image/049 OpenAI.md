---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/image/openai-image.html
status: 已完成
---

# OpenAI 图像模型 (OpenAI Image)

> 原文：https://docs.spring.io/spring-ai/reference/api/image/openai-image.html（Spring AI 2.0.2 Reference）

Spring AI 支持 OpenAI 的图像生成模型 DALL-E。

> **注意**：从 `2.0.0-M5` 版本开始，Spring AI 在底层对所有 OpenAI 模型使用官方的 `openai-java` SDK。这一迁移预期是无缝的，对现有使用 OpenAI API 属性和构建器的用户没有破坏性变更。如果你发现任何问题，请在 [Spring AI GitHub Issues](https://github.com/spring-projects/spring-ai/issues) 上向我们报告。

## 前置条件 (Prerequisites)

你需要创建一个 OpenAI 的 API key，以便访问 ChatGPT 模型。

在 [OpenAI 注册页面](https://platform.openai.com/signup) 创建账号，并在 [API Keys 页面](https://platform.openai.com/account/api-keys) 生成 token。

Spring AI 项目定义了一个名为 `spring.ai.openai.api-key` 的配置属性，你应当将其设置为从 openai.com 获取的 `API Key` 值。

你可以在 `application.properties` 文件中设置该配置属性：

```properties
spring.ai.openai.api-key=<your-openai-api-key>
```

为了在处理 API key 等敏感信息时增强安全性，你可以使用 Spring 表达式语言（SpEL）引用自定义环境变量：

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

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的 artifact 名称发生了重大变化。
> 更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenAI 图像生成客户端（OpenAI Image Generation Client）提供了 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}
```

> **提示**：请参阅 [依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management) 一节，将 Spring AI BOM 添加到你的构建文件中。

### 图像生成属性 (Image Generation Properties)

#### 连接属性 (Connection Properties)

前缀 `spring.ai.openai` 用作让你连接到 OpenAI 的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.base-url` | 要连接的 URL | https://api.openai.com |
| `spring.ai.openai.api-key` | API Key | - |
| `spring.ai.openai.organization-id` | 可选，你可以指定用于 API 请求的组织。 | - |
| `spring.ai.openai.project-id` | 可选，你可以指定用于 API 请求的项目。 | - |
| `spring.ai.openai.timeout` | OpenAI 客户端的请求超时时间。 | 60 秒 |
| `spring.ai.openai.max-retries` | OpenAI 客户端的最大重试次数。 | 3 |
| `spring.ai.openai.proxy` | OpenAI 客户端的代理设置。 | - |
| `spring.ai.openai.custom-headers` | 添加到 OpenAI 客户端请求的自定义 HTTP 头。 | 空 |
| `spring.ai.openai.connection-pool-metrics-enabled` | 是否启用底层 OkHttp 客户端的连接池指标。 | false |

> **提示**：对于属于多个组织（或通过其旧的用户 API key 访问项目）的用户，可以选择指定用于 API 请求的组织和项目。
> 这些 API 请求产生的用量将计入所指定的组织和项目。

#### 重试属性 (Retry Properties)

前缀 `spring.ai.retry` 用作让你为 OpenAI Image 客户端配置重试机制的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.retry.max-attempts` | 最大重试次数。 | 10 |
| `spring.ai.retry.backoff.initial-interval` | 指数退避策略的初始休眠时长。 | 2 秒 |
| `spring.ai.retry.backoff.multiplier` | 退避间隔的乘数。 | 5 |
| `spring.ai.retry.backoff.max-interval` | 最大退避时长。 | 3 分钟 |
| `spring.ai.retry.on-client-errors` | 若为 false，则对 `4xx` 客户端错误码抛出 `NonTransientAiException`，不尝试重试 | false |
| `spring.ai.retry.exclude-on-http-codes` | 不应触发重试的 HTTP 状态码列表（例如用于抛出 `NonTransientAiException`）。 | 空 |
| `spring.ai.retry.on-http-codes` | 应触发重试的 HTTP 状态码列表（例如用于抛出 `TransientAiException`）。 | 空 |

#### 配置属性 (Configuration Properties)

> **注意**：图像自动配置的启用和禁用现在通过前缀为 `spring.ai.model.image` 的顶层属性进行配置。
>
> 要启用，设置 `spring.ai.model.image=openai`（默认即为启用状态）
>
> 要禁用，设置 `spring.ai.model.image=none`（或任何与 `openai` 不匹配的值）
>
> 这一变更是为了支持多个模型的配置。

前缀 `spring.ai.openai.image` 是让你为 OpenAI 配置 `ImageModel` 实现的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.image.enabled`（已移除，不再有效） | 启用 OpenAI 图像模型。 | true |
| `spring.ai.model.image` | 启用 OpenAI 图像模型。 | openai |
| `spring.ai.openai.image.base-url` | 可选，覆盖 `spring.ai.openai.base-url` 以提供图像专用的 URL | - |
| `spring.ai.openai.image.api-key` | 可选，覆盖 `spring.ai.openai.api-key` 以提供图像专用的 api-key | - |
| `spring.ai.openai.image.organization-id` | 可选，你可以指定用于 API 请求的组织。 | - |
| `spring.ai.openai.image.project-id` | 可选，你可以指定用于 API 请求的项目。 | - |
| `spring.ai.openai.image.n` | 要生成的图像数量。必须在 1 到 10 之间。对于 `dall-e-3`，仅支持 `n=1`。 | - |
| `spring.ai.openai.image.model` | 用于图像生成的模型。 | `ImageModel.GPT_IMAGE_1_MINI.toString()` |
| `spring.ai.openai.image.quality` | 将要生成的图像质量。`hd` 会生成细节更精细、整体一致性更高的图像。该参数仅对 `dall-e-3` 受支持。 | - |
| `spring.ai.openai.image.response_format` | 生成图像的返回格式。必须为 `URL` 或 `b64_json` 之一。 | - |
| `spring.ai.openai.image.size` | 生成图像的尺寸。对于 `dall-e-2` 必须为 `256x256`、`512x512` 或 `1024x1024` 之一。对于 `dall-e-3` 模型必须为 `1024x1024`、`1792x1024` 或 `1024x1792` 之一。 | - |
| `spring.ai.openai.image.size_width` | 生成图像的宽度。对于 `dall-e-2` 必须为 `256`、`512` 或 `1024` 之一。 | - |
| `spring.ai.openai.image.size_height` | 生成图像的高度。对于 `dall-e-2` 必须为 `256`、`512` 或 `1024` 之一。 | - |
| `spring.ai.openai.image.style` | 生成图像的风格。必须为 `vivid` 或 `natural` 之一。`vivid` 使模型倾向于生成超写实和戏剧化的图像。`natural` 使模型生成更自然、不那么超写实的图像。该参数仅对 `dall-e-3` 受支持。 | - |
| `spring.ai.openai.image.user` | 代表最终用户的唯一标识符，可帮助 OpenAI 监控和检测滥用行为。 | - |

> **注意**：你可以覆盖通用的 `spring.ai.openai.base-url`、`spring.ai.openai.api-key`、`spring.ai.openai.organization-id` 和 `spring.ai.openai.project-id` 属性。
> 若设置了 `spring.ai.openai.image.base-url`、`spring.ai.openai.image.api-key`、`spring.ai.openai.image.organization-id` 和 `spring.ai.openai.image.project-id` 属性，它们将优先于通用属性。
> 当你想为不同模型和不同模型端点使用不同的 OpenAI 账号时，这很有用。

> **提示**：所有以 `spring.ai.openai.image.options` 为前缀的属性都可以在运行时被覆盖。

## 运行时选项 (Runtime Options)

[OpenAiImageOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiImageOptions.java) 提供了模型配置，例如要使用的模型、质量、尺寸等。

在启动时，可以通过将 `OpenAiImageOptions` 传给 `OpenAiImageModel` 构造函数来配置默认选项。或者使用前面介绍的 `spring.ai.openai.image.*` 属性。

在运行时，你可以通过在 `ImagePrompt` 调用中添加新的、请求特定的选项来覆盖默认选项。
例如，要覆盖 OpenAI 特有的选项（如质量和要生成的图像数量），请使用以下代码示例：

```java
ImageResponse response = openaiImageModel.call(
        new ImagePrompt("A light cream colored mini golden doodle",
        OpenAiImageOptions.builder()
                .quality("hd")
                .n(4)
                .height(1024)
                .width(1024).build())

);
```

> **提示**：除了模型特定的 [OpenAiImageOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/openai/OpenAiImageOptions.java) 之外，你还可以使用可移植的 [ImageOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/image/ImageOptions.java) 实例，通过 [ImageOptionsBuilder#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/image/ImageOptionsBuilder.java) 创建。

## 自定义 HTTP 客户端 (Customizing the HTTP Client)

Spring AI 在底层使用官方的 `openai-java` SDK，并使用由 `SpringAiOpenAiHttpClient.Builder` 构建的自定义 OkHttp 客户端来配置其 HTTP 传输层。
你可以在底层 `OkHttpClient` 创建之前，通过暴露一个或多个 `OpenAiHttpClientBuilderCustomizer` bean 来拦截该构建器。
每个 customizer 接收的是所有 OpenAI 模型（chat、embedding、image、audio、moderation）共用的同一个构建器，因此定制会统一生效。

```java
@FunctionalInterface
public interface OpenAiHttpClientBuilderCustomizer {
    void customize(SpringAiOpenAiHttpClient.Builder builder);
}
```

典型的使用场景包括：

- 注册 OkHttp `Interceptor` 实例（认证、传播请求头、自定义日志）；
- 替换调度器 `ExecutorService`（例如将异步 I/O 路由到虚拟线程）；
- 配置代理、SSL、主机名校验，或构建器所暴露的连接池大小。

当存在多个 customizer 时，它们会按照 `@Order` / `Ordered` 顺序、在 Spring AI 自身默认配置之后应用，因此用户代码具有更高优先级。

在通过 `OpenAi*Model.Builder` 手动装配模型时，也可以使用同一个钩子：

```java
var chatModel = OpenAiChatModel.builder()
    .options(OpenAiChatOptions.builder().model("gpt-4o").build())
    .httpClientBuilderCustomizer(myCustomizer)
    .build();
```

## 相关笔记

- [[Java/Spring AI/Reference/Models/image/047 Image Models|图像模型]]
- [[Java/Spring AI/Reference/Models/image/048 Azure OpenAI|Azure OpenAI 图像模型]]
- [[Java/Spring AI/Reference/Models/image/050 Stability|Stability 图像模型]]
- [[Java/Spring AI/Reference/Models/image/051 Google GenAI|Google GenAI 图像模型]]
