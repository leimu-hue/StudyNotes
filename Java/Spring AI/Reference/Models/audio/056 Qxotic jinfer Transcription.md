---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/audio/transcriptions/jinfer-transcriptions.html
status: 已完成
---

# Qxotic jinfer 转录 (Qxotic jinfer Transcription)

> 原文：https://docs.spring.io/spring-ai/reference/api/audio/transcriptions/jinfer-transcriptions.html（Spring AI 2.0.2 Reference）

[jinfer](https://qxotic.ai/jinfer) 是来自 [Qxotic AI](https://qxotic.ai) 项目的纯 JVM 推理引擎。
`JinferTranscriptionModel` 实现了 Spring AI 的 `TranscriptionModel`。
它在你的应用 JVM 内使用本地 GGUF 模型进行语音转录，无需 API key 或外部服务。
在 CPU 上，它的转录速度比实时更快。

> **注意**：jinfer 的 Spring AI 集成是由 Qxotic AI 项目维护的外部模块，不属于 Spring AI 仓库。
> 其 artifact 以 `com.qxotic` group 发布到 Maven Central。

## 前置条件 (Prerequisites)

- 与 [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|jinfer 对话模型]]相同的 Java 25、JVM 参数和 Spring Boot 要求。
- classpath 上有一个转录模型族。[NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) 模型由 `jinfer-parakeet` 提供。

## 自动配置 (Auto-configuration)

添加 jinfer Spring Boot 启动器和 Parakeet 模型族。
按照 [jinfer 对话模型](https://docs.spring.io/spring-ai/reference/api/chat/jinfer-chat.html#_auto_configuration)文档所示导入两个 BOM。

```xml
<dependency>
    <groupId>com.qxotic</groupId>
    <artifactId>jinfer-spring-ai-spring-boot-starter</artifactId>
</dependency>
<dependency>
    <groupId>com.qxotic</groupId>
    <artifactId>jinfer-parakeet</artifactId>
</dependency>
```

或者，对于 Gradle：

```groovy
dependencies {
    implementation 'com.qxotic:jinfer-spring-ai-spring-boot-starter'
    implementation 'com.qxotic:jinfer-parakeet'
}
```

### 转录属性 (Transcription Properties)

当设置了 `spring.ai.jinfer.transcription.model` 时，将创建 `JinferTranscriptionModel` bean。
它不使用 `spring.ai.model.audio.transcription` 选择属性。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.jinfer.transcription.model` | 转录模型的本地 GGUF 路径或[模型引用](https://docs.spring.io/spring-ai/reference/api/chat/jinfer-chat.html#_model_references)。设置该属性即创建该 bean。 | - |

```yaml
spring:
  ai:
    jinfer:
      transcription:
        model: mudler/parakeet-cpp-gguf/tdt-0.6b-v3-q8_0.gguf
```

## 运行时选项 (Runtime Options)

`JinferTranscriptionModel` 没有可调选项。
按请求传入 `model` 选项会被拒绝，并抛出 `UnsupportedOperationException`，因为每个实例都绑定到它所加载的 GGUF 文件。

## 音频输入 (Audio Input)

传给模型的 `Resource` 会在本地解码为 16 kHz 单声道音频。
在 JVM 上，解码使用 `javax.sound`，它支持 WAV、AIFF 和 AU。
其他格式（例如 MP3、M4A 或 OGG）会自动回退到 `ffmpeg`，而 `ffmpeg` 必须位于 `PATH` 中。
要始终使用同一种解码器，可设置 `-Djinfer.audioDecoder=ffmpeg` 或 `-Djinfer.audioDecoder=javasound`。
音频默认限制为 60 分钟。可通过 `-Djinfer.codecs.maxAudioMinutes` 提高上限。

```java
String text = transcriptionModel.transcribe(new FileSystemResource("speech.wav"));
```

## 单词时间戳与置信度 (Word Timings and Confidences)

可移植的 `call` 方法仅返回文本。
`JinferTranscriptionModel` 还提供了带类型的 `transcribe(Path)` 和 `transcribe(byte[])` 方法，以及用于已经解码为 jinfer 自身 `com.qxotic.jinfer.media.Media.Audio` 类型（16 kHz 单声道）的音频的 `transcribe(Media.Audio)`。
它们返回 jinfer 完整的 `Transcription`，其中包含每个 token 的时间跨度和置信度，并可通过 `words()` 将 token 分组为单词。

```java
Transcription transcription = jinferTranscriptionModel.transcribe(Path.of("speech.wav"));
System.out.println(transcription.text());
```

`JinferTranscriptionModel` 是线程安全的。并发请求使用各自独立的状态，可以并行运行。

## 手动配置 (Manual Configuration)

依赖 `com.qxotic:jinfer-spring-ai` 和 `com.qxotic:jinfer-parakeet`，然后构建模型：

```java
try (var transcriber = JinferTranscriptionModel.builder()
        .model("mudler/parakeet-cpp-gguf/tdt-0.6b-v3-q8_0.gguf")   // or .modelPath(Path.of("parakeet.gguf"))
        .build()) {

    System.out.println(transcriber.transcribe(new FileSystemResource("speech.wav")));
}
```

`close()` 会阻塞直到正在进行的转录全部结束，然后释放模型权重。

## 相关笔记

- [[Java/Spring AI/Reference/Models/audio/053 Transcription API|语音转录 API]]
- [[Java/Spring AI/Reference/Models/audio/052 Audio Models|音频模型]]
- [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|Qxotic jinfer 对话模型]]
- [[Java/Spring AI/Reference/Models/audio/060 Qxotic jinfer Speech|Qxotic jinfer 语音合成]]
