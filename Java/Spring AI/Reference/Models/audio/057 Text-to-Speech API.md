---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/audio/speech.html
status: 已完成
---

# 文本转语音 API (Text-to-Speech API)

> 原文：https://docs.spring.io/spring-ai/reference/api/audio/speech.html（Spring AI 2.0.2 Reference）

Spring AI 通过 `TextToSpeechModel` 和 `StreamingTextToSpeechModel` 接口为文本转语音（TTS）提供了统一的 API。这让你可以编写在不同 TTS 提供商之间均可工作的可移植代码。

## 支持的提供商 (Supported Providers)

- [[Java/Spring AI/Reference/Models/audio/058 OpenAI Speech|OpenAI's Speech API]]
- [[Java/Spring AI/Reference/Models/audio/059 ElevenLabs Speech|Eleven Labs Text-To-Speech API]]
- [[Java/Spring AI/Reference/Models/audio/060 Qxotic jinfer Speech|Qxotic jinfer Text-To-Speech (local, in-JVM)]]

## 通用接口 (Common Interface)

所有 TTS 提供商都实现以下共享接口：

### 文本转语音模型 (TextToSpeechModel)

`TextToSpeechModel` 接口提供了将文本转换为语音的方法：

```java
public interface TextToSpeechModel extends Model<TextToSpeechPrompt, TextToSpeechResponse>, StreamingTextToSpeechModel {

    /**
     * Converts text to speech with default options.
     */
    default byte[] call(String text) {
        // Default implementation
    }

    /**
     * Converts text to speech with custom options.
     */
    TextToSpeechResponse call(TextToSpeechPrompt prompt);

    /**
     * Returns the default options for this model.
     */
    default TextToSpeechOptions getOptions() {
        // Default implementation
    }
}
```

### 流式文本转语音模型 (StreamingTextToSpeechModel)

`StreamingTextToSpeechModel` 接口提供了实时流式传输音频的方法：

```java
@FunctionalInterface
public interface StreamingTextToSpeechModel extends StreamingModel<TextToSpeechPrompt, TextToSpeechResponse> {

    /**
     * Streams text-to-speech responses with metadata.
     */
    Flux<TextToSpeechResponse> stream(TextToSpeechPrompt prompt);

    /**
     * Streams audio bytes for the given text.
     */
    default Flux<byte[]> stream(String text) {
        // Default implementation
    }
}
```

### 文本转语音提示词 (TextToSpeechPrompt)

`TextToSpeechPrompt` 类封装了输入文本和选项：

```java
TextToSpeechPrompt prompt = new TextToSpeechPrompt(
    "Hello, this is a text-to-speech example.",
    options
);
```

### 文本转语音响应 (TextToSpeechResponse)

`TextToSpeechResponse` 类包含生成的音频和元数据：

```java
TextToSpeechResponse response = model.call(prompt);
byte[] audioBytes = response.getResult().getOutput();
TextToSpeechResponseMetadata metadata = response.getMetadata();
```

## 编写与提供商无关的代码 (Writing Provider-Agnostic Code)

共享 TTS 接口的关键优势之一，是能够编写无需修改即可与任何 TTS 提供商配合工作的代码。实际使用的提供商（OpenAI、ElevenLabs 等）由你的 Spring Boot 配置决定，从而让你无需改动应用代码即可切换提供商。

### 基础服务示例 (Basic Service Example)

共享接口让你可以编写与任何 TTS 提供商配合工作的代码：

```java
@Service
public class NarrationService {

    private final TextToSpeechModel textToSpeechModel;

    public NarrationService(TextToSpeechModel textToSpeechModel) {
        this.textToSpeechModel = textToSpeechModel;
    }

    public byte[] narrate(String text) {
        // Works with any TTS provider
        return textToSpeechModel.call(text);
    }

    public byte[] narrateWithOptions(String text, TextToSpeechOptions options) {
        TextToSpeechPrompt prompt = new TextToSpeechPrompt(text, options);
        TextToSpeechResponse response = textToSpeechModel.call(prompt);
        return response.getResult().getOutput();
    }
}
```

该服务可以与 OpenAI、ElevenLabs 或任何其他 TTS 提供商无缝协作，实际实现由你的 Spring Boot 配置决定。

### 高级示例：多提供商支持 (Advanced Example: Multi-Provider Support)

你可以构建同时支持多个 TTS 提供商的应用：

```java
@Service
public class MultiProviderNarrationService {

    private final Map<String, TextToSpeechModel> providers;

    public MultiProviderNarrationService(List<TextToSpeechModel> models) {
        // Spring will inject all available TextToSpeechModel beans
        this.providers = models.stream()
            .collect(Collectors.toMap(
                model -> model.getClass().getSimpleName(),
                model -> model
            ));
    }

    public byte[] narrateWithProvider(String text, String providerName) {
        TextToSpeechModel model = providers.get(providerName);
        if (model == null) {
            throw new IllegalArgumentException("Unknown provider: " + providerName);
        }
        return model.call(text);
    }

    public Set<String> getAvailableProviders() {
        return providers.keySet();
    }
}
```

### 流式音频示例 (Streaming Audio Example)

共享接口同样支持实时音频生成的流式传输：

```java
@Service
public class StreamingNarrationService {

    private final TextToSpeechModel textToSpeechModel;

    public StreamingNarrationService(TextToSpeechModel textToSpeechModel) {
        this.textToSpeechModel = textToSpeechModel;
    }

    public Flux<byte[]> streamNarration(String text) {
        // TextToSpeechModel extends StreamingTextToSpeechModel
        return textToSpeechModel.stream(text);
    }

    public Flux<TextToSpeechResponse> streamWithMetadata(String text, TextToSpeechOptions options) {
        TextToSpeechPrompt prompt = new TextToSpeechPrompt(text, options);
        return textToSpeechModel.stream(prompt);
    }
}
```

### REST 控制器示例 (REST Controller Example)

使用与提供商无关的 TTS 构建 REST API：

```java
@RestController
@RequestMapping("/api/tts")
public class TextToSpeechController {

    private final TextToSpeechModel textToSpeechModel;

    public TextToSpeechController(TextToSpeechModel textToSpeechModel) {
        this.textToSpeechModel = textToSpeechModel;
    }

    @PostMapping(value = "/synthesize", produces = "audio/mpeg")
    public ResponseEntity<byte[]> synthesize(@RequestBody SynthesisRequest request) {
        byte[] audio = textToSpeechModel.call(request.text());
        return ResponseEntity.ok()
            .contentType(MediaType.parseMediaType("audio/mpeg"))
            .header("Content-Disposition", "attachment; filename=\"speech.mp3\"")
            .body(audio);
    }

    @GetMapping(value = "/stream", produces = MediaType.APPLICATION_OCTET_STREAM_VALUE)
    public Flux<byte[]> streamSynthesis(@RequestParam String text) {
        return textToSpeechModel.stream(text);
    }

    record SynthesisRequest(String text) {}
}
```

### 将流作为阻塞式 `InputStream` 消费 (Consuming the Stream as a Blocking `InputStream`)

有些 API 只接受 `java.io.InputStream`，而不接受响应式的 `Flux`。
音频播放库，或以阻塞 I/O 增量写入磁盘的代码，就是典型例子。
把 `Flux<byte[]>` 桥接成 `InputStream` 很直接，但有必要准确说明这种桥接究竟能保证什么。

一个行为良好的桥接应当一次只从 `Flux` 请求一个数据块，因此它在 `InputStream` 消费者已读取的数据之外，最多只会多缓冲一个已经收到的数据块。
它还应当在 `InputStream` 尚未读到流结束就被关闭时取消底层订阅，这样提前停止的消费者（例如中止播放）就会立即释放提供商连接，而不是让连接一直运行到响应本应结束为止。
基于 `Flux#toIterable()` 构建的桥接无法提供第二个特性，因为其迭代器没有暴露取消订阅的方式。
通过 `reactor.core.publisher.BaseSubscriber` 进行桥接则可以同时具备这两个特性：在 `hookOnNext` 中一次请求一个元素，并在 `close()` 中通过 `Subscriber.dispose()` 取消。

暂停 `InputStream` 消费者确实会向那些客户端使用 HTTP/2 的提供商（例如 OpenAI）传播真实的背压。
底层传输层 OkHttp 只有在应用代码真正读取已缓冲的字节之后，才会发送 `WINDOW_UPDATE` 帧来告诉服务端发送更多数据，因此停滞的消费者最终会阻止服务端在该连接上继续发送数据。
这种效果是真实的，但粒度较粗：它要等累积的未读数据达到整个 HTTP/2 流控窗口的容量（通常是几十 KB）之后才会生效，而不是只等一个未读数据块。
它也只保证传输层停止发送；至于某个提供商的后端在发送缓冲区填满后是否真的会降低音频生成速度，而不是继续在服务端缓冲，这取决于具体提供商，不是客户端桥接能够控制或验证的。

> **提示**：一个完整且经过测试的参考实现 `FluxInputStream` 位于 `spring-ai-openai` 模块测试源码中的 `OpenAiAudioSpeechModelIT`。

### 基于配置的提供商选择 (Configuration-Based Provider Selection)

使用 Spring profile 或属性在提供商之间切换：

```yaml
# application-openai.yml
spring:
  ai:
    model:
      audio:
        speech: openai
    openai:
      api-key: ${OPENAI_API_KEY}
      audio:
        speech:
          options:
            model: gpt-4o-mini-tts
            voice: alloy

# application-elevenlabs.yml
spring:
  ai:
    model:
      audio:
        speech: elevenlabs
    elevenlabs:
      api-key: ${ELEVENLABS_API_KEY}
      tts:
        options:
          model-id: eleven_turbo_v2_5
          voice-id: your_voice_id
```

然后激活所需的提供商：

```bash
# Use OpenAI
java -jar app.jar --spring.profiles.active=openai

# Use ElevenLabs
java -jar app.jar --spring.profiles.active=elevenlabs
```

### 使用可移植选项 (Using Portable Options)

为了获得最大可移植性，只使用常见的 `TextToSpeechOptions` 接口方法：

```java
@Service
public class PortableNarrationService {

    private final TextToSpeechModel textToSpeechModel;

    public PortableNarrationService(TextToSpeechModel textToSpeechModel) {
        this.textToSpeechModel = textToSpeechModel;
    }

    public byte[] createPortableNarration(String text) {
        // Use provider's default options for maximum portability
        TextToSpeechOptions options = textToSpeechModel.getOptions();
        TextToSpeechPrompt prompt = new TextToSpeechPrompt(text, options);
        TextToSpeechResponse response = textToSpeechModel.call(prompt);
        return response.getResult().getOutput();
    }
}
```

### 使用提供商特定功能 (Working with Provider-Specific Features)

当你需要提供商特定功能时，仍然可以在保持代码库可移植的同时使用它们：

```java
@Service
public class FlexibleNarrationService {

    private final TextToSpeechModel textToSpeechModel;

    public FlexibleNarrationService(TextToSpeechModel textToSpeechModel) {
        this.textToSpeechModel = textToSpeechModel;
    }

    public byte[] narrate(String text, TextToSpeechOptions baseOptions) {
        TextToSpeechOptions options = baseOptions;

        // Apply provider-specific optimizations if available
        if (textToSpeechModel instanceof OpenAiAudioSpeechModel) {
            options = OpenAiAudioSpeechOptions.builder()
                .from(baseOptions)
                .model("gpt-4o-tts")  // OpenAI-specific: use high-quality model
                .speed(1.0)
                .build();
        } else if (textToSpeechModel instanceof ElevenLabsTextToSpeechModel) {
            // ElevenLabs-specific options could go here
        }

        TextToSpeechPrompt prompt = new TextToSpeechPrompt(text, options);
        TextToSpeechResponse response = textToSpeechModel.call(prompt);
        return response.getResult().getOutput();
    }
}
```

### 可移植代码的最佳实践 (Best Practices for Portable Code)

1. **依赖接口**：始终注入 `TextToSpeechModel`，而不是具体实现
2. **使用通用选项**：坚持使用 `TextToSpeechOptions` 接口方法以获得最大可移植性
3. **优雅处理元数据**：不同提供商返回不同的元数据，请以通用方式处理
4. **使用多个提供商测试**：确保你的代码至少能与两个 TTS 提供商配合工作
5. **记录提供商假设**：如果你依赖特定提供商的行为，请清晰地记录下来

## 提供商特定功能 (Provider-Specific Features)

尽管共享接口提供了可移植性，但每个提供商也通过提供商特定的选项类（例如 `OpenAiAudioSpeechOptions`、`ElevenLabsSpeechOptions`）提供特定功能。这些类实现了 `TextToSpeechOptions` 接口，同时增加了提供商特定的能力。

## 相关笔记

- [[Java/Spring AI/Reference/Models/audio/052 Audio Models|音频模型]]
- [[Java/Spring AI/Reference/Models/audio/058 OpenAI Speech|OpenAI 语音合成]]
- [[Java/Spring AI/Reference/Models/audio/059 ElevenLabs Speech|ElevenLabs 语音合成]]
- [[Java/Spring AI/Reference/Models/audio/053 Transcription API|语音转录 API]]
