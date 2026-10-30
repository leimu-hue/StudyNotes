---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/audio/transcriptions.html
status: 已完成
---

# 语音转录 API (Transcription API)

> 原文：https://docs.spring.io/spring-ai/reference/api/audio/transcriptions.html（Spring AI 2.0.2 Reference）

Spring AI 通过 `TranscriptionModel` 接口提供了统一的语音转文本（Speech-to-Text）转录 API。这让你可以编写在不同转录提供商之间均可工作的可移植代码。

## 支持的提供商 (Supported Providers)

- [[Java/Spring AI/Reference/Models/audio/055 OpenAI Transcription|OpenAI's Whisper API]]
- [[Java/Spring AI/Reference/Models/audio/056 Qxotic jinfer Transcription|Qxotic jinfer Transcriptions (local, in-JVM)]]

## 通用接口 (Common Interface)

所有转录提供商都实现以下共享接口：

### 转录模型 (TranscriptionModel)

`TranscriptionModel` 接口提供了将音频转换为文本的方法：

```java
public interface TranscriptionModel extends Model<AudioTranscriptionPrompt, AudioTranscriptionResponse> {

    /**
     * Transcribes the audio from the given prompt.
     */
    AudioTranscriptionResponse call(AudioTranscriptionPrompt transcriptionPrompt);

    /**
     * A convenience method for transcribing an audio resource.
     */
    default String transcribe(Resource resource) {
        AudioTranscriptionPrompt prompt = new AudioTranscriptionPrompt(resource);
        return this.call(prompt).getResult().getOutput();
    }

    /**
     * A convenience method for transcribing an audio resource with options.
     */
    default String transcribe(Resource resource, AudioTranscriptionOptions options) {
        AudioTranscriptionPrompt prompt = new AudioTranscriptionPrompt(resource, options);
        return this.call(prompt).getResult().getOutput();
    }
}
```

### 音频转录提示词 (AudioTranscriptionPrompt)

`AudioTranscriptionPrompt` 类封装了输入的音频和选项：

```java
Resource audioFile = new FileSystemResource("/path/to/audio.mp3");
AudioTranscriptionPrompt prompt = new AudioTranscriptionPrompt(
    audioFile,
    options
);
```

### 音频转录响应 (AudioTranscriptionResponse)

`AudioTranscriptionResponse` 类包含转录出的文本和元数据：

```java
AudioTranscriptionResponse response = model.call(prompt);
String transcribedText = response.getResult().getOutput();
AudioTranscriptionResponseMetadata metadata = response.getMetadata();
```

## 编写与提供商无关的代码 (Writing Provider-Agnostic Code)

共享转录接口的关键优势之一，是能够编写无需修改即可与任何转录提供商配合工作的代码。实际使用的提供商（例如 OpenAI）由你的 Spring Boot 配置决定，从而让你无需改动应用代码即可切换提供商。

### 基础服务示例 (Basic Service Example)

共享接口让你可以编写与任何转录提供商配合工作的代码：

```java
@Service
public class TranscriptionService {

    private final TranscriptionModel transcriptionModel;

    public TranscriptionService(TranscriptionModel transcriptionModel) {
        this.transcriptionModel = transcriptionModel;
    }

    public String transcribeAudio(Resource audioFile) {
        return transcriptionModel.transcribe(audioFile);
    }

    public String transcribeWithOptions(Resource audioFile, AudioTranscriptionOptions options) {
        AudioTranscriptionPrompt prompt = new AudioTranscriptionPrompt(audioFile, options);
        AudioTranscriptionResponse response = transcriptionModel.call(prompt);
        return response.getResult().getOutput();
    }
}
```

该服务可以与 OpenAI 或任何其他转录提供商无缝协作，实际实现由你的 Spring Boot 配置决定。

## 提供商特定功能 (Provider-Specific Features)

尽管共享接口提供了可移植性，但每个提供商也通过提供商特定的选项类（例如 `OpenAiAudioTranscriptionOptions`）提供特定功能。这些类实现了 `AudioTranscriptionOptions` 接口，同时增加了提供商特定的能力。

关于提供商特定功能的详细信息，请参阅各个提供商的文档页面。

## 相关笔记

- [[Java/Spring AI/Reference/Models/audio/052 Audio Models|音频模型]]
- [[Java/Spring AI/Reference/Models/audio/055 OpenAI Transcription|OpenAI 转录]]
- [[Java/Spring AI/Reference/Models/audio/056 Qxotic jinfer Transcription|Qxotic jinfer 转录]]
- [[Java/Spring AI/Reference/Models/audio/057 Text-to-Speech API|文本转语音 API]]
