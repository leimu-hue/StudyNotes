---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/bedrock-titan-embedding.html
status: 已完成
---

# Bedrock Titan 嵌入 (Amazon Bedrock Titan)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/bedrock-titan-embedding.html（Spring AI 2.0.2 Reference）

提供 Bedrock Titan 嵌入模型（Bedrock Titan Embedding model）。[Amazon Titan](https://aws.amazon.com/bedrock/titan/) 基座模型（foundation models，FMs）通过完全托管的 API 为客户提供丰富的高性能图像模型、多模态嵌入模型和文本模型选择。Amazon Titan 模型由 AWS 创建，并在大型数据集上预训练，因此是强大、通用的模型，可用于各种用例，同时也支持负责任地使用 AI。你可以直接使用它们，也可以用你自己的数据对其进行私有化定制。

> **注意**：Bedrock Titan Embedding 支持文本（Text）与图像（Image）嵌入。

> **注意**：Bedrock Titan Embedding **不**支持批量（batch）嵌入。

[AWS Bedrock Titan 模型页面](https://aws.amazon.com/bedrock/titan/)和 [Amazon Bedrock 用户指南](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)包含关于如何使用 AWS 托管模型的详细信息。

## 前置条件 (Prerequisites)

关于如何设置 API 访问，请参阅 [[Java/Spring AI/Reference/Models/embeddings/033 Amazon Bedrock|Spring AI 关于 Amazon Bedrock 的文档]]。

### 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 构件发布在 Maven Central 和 Spring Snapshot 仓库中。请参考[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把这些仓库添加到构建系统。

为便于依赖管理，Spring AI 提供了一个 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建系统。

## 自动配置 (Auto-configuration)

> **注意**：
>
> Spring AI 自动配置、启动器模块的构件名称已有重大变化。更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

在项目的 Maven `pom.xml` 文件中添加 `spring-ai-starter-model-bedrock` 依赖：

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-model-bedrock</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```gradle
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-bedrock'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

### 启用 Titan 嵌入支持 (Enable Titan Embedding Support)

默认情况下，Titan 嵌入模型是禁用的。要启用它，请在应用配置中把 `spring.ai.model.embedding` 属性设为 `bedrock-titan`：

```properties
spring.ai.model.embedding=bedrock-titan
```

或者，你可以使用 Spring 表达式语言（SpEL）引用环境变量：

```yaml
# In application.yml
spring:
  ai:
    model:
      embedding: ${AI_MODEL_EMBEDDING}
```

```bash
# In your environment or .env file
export AI_MODEL_EMBEDDING=bedrock-titan
```

你也可以在启动应用时通过 Java 系统属性设置该属性：

```shell
java -Dspring.ai.model.embedding=bedrock-titan -jar your-application.jar
```

### 嵌入属性 (Embedding Properties)

前缀 `spring.ai.bedrock.aws` 是用于配置与 AWS Bedrock 连接（connection）的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.bedrock.aws.region     | AWS region to use. | us-east-1 |
| spring.ai.bedrock.aws.access-key | AWS access key.  | - |
| spring.ai.bedrock.aws.secret-key | AWS secret key.  | - |
| spring.ai.bedrock.aws.profile.name | AWS profile name.  | - |
| spring.ai.bedrock.aws.profile.credentials-path | AWS credentials file path.  | - |
| spring.ai.bedrock.aws.profile.configuration-path | AWS config file path.  | - |

> **注意**：
>
> 现在，嵌入自动配置的启用与禁用通过前缀为 `spring.ai.model.embedding` 的顶层属性进行配置。
>
> 启用：`spring.ai.model.embedding=bedrock-titan`（默认即启用）
>
> 禁用：`spring.ai.model.embedding=none`（或任何不匹配 `bedrock-titan` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

前缀 `spring.ai.bedrock.titan.embedding`（在 `BedrockTitanEmbeddingProperties` 中定义）是用于配置 Titan 嵌入模型实现的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.bedrock.titan.embedding.enabled（已移除，不再有效）             | 启用或禁用对 Titan 嵌入的支持 | false |
| spring.ai.model.embedding              | 启用或禁用对 Titan 嵌入的支持 | bedrock-titan |
| spring.ai.bedrock.titan.embedding.model                | 要使用的模型 id。受支持的模型请参见 `TitanEmbeddingModel`。  | amazon.titan-embed-image-v1 |

受支持的值为：`amazon.titan-embed-image-v1`、`amazon.titan-embed-text-v1` 和 `amazon.titan-embed-text-v2:0`。模型 ID 取值也可在 [AWS Bedrock 关于基座模型 ID 的文档](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids-arns.html)中找到。

## 运行时选项 (Runtime Options)

[BedrockTitanEmbeddingOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/titan/BedrockTitanEmbeddingOptions.java) 提供模型配置，例如 `input-type`。在启动时，可以通过 `BedrockTitanEmbeddingOptions.builder().inputType(type).build()` 方法或 `spring.ai.bedrock.titan.embedding.input-type` 属性配置默认选项。

在运行时，你可以通过在 `EmbeddingRequest` 调用中添加新的、请求专属的选项来覆盖默认选项。例如，为某个特定请求覆盖默认的温度（temperature）：

```java
EmbeddingResponse embeddingResponse = embeddingModel.call(
    new EmbeddingRequest(List.of("Hello World", "World is big and salvation is near"),
        BedrockTitanEmbeddingOptions.builder()
        .inputType(InputType.TEXT)
        .build()));
```

## 示例控制器 (Sample Controller)

在 [start.spring.io](https://start.spring.io/) 上[创建](https://start.spring.io/)一个新的 Spring Boot 项目，并把你 pom（或 gradle）依赖中添加 `spring-ai-starter-model-bedrock`。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，用于启用并配置 Titan 嵌入模型：

```properties
spring.ai.bedrock.aws.region=eu-central-1
spring.ai.bedrock.aws.access-key=${AWS_ACCESS_KEY_ID}
spring.ai.bedrock.aws.secret-key=${AWS_SECRET_ACCESS_KEY}

spring.ai.model.embedding=bedrock-titan
```

> **提示**：把 `regions`、`access-key` 和 `secret-key` 替换为你自己的 AWS 凭证。

这会创建一个 `EmbeddingController` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用对话模型（chat model）进行文本生成。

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

[BedrockTitanEmbeddingModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/titan/BedrockTitanEmbeddingModel.java) 实现了 `EmbeddingModel`，并使用底层 API 连接 Bedrock Titan 服务。

在项目的 Maven `pom.xml` 文件中添加 `spring-ai-bedrock` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-bedrock</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```gradle
dependencies {
    implementation 'org.springframework.ai:spring-ai-bedrock'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

接下来，创建一个 [BedrockTitanEmbeddingModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/titan/BedrockTitanEmbeddingModel.java) 并用它进行文本嵌入：

```java
var titanEmbeddingApi = new TitanEmbeddingBedrockApi(
	TitanEmbeddingModel.TITAN_EMBED_IMAGE_V1.id(), Region.US_EAST_1.id());

var embeddingModel = new BedrockTitanEmbeddingModel(this.titanEmbeddingApi);

EmbeddingResponse embeddingResponse = this.embeddingModel
	.embedForResponse(List.of("Hello World")); // NOTE titan does not support batch embedding.
```

## 底层 TitanEmbeddingBedrockApi 客户端 (Low-level TitanEmbeddingBedrockApi Client)

[TitanEmbeddingBedrockApi](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/titan/api/TitanEmbeddingBedrockApi.java) 是在 AWS Bedrock [Titan Embedding 模型](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-multiemb-models.html)之上提供的轻量级 Java 客户端。

下图展示了 `TitanEmbeddingBedrockApi` 接口及其构建模块：

![bedrock-titan-embedding-low-level-api](https://docs.spring.io/spring-ai/reference/_images/bedrock/bedrock-titan-embedding-low-level-api.jpg)

`TitanEmbeddingBedrockApi` 支持 `amazon.titan-embed-image-v1` 和 `amazon.titan-embed-image-v1` 模型进行单条与批量嵌入计算。

下面是一个以编程方式使用该 API 的简单代码片段：

```java
TitanEmbeddingBedrockApi titanEmbedApi = new TitanEmbeddingBedrockApi(
		TitanEmbeddingModel.TITAN_EMBED_TEXT_V1.id(), Region.US_EAST_1.id());

TitanEmbeddingRequest request = TitanEmbeddingRequest.builder()
	.withInputText("I like to eat apples.")
	.build();

TitanEmbeddingResponse response = this.titanEmbedApi.embedding(this.request);
```

要嵌入图像，需要先将其转换为 `base64` 格式：

```java
TitanEmbeddingBedrockApi titanEmbedApi = new TitanEmbeddingBedrockApi(
		TitanEmbeddingModel.TITAN_EMBED_IMAGE_V1.id(), Region.US_EAST_1.id());

byte[] image = new DefaultResourceLoader()
	.getResource("classpath:/spring_framework.png")
	.getContentAsByteArray();


TitanEmbeddingRequest request = TitanEmbeddingRequest.builder()
	.withInputImage(Base64.getEncoder().encodeToString(this.image))
	.build();

TitanEmbeddingResponse response = this.titanEmbedApi.embedding(this.request);
```

## 相关笔记

- [[Java/Spring AI/Reference/Models/embeddings/033 Amazon Bedrock|Amazon Bedrock 嵌入总览]]
- [[Java/Spring AI/Reference/Models/embeddings/034 Amazon Bedrock Cohere|Bedrock Cohere 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
