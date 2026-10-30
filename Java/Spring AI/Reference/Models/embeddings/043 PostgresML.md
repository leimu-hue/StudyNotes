---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/postgresml-embeddings.html
status: 已完成
---

# PostgresML 嵌入 (PostgresML)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/postgresml-embeddings.html（Spring AI 2.0.2 Reference）

Spring AI 支持 PostgresML 的文本嵌入模型。

嵌入是文本的数值表示。它们被用来把单词和句子表示为向量，即由数字组成的数组。嵌入可用于查找相似的文本片段——方法是用距离度量比较数值向量的相似度；也可以用作其他机器学习模型的输入特征，因为大多数算法无法直接使用文本。

许多预训练 LLM 都可以在 PostgresML 中用于从文本生成嵌入。你可以浏览 Hugging Face 上所有[可用模型](https://huggingface.co/models?library=sentence-transformers)，找到最佳方案。

## 添加仓库与 BOM (Add Repositories and BOM)

Spring AI 构件发布在 Maven Central 和 Spring Snapshot 仓库中。请参考[构件仓库](https://docs.spring.io/spring-ai/reference/getting-started.html#artifact-repositories)一节，把这些仓库添加到构建系统。

为便于依赖管理，Spring AI 提供了一个 BOM（bill of materials），以确保整个项目使用一致的 Spring AI 版本。请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建系统。

## 自动配置 (Auto-configuration)

> **注意**：
>
> Spring AI 自动配置、启动器模块的构件名称已有重大变化。更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 PostgresML 嵌入模型提供 Spring Boot 自动配置。要启用它，请在项目的 Maven `pom.xml` 文件中添加以下依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-postgresml-embedding</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-postgresml-embedding'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

使用 `spring.ai.postgresml.embedding.*` 属性来配置你的 `PostgresMlEmbeddingModel`。

### 嵌入属性 (Embedding Properties)

> **注意**：
>
> 现在，嵌入自动配置的启用与禁用通过前缀为 `spring.ai.model.embedding` 的顶层属性进行配置。
>
> 启用：`spring.ai.model.embedding=postgresml`（默认即启用）
>
> 禁用：`spring.ai.model.embedding=none`（或任何不匹配 `postgresml` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

前缀 `spring.ai.postgresml.embedding` 是用于配置 PostgresML 嵌入的 `EmbeddingModel` 实现的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.postgresml.embedding.enabled（已移除，不再有效） | 启用 PostgresML 嵌入模型。  | true |
| spring.ai.model.embedding | 启用 PostgresML 嵌入模型。  | postgresml |
| spring.ai.postgresml.embedding.create-extension | 执行 SQL `CREATE EXTENSION IF NOT EXISTS pgml` 以启用该扩展 | false |
| spring.ai.postgresml.embedding.transformer  | 用于嵌入的 Hugging Face transformer 模型。  | distilbert-base-uncased |
| spring.ai.postgresml.embedding.kwargs   | 额外的 transformer 专属选项。  | empty map |
| spring.ai.postgresml.embedding.vector-type   | 用于嵌入的 PostgresML 向量类型。支持两个选项：`PG_ARRAY` 和 `PG_VECTOR`。 | PG_ARRAY |
| spring.ai.postgresml.embedding.metadata-mode   | 文档元数据聚合模式  | EMBED |

> **提示**：所有以 `spring.ai.postgresml.embedding` 为前缀的属性，都可以在运行时通过在 `EmbeddingRequest` 调用中添加请求专属的[嵌入选项](#运行时选项-runtime-options)来覆盖。

## 运行时选项 (Runtime Options)

使用 [PostgresMlEmbeddingOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/main/java/org/springframework/ai/postgresml/PostgresMlEmbeddingOptions.java) 为 `PostgresMlEmbeddingModel` 配置选项，例如要使用的模型等。

启动时，你可以把 `PostgresMlEmbeddingOptions` 传给 `PostgresMlEmbeddingModel` 构造函数，以配置所有嵌入请求所使用的默认选项。

在运行时，你可以在 `EmbeddingRequest` 中使用 `PostgresMlEmbeddingOptions` 来覆盖默认选项。

例如，为某个特定请求覆盖默认模型名称：

```java
EmbeddingResponse embeddingResponse = embeddingModel.call(
    new EmbeddingRequest(List.of("Hello World", "World is big and salvation is near"),
            PostgresMlEmbeddingOptions.builder()
                .transformer("intfloat/e5-small")
                .vectorType(VectorType.PG_ARRAY)
                .kwargs(Map.of("device", "gpu"))
                .build()));
```

## 示例控制器 (Sample Controller)

这会创建一个 `EmbeddingModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用该 `EmbeddingModel` 实现。

```properties
spring.ai.postgresml.embedding.transformer=distilbert-base-uncased
spring.ai.postgresml.embedding.vector-type=PG_ARRAY
spring.ai.postgresml.embedding.metadata-mode=EMBED
spring.ai.postgresml.embedding.kwargs.device=cpu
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

## 手动配置 (Manual configuration)

如果不使用 Spring Boot 自动配置，你可以手动创建 `PostgresMlEmbeddingModel`。为此，请在项目的 Maven `pom.xml` 文件中添加 `spring-ai-postgresml` 依赖：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-postgresml</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-postgresml'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

接下来，创建一个 `PostgresMlEmbeddingModel` 实例，并用它计算两段输入文本之间的相似度：

```java
var jdbcTemplate = new JdbcTemplate(dataSource); // your posgresml data source

PostgresMlEmbeddingModel embeddingModel = new PostgresMlEmbeddingModel(this.jdbcTemplate,
        PostgresMlEmbeddingOptions.builder()
            .transformer("distilbert-base-uncased") // huggingface transformer model name.
            .vectorType(VectorType.PG_VECTOR) //vector type in PostgreSQL.
            .kwargs(Map.of("device", "cpu")) // optional arguments.
            .metadataMode(MetadataMode.EMBED) // Document metadata mode.
            .build());

embeddingModel.afterPropertiesSet(); // initialize the jdbc template and database.

EmbeddingResponse embeddingResponse = this.embeddingModel
	.embedForResponse(List.of("Hello World", "World is big and salvation is near"));
```

> **注意**：手动创建时，你必须在设置属性之后、使用客户端之前调用 `afterPropertiesSet()`。把 `PostgresMlEmbeddingModel` 创建为 `@Bean` 更方便（也更推荐）。这样你就不必手动调用 `afterPropertiesSet()`：

```java
@Bean
public EmbeddingModel embeddingModel(JdbcTemplate jdbcTemplate) {
    return new PostgresMlEmbeddingModel(jdbcTemplate,
        PostgresMlEmbeddingOptions.builder()
             ....
            .build());
}
```

## 相关笔记

- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
- [[Java/Spring AI/Reference/Models/embeddings/041 ONNX Transformers|ONNX Transformers 嵌入]]
- [[Java/Spring AI/Reference/Vector Databases/099 PGVector|PGVector]]
