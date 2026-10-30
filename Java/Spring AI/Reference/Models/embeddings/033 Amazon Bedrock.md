---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/bedrock.html
status: 已完成
---

# Amazon Bedrock 嵌入总览 (Amazon Bedrock)

> 原文：https://docs.spring.io/spring-ai/reference/api/bedrock.html（Spring AI 2.0.2 Reference）

> **注意**：
>
> 遵循 Bedrock 的官方建议，Spring AI 已将 Spring AI 中所有对话（Chat）实现迁移为使用 Amazon Bedrock 的 Converse API。[[Java/Spring AI/Reference/Models/chat/017 Amazon Bedrock Converse|Bedrock Converse API]] 具有以下关键优势：
>
> - **统一接口（Unified Interface）**：代码只写一次，即可用于任何受支持的 Amazon Bedrock 模型。
> - **模型灵活性（Model Flexibility）**：无需改动代码即可在不同对话模型之间无缝切换。
> - **扩展功能（Extended Functionality）**：通过专用结构支持模型特有的参数。
> - **工具支持（Tool Support）**：与函数调用（function calling）和工具使用能力原生集成。
> - **多模态能力（Multimodal Capabilities）**：内置对视觉及其他多模态特性的支持。
> - **面向未来（Future-Proof）**：与 Amazon Bedrock 推荐的最佳实践保持一致。
>
> Converse API 不支持嵌入（embedding）操作，因此这些操作仍保留在当前 API 中，并且现有 `InvokeModel API` 中的嵌入模型功能将继续维护。

[Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) 是一项托管服务，通过统一的 API 提供来自各种 AI 提供商的基座模型（foundation models）。

Spring AI 通过实现 Spring `EmbeddingModel` 接口，支持通过 Amazon Bedrock 提供的[嵌入 AI 模型](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids-arns.html)。

此外，Spring AI 为所有客户端提供 Spring 自动配置（Auto-Configurations）与启动器（Boot Starters），使 Bedrock 模型的引导与配置变得非常简单。

## 入门 (Getting Started)

入门需要完成几个步骤：

* 在项目中添加 Bedrock 的 Spring Boot 启动器。
* 获取 AWS 凭证：如果你还没有配置 AWS 账户和 AWS CLI，可以参考这个视频指南完成配置：[AWS CLI & SDK Setup in Less Than 4 Minutes!](https://youtu.be/gswVHTrRX8I?si=buaY7aeI0l3-bBVb)。你应该能够获取访问密钥（access key）与安全密钥（secret key）。
* 启用要使用的模型：进入 [Amazon Bedrock](https://us-east-1.console.aws.amazon.com/bedrock/home)，在左侧的 [Model Access](https://us-east-1.console.aws.amazon.com/bedrock/home?region=us-east-1#/modelaccess) 菜单中，为你将要使用的模型配置访问权限。

### 项目依赖 (Project Dependencies)

然后在项目的 Maven `pom.xml` 构建文件中添加 Spring Boot 启动器依赖：

```xml
<dependency>
 <artifactId>spring-ai-starter-model-bedrock</artifactId>
 <groupId>org.springframework.ai</groupId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-bedrock'
}
```

> **提示**：请参考 [依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management) 一节，把 Spring AI BOM 添加到构建文件。

### 连接 AWS Bedrock (Connect to AWS Bedrock)

使用 `BedrockAwsConnectionProperties` 配置 AWS 凭证和区域：

```shell
spring.ai.bedrock.aws.region=eu-north-1

spring.ai.bedrock.aws.access-key=YOUR_ACCESS_KEY
spring.ai.bedrock.aws.secret-key=YOUR_SECRET_KEY

spring.ai.bedrock.aws.profile.name=YOUR_PROFILE_NAME
spring.ai.bedrock.aws.profile.credentials-path=YOUR_CREDENTIALS_PATH
spring.ai.bedrock.aws.profile.configuration-path=YOUR_CONFIGURATION_PATH

spring.ai.bedrock.aws.timeout=10m
```

AWS 凭证按以下顺序解析：

1. Spring AI Bedrock 的 `spring.ai.bedrock.aws.access-key` 与 `spring.ai.bedrock.aws.secret-key` 属性。
2. Spring AI Bedrock 的 `spring.ai.bedrock.aws.profile.name`；如果未指定 `spring.ai.bedrock.aws.profile.credentials-path` 和 `spring.ai.bedrock.aws.profile.configuration-path`，Spring AI 会使用标准 AWS 共享文件：凭证使用 `~/.aws/credentials`，配置使用 `~/.aws/config`。
3. Java 系统属性（Java System Properties）—— `aws.accessKeyId` 和 `aws.secretAccessKey`。
4. 环境变量（Environment Variables）—— `AWS_ACCESS_KEY_ID` 和 `AWS_SECRET_ACCESS_KEY`。
5. 来自系统属性或环境变量的 Web Identity Token 凭证。
6. 由所有 AWS SDK 和 AWS CLI 共享的默认位置（`~/.aws/credentials`）的凭证配置文件。
7. 如果设置了 `AWS_CONTAINER_CREDENTIALS_RELATIVE_URI` 环境变量且安全管理器有权访问该变量，则通过 Amazon EC2 容器服务提供的凭证。
8. 通过 Amazon EC2 元数据服务提供的实例配置文件凭证，或设置 `AWS_ACCESS_KEY_ID` 和 `AWS_SECRET_ACCESS_KEY` 环境变量。

AWS 区域按以下顺序解析：

1. Spring AI Bedrock 的 `spring.ai.bedrock.aws.region` 属性。
2. Java 系统属性（Java System Properties）—— `aws.region`。
3. 环境变量（Environment Variables）—— `AWS_REGION`。
4. 由所有 AWS SDK 和 AWS CLI 共享的默认位置（`~/.aws/credentials`）的凭证配置文件。
5. 通过 Amazon EC2 元数据服务提供的实例配置文件区域。
6. 如果未定义区域，默认为 `US_EAST_1`。

除标准的 Spring AI Bedrock 凭证与区域属性配置外，Spring AI 还支持自定义的 `AwsCredentialsProvider` 和 `AwsRegionProvider` Bean。

> **注意**：例如，同时使用 Spring AI 和 [Spring Cloud for Amazon Web Services](https://spring.io/projects/spring-cloud-aws)。Spring AI 与 Spring Cloud for Amazon Web Services 的凭证配置是兼容的。

### 启用选定的 Bedrock 模型 (Enable selected Bedrock model)

> **注意**：默认情况下所有模型都是禁用的。你必须通过 `spring.ai.model.embedding=<model-name>` 属性显式启用所选的 Bedrock 模型。

以下是受支持的 `<model-name>`：

| Model |
| --- |
| bedrock-cohere |
| bedrock-titan（暂不支持批量） |

例如，要启用 Bedrock Cohere 嵌入模型，需要设置 `spring.ai.model.embedding=bedrock-cohere`。

接下来，你可以使用 `spring.ai.bedrock.<model>.embedding.*` 属性按下文所述配置每个模型。

更多信息请参阅下文各受支持模型的文档。

* [[Java/Spring AI/Reference/Models/embeddings/034 Amazon Bedrock Cohere|Spring AI Bedrock Cohere Embeddings]]：`spring.ai.model.embedding=bedrock-cohere`
* [[Java/Spring AI/Reference/Models/embeddings/035 Amazon Bedrock Titan|Spring AI Bedrock Titan Embeddings]]：`spring.ai.model.embedding=bedrock-titan`

## 相关笔记

- [[Java/Spring AI/Reference/Models/embeddings/034 Amazon Bedrock Cohere|Bedrock Cohere 嵌入]]
- [[Java/Spring AI/Reference/Models/embeddings/035 Amazon Bedrock Titan|Bedrock Titan 嵌入]]
- [[Java/Spring AI/Reference/Models/chat/017 Amazon Bedrock Converse|Amazon Bedrock Converse 对话模型]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
