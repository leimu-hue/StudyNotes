---
created: 2026-10-28
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chatclient.html
status: 已完成
---

# 聊天客户端 API (Chat Client API)

> 原文：https://docs.spring.io/spring-ai/reference/api/chatclient.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **新增 Finish Reason 类别**：`ChatGenerationMetadata.getFinishReasonCategory()` 把提供商的 finish reason 归一化为 `FinishReasonCategory`（`COMPLETED`/`TRUNCATED`/`TOOL_CALL`/`FILTERED`/`OTHER`/`UNSPECIFIED`），`ChatResponse.hasFinishReasonCategory(...)` 检查响应的所有生成；`getFinishReason()` 仍返回提供商原始名称。
> - **`entity(...)` 对被过滤响应抛异常**：当生成以 `FILTERED` 类别结束（如 `content_filter`、`refusal`、`SAFETY`）且文本为空或无法转换时，`entity(...)` 抛出 `ContentFilteredException`（携带 finish reason、文本和响应）；`responseEntity(...)` 返回实体为 `null` 的响应。
> - **Guardrail 拒答被标记**：`SafeGuardAdvisor` 的失败响应 finish reason 为 `GuardrailRefusal.FINISH_REASON`（`guardrailRefusal`），`entity(...)` 对它抛出 `GuardrailRefusalException`（`ContentFilteredException` 子类，用 `getRefusal()` 读取拒答）。
> - **`StructuredOutputValidationAdvisor`** 不再对被过滤/拒答响应重复请求模型。
> - **对话记忆弃用**：`MessageChatMemoryAdvisor` 等 `ChatMemory` API 自 2.1 起弃用，改用会话记忆（Session Memory），参见 [[064 Chat Memory|对话记忆]]。

`ChatClient` 提供了一个流畅式（fluent）API，用于与 AI 模型通信。它同时支持同步和流式（streaming）两种编程模型。

> 参见本文档末尾的[实现说明](#_implementation_notes)，其中讨论了 `ChatClient` 中命令式与响应式编程模型混合使用的相关内容。

流畅式 API 提供了一组方法，用于构建作为输入传递给 AI 模型的 [[007 Prompts|Prompt#_prompt]] 的各个组成部分。`Prompt` 包含用于指导 AI 模型输出和行为的说明性文本。从 API 的角度看，prompt 由一组消息（messages）组成。

AI 模型处理两种主要类型的消息：用户消息（user messages），即来自用户的直接输入；以及系统消息（system messages），即由系统生成、用于引导对话的消息。

这些消息中常常包含占位符，会在运行时根据用户输入进行替换，以定制 AI 模型对用户输入的响应。

此外，还可以指定 Prompt options（prompt 选项），例如要使用的 AI 模型名称，以及控制生成输出随机性或创造性的 temperature（温度）设置。

## 创建 ChatClient (Creating a ChatClient)

`ChatClient` 通过 `ChatClient.Builder` 对象创建。你可以为任意 [[015 Chat Models|ChatModel]] 的 Spring Boot 自动配置获取一个自动配置好的 `ChatClient.Builder` 实例，也可以通过编程方式创建。

### 使用自动配置的 ChatClient.Builder (Using an autoconfigured ChatClient.Builder)

在最简单的使用场景中，Spring AI 提供 Spring Boot 自动配置，为你创建一个 prototype（原型作用域）的 `ChatClient.Builder` Bean，供你注入到类中。下面是一个简单示例，演示如何针对一个简单的用户请求获取 `String` 响应。

```java
@RestController
class MyController {

    private final ChatClient chatClient;

    public MyController(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
    }

    @GetMapping("/ai")
    String generation(String userInput) {
        return this.chatClient.prompt()
            .user(userInput)
            .call()
            .content();
    }
}
```

在这个简单示例中，用户输入用于设置用户消息的内容。`call()` 方法向 AI 模型发送请求，`content()` 方法将 AI 模型的响应作为 `String` 返回。

### 处理多个聊天模型 (Working with Multiple Chat Models)

在一个应用中，你可能需要在以下场景中处理多个聊天模型：

- 为不同类型的任务使用不同的模型（例如，复杂推理使用功能强大的模型，简单任务使用更快、更便宜的模型）
- 在某个模型服务不可用时实现回退（fallback）机制
- 对不同模型或配置进行 A/B 测试
- 根据用户偏好为其提供模型选择
- 组合专业模型（一个用于代码生成，另一个用于创意内容等）

默认情况下，Spring AI 只自动配置一个 `ChatClient.Builder` Bean。但你可能需要在应用中处理多个聊天模型。以下是处理该场景的方法：

#### 单一模型类型下的多个 ChatClient (Multiple ChatClients with a Single Model Type)

本节介绍一个常见用例：你需要创建多个 ChatClient 实例，它们使用相同的底层模型类型但配置不同。由于自动配置的 `ChatClient.Builder` 是 prototype 作用域的（每个注入点都会创建新实例），因此可以直接使用它：

```java
@Configuration
class ChatClientConfig {

    @Bean
    ChatClient defaultChatClient(ChatClient.Builder builder) {
        return builder.build();
    }

    @Bean
    ChatClient customChatClient(ChatClient.Builder builder) {
        return builder.defaultSystem("You are a helpful assistant.").build();
    }
}
```

#### 面向不同模型类型的 ChatClient (ChatClients for Different Model Types)

在处理多个 AI 模型时，你可能会想用 `ChatClient.create(chatModel)` 或 `ChatClient.builder(chatModel)` 定义不同的 `ChatClient` Bean。但这样做会绕过自动配置的 `ChatClient.Builder`，意味着可观测性（observability）和 `ChatClientBuilderCustomizer` Bean 都会被忽略。

为了保留可观测性和自定义器（customizer），你应该注入 `ChatClientBuilderConfigurer` 来创建自定义 builder。`ChatClientBuilderConfigurer` 会应用所有已注册的 `ChatClientBuilderCustomizer` Bean 并装配可观测性，其效果与自动配置内部所做的一致。

当应用上下文中存在多个 `ChatModel` Bean 时，Spring 无法无歧义地解析自动配置的 `ChatClient.Builder` Bean 的 `ChatModel` 依赖。要解决此问题，可以将其中一个 `ChatClient` Bean 标记为 `@Primary`。如果你是手动定义 `ChatModel` Bean 的，可能还需要将其中一个 `ChatModel` Bean 标记为 `@Primary`；或者，你也可以定义自己的 `ChatClient.Builder` Bean 来覆盖自动配置的那个。

```java
import io.micrometer.observation.ObservationRegistry;
import org.springframework.ai.anthropic.AnthropicChatModel;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.ToolCallingAdvisor;
import org.springframework.ai.chat.client.advisor.observation.AdvisorObservationConvention;
import org.springframework.ai.chat.client.observation.ChatClientObservationConvention;
import org.springframework.ai.chat.model.ChatModel;
import org.springframework.ai.model.chat.client.autoconfigure.ChatClientBuilderConfigurer;
import org.springframework.ai.openai.OpenAiChatModel;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;

@Configuration
public class ChatClientConfig {

    @Bean
    @Primary
    public ChatClient openAiChatClient(OpenAiChatModel chatModel, ChatClientBuilderConfigurer configurer,
            ObjectProvider<ObservationRegistry> observationRegistry,
            ObjectProvider<ChatClientObservationConvention> chatClientObservationConvention,
            ObjectProvider<AdvisorObservationConvention> advisorObservationConvention,
            ObjectProvider<ToolCallingAdvisor.Builder<?>> toolCallingAdvisorBuilder) {
        return buildChatClient(chatModel, configurer, observationRegistry,
                chatClientObservationConvention, advisorObservationConvention, toolCallingAdvisorBuilder);
    }

    @Bean
    public ChatClient anthropicChatClient(AnthropicChatModel chatModel, ChatClientBuilderConfigurer configurer,
            ObjectProvider<ObservationRegistry> observationRegistry,
            ObjectProvider<ChatClientObservationConvention> chatClientObservationConvention,
            ObjectProvider<AdvisorObservationConvention> advisorObservationConvention,
            ObjectProvider<ToolCallingAdvisor.Builder<?>> toolCallingAdvisorBuilder) {
        return buildChatClient(chatModel, configurer, observationRegistry,
                chatClientObservationConvention, advisorObservationConvention, toolCallingAdvisorBuilder);
    }

    private ChatClient buildChatClient(ChatModel chatModel, ChatClientBuilderConfigurer configurer,
            ObjectProvider<ObservationRegistry> observationRegistry,
            ObjectProvider<ChatClientObservationConvention> chatClientObservationConvention,
            ObjectProvider<AdvisorObservationConvention> advisorObservationConvention,
            ObjectProvider<ToolCallingAdvisor.Builder<?>> toolCallingAdvisorBuilder) {
        ChatClient.Builder builder = ChatClient.builder(chatModel,
                observationRegistry.getIfUnique(() -> ObservationRegistry.NOOP),
                chatClientObservationConvention.getIfUnique(),
                advisorObservationConvention.getIfUnique(),
                toolCallingAdvisorBuilder.getIfAvailable());
        return configurer.configure(builder).build();
    }
}
```

然后可以使用 `@Qualifier` 注解将这些 Bean 注入到你的应用组件中：

```java
@Configuration
public class ChatClientExample {

    @Bean
    CommandLineRunner cli(
            @Qualifier("openAiChatClient") ChatClient openAiChatClient,
            @Qualifier("anthropicChatClient") ChatClient anthropicChatClient) {

        return args -> {
            var scanner = new Scanner(System.in);
            ChatClient chat;

            // Model selection
            System.out.println("\nSelect your AI model:");
            System.out.println("1. OpenAI");
            System.out.println("2. Anthropic");
            System.out.print("Enter your choice (1 or 2): ");

            String choice = scanner.nextLine().trim();

            if (choice.equals("1")) {
                chat = openAiChatClient;
                System.out.println("Using OpenAI model");
            } else {
                chat = anthropicChatClient;
                System.out.println("Using Anthropic model");
            }

            // Use the selected chat client
            System.out.print("\nEnter your question: ");
            String input = scanner.nextLine();
            String response = chat.prompt(input).call().content();
            System.out.println("ASSISTANT: " + response);

            scanner.close();
        };
    }
}
```

#### 多个 OpenAI 兼容 API 端点 (Multiple OpenAI-Compatible API Endpoints)

你可以使用各自的 builder 创建多个 `OpenAiChatModel` 实例，以连接不同的 OpenAI 兼容 API。当你需要与多个提供商交互时，这一点尤其有用。

```java
@Service
public class MultiModelService {

    private static final Logger logger = LoggerFactory.getLogger(MultiModelService.class);

    public void multiClientFlow() {
        try {
            // Create a new OpenAiChatModel for Groq (Llama3)
            OpenAiChatModel groqModel = OpenAiChatModel.builder()
                .options(OpenAiChatOptions.builder()
                    .baseUrl("https://api.groq.com/openai/v1")
                    .apiKey(System.getenv("GROQ_API_KEY"))
                    .model("llama3-70b-8192")
                    .temperature(0.5)
                    .build())
                .build();

            // Create a new OpenAiChatModel for GPT-4
            OpenAiChatModel gpt4Model = OpenAiChatModel.builder()
                .options(OpenAiChatOptions.builder()
                    .baseUrl("https://api.openai.com")
                    .apiKey(System.getenv("OPENAI_API_KEY"))
                    .model("gpt-4")
                    .temperature(0.7)
                    .build())
                .build();

            // Simple prompt for both models
            String prompt = "What is the capital of France?";

            String groqResponse = ChatClient.builder(groqModel).build().prompt(prompt).call().content();
            String gpt4Response = ChatClient.builder(gpt4Model).build().prompt(prompt).call().content();

            logger.info("Groq (Llama3) response: {}", groqResponse);
            logger.info("OpenAI GPT-4 response: {}", gpt4Response);
        }
        catch (Exception e) {
            logger.error("Error in multi-client flow", e);
        }
    }
}
```

## ChatClient 流畅式 API (ChatClient Fluent API)

`ChatClient` 流畅式 API 允许你通过重载的 `prompt` 方法以三种不同的方式发起流畅式 API，从而创建 prompt：

- `prompt()`：这个无参方法让你开始使用流畅式 API，允许你构建 prompt 的用户部分、系统部分及其他部分。
- `prompt(Prompt prompt)`：该方法接受一个 `Prompt` 参数，让你传入使用 Prompt 的非流畅式 API 创建的 `Prompt` 实例。
- `prompt(String content)`：这是一个便捷方法，与上一个重载类似。它接受用户的文本内容。

## ChatClient 响应 (ChatClient Responses)

`ChatClient` API 通过流畅式 API 提供了多种方式对 AI 模型的响应进行格式化。

### 返回 ChatResponse (Returning a ChatResponse)

AI 模型的响应是由类型 [[015 Chat Models|ChatResponse#ChatResponse]] 定义的一种丰富结构。它包含关于响应如何生成的元数据，还可以包含多个响应，称为 [[015 Chat Models|Generation#Generation]]s，每个都有自己的元数据。元数据包括创建该响应所使用的 token 数量（每个 token 大约相当于 3/4 个单词）。这一信息非常重要，因为托管的 AI 模型按每次请求使用的 token 数量计费。

下面通过示例展示如何在 `call()` 方法之后调用 `chatResponse()`，返回包含元数据的 `ChatResponse` 对象。

```java
ChatResponse chatResponse = chatClient.prompt()
    .user("Tell me a joke")
    .call()
    .chatResponse();
```

### 返回实体 (Returning an Entity)

你通常希望返回一个由返回的 `String` 映射而来的实体类。`entity()` 方法提供了这一功能。

例如，给定如下 Java record：

```java
record ActorFilms(String actor, List<String> movies) {}
```

你可以使用 `entity()` 方法轻松地将 AI 模型的输出映射到该 record，如下所示：

```java
ActorFilms actorFilms = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorFilms.class);
```

还有一个重载的 `entity` 方法，签名为 `entity(ParameterizedTypeReference<T> type)`，允许你指定泛型 List 之类的类型：

```java
List<ActorFilms> actorFilms = chatClient.prompt()
    .user("Generate the filmography of 5 movies for Tom Hanks and Bill Murray.")
    .call()
    .entity(new ParameterizedTypeReference<List<ActorFilms>>() {});
```

#### 可靠性开关：EntityParamSpec (Reliability Switches: EntityParamSpec)

所有 `entity()` 重载都接受一个可选的 `Consumer<EntityParamSpec>`，它可以启用两个相互独立、可组合的行为：

- `validateSchema()` — 根据实体 schema 校验 JSON 响应，失败时自动携带错误反馈进行重试。
- `useProviderStructuredOutput()` — 将 schema 作为 API 级约束发送给提供商，而不是作为 prompt 文本。

```java
ActorFilms actorFilms = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorFilms.class, spec -> spec
        .useProviderStructuredOutput()
        .validateSchema());
```

关于这些开关的完整细节、支持的提供商、限制以及更底层的 converter API，请参阅 [[009 Structured Output|Structured Output]] 参考文档。

### 流式响应 (Streaming Responses)

`stream()` 方法让你获得异步响应，如下所示：

```java
Flux<String> output = chatClient.prompt()
    .user("Tell me a joke")
    .stream()
    .content();
```

你还可以使用 `Flux<ChatResponse> chatResponse()` 方法流式获取 `ChatResponse`。

未来，我们将提供一个便捷方法，让你能通过响应式的 `stream()` 方法返回 Java 实体。在此之前，你应该使用 [[012 Output Converters|Structured Output Converter]] 显式地转换聚合后的响应，如下所示。这同时也演示了流畅式 API 中参数的使用，文档后面的章节会对此作更详细的讨论。

```java
var converter = new BeanOutputConverter<>(new ParameterizedTypeReference<List<ActorsFilms>>() {});

Flux<String> flux = this.chatClient.prompt()
    .user(u -> u.text("""
                        Generate the filmography for a random actor.
                        {format}
                      """)
            .param("format", this.converter.getFormat()))
    .stream()
    .content();

String content = this.flux.collectList().block().stream().collect(Collectors.joining());

List<ActorsFilms> actorFilms = this.converter.convert(this.content);
```

## Prompt 模板 (Prompt Templates)

`ChatClient` 流畅式 API 允许你以带变量的模板形式提供用户文本和系统文本，这些变量会在运行时被替换。

```java
String answer = ChatClient.create(chatModel).prompt()
    .user(u -> u
            .text("Tell me the names of 5 movies whose soundtrack was composed by {composer}")
            .param("composer", "John Williams"))
    .call()
    .content();
```

内部地，ChatClient 使用 `PromptTemplate` 类处理用户和系统文本，并依赖给定的 `TemplateRenderer` 实现将变量替换为运行时提供的值。默认情况下，Spring AI 使用 `StTemplateRenderer` 实现，它基于 Terence Parr 开发的开源 [StringTemplate](https://www.stringtemplate.org/) 引擎。

Spring AI 还为不需要模板处理的场景提供了 `NoOpTemplateRenderer`。

> 直接配置在 `ChatClient` 上的 `TemplateRenderer`（通过 `.templateRenderer()`）仅适用于直接在 `ChatClient` builder 链中定义的 prompt 内容（例如通过 `.user()`、`.system()`）。它**不会**影响 [[081 Retrieval Augmented Generation (RAG)|Advisors#_questionansweradvisor]]（如 `QuestionAnswerAdvisor`）内部使用的模板，这些 Advisor 有自己的模板定制机制（参见 [[081 Retrieval Augmented Generation (RAG)|Custom Advisor Templates#_custom_template]]）。

如果你想使用不同的模板引擎，可以直接向 ChatClient 提供 `TemplateRenderer` 接口的自定义实现。你也可以继续使用默认的 `StTemplateRenderer`，但采用自定义配置。

例如，默认情况下，模板变量通过 `{}` 语法识别。如果你的 prompt 中要包含 JSON，你可能希望使用不同的语法以避免与 JSON 语法冲突。例如，你可以使用 `<` 和 `>` 作为定界符。

```java
String answer = ChatClient.create(chatModel).prompt()
    .user(u -> u
            .text("Tell me the names of 5 movies whose soundtrack was composed by <composer>")
            .param("composer", "John Williams"))
    .templateRenderer(StTemplateRenderer.builder().startDelimiterToken('<').endDelimiterToken('>').build())
    .call()
    .content();
```

## call() 返回值 (call() return values)

在 `ChatClient` 上指定 `call()` 方法之后，响应类型有几种不同的选项：

- `String content()`：返回响应的 String 内容。
- `ChatResponse chatResponse()`：返回 `ChatResponse` 对象，其中包含多个 generation，以及关于响应的元数据，例如创建响应使用了多少 token。
- `ChatClientResponse chatClientResponse()`：返回一个 `ChatClientResponse` 对象，其中包含 `ChatResponse` 对象和 ChatClient 执行上下文，让你可以访问在 advisor 执行期间使用的附加数据（例如 RAG 流程中检索到的相关文档）。
- `entity()`：返回一个 Java 类型
  - `entity(ParameterizedTypeReference<T> type)`：用于返回实体类型的 `Collection`。
  - `entity(Class<T> type)`：用于返回特定的实体类型。
  - `entity(StructuredOutputConverter<T> structuredOutputConverter)`：用于指定一个 `StructuredOutputConverter` 实例，将 `String` 转换为实体类型。
  - `entity(ParameterizedTypeReference<T> type, Consumer<EntityParamSpec> spec)`：同上，可选 [EntityParamSpec](#_entityparamspec) 配置。
  - `entity(Class<T> type, Consumer<EntityParamSpec> spec)`：同上，可选 [EntityParamSpec](#_entityparamspec) 配置。
  - `entity(StructuredOutputConverter<T> converter, Consumer<EntityParamSpec> spec)`：同上，可选 [EntityParamSpec](#_entityparamspec) 配置。
- `responseEntity()`：同时返回 `ChatResponse` 和一个 Java 类型。当你需要在一次调用中同时访问完整的 AI 模型响应（含元数据和 generation）与结构化输出实体时，这非常有用。
  - `responseEntity(Class<T> type)`：用于返回一个 `ResponseEntity`，其中同时包含完整的 `ChatResponse` 对象和特定的实体类型。
  - `responseEntity(Class<T> type, Consumer<EntityParamSpec> spec)`：同上，可选 [EntityParamSpec](#_entityparamspec) 配置。
  - `responseEntity(ParameterizedTypeReference<T> type)`：用于返回一个 `ResponseEntity`，其中同时包含完整的 `ChatResponse` 对象和实体类型的 `Collection`。
  - `responseEntity(ParameterizedTypeReference<T> type, Consumer<EntityParamSpec> spec)`：同上，可选 [EntityParamSpec](#_entityparamspec) 配置。
  - `responseEntity(StructuredOutputConverter<T> structuredOutputConverter)`：用于返回一个 `ResponseEntity`，其中同时包含完整的 `ChatResponse` 对象和通过指定 `StructuredOutputConverter` 转换得到的实体。
  - `responseEntity(StructuredOutputConverter<T> converter, Consumer<EntityParamSpec> spec)`：同上，可选 [EntityParamSpec](#_entityparamspec) 配置。

你也可以调用 `stream()` 方法代替 `call()`。

> 调用 `call()` 方法并不会真正触发 AI 模型的执行。它只是指示 Spring AI 使用同步调用还是流式调用。实际的 AI 模型调用发生在调用 `content()`、`chatResponse()`、`responseEntity()` 等方法时。

## stream() 返回值 (stream() return values)

在 `ChatClient` 上指定 `stream()` 方法之后，响应类型有如下几个选项：

- `Flux<String> content()`：返回 AI 模型正在生成的字符串的 `Flux`。
- `Flux<ChatResponse> chatResponse()`：返回 `ChatResponse` 对象的 `Flux`，其中包含关于响应的附加元数据。
- `Flux<ChatClientResponse> chatClientResponse()`：返回 `ChatClientResponse` 对象的 `Flux`，其中包含 `ChatResponse` 对象和 ChatClient 执行上下文，让你可以访问在 advisor 执行期间使用的附加数据（例如 RAG 流程中检索到的相关文档）。

## 消息元数据 (Message Metadata)

ChatClient 支持为用户消息和系统消息添加元数据（metadata）。元数据提供关于消息的附加上下文和信息，可供 AI 模型或下游处理使用。

### 为用户消息添加元数据 (Adding Metadata to User Messages)

你可以使用 `metadata()` 方法为用户消息添加元数据：

```java
// Adding individual metadata key-value pairs
String response = chatClient.prompt()
    .user(u -> u.text("What's the weather like?")
        .metadata("messageId", "msg-123")
        .metadata("userId", "user-456")
        .metadata("priority", "high"))
    .call()
    .content();

// Adding multiple metadata entries at once
Map<String, Object> userMetadata = Map.of(
    "messageId", "msg-123",
    "userId", "user-456",
    "timestamp", System.currentTimeMillis()
);

String response = chatClient.prompt()
    .user(u -> u.text("What's the weather like?")
        .metadata(userMetadata))
    .call()
    .content();
```

### 为系统消息添加元数据 (Adding Metadata to System Messages)

类似地，你可以为系统消息添加元数据：

```java
// Adding metadata to system messages
String response = chatClient.prompt()
    .system(s -> s.text("You are a helpful assistant.")
        .metadata("version", "1.0")
        .metadata("model", "gpt-4"))
    .user("Tell me a joke")
    .call()
    .content();
```

### 默认元数据支持 (Default Metadata Support)

你还可以在 ChatClient builder 层面配置默认元数据：

```java
@Configuration
class Config {
    @Bean
    ChatClient chatClient(ChatClient.Builder builder) {
        return builder
            .defaultSystem(s -> s.text("You are a helpful assistant")
                .metadata("assistantType", "general")
                .metadata("version", "1.0"))
            .defaultUser(u -> u.text("Default user context")
                .metadata("sessionId", "default-session"))
            .build();
    }
}
```

### 元数据校验 (Metadata Validation)

ChatClient 会校验元数据以确保数据完整性：

- 元数据键不能为 null 或空
- 元数据值不能为 null
- 传入 Map 时，键和值都不能包含 null 元素

```java
// This will throw an IllegalArgumentException
chatClient.prompt()
    .user(u -> u.text("Hello")
        .metadata(null, "value"))  // Invalid: null key
    .call()
    .content();

// This will also throw an IllegalArgumentException
chatClient.prompt()
    .user(u -> u.text("Hello")
        .metadata("key", null))    // Invalid: null value
    .call()
    .content();
```

### 访问元数据 (Accessing Metadata)

元数据包含在生成的 UserMessage 和 SystemMessage 对象中，可以通过消息的 `getMetadata()` 方法访问。这在 advisor 中处理消息或检查对话历史时特别有用。

## 使用默认值 (Using Defaults)

在 `@Configuration` 类中创建一个带有默认系统文本的 `ChatClient` 可以简化运行时代码。设置默认值后，调用 `ChatClient` 时只需指定用户文本，无需在运行时代码路径中的每个请求里都设置系统文本。

### 默认系统文本 (Default System Text)

在下面的示例中，我们将配置系统文本，使回复始终以海盗的口吻。为避免在运行时代码中重复系统文本，我们将在 `@Configuration` 类中创建一个 `ChatClient` 实例。

```java
@Configuration
class Config {

    @Bean
    ChatClient chatClient(ChatClient.Builder builder) {
        return builder.defaultSystem("You are a friendly chat bot that answers question in the voice of a Pirate")
                .build();
    }

}
```

以及一个 `@RestController` 用于调用它：

```java
@RestController
class AIController {

	private final ChatClient chatClient;

	AIController(ChatClient chatClient) {
		this.chatClient = chatClient;
	}

	@GetMapping("/ai/simple")
	public Map<String, String> completion(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
		return Map.of("completion", this.chatClient.prompt().user(message).call().content());
	}
}
```

通过 curl 调用应用端点时，结果为：

```bash
❯ curl localhost:8080/ai/simple
{"completion":"Why did the pirate go to the comedy club? To hear some arrr-rated jokes! Arrr, matey!"}
```

### 带参数的默认系统文本 (Default System Text with parameters)

在下面的示例中，我们将在系统文本中使用占位符，在运行时而不是设计时指定补全（completion）的口吻。

```java
@Configuration
class Config {

    @Bean
    ChatClient chatClient(ChatClient.Builder builder) {
        return builder.defaultSystem("You are a friendly chat bot that answers question in the voice of a {voice}")
                .build();
    }

}
```

```java
@RestController
class AIController {
	private final ChatClient chatClient;

	AIController(ChatClient chatClient) {
		this.chatClient = chatClient;
	}

	@GetMapping("/ai")
	Map<String, String> completion(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message, String voice) {
		return Map.of("completion",
				this.chatClient.prompt()
						.system(sp -> sp.param("voice", voice))
						.user(message)
						.call()
						.content());
	}

}
```

通过 httpie 调用应用端点时，结果为：

```none
http localhost:8080/ai voice=='Robert DeNiro'
{
    "completion": "You talkin' to me? Okay, here's a joke for ya: Why couldn't the bicycle stand up by itself? Because it was two tired! Classic, right?"
}
```

### 其他默认值 (Other defaults)

在 `ChatClient.Builder` 层面，你可以指定默认的 prompt 配置。

- `defaultOptions(ChatOptions chatOptions)`：传入 `ChatOptions` 类中定义的便携式选项，或模型特定的选项（如 `OpenAiChatOptions` 中的选项）。有关模型特定 `ChatOptions` 实现的更多信息，请参见 JavaDocs。
- `defaultTools(Object... tools)`：注册一个或多个默认工具，它们将可供每个请求使用。接受 `ToolCallback`、`ToolCallbackProvider`，或带有 `@Tool` 注解方法的 POJO 的异构混合。
- `defaultToolContext(Map<String, Object> toolContext)`：为工具执行设置默认上下文。
- `defaultSystem(String text)`、`defaultSystem(Resource text)`、`defaultSystem(Consumer<PromptSystemSpec> systemSpecConsumer)`：这些方法让你定义默认系统文本。
- `defaultUser(String text)`、`defaultUser(Resource text)`、`defaultUser(Consumer<UserSpec> userSpecConsumer)`：这些方法让你定义用户文本。`Consumer<UserSpec>` 允许你使用 lambda 指定用户文本及任意默认参数。
- `defaultTemplateRenderer(TemplateRenderer templateRenderer)`：为 prompt 模板设置默认的 `TemplateRenderer`。
- `defaultAdvisors(Advisor... advisor)`、`defaultAdvisors(List<Advisor> advisors)`：Advisor 允许修改用于创建 `Prompt` 的数据。`QuestionAnswerAdvisor` 实现通过在 prompt 末尾追加与用户文本相关的上下文信息，启用 `Retrieval Augmented Generation`（检索增强生成）模式。
- `defaultAdvisors(Consumer<AdvisorSpec> advisorSpecConsumer)`：该方法允许你定义一个 `Consumer`，使用 `AdvisorSpec` 配置多个 advisor。Advisor 可以修改用于创建最终 `Prompt` 的数据。`Consumer<AdvisorSpec>` 让你指定一个 lambda 来添加 advisor，例如 `QuestionAnswerAdvisor`，它通过在 prompt 末尾追加基于用户文本的相关上下文信息来支持 `Retrieval Augmented Generation`。

你可以在运行时使用不带 `default` 前缀的对应方法来覆盖这些默认值。

- `options(ChatOptions.Builder optionsCustomizer)`
- `tools(Object... tools)`
- `toolContext(Map<String, Object> toolContext)`
- `messages(Message... messages)`、`messages(List<Message> messages)`
- `system(String text)`、`system(Resource text)`、`system(Consumer<PromptSystemSpec> systemSpecConsumer)`
- `user(String text)`、`user(Resource text)`、`user(Consumer<UserSpec> userSpecConsumer)`
- `templateRenderer(TemplateRenderer templateRenderer)`
- `advisors(Advisor... advisor)`、`advisors(List<Advisor> advisors)`
- `advisors(Consumer<AdvisorSpec> advisorSpecConsumer)`

![chat client options merging](https://docs.spring.io/spring-ai/reference/_images/chat-client-options-merging.png)

## 修改 ChatClient (Mutating the ChatClient)

你可以使用 `mutate()` 方法，复制已有 `ChatClient`（或 `ChatClientRequestSpec`）的设置，创建一个新的 `ChatClient`（或 `ChatClientRequestSpec`）：

- 在 `ChatClient` 上：`Builder mutate()` 返回一个以客户端默认设置初始化的 `ChatClient.Builder`。
- 在 `ChatClientRequestSpec` 上：`Builder mutate()` 返回一个以请求当前设置初始化的 `ChatClient.Builder`。

这在创建派生的客户端或请求时无需重新定义所有选项，非常有用。

## Advisor (Advisors)

[[005 Advisors|Advisors API]] 提供了一种灵活而强大的方式，用于在 Spring 应用中拦截、修改和增强 AI 驱动的交互。

使用用户文本调用 AI 模型时，一种常见模式是为 prompt 追加或增强上下文数据。

这些上下文数据可以是不同类型。常见的类型包括：

- **你自己的数据**：这是 AI 模型没有接受过训练的数据。即使模型见过类似的数据，追加的上下文数据在生成响应时也会优先。
- **对话历史**：聊天模型的 API 是无状态的。如果你告诉 AI 模型你的名字，它在后续交互中不会记住。对话历史必须随每个请求一起发送，以确保在生成响应时考虑之前的交互。

### 在 ChatClient 中配置 Advisor (Advisor Configuration in ChatClient)

ChatClient 流畅式 API 提供了一个 `AdvisorSpec` 接口用于配置 advisor。该接口提供了添加参数、一次设置多个参数，以及向链中添加一个或多个 advisor 的方法。

```java
interface AdvisorSpec {
    AdvisorSpec param(String k, Object v);
    AdvisorSpec params(Map<String, Object> p);
    AdvisorSpec advisors(Advisor... advisors);
    AdvisorSpec advisors(List<Advisor> advisors);
}
```

> advisor 被添加到链中的顺序至关重要，因为它决定了执行的顺序。每个 advisor 都会以某种方式修改 prompt 或上下文，一个 advisor 所做的修改会传递给链中的下一个。

```java
ChatClient.builder(chatModel)
    .build()
    .prompt()
    .advisors(a -> a
        .advisors(
            MessageChatMemoryAdvisor.builder(chatMemory).build(),
            QuestionAnswerAdvisor.builder(vectorStore).build()
        )
        .param(ChatMemory.CONVERSATION_ID, conversationId))
    .user(userText)
    .call()
    .content();
```

在该配置中，`MessageChatMemoryAdvisor` 会先执行，将对话历史添加到 prompt 中。然后，`QuestionAnswerAdvisor` 会基于用户的问题和已添加的对话历史执行检索，从而可能提供更相关的结果。

> 使用 memory advisor 的每次调用都必须通过 `.param()` 提供 `ChatMemory.CONVERSATION_ID`。省略它将在运行时抛出 `IllegalArgumentException`。

[[081 Retrieval Augmented Generation (RAG)|了解 Question Answer Advisor#_questionansweradvisor]]

### 检索增强生成 (Retrieval Augmented Generation)

参阅 [[081 Retrieval Augmented Generation (RAG)|Retrieval Augmented Generation]] 指南。

### 日志 (Logging)

`SimpleLoggerAdvisor` 是一个记录 `ChatClient` 的 `request` 和 `response` 数据的 advisor。这对于调试和监控你的 AI 交互非常有用。

> Spring AI 支持对 LLM 和向量存储交互进行可观测性（observability）。更多信息请参阅 [[106 Observability|Observability]] 指南。

要启用日志，在创建 ChatClient 时将 `SimpleLoggerAdvisor` 添加到 advisor 链中。建议将其添加到链的靠后位置：

```java
ChatResponse response = ChatClient.create(chatModel).prompt()
        .advisors(new SimpleLoggerAdvisor())
        .user("Tell me a joke?")
        .call()
        .chatResponse();
```

要查看日志，将 advisor 包的日志级别设置为 `DEBUG`：

```properties
logging.level.org.springframework.ai.chat.client.advisor=DEBUG
```

将此添加到你的 `application.properties` 或 `application.yaml` 文件中。

你可以使用下面的构造函数来定制记录 `AdvisedRequest` 和 `ChatResponse` 中的哪些数据：

```java
SimpleLoggerAdvisor(
    Function<ChatClientRequest, String> requestToString,
    Function<ChatResponse, String> responseToString,
    int order
)
```

使用示例：

```java
SimpleLoggerAdvisor customLogger = new SimpleLoggerAdvisor(
    request -> "Custom request: " + request.prompt().getUserMessage(),
    response -> "Custom response: " + response.getResult(),
    0
);
```

这允许你根据具体需求定制所记录的信息。

> 在生产环境中记录敏感信息时要谨慎。

### 工具调用 (Tool Calling)

除非显式禁用自动注册（见下文），`ChatClient` 始终会在 advisor 链中自动注册一个 `ToolCallingAdvisor`。这确保了由另一个 advisor 在运行时动态注入的工具能够被正确处理，即使该调用上没有配置静态工具。

```java
String response = ChatClient.builder(chatModel)
    .build()
    .prompt("What day is tomorrow?")
    .tools(new DateTimeTools())   // ToolCallingAdvisor is auto-registered
    .call()
    .content();
```

`ToolCallingAdvisor` 默认注册在 `Ordered.HIGHEST_PRECEDENCE + 300` 的位置。

#### 禁用自动注册 (Disabling Auto-Registration)

##### 全局（所有调用）(Globally (all calls))

设置 `spring.ai.chat.client.tool-calling.enabled=false`，可禁用自动配置的 `ChatClient` 发出的每次调用的自动注册：

```properties
spring.ai.chat.client.tool-calling.enabled=false
```

设置该属性后，工具仍会作为定义发送给 AI 模型，但响应中的工具调用不会被自动执行。使用[[065 Tool Calling|用户控制的工具执行#user-controlled-tool-execution]]自行驱动该循环。

##### 按调用 (Per call)

你可以使用 `AdvisorParams.toolCallingAdvisorAutoRegister(false)` 禁用单次调用的自动注册：

```java
chatClient.prompt("What day is tomorrow?")
    .tools(new DateTimeTools())
    .advisors(AdvisorParams.toolCallingAdvisorAutoRegister(false))
    .call()
    .content();
```

或者，你也可以提供自己的 `ToolCallingAdvisor`（或任何其他实现了 `ToolAdvisor` 的 advisor）——在这种情况下，由于链中已经包含 `ToolAdvisor`，自动注册会被自动抑制。

你可以通过 `.advisors()` 传入一个自定义 advisor：

```java
chatClient.prompt("What day is tomorrow?")
    .tools(new DateTimeTools())
    .advisors(customAdvisor)    // auto-registration suppressed
    .call()
    .content();
```

#### 自定义默认 ToolCallingAdvisor (Customizing the Default ToolCallingAdvisor)

`spring.ai.chat.client.tool-calling.*` 属性控制自动配置的 `ToolCallingAdvisor`：

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `spring.ai.chat.client.tool-calling.enabled` | `true` | 设置为 `false` 可禁用所有调用的 `ToolCallingAdvisor` 自动注册。工具仍会发送给模型，但工具调用不会被自动执行。 |
| `spring.ai.chat.client.tool-calling.advisor-order` | `Ordered.HIGHEST_PRECEDENCE + 300` | 自动注册的 `ToolCallingAdvisor` 在 advisor 链中的位置。 |

##### Spring Boot：advisor 顺序属性 (Spring Boot: advisor order property)

调整自动注册 advisor 最简单的方式是通过 `spring.ai.chat.client.tool-calling.advisor-order` 属性。它控制 `ToolCallingAdvisor` 被插入到 advisor 链的哪个位置：

```properties
spring.ai.chat.client.tool-calling.advisor-order=0
```

该值必须低于所有应当在工具调用循环**内部**运行的 advisor 的顺序（即在每次迭代中重复执行），并高于所有应当在循环**外部**运行的 advisor 的顺序（即每个用户请求只执行一次）。默认值为 `ToolCallingAdvisor.DEFAULT_ORDER`。

##### Spring Boot：用户控制的工具执行 (Spring Boot: user-controlled tool execution)

要观察工具调用循环的每次迭代——例如将中间块转发到 UI——请为每次调用禁用自动注册的 advisor，并使用 `AdvisorParams.toolCallingAdvisorAutoRegister(false)` 自行驱动循环。完整示例参见[[065 Tool Calling|使用 ChatClient 的用户控制工具执行#user-controlled-tool-execution]]。

##### Spring Boot：自定义 ToolCallingAdvisor.Builder Bean (Spring Boot: custom ToolCallingAdvisor.Builder bean)

要进行更深入的定制——例如提供自定义的 `ToolCallingManager`——请声明一个 `ToolCallingAdvisor.Builder<?>` Bean。Spring Boot 在自动配置 Bean 上的 `@ConditionalOnMissingBean` 意味着你的 Bean 优先：

```java
@Bean
ToolCallingAdvisor.Builder<?> toolCallingAdvisorBuilder(ToolCallingManager myToolCallingManager) {
    return ToolCallingAdvisor.builder()
        .toolCallingManager(myToolCallingManager)
        .advisorOrder(Ordered.LOWEST_PRECEDENCE);
}
```

然后，`ChatClient.Builder` Bean 会自动与该自定义 builder 进行装配。

##### 不使用 Spring Boot (Without Spring Boot)

当不使用 Spring Boot 自动配置时，直接将预先配置好的 `ToolCallingAdvisor.Builder` 传递给 `ChatClient.builder()`：

```java
ToolCallingManager customManager = ToolCallingManager.builder()
    // custom resolver, exception processor, etc.
    .build();

ChatClient chatClient = ChatClient
    .builder(chatModel, observationRegistry, null, null,
            ToolCallingAdvisor.builder().toolCallingManager(customManager))
    .build();

// Every prompt that registers tools will use customManager in the auto-registered advisor
chatClient.prompt("What day is tomorrow?")
    .tools(new DateTimeTools())
    .call()
    .content();
```

#### ToolAdvisor 标记接口 (ToolAdvisor Marker Interface)

`ToolAdvisor` 是一个标记接口，用于向 `ChatClient` 表明 advisor 链已经处理了工具执行。在自定义 advisor 上实现该接口，可以阻止第二个 `ToolCallingAdvisor` 被自动注册。

更多细节参见[[065 Tool Calling|扩展循环：自定义 ToolAdvisor#extending-the-loop]]。

## 聊天记忆 (Chat Memory)

接口 `ChatMemory` 表示聊天对话记忆的存储。它提供了向对话添加消息、从对话中获取消息以及清除对话历史的方法。

目前有一个内置实现：`MessageWindowChatMemory`。

`MessageWindowChatMemory` 是一种聊天记忆实现，它维护一个最大数量（默认：20 条消息）的消息窗口。当消息数量超过该限制时，较旧的消息会被逐出，但系统消息会被保留。如果添加了新的系统消息，之前所有的系统消息都会从内存中移除。这确保了对话始终可以使用最新的上下文，同时保持内存占用有界。

`MessageWindowChatMemory` 由 `ChatMemoryRepository` 抽象支撑，该抽象为聊天对话记忆提供存储实现。目前有多种可用实现，包括 `InMemoryChatMemoryRepository`、`JdbcChatMemoryRepository`、`CassandraChatMemoryRepository`、`Neo4jChatMemoryRepository`、`MongoChatMemoryRepository` 和 `RedisChatMemoryRepository`。

> `ChatMemory.CONVERSATION_ID` 参数对所有 memory advisor 都是**必需**的。它必须在每次调用中通过 `.advisors(a → a.param(ChatMemory.CONVERSATION_ID, conversationId))` 提供。省略它会抛出 `IllegalArgumentException`。不存在默认对话 ID。

更多细节和使用示例，参见 [[064 Chat Memory|Chat Memory]] 文档。

### MemoryAdvisor 标记接口 (MemoryAdvisor Marker Interface)

`MemoryAdvisor` 是一个被 `BaseChatMemoryAdvisor` 继承的标记接口。`DefaultChatClient` 在自动注册逻辑中使用该标记来检测下游的 memory advisor。

不继承 `BaseChatMemoryAdvisor` 但应参与该检测的自定义 memory advisor 应实现 `MemoryAdvisor`。

## 实现说明 (Implementation Notes)

`ChatClient` 中命令式和响应式编程模型的混合使用是该 API 的一个独特之处。通常一个应用要么是响应式的，要么是命令式的，而不是两者兼有。

- 在定制某个 Model 实现的 HTTP 客户端交互时，必须同时配置 RestClient 和 WebClient。
- 流式仅通过 Reactive 技术栈支持。命令式应用出于此原因必须包含 Reactive 技术栈（例如 spring-boot-starter-webflux）。
- 非流式仅通过 Servlet 技术栈支持。响应式应用出于此原因必须包含 Servlet 技术栈（例如 spring-boot-starter-web），并预期某些调用是阻塞的。
- 工具调用是命令式的，会导致阻塞的工作流。这也会导致不完整/被中断的 Micrometer observation（例如 ChatClient span 与工具调用 span 之间没有关联，且前者因此保持不完整状态）。
- 内置 advisor 对标准调用执行阻塞操作，对流式调用执行非阻塞操作。advisor 流式调用所使用的 Reactor Scheduler 可通过每个 Advisor 类上的 Builder 进行配置。

## 相关笔记

- [[005 Advisors]]
- [[015 Chat Models]]
- [[064 Chat Memory]]
- [[065 Tool Calling]]
