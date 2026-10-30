---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/image/stabilityai-image.html
status: 已完成
---

# Stability 图像模型 (Stability)

> 原文：https://docs.spring.io/spring-ai/reference/api/image/stabilityai-image.html（Spring AI 2.0.2 Reference）

Spring AI 支持 Stability AI 的[文本到图像生成模型](https://platform.stability.ai/docs/api-reference#tag/v1generation)。

## 前置条件 (Prerequisites)

你需要创建一个 Stability AI 的 API key，以便访问其 AI 模型。请按照他们的[入门文档](https://platform.stability.ai/docs/getting-started/authentication)获取 API key。

Spring AI 项目定义了一个名为 `spring.ai.stabilityai.api-key` 的配置属性，你应当将其设置为从 Stability AI 获取的 `API Key` 值。

你可以在 `application.properties` 文件中设置该配置属性：

```properties
spring.ai.stabilityai.api-key=<your-stabilityai-api-key>
```

为了在处理 API key 等敏感信息时增强安全性，你可以使用 Spring 表达式语言（SpEL）引用自定义环境变量：

```yaml
# In application.yml
spring:
  ai:
    stabilityai:
      api-key: ${STABILITYAI_API_KEY}
```

```bash
# In your environment or .env file
export STABILITYAI_API_KEY=<your-stabilityai-api-key>
```

你也可以在应用代码中以编程方式设置该配置：

```java
// Retrieve API key from a secure source or environment variable
String apiKey = System.getenv("STABILITYAI_API_KEY");
```

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的 artifact 名称发生了重大变化。
> 更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Stability AI 图像生成客户端（Stability AI Image Generation Client）提供了 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-stability-ai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-stability-ai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

### 图像生成属性 (Image Generation Properties)

前缀 `spring.ai.stabilityai` 用作让你连接到 Stability AI 的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.stabilityai.base-url` | 要连接的 URL | https://api.stability.ai/v1 |
| `spring.ai.stabilityai.api-key` | API Key | - |

> **注意**：图像自动配置的启用和禁用现在通过前缀为 `spring.ai.model.image` 的顶层属性进行配置。
>
> 要启用，设置 `spring.ai.model.image=stabilityai`（默认即为启用状态）
>
> 要禁用，设置 `spring.ai.model.image=none`（或任何与 `stabilityai` 不匹配的值）
>
> 这一变更是为了支持多个模型的配置。

前缀 `spring.ai.stabilityai.image` 是让你为 Stability AI 配置 `ImageModel` 实现的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.stabilityai.image.enabled`（已移除，不再有效） | 启用 Stability AI 图像模型。 | true |
| `spring.ai.model.image` | 启用 Stability AI 图像模型。 | stabilityai |
| `spring.ai.stabilityai.image.base-url` | 可选，覆盖 `spring.ai.openai.base-url` 以提供专用 URL | `https://api.stability.ai/v1` |
| `spring.ai.stabilityai.image.api-key` | 可选，覆盖 `spring.ai.openai.api-key` 以提供专用 api-key | - |
| `spring.ai.stabilityai.image.n` | 要生成的图像数量。必须在 1 到 10 之间。 | 1 |
| `spring.ai.stabilityai.image.model` | 在 Stability AI 中使用的引擎/模型。该模型以路径参数的形式传入 URL。 | `stable-diffusion-v1-6` |
| `spring.ai.stabilityai.image.width` | 要生成图像的宽度（像素），必须是 64 的整数倍增量。会应用引擎特定的尺寸校验。 | 512 |
| `spring.ai.stabilityai.image.height` | 要生成图像的高度（像素），必须是 64 的整数倍增量。会应用引擎特定的尺寸校验。 | 512 |
| `spring.ai.stabilityai.image.response-format` | 生成图像的返回格式。必须为 `application/json` 或 `image/png`。 | - |
| `spring.ai.stabilityai.image.cfg_scale` | 扩散过程遵循提示词文本的严格程度。范围：0 到 35。 | 7 |
| `spring.ai.stabilityai.image.clip_guidance_preset` | 传入一个风格预设，引导图像模型趋向某种特定风格。该风格预设列表可能会变更。 | `NONE` |
| `spring.ai.stabilityai.image.sampler` | 扩散过程使用哪个采样器。若省略该值，将自动选择合适的采样器。 | - |
| `spring.ai.stabilityai.image.seed` | 随机噪声种子（省略该选项或使用 0 表示随机种子）。有效范围：0 到 4294967295。 | 0 |
| `spring.ai.stabilityai.image.steps` | 要运行的扩散步数。有效范围：10 到 50。 | 30 |
| `spring.ai.stabilityai.image.style_preset` | 传入一个风格预设，引导图像模型趋向某种特定风格。该风格预设列表可能会变更。 | - |

## 运行时选项 (Runtime Options)

[StabilityAiImageOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-stabilityai/src/main/java/org/springframework/ai/stabilityai/api/StabilityAiImageOptions.java) 提供了模型配置，例如要使用的模型、风格、尺寸等。

在启动时，可以通过 `StabilityAiImageModel(StabilityAiApi stabilityAiApi, StabilityAiImageOptions options)` 构造函数配置默认选项。或者使用前面介绍的 `spring.ai.stabilityai.image.*` 属性。

在运行时，你可以通过在 `ImagePrompt` 调用中添加新的、请求特定的选项来覆盖默认选项。
例如，要覆盖 Stability AI 特有的选项（如风格和要生成的图像数量），请使用以下代码示例：

```java
ImageResponse response = stabilityaiImageModel.call(
        new ImagePrompt("A light cream colored mini golden doodle",
        StabilityAiImageOptions.builder()
                .stylePreset("cinematic")
                .n(4)
                .height(1024)
                .width(1024).build())

);
```

> **提示**：除了模型特定的 [StabilityAiImageOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-stabilityai/src/main/java/org/springframework/ai/stabilityai/api/StabilityAiImageOptions.java) 之外，你还可以使用可移植的 [ImageOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/image/ImageOptions.java) 实例，通过 [ImageOptionsBuilder#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/image/ImageOptionsBuilder.java) 创建。

## 相关笔记

- [[Java/Spring AI/Reference/Models/image/047 Image Models|图像模型]]
- [[Java/Spring AI/Reference/Models/image/049 OpenAI|OpenAI 图像模型]]
- [[Java/Spring AI/Reference/Models/image/051 Google GenAI|Google GenAI 图像模型]]
