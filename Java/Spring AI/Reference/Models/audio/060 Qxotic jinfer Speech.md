---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/audio/speech/jinfer-speech.html
status: 已完成
---

# Qxotic jinfer 语音合成 (Qxotic jinfer Speech)

> 原文：https://docs.spring.io/spring-ai/reference/api/audio/speech/jinfer-speech.html（Spring AI 2.0.2 Reference）

## 简介 (Introduction)

[jinfer](https://qxotic.ai/jinfer) 是来自 [Qxotic AI](https://qxotic.ai) 项目的纯 JVM 推理引擎。
`JinferSpeechModel` 实现了 Spring AI 的 `TextToSpeechModel` 和 `StreamingTextToSpeechModel` 接口。
它在你的应用 JVM 内使用本地 GGUF 模型合成语音，无需 API key 或外部服务。

> **注意**：jinfer 的 Spring AI 集成是由 Qxotic AI 项目维护的外部模块，不属于 Spring AI 仓库。
> 其 artifact 以 `com.qxotic` group 发布到 Maven Central。

## 前置条件 (Prerequisites)

- 与 [jinfer 对话模型](https://docs.spring.io/spring-ai/reference/api/chat/jinfer-chat.html#_prerequisites)相同的 Java 25、JVM 参数和 Spring Boot 要求。
- classpath 上有一个语音模型族：

| 模型 (Model) | Artifact | 配套文件 (Companions) |
| --- | --- | --- |
| [Inflect](https://huggingface.co/remixerdec/Inflect-Nano-v2-GGUF)（Nano、Micro） | `jinfer-inflect2` | `lexicon`，即发音词典 |
| [Kokoro](https://huggingface.co/simonfxr/kokoro.cpp-GGUF) | `jinfer-kokoro` | `voice`，即语音文件。另外要求 `PATH` 中有 `espeak-ng`。 |

## 自动配置 (Auto-configuration)

添加 jinfer Spring Boot 启动器和一个语音模型族。
按照 [jinfer 对话模型](https://docs.spring.io/spring-ai/reference/api/chat/jinfer-chat.html#_auto_configuration)文档所示导入两个 BOM。

```xml
<dependency>
    <groupId>com.qxotic</groupId>
    <artifactId>jinfer-spring-ai-spring-boot-starter</artifactId>
</dependency>
<dependency>
    <groupId>com.qxotic</groupId>
    <artifactId>jinfer-inflect2</artifactId>
</dependency>
```

或者，对于 Gradle：

```groovy
dependencies {
    implementation 'com.qxotic:jinfer-spring-ai-spring-boot-starter'
    implementation 'com.qxotic:jinfer-inflect2'
}
```

## 语音属性 (Speech Properties)

当设置了 `spring.ai.jinfer.speech.model` 时，将创建 `JinferSpeechModel` bean。
它不使用 `spring.ai.model.audio.speech` 选择属性。

| 属性 (Property) | 描述 (Description) | 默认值 |
| --- | --- | --- |
| `spring.ai.jinfer.speech.model` | 语音模型的本地 GGUF 路径或[模型引用](https://docs.spring.io/spring-ai/reference/api/chat/jinfer-chat.html#_model_references)。设置该属性即创建该 bean。 | - |
| `spring.ai.jinfer.speech.companions.<capability>` | 模型的辅助文件，以路径或模型引用的形式给出：Inflect 用 `lexicon`，Kokoro 用 `voice`。 | - |
| `spring.ai.jinfer.speech.speed` | 播放速度的乘数。未设置时使用模型自身的节奏。 | - |
| `spring.ai.jinfer.speech.max-input-chars` | 在合成开始前拒绝超过该字符数的输入文本。合成开销随输入长度增长，因此不设上限会让单个请求长时间占用 CPU。`0` 表示采用 OpenAI 的 4096 字符限制。 | `0` |

```yaml
spring:
  ai:
    jinfer:
      speech:
        model: remixerdec/Inflect-Nano-v2-GGUF:Q8_0
        companions:
          lexicon: remixerdec/Inflect-Nano-v2-GGUF/lexicon.bin
```

## 运行时选项 (Runtime Options)

请求使用可移植的 `TextToSpeechOptions`。
在这些选项中，`JinferSpeechModel` 仅支持 `speed`。

`voice`、`model` 和 `format` 选项会被拒绝并抛出 `UnsupportedOperationException`，而不是被静默忽略：

- 语音由所加载的模型固定。要使用另一种语音，请加载其他模型或语音配套文件。
- 每个实例都绑定到它所加载的 GGUF 文件。
- 输出格式是固定的：`call` 返回 WAV，`stream` 返回原始 PCM16。

```java
TextToSpeechResponse response = textToSpeechModel.call(new TextToSpeechPrompt(
    "Hello from local Java inference.",
    TextToSpeechOptions.builder().speed(1.1).build()));
```

## 输出格式 (Output Format)

- `call` 返回完整的 WAV 文件。
- `stream` 依次输出无头（headerless）、小端序 PCM16 音频的数据块。数据块按顺序输出，可能包含静音，并且不一定与句子对齐。取消订阅将停止合成。

每个响应都以整数元数据的形式携带播放参数，键为 `JinferSpeechModel.SAMPLE_RATE`（Hz）和 `JinferSpeechModel.CHANNELS`。

```java
byte[] wav = textToSpeechModel.call("Hello from local Java inference.");
Files.write(Path.of("hello.wav"), wav);

textToSpeechModel.stream(new TextToSpeechPrompt("Hello again."))
    .doOnNext(response -> System.out.printf("%d PCM bytes at %s Hz%n",
        response.getResult().getOutput().length,
        response.getMetadata().get(JinferSpeechModel.SAMPLE_RATE)))
    .blockLast();
```

在 WebFlux 应用中，请从处理器（handler）返回该 `Flux`。
只在命令式边界处阻塞（例如上面的独立示例），绝不要在事件循环线程上阻塞。

`JinferSpeechModel` 是线程安全的。并发请求使用各自独立的合成状态，可以并行运行。

## 手动配置 (Manual Configuration)

依赖 `com.qxotic:jinfer-spring-ai` 和一个语音模型族，然后构建模型：

```java
try (var speech = JinferSpeechModel.builder()
        .model("remixerdec/Inflect-Nano-v2-GGUF:Q8_0")
        .companion("lexicon", "remixerdec/Inflect-Nano-v2-GGUF/lexicon.bin")
        .build()) {

    Files.write(Path.of("hello.wav"), speech.call("Hello from local Java inference."));
}
```

Kokoro 以同样的方式把语音作为配套文件传入：

```java
try (var speech = JinferSpeechModel.builder()
        .model("simonfxr/kokoro.cpp-GGUF:Q8_0")
        .companion("voice", "simonfxr/kokoro.cpp-GGUF/voices/kokoro-voice-af_heart.gguf")
        .build()) {

    Files.write(Path.of("kokoro.wav"), speech.call("Hello from Kokoro."));
}
```

`close()` 会阻塞直到正在进行的合成全部结束，然后释放模型权重。

## 相关笔记

- [[Java/Spring AI/Reference/Models/audio/057 Text-to-Speech API|文本转语音 API]]
- [[Java/Spring AI/Reference/Models/audio/052 Audio Models|音频模型]]
- [[Java/Spring AI/Reference/Models/audio/056 Qxotic jinfer Transcription|Qxotic jinfer 转录]]
- [[Java/Spring AI/Reference/Models/chat/031 Qxotic jinfer|Qxotic jinfer 对话模型]]
