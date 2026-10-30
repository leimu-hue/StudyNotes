---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/moderation/mistral-ai-moderation.html
status: 已完成
---

# Mistral AI 内容审核 (Mistral AI Moderation)

> 原文：https://docs.spring.io/spring-ai/reference/api/moderation/mistral-ai-moderation.html（Spring AI 2.0.2 Reference）

## 简介 (Introduction)

Spring AI 支持 Mistral AI 推出的新内容审核服务，它由 Mistral Moderation 模型驱动。
它能够按照多个政策维度检测有害文本内容。
有关 Mistral AI 内容审核模型的更多信息，请参阅此[链接](https://docs.mistral.ai/capabilities/guardrailing/)。

## 前置条件 (Prerequisites)

1. 创建 Mistral AI 账号并获取 API key。你可以在 [Mistral AI 注册页面](https://auth.mistral.ai/ui/registration) 注册，并在 [API Keys 页面](https://console.mistral.ai/api-keys/) 生成 API key。
2. 将 `spring-ai-mistral-ai` 依赖添加到项目的构建文件中。更多信息请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的 artifact 名称发生了重大变化。
> 更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Mistral AI 内容审核模型（Mistral AI Moderation Model）提供了 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-mistral-ai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-mistral-ai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

## 内容审核属性 (Moderation Properties)

### 连接属性 (Connection Properties)

前缀 `spring.ai.mistralai` 用作让你连接到 Mistral AI 的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.mistralai.base-url` | 要连接的 URL | https://api.mistral.ai |
| `spring.ai.mistralai.api-key` | API Key | - |

### 配置属性 (Configuration Properties)

> **注意**：内容审核自动配置的启用和禁用现在通过前缀为 `spring.ai.model.moderation` 的顶层属性进行配置。
>
> 要启用，设置 `spring.ai.model.moderation=mistral`（默认即为启用状态）
>
> 要禁用，设置 `spring.ai.model.moderation=none`（或任何与 `mistral` 不匹配的值）
>
> 这一变更是为了支持多个模型的配置。

前缀 `spring.ai.mistralai.moderation` 是用于配置 Mistral AI 内容审核模型的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.model.moderation` | 启用内容审核模型 | mistral |
| `spring.ai.mistralai.moderation.base-url` | 要连接的 URL | https://api.mistral.ai |
| `spring.ai.mistralai.moderation.api-key` | API Key | - |
| `spring.ai.mistralai.moderation.model` | 用于内容审核的模型 ID。 | mistral-moderation-latest |

> **注意**：你可以覆盖通用的 `spring.ai.mistralai.base-url`、`spring.ai.mistralai.api-key` 属性。
> 若设置了 `spring.ai.mistralai.moderation.base-url`、`spring.ai.mistralai.moderation.api-key` 属性，它们将优先于通用属性。
> 当你想为不同模型和不同模型端点使用不同的 Mistral AI 账号时，这很有用。

> **提示**：所有以 `spring.ai.mistralai.moderation` 为前缀的属性都可以在运行时被覆盖。

## 运行时选项 (Runtime Options)

`MistralAiModerationOptions` 类提供了进行内容审核请求时可用的选项。
在启动时，会使用由 `spring.ai.mistralai.moderation` 指定的选项，但你可以在运行时覆盖它们。

例如：

```java
MistralAiModerationOptions moderationOptions = MistralAiModerationOptions.builder()
    .model("mistral-moderation-latest")
    .build();

ModerationPrompt moderationPrompt = new ModerationPrompt("Text to be moderated", this.moderationOptions);
ModerationResponse response = mistralAiModerationModel.call(this.moderationPrompt);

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
    System.out.println("Law: " + categories.isLaw());
    System.out.println("Financial: " + categories.isFinancial());
    System.out.println("PII: " + categories.isPii());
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
    System.out.println("Law: " + scores.getLaw());
    System.out.println("Financial: " + scores.getFinancial());
    System.out.println("PII: " + scores.getPii());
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

将 `spring-ai-mistral-ai` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-mistral-ai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-mistral-ai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

接下来，创建一个 `MistralAiModerationModel`：

```java
MistralAiModerationApi mistralAiModerationApi = new MistralAiModerationApi(System.getenv("MISTRAL_AI_API_KEY"));

MistralAiModerationModel mistralAiModerationModel = new MistralAiModerationModel(this.mistralAiModerationApi);

MistralAiModerationOptions moderationOptions = MistralAiModerationOptions.builder()
    .model("mistral-moderation-latest")
    .build();

ModerationPrompt moderationPrompt = new ModerationPrompt("Text to be moderated", this.moderationOptions);
ModerationResponse response = this.mistralAiModerationModel.call(this.moderationPrompt);
```

## 示例代码 (Example Code)

`MistralAiModerationModelIT` 测试提供了一些如何使用该库的通用示例。你可以参考该测试了解更详细的使用示例。

## 相关笔记

- [[Java/Spring AI/Reference/Models/moderation/061 Moderation Models|内容审核模型]]
- [[Java/Spring AI/Reference/Models/moderation/062 OpenAI Moderation|OpenAI 内容审核]]
- [[Java/Spring AI/Reference/Models/chat/024 Mistral AI|Mistral AI 对话模型]]
