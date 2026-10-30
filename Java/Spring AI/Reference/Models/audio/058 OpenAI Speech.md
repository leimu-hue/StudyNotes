---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/audio/speech/openai-speech.html
status: 已完成
---

# OpenAI 语音合成 (OpenAI Speech)

> 原文：https://docs.spring.io/spring-ai/reference/api/audio/speech/openai-speech.html（Spring AI 2.0.2 Reference）

## 简介 (Introduction)

Audio API 基于 OpenAI 的 TTS（文本转语音）模型提供了语音端点，使用户能够：

- 为书面的博客文章配音。
- 用多种语言生成语音音频。
- 使用流式传输提供实时音频输出。

> **注意**：从 `2.0.0-M5` 版本开始，Spring AI 在底层对所有 OpenAI 模型使用官方的 `openai-java` SDK。这一迁移预期是无缝的，对现有使用 OpenAI API 属性和构建器的用户没有破坏性变更。如果你发现任何问题，请在 [Spring AI GitHub Issues](https://github.com/spring-projects/spring-ai/issues) 上向我们报告。

## 前置条件 (Prerequisites)

1. 创建 OpenAI 账号并获取 API key。你可以在 [OpenAI 注册页面](https://platform.openai.com/signup) 注册，并在 [API Keys 页面](https://platform.openai.com/account/api-keys) 生成 API key。
2. 将 `spring-ai-openai` 依赖添加到项目的构建文件中。更多信息请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节。

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的 artifact 名称发生了重大变化。
> 更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenAI 文本转语音客户端（OpenAI Text-to-Speech Client）提供了 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

## 语音属性 (Speech Properties)

### 连接属性 (Connection Properties)

前缀 `spring.ai.openai` 用作让你连接到 OpenAI 的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.openai.base-url` | 要连接的 URL | https://api.openai.com |
| `spring.ai.openai.api-key` | API Key | - |
| `spring.ai.openai.organization-id` | 可选，你可以指定用于 API 请求的组织。 | - |
| `spring.ai.openai.project-id` | 可选，你可以指定用于 API 请求的项目。 | - |
| `spring.ai.openai.timeout` | OpenAI 客户端的请求超时时间。 | 60 秒 |
| `spring.ai.openai.max-retries` | OpenAI 客户端的最大重试次数。 | 3 |
| `spring.ai.openai.proxy` | OpenAI 客户端的代理设置。 | - |
| `spring.ai.openai.custom-headers` | 添加到 OpenAI 客户端请求的自定义 HTTP 头。 | 空 |
| `spring.ai.openai.connection-pool-metrics-enabled` | 是否启用底层 OkHttp 客户端的连接池指标。 | false |

> **提示**：对于属于多个组织（或通过其旧的用户 API key 访问项目）的用户，可以选择指定用于 API 请求的组织和项目。
> 这些 API 请求产生的用量将计入所指定的组织和项目。

### 配置属性 (Configuration Properties)

> **注意**：音频语音自动配置的启用和禁用现在通过前缀为 `spring.ai.model.audio.speech` 的顶层属性进行配置。
>
> 要启用，设置 `spring.ai.model.audio.speech=openai`（默认即为启用状态）
>
> 要禁用，设置 `spring.ai.model.audio.speech=none`（或任何与 `openai` 不匹配的值）
>
> 这一变更是为了支持多个模型的配置。

前缀 `spring.ai.openai.audio.speech` 用作让你配置 OpenAI 文本转语音客户端的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.model.audio.speech` | 启用音频语音模型 | openai |
| `spring.ai.openai.audio.speech.base-url` | 要连接的 URL | https://api.openai.com |
| `spring.ai.openai.audio.speech.api-key` | API Key | - |
| `spring.ai.openai.audio.speech.organization-id` | 可选，你可以指定用于 API 请求的组织。 | - |
| `spring.ai.openai.audio.speech.project-id` | 可选，你可以指定用于 API 请求的项目。 | - |
| `spring.ai.openai.audio.speech.model` | 用于生成音频的模型 ID。可用模型：`gpt-4o-mini-tts`（默认，针对速度和成本优化）、`gpt-4o-tts`（更高质量）、`tts-1`（旧版，针对速度优化）或 `tts-1-hd`（旧版，针对质量优化）。 | gpt-4o-mini-tts |
| `spring.ai.openai.audio.speech.voice` | 用于合成的语音。对于 OpenAI 的 TTS API，可选值为所选模型的可用语音之一：alloy、echo、fable、onyx、nova 和 shimmer。 | alloy |
| `spring.ai.openai.audio.speech.response-format` | 音频输出的格式。支持的格式有 mp3、opus、aac、flac、wav 和 pcm。 | mp3 |
| `spring.ai.openai.audio.speech.speed` | 语音合成的速度。可接受范围从 0.25（最慢）到 4.0（最快）。 | 1.0 |
| `spring.ai.openai.audio.speech.instructions` | 控制语音表达方式的指令（例如语气、语速）。仅受 `gpt-4o-mini-tts` 等模型支持；`tts-1` 和 `tts-1-hd` 会忽略该属性。 | - |

> **注意**：你可以覆盖通用的 `spring.ai.openai.base-url`、`spring.ai.openai.api-key`、`spring.ai.openai.organization-id` 和 `spring.ai.openai.project-id` 属性。
> 若设置了 `spring.ai.openai.audio.speech.base-url`、`spring.ai.openai.audio.speech.api-key`、`spring.ai.openai.audio.speech.organization-id` 和 `spring.ai.openai.audio.speech.project-id` 属性，它们将优先于通用属性。
> 当你想为不同模型和不同模型端点使用不同的 OpenAI 账号时，这很有用。

> **提示**：所有以 `spring.ai.openai.audio.speech` 为前缀的属性都可以在运行时被覆盖。

## 运行时选项 (Runtime Options)

`OpenAiAudioSpeechOptions` 类提供了进行文本转语音请求时可用的选项。
在启动时，会使用由 `spring.ai.openai.audio.speech` 指定的选项，但你可以在运行时覆盖它们。

`OpenAiAudioSpeechOptions` 类实现了 `TextToSpeechOptions` 接口，同时提供可移植的配置和 OpenAI 特定的配置选项。

例如：

```java
OpenAiAudioSpeechOptions speechOptions = OpenAiAudioSpeechOptions.builder()
    .model("gpt-4o-mini-tts")
    .voice(OpenAiAudioApi.SpeechRequest.Voice.ALLOY)
    .responseFormat(OpenAiAudioApi.SpeechRequest.AudioResponseFormat.MP3)
    .speed(1.0)
    .instructions("Friendly; warm tone; natural pauses")
    .build();

TextToSpeechPrompt speechPrompt = new TextToSpeechPrompt("Hello, this is a text-to-speech example.", speechOptions);
TextToSpeechResponse response = openAiAudioSpeechModel.call(speechPrompt);
```

## 手动配置 (Manual Configuration)

将 `spring-ai-openai` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

接下来，创建一个 `OpenAiAudioSpeechModel`：

```java
var openAiAudioApi = new OpenAiAudioApi()
    .apiKey(System.getenv("OPENAI_API_KEY"))
    .build();

var openAiAudioSpeechModel = new OpenAiAudioSpeechModel(openAiAudioApi);

var speechOptions = OpenAiAudioSpeechOptions.builder()
    .responseFormat(OpenAiAudioApi.SpeechRequest.AudioResponseFormat.MP3)
    .speed(1.0)
    .model(OpenAiAudioApi.TtsModel.GPT_4_O_MINI_TTS.value)
    .build();

var speechPrompt = new TextToSpeechPrompt("Hello, this is a text-to-speech example.", speechOptions);
TextToSpeechResponse response = openAiAudioSpeechModel.call(speechPrompt);

// Accessing metadata (rate limit info)
OpenAiAudioSpeechResponseMetadata metadata = (OpenAiAudioSpeechResponseMetadata) response.getMetadata();

byte[] responseAsBytes = response.getResult().getOutput();
```

## 流式实时音频 (Streaming Real-time Audio)

Speech API 通过分块传输编码（chunk transfer encoding）支持实时音频流式传输。这意味着音频可以在完整文件生成并可用之前就开始播放。

`OpenAiAudioSpeechModel` 实现了 `StreamingTextToSpeechModel` 接口，同时提供标准能力和流式能力。

```java
var openAiAudioApi = new OpenAiAudioApi()
    .apiKey(System.getenv("OPENAI_API_KEY"))
    .build();

var openAiAudioSpeechModel = new OpenAiAudioSpeechModel(openAiAudioApi);

OpenAiAudioSpeechOptions speechOptions = OpenAiAudioSpeechOptions.builder()
    .voice(OpenAiAudioApi.SpeechRequest.Voice.ALLOY)
    .speed(1.0)
    .responseFormat(OpenAiAudioApi.SpeechRequest.AudioResponseFormat.MP3)
    .model(OpenAiAudioApi.TtsModel.GPT_4_O_MINI_TTS.value)
    .build();

TextToSpeechPrompt speechPrompt = new TextToSpeechPrompt("Today is a wonderful day to build something people love!", speechOptions);

Flux<TextToSpeechResponse> responseStream = openAiAudioSpeechModel.stream(speechPrompt);

// You can also stream raw audio bytes directly
Flux<byte[]> audioByteStream = openAiAudioSpeechModel.stream("Hello, world!");
```

流中的每个元素至多携带 8 KB 音频，这是 `OpenAiAudioSpeechModel` 从底层 HTTP 响应拉取字节时使用的内部读缓冲区大小；数据块可能小于该值，具体取决于每次读取时已从 OpenAI 到达的数据量。

> **提示**：如果你需要把这个流交给只接受阻塞式 `java.io.InputStream` 的 API，请参阅[将流作为阻塞式 InputStream 消费](https://docs.spring.io/spring-ai/reference/api/audio/speech.html#streaming-consume-inputstream)，了解需要注意的实践要点以及一个经过测试的参考实现。

每个打开的流在整段响应期间都会占用一个线程，因此 `OpenAiAudioSpeechModel` 在专用的有界弹性调度器上运行流式传输，而不是使用 Reactor 共享的 `Schedulers.boundedElastic()`，从而避免繁重的语音流式负载耗尽应用中其他无关的阻塞工作线程。
可以通过 `OpenAiAudioSpeechModel.builder().streamScheduler(customScheduler)` 覆盖它，以便在多个组件之间共享调度器，或按预期并发流负载调整线程池大小。

## 自定义 HTTP 客户端 (Customizing the HTTP Client)

Spring AI 在底层使用官方的 `openai-java` SDK，并使用由 `SpringAiOpenAiHttpClient.Builder` 构建的自定义 OkHttp 客户端来配置其 HTTP 传输层。
你可以在底层 `OkHttpClient` 创建之前，通过暴露一个或多个 `OpenAiHttpClientBuilderCustomizer` bean 来拦截该构建器。
每个 customizer 接收的是所有 OpenAI 模型（chat、embedding、image、audio、moderation）共用的同一个构建器，因此定制会统一生效。

```java
@FunctionalInterface
public interface OpenAiHttpClientBuilderCustomizer {
    void customize(SpringAiOpenAiHttpClient.Builder builder);
}
```

典型的使用场景包括：

- 注册 OkHttp `Interceptor` 实例（认证、传播请求头、自定义日志）；
- 替换调度器 `ExecutorService`（例如将异步 I/O 路由到虚拟线程）；
- 配置代理、SSL、主机名校验，或构建器所暴露的连接池大小。

当存在多个 customizer 时，它们会按照 `@Order` / `Ordered` 顺序、在 Spring AI 自身默认配置之后应用，因此用户代码具有更高优先级。

在通过 `OpenAi*Model.Builder` 手动装配模型时，也可以使用同一个钩子：

```java
var chatModel = OpenAiChatModel.builder()
    .options(OpenAiChatOptions.builder().model("gpt-4o").build())
    .httpClientBuilderCustomizer(myCustomizer)
    .build();
```

## 迁移指南 (Migration Guide)

如果你正在从已废弃的 `SpeechModel` 和 `SpeechPrompt` 类升级，本指南提供了迁移到新的共享接口的详细说明。

### 破坏性变更摘要 (Breaking Changes Summary)

本次迁移包含以下破坏性变更：

1. **移除的类**：`org.springframework.ai.openai.audio.speech` 包中移除了六个已废弃的类
2. **包变更**：核心 TTS 类迁移到 `org.springframework.ai.audio.tts` 包
3. **类型变更**：`speed` 参数在所有 OpenAI TTS 组件中从 `Float` 改为 `Double`
4. **接口层次**：`TextToSpeechModel` 现在继承 `StreamingTextToSpeechModel`

### 类映射参考 (Class Mapping Reference)

| 已废弃（已移除）(Deprecated (Removed)) | 新接口 (New Interface) |
| --- | --- |
| `SpeechModel` | `TextToSpeechModel` |
| `StreamingSpeechModel` | `StreamingTextToSpeechModel` |
| `SpeechPrompt` | `TextToSpeechPrompt` |
| `SpeechResponse` | `TextToSpeechResponse` |
| `SpeechMessage` | `TextToSpeechMessage` |
| `Speech`（位于 `org.springframework.ai.openai.audio.speech`） | `Speech`（位于 `org.springframework.ai.audio.tts`） |

### 分步迁移说明 (Step-by-Step Migration Instructions)

#### 步骤 1：更新导入 (Step 1: Update Imports)

将旧 `org.springframework.ai.openai.audio.speech` 包中的所有导入替换为新的共享接口：

```text
Find:    import org.springframework.ai.openai.audio.speech.SpeechModel;
Replace: import org.springframework.ai.audio.tts.TextToSpeechModel;

Find:    import org.springframework.ai.openai.audio.speech.StreamingSpeechModel;
Replace: import org.springframework.ai.audio.tts.StreamingTextToSpeechModel;

Find:    import org.springframework.ai.openai.audio.speech.SpeechPrompt;
Replace: import org.springframework.ai.audio.tts.TextToSpeechPrompt;

Find:    import org.springframework.ai.openai.audio.speech.SpeechResponse;
Replace: import org.springframework.ai.audio.tts.TextToSpeechResponse;

Find:    import org.springframework.ai.openai.audio.speech.SpeechMessage;
Replace: import org.springframework.ai.audio.tts.TextToSpeechMessage;

Find:    import org.springframework.ai.openai.audio.speech.Speech;
Replace: import org.springframework.ai.audio.tts.Speech;
```

#### 步骤 2：更新类型引用 (Step 2: Update Type References)

替换代码中的所有类型引用：

```text
Find:    SpeechModel
Replace: TextToSpeechModel

Find:    StreamingSpeechModel
Replace: StreamingTextToSpeechModel

Find:    SpeechPrompt
Replace: TextToSpeechPrompt

Find:    SpeechResponse
Replace: TextToSpeechResponse

Find:    SpeechMessage
Replace: TextToSpeechMessage
```

#### 步骤 3：更新 speed 参数（Float → Double） (Step 3: Update Speed Parameter (Float → Double))

`speed` 参数已从 `Float` 改为 `Double`。请更新所有出现之处：

```text
Find:    .speed(1.0f)
Replace: .speed(1.0)

Find:    .speed(0.5f)
Replace: .speed(0.5)

Find:    Float speed
Replace: Double speed
```

如果你有包含 Float 值的序列化数据或配置文件，也需要一并更新：

```json
// Before
{
  "speed": 1.0
}

// After (no code change needed for JSON, but be aware of type change in Java)
{
  "speed": 1.0
}
```

#### 步骤 4：更新 Bean 声明 (Step 4: Update Bean Declarations)

如果你有 Spring Boot 自动配置或手动的 bean 定义：

```java
// Before
@Bean
public SpeechModel speechModel(OpenAiAudioApi audioApi) {
    return new OpenAiAudioSpeechModel(audioApi);
}

// After
@Bean
public TextToSpeechModel textToSpeechModel(OpenAiAudioApi audioApi) {
    return new OpenAiAudioSpeechModel(audioApi);
}
```

### 代码迁移示例 (Code Migration Examples)

#### 示例 1：基础的文本转语音转换 (Example 1: Basic Text-to-Speech Conversion)

**改动前（已废弃）：**

```java
import org.springframework.ai.openai.audio.speech.*;

@Service
public class OldNarrationService {

    private final SpeechModel speechModel;

    public OldNarrationService(SpeechModel speechModel) {
        this.speechModel = speechModel;
    }

    public byte[] createNarration(String text) {
        SpeechPrompt prompt = new SpeechPrompt(text);
        SpeechResponse response = speechModel.call(prompt);
        return response.getResult().getOutput();
    }
}
```

**改动后（使用共享接口）：**

```java
import org.springframework.ai.audio.tts.*;
import org.springframework.ai.openai.OpenAiAudioSpeechModel;

@Service
public class NarrationService {

    private final TextToSpeechModel textToSpeechModel;

    public NarrationService(TextToSpeechModel textToSpeechModel) {
        this.textToSpeechModel = textToSpeechModel;
    }

    public byte[] createNarration(String text) {
        TextToSpeechPrompt prompt = new TextToSpeechPrompt(text);
        TextToSpeechResponse response = textToSpeechModel.call(prompt);
        return response.getResult().getOutput();
    }
}
```

#### 示例 2：带自定义选项的文本转语音 (Example 2: Text-to-Speech with Custom Options)

**改动前（已废弃）：**

```java
import org.springframework.ai.openai.audio.speech.*;
import org.springframework.ai.openai.api.OpenAiAudioApi;

SpeechModel model = new OpenAiAudioSpeechModel(audioApi);

OpenAiAudioSpeechOptions options = OpenAiAudioSpeechOptions.builder()
    .model("tts-1")
    .voice(OpenAiAudioApi.SpeechRequest.Voice.NOVA)
    .speed(1.0f)  // Float value
    .responseFormat(OpenAiAudioApi.SpeechRequest.AudioResponseFormat.MP3)
    .build();

SpeechPrompt prompt = new SpeechPrompt("Hello, world!", options);
SpeechResponse response = model.call(prompt);
byte[] audio = response.getResult().getOutput();
```

**改动后（使用共享接口）：**

```java
import org.springframework.ai.audio.tts.*;
import org.springframework.ai.openai.OpenAiAudioSpeechModel;
import org.springframework.ai.openai.OpenAiAudioSpeechOptions;
import org.springframework.ai.openai.api.OpenAiAudioApi;

TextToSpeechModel model = new OpenAiAudioSpeechModel(audioApi);

OpenAiAudioSpeechOptions options = OpenAiAudioSpeechOptions.builder()
    .model("tts-1")
    .voice(OpenAiAudioApi.SpeechRequest.Voice.NOVA)
    .speed(1.0)  // Double value
    .responseFormat(OpenAiAudioApi.SpeechRequest.AudioResponseFormat.MP3)
    .build();

TextToSpeechPrompt prompt = new TextToSpeechPrompt("Hello, world!", options);
TextToSpeechResponse response = model.call(prompt);
byte[] audio = response.getResult().getOutput();
```

#### 示例 3：流式文本转语音 (Example 3: Streaming Text-to-Speech)

**改动前（已废弃）：**

```java
import org.springframework.ai.openai.audio.speech.*;
import reactor.core.publisher.Flux;

StreamingSpeechModel model = new OpenAiAudioSpeechModel(audioApi);
SpeechPrompt prompt = new SpeechPrompt("Stream this text");

Flux<SpeechResponse> stream = model.stream(prompt);
stream.subscribe(response -> {
    byte[] audioChunk = response.getResult().getOutput();
    // Process audio chunk
});
```

**改动后（使用共享接口）：**

```java
import org.springframework.ai.audio.tts.*;
import org.springframework.ai.openai.OpenAiAudioSpeechModel;
import reactor.core.publisher.Flux;

TextToSpeechModel model = new OpenAiAudioSpeechModel(audioApi);
TextToSpeechPrompt prompt = new TextToSpeechPrompt("Stream this text");

Flux<TextToSpeechResponse> stream = model.stream(prompt);
stream.subscribe(response -> {
    byte[] audioChunk = response.getResult().getOutput();
    // Process audio chunk
});
```

#### 示例 4：使用 Spring Boot 进行依赖注入 (Example 4: Dependency Injection with Spring Boot)

**改动前（已废弃）：**

```java
@RestController
public class OldSpeechController {

    private final SpeechModel speechModel;

    @Autowired
    public OldSpeechController(SpeechModel speechModel) {
        this.speechModel = speechModel;
    }

    @PostMapping("/narrate")
    public ResponseEntity<byte[]> narrate(@RequestBody String text) {
        SpeechPrompt prompt = new SpeechPrompt(text);
        SpeechResponse response = speechModel.call(prompt);
        return ResponseEntity.ok()
            .contentType(MediaType.parseMediaType("audio/mpeg"))
            .body(response.getResult().getOutput());
    }
}
```

**改动后（使用共享接口）：**

```java
@RestController
public class SpeechController {

    private final TextToSpeechModel textToSpeechModel;

    @Autowired
    public SpeechController(TextToSpeechModel textToSpeechModel) {
        this.textToSpeechModel = textToSpeechModel;
    }

    @PostMapping("/narrate")
    public ResponseEntity<byte[]> narrate(@RequestBody String text) {
        TextToSpeechPrompt prompt = new TextToSpeechPrompt(text);
        TextToSpeechResponse response = textToSpeechModel.call(prompt);
        return ResponseEntity.ok()
            .contentType(MediaType.parseMediaType("audio/mpeg"))
            .body(response.getResult().getOutput());
    }
}
```

### Spring Boot 配置变更 (Spring Boot Configuration Changes)

Spring Boot 自动配置属性保持不变。你的 `application.properties` 或 `application.yml` 文件无需改动。

不过，如果你有显式的 bean 引用或限定符，请更新它们：

```java
// Before
@Qualifier("speechModel")

// After
@Qualifier("textToSpeechModel")
```

### 迁移带来的好处 (Benefits of the Migration)

- **可移植性**：代码只写一次，即可在 OpenAI、ElevenLabs 或其他 TTS 提供商之间轻松切换
- **一致性**：与 `ChatModel` 及其他 Spring AI 抽象采用相同的模式
- **类型安全**：通过正确的接口实现改进了类型层次
- **面向未来**：新的 TTS 提供商将自动与你的现有代码兼容
- **标准化**：所有 TTS 提供商的 speed 参数统一使用 `Double` 类型

### 常见迁移问题与解决方案 (Common Migration Issues and Solutions)

#### 问题 1：编译错误 - 找不到符号 SpeechModel (Issue 1: Compilation Error - Cannot Find Symbol SpeechModel)

**错误：**

```text
error: cannot find symbol SpeechModel
```

**解决方案：** 按步骤 1 所述更新导入，将 `SpeechModel` 改为 `TextToSpeechModel`。

#### 问题 2：类型不匹配 - Float 无法转换为 Double (Issue 2: Type Mismatch - Float Cannot Be Converted to Double)

**错误：**

```text
error: incompatible types: float cannot be converted to Double
```

**解决方案：** 去掉浮点字面量末尾的 `f`（例如将 `1.0f` 改为 `1.0`）。

#### 问题 3：运行时 Bean 创建错误 (Issue 3: Bean Creation Error at Runtime)

**错误：**

```text
NoSuchBeanDefinitionException: No qualifying bean of type 'SpeechModel'
```

**解决方案：** 将依赖注入改为使用 `TextToSpeechModel` 而非 `SpeechModel`。

## 示例代码 (Example Code)

- [OpenAiAudioSpeechModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/audio/OpenAiAudioSpeechModelIT.java) 测试提供了一些如何使用该库的通用示例。

## 相关笔记

- [[Java/Spring AI/Reference/Models/audio/057 Text-to-Speech API|文本转语音 API]]
- [[Java/Spring AI/Reference/Models/audio/059 ElevenLabs Speech|ElevenLabs 语音合成]]
- [[Java/Spring AI/Reference/Models/audio/055 OpenAI Transcription|OpenAI 转录]]
- [[Java/Spring AI/Reference/Models/audio/052 Audio Models|音频模型]]
