---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/bedrock-cohere-embedding.html
status: 已完成
---

# Bedrock Cohere 嵌入 (Amazon Bedrock Cohere)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/bedrock-cohere-embedding.html（Spring AI 2.0.2 Reference）

提供 Bedrock Cohere 嵌入模型（Bedrock Cohere Embedding model）。把生成式 AI 能力集成到关键应用与工作流中，从而改善业务成果。

[AWS Bedrock Cohere 模型页面](https://aws.amazon.com/bedrock/cohere-command-embed/)和 [Amazon Bedrock 用户指南](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)包含关于如何使用 AWS 托管模型的详细信息。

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

### 启用 Cohere 嵌入支持 (Enable Cohere Embedding Support)

默认情况下，Cohere 嵌入模型是禁用的。要启用它，请在应用配置中把 `spring.ai.model.embedding` 属性设为 `bedrock-cohere`：

```properties
spring.ai.model.embedding=bedrock-cohere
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
export AI_MODEL_EMBEDDING=bedrock-cohere
```

你也可以在启动应用时通过 Java 系统属性设置该属性：

```shell
java -Dspring.ai.model.embedding=bedrock-cohere -jar your-application.jar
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
> 启用：`spring.ai.model.embedding=bedrock-cohere`（默认即启用）
>
> 禁用：`spring.ai.model.embedding=none`（或任何不匹配 `bedrock-cohere` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

前缀 `spring.ai.bedrock.cohere.embedding`（在 `BedrockCohereEmbeddingProperties` 中定义）是用于配置 Cohere 嵌入模型实现的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.model.embedding           | 启用或禁用对 Cohere 的支持  | bedrock-cohere |
| spring.ai.bedrock.cohere.embedding.enabled（已移除，不再有效）             | 启用或禁用对 Cohere 的支持  | false |
| spring.ai.bedrock.cohere.embedding.model                | 要使用的模型 id。受支持的模型请参见 [CohereEmbeddingModel](https://github.com/spring-projects/spring-ai/blob/056b95a00efa5b014a1f488329fbd07a46c02378/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/cohere/api/CohereEmbeddingBedrockApi.java#L150)。  | cohere.embed-multilingual-v3 |
| spring.ai.bedrock.cohere.embedding.input-type  | 在输入前添加特殊 token，以便区分彼此不同的输入类型。你不应把不同类型混在一起，除非是为了搜索与检索而混合类型。在这种情况下，请用 `search_document` 类型嵌入语料库，并用 `search_query` 类型嵌入查询。  | SEARCH_DOCUMENT |
| spring.ai.bedrock.cohere.embedding.truncate  | 指定当输入超过最大 token 长度时 API 如何处理。如果指定 `LEFT` 或 `RIGHT`，模型会丢弃输入，直到剩余输入恰好等于该模型的最大输入 token 长度。  | NONE |

> **注意**：通过 Amazon Bedrock 访问 Cohere 时，截断（truncating）功能不可用。这是 Amazon Bedrock 的问题。Spring AI 的 `BedrockCohereEmbeddingModel` 类将截断到 2048 个字符长度，这是该模型支持的上限。

其他模型 ID 请参见 [CohereEmbeddingModel](https://github.com/spring-projects/spring-ai/blob/056b95a00efa5b014a1f488329fbd07a46c02378/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/cohere/api/CohereEmbeddingBedrockApi.java#L150)。受支持的值为：`cohere.embed-multilingual-v3` 和 `cohere.embed-english-v3`。模型 ID 取值也可在 [AWS Bedrock 关于基座模型 ID 的文档](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids-arns.html)中找到。

> **提示**：所有以 `spring.ai.bedrock.cohere.embedding` 为前缀的属性，都可以在运行时通过在 `EmbeddingRequest` 调用中添加请求专属的[嵌入选项](#运行时选项-runtime-options)来覆盖。

## 运行时选项 (Runtime Options)

[BedrockCohereEmbeddingOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/cohere/BedrockCohereEmbeddingOptions.java) 提供模型配置，例如 `input-type` 或 `truncate`。

在启动时，可以通过 `BedrockCohereEmbeddingModel(api, options)` 构造函数或 `spring.ai.bedrock.cohere.embedding.*` 属性配置默认选项。

在运行时，你可以通过在 `EmbeddingRequest` 调用中添加新的、请求专属的选项来覆盖默认选项。例如，为某个特定请求覆盖默认输入类型：

```java
EmbeddingResponse embeddingResponse = embeddingModel.call(
    new EmbeddingRequest(List.of("Hello World", "World is big and salvation is near"),
        BedrockCohereEmbeddingOptions.builder()
        .inputType(InputType.SEARCH_DOCUMENT)
        .build()));
```

## 示例控制器 (Sample Controller)

在 [start.spring.io](https://start.spring.io/) 上[创建](https://start.spring.io/)一个新的 Spring Boot 项目，并把你 pom（或 gradle）依赖中添加 `spring-ai-starter-model-bedrock`。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，用于启用并配置 Cohere 嵌入模型：

```properties
spring.ai.bedrock.aws.region=eu-central-1
spring.ai.bedrock.aws.access-key=${AWS_ACCESS_KEY_ID}
spring.ai.bedrock.aws.secret-key=${AWS_SECRET_ACCESS_KEY}

spring.ai.model.embedding=bedrock-cohere
spring.ai.bedrock.cohere.embedding.input-type=search-document
```

> **提示**：把 `regions`、`access-key` 和 `secret-key` 替换为你自己的 AWS 凭证。

这会创建一个 `BedrockCohereEmbeddingModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用对话模型（chat model）进行文本生成。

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

[BedrockCohereEmbeddingModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/cohere/BedrockCohereEmbeddingModel.java) 实现了 `EmbeddingModel`，并使用底层 API 连接 Bedrock Cohere 服务。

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

接下来，创建一个 [BedrockCohereEmbeddingModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/cohere/BedrockCohereEmbeddingModel.java) 并用它进行文本嵌入：

```java
var cohereEmbeddingApi =new CohereEmbeddingBedrockApi(
		CohereEmbeddingModel.COHERE_EMBED_MULTILINGUAL_V1.id(),
		EnvironmentVariableCredentialsProvider.create(), Region.US_EAST_1.id(), new JsonMapper());


var embeddingModel = new BedrockCohereEmbeddingModel(this.cohereEmbeddingApi);

EmbeddingResponse embeddingResponse = this.embeddingModel
	.embedForResponse(List.of("Hello World", "World is big and salvation is near"));
```

## 底层 CohereEmbeddingBedrockApi 客户端 (Low-level CohereEmbeddingBedrockApi Client)

[CohereEmbeddingBedrockApi](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-bedrock/src/main/java/org/springframework/ai/bedrock/cohere/api/CohereEmbeddingBedrockApi.java) 是在 AWS Bedrock [Cohere Command 模型](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-cohere-command.html)之上提供的轻量级 Java 客户端。

下图展示了 `CohereEmbeddingBedrockApi` 接口及其构建模块：

![bedrock-cohere-embedding-low-level-api](https://docs.spring.io/spring-ai/reference/_images/bedrock/bedrock-cohere-embedding-low-level-api.jpg)

`CohereEmbeddingBedrockApi` 支持 `cohere.embed-english-v3` 和 `cohere.embed-multilingual-v3` 模型进行单条与批量嵌入计算。

下面是一个以编程方式使用该 API 的简单代码片段：

```java
CohereEmbeddingBedrockApi api = new CohereEmbeddingBedrockApi(
		CohereEmbeddingModel.COHERE_EMBED_MULTILINGUAL_V1.id(),
		EnvironmentVariableCredentialsProvider.create(),
		Region.US_EAST_1.id(), new JsonMapper());

CohereEmbeddingRequest request = new CohereEmbeddingRequest(
		List.of("I like to eat apples", "I like to eat oranges"),
		CohereEmbeddingRequest.InputType.search_document,
		CohereEmbeddingRequest.Truncate.NONE);

CohereEmbeddingResponse response = this.api.embedding(this.request);
```

## 相关笔记

- [[Java/Spring AI/Reference/Models/embeddings/033 Amazon Bedrock|Amazon Bedrock 嵌入总览]]
- [[Java/Spring AI/Reference/Models/embeddings/035 Amazon Bedrock Titan|Bedrock Titan 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
