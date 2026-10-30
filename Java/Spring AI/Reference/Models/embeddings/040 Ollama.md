---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/embeddings/ollama-embeddings.html
status: 已完成
---

# Ollama 嵌入 (Ollama Embeddings)

> 原文：https://docs.spring.io/spring-ai/reference/api/embeddings/ollama-embeddings.html（Spring AI 2.0.2 Reference）

借由 [Ollama](https://ollama.ai/)，你可以在本地运行各种 [AI 模型](https://ollama.com/search?c=embedding)并由它们生成嵌入。嵌入是由浮点数组成的向量（列表）。两个向量之间的距离衡量它们的相关程度。距离小意味着相关度高，距离大意味着相关度低。

`OllamaEmbeddingModel` 实现利用 Ollama 的 [Embeddings API](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-embeddings) 端点。

## 前置条件 (Prerequisites)

首先你需要能访问一个 Ollama 实例。有几种选择，包括：

* 在本地机器上[下载并安装 Ollama](https://ollama.com/download)。
* 配置并通过 [[Java/Spring AI/Reference/108 Testcontainers|Testcontainers 运行 Ollama]]。

你可以从 [Ollama 模型库](https://ollama.com/search?c=embedding)拉取应用中要使用的模型：

```shellscript
ollama pull <model-name>
```

你也可以拉取 Hugging Face 上数千个免费 [GGUF 模型](https://huggingface.co/models?library=gguf&sort=trending)中的任意一个：

```shellscript
ollama pull hf.co/<username>/<model-repository>
```

或者，你可以启用自动下载所需模型的选项：[自动拉取模型](#自动拉取模型-auto-pulling-models)。

## 自动配置 (Auto-configuration)

> **注意**：
>
> Spring AI 自动配置、启动器模块的构件名称已有重大变化。更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Ollama 嵌入模型提供 Spring Boot 自动配置。要启用它，请在 Maven `pom.xml` 或 Gradle `build.gradle` 构建文件中添加以下依赖：

**Maven**

```xml
<dependency>
   <groupId>org.springframework.ai</groupId>
   <artifactId>spring-ai-starter-model-ollama</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-ollama'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。Spring AI 构件发布在 Maven Central 和 Spring Snapshot 仓库中。请参考仓库（Repositories）一节，把这些仓库添加到构建系统。

### 基础属性 (Base Properties)

前缀 `spring.ai.ollama` 是用于配置与 Ollama 连接的属性前缀。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.ollama.base-url | Ollama API 服务器运行的基础 URL。 | `http://localhost:11434` |

以下是用于初始化 Ollama 集成与[自动拉取模型](#自动拉取模型-auto-pulling-models)的属性。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.ollama.init.pull-model-strategy | 是否在启动时拉取模型以及如何拉取。 | `never` |
| spring.ai.ollama.init.timeout | 等待模型拉取的时长。 | `5m` |
| spring.ai.ollama.init.max-retries | 模型拉取操作的最大重试次数。 | `0` |
| spring.ai.ollama.init.embedding.include | 在初始化任务中是否包含该类型的模型。 | `true` |
| spring.ai.ollama.init.embedding.additional-models | 除通过默认属性配置的模型外，还要初始化的额外模型。 | `[]` |

### 嵌入属性 (Embedding Properties)

> **注意**：
>
> 现在，嵌入自动配置的启用与禁用通过前缀为 `spring.ai.model.embedding` 的顶层属性进行配置。
>
> 启用：`spring.ai.model.embedding=ollama`（默认即启用）
>
> 禁用：`spring.ai.model.embedding=none`（或任何不匹配 `ollama` 的值）
>
> 此改动是为了支持多模型（multiple models）配置。

前缀 `spring.ai.ollama.embedding` 是用于配置 Ollama 嵌入模型的属性前缀。它包含 Ollama 的请求（高级）参数，例如 `model`、`keep-alive` 和 `truncate`，以及 Ollama 的模型属性。

以下是 Ollama 嵌入模型的高级请求参数：

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.ollama.embedding.enabled（已移除，不再有效）     | 启用 Ollama 嵌入模型自动配置。 | true |
| spring.ai.model.embedding      | 启用 Ollama 嵌入模型自动配置。 | ollama |
| spring.ai.ollama.embedding.model  | 要使用的[受支持模型](https://github.com/ollama/ollama?tab=readme-ov-file#model-library)名称。你可以使用专用的[嵌入模型](https://ollama.com/search?c=embedding)类型 | mxbai-embed-large |
| spring.ai.ollama.embedding.keep_alive  | 控制请求结束后模型在内存中保持加载的时长 | 5m |
| spring.ai.ollama.embedding.truncate  | 截断每个输入的末尾以适配上下文长度。若为 `false` 且超出上下文长度则返回错误。  | true |

其余 `options` 属性基于 [Ollama 有效参数与取值](https://github.com/ollama/ollama/blob/main/docs/modelfile.md#valid-parameters-and-values)和 [Ollama 类型定义](https://github.com/ollama/ollama/blob/main/api/types.go)。默认值基于 [Ollama 类型默认值](https://github.com/ollama/ollama/blob/b538dc3858014f94b099730a592751a5454cab0a/api/types.go#L364)。

| Property | Description | Default |
| --- | --- | --- |
| spring.ai.ollama.embedding.numa              | 是否使用 NUMA。                                           | false |
| spring.ai.ollama.embedding.num-ctx           | 设置用于生成下一个 token 的上下文窗口大小。 | 2048 |
| spring.ai.ollama.embedding.num-batch         | 提示词处理的最大批量大小。 | 512 |
| spring.ai.ollama.embedding.num-gpu           | 发送到 GPU 的层数。在 macOS 上默认为 1 以启用 metal 支持，0 表示禁用。此处的 1 表示 NumGPU 应动态设置 | -1 |
| spring.ai.ollama.embedding.main-gpu          | 使用多块 GPU 时，该选项控制哪块 GPU 用于存放小型张量——这类张量把计算拆分到所有 GPU 上的开销并不值得。该 GPU 会使用略多的显存来存放用于临时结果的 scratch 缓冲区。 | 0 |
| spring.ai.ollama.embedding.low-vram          | -                                                             | false |
| spring.ai.ollama.embedding.f16-kv            | -                                                             | true |
| spring.ai.ollama.embedding.logits-all        | 返回所有 token 的 logits，而不仅是最后一个。要让补全返回 logprobs，该选项必须为 true。 | - |
| spring.ai.ollama.embedding.vocab-only        | 只加载词表，不加载权重。 | - |
| spring.ai.ollama.embedding.use-mmap          | 默认情况下，模型会被映射到内存中，这允许系统按需只加载模型必要的部分。不过，如果模型大于你的可用内存总量，或者系统可用内存偏低，使用 mmap 可能会增加换页（pageout）风险，从而负面地影响性能。禁用 mmap 会导致加载变慢，但在未使用 mlock 的情况下可能减少换页。注意，如果模型大于内存总量，关闭 mmap 将导致模型完全无法加载。 | null |
| spring.ai.ollama.embedding.use-mlock         | 把模型锁定在内存中，防止其在内存映射时被换出。这可以提升性能，但需要更多内存来运行，并可能因模型加载到内存而拖慢加载时间，从而牺牲内存映射的部分优势。 | false |
| spring.ai.ollama.embedding.num-thread        | 设置计算时使用的线程数。默认情况下 Ollama 会自动探测以获得最佳性能。建议把该值设为系统物理 CPU 核心数（而不是逻辑核心数）。0 表示由运行时决定 | 0 |
| spring.ai.ollama.embedding.num-keep          | -                                                             | 4 |
| spring.ai.ollama.embedding.seed              | 设置生成时使用的随机数种子。设为一个具体数字会让模型对相同的提示词生成相同的文本。  | -1 |
| spring.ai.ollama.embedding.num-predict       | 生成文本时预测的最大 token 数。（-1 表示无限生成，-2 表示填满上下文） | -1 |
| spring.ai.ollama.embedding.top-k             | 降低生成无意义内容的概率。较高的值（例如 100）会给出更多样的回答，较低的值（例如 10）则更保守。  | 40 |
| spring.ai.ollama.embedding.top-p             | 与 top-k 配合使用。较高的值（例如 0.95）会产生更多样的文本，较低的值（例如 0.5）会生成更聚焦、更保守的文本。  | 0.9 |
| spring.ai.ollama.embedding.min-p             | top_p 的替代方案，旨在兼顾质量与多样性。参数 p 表示相对于最可能 token 的概率，一个 token 被考虑的最低概率。例如 p=0.05 且最可能 token 的概率为 0.9 时，值小于 0.045 的 logits 会被过滤掉。  | 0.0 |
| spring.ai.ollama.embedding.tfs-z             | 无尾采样（tail-free sampling）用于降低输出中较低概率 token 的影响。较高的值（例如 2.0）会进一步降低其影响，值为 1.0 时禁用该设置。 | 1.0 |
| spring.ai.ollama.embedding.typical-p         | -                                                             | 1.0 |
| spring.ai.ollama.embedding.repeat-last-n     | 设置模型回溯多远以避免重复。（默认：64，0 表示禁用，-1 表示 num_ctx） | 64 |
| spring.ai.ollama.embedding.temperature       | 模型的温度（temperature）。提高温度会让模型的回答更有创造性。 | 0.8 |
| spring.ai.ollama.embedding.repeat-penalty    | 设置惩罚重复的强度。较高的值（例如 1.5）会更强烈地惩罚重复，较低的值（例如 0.9）则更宽松。 | 1.1 |
| spring.ai.ollama.embedding.presence-penalty  | -                                                             | 0.0 |
| spring.ai.ollama.embedding.frequency-penalty | -                                                             | 0.0 |
| spring.ai.ollama.embedding.mirostat          | 启用 Mirostat 采样以控制困惑度（perplexity）。（默认：0，0 表示禁用，1 表示 Mirostat，2 表示 Mirostat 2.0） | 0 |
| spring.ai.ollama.embedding.mirostat-tau      | 控制输出在连贯性与多样性之间的平衡。较低的值会得到更聚焦、更连贯的文本。 | 5.0 |
| spring.ai.ollama.embedding.mirostat-eta      | 影响算法对生成文本反馈的响应速度。较低的学习率会导致调整更慢，较高的学习率会让算法响应更灵敏。 | 0.1 |
| spring.ai.ollama.embedding.penalize-newline  | -                                                             | true |
| spring.ai.ollama.embedding.stop              | 设置要使用的停止序列。遇到该模式时，LLM 会停止生成文本并返回。在 modelfile 中指定多个独立的 stop 参数即可设置多个停止模式。 | - |
| spring.ai.ollama.embedding.functions         | 函数名称列表，用于在单个提示词请求中为这些函数启用函数调用。这些名称对应的函数必须存在于 toolCallbacks 注册表中。 | - |

> **提示**：所有以 `spring.ai.ollama.embedding` 为前缀的属性，都可以在运行时通过在 `EmbeddingRequest` 调用中添加请求专属的[嵌入选项](#运行时选项-runtime-options)来覆盖。

## 运行时选项 (Runtime Options)

[OllamaEmbeddingOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-ollama/src/main/java/org/springframework/ai/ollama/api/OllamaEmbeddingOptions.java) 提供 Ollama 配置，例如要使用的模型、底层 GPU 与 CPU 调优等。

> **重要**：`OllamaOptions` 类已被废弃。对话模型请改用 `OllamaChatOptions`，嵌入模型请改用 `OllamaEmbeddingOptions`。新类提供类型安全、模型专属的配置选项。

默认选项也可以通过 `spring.ai.ollama.embedding` 属性配置。

在启动时，使用 `OllamaEmbeddingModel(OllamaApi ollamaApi, OllamaEmbeddingOptions options)` 配置所有嵌入请求所使用的默认选项。在运行时，你可以使用 `OllamaEmbeddingOptions` 实例作为 `EmbeddingRequest` 的一部分来覆盖默认选项。

例如，为某个特定请求覆盖默认模型名称：

```java
EmbeddingResponse embeddingResponse = embeddingModel.call(
    new EmbeddingRequest(List.of("Hello World", "World is big and salvation is near"),
        OllamaEmbeddingOptions.builder()
            .model("Different-Embedding-Model-Deployment-Name"))
            .truncates(false)
            .build());
```

## 自动拉取模型 (Auto-pulling Models)

当 Ollama 实例中没有某个模型时，Spring AI Ollama 可以自动拉取它。这一特性对开发与测试，以及把应用部署到新环境时尤其有用。

> **提示**：你也可以按名称拉取 Hugging Face 上数千个免费 [GGUF 模型](https://huggingface.co/models?library=gguf&sort=trending)中的任意一个。

拉取模型有三种策略：

* `always`（定义于 `PullModelStrategy.ALWAYS`）：总是拉取模型，即使它已经可用。适合确保你使用的是模型的最新版本。
* `when_missing`（定义于 `PullModelStrategy.WHEN_MISSING`）：仅在模型尚不可用时才拉取。这可能导致使用较旧版本的模型。
* `never`（定义于 `PullModelStrategy.NEVER`）：从不自动拉取模型。

> **小心**：由于下载模型可能造成延迟，不建议在生产环境使用自动拉取。请改为提前评估并预下载所需模型。

所有通过配置属性和默认选项定义的模型都可以在启动时自动拉取。你可以通过配置属性设置拉取策略、超时时间和最大重试次数：

```yaml
spring:
  ai:
    ollama:
      init:
        pull-model-strategy: always
        timeout: 60s
        max-retries: 1
```

> **小心**：在 Ollama 中所有指定模型可用之前，应用不会完成初始化。根据模型大小和网络连接速度，这可能显著拖慢应用启动时间。

你可以在启动时初始化额外的模型，这对运行时动态使用的模型很有用：

```yaml
spring:
  ai:
    ollama:
      init:
        pull-model-strategy: always
        embedding:
          additional-models:
            - mxbai-embed-large
            - nomic-embed-text
```

如果你只想把拉取策略应用于特定类型的模型，可以把嵌入模型排除在初始化任务之外：

```yaml
spring:
  ai:
    ollama:
      init:
        pull-model-strategy: always
        embedding:
          include: false
```

该配置会把拉取策略应用于除嵌入模型之外的所有模型。

## HuggingFace 模型 (HuggingFace Models)

Ollama 开箱即用即可访问所有 [GGUF Hugging Face](https://huggingface.co/models?library=gguf&sort=trending) 嵌入模型。你可以按名称拉取其中任意模型：`ollama pull hf.co/<username>/<model-repository>`，或者配置自动拉取策略：参见上文「自动拉取模型」一节。

```properties
spring.ai.ollama.embedding.model=hf.co/mixedbread-ai/mxbai-embed-large-v1
spring.ai.ollama.init.pull-model-strategy=always
```

- `spring.ai.ollama.embedding.model`：指定要使用的 [Hugging Face GGUF 模型](https://huggingface.co/models?library=gguf&sort=trending)。
- `spring.ai.ollama.init.pull-model-strategy=always`：（可选）在启动时启用自动拉取模型。生产环境中应预下载模型以避免延迟：`ollama pull hf.co/mixedbread-ai/mxbai-embed-large-v1`。

## 示例控制器 (Sample Controller)

这会创建一个 `EmbeddingModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用该 `EmbeddingModel` 实现。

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

如果你不使用 Spring Boot，可以手动配置 `OllamaEmbeddingModel`。为此，请在项目的 Maven `pom.xml` 或 Gradle `build.gradle` 构建文件中添加 `spring-ai-ollama` 依赖：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-ollama</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-ollama'
}
```

> **提示**：请参考[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到构建文件。

> **注意**：`spring-ai-ollama` 依赖同时也提供对 `OllamaChatModel` 的访问。关于 `OllamaChatModel` 的更多信息，请参阅 [[Java/Spring AI/Reference/Models/chat/027 Ollama|Ollama Chat Client]] 一节。

接下来，创建一个 `OllamaEmbeddingModel` 实例，并使用专用的 `chroma/all-minilm-l6-v2-f32` 嵌入模型计算两段输入文本的嵌入：

```java
var ollamaApi = OllamaApi.builder().build();

var embeddingModel = new OllamaEmbeddingModel(this.ollamaApi,
        OllamaEmbeddingOptions.builder()
			.model(OllamaModel.MISTRAL.id())
            .build());

EmbeddingResponse embeddingResponse = this.embeddingModel.call(
    new EmbeddingRequest(List.of("Hello World", "World is big and salvation is near"),
        OllamaEmbeddingOptions.builder()
            .model("chroma/all-minilm-l6-v2-f32"))
            .truncate(false)
            .build());
```

`OllamaEmbeddingOptions` 提供所有嵌入请求的配置信息。

## 相关笔记

- [[Java/Spring AI/Reference/Models/chat/027 Ollama|Ollama 对话模型]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|向量嵌入模型]]
- [[Java/Spring AI/Reference/108 Testcontainers|Testcontainers]]
