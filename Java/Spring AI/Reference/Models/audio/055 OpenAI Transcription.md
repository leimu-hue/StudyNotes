---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/audio/transcriptions/openai-transcriptions.html
status: 已完成
---

# OpenAI 转录 (OpenAI Transcription)

> 原文：https://docs.spring.io/spring-ai/reference/api/audio/transcriptions/openai-transcriptions.html（Spring AI 2.0.2 Reference）

Spring AI 支持 [OpenAI 的 Transcription 模型](https://platform.openai.com/docs/api-reference/audio/createTranscription)。

> **注意**：从 `2.0.0-M5` 版本开始，Spring AI 在底层对所有 OpenAI 模型使用官方的 `openai-java` SDK。这一迁移预期是无缝的，对现有使用 OpenAI API 属性和构建器的用户没有破坏性变更。如果你发现任何问题，请在 [Spring AI GitHub Issues](https://github.com/spring-projects/spring-ai/issues) 上向我们报告。

## 前置条件 (Prerequisites)

你需要创建一个 OpenAI 的 API key，以便访问 ChatGPT 模型。
在 [OpenAI 注册页面](https://platform.openai.com/signup) 创建账号，并在 [API Keys 页面](https://platform.openai.com/account/api-keys) 生成 token。
Spring AI 项目定义了一个名为 `spring.ai.openai.api-key` 的配置属性，你应当将其设置为从 openai.com 获取的 `API Key` 值。
导出环境变量是设置该配置属性的一种方式：

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 的自动配置、启动器模块的 artifact 名称发生了重大变化。
> 更多信息请参阅 [升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 OpenAI 转录客户端（OpenAI Transcription Client）提供了 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

### 转录属性 (Transcription Properties)

#### 连接属性 (Connection Properties)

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

#### 配置属性 (Configuration Properties)

> **注意**：音频转录自动配置的启用和禁用现在通过前缀为 `spring.ai.model.audio.transcription` 的顶层属性进行配置。
>
> 要启用，设置 `spring.ai.model.audio.transcription=openai`（默认即为启用状态）
>
> 要禁用，设置 `spring.ai.model.audio.transcription=none`（或任何与 `openai` 不匹配的值）
>
> 这一变更是为了支持多个模型的配置。

前缀 `spring.ai.openai.audio.transcription` 用作让你为 OpenAI 转录模型配置重试机制的属性前缀。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.model.audio.transcription` | 启用 OpenAI 音频转录模型 | openai |
| `spring.ai.openai.audio.transcription.base-url` | 要连接的 URL | https://api.openai.com |
| `spring.ai.openai.audio.transcription.api-key` | API Key | - |
| `spring.ai.openai.audio.transcription.organization-id` | 可选，你可以指定用于 API 请求的组织。 | - |
| `spring.ai.openai.audio.transcription.project-id` | 可选，你可以指定用于 API 请求的项目。 | - |
| `spring.ai.openai.audio.transcription.model` | 用于转录的模型 ID。可用模型：`gpt-4o-transcribe`（由 GPT-4o 驱动的语音转文本）、`gpt-4o-mini-transcribe`（由 GPT-4o mini 驱动的语音转文本）、`gpt-4o-transcribe-diarize`（说话人分离），或 `whisper-1`（通用的语音识别模型，默认值）。 | whisper-1 |
| `spring.ai.openai.audio.transcription.response-format` | 转录输出的格式：`json`、`text`、`srt`、`verbose_json`、`vtt` 或 `diarized_json`（带说话人标记的片段，需要 `gpt-4o-transcribe-diarize`）。 | text |
| `spring.ai.openai.audio.transcription.prompt` | 可选的文本，用于引导模型的风格或延续先前的音频片段。该提示词应与音频语言一致。 | - |
| `spring.ai.openai.audio.transcription.language` | 输入音频的语言。以 ISO-639-1 格式提供输入语言将提高准确性与降低延迟。 | - |
| `spring.ai.openai.audio.transcription.temperature` | 采样温度，介于 0 和 1 之间。较高的值（如 0.8）会使输出更随机，较低的值（如 0.2）会使输出更聚焦且更具确定性。若设为 0，模型将使用对数概率自动提高温度，直到达到某些阈值。 | 0 |
| `spring.ai.openai.audio.transcription.timestamp-granularities` | 为本次转录填充的时间戳粒度。要使用时间戳粒度，`response_format` 必须设为 `verbose_json`。支持以下选项中的一个或两个：`word` 或 `segment`。注意：片段（segment）时间戳不会带来额外延迟，但生成单词（word）时间戳会引入额外延迟。 | segment |
| `spring.ai.openai.audio.transcription.known-speaker-names` | 说话人名称（最多 4 个），与 `known-speaker-references` 按位置一一对应。仅用于 `gpt-4o-transcribe-diarize`。 | - |
| `spring.ai.openai.audio.transcription.known-speaker-references` | 已知说话人的音频样本（以 data URL 形式提供，例如 `data:audio/wav;base64,...`），与 `known-speaker-names` 按位置一一对应。仅用于 `gpt-4o-transcribe-diarize`。 | - |
| `spring.ai.openai.audio.transcription.chunking-strategy` | 控制音频如何分块。通过该属性仅支持 `auto`；如需调整语音活动检测（voice-activity-detection），请以编程方式使用 `OpenAiAudioTranscriptionOptions.Builder`。`whisper-1` 不支持。 | - |
| `spring.ai.openai.audio.transcription.diarized-json-workaround-enabled` | 是否绕过 OpenAI Java SDK 的一个已知 bug（[openai-java#802](https://github.com/openai/openai-java/issues/802)），该 bug 会错误地归类 `diarized_json` 响应。参见下文的 `diarized_json` SDK 变通方案。 | true |

> **注意**：你可以覆盖通用的 `spring.ai.openai.base-url`、`spring.ai.openai.api-key`、`spring.ai.openai.organization-id` 和 `spring.ai.openai.project-id` 属性。
> 若设置了 `spring.ai.openai.audio.transcription.base-url`、`spring.ai.openai.audio.transcription.api-key`、`spring.ai.openai.audio.transcription.organization-id` 和 `spring.ai.openai.audio.transcription.project-id` 属性，它们将优先于通用属性。
> 当你想为不同模型和不同模型端点使用不同的 OpenAI 账号时，这很有用。

> **提示**：所有以 `spring.ai.openai.audio.transcription` 为前缀的属性都可以在运行时被覆盖。

## 运行时选项 (Runtime Options)

`OpenAiAudioTranscriptionOptions` 类提供了进行转录时可用的选项。
在启动时，会使用由 `spring.ai.openai.audio.transcription` 指定的选项，但你可以在运行时覆盖它们。

例如：

```java
OpenAiAudioTranscriptionOptions transcriptionOptions = OpenAiAudioTranscriptionOptions.builder()
    .language("en")
    .prompt("Ask not this, but ask that")
    .temperature(0f)
    .responseFormat(AudioResponseFormat.VTT)
    .build();
AudioTranscriptionPrompt transcriptionRequest = new AudioTranscriptionPrompt(audioFile, transcriptionOptions);
AudioTranscriptionResponse response = openAiTranscriptionModel.call(transcriptionRequest);
```

### 响应元数据 (Response Metadata)

对于 `verbose_json` 和 `diarized_json`，`response.getMetadata()` 是一个 `OpenAiAudioTranscriptionResponseMetadata`，除转录文本之外还暴露 `getDuration()`、`getLanguage()`、`getUsage()`、`getSegments()` 和 `getWords()`。对于其他响应格式，这些值为 `null` 或为空。

### `diarized_json` SDK 变通方案 (`diarized_json` SDK Workaround)

OpenAI Java SDK（截至 `4.42.0`）会错误地归类 `diarized_json` 响应，否则就会把原始 JSON 载荷当作转录文本暴露出来（[openai-java#802](https://github.com/openai/openai-java/issues/802)）。Spring AI 会检测这种情况，并自动恢复干净的文本、说话人片段和用量信息。由于该 API 不返回该信息，因此该格式下的 `duration` 始终不可用。可通过 `OpenAiAudioTranscriptionOptions.Builder#diarizedJsonWorkaroundEnabled(false)` 或 `spring.ai.openai.audio.transcription.diarized-json-workaround-enabled=false` 停用该变通方案。

## 手动配置 (Manual Configuration)

将 `spring-ai-openai` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-openai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-openai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

接下来，创建一个 `OpenAiAudioTranscriptionModel`

```java
var transcriptionOptions = OpenAiAudioTranscriptionOptions.builder()
    .apiKey(System.getenv("OPENAI_API_KEY"))
    .responseFormat(AudioResponseFormat.TEXT)
    .temperature(0f)
    .build();

var openAiAudioTranscriptionModel = OpenAiAudioTranscriptionModel.builder()
    .options(transcriptionOptions)
    .build();

var audioFile = new FileSystemResource("/path/to/your/resource/speech/jfk.flac");

AudioTranscriptionPrompt transcriptionRequest = new AudioTranscriptionPrompt(audioFile, transcriptionOptions);
AudioTranscriptionResponse response = openAiAudioTranscriptionModel.call(transcriptionRequest);
```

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

## 示例代码 (Example Code)

- [OpenAiAudioTranscriptionModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-openai/src/test/java/org/springframework/ai/openai/transcription/OpenAiAudioTranscriptionModelIT.java) 测试提供了一些如何使用该库的通用示例。

## 相关笔记

- [[Java/Spring AI/Reference/Models/audio/053 Transcription API|语音转录 API]]
- [[Java/Spring AI/Reference/Models/audio/054 Azure OpenAI Transcription|Azure OpenAI 转录]]
- [[Java/Spring AI/Reference/Models/audio/058 OpenAI Speech|OpenAI 语音合成]]
- [[Java/Spring AI/Reference/Models/audio/052 Audio Models|音频模型]]
