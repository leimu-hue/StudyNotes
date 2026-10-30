---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/audio/speech/elevenlabs-speech.html
status: 已完成
---

# ElevenLabs 语音合成 (ElevenLabs Speech)

> 原文：https://docs.spring.io/spring-ai/reference/api/audio/speech/elevenlabs-speech.html（Spring AI 2.0.2 Reference）

## 简介 (Introduction)

ElevenLabs 使用深度学习提供听起来自然的语音合成软件。其 AI 音频模型可以在 32 种语言中生成逼真、多样且具备语境感知能力的语音、声音和音效。ElevenLabs 文本转语音 API 让用户能够以超逼真的 AI 朗读为任何书籍、文章、PDF、简报或文本赋予生命。

## 前置条件 (Prerequisites)

1. 创建 ElevenLabs 账号并获取 API key。你可以在 [ElevenLabs 注册页面](https://elevenlabs.io/sign-up) 注册。登录后可在你的个人资料页面找到 API key。
2. 将 `spring-ai-elevenlabs` 依赖添加到项目的构建文件中。更多信息请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节。

## 自动配置 (Auto-configuration)

Spring AI 为 ElevenLabs 文本转语音客户端（ElevenLabs Text-to-Speech Client）提供了 Spring Boot 自动配置。
要启用它，请将以下依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-elevenlabs</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-elevenlabs'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

## 语音属性 (Speech Properties)

### 连接属性 (Connection Properties)

前缀 `spring.ai.elevenlabs` 用作**所有** ElevenLabs 相关配置（连接配置和 TTS 特定配置）的属性前缀。这在 `ElevenLabsConnectionProperties` 中定义。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.elevenlabs.base-url` | ElevenLabs API 的基础 URL。 | https://api.elevenlabs.io |
| `spring.ai.elevenlabs.api-key` | 你的 ElevenLabs API key。 | - |

### 配置属性 (Configuration Properties)

> **注意**：音频语音自动配置的启用和禁用现在通过前缀为 `spring.ai.model.audio.speech` 的顶层属性进行配置。
>
> 要启用，设置 `spring.ai.model.audio.speech=elevenlabs`（默认即为启用状态）
>
> 要禁用，设置 `spring.ai.model.audio.speech=none`（或任何与 `elevenlabs` 不匹配的值）
>
> 这一变更是为了支持多个模型的配置。

前缀 `spring.ai.elevenlabs.tts` 用作专门配置 ElevenLabs 文本转语音客户端的属性前缀。这在 `ElevenLabsSpeechProperties` 中定义。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.model.audio.speech` | 启用音频语音模型 | elevenlabs |
| `spring.ai.elevenlabs.tts.model-id` | 要使用的模型 ID。 | eleven_turbo_v2_5 |
| `spring.ai.elevenlabs.tts.voice-id` | 要使用的语音 ID。这是**语音 ID（voice ID）**，不是语音名称。 | 9BWtsMINqrJLrRacOk9x |
| `spring.ai.elevenlabs.tts.output-format` | 生成音频的输出格式。参见下文的「可用的输出格式」表。 | mp3_22050_32 |

> **注意**：基础 URL 和 API key 也可以通过 `spring.ai.elevenlabs.tts.base-url` 和 `spring.ai.elevenlabs.tts.api-key` **专门**为 TTS 配置。不过，除非你有特定理由要为不同的 ElevenLabs 服务使用不同凭据，否则一般建议为简单起见使用全局的 `spring.ai.elevenlabs` 前缀。更具体的 `tts` 属性将覆盖全局属性。

> **提示**：所有以 `spring.ai.elevenlabs.tts` 为前缀的属性都可以在运行时被覆盖。

**可用的输出格式 (Available Output Formats)**

| 枚举值 (Enum Value) | 描述 (Description) |
| --- | --- |
| MP3_22050_32 | MP3，22.05 kHz，32 kbps |
| MP3_44100_32 | MP3，44.1 kHz，32 kbps |
| MP3_44100_64 | MP3，44.1 kHz，64 kbps |
| MP3_44100_96 | MP3，44.1 kHz，96 kbps |
| MP3_44100_128 | MP3，44.1 kHz，128 kbps |
| MP3_44100_192 | MP3，44.1 kHz，192 kbps |
| PCM_8000 | PCM，8 kHz |
| PCM_16000 | PCM，16 kHz |
| PCM_22050 | PCM，22.05 kHz |
| PCM_24000 | PCM，24 kHz |
| PCM_44100 | PCM，44.1 kHz |
| PCM_48000 | PCM，48 kHz |
| ULAW_8000 | µ-law，8 kHz |
| ALAW_8000 | A-law，8 kHz |
| OPUS_48000_32 | Opus，48 kHz，32 kbps |
| OPUS_48000_64 | Opus，48 kHz，64 kbps |
| OPUS_48000_96 | Opus，48 kHz，96 kbps |
| OPUS_48000_128 | Opus，48 kHz，128 kbps |
| OPUS_48000_192 | Opus，48 kHz，192 kbps |

## 运行时选项 (Runtime Options)

`ElevenLabsTextToSpeechOptions` 类提供了进行文本转语音请求时可用的选项。在启动时，会使用由 `spring.ai.elevenlabs.tts` 指定的选项，但你可以在运行时覆盖它们。可用的选项如下：

- `modelId`：要使用的模型 ID。
- `voiceId`：要使用的语音 ID。
- `outputFormat`：生成音频的输出格式。
- `voiceSettings`：一个包含语音设置的对象，例如 `stability`、`similarityBoost`、`style`、`useSpeakerBoost` 和 `speed`。
- `enableLogging`：用于启用或禁用日志记录的布尔值。
- `languageCode`：输入文本的语言代码（例如英文为 "en"）。
- `pronunciationDictionaryLocators`：发音词典定位符列表。
- `seed`：用于随机数生成的种子，以保证可复现性。
- `previousText`：主文本之前的文本，用于多轮对话中的上下文。
- `nextText`：主文本之后的文本，用于多轮对话中的上下文。
- `previousRequestIds`：对话中前几轮的请求 ID。
- `nextRequestIds`：对话中后续轮次的请求 ID。
- `applyTextNormalization`：应用文本归一化（"auto"、"on" 或 "off"）。
- `applyLanguageTextNormalization`：应用语言文本归一化。

例如：

```java
ElevenLabsTextToSpeechOptions speechOptions = ElevenLabsTextToSpeechOptions.builder()
    .model("eleven_multilingual_v2")
    .voiceId("your_voice_id")
    .outputFormat(ElevenLabsApi.OutputFormat.MP3_44100_128.getValue())
    .build();

TextToSpeechPrompt speechPrompt = new TextToSpeechPrompt("Hello, this is a text-to-speech example.", speechOptions);
TextToSpeechResponse response = elevenLabsTextToSpeechModel.call(speechPrompt);
```

### 使用语音设置 (Using Voice Settings)

你可以通过在选项中提供 `VoiceSettings` 来自定义语音输出。这样可以控制稳定性和相似度等属性。

```java
var voiceSettings = new ElevenLabsApi.SpeechRequest.VoiceSettings(0.75f, 0.75f, 0.0f, true);

ElevenLabsTextToSpeechOptions speechOptions = ElevenLabsTextToSpeechOptions.builder()
    .model("eleven_multilingual_v2")
    .voiceId("your_voice_id")
    .voiceSettings(voiceSettings)
    .build();

TextToSpeechPrompt speechPrompt = new TextToSpeechPrompt("This is a test with custom voice settings!", speechOptions);
TextToSpeechResponse response = elevenLabsTextToSpeechModel.call(speechPrompt);
```

## 手动配置 (Manual Configuration)

将 `spring-ai-elevenlabs` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-elevenlabs</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中：

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-elevenlabs'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，将 Spring AI BOM 添加到你的构建文件中。

接下来，创建一个 `ElevenLabsTextToSpeechModel`：

```java
ElevenLabsApi elevenLabsApi = ElevenLabsApi.builder()
		.apiKey(System.getenv("ELEVEN_LABS_API_KEY"))
		.build();

ElevenLabsTextToSpeechModel elevenLabsTextToSpeechModel = ElevenLabsTextToSpeechModel.builder()
	.elevenLabsApi(elevenLabsApi)
	.options(ElevenLabsTextToSpeechOptions.builder()
		.model("eleven_turbo_v2_5")
		.voiceId("your_voice_id") // e.g. "9BWtsMINqrJLrRacOk9x"
		.outputFormat("mp3_44100_128")
		.build())
	.build();

// The call will use the default options configured above.
TextToSpeechPrompt speechPrompt = new TextToSpeechPrompt("Hello, this is a text-to-speech example.");
TextToSpeechResponse response = elevenLabsTextToSpeechModel.call(speechPrompt);

byte[] responseAsBytes = response.getResult().getOutput();
```

## 流式实时音频 (Streaming Real-time Audio)

ElevenLabs Speech API 通过分块传输编码支持实时音频流式传输。这让音频可以在整个音频文件生成完成之前就开始播放。

```java
ElevenLabsApi elevenLabsApi = ElevenLabsApi.builder()
		.apiKey(System.getenv("ELEVEN_LABS_API_KEY"))
		.build();

ElevenLabsTextToSpeechModel elevenLabsTextToSpeechModel = ElevenLabsTextToSpeechModel.builder()
	.elevenLabsApi(elevenLabsApi)
	.build();

ElevenLabsTextToSpeechOptions streamingOptions = ElevenLabsTextToSpeechOptions.builder()
    .model("eleven_turbo_v2_5")
    .voiceId("your_voice_id")
    .outputFormat("mp3_44100_128")
    .build();

TextToSpeechPrompt speechPrompt = new TextToSpeechPrompt("Today is a wonderful day to build something people love!", streamingOptions);

Flux<TextToSpeechResponse> responseStream = elevenLabsTextToSpeechModel.stream(speechPrompt);

// Process the stream, e.g., play the audio chunks
responseStream.subscribe(speechResponse -> {
    byte[] audioChunk = speechResponse.getResult().getOutput();
    // Play the audioChunk
});

```

## Voices API

ElevenLabs Voices API 允许你获取可用语音的信息、其设置以及默认语音设置。你可以使用该 API 发现要在语音请求中使用的 `voiceId`。

要使用 Voices API，你需要创建 `ElevenLabsVoicesApi` 的实例：

```java
ElevenLabsVoicesApi voicesApi = ElevenLabsVoicesApi.builder()
        .apiKey(System.getenv("ELEVEN_LABS_API_KEY"))
        .build();
```

然后你可以使用以下方法：

- `getVoices()`：获取所有可用语音的列表。
- `getDefaultVoiceSettings()`：获取语音的默认设置。
- `getVoiceSettings(String voiceId)`：返回指定语音的设置。
- `getVoice(String voiceId)`：返回指定语音的元数据。

示例：

```java
// Get all voices
ResponseEntity<ElevenLabsVoicesApi.Voices> voicesResponse = voicesApi.getVoices();
List<ElevenLabsVoicesApi.Voice> voices = voicesResponse.getBody().voices();

// Get default voice settings
ResponseEntity<ElevenLabsVoicesApi.VoiceSettings> defaultSettingsResponse = voicesApi.getDefaultVoiceSettings();
ElevenLabsVoicesApi.VoiceSettings defaultSettings = defaultSettingsResponse.getBody();

// Get settings for a specific voice
ResponseEntity<ElevenLabsVoicesApi.VoiceSettings> voiceSettingsResponse = voicesApi.getVoiceSettings(voiceId);
ElevenLabsVoicesApi.VoiceSettings voiceSettings = voiceSettingsResponse.getBody();

// Get details for a specific voice
ResponseEntity<ElevenLabsVoicesApi.Voice> voiceDetailsResponse = voicesApi.getVoice(voiceId);
ElevenLabsVoicesApi.Voice voiceDetails = voiceDetailsResponse.getBody();
```

## 示例代码 (Example Code)

- [ElevenLabsTextToSpeechModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-elevenlabs/src/test/java/org/springframework/ai/elevenlabs/ElevenLabsTextToSpeechModelIT.java) 测试提供了一些如何使用该库的通用示例。
- [ElevenLabsApiIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-elevenlabs/src/test/java/org/springframework/ai/elevenlabs/api/ElevenLabsApiIT.java) 测试提供了使用底层 `ElevenLabsApi` 的示例。

## 相关笔记

- [[Java/Spring AI/Reference/Models/audio/057 Text-to-Speech API|文本转语音 API]]
- [[Java/Spring AI/Reference/Models/audio/058 OpenAI Speech|OpenAI 语音合成]]
- [[Java/Spring AI/Reference/Models/audio/052 Audio Models|音频模型]]
