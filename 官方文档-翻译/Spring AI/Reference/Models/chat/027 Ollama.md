---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html
status: 已完成
---

# Ollama 对话模型 (Ollama Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **`OllamaChatModel` 基于消息部件构建消息**：thinking → `ReasoningPart`，content → `TextPart`，工具调用 → `ToolCallPart`；带推理部件的助手消息会带着思考内容发回 Ollama（此前不发回），思考模型在工具调用多轮之间可见此前推理。
> - 空的 thinking/content 不产生部件（带工具调用的响应前面不再有空文本部件）；推理改从 `getResult().getOutput().getReasoning()` 读取。
> - 流中 thinking/content 增量是带索引的局部部件，由 `MessageAggregator` 拼接；Ollama 整体发送的工具调用是完整部件；多个推理部件以换行拼接发回；带负载的推理（如其他提供商签名/加密）不发送给 Ollama。
> - **已弃用**：消息/生成元数据中的 `thinking` 条目。

借助 [Ollama](https://ollama.ai/)，你可以在本地运行各种大语言模型（LLM）并由其生成文本。
Spring AI 通过 `OllamaChatModel` API 支持 Ollama 的对话补全能力。

> **提示**：Ollama 也提供兼容 OpenAI API 的端点。[OpenAI API 兼容性](#openai-api-兼容性-openai-api-compatibility)一节说明了如何使用 [Spring AI OpenAI](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html) 客户端连接 Ollama 服务端。

## 前置条件 (Prerequisites)

你首先需要能访问一个 Ollama 实例。有几种可选方式，包括：

- 在本地机器上[下载并安装 Ollama](https://ollama.com/download)。
- 配置并通过 [Testcontainers](https://docs.spring.io/spring-ai/reference/api/testcontainers.html) 运行 Ollama。

你可以从 [Ollama 模型库](https://ollama.com/library)拉取想在应用中使用的模型：

```bash
ollama pull <model-name>
```

你也可以拉取 Hugging Face 上数千个免费的 [GGUF 模型](https://huggingface.co/models?library=gguf&sort=trending)中的任意一个：

```bash
ollama pull hf.co/<username>/<model-repository>
```

或者，你可以启用自动下载所需模型的选项：[自动拉取模型](#自动拉取模型-auto-pulling-models-auto-pulling-models)。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的构件名称发生了重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Ollama 对话集成提供 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 或 Gradle `build.gradle` 构建文件中：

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

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#_dependency_management)一节，将 Spring AI BOM 添加到你的构建文件中。

### 基础属性 (Base Properties)

前缀 `spring.ai.ollama` 是用于配置与 Ollama 连接的属性前缀。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.ollama.base-url` | Ollama API 服务端运行的基础 URL。 | `http://localhost:11434` |

以下是用于初始化 Ollama 集成以及[自动拉取模型](#自动拉取模型-auto-pulling-models-auto-pulling-models)的属性。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.ollama.init.pull-model-strategy` | 是否在启动时拉取模型以及如何拉取。 | `never` |
| `spring.ai.ollama.init.timeout` | 等待模型拉取的时长。 | `5m` |
| `spring.ai.ollama.init.max-retries` | 模型拉取操作的最大重试次数。 | `0` |
| `spring.ai.ollama.init.chat.include` | 在初始化任务中包含此类模型。 | `true` |
| `spring.ai.ollama.init.chat.additional-models` | 除通过默认属性配置的模型之外，要初始化的额外模型。 | `[]` |

### 对话属性 (Chat Properties)

> **注意**：对话自动配置的启用与禁用现在通过前缀为 `spring.ai.model.chat` 的顶层属性来配置。
>
> 要启用，设置 `spring.ai.model.chat=ollama`（默认即为启用）。
>
> 要禁用，设置 `spring.ai.model.chat=none`（或任何不与 ollama 匹配的值）。
>
> 此变更是为了支持多模型配置。

前缀 `spring.ai.ollama.chat` 是配置 Ollama 对话模型的属性前缀。
它包含 Ollama 请求（高级）参数，例如 `model`、`keep-alive` 和 `format`，以及 Ollama 模型的 `options` 属性。

以下是 Ollama 对话模型的高级请求参数：

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.ollama.chat.enabled`（已移除，不再有效） | 启用 Ollama 对话模型。 | true |
| `spring.ai.model.chat` | 启用 Ollama 对话模型。 | ollama |
| `spring.ai.ollama.chat.model` | 要使用的[受支持模型](https://github.com/ollama/ollama?tab=readme-ov-file#model-library)名称。 | mistral |
| `spring.ai.ollama.chat.format` | 返回响应时使用的格式。接受 `"json"`（任意 JSON 结构）或 JSON Schema 对象（强制的结构）。详情参见[结构化输出](#结构化输出-structured-outputs)。 | - |
| `spring.ai.ollama.chat.keep_alive` | 控制请求结束后模型在内存中保持加载的时长 | 5m |
| `spring.ai.ollama.chat.think` | 控制模型是否在给出最终答案之前输出其推理轨迹。 | - |

其余的 `options` 属性基于 [Ollama 有效参数与取值](https://github.com/ollama/ollama/blob/main/docs/modelfile.md#valid-parameters-and-values)与 [Ollama 类型定义](https://github.com/ollama/ollama/blob/main/api/types.go)。默认值基于 [Ollama 类型默认值](https://github.com/ollama/ollama/blob/b538dc3858014f94b099730a592751a5454cab0a/api/types.go#L364)。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.ollama.chat.numa` | 是否使用 NUMA。 | false |
| `spring.ai.ollama.chat.num-ctx` | 设置用于生成下一个 token 的上下文窗口大小。 | 2048 |
| `spring.ai.ollama.chat.num-batch` | 提示词处理的最大批大小。 | 512 |
| `spring.ai.ollama.chat.num-gpu` | 要发送到 GPU 的层数。在 macOS 上默认为 1 以启用 metal 支持，0 表示禁用。此处的 1 表示 NumGPU 应被动态设置 | -1 |
| `spring.ai.ollama.chat.main-gpu` | 在使用多 GPU 时，此选项控制哪个 GPU 用于计算不值得跨所有 GPU 拆分的小张量。所选 GPU 会使用略多的显存来存储用于临时结果的暂存缓冲区。 | 0 |
| `spring.ai.ollama.chat.low-vram` | - | false |
| `spring.ai.ollama.chat.f16-kv` | - | true |
| `spring.ai.ollama.chat.logits-all` | 返回所有 token 的 logits，而不只是最后一个 token 的。要让补全返回 logprobs，此项必须为 true。 | - |
| `spring.ai.ollama.chat.vocab-only` | 只加载词表，不加载权重。 | - |
| `spring.ai.ollama.chat.use-mmap` | 默认情况下，模型会被映射到内存中，这样系统可以按需只加载模型必要的部分。但如果模型大于你的总内存，或者系统可用内存偏低，使用 mmap 可能会增加换页（pageout）风险，从而负面影响性能。禁用 mmap 会导致加载时间变慢，但如果你没有使用 mlock，可能会减少换页。注意，如果模型大于总内存，关闭 mmap 会完全阻止模型加载。 | null |
| `spring.ai.ollama.chat.use-mlock` | 将模型锁定在内存中，防止它在内存映射时被换出。这可以提高性能，但需要更多内存来运行、并且可能在模型载入内存时拖慢加载时间，从而牺牲内存映射的部分优势。 | false |
| `spring.ai.ollama.chat.num-thread` | 设置计算期间使用的线程数。默认情况下，Ollama 会自动检测以获得最佳性能。建议将该值设置为系统拥有的物理 CPU 核数（而不是逻辑核数）。0 = 由运行时决定 | 0 |
| `spring.ai.ollama.chat.num-keep` | - | 4 |
| `spring.ai.ollama.chat.seed` | 设置生成时使用的随机数种子。将其设为特定数字可使模型对同一提示词生成相同文本。 | -1 |
| `spring.ai.ollama.chat.num-predict` | 生成文本时要预测的最大 token 数。（-1 = 无限生成，-2 = 填充上下文） | -1 |
| `spring.ai.ollama.chat.top-k` | 降低生成无意义内容的概率。较高的值（例如 100）会带来更多样的答案，较低的值（例如 10）会更保守。 | 40 |
| `spring.ai.ollama.chat.top-p` | 与 top-k 配合使用。较高的值（例如 0.95）会产生更多样的文本，较低的值（例如 0.5）会生成更聚焦、更保守的文本。 | 0.9 |
| `spring.ai.ollama.chat.min-p` | top_p 的替代方案，旨在保证质量与多样性之间的平衡。参数 p 表示相对于最可能 token 的概率，某个 token 被考虑所需的最小概率。例如 p=0.05 且最可能 token 的概率为 0.9 时，值小于 0.045 的 logits 会被过滤掉。 | 0.0 |
| `spring.ai.ollama.chat.tfs-z` | 无尾采样（tail-free sampling）用于降低输出中较小概率 token 的影响。较高的值（例如 2.0）会进一步降低其影响，值为 1.0 时禁用该设置。 | 1.0 |
| `spring.ai.ollama.chat.typical-p` | - | 1.0 |
| `spring.ai.ollama.chat.repeat-last-n` | 设置模型回溯多远以防止重复。（默认：64，0 = 禁用，-1 = num_ctx） | 64 |
| `spring.ai.ollama.chat.temperature` | 模型的温度。提高温度会让模型回答得更有创造性。 | 0.8 |
| `spring.ai.ollama.chat.repeat-penalty` | 设置对重复的惩罚强度。较高的值（例如 1.5）会更严格地惩罚重复，较低的值（例如 0.9）会更宽松。 | 1.1 |
| `spring.ai.ollama.chat.presence-penalty` | - | 0.0 |
| `spring.ai.ollama.chat.frequency-penalty` | - | 0.0 |
| `spring.ai.ollama.chat.mirostat` | 启用 Mirostat 采样以控制困惑度（perplexity）。（默认：0，0 = 禁用，1 = Mirostat，2 = Mirostat 2.0） | 0 |
| `spring.ai.ollama.chat.mirostat-tau` | 控制输出连贯性与多样性之间的平衡。较低的值会得到更聚焦、更连贯的文本。 | 5.0 |
| `spring.ai.ollama.chat.mirostat-eta` | 影响算法对生成文本反馈的响应速度。较低的学习率会导致调整更慢，较高的学习率会让算法响应更快。 | 0.1 |
| `spring.ai.ollama.chat.penalize-newline` | - | true |
| `spring.ai.ollama.chat.stop` | 设置要使用的停止序列。遇到该模式时，LLM 会停止生成文本并返回。可以在 modelfile 中通过指定多个独立的 stop 参数来设置多个停止模式。 | - |
| `spring.ai.ollama.chat.tool-callbacks` | 要向 ChatModel 注册的工具回调。 | - |

> **提示**：所有以 `spring.ai.ollama.chat` 为前缀的属性都可以在运行时通过在 `Prompt` 调用中添加请求专属的[对话选项](#运行时选项-runtime-options-chat-options)来覆盖。

## 运行时选项 (Runtime Options)

[OllamaChatOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-ollama/src/main/java/org/springframework/ai/ollama/api/OllamaChatOptions.java) 类提供模型配置，例如要使用的模型、温度、思考模式等。

> **重要**：`OllamaOptions` 类已被废弃。对话模型请改用 `OllamaChatOptions`，向量嵌入模型请改用 `OllamaEmbeddingOptions`。新类提供类型安全、模型专属的配置选项。

在启动时，可以通过 `OllamaChatModel(api, options)` 构造函数或 `spring.ai.ollama.chat.*` 属性配置默认选项。

在运行时，你可以通过向 `Prompt` 调用添加新的、请求专属的选项来覆盖默认选项。
例如，为某个特定请求覆盖默认模型和温度：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Generate the names of 5 famous pirates.",
        OllamaChatOptions.builder()
            .model(OllamaModel.LLAMA3_1)
            .temperature(0.4)
            .build()
    ));
```

> **提示**：除了模型专属的 [OllamaChatOptions](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-ollama/src/main/java/org/springframework/ai/ollama/api/OllamaChatOptions.java) 之外，你还可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 自动拉取模型 (Auto-pulling Models)

当 Ollama 实例中没有可用模型时，Spring AI Ollama 可以自动拉取模型。
该特性在开发与测试以及将应用部署到新环境时特别有用。

> **提示**：你也可以按名称拉取 Hugging Face 上数千个免费的 [GGUF 模型](https://huggingface.co/models?library=gguf&sort=trending)中的任意一个。

拉取模型有三种策略：

- `always`（定义于 `PullModelStrategy.ALWAYS`）：总是拉取模型，即使它已经可用。适合确保你使用最新版本的模型。
- `when_missing`（定义于 `PullModelStrategy.WHEN_MISSING`）：仅在模型尚不可用时才拉取。这可能导致使用较旧版本的模型。
- `never`（定义于 `PullModelStrategy.NEVER`）：从不自动拉取模型。

> **小心**：由于下载模型可能带来延迟，不建议在生产环境中使用自动拉取。建议改为提前评估并预先下载所需模型。

通过配置属性和默认选项定义的所有模型都可以在启动时自动拉取。
你可以使用配置属性来配置拉取策略、超时和最大重试次数：

```yaml
spring:
  ai:
    ollama:
      init:
        pull-model-strategy: always
        timeout: 60s
        max-retries: 1
```

> **小心**：在 Ollama 中所有指定模型都可用之前，应用不会完成初始化。取决于模型大小和网络连接速度，这可能显著拖慢应用的启动时间。

你可以在启动时初始化额外的模型，这对运行时动态使用的模型很有用：

```yaml
spring:
  ai:
    ollama:
      init:
        pull-model-strategy: always
        chat:
          additional-models:
            - llama3.2
            - qwen2.5
```

如果你只想对特定类型的模型应用拉取策略，可以从初始化任务中排除对话模型：

```yaml
spring:
  ai:
    ollama:
      init:
        pull-model-strategy: always
        chat:
          include: false
```

该配置将对除对话模型之外的所有模型应用拉取策略。

## 工具调用 (Tool Calling)

`OllamaChatModel` 支持工具调用。模型可以请求执行工具，但自身并不运行工具 —— 由 Spring AI 负责执行。

> **提示**：使用工具调用需要 Ollama 0.2.8 或更高版本，在流式模式下使用则需要 Ollama 0.4.6 或更高版本。

对大多数应用而言，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor` —— 参见 [[065 Tool Calling|工具调用]]。若需要自行驱动循环的底层控制方式，请参见 [[068 ChatModel Tool Calling|ChatModel 工具调用]]。

## 思考模式（推理） (Thinking Mode (Reasoning))

Ollama 为推理模型支持思考模式，这类模型可以在给出最终答案之前输出其内部推理过程。该特性适用于 Qwen3、DeepSeek-v3.1、DeepSeek R1 和 GPT-OSS 等模型。

> **提示**：思考模式有助于你理解模型的推理过程，并且可以改善复杂问题的回答质量。

> **重要**：**默认行为（Ollama 0.12+）**：具备思考能力的模型（例如 `qwen3:*-thinking`、`deepseek-r1`、`deepseek-v3.1`）在未显式设置 think 选项时**默认自动启用思考**。标准模型（例如 `qwen2.5:*`、`llama3.2`）默认不启用思考。要显式控制该行为，请使用 `.enableThinking()` 或 `.disableThinking()`。

### 启用思考模式 (Enabling Thinking Mode)

大多数模型（Qwen3、DeepSeek-v3.1、DeepSeek R1）支持简单的布尔式启用/禁用：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "How many letter 'r' are in the word 'strawberry'?",
        OllamaChatOptions.builder()
            .model("qwen3")
            .enableThinking()
            .build()
    ));

// Access the thinking process
String thinking = response.getResult().getMetadata().get("thinking");
String answer = response.getResult().getOutput().getText();
```

你也可以显式禁用思考：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "What is 2+2?",
        OllamaChatOptions.builder()
            .model("deepseek-r1")
            .disableThinking()
            .build()
    ));
```

### 思考层级（仅 GPT-OSS） (Thinking Levels (GPT-OSS Only))

GPT-OSS 模型要求使用显式的思考层级，而非布尔值：

```java
// Low thinking level
ChatResponse response = chatModel.call(
    new Prompt(
        "Generate a short headline",
        OllamaChatOptions.builder()
            .model("gpt-oss")
            .thinkLow()
            .build()
    ));

// Medium thinking level
ChatResponse response = chatModel.call(
    new Prompt(
        "Analyze this dataset",
        OllamaChatOptions.builder()
            .model("gpt-oss")
            .thinkMedium()
            .build()
    ));

// High thinking level
ChatResponse response = chatModel.call(
    new Prompt(
        "Solve this complex problem",
        OllamaChatOptions.builder()
            .model("gpt-oss")
            .thinkHigh()
            .build()
    ));
```

### 访问思考内容 (Accessing Thinking Content)

思考内容可在响应元数据中获取：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Calculate 17 × 23",
        OllamaChatOptions.builder()
            .model("deepseek-r1")
            .enableThinking()
            .build()
    ));

// Get the reasoning process
String thinking = response.getResult().getMetadata().get("thinking");
System.out.println("Reasoning: " + thinking);
// Output: "17 × 20 = 340, 17 × 3 = 51, 340 + 51 = 391"

// Get the final answer
String answer = response.getResult().getOutput().getText();
System.out.println("Answer: " + answer);
// Output: "The answer is 391"
```

### 流式思考 (Streaming with Thinking)

思考模式同样适用于流式响应：

```java
Flux<ChatResponse> stream = chatModel.stream(
    new Prompt(
        "Explain quantum entanglement",
        OllamaChatOptions.builder()
            .model("qwen3")
            .enableThinking()
            .build()
    ));

stream.subscribe(response -> {
    String thinking = response.getResult().getMetadata().get("thinking");
    String content = response.getResult().getOutput().getText();

    if (thinking != null && !thinking.isEmpty()) {
        System.out.println("[Thinking] " + thinking);
    }
    if (content != null && !content.isEmpty()) {
        System.out.println("[Response] " + content);
    }
});
```

> **注意**：当思考被禁用或未设置时，`thinking` 元数据字段将为 null 或为空。

## 多模态 (Multimodal)

多模态（Multimodality）指模型同时理解并处理来自多种来源（包括文本、图像、音频及其他数据格式）信息的能力。

Ollama 中支持多模态的部分模型有 [LLaVA](https://ollama.com/library/llava) 和 [BakLLaVA](https://ollama.com/library/bakllava)（参见[完整列表](https://ollama.com/search?c=vision)）。
更多细节请参阅 [LLaVA：大型语言与视觉助手](https://llava-vl.github.io/)。

Ollama 的 [Message API](https://github.com/ollama/ollama/blob/main/docs/api.md#parameters-1) 提供 "images" 参数，用于在消息中附带一组 base64 编码的图像。

Spring AI 的 [Message](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/messages/Message.java) 接口通过引入 [Media](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-commons/src/main/java/org/springframework/ai/content/Media.java) 类型来支持多模态 AI 模型。
该类型封装了消息中媒体附件的数据与细节，使用 Spring 的 `org.springframework.util.MimeType` 以及用于原始媒体数据的 `org.springframework.core.io.Resource`。

下面是一段摘自 [OllamaChatModelMultimodalIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-ollama/src/test/java/org/springframework/ai/ollama/OllamaChatModelMultimodalIT.java) 的简明代码示例，展示用户文本与图像的融合。

```java
var imageResource = new ClassPathResource("/multimodal.test.png");

var userMessage = new UserMessage("Explain what do you see on this picture?",
        new Media(MimeTypeUtils.IMAGE_PNG, this.imageResource));

ChatResponse response = chatModel.call(new Prompt(this.userMessage,
        OllamaChatOptions.builder().model(OllamaModel.LLAVA)).build());
```

该示例展示了一个模型以 `multimodal.test.png` 图像为输入：

![多模态测试图像](https://docs.spring.io/spring-ai/reference/_images/multimodal.test.png)

以及文本消息 "Explain what do you see on this picture?"，并生成如下响应：

```none
The image shows a small metal basket filled with ripe bananas and red apples. The basket is placed on a surface,
which appears to be a table or countertop, as there's a hint of what seems like a kitchen cabinet or drawer in
the background. There's also a gold-colored ring visible behind the basket, which could indicate that this
photo was taken in an area with metallic decorations or fixtures. The overall setting suggests a home environment
where fruits are being displayed, possibly for convenience or aesthetic purposes.
```

## 结构化输出 (Structured Outputs)

Ollama 提供自定义的[结构化输出](https://ollama.com/blog/structured-outputs) API，可确保你的模型生成的响应严格符合你提供的 `JSON Schema`。
除了 Spring AI 已有的模型无关的[结构化输出](https://docs.spring.io/spring-ai/reference/api/structured-output.html)之外，这些 API 还提供更强的控制力与精度。

### 结构化输出的两种模式 (Two Modes for Structured Output)

Ollama 通过 `format` 参数支持两种不同的结构化输出模式：

1. **简单 "json" 格式**：指示 Ollama 返回任意合法的 JSON 结构（模式不可预测）
2. **JSON Schema 格式**：指示 Ollama 返回符合特定 schema 的 JSON（结构可预测）

#### 简单 "json" 格式 (Simple "json" Format)

当你需要 JSON 输出但不需要特定结构时使用此模式：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "List 3 countries in Europe",
        OllamaChatOptions.builder()
            .model("llama3.2")
            .format("json")  // Any valid JSON
            .build()
    ));
```

模型可以返回它选择的任意 JSON 结构：

```json
["France", "Germany", "Italy"]
// or
{"countries": ["France", "Germany", "Italy"]}
// or
{"data": {"european_countries": ["France", "Germany", "Italy"]}}
```

#### JSON Schema 格式（推荐用于生产） (JSON Schema Format (Recommended for Production))

当你需要保证可预测的结构时使用此模式：

```java
String jsonSchema = """
{
    "type": "object",
    "properties": {
        "countries": {
            "type": "array",
            "items": { "type": "string" }
        }
    },
    "required": ["countries"]
}
""";

ChatResponse response = chatModel.call(
    new Prompt(
        "List 3 countries in Europe",
        OllamaChatOptions.builder()
            .model("llama3.2")
            .outputSchema(jsonSchema)  // Enforced schema
            .build()
    ));
```

模型**必须**返回这个确切的结构：

```json
{"countries": ["France", "Germany", "Italy"]}
```

### 配置 (Configuration)

Spring AI 允许你通过 `OllamaChatOptions` builder 以编程方式配置响应格式。

#### 使用对话选项 builder 配合 JSON Schema (Using the Chat Options Builder with JSON Schema)

你可以通过 `OllamaChatOptions` builder 以编程方式设置响应格式：

```java
String jsonSchema = """
        {
            "type": "object",
            "properties": {
                "steps": {
                    "type": "array",
                    "items": {
                        "type": "object",
                        "properties": {
                            "explanation": { "type": "string" },
                            "output": { "type": "string" }
                        },
                        "required": ["explanation", "output"],
                        "additionalProperties": false
                    }
                },
                "final_answer": { "type": "string" }
            },
            "required": ["steps", "final_answer"],
            "additionalProperties": false
        }
        """;

Prompt prompt = new Prompt("how can I solve 8x + 7 = -23",
        OllamaChatOptions.builder()
            .model(OllamaModel.LLAMA3_2.getName())
            .outputSchema(jsonSchema)  // Pass JSON Schema as string
            .build());

ChatResponse response = this.ollamaChatModel.call(this.prompt);
```

#### 与 BeanOutputConverter 工具集成 (Integrating with BeanOutputConverter Utilities)

你可以利用已有的 [BeanOutputConverter](https://docs.spring.io/spring-ai/reference/api/structured-output/converters.html#_bean_output_converter) 工具，从领域对象自动生成 JSON Schema，之后再将会结构化响应转换成领域专属实例：

```java
record MathReasoning(
    @JsonProperty(required = true, value = "steps") Steps steps,
    @JsonProperty(required = true, value = "final_answer") String finalAnswer) {

    record Steps(
        @JsonProperty(required = true, value = "items") Items[] items) {

        record Items(
            @JsonProperty(required = true, value = "explanation") String explanation,
            @JsonProperty(required = true, value = "output") String output) {
        }
    }
}

var outputConverter = new BeanOutputConverter<>(MathReasoning.class);

Prompt prompt = new Prompt("how can I solve 8x + 7 = -23",
        OllamaChatOptions.builder()
            .model(OllamaModel.LLAMA3_2.getName())
            .outputSchema(outputConverter.getJsonSchema())  // Get JSON Schema as string
            .build());

ChatResponse response = this.ollamaChatModel.call(this.prompt);
String content = this.response.getResult().getOutput().getText();

MathReasoning mathReasoning = this.outputConverter.convert(this.content);
```

> **注意**：请确保使用 `@JsonProperty(required = true,...)` 注解来生成能准确把字段标记为 `required` 的 schema。虽然对 JSON Schema 而言这是可选的，但为了让结构化响应正确工作，建议这样做。

### API 方法：`.format()` 与 `.outputSchema()` (API Methods: `.format()` vs `.outputSchema()`)

Spring AI 提供两种方法来配置结构化输出：

| 方法 | 使用场景 | 示例 |
| --- | --- | --- |
| `.format("json")` | 简单 JSON 模式 - 任意结构 | `.format("json")` |
| `.outputSchema(jsonSchemaString)` | JSON Schema 模式 - 强制结构 | `.outputSchema("{\"type\":\"object\",...}")` |
| `.format(mapObject)` | JSON Schema 模式 - 替代 API | `.format(new JsonMapper().readValue(schema, Map.class))` |

> **提示**：大多数用例中，需要 JSON Schema 校验时使用 `.outputSchema(jsonSchemaString)`，只需简单 JSON 输出时使用 `.format("json")`。`.format(Map)` 方式同样受支持，但需要手动进行 JSON 解析。

## OpenAI API 兼容性 (OpenAI API Compatibility)

Ollama 兼容 OpenAI API，你可以使用 [Spring AI OpenAI](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html) 客户端与 Ollama 通信并使用工具。
为此，你需要将 OpenAI 的基础 URL 配置为你的 Ollama 实例：`spring.ai.openai.chat.base-url=http://localhost:11434/v1`，并选择一个提供的 Ollama 模型：`spring.ai.openai.chat.model=mistral`。

> **提示**：在使用 OpenAI 客户端对接 Ollama 时，你可以通过 [`extraBody` 选项](https://docs.spring.io/spring-ai/reference/api/chat/openai-chat.html#openai-compatible-servers)传入 Ollama 专属参数（例如 `top_k`、`repeat_penalty`、`num_predict`）。这样你就可以在使用 OpenAI 客户端的同时利用 Ollama 的完整能力。

![Ollama OpenAI API 兼容性](https://docs.spring.io/spring-ai/reference/_images/spring-ai-ollama-over-openai.jpg)

### 通过 OpenAI 兼容性获取推理内容 (Reasoning Content via OpenAI Compatibility)

Ollama 的 OpenAI 兼容端点支持具备思考能力的模型（例如 `qwen3:*-thinking`、`deepseek-r1`、`deepseek-v3.1`）使用 `reasoning_content` 字段。
在使用 Spring AI OpenAI 客户端对接 Ollama 时，模型的推理过程会被自动捕获，并可通过响应元数据获取。

> **注意**：这是上文[思考模式（推理）](#思考模式推理-thinking-mode-reasoning)中所述的 Ollama 原生思考模式 API 的替代方案。两种方式都能用于 Ollama 的思考模型，但 OpenAI 兼容端点使用 `reasoning_content` 字段名，而不是 `thinking`。

以下是通过 OpenAI 客户端访问 Ollama 推理内容的示例：

```java
// Configure Spring AI OpenAI client to point to Ollama
@Configuration
class OllamaConfig {
    @Bean
    OpenAiChatModel ollamaChatModel() {
        return OpenAiChatModel.builder()
            .options(OpenAiChatOptions.builder()
                .baseUrl("http://localhost:11434/v1")
                .apiKey("ollama")
                .model("deepseek-r1")  // or qwen3, deepseek-v3.1, etc.
                .build())
            .build();
    }
}

// Use the model with thinking-capable models
ChatResponse response = chatModel.call(
    new Prompt("How many letter 'r' are in the word 'strawberry'?"));

// Access the reasoning process from metadata
String reasoning = response.getResult().getMetadata().get("reasoningContent");
if (reasoning != null && !reasoning.isEmpty()) {
    System.out.println("Model's reasoning process:");
    System.out.println(reasoning);
}

// Get the final answer
String answer = response.getResult().getOutput().getText();
System.out.println("Answer: " + answer);
```

> **提示**：通过 OpenAI 兼容端点访问时，Ollama（0.12+）中具备思考能力的模型会自动启用思考模式。推理内容会被自动捕获，无需额外配置。

关于通过 Spring AI OpenAI 使用 Ollama 的示例，请查看 [OllamaWithOpenAiChatModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/chat/proxy/OllamaWithOpenAiChatModelIT.java) 测试。

## HuggingFace 模型 (HuggingFace Models)

Ollama 可以开箱即用地访问所有 [GGUF Hugging Face](https://huggingface.co/models?library=gguf&sort=trending) 对话模型。
你可以按名称拉取其中任意模型：`ollama pull hf.co/<username>/<model-repository>`，或配置自动拉取策略：[自动拉取模型](#自动拉取模型-auto-pulling-models-auto-pulling-models)：

```properties
spring.ai.ollama.chat.model=hf.co/bartowski/gemma-2-2b-it-GGUF
spring.ai.ollama.init.pull-model-strategy=always
```

- `spring.ai.ollama.chat.model`：指定要使用的 [Hugging Face GGUF 模型](https://huggingface.co/models?library=gguf&sort=trending)。
- `spring.ai.ollama.init.pull-model-strategy=always`：（可选）启用启动时自动拉取模型。
  生产环境中应当预先下载模型以避免延迟：`ollama pull hf.co/bartowski/gemma-2-2b-it-GGUF`。

## 示例控制器 (Sample Controller)

用 [Spring Initializr](https://start.spring.io/) 创建一个新的 Spring Boot 项目，并将 `spring-ai-starter-model-ollama` 添加到你的 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加 `application.yaml` 文件，以启用并配置 Ollama 对话模型：

```yaml
spring:
  ai:
    ollama:
      base-url: http://localhost:11434
      chat:
        options:
          model: mistral
          temperature: 0.7
```

> **提示**：将 `base-url` 替换为你的 Ollama 服务端 URL。

这会创建一个可以注入到你的类中的 `OllamaChatModel` 实现。
下面是一个简单的 `@RestController` 类示例，它使用对话模型进行文本生成。

```java
@RestController
public class ChatController {

    private final OllamaChatModel chatModel;

    @Autowired
    public ChatController(OllamaChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/ai/generate")
    public Map<String,String> generate(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        return Map.of("generation", this.chatModel.call(message));
    }

    @GetMapping("/ai/generateStream")
	public Flux<ChatResponse> generateStream(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        Prompt prompt = new Prompt(new UserMessage(message));
        return this.chatModel.stream(prompt);
    }

}
```

## 手动配置 (Manual Configuration)

如果你不想使用 Spring Boot 自动配置，可以在应用中手动配置 `OllamaChatModel`。
[OllamaChatModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-ollama/src/main/java/org/springframework/ai/ollama/OllamaChatModel.java) 实现了 `ChatModel` 与 `StreamingChatModel`，并使用[底层 API](#底层-ollamaapi-客户端-low-level-ollamaapi-client-low-level-api)连接 Ollama 服务。

要使用它，请将 `spring-ai-ollama` 依赖添加到项目的 Maven `pom.xml` 或 Gradle `build.gradle` 构建文件中：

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

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#_dependency_management)一节，将 Spring AI BOM 添加到你的构建文件中。

> **提示**：`spring-ai-ollama` 依赖同时还提供对 `OllamaEmbeddingModel` 的访问。关于 `OllamaEmbeddingModel` 的更多信息请参阅 [Ollama 嵌入模型](https://docs.spring.io/spring-ai/reference/api/embeddings/ollama-embeddings.html)一节。

接下来，创建一个 `OllamaChatModel` 实例并用它发送文本生成请求：

```java
var ollamaApi = OllamaApi.builder().build();

var chatModel = OllamaChatModel.builder()
                    .ollamaApi(ollamaApi)
                    .options(
                        OllamaChatOptions.builder()
                            .model(OllamaModel.MISTRAL)
                            .temperature(0.9)
                            .build())
                    .build();

ChatResponse response = this.chatModel.call(
    new Prompt("Generate the names of 5 famous pirates."));

// Or with streaming responses
Flux<ChatResponse> response = this.chatModel.stream(
    new Prompt("Generate the names of 5 famous pirates."));
```

`OllamaChatOptions` 为所有对话请求提供配置信息。

## 底层 OllamaApi 客户端 (Low-level OllamaApi Client)

[OllamaApi](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-ollama/src/main/java/org/springframework/ai/ollama/api/OllamaApi.java) 为 Ollama 对话补全 API 提供轻量级 Java 客户端（[Ollama Chat Completion API](https://github.com/ollama/ollama/blob/main/docs/api.md#generate-a-chat-completion)）。

下面的类图展示了 `OllamaApi` 的对话接口与构建模块：

![OllamaApi 对话补全 API 示意图](https://docs.spring.io/spring-ai/reference/_images/ollama-chat-completion-api.jpg)

> **注意**：`OllamaApi` 是底层 API，不建议直接使用。请改用 `OllamaChatModel`。

下面是一段简单代码片段，展示如何以编程方式使用该 API：

```java
OllamaApi ollamaApi = new OllamaApi("YOUR_HOST:YOUR_PORT");

// Sync request
var request = ChatRequest.builder("orca-mini")
    .stream(false) // not streaming
    .messages(List.of(
            Message.builder(Role.SYSTEM)
                .content("You are a geography teacher. You are talking to a student.")
                .build(),
            Message.builder(Role.USER)
                .content("What is the capital of Bulgaria and what is the size? "
                        + "What is the national anthem?")
                .build()))
    .options(OllamaChatOptions.builder().temperature(0.9).build())
    .build();

ChatResponse response = this.ollamaApi.chat(this.request);

// Streaming request
var request2 = ChatRequest.builder("orca-mini")
    .ttream(true) // streaming
    .messages(List.of(Message.builder(Role.USER)
        .content("What is the capital of Bulgaria and what is the size? " + "What is the national anthem?")
        .build()))
    .options(OllamaChatOptions.builder().temperature(0.9).build().toMap())
    .build();

Flux<ChatResponse> streamingResponse = this.ollamaApi.streamingChat(this.request2);
```

## 相关笔记

- [[030 OpenAI]]
- [[040 Ollama]]
- [[012 Output Converters]]
- [[065 Tool Calling]]
- [[108 Testcontainers]]
