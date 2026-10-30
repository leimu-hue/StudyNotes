---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/image/google-genai-image.html
status: 已完成
---

# Google GenAI 图像模型 (Google GenAI Image)

> 原文：https://docs.spring.io/spring-ai/reference/api/image/google-genai-image.html（Spring AI 2.0.2 Reference）

[Gemini 2.5 Flash Image Model](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-image) 与 [Gemini 3.1 Flash Image Model](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-image) 通过 Gemini Developer API 或 Vertex AI，使用 Google 的图像模型提供图像生成能力。

它们以主流价位和低延迟提供高质量图像生成与对话式编辑。

它作为 [Gemini 3 Pro Image Model](https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image) 的高效率对应版本，针对速度和高并发的开发者使用场景进行了优化。

该实现提供两种鉴权模式：

- **Gemini Developer API**：使用 API key，适合快速原型开发和开发阶段
- **Vertex AI**：使用 Google Cloud 凭据，适合具备企业特性的生产部署

## 前置条件 (Prerequisites)

选择以下鉴权方式之一：

### 选项 1：Gemini Developer API（API Key） (Option 1: Gemini Developer API (API Key))

- 从 [Google AI Studio](https://aistudio.google.com/app/apikey) 获取 API key
- 将 API key 设置为环境变量或写入应用属性

### 选项 2：Vertex AI（Google Cloud） (Option 2: Vertex AI (Google Cloud))

- 安装适用于你操作系统的 [gcloud](https://cloud.google.com/sdk/docs/install) CLI。
- 运行以下命令进行鉴权。
将 `PROJECT_ID` 替换为你的 Google Cloud 项目 ID，将 `ACCOUNT` 替换为你的 Google Cloud 用户名。

```bash
gcloud config set project <PROJECT_ID> &&
gcloud auth application-default login <ACCOUNT>
```

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 的 artifact 发布在 Maven Central 和 Spring Snapshot 仓库中。
请参阅 [Artifact Repositories](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories) 一节，将这些仓库添加到你的构建系统中。

为便于依赖管理，Spring AI 提供了 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建系统中。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的 artifact 名称发生了重大变化。
> 更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Google GenAI 图像模型（Google GenAI image Model）提供了 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-google-genai-image</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-google-genai-image'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

### 图像生成属性 (Image generation Properties)

#### 连接属性 (Connection Properties)

前缀 `spring.ai.google.genai.image` 用作让你连接到 Google GenAI 图像生成 API 的属性前缀。

> **注意**：连接属性与 Google GenAI Chat 模块共享。如果你同时使用对话和图像功能，只需使用 `spring.ai.google.genai` 前缀（用于对话）或 `spring.ai.google.genai.image` 前缀（用于图像）配置一次连接即可。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.google.genai.image.api-key` | Gemini Developer API 的 API key。提供后，客户端使用 Gemini Developer API 而非 Vertex AI。 | - |
| `spring.ai.google.genai.image.project-id` | Google Cloud Platform 项目 ID（Vertex AI 模式必需） | - |
| `spring.ai.google.genai.image.location` | Google Cloud 区域（Vertex AI 模式必需） | - |
| `spring.ai.google.genai.image.credentials-uri` | Google Cloud 凭据的 URI。提供后将用于创建用于鉴权的 `GoogleCredentials` 实例。 | - |

> **注意**：自动配置的启用和禁用现在通过前缀为 `spring.ai.model.image` 的顶层属性进行配置。
>
> 要启用，设置 `spring.ai.model.image=google-genai`（默认即为启用状态）
>
> 要禁用，设置 `spring.ai.model.image=none`（或任何与 `google-genai` 不匹配的值）
>
> 这一变更是为了支持多个模型的配置。

#### 图像生成属性 (Image generation Properties)

前缀 `spring.ai.google.genai.image` 是让你为 Google GenAI 配置图像模型实现的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.model.image` | 启用 Google GenAI API 模型。 | google-genai |
| `spring.ai.google.genai.image.n` | 要生成的图像数量。必须在 1 到 4 之间。 | - |
| `spring.ai.google.genai.image.model` | 要使用的 [Google GenAI 模型](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models)。支持的模型包括 `gemini-2.5-flash-image`、`gemini-3-pro-image` 和 `gemini-3.1-flash-image` | - |
| `spring.ai.google.genai.image.aspect-ratio` | 生成图像的宽高比。支持的值为 1:1、3:4、4:3、9:16 和 16:9 | 1:1 |
| `spring.ai.google.genai.image.seed` | 图像生成的随机种子。当 `add-watermark` 设为 true 时不可用。 | - |
| `spring.ai.google.genai.image.safety-filter-level` | 安全过滤的过滤级别。支持的值为 BLOCK_LOW_AND_ABOVE、BLOCK_MEDIUM_AND_ABOVE、BLOCK_ONLY_HIGH 和 BLOCK_NONE。 | - |
| `spring.ai.google.genai.image.person-generation` | 允许模型生成人物。支持的值为 DONT_ALLOW、ALLOW_ADULT 和 ALLOW_ALL。 | - |
| `spring.ai.google.genai.image.output-mime-type` | 生成图像的 MIME 类型。 | - |
| `spring.ai.google.genai.image.output-compression-quality` | 生成图像的压缩质量（仅对 `image/jpeg` 有效）。 | - |
| `spring.ai.google.genai.image.labels` | 用户指定的标签，用于跟踪计费用量。 | - |
| `spring.ai.google.genai.image.image-size` | 生成图像最大维度的尺寸。支持的尺寸为 1K 和 2K。 | - |
| `spring.ai.google.genai.image.temperature` | 控制 token 选择的随机程度。较低的值产生更不发散的回答，较高的值产生更多样或更有创意的结果。 | - |
| `spring.ai.google.genai.image.top-p` | 从概率最高到最低依次选择 token，直到其概率之和等于该值。 | - |
| `spring.ai.google.genai.image.top-k` | 在每一步 token 选择时，从概率最高的 `top-k` 个 token 中采样。 | - |
| `spring.ai.google.genai.image.max-output-tokens` | 响应中可生成的 token 最大数量。 | - |

## 示例控制器 (Sample Controller)

在 [start.spring.io](https://start.spring.io/) [创建](https://start.spring.io/)一个新的 Spring Boot 项目，并将 `spring-ai-starter-model-google-genai-image` 添加到你的 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，以启用并配置 Google GenAI 图像模型：

### 使用 Gemini Developer API（API Key） (Using Gemini Developer API (API Key))

```properties
spring.ai.google.genai.image.api-key=YOUR_API_KEY
spring.ai.google.genai.image.model=gemini-2.5-flash-image
```

### 使用 Vertex AI (Using Vertex AI)

```properties
spring.ai.google.genai.image.project-id=YOUR_PROJECT_ID
spring.ai.google.genai.image.location=YOUR_PROJECT_LOCATION
spring.ai.google.genai.image.model=gemini-2.5-flash-image
```

这会创建一个 `GoogleGenAiImageModel` 实现，你可以将其注入到你的类中。
下面是一个简单的 `@Controller` 类示例，它使用该图像模型进行图像生成。

```java
@RestController
public class ImageController {

    private final ImageModel imageModel;

    @Autowired
    public ImageController(ImageModel imageModel) {
        this.imageModel = imageModel;
    }

    @GetMapping("/ai/image")
    public Map generate(@RequestParam(value = "message", defaultValue = "A painting of a sunset over a mountain") String message) {
        ImagePrompt imagePrompt = new ImagePrompt(message);
        ImageResponse imageResponse = this.imageModel.call(imagePrompt);
        return Map.of("images", imageResponse);
    }
}
```

## 手动配置 (Manual Configuration)

[GoogleGenAiImageModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-google-genai-image/src/main/java/org/springframework/ai/google/genai/image/GoogleGenAiImageModel.java) 实现了 `ImageModel`。

将 `spring-ai-google-genai-image` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-google-genai-image</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-google-genai-image'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

接下来，创建一个 `GoogleGenAiImageModel` 并将其用于图像处理：

### 使用 API Key (Using API Key)

```java
GoogleGenAiImageConnectionDetails connectionDetails =
    GoogleGenAiImageConnectionDetails.builder()
        .apiKey(System.getenv("GOOGLE_API_KEY"))
        .build();

GoogleGenAiImageOptions options = GoogleGenAiImageOptions.builder()
    .model(GoogleGenAiImageOptions.DEFAULT_MODEL_NAME)
    .build();

var imageModel = new GoogleGenAiImageModel(connectionDetails, options);

ImageResponse imageResponse = imageModel
	.call(new ImagePrompt("A painting of a sunset over a mountain"));
```

### 使用 Vertex AI (Using Vertex AI)

```java
GoogleGenAiImageConnectionDetails connectionDetails =
    GoogleGenAiImageConnectionDetails.builder()
        .projectId(System.getenv("GOOGLE_CLOUD_PROJECT"))
        .location(System.getenv("GOOGLE_CLOUD_LOCATION"))
        .build();

GoogleGenAiImageOptions options = GoogleGenAiImageOptions.builder()
    .model(GoogleGenAiImageOptions.DEFAULT_MODEL_NAME)
    .build();

var imageModel = new GoogleGenAiImageModel(connectionDetails, options);

ImageResponse imageResponse = imageModel
	.call(new ImagePrompt("A painting of a sunset over a mountain"));
```

## 安全过滤级别 (Safety Filter Levels)

Google GenAI 图像 API 支持不同的安全过滤级别：

- `BLOCK_LOW_AND_ABOVE`：当存在低、中或高概率的不安全内容时拦截
- `BLOCK_MEDIUM_AND_ABOVE`：当存在中或高概率的不安全内容时拦截
- `BLOCK_ONLY_HIGH`：当存在高概率的不安全内容时拦截
- `BLOCK_NONE`：无论不安全内容的概率如何，始终展示
- `SAFETY_FILTER_LEVEL_UNSPECIFIED`：阈值未指定，使用默认阈值拦截

## 人物生成 (Person Generation)

Google GenAI 图像 API 允许模型以不同级别生成人物图像：

- `DONT_ALLOW`：禁止生成人物图像
- `ALLOW_ADULT`：生成成年人图像，但不生成儿童图像
- `ALLOW_ALL`：生成包含成年人和儿童的图像
- `PERSON_GENERATION_UNSPECIFIED`：阈值未指定，使用默认阈值生成人物图像

## 相关笔记

- [[Java/Spring AI/Reference/Models/image/047 Image Models|图像模型]]
- [[Java/Spring AI/Reference/Models/image/049 OpenAI|OpenAI 图像模型]]
- [[Java/Spring AI/Reference/Models/image/050 Stability|Stability 图像模型]]
- [[Java/Spring AI/Reference/Models/chat/022 Google GenAI|Google GenAI 对话模型]]
