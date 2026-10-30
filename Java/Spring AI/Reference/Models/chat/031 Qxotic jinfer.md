---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/jinfer-chat.html
status: 已完成
---

# Qxotic jinfer 对话模型 (Qxotic jinfer Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/jinfer-chat.html（Spring AI 2.0.2 Reference）

[jinfer](https://qxotic.ai/jinfer)（"JVM inference"）是 [Qxotic AI](https://qxotic.ai) 项目提供的一个纯 JVM 推理引擎。
它在你应用的 JVM 内部运行 GGUF 模型。
它不使用独立的推理服务端、Docker 容器、Python 运行时、ONNX 运行时，也不发起 HTTP 调用。
模型在首次使用时从 Hugging Face 下载并缓存在本地。
此后，推理完全在你的机器上运行。

Spring AI 应用通过 `JinferChatModel` 使用 jinfer，该实现实现了 Spring AI 的 `ChatModel` 与 `StreamingChatModel` 接口。

> **注意**：jinfer 的 Spring AI 集成是由 Qxotic AI 项目维护的外部模块，不属于 Spring AI 仓库。其构件以 `com.qxotic` group 发布到 Maven Central。最新细节请参阅 [jinfer Spring AI README](https://github.com/qxoticai/qxotic/tree/main/jinfer/jinfer-spring-ai)。

## 前置条件 (Prerequisites)

- **Java 25 或更高版本。** jinfer 使用 Foreign Function & Memory API 以及孵化中的 Vector API。
- **JVM 参数。** 每个运行 jinfer 的 JVM 都需要以下选项：

```text
--add-modules jdk.incubator.vector --enable-native-access=ALL-UNNAMED
```

- **Spring Boot 4.1 与 Spring AI 2.0。** jinfer `0.3.1` 是针对 Spring Boot `4.1.1` 与 Spring AI `2.0.1` 构建并测试的。

不需要 API key 或外部服务。

### 支持的模型系列 (Supported Model Families)

jinfer 加载 GGUF 检查点。每个模型架构都是独立的构件，`jinfer-models-all` 则打包了全部架构。
这些构件只包含架构代码，不含模型权重。

| 系列 | 能力 | 构件 |
| --- | --- | --- |
| Google Gemma 4 | 对话、视觉（图像与视频）、音频、投机解码（MTP） | `jinfer-gemma4` |
| Liquid AI LFM 2.5 | 对话、视觉、向量嵌入、重排序 | `jinfer-lfm2` |
| Alibaba Qwen 3.5+ | 对话、视觉、投机解码（MTP） | `jinfer-qwen35` |
| Alibaba Qwen 3 | 向量嵌入、重排序 | `jinfer-qwen3` |
| OpenAI gpt-oss | 对话 | `jinfer-gptoss` |
| Meta Llama 3+、IBM Granite 4.1+、Mistral Ministral 3、Hugging Face SmolLM3、OpenBMB MiniCPM5 | 对话 | `jinfer-llama` |
| NVIDIA Nemotron-H | 对话 | `jinfer-nemotronh` |
| Poolside Laguna XS 2.1 | 对话 | `jinfer-laguna` |
| JetBrains Mellum 2 | 对话 | `jinfer-mellum` |
| inclusionAI Ling 3 | 对话 | `jinfer-bailingmoe3` |

支持的量化格式有 `Q4_0`、`Q4_1`、`Q5_0`、`Q5_1`、`Q4_K`、`Q5_K`、`Q6_K`、`Q8_0`、`MXFP4`、`NVFP4`、`Q1_0`、`TQ1_0` 和 `TQ2_0`，以及稠密的 `F32`、`F16` 和 `BF16` 格式。
jinfer 推荐使用 `Q8_0`，以在质量与速度之间取得平衡。

### 模型引用 (Model References)

模型既可以配置为本地 `.gguf` 路径，也可以配置为模型引用：

```text
[provider.com/]owner/repository[@revision][/path][:quant]
```

例如：

- `LiquidAI/LFM2.5-1.2B-Instruct-GGUF:Q8_0` 从 Hugging Face 仓库中选择 `Q8_0` 文件。
- `unsloth/gemma-4-E2B-it-GGUF/mmproj-F32.gguf` 选择仓库中的某个具体文件。
- `modelscope.cn/Qwen/Qwen3-0.6B-GGUF:Q8_0` 从另一个提供商处选择文件。

远程引用会在应用上下文启动时被解析，并在尚未缓存时下载。
因此模型名称中的拼写错误会在启动时失败，而不是在第一次请求时才失败。
下载的模型会缓存在 `~/Library/Caches/jinfer`（macOS）、`~/.cache/jinfer`（Linux）或 `%LOCALAPPDATA%\jinfer`（Windows）。

| 环境变量 | 说明 |
| --- | --- |
| `JINFER_MODELS` | 覆盖模型缓存目录。 |
| `JINFER_OFFLINE=1` | 只使用已缓存的模型，绝不下载。 |

## 自动配置 (Auto-configuration)

jinfer 的 Spring Boot 启动器为对话、向量嵌入、重排序、文本转语音与语音转写模型提供自动配置。
引入 Spring AI 与 jinfer 的 BOM，然后添加启动器以及至少一个模型系列：

**Maven**

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>2.0.1</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
        <dependency>
            <groupId>com.qxotic</groupId>
            <artifactId>jinfer-bom</artifactId>
            <version>0.3.1</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>com.qxotic</groupId>
        <artifactId>jinfer-spring-ai-spring-boot-starter</artifactId>
    </dependency>
    <!-- or a single family, e.g. jinfer-lfm2, jinfer-qwen35, jinfer-gemma4 -->
    <dependency>
        <groupId>com.qxotic</groupId>
        <artifactId>jinfer-models-all</artifactId>
    </dependency>
</dependencies>
```

**Gradle**

```groovy
dependencies {
    implementation platform('org.springframework.ai:spring-ai-bom:2.0.1')
    implementation platform('com.qxotic:jinfer-bom:0.3.1')
    implementation 'com.qxotic:jinfer-spring-ai-spring-boot-starter'
    implementation 'com.qxotic:jinfer-models-all'
}
```

该启动器还会引入 `spring-ai-client-chat`、`spring-ai-rag`，以及 `ChatClient.Builder`、工具调用和 `ChatMemory` 的自动配置。

> **提示**：对于从 [start.spring.io](https://start.spring.io) 生成的 Spring Boot 项目，请选择 Java 25，并且不要添加 Spring AI 模型启动器。jinfer 并未列在那里，因此你需要手动添加上述依赖。

### 可选的矩阵乘法后端 (Optional Matrix-Multiplication Backends)

两个可选的运行时构件可以加速推理：

- `jam-native` 提供手工调优的原生 SIMD 内核。
- `jam-vector` 提供基于 Vector API 的纯 Java 实现。

```xml
<dependency>
    <groupId>com.qxotic</groupId>
    <artifactId>jam-native</artifactId>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>com.qxotic</groupId>
    <artifactId>jam-vector</artifactId>
    <scope>runtime</scope>
</dependency>
```

当两者都存在时，jinfer 使用原生后端，并回退到 Vector API 实现。
两者都不存在时，它使用自身内建的内核。

### JVM 选项 (JVM Options)

把 jinfer 的 JVM 参数传给 `spring-boot:run`。
同时关闭优化启动（optimized launch），因为它会限制 JIT 编译器并明显拖慢推理：

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <optimizedLaunch>false</optimizedLaunch>
        <jvmArguments>--add-modules jdk.incubator.vector --enable-native-access=ALL-UNNAMED</jvmArguments>
    </configuration>
</plugin>
```

请把同样的参数传给 `java -jar`、传给测试用的 `maven-surefire-plugin` `<argLine>`，以及你的 IDE 运行配置。

### 对话属性 (Chat Properties)

> **注意**：对话自动配置在以下两种情况下均会启用：
>
> - 设置了 `spring.ai.model.chat=jinfer`。此时缺少 `spring.ai.jinfer.chat.model` 会被报告为启动错误。
> - 根本没有设置 `spring.ai.model.chat`，而设置了 `spring.ai.jinfer.chat.model`。
>
> 要禁用它，请将 `spring.ai.model.chat` 设为其他任意值，例如 `none`。

前缀 `spring.ai.jinfer.chat` 是 jinfer 对话模型的属性前缀。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.model.chat` | 选择对话提供商。将其设为 `jinfer`。 | - |
| `spring.ai.jinfer.chat.model` | **必需。** 本地 GGUF 路径或模型引用，例如 `LiquidAI/LFM2.5-1.2B-Instruct-GGUF:Q8_0`。不接受 URL：请先下载文件再配置其本地路径。 | - |
| `spring.ai.jinfer.chat.companions.<capability>` | 某种能力的辅助文件，以路径或模型引用给出。多模态投影器（`mmproj`）使用 `media`，草稿头（draft head）使用 `speculation`。 | - |
| `spring.ai.jinfer.chat.context-capacity` | 对话上下文的上限，单位为 token。`0` 表示使用模型的最大上下文长度。高于模型最大值会在启动时失败。 | `4096`（若模型最大值更小则用模型最大值） |
| `spring.ai.jinfer.chat.retained-sessions` | 内存中保留的已完成对话状态数量。后续请求若延续其中之一，会复用其状态而无需重新处理整个历史。`0` 表示不保留。 | `1` |
| `spring.ai.jinfer.chat.prompt-cache` | 启动时以只读方式加载的缓存提示词文件（`.jkv`）路径。参见「提示词缓存」一节。 | - |
| `spring.ai.jinfer.chat.temperature` | 采样温度。`0` 表示贪心解码。 | 模型推荐值 |
| `spring.ai.jinfer.chat.top-p` | 核采样概率质量，取值于 `(0, 1]`。 | 模型推荐值 |
| `spring.ai.jinfer.chat.top-k` | top-k 截断。`0` 表示禁用。 | 模型推荐值 |
| `spring.ai.jinfer.chat.min-p` | 相对于最可能 token 的最小 token 概率，取值于 `[0, 1]`。 | 模型推荐值，否则为 `0.05` |
| `spring.ai.jinfer.chat.max-tokens` | 补全 token 的最大数量。未设置时，仅由上下文限制回复长度。 | - |
| `spring.ai.jinfer.chat.seed` | 采样种子。设置后可使采样可复现。 | 每个请求使用新的随机种子 |
| `spring.ai.jinfer.chat.thinking` | 打开或关闭模型的推理。不含推理的模板会忽略它。始终进行推理的模型会拒绝 `false`。 | `true` |
| `spring.ai.jinfer.chat.max-reasoning-tokens` | 用于推理的最大 token 数。`-1` 表示取消限制。 | 模型系列策略 |
| `spring.ai.jinfer.chat.reasoning-cutoff-message` | 达到推理上限时插入的文本，以模型自身的口吻表述。 | 一个段落分隔 |
| `spring.ai.jinfer.chat.timeout` | 单次生成的墙钟时间限制，例如 `30s`。 | - |
| `spring.ai.jinfer.chat.speculation-depth` | 投机解码中每个校验步骤的草稿 token 数。`0` 表示禁用。仅在配置了 `speculation` 伴生文件时才有作用。 | 引擎默认值 |

> **提示**：所有以 `spring.ai.jinfer.chat` 为前缀的采样属性都可以在运行时通过在 `Prompt` 调用中添加请求专属的[对话选项](#运行时选项-runtime-options)来覆盖。

最小配置如下：

```yaml
spring:
  ai:
    model:
      chat: jinfer
    jinfer:
      chat:
        model: LiquidAI/LFM2.5-1.2B-Instruct-GGUF:Q8_0
        context-capacity: 8192
        max-tokens: 512
```

Spring 会创建 `JinferChatModel` Bean 并在应用关闭时关闭它，从而释放模型权重。

## 运行时选项 (Runtime Options)

`JinferChatOptions` 类保存请求的生成选项。
启动时，由 `spring.ai.jinfer.chat` 属性构建的选项成为默认值。
随请求传入的选项会覆盖它们。

| 选项 | 说明 |
| --- | --- |
| `temperature`、`topP`、`topK`、`maxTokens`、`stopSequences` | 标准的 Spring AI `ChatOptions`。 |
| `toolCallbacks`、`toolContext` | 标准的 Spring AI 工具调用选项。 |
| `seed` | 采样种子。 |
| `minP` | min-p 截断。 |
| `thinking` | 打开或关闭推理。 |
| `maxReasoningTokens` | 推理 token 的最大数量。`-1` 表示取消限制。 |
| `reasoningCutoffMessage` | 达到推理上限时插入的文本。 |
| `timeout` | 生成时间限制。 |
| `outputSchema` | 回复必须遵循的 JSON schema。jinfer 在采样 token 时强制执行它。参见「结构化输出」一节。 |
| `grammar` | 回复必须遵循的原始 [GBNF 语法](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md)。不能与 `outputSchema` 同时使用。 |

```java
ChatResponse response = chatModel.call(
    new Prompt("Generate the names of 5 famous pirates.",
        JinferChatOptions.builder()
            .temperature(0.4)
            .maxTokens(256)
            .seed(42L)
            .build()));
```

有些选项会被拒绝，而不是被静默忽略：

- 不支持 `frequencyPenalty` 与 `presencePenalty`。
- 请求级 `model` 与已加载模型不同时会失败。每个 `JinferChatModel` 实例都绑定到单个 GGUF 文件。
- 超出范围的采样值会失败，并在错误消息中指出对应选项名。

## 工具调用 (Tool Calling)

`JinferChatModel` 支持工具调用，阻塞式与流式均可。
模型请求工具调用，Spring AI 的 `ToolCallingAdvisor` 执行它们并把结果发回。
jinfer 已针对 Spring AI 可复用的工具调用顾问器测试套件进行了验证。

```java
class WeatherTools {

    @Tool(description = "Get the current weather for a city")
    String weather(@ToolParam(description = "City name, for example Paris") String city) {
        return "18C, sunny in " + city;
    }
}

String answer = ChatClient.create(chatModel)
    .prompt("What's the weather in Paris?")
    .tools(new WeatherTools())
    .call()
    .content();
```

jinfer 也可以与 [[Java/Spring AI/Reference/Tool Calling/067 Tool Search Tool|工具搜索工具]]顾问器配合使用。
为此，请在基于 `VectorStore` 的工具索引后面配置 jinfer 的向量嵌入模型。

> **提示**：小型模型在工具调用的可靠性上差异很大。在多步工具循环中，`LiquidAI/LFM2.5-8B-A1B-GGUF:Q8_0`（一个约 1B 活跃参数的混合专家模型）表现良好。温度为 `0.0` 会让循环更可复现。

对大多数应用而言，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor`，如 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用]]中所述。
若想自行驱动循环，请参见 [[Java/Spring AI/Reference/Tool Calling/068 ChatModel Tool Calling|ChatModel 工具调用]]。

## 结构化输出 (Structured Output)

`JinferChatOptions` 实现了 `StructuredOutputChatOptions`，因此 jinfer 支持 [[Java/Spring AI/Reference/Structured Output/011 Provider-Native Structured Output|原生结构化输出]]。
jinfer 会把 JSON schema 编译成语法，并在采样期间屏蔽任何会破坏该语法的 token。
因此输出总能被解析、且始终匹配 schema —— 除非 token 上限或取消操作把回复截断。

```java
record Incident(String severity, String summary, boolean pageOnCall) {}

Incident incident = ChatClient.create(chatModel)
    .prompt("""
        Extract this incident as a JSON object with severity (low, medium or high),
        summary (one short sentence) and pageOnCall (a boolean).
        Checkout has returned HTTP 503 for ten minutes. Page the on-call engineer.
        """)
    .call()
    .entity(Incident.class, ChatClient.EntityParamSpec::useProviderStructuredOutput);
```

> **注意**：jinfer 不会在 prompt 中重复 schema。使用 `useProviderStructuredOutput` 时，你需要自行描述任务与期望的字段。不使用 `useProviderStructuredOutput` 时，Spring AI 默认的 `BeanOutputConverter` 会改为在 prompt 中添加格式说明，此时输出不受语法约束。

如果要约束回复为任意形状而非 JSON schema，请传入 GBNF 语法：

```java
String grammar = """
    root ::= "yes" | "no"
    """;

String answer = ChatClient.create(chatModel)
    .prompt("Is Paris the capital of France? Answer yes or no.")
    .options(JinferChatOptions.builder().grammar(grammar))
    .call()
    .content();
```

## 推理（思考） (Reasoning (Thinking))

对于在回答前先推理的模型，例如 Qwen 3.5、gpt-oss 和 Nemotron-H，jinfer 会把推理与答案分开：

- 在阻塞式调用中，推理文本存放在 `AssistantMessage` 元数据的 `thinking` 键下。当该消息作为对话历史被发回时，推理内容会再次被包含。
- 在流中，推理分块用 `isThought` 元数据标记，因此你可以单独展示或丢弃它们。
- 原生用量报告中有多少补全 token 花在了推理上。参见「用量与响应元数据」一节。

```java
ChatResponse response = chatModel.call(new Prompt("How many r's are in strawberry?",
    JinferChatOptions.builder().maxReasoningTokens(512).build()));

AssistantMessage message = response.getResult().getOutput();
String reasoning = (String) message.getMetadata().get("thinking");
String answer = message.getText();
```

对支持该选项的模板使用 `thinking(false)` 可关闭推理；对始终进行推理的模型，可用 `maxReasoningTokens` 限制它。

> **重要**：`ChatClient.stream().content()` 会返回每个分块的文本，其中包含推理分块。使用推理模型时，请改为流式获取 `chatResponse()` 并跳过标记为 `isThought` 的分块，或关闭推理。

```java
Flux<String> answerOnly = chatClient.prompt("How many r's are in strawberry?")
    .stream()
    .chatResponse()
    .filter(r -> r.getResult() != null
            && !Boolean.TRUE.equals(r.getResult().getOutput().getMetadata().get("isThought")))
    .map(r -> r.getResult().getOutput().getText())
    .filter(StringUtils::hasLength);
```

## 多模态 (Multimodal)

当所加载的模型支持相应输入类型时，jinfer 可以通过 Spring AI 的 `Media` 类型接受图像、音频与视频。
遵循 llama.cpp 的 `mmproj` 约定，多模态模型需要把其投影器配置为 `media` 伴生文件：

```yaml
spring:
  ai:
    jinfer:
      chat:
        model: LiquidAI/LFM2.5-VL-3B-GGUF:Q8_0
        companions:
          media: LiquidAI/LFM2.5-VL-3B-GGUF/mmproj-LFM2.5-VL-3B-Q8_0.gguf
```

```java
String description = ChatClient.create(chatModel)
    .prompt()
    .user(u -> u.text("Describe this image in one sentence.")
                .media(MimeTypeUtils.IMAGE_PNG, new ClassPathResource("/multimodal.test.png")))
    .call()
    .content();
```

媒体在本地解码并转成模型向量嵌入。
jinfer 在推理期间绝不会从网络获取媒体。
图像使用平台图像 API 解码。
音频使用 `javax.sound` 解码为 16 kHz 单声道 PCM，对于它无法读取的格式（例如 MP3）会回退到 `PATH` 上的 `ffmpeg`。
视频帧通过 `ffmpeg` 采样。要改变帧的选取方式，请声明一个 `VideoSampler` Bean；默认均匀采样帧。

Gemma 4 支持图像、音频与视频输入。LFM 2.5-VL 与 Qwen 3.5 支持图像输入。

## 提示词缓存 (Prompt Caching)

jinfer 以三种方式复用先前计算出的模型状态（KV 缓存）：

- **共享前缀。** `withCachedPrompt(messages, tools)` 返回一个带有固定前缀的模型视图，该前缀例如是一段很长的系统提示词、工具定义或少样本示例。前缀只处理一次，通过该视图发出的每个请求都从已保存的状态开始。
- **对话复用。** `spring.ai.jinfer.chat.retained-sessions` 把已完成的对话保留在内存中，因此后续轮次只需处理新消息。
- **持久化缓存。** `saveCachedPrompts(path)` 把已定义的前缀写入 `.jkv` 文件。另一个进程可以用 `spring.ai.jinfer.chat.prompt-cache`（或 builder 上的 `promptCache(path)`）加载该文件，从而完全跳过前缀处理。

```java
List<Message> instructions = List.of(new SystemMessage(
    "You are a support assistant for AcmeCloud. Answer in one sentence."));

JinferChatModel support = jinferChatModel.withCachedPrompt(instructions, List.of());
support.call("How do I reset my password?"); // the instructions are already in the cache

jinferChatModel.saveCachedPrompts(Path.of("personas.jkv"));
```

缓存绝不会改变输出：带缓存的请求产生的 token 与不带缓存的完全一致。
视图与其基础模型共享生命周期，因此请关闭基础模型而不是视图。
使用缓存时，复用的 token 数量会在 `Usage.getCacheReadInputTokens()` 中报告。

## 投机解码 (Speculative Decoding)

自带草稿头的模型（例如 Gemma 4 与 Qwen 3.5）可以用它进行投机解码。
把草稿头配置为 `speculation` 伴生文件：

```yaml
spring:
  ai:
    jinfer:
      chat:
        model: unsloth/gemma-4-E2B-it-GGUF:Q8_0
        companions:
          speculation: unsloth/gemma-4-E2B-it-GGUF/MTP/mtp-gemma-4-E2B-it-Q8_0.gguf
```

加速幅度取决于草稿头预测文本的准确程度，而非取决于模型本身。
jinfer 在 16 核 CPU 上测得 Gemma 4 E2B 列表场景约 2.0x、代码场景约 1.7x、散文场景约 0.9x。
请在你自己的工作负载上验证收益。原生用量报告会给出草稿 token 数与接受 token 数。

## 用量与响应元数据 (Usage and Response Metadata)

`ChatResponse` 元数据包含：

- `Usage.getPromptTokens()` 与 `getCompletionTokens()`，由模型真实的 tokenizer 统计，而非估算。
- `Usage.getCacheReadInputTokens()`，从缓存恢复的提示词 token 数。对于未使用缓存的请求为 `null`。
- `Usage.getNativeUsage()`，一个 `JinferChatModel.JinferUsage` record，包含提示词与解码耗时、推理 token 数、为该提示词服务的缓存层级，以及投机解码计数器。
- `prompt-eval-duration` 与 `eval-duration` 元数据条目。
- 结束原因：`stop`、`length`、`tool_calls` 或 `other`。

## 可观测性 (Observability)

`JinferChatModel` 记录 Spring AI 标准的对话模型观测，使用 `jinfer` 作为提供商名称。
自动配置使用应用的 `ObservationRegistry` 以及可选的 `ChatModelObservationConvention` Bean。
参见 [[Java/Spring AI/Reference/106 Observability|可观测性]]。

## 并发与资源 (Concurrency and Resources)

一个 `JinferChatModel` 实例一次只处理一个请求：并发请求会在公平队列中等待。
要并行处理，请自行把权重加载到由你的代码管理的 arena 中（`Models.load(path, arena)`），并用 `model(loaded)` 构建模型。
然后通过 `fork()` 创建额外的处理管线。
每个 fork 只额外消耗一份上下文，而不是权重的另一份副本。
自行加载权重的模型（包括自动配置的 Bean）无法被 fork。

模型会把权重保留在内存中，最多保留 `retained-sessions` 个对话状态，以及最多 2 GiB 的 KV 块缓存。
请据此为 JVM 宿主配置容量。
`close()` 会阻塞直到在途请求完成，然后释放原生内存。

## 示例控制器 (Sample Controller)

用 [Spring Initializr](https://start.spring.io/) 创建一个 Java 25 的新 Spring Boot 项目，添加「自动配置」一节所述的依赖，并按「对话属性」一节在 `application.yaml` 中配置模型。

```java
@RestController
class ChatController {

    private final ChatClient chatClient;

    ChatController(ChatClient.Builder builder) {
        this.chatClient = builder.build();
    }

    @GetMapping("/ai/generate")
    String generate(@RequestParam(defaultValue = "Tell me a joke") String message) {
        return this.chatClient.prompt(message).call().content();
    }

    @GetMapping(value = "/ai/generateStream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    Flux<String> generateStream(@RequestParam(defaultValue = "Tell me a joke") String message) {
        return this.chatClient.prompt(message).stream().content();
    }
}
```

## 手动配置 (Manual Configuration)

要在不使用 Spring Boot 自动配置的情况下使用 jinfer，请用核心集成与 `ChatClient` API 替换启动器：

**Maven**

```xml
<dependency>
    <groupId>com.qxotic</groupId>
    <artifactId>jinfer-spring-ai</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-client-chat</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'com.qxotic:jinfer-spring-ai'
    implementation 'org.springframework.ai:spring-ai-client-chat'
}
```

保留「自动配置」一节所述的 BOM 与模型系列依赖。

```java
try (var chatModel = JinferChatModel.builder()
        .model("LiquidAI/LFM2.5-1.2B-Instruct-GGUF:Q8_0")   // or .modelPath(Path.of("model.gguf"))
        .contextCapacity(8192)
        .options(JinferChatOptions.builder().maxTokens(512).build())
        .build()) {

    ChatResponse response = chatModel.call(new Prompt("What is the capital of France?"));

    // Or with streaming responses
    Flux<ChatResponse> stream = chatModel.stream(new Prompt("Write a haiku about rivers."));
}
```

当你自行构建模型时，应用就拥有了它：请使用 try-with-resources，或在关闭时关闭它。
用 `companion(capability, ref)` 或 `companionPath(capability, path)` 配置伴生文件。

## 相关页面 (Related Pages)

- [[Java/Spring AI/Reference/Models/embeddings/044 Qxotic jinfer|Qxotic jinfer 嵌入与重排序]]
- [[Java/Spring AI/Reference/Models/audio/060 Qxotic jinfer Speech|Qxotic jinfer 文本转语音]]
- [[Java/Spring AI/Reference/Models/audio/056 Qxotic jinfer Transcription|Qxotic jinfer 语音转写]]
- [示例：单个 JVM 内的本地 RAG](https://github.com/qxoticai/qxotic/tree/main/jinfer/jinfer-example-local-rag)
- [示例：自我精炼顾问器中的本地语法约束评委](https://github.com/qxoticai/qxotic/tree/main/jinfer/jinfer-example-judge-advisor)

## 相关笔记

- [[Java/Spring AI/Reference/Models/015 Chat Models]]
- [[Java/Spring AI/Reference/064 Chat Memory]]
- [[Java/Spring AI/Reference/Structured Output/011 Provider-Native Structured Output]]
- [[Java/Spring AI/Reference/106 Observability]]
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling]]
