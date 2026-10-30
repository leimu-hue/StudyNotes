---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/structured-output/converters.html
status: 已完成
---

# 输出转换器 (Output Converters)

> 原文：https://docs.spring.io/spring-ai/reference/api/structured-output/converters.html（Spring AI 2.0.2 Reference）

[[Java/Spring AI/Reference/Structured Output/009 Structured Output|高层的 `.entity(...)` API]] 是构建在 `StructuredOutputConverter` 抽象之上的。大多数应用永远不会直接接触它。当你需要以下能力时，才会用到这个更底层的 API：

- 解析内置转换器无法接受的输出（例如被 markdown 代码围栏包裹的 JSON）；
- 生成非 JSON 格式，例如 YAML 或 CSV；
- 直接对底层的 [[Java/Spring AI/Reference/Models/015 Chat Models|`ChatModel`]] API 使用转换器。

Spring AI `Structured Output Converters` 会把 LLM 输出转换为结构化格式。如下图所示，这种方式围绕 LLM 文本补全端点运作：

![结构化输出转换器架构](https://docs.spring.io/spring-ai/reference/_images/structured-output-architecture.jpg)

结构化输出转换器在 LLM 调用之前和之后都发挥作用。调用之前，转换器会向提示词追加格式说明，引导模型生成期望的输出结构。调用之后，转换器解析模型的文本输出，并将其映射为结构化类型的实例。

> **提示**：`StructuredOutputConverter` 是一种尽力而为（best effort）的手段，用于把模型输出转换为结构化输出。AI 模型并不保证按要求返回结构化输出。可以考虑将它和[[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction|schema 校验]]结合使用，以确保模型输出符合预期。

> **提示**：`StructuredOutputConverter` 不会用于 LLM 的[[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用（Tool Calling）]]，因为该功能默认本身就提供结构化输出。

## 结构化输出 API (Structured Output API)

`StructuredOutputConverter` 接口让你能够获取结构化输出，例如把基于文本的 AI 模型输出映射到一个 Java 类或一个值数组。接口定义如下：

```java
public interface StructuredOutputConverter<T> extends Converter<String, T>, FormatProvider {

    /**
     * Returns the JSON schema for the structured output of an LLM call,
     * or NO_JSON_SCHEMA ("") if not available.
     */
    default String getJsonSchema() {
        return NO_JSON_SCHEMA;
    }

}
```

它组合了 Spring 的 [Converter<String, T>](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/convert/converter/Converter.html) 接口与 `FormatProvider` 接口：

```java
public interface FormatProvider {
    String getFormat();
}
```

下图展示了使用结构化输出 API 时的数据流。

![结构化输出 API](https://docs.spring.io/spring-ai/reference/_images/structured-output-api.jpg)

`FormatProvider` 向 AI 模型提供具体的格式指南，使其能够产生可借助 `Converter` 转换为指定目标类型 `T` 的文本输出。下面是一个此类格式说明的示例：

```none
  Your response should be in JSON format.
  The data structure for the JSON should match this Java class: java.util.HashMap
  Do not include any explanations, only provide a RFC8259 compliant JSON response following this format without deviation.
```

格式说明通常借助 [[Java/Spring AI/Reference/007 Prompts|PromptTemplate]] 追加到用户输入的末尾，如下所示：

```java
    StructuredOutputConverter outputConverter = ...
    String userInputTemplate = """
        ... user text input ....
        {format}
        """; // user input with a "format" placeholder.
    Prompt prompt = new Prompt(
            PromptTemplate.builder()
                    .template(this.userInputTemplate)
                    .variables(Map.of(..., "format", this.outputConverter.getFormat())) // replace the "format" placeholder with the converter's format.
                    .build().createMessage()
    );
```

`Converter<String, T>` 负责把模型的输出文本转换为指定类型 `T` 的实例。

### `getJsonSchema()` 的作用 (The Role of `getJsonSchema()`)

`getJsonSchema()` 在 2.0 中作为 `StructuredOutputConverter` 上的默认方法加入，它是让转换器能够参与 [[Java/Spring AI/Reference/Structured Output/011 Provider-Native Structured Output|`useProviderStructuredOutput()`]] 和 [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction|`validateSchema()`]] 的桥梁。实现它并返回你的 schema（通常通过委托给 `BeanOutputConverter` 完成），这两个开关就都能生效；若保持默认实现，则这两个开关对该转换器而言都是空操作（no-op）。

### 可用的转换器 (Available Converters)

Spring AI 提供了 `AbstractConversionServiceOutputConverter`、`AbstractMessageOutputConverter`、`BeanOutputConverter`、`MapOutputConverter` 和 `ListOutputConverter` 等实现：

![结构化输出类层次结构](https://docs.spring.io/spring-ai/reference/_images/structured-output-hierarchy4.jpg)

- `AbstractConversionServiceOutputConverter<T>` —— 提供预先配置好的 [GenericConversionService](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/convert/support/GenericConversionService.html)，用于把 LLM 输出转换为期望的格式。不提供默认的 `FormatProvider` 实现。
- `AbstractMessageOutputConverter<T>` —— 提供预先配置好的 [MessageConverter](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jms/support/converter/MessageConverter.html)，用于把 LLM 输出转换为期望的格式。不提供默认的 `FormatProvider` 实现。
- `BeanOutputConverter<T>` —— 使用指定的 Java 类（例如某个 Bean）或 [ParameterizedTypeReference](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/ParameterizedTypeReference.html) 进行配置，该转换器使用一个 `FormatProvider` 实现，指示 AI 模型生成符合由指定 Java 类推导出的 `DRAFT_2020_12` JSON Schema 的 JSON 响应。随后它使用 `JsonMapper` 把 JSON 输出反序列化为目标类的 Java 对象实例。
- `MapOutputConverter` —— 扩展了 `AbstractMessageOutputConverter` 的功能，提供一个 `FormatProvider` 实现，引导 AI 模型生成符合 RFC8259 的 JSON 响应。此外，它还包含一个转换器实现，利用所提供的 `MessageConverter` 把 JSON 载荷转换为 `java.util.Map<String, Object>` 实例。
- `ListOutputConverter` —— 扩展了 `AbstractConversionServiceOutputConverter`，并包含一个为逗号分隔列表输出量身定制的 `FormatProvider` 实现。该转换器实现使用所提供的 `ConversionService` 把模型文本输出转换为 `java.util.List`。

## 使用转换器 (Using Converters)

以下各节展示如何使用可用的转换器来生成结构化输出。每种用法都会同时给出基于高层 `ChatClient` API 和底层 `ChatModel` API 的写法。

### Bean 输出转换器 (Bean Output Converter)

下面的示例展示如何使用 `BeanOutputConverter` 生成某位演员的电影作品列表。

表示演员电影作品的目标 record：

```java
record ActorsFilms(String actor, List<String> movies) {
}
```

下面是通过高层、流畅式的 `ChatClient` API 应用 `BeanOutputConverter` 的方式：

```java
ActorsFilms actorsFilms = ChatClient.create(chatModel).prompt()
        .user(u -> u.text("Generate the filmography of 5 movies for {actor}.")
                    .param("actor", "Tom Hanks"))
        .call()
        .entity(ActorsFilms.class);
```

或者直接使用底层 `ChatModel` API：

```java
BeanOutputConverter<ActorsFilms> beanOutputConverter =
    new BeanOutputConverter<>(ActorsFilms.class);

String format = this.beanOutputConverter.getFormat();

String actor = "Tom Hanks";

String template = """
        Generate the filmography of 5 movies for {actor}.
        {format}
        """;

Generation generation = chatModel.call(
    PromptTemplate.builder().template(this.template).variables(Map.of("actor", this.actor, "format", this.format)).build().create()).getResult();

ActorsFilms actorsFilms = this.beanOutputConverter.convert(this.generation.getOutput().getText());
```

#### 生成 schema 中的属性顺序 (Property Ordering in Generated Schema)

`BeanOutputConverter` 通过 `@JsonPropertyOrder` 注解支持在生成的 JSON schema 中自定义属性顺序。该注解允许你指定属性在 schema 中出现的精确顺序，而不受它们在类或 record 中声明顺序的影响。

例如，要确保 `ActorsFilms` record 中属性按特定顺序排列：

```java
@JsonPropertyOrder({"actor", "movies"})
record ActorsFilms(String actor, List<String> movies) {}
```

该注解对 record 和普通 Java 类都有效。

#### 泛型 Bean 类型 (Generic Bean Types)

使用 `ParameterizedTypeReference` 构造函数可以指定更复杂的目标类结构。例如，表示一个演员及其电影作品的列表：

```java
List<ActorsFilms> actorsFilms = ChatClient.create(chatModel).prompt()
        .user("Generate the filmography of 5 movies for Tom Hanks and Bill Murray.")
        .call()
        .entity(new ParameterizedTypeReference<List<ActorsFilms>>() {});
```

或者直接使用底层 `ChatModel` API：

```java
BeanOutputConverter<List<ActorsFilms>> outputConverter = new BeanOutputConverter<>(
        new ParameterizedTypeReference<List<ActorsFilms>>() { });

String format = this.outputConverter.getFormat();
String template = """
        Generate the filmography of 5 movies for Tom Hanks and Bill Murray.
        {format}
        """;

Prompt prompt = PromptTemplate.builder().template(this.template).variables(Map.of("format", this.format)).build().create();

Generation generation = chatModel.call(this.prompt).getResult();

List<ActorsFilms> actorsFilms = this.outputConverter.convert(this.generation.getOutput().getText());
```

### Map 输出转换器 (Map Output Converter)

下面的代码片段展示如何使用 `MapOutputConverter` 把模型输出转换为 map 中的一组数字列表。

```java
Map<String, Object> result = ChatClient.create(chatModel).prompt()
        .user(u -> u.text("Provide me a List of {subject}")
                    .param("subject", "an array of numbers from 1 to 9 under they key name 'numbers'"))
        .call()
        .entity(new ParameterizedTypeReference<Map<String, Object>>() {});
```

或者直接使用底层 `ChatModel` API：

```java
MapOutputConverter mapOutputConverter = new MapOutputConverter();

String format = this.mapOutputConverter.getFormat();
String template = """
        Provide me a List of {subject}
        {format}
        """;

Prompt prompt = PromptTemplate.builder().template(this.template)
.variables(Map.of("subject", "an array of numbers from 1 to 9 under they key name 'numbers'", "format", this.format)).build().create();

Generation generation = chatModel.call(this.prompt).getResult();

Map<String, Object> result = this.mapOutputConverter.convert(this.generation.getOutput().getText());
```

### List 输出转换器 (List Output Converter)

下面的代码片段展示如何使用 `ListOutputConverter` 把模型输出转换为一份冰淇淋口味列表。

```java
List<String> flavors = ChatClient.create(chatModel).prompt()
                .user(u -> u.text("List five {subject}")
                            .param("subject", "ice cream flavors"))
                .call()
                .entity(new ListOutputConverter(new DefaultConversionService()));
```

或者直接使用底层 `ChatModel` API：

```java
ListOutputConverter listOutputConverter = new ListOutputConverter(new DefaultConversionService());

String format = this.listOutputConverter.getFormat();
String template = """
        List five {subject}
        {format}
        """;

Prompt prompt = PromptTemplate.builder().template(this.template).variables(Map.of("subject", "ice cream flavors", "format", this.format)).build().create();

Generation generation = this.chatModel.call(this.prompt).getResult();

List<String> list = this.listOutputConverter.convert(this.generation.getOutput().getText());
```

## 自定义转换器 (Custom Converters)

内置的 `BeanOutputConverter` 很严格：它期望模型的响应是可解析的 JSON，仅此而已。但模型经常把 JSON 包裹在 markdown 代码围栏中：

````none
Here's the filmography:
```json
{ "actor": "Tom Hanks", "movies": ["Forrest Gump", "Cast Away"] }
```
````

`BeanOutputConverter` 会在 "Here's" 的第一个 `H` 处抛出异常。常见的修复办法是编写一个自定义转换器，在委托给默认解析器之前先剥离围栏并提取 JSON：

```java
public class LenientJsonOutputConverter<T> implements StructuredOutputConverter<T> {

    private static final Pattern FENCE = Pattern.compile("```(?:json)?\\s*([\\s\\S]*?)```");

    private final BeanOutputConverter<T> delegate;

    public LenientJsonOutputConverter(Class<T> targetType) {
        this.delegate = new BeanOutputConverter<>(targetType);
    }

    @Override public String getFormat()     { return delegate.getFormat(); }
    @Override public String getJsonSchema() { return delegate.getJsonSchema(); }

    @Override
    public T convert(String source) {
        var matcher = FENCE.matcher(source);
        String json = matcher.find() ? matcher.group(1).trim() : source.trim();
        return delegate.convert(json);
    }
}
```

把它传给 `.entity(...)` 而不是传一个 `Class`：

```java
ActorsFilms films = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(new LenientJsonOutputConverter<>(ActorsFilms.class));
```

由于该转换器把 `getJsonSchema()` 委托给底层的 `BeanOutputConverter`，两个可靠性开关仍然有效——[[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction|`validateSchema()`]] 和 [[Java/Spring AI/Reference/Structured Output/011 Provider-Native Structured Output|`useProviderStructuredOutput()`]] 作用于与默认转换器相同的 schema。参见上文“`getJsonSchema()` 的作用”。

### 非 JSON 格式 (Non-JSON Formats)

对于 JSON 无法覆盖的格式——配置生成器用的 YAML、数据抽取用的 CSV——请从头实现 `StructuredOutputConverter`：编写你自己的 `getFormat()` 提示词和你自己的 `convert(...)` 解析器。保留 `getJsonSchema()` 的默认实现，两个可靠性开关就会置身事外——此时基于提示词的路径与内置转换器的行为一致。

## 相关笔记

- [[Java/Spring AI/Reference/Structured Output/009 Structured Output]]
- [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction]]
- [[Java/Spring AI/Reference/Structured Output/011 Provider-Native Structured Output]]
- [[Java/Spring AI/Reference/Models/015 Chat Models]]
- [[Java/Spring AI/Reference/007 Prompts]]
