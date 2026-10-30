---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/moderation/openai-moderation.html
status: 已完成
---

# OpenAI 内容审核 (OpenAI Moderation)

> 原文：https://docs.spring.io/spring-ai/reference/api/moderation/openai-moderation.html（Spring AI 2.0.2 Reference）

## 简介 (Introduction)

Spring AI 支持 OpenAI 的内容审核模型（Moderation model），它允许你检测文本中潜在的有害或敏感内容。
有关 OpenAI 内容审核模型的更多信息，请参阅此[指南](https://platform.openai.com/docs/guides/moderation)。

> **注意**：从 `2.0.0-M5` 版本开始，Spring AI 在底层对所有 OpenAI 模型使用官方的 `openai-java` SDK。这一迁移预期是无缝的，对现有使用 OpenAI API 属性和构建器的用户没有破坏性变更。如果你发现任何问题，请在 [Spring AI GitHub Issues](https://github.com/spring-projects/spring-ai/issues) 上向我们报告。

## 前置条件 (Prerequisites)

1. 创建 OpenAI 账号并获取 API key。你可以在 [OpenAI 注册页面](https://platform.openai.com/signup) 注册，并在 [API Keys 页面](https://platform.openai.com/account/api-keys) 生成 API key。
2. 将 `spring-ai-openai` 依赖添加到项目的构建文件中。更多信息请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的 artifact 名称发生了重大变化。
> 更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenAI 内容审核模型（OpenAI Moderation Model）提供了 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

## 内容审核属性 (Moderation Properties)

### 连接属性 (Connection Properties)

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

### 配置属性 (Configuration Properties)

> **注意**：向量嵌入自动配置的启用和禁用现在通过前缀为 `spring.ai.model.moderation` 的顶层属性进行配置。
>
> 要启用，设置 `spring.ai.model.moderation=openai`（默认即为启用状态）
>
> 要禁用，设置 `spring.ai.model.moderation=none`（或任何与 `openai` 不匹配的值）
>
> 这一变更是为了支持多个模型的配置。

前缀 `spring.ai.openai.moderation` 是用于配置 OpenAI 内容审核模型的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.model.moderation` | 启用内容审核模型 | openai |
| `spring.ai.openai.moderation.base-url` | 要连接的 URL | https://api.openai.com |
| `spring.ai.openai.moderation.api-key` | API Key | - |
| `spring.ai.openai.moderation.organization-id` | 可选，你可以指定用于 API 请求的组织。 | - |
| `spring.ai.openai.moderation.project-id` | 可选，你可以指定用于 API 请求的项目。 | - |
| `spring.ai.openai.moderation.model` | 用于内容审核的模型 ID。 | omni-moderation-latest |

> **注意**：你可以覆盖通用的 `spring.ai.openai.base-url`、`spring.ai.openai.api-key`、`spring.ai.openai.organization-id` 和 `spring.ai.openai.project-id` 属性。
> 若设置了 `spring.ai.openai.moderation.base-url`、`spring.ai.openai.moderation.api-key`、`spring.ai.openai.moderation.organization-id` 和 `spring.ai.openai.moderation.project-id` 属性，它们将优先于通用属性。
> 当你想为不同模型和不同模型端点使用不同的 OpenAI 账号时，这很有用。

> **提示**：所有以 `spring.ai.openai.moderation` 为前缀的属性都可以在运行时被覆盖。

## 运行时选项 (Runtime Options)

`OpenAiModerationOptions` 类提供了进行内容审核请求时可用的选项。
在启动时，会使用由 `spring.ai.openai.moderation` 指定的选项，但你可以在运行时覆盖它们。

例如：

```java
OpenAiModerationOptions moderationOptions = OpenAiModerationOptions.builder()
    .model("omni-moderation-latest")
    .build();

ModerationPrompt moderationPrompt = new ModerationPrompt("Text to be moderated", this.moderationOptions);
ModerationResponse response = openAiModerationModel.call(this.moderationPrompt);

// Access the moderation results
Moderation moderation = moderationResponse.getResult().getOutput();

// Print general information
System.out.println("Moderation ID: " + moderation.getId());
System.out.println("Model used: " + moderation.getModel());

// Access the moderation results (there's usually only one, but it's a list)
for (ModerationResult result : moderation.getResults()) {
    System.out.println("\nModeration Result:");
    System.out.println("Flagged: " + result.isFlagged());

    // Access categories
    Categories categories = this.result.getCategories();
    System.out.println("\nCategories:");
    System.out.println("Sexual: " + categories.isSexual());
    System.out.println("Hate: " + categories.isHate());
    System.out.println("Harassment: " + categories.isHarassment());
    System.out.println("Self-Harm: " + categories.isSelfHarm());
    System.out.println("Sexual/Minors: " + categories.isSexualMinors());
    System.out.println("Hate/Threatening: " + categories.isHateThreatening());
    System.out.println("Violence/Graphic: " + categories.isViolenceGraphic());
    System.out.println("Self-Harm/Intent: " + categories.isSelfHarmIntent());
    System.out.println("Self-Harm/Instructions: " + categories.isSelfHarmInstructions());
    System.out.println("Harassment/Threatening: " + categories.isHarassmentThreatening());
    System.out.println("Violence: " + categories.isViolence());

    // Access category scores
    CategoryScores scores = this.result.getCategoryScores();
    System.out.println("\nCategory Scores:");
    System.out.println("Sexual: " + scores.getSexual());
    System.out.println("Hate: " + scores.getHate());
    System.out.println("Harassment: " + scores.getHarassment());
    System.out.println("Self-Harm: " + scores.getSelfHarm());
    System.out.println("Sexual/Minors: " + scores.getSexualMinors());
    System.out.println("Hate/Threatening: " + scores.getHateThreatening());
    System.out.println("Violence/Graphic: " + scores.getViolenceGraphic());
    System.out.println("Self-Harm/Intent: " + scores.getSelfHarmIntent());
    System.out.println("Self-Harm/Instructions: " + scores.getSelfHarmInstructions());
    System.out.println("Harassment/Threatening: " + scores.getHarassmentThreatening());
    System.out.println("Violence: " + scores.getViolence());
}

```

## 手动配置 (Manual Configuration)

将 `spring-ai-openai` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

接下来，创建一个 `OpenAiModerationModel`：

```java
OpenAiModerationApi openAiModerationApi = new OpenAiModerationApi(System.getenv("OPENAI_API_KEY"));

OpenAiModerationModel openAiModerationModel = new OpenAiModerationModel(this.openAiModerationApi);

OpenAiModerationOptions moderationOptions = OpenAiModerationOptions.builder()
    .model("omni-moderation-latest")
    .build();

ModerationPrompt moderationPrompt = new ModerationPrompt("Text to be moderated", this.moderationOptions);
ModerationResponse response = this.openAiModerationModel.call(this.moderationPrompt);
```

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

## 示例代码 (Example Code)

`OpenAiModerationModelIT` 测试提供了一些如何使用该库的通用示例。你可以参考该测试了解更详细的使用示例。

## 相关笔记

- [[Java/Spring AI/Reference/Models/moderation/061 Moderation Models|内容审核模型]]
- [[Java/Spring AI/Reference/Models/moderation/063 Mistral AI Moderation|Mistral AI 内容审核]]
- [[Java/Spring AI/Reference/Models/chat/030 OpenAI|OpenAI 对话模型]]
