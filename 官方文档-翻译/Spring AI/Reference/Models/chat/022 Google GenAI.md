---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/google-genai-chat.html
status: 已完成
---

# Google GenAI 对话模型 (Google GenAI Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/google-genai-chat.html（Spring AI 2.1.0 Reference）

> ⚠️ **2.1 变更提示**（详见 [[114 Upgrade Notes|升级说明]]）：
>
> - **每个候选一个 `Generation`，消息部件有序**：thought → `ReasoningPart`，文本 → `TextPart`，函数调用 → `ToolCallPart`，内联数据 → `MediaPart`，服务端工具/可执行代码/代码执行结果/文件数据 → `UnknownPart`（回放时发回 Gemini 而非丢弃）。
> - `includeThoughts` 下 thought 不再是带 `isThought` 元数据键的独立生成；`getResult()` 是整个候选，`ChatClient...content()` 返回回答而非第一个 thought；改用 `AssistantMessage.getReasoning()` 读取。
> - **已移除**：`GoogleGenAiChatModel.THOUGHT_METADATA_KEY` 与 `isThought`（2.0.x 引入）已删除；携带该键的旧消息按普通文本回放。
> - **已弃用**：`thoughtSignatures` 元数据列表仍会写入，但部件负载（thought 签名）才是事实来源。
> - 流式分片携带响应 id 和带索引的局部部件（流式契约）。

[Google GenAI API](https://ai.google.dev/gemini-api/docs) 让开发者可以通过 Gemini Developer API 或 Vertex AI 使用 Google 的 Gemini 模型来构建生成式 AI 应用。Google GenAI API 支持多模态提示作为输入，并输出文本或代码。多模态模型能够处理来自多种模态的信息，包括图像、视频和文本。例如，你可以把一盘饼干的照片发给模型，并让它给出这些饼干的配方。

Gemini 是由 Google DeepMind 开发的一系列生成式 AI 模型，专为多模态场景设计。Gemini API 让你可以访问[各种模型](https://ai.google.dev/gemini-api/docs/models)，例如 Gemini Flash-Lite、Gemini Flash 或 Gemini Pro。

该实现提供两种鉴权模式：

- **Gemini Developer API**：使用 API key，适合快速原型开发与开发阶段
- **Vertex AI**：使用 Google Cloud 凭证，适合具备企业级特性的生产部署

[Gemini API Reference](https://ai.google.dev/api)

## 前提条件 (Prerequisites)

从以下鉴权方式中选择一种：

### 选项 1：Gemini Developer API（API Key）(Option 1: Gemini Developer API (API Key))

- 从 [Google AI Studio](https://aistudio.google.com/app/apikey) 获取 API key
- 将 API key 设置为环境变量，或写入应用属性

### 选项 2：Vertex AI（Google Cloud）(Option 2: Vertex AI (Google Cloud))

- 安装适用于你的操作系统的 [gcloud](https://cloud.google.com/sdk/docs/install) CLI。
- 运行下列命令进行鉴权。把 `PROJECT_ID` 替换为你的 Google Cloud 项目 ID，把 `ACCOUNT` 替换为你的 Google Cloud 用户名。

```bash
gcloud config set project <PROJECT_ID> &&
gcloud auth application-default login <ACCOUNT>
```

## 自动配置 (Auto-configuration)

> **注意**：Spring AI 自动配置、starter 模块的 artifact 名称已有重大变化。更多信息请参阅[升级说明](https://docs.spring.io/spring-ai/reference/upgrade-notes.html)。

Spring AI 为 Google GenAI Chat Client 提供了 Spring Boot 自动配置。要启用它，请把下面的依赖添加到项目的 Maven `pom.xml` 或 Gradle `build.gradle` 构建文件中：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-google-genai</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-model-google-genai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

### 对话属性 (Chat Properties)

> **注意**：对话自动配置的启用与禁用现在通过前缀为 `spring.ai.model.chat` 的顶层属性配置。
>
> 要启用，设置 spring.ai.model.chat=google-genai（默认即为启用状态）
>
> 要禁用，设置 spring.ai.model.chat=none（或任何与 google-genai 不匹配的值）
>
> 这一变更是为了支持配置多个模型。

#### 连接属性 (Connection Properties)

前缀 `spring.ai.google.genai` 用作属性前缀，让你可以连接到 Google GenAI。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.model.chat` | 启用对话模型客户端 | google-genai |
| `spring.ai.google.genai.api-key` | Gemini Developer API 的 API key。提供后，客户端将使用 Gemini Developer API 而非 Vertex AI。 | - |
| `spring.ai.google.genai.project-id` | Google Cloud Platform 项目 ID（Vertex AI 模式必需） | - |
| `spring.ai.google.genai.location` | Google Cloud 区域（Vertex AI 模式必需） | - |
| `spring.ai.google.genai.credentials-uri` | Google Cloud 凭证的 URI。提供后会用于创建 `GoogleCredentials` 实例进行鉴权。 | - |

#### 对话模型属性 (Chat Model Properties)

前缀 `spring.ai.google.genai.chat` 是用作属性前缀，让你可以配置 Google GenAI Chat 的对话模型实现。

| 属性 | 说明 | 默认值 |
| --- | --- | --- |
| `spring.ai.google.genai.chat.model` | 要使用的受支持 [Google GenAI 对话模型](https://ai.google.dev/gemini-api/docs/models)，包括 `gemini-2.5-flash`、`gemini-2.5-flash-lite`、`gemini-2.5-pro`、`gemini-3.1-pro-preview`、`gemini-3.1-flash-lite` 和 `gemini-3.5-flash`。 | gemini-2.5-flash |
| `spring.ai.google.genai.chat.response-mime-type` | 生成候选文本的输出响应 mimetype。 | `text/plain`：（默认）文本输出；或 `application/json`：JSON 响应。 |
| `spring.ai.google.genai.chat.google-search-retrieval` | 使用 Google 搜索 Grounding 特性 | `true` 或 `false`，默认 `false`。 |
| `spring.ai.google.genai.chat.include-server-side-tool-invocations` | 为 true 时，API 响应会在响应元数据中包含服务端工具调用及其响应（例如 Google Search 调用），从而可以观察服务端对工具的使用情况。仅 Gemini Developer API（MLDev）支持，Vertex AI 不支持。参见下文「服务端工具调用」。 | `false` |
| `spring.ai.google.genai.chat.temperature` | 控制输出的随机性。取值范围为 [0.0,1.0]（含端点）。越接近 1.0，生成的响应越多样；越接近 0.0，生成结果通常越不出人意料。 | - |
| `spring.ai.google.genai.chat.top-k` | 采样时要考虑的 token 最大数量。生成过程会组合使用 Top-k 采样与核采样。Top-k 采样考虑的是概率最高的 topK 个 token 集合。 | - |
| `spring.ai.google.genai.chat.top-p` | 采样时要考虑的 token 最大累积概率。生成过程会组合使用 Top-k 采样与核采样。核采样考虑的是概率之和至少为 topP 的最小 token 集合。 | - |
| `spring.ai.google.genai.chat.candidate-count` | 要返回的生成响应消息数量。该值必须介于 [1, 8]（含端点）。默认值为 1。 | 1 |
| `spring.ai.google.genai.chat.max-output-tokens` | 要生成的最大 token 数。 | - |
| `spring.ai.google.genai.chat.frequency-penalty` | 用于降低重复的频率惩罚。 | - |
| `spring.ai.google.genai.chat.presence-penalty` | 用于降低重复的存在惩罚。 | - |
| `spring.ai.google.genai.chat.thinking-budget` | 思考过程的思考预算。参见下文「思考配置」。 | - |
| `spring.ai.google.genai.chat.thinking-level` | 模型应生成的思考 token 级别。合法值：`LOW`、`HIGH`、`THINKING_LEVEL_UNSPECIFIED`。参见下文「思考配置」。 | - |
| `spring.ai.google.genai.chat.include-thoughts` | 为函数调用启用思考签名（thought signatures）。Gemini 3 Pro **必需**，否则在工具调用循环中会出现校验错误。参见下文「思考签名」。 | false |
| `spring.ai.google.genai.chat.tool-callbacks` | 要在 ChatModel 中注册的工具回调（Tool Callbacks）。 | - |
| `spring.ai.google.genai.chat.safety-settings` | 用于控制安全过滤器的安全设置列表，定义见 [Google GenAI Safety Settings](https://ai.google.dev/gemini-api/docs/safety-settings)。每条安全设置可以包含 method、threshold 和 category。 | - |
| `spring.ai.google.genai.chat.cached-content-name` | 本次请求要使用的缓存内容名称。与 `use-cached-content=true` 一同设置时，缓存内容将被用作上下文。参见下文「缓存内容」。 | - |
| `spring.ai.google.genai.chat.use-cached-content` | 是否在可用时使用缓存内容。为 true 且设置了 `cached-content-name` 时，系统会使用该缓存内容。 | false |
| `spring.ai.google.genai.chat.auto-cache-threshold` | 自动缓存超过该 token 阈值的提示词。设置后，大于该值的提示词会被自动缓存以便复用。设为 null 可禁用自动缓存。 | - |
| `spring.ai.google.genai.chat.auto-cache-ttl` | 自动缓存内容的存活时间（`Duration`），采用 ISO-8601 格式（例如 `PT1H` 表示 1 小时）。在启用自动缓存时使用。 | PT1H |
| `spring.ai.google.genai.chat.enable-cached-content` | 启用用于管理缓存内容的 `GoogleGenAiCachedContentService` Bean。 | true |
| `spring.ai.google.genai.chat.service-tier` | 本次请求使用的服务层级。合法值：`STANDARD`、`PRIORITY`、`FLEX`。 | - |
| `spring.ai.google.genai.chat.tool-choice.mode` | 控制提供工具时模型如何选择函数。合法值：`AUTO`（由模型决定）、`ANY`（总是调用函数）、`VALIDATED`（函数调用或自然语言）、`NONE`（不调用任何函数）。参见下文「工具选择」。 | - |
| `spring.ai.google.genai.chat.tool-choice.allowed-function-names` | 模型可以调用的函数名称的逗号分隔列表。仅在 `tool-choice.mode` 为 `ANY` 或 `VALIDATED` 时生效；其他模式会被忽略。 | - |

> **提示**：所有以 `spring.ai.google.genai.chat` 为前缀的属性都可以在运行时通过向 `Prompt` 调用中添加请求专用的对话选项来覆盖。

## 运行时选项 (Runtime options)

[GoogleGenAiChatOptions.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-google-genai/src/main/java/org/springframework/ai/google/genai/GoogleGenAiChatOptions.java) 提供模型配置，例如 temperature、topK 等。

在启动时，可以通过 `GoogleGenAiChatModel(client, options)` 构造函数或 `spring.ai.google.genai.chat.*` 属性来配置默认选项。

在运行时，你可以通过向 `Prompt` 调用中添加新的、请求专用的选项来覆盖默认选项。例如，要为某个特定请求覆盖默认的 temperature：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Generate the names of 5 famous pirates.",
        GoogleGenAiChatOptions.builder()
            .temperature(0.4)
        .build()
    ));
```

> **提示**：除了模型专用的 `GoogleGenAiChatOptions`，你还可以使用可移植的 [ChatOptions](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/ChatOptions.java) 实例，它通过 [ChatOptions#builder()](https://github.com/spring-projects/spring-ai/blob/main/spring-ai-model/src/main/java/org/springframework/ai/chat/prompt/DefaultChatOptionsBuilder.java) 创建。

## 工具调用 (Tool Calling)

`GoogleGenAiChatModel` 支持工具调用。模型可以请求执行工具，但自身并不运行工具——由 Spring AI 负责执行。

对大多数应用来说，请使用 `ChatClient` 以及自动注册的 `ToolCallingAdvisor`——参见[[065 Tool Calling|工具调用]]。若需要自行驱动循环这种低层次控制，请参见[[068 ChatModel Tool Calling|ChatModel 工具调用]]。

Google 的内置工具（Search、Maps、URL Context）以及如何把它们与客户端函数调用结合使用，请参见下文的「服务端工具调用」一节。

### 工具选择 (Tool Choice)

`GoogleGenAiChatOptions.ToolChoice` 用于配置提供工具时模型如何选择函数。它映射到 Google GenAI 的 [FunctionCallingConfig](https://ai.google.dev/api/generate-content#v1beta.FunctionCallingConfig)。

| 模式 | 行为 |
| --- | --- |
| `AUTO` | 由模型决定是调用函数还是返回自然语言响应（默认行为）。 |
| `ANY` | 模型总是预测一个函数调用。当设置了 `allowedFunctionNames` 时，调用只限于这些函数。 |
| `VALIDATED` | 模型可以调用函数，也可以返回自然语言响应。当设置了 `allowedFunctionNames` 时，调用只限于这些函数。 |
| `NONE` | 模型不调用任何函数，而是返回自然语言响应。 |

> **注意**：`allowedFunctionNames` 只在模式为 `ANY` 或 `VALIDATED` 时生效，在 `AUTO` 和 `NONE` 下会被静默忽略。

#### 编程方式配置 (Programmatic Configuration)

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "What is the weather in Paris?",
        GoogleGenAiChatOptions.builder()
            .toolChoice(new GoogleGenAiChatOptions.ToolChoice(
                GoogleGenAiChatOptions.ToolChoice.Mode.ANY,
                List.of("get_weather")))
            .build()
    ));
```

若只想设置模式而不限定具体函数：

```java
GoogleGenAiChatOptions.builder()
    .toolChoice(new GoogleGenAiChatOptions.ToolChoice(
        GoogleGenAiChatOptions.ToolChoice.Mode.NONE, null))
    .build();
```

#### 基于属性的配置 (Property-Based Configuration)

```properties
# Force the model to always call a function
spring.ai.google.genai.chat.tool-choice.mode=ANY

# Optionally restrict to specific functions (only applies when mode is ANY or VALIDATED)
spring.ai.google.genai.chat.tool-choice.allowed-function-names=get_weather,get_forecast
```

或者在 YAML 中：

```yaml
spring:
  ai:
    google:
      genai:
        chat:
          tool-choice:
            mode: ANY
            allowed-function-names:
              - get_weather
              - get_forecast
```

## 服务端工具调用 (Server-Side Tool Invocations)

当通过 `googleSearchRetrieval(true)` 启用 Google Search 或其他服务端工具时，模型会在服务端执行这些工具。默认情况下，这些调用对客户端不可见——你只能看到最终的文本响应。设置 `includeServerSideToolInvocations(true)` 后，API 会把服务端的工具调用及其响应包含在响应内容中，让你可以观察模型搜索了什么、收到了什么结果。

> **重要**：该特性仅在 **Gemini Developer API**（MLDev / API key 鉴权）下受支持。Vertex AI **不支持**。

### 配置 (Configuration)

通过应用属性启用：

```properties
spring.ai.google.genai.chat.google-search-retrieval=true
spring.ai.google.genai.chat.include-server-side-tool-invocations=true
```

或在运行时以编程方式启用：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "What are the latest developments in quantum computing?",
        GoogleGenAiChatOptions.builder()
            .model("gemini-2.0-flash")
            .googleSearchRetrieval(true)
            .includeServerSideToolInvocations(true)
            .build()
    ));
```

### 访问服务端工具调用元数据 (Accessing Server-Side Tool Invocation Metadata)

启用后，服务端工具调用会出现在响应消息元数据的 `serverSideToolInvocations` 键下：

```java
ChatResponse response = chatModel.call(prompt);

Map<String, Object> metadata = response.getResult().getOutput().getMetadata();

@SuppressWarnings("unchecked")
List<Map<String, Object>> invocations =
    (List<Map<String, Object>>) metadata.get("serverSideToolInvocations");

if (invocations != null) {
    for (Map<String, Object> invocation : invocations) {
        String type = (String) invocation.get("type");       // "toolCall" or "toolResponse"
        String id = (String) invocation.get("id");            // Unique invocation ID
        String toolType = (String) invocation.get("toolType"); // e.g., "GOOGLE_SEARCH_WEB"

        if ("toolCall".equals(type)) {
            Map<String, Object> args = (Map<String, Object>) invocation.get("args");
            // Inspect what the model searched for
        } else if ("toolResponse".equals(type)) {
            Map<String, Object> responseData = (Map<String, Object>) invocation.get("response");
            // Inspect what search results the model received
        }
    }
}
```

列表中的每一项包含：

| 字段 | 说明 |
| --- | --- |
| `type` | `"toolCall"`（模型的调用请求）或 `"toolResponse"`（服务端的结果） |
| `id` | 唯一标识符，用于把 `toolCall` 与对应的 `toolResponse` 关联起来 |
| `toolType` | 服务端工具的类型（例如 `GOOGLE_SEARCH_WEB`、`GOOGLE_SEARCH_IMAGE`、`URL_CONTEXT`、`GOOGLE_MAPS`） |
| `args` | （仅 toolCall）传递给工具的参数 |
| `response` | （仅 toolResponse）工具返回的结果 |

### 与客户端工具调用结合使用 (Combined with Client-Side Tool Calling)

服务端工具调用可与客户端工具调用并行工作。你可以在同一个请求中同时启用 Google Search（服务端）和自定义工具（客户端）：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "What's the weather in San Francisco? Also search for the latest news about the city.",
        GoogleGenAiChatOptions.builder()
            .model("gemini-2.0-flash")
            .googleSearchRetrieval(true)
            .includeServerSideToolInvocations(true)
            .toolCallbacks(List.of(
                FunctionToolCallback.builder("get_current_weather", new WeatherService())
                    .description("Get the current weather in a given location")
                    .inputType(WeatherRequest.class)
                    .build()))
            .build()
    ));

// The response contains:
// - Weather data from the client-side function call (executed locally)
// - Google Search invocations visible in metadata (executed server-side)
```

> **注意**：服务端工具调用仅用于观察——客户端并不会执行它们。它们会与客户端函数调用分开呈现在元数据中，以免干扰工具执行循环。

## 思考配置 (Thinking Configuration)

Gemini 模型支持「思考」（thinking）能力，允许模型在生成响应之前进行更深入的推理。该能力由 `ThinkingConfig` 控制，它包含三个相关选项：`thinkingBudget`、`thinkingLevel` 和 `includeThoughts`。

### 思考级别 (Thinking Level)

`thinkingLevel` 选项控制模型生成的推理 token 深度。支持思考的模型（例如 Gemini 3 Pro Preview）可使用该选项。

| 取值 | 说明 |
| --- | --- |
| `THINKING_LEVEL_UNSPECIFIED` | 模型使用其默认行为。 |
| `MINIMAL` | 对大多数查询等同于「不思考」设置。将延迟降到最低。 |
| `LOW` | 低度思考。推理 token 最少。 |
| `MEDIUM` | 对大多数任务而言均衡的思考。 |
| `HIGH` | 大量思考。适用于需要深度分析和逐步推理的复杂问题。 |

#### 通过属性配置 (Configuration via Properties)

```properties
spring.ai.google.genai.chat.model=gemini-3.1-pro-preview
spring.ai.google.genai.chat.thinking-level=HIGH
```

#### 编程方式配置 (Programmatic Configuration)

```java
import org.springframework.ai.google.genai.common.GoogleGenAiThinkingLevel;

ChatResponse response = chatModel.call(
    new Prompt(
        "Explain the theory of relativity in simple terms.",
        GoogleGenAiChatOptions.builder()
            .model("gemini-3.1-pro-preview")
            .thinkingLevel(GoogleGenAiThinkingLevel.HIGH)
            .build()
    ));
```

### 思考预算 (Thinking Budget)

`thinkingBudget` 选项为思考过程设置 token 预算：

- **正值**：思考可用的最大 token 数（例如 `8192`）
- **零（`0`）**：完全禁用思考
- **未设置**：由模型根据查询复杂度自动决定

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Solve this complex math problem step by step.",
        GoogleGenAiChatOptions.builder()
            .model("gemini-2.5-pro")
            .thinkingBudget(8192)
            .build()
    ));
```

### 选项兼容性 (Option Compatibility)

> **重要**：**`thinkingLevel` 与 `thinkingBudget` 互斥。** 你无法在同一个请求中同时使用两者——这样做会导致 API 报错。
>
> * **Gemini 3.x** 模型请使用 `thinkingLevel`。Gemini 3 Pro 仅支持 `LOW` 和 `HIGH`；Gemini 3 Flash 模型支持所有级别（`MINIMAL`、`LOW`、`MEDIUM`、`HIGH`）。
> * **Gemini 2.5** 系列模型请使用 `thinkingBudget`（token 数量）。

你可以把 `includeThoughts` 与 `thinkingLevel` 或 `thinkingBudget` 结合使用（但不能同时使用两者）：

```java
// For Gemini 3.x (e.g. Pro): use thinkingLevel + includeThoughts
ChatResponse response = chatModel.call(
    new Prompt(
        "Analyze this complex scenario.",
        GoogleGenAiChatOptions.builder()
            .model("gemini-3.1-pro-preview")
            .thinkingLevel(GoogleGenAiThinkingLevel.HIGH)
            .includeThoughts(true)
            .build()
    ));

// For Gemini 2.5: use thinkingBudget + includeThoughts
ChatResponse response = chatModel.call(
    new Prompt(
        "Analyze this complex scenario.",
        GoogleGenAiChatOptions.builder()
            .model("gemini-2.5-pro")
            .thinkingBudget(8192)
            .includeThoughts(true)
            .build()
    ));
```

### 模型支持 (Model Support)

思考配置选项是模型相关的：

| 模型 | 模型 ID | thinkingLevel | thinkingBudget | 说明 |
| --- | --- | --- | --- | --- |
| Gemini 3 Pro Preview | `gemini-3.1-pro-preview` | ✅ 仅 `LOW` 和 `HIGH` | ⚠️ 仅向后兼容 | 使用 `thinkingLevel`。无法禁用思考。需要 **global** 端点。 |
| Gemini 3.5 Flash | `gemini-3.5-flash` | ✅ 所有级别 | ❌ 不支持 | 使用 `thinkingLevel`，任意级别均可，包括 `MINIMAL` 和 `MEDIUM`。 |
| Gemini 3.1 Flash-Lite | `gemini-3.1-flash-lite` | ✅ 所有级别 | ❌ 不支持 | 使用 `thinkingLevel`，任意级别均可，包括 `MINIMAL` 和 `MEDIUM`。 |
| Gemini 2.5 Pro | `gemini-2.5-pro` | ❌ 不支持 | ✅ 支持 | 使用 `thinkingBudget`。设为 0 可禁用，设为 -1 表示动态。 |
| Gemini 2.5 Flash | `gemini-2.5-flash` | ❌ 不支持 | ✅ 支持 | 使用 `thinkingBudget`。设为 0 可禁用，设为 -1 表示动态。 |
| Gemini 2.5 Flash-Lite | `gemini-2.5-flash-lite` | ❌ 不支持 | ✅ 支持 | 默认禁用思考。设置 `thinkingBudget` 以启用。 |
| Gemini 2.0 Flash | `gemini-2.0-flash-001` | ❌ 不支持 | ❌ 不支持 | 思考能力不可用。 |

> **重要**：
>
> * 对不支持的模型（例如 Gemini 2.5 或更早版本）使用 `thinkingLevel` 会导致 API 报错。
> * 对 Gemini 3 Pro 模型使用 `MINIMAL` 或 `MEDIUM` 会抛出 `IllegalArgumentException`。
> * Gemini 3 Pro Preview 仅在 **global** 端点上可用。请设置 `spring.ai.google.genai.location=global` 或 `GOOGLE_CLOUD_LOCATION=global`。
> * 请查看 [Google GenAI Thinking 文档](https://ai.google.dev/gemini-api/docs/thinking)以了解最新的模型能力。

> **注意**：启用思考特性会增加 token 用量和 API 成本。请根据查询的复杂度酌情使用。

## 思考签名 (Thought Signatures)

Gemini 3 Pro 引入了思考签名（thought signatures），这是一种不透明的字节数组，用于在函数调用期间保留模型的推理上下文。启用 `includeThoughts` 后，模型会返回思考签名，这些签名必须在**同一轮（same turn）**的工具调用循环中回传。

### 思考签名何时重要 (When Thought Signatures Matter)

**重要**：思考签名校验只适用于**当前轮**——具体来说是在模型发起函数调用（并行与串行）的工具调用循环期间。API **不会**校验对话历史中之前各轮的思考签名。

根据 [Google 的文档](https://ai.google.dev/gemini-api/docs/thought-signatures)：

* 仅对当前轮内的函数调用强制校验
* 之前各轮的签名无需保留
* 当前轮函数调用中缺少签名会导致 Gemini 3 Pro 返回 HTTP 400 错误
* 对于并行函数调用，只有第一个 `functionCall` 部分携带签名

对于 Gemini 2.5 Pro 及更早的模型，思考签名是可选的，API 校验较宽松。

### 配置 (Configuration)

使用配置属性启用思考签名：

```properties
spring.ai.google.genai.chat.model=gemini-3.1-pro-preview
spring.ai.google.genai.chat.include-thoughts=true
```

或在运行时以编程方式启用：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Your question here",
        GoogleGenAiChatOptions.builder()
            .model("gemini-3.1-pro-preview")
            .includeThoughts(true)
            .toolCallbacks(callbacks)
            .build()
    ));
```

### 通过 ChatClient 自动处理（推荐）(Automatic Handling via ChatClient (Recommended))

使用 `ChatClient` 搭配 `ToolCallingAdvisor`（推荐方式）时，Spring AI 会自动处理思考签名：

1. 从模型响应中**提取**思考签名
2. 在回传函数响应时，把它们**附加**到正确的 `functionCall` 部分
3. 在单轮内的函数调用（并行与串行）中正确**传播**它们

```java
@Bean
ToolCallback weatherFunction() {
    return FunctionToolCallback.builder("weatherFunction", new WeatherService())
        .description("Get the weather in a location")
        .inputType(WeatherRequest.class)
        .build();
}

// Enable includeThoughts for Gemini 3 Pro with function calling
String response = ChatClient.create(this.chatModel)
        .prompt("What's the weather like in Boston?")
        .options(GoogleGenAiChatOptions.builder()
            .model("gemini-3.1-pro-preview")
            .includeThoughts(true)
            .build())
        .tools(weatherFunction)
        .call()
        .content();
```

### 使用思考签名进行用户控制的工具执行 (User-Controlled Tool Execution with Thought Signatures)

使用手动工具执行循环时，必须通过把原始的 `AssistantMessage`（连同其元数据）保留在对话历史中来保存思考签名。Spring AI 在转换消息时会自动把签名附加到正确的 `functionCall` 部分。

**使用思考签名进行手动工具执行的要求：**

1. 从响应元数据中提取思考签名：

```java
AssistantMessage assistantMessage = response.getResult().getOutput();
Map<String, Object> metadata = assistantMessage.getMetadata();
List<byte[]> thoughtSignatures = (List<byte[]>) metadata.get("thoughtSignatures");
```

2. 在回传函数响应时，把带有完整元数据的原始 `AssistantMessage` 包含进你的消息历史中。Spring AI 会自动把思考签名附加到正确的 `functionCall` 部分。

3. 对 Gemini 3 Pro 而言，在当前轮中未能保留思考签名会导致 API 返回 HTTP 400 错误。

**重要**：只有当前轮的函数调用需要思考签名。当开启新的对话轮次时（完成一轮函数调用之后），你无需保留上一轮的签名。

> **注意**：启用 `includeThoughts` 会增加 token 用量，因为思考过程会包含在响应中。这会影响 API 成本，但能提供更好的推理透明度。

## 多模态 (Multimodal)

多模态（Multimodality）指模型能够同时理解和处理来自多种（输入）来源的信息，包括 `text`、`pdf`、`images`、`audio` 以及其他数据格式。

### 图像、音频、视频 (Image, Audio, Video)

Google 的 Gemini AI 模型通过理解和整合文本、代码、音频、图像和视频来支持这一能力。更多细节请参阅博文 [Introducing Gemini](https://blog.google/technology/ai/google-gemini-ai/#introducing-gemini)。

Spring AI 的 `Message` 接口通过引入 Media 类型来支持多模态 AI 模型。该类型包含消息中媒体附件的数据与信息，使用 Spring 的 `org.springframework.util.MimeType` 以及 `java.lang.Object` 表示原始媒体数据。

下面是从 [GoogleGenAiChatModelIT.java](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-google-genai/src/test/java/org/springframework/ai/google/genai/GoogleGenAiChatModelIT.java) 中摘取的一个简单代码示例，演示如何把用户文本与图像组合使用。

```java
byte[] data = new ClassPathResource("/vertex-test.png").getContentAsByteArray();

var userMessage = UserMessage.builder()
			.text("Explain what do you see o this picture?")
			.media(List.of(new Media(MimeTypeUtils.IMAGE_PNG, data)))
			.build();

ChatResponse response = chatModel.call(new Prompt(List.of(this.userMessage)));
```

### PDF (PDF)

Google GenAI 支持 PDF 输入类型。使用 `application/pdf` 媒体类型把 PDF 文件附加到消息中：

```java
var pdfData = new ClassPathResource("/spring-ai-reference-overview.pdf");

var userMessage = UserMessage.builder()
			.text("You are a very professional document summarization specialist. Please summarize the given document.")
			.media(List.of(new Media(new MimeType("application", "pdf"), pdfData)))
			.build();

var response = this.chatModel.call(new Prompt(List.of(userMessage)));
```

## 缓存内容 (Cached Content)

Google GenAI 的[上下文缓存](https://ai.google.dev/gemini-api/docs/caching)允许你缓存大量内容（例如长文档、代码仓库或媒体），并在多个请求之间复用。这显著降低了 API 成本，并改善了针对同一内容重复查询的响应延迟。

### 优势 (Benefits)

- **降低成本**：缓存 token 的计费单价远低于普通输入 token（通常便宜 75-90%）
- **提升性能**：复用缓存内容可减少大上下文的处理时间
- **一致性**：相同的缓存上下文可确保多个请求之间的响应保持一致

### 缓存要求 (Cache Requirements)

- 最小缓存大小：32,768 个 token（约 25,000 个单词）
- 最大缓存时长：默认 1 小时（可通过 TTL 配置）
- 缓存内容必须包含系统指令或对话历史其中之一

### 使用缓存内容服务 (Using Cached Content Service)

Spring AI 提供 `GoogleGenAiCachedContentService` 用于以编程方式管理缓存。使用 Spring Boot 自动配置时，该服务会自动配置。

#### 创建缓存内容 (Creating Cached Content)

```java
@Autowired
private GoogleGenAiCachedContentService cachedContentService;

// Create cached content with a large document
String largeDocument = "... your large context here (>32k tokens) ...";

CachedContentRequest request = CachedContentRequest.builder()
    .model("gemini-2.5-flash")
    .contents(List.of(
        Content.builder()
            .role("user")
            .parts(List.of(Part.fromText(largeDocument)))
            .build()
    ))
    .displayName("My Large Document Cache")
    .ttl(Duration.ofHours(1))
    .build();

GoogleGenAiCachedContent cachedContent = cachedContentService.create(request);
String cacheName = cachedContent.getName(); // Save this for reuse
```

#### 在对话请求中使用缓存内容 (Using Cached Content in Chat Requests)

创建缓存内容后，可在对话请求中引用它：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        "Summarize the key points from the document",
        GoogleGenAiChatOptions.builder()
            .useCachedContent(true)
            .cachedContentName(cacheName) // Use the cached content name
            .build()
    ));
```

或者通过配置属性：

```properties
spring.ai.google.genai.chat.use-cached-content=true
spring.ai.google.genai.chat.cached-content-name=cachedContent/your-cache-name
```

#### 管理缓存内容 (Managing Cached Content)

`GoogleGenAiCachedContentService` 提供全面的缓存管理能力：

```java
// Retrieve cached content
GoogleGenAiCachedContent content = cachedContentService.get(cacheName);

// Update cache TTL
CachedContentUpdateRequest updateRequest = CachedContentUpdateRequest.builder()
    .ttl(Duration.ofHours(2))
    .build();
GoogleGenAiCachedContent updated = cachedContentService.update(cacheName, updateRequest);

// List all cached content
List<GoogleGenAiCachedContent> allCaches = cachedContentService.listAll();

// Delete cached content
boolean deleted = cachedContentService.delete(cacheName);

// Extend cache TTL
GoogleGenAiCachedContent extended = cachedContentService.extendTtl(cacheName, Duration.ofMinutes(30));

// Cleanup expired caches
int removedCount = cachedContentService.cleanupExpired();
```

#### 异步操作 (Asynchronous Operations)

所有操作都有异步变体：

```java
CompletableFuture<GoogleGenAiCachedContent> futureCache =
    cachedContentService.createAsync(request);

CompletableFuture<GoogleGenAiCachedContent> futureGet =
    cachedContentService.getAsync(cacheName);

CompletableFuture<Boolean> futureDelete =
    cachedContentService.deleteAsync(cacheName);
```

### 自动缓存 (Auto-Caching)

当提示词超过指定的 token 阈值时，Spring AI 可以自动缓存这些大提示词：

```properties
# Automatically cache prompts larger than 100,000 tokens
spring.ai.google.genai.chat.auto-cache-threshold=100000
# Set auto-cache TTL to 1 hour
spring.ai.google.genai.chat.auto-cache-ttl=PT1H
```

或以编程方式：

```java
ChatResponse response = chatModel.call(
    new Prompt(
        largePrompt,
        GoogleGenAiChatOptions.builder()
            .autoCacheThreshold(100000)
            .autoCacheTtl(Duration.ofHours(1))
            .build()
    ));
```

> **注意**：自动缓存适用于一次性的大上下文。若要重复使用同一上下文，手动创建并引用缓存内容会更高效。

### 监控缓存使用 (Monitoring Cache Usage)

缓存内容包含可通过该服务访问的使用元数据：

```java
GoogleGenAiCachedContent content = cachedContentService.get(cacheName);

// Check if cache is expired
boolean expired = content.isExpired();

// Get remaining TTL
Duration remaining = content.getRemainingTtl();

// Get usage metadata
CachedContentUsageMetadata metadata = content.getUsageMetadata();
if (metadata != null) {
    System.out.println("Total tokens: " + metadata.totalTokenCount().orElse(0));
}
```

### 最佳实践 (Best Practices)

1. **缓存生命周期**：根据使用场景设置合适的 TTL。内容经常变化的场景用较短的 TTL，静态内容用较长的 TTL。
2. **缓存命名**：使用描述性的显示名称，便于识别缓存内容。
3. **清理**：定期清理过期缓存以保持组织有序。
4. **Token 阈值**：只缓存超过最小阈值（32,768 个 token）的内容。
5. **成本优化**：在多个请求之间复用缓存内容，以最大化成本节省。

### 配置示例 (Configuration Example)

完整配置示例：

```properties
# Enable cached content service (enabled by default)
spring.ai.google.genai.chat.enable-cached-content=true

# Use a specific cached content
spring.ai.google.genai.chat.use-cached-content=true
spring.ai.google.genai.chat.cached-content-name=cachedContent/my-cache-123

# Auto-caching configuration
spring.ai.google.genai.chat.auto-cache-threshold=50000
spring.ai.google.genai.chat.auto-cache-ttl=PT30M
```

## 示例控制器 (Sample Controller)

[创建一个](https://start.spring.io/)新的 Spring Boot 项目，并把 `spring-ai-starter-model-google-genai` 添加到你的 pom（或 gradle）依赖中。

在 `src/main/resources` 目录下添加一个 `application.properties` 文件，以启用并配置 Google GenAI 对话模型：

### 使用 Gemini Developer API（API Key）(Using Gemini Developer API (API Key))

```properties
spring.ai.google.genai.api-key=YOUR_API_KEY
spring.ai.google.genai.chat.model=gemini-2.5-flash
spring.ai.google.genai.chat.temperature=0.5
```

### 使用 Vertex AI (Using Vertex AI)

```properties
spring.ai.google.genai.project-id=PROJECT_ID
spring.ai.google.genai.location=LOCATION
spring.ai.google.genai.chat.model=gemini-2.5-flash
spring.ai.google.genai.chat.temperature=0.5
```

> **提示**：把 `project-id` 替换为你的 Google Cloud 项目 ID，`location` 为 Google Cloud 区域，例如 `us-central1`、`europe-west1` 等……

> **注意**：每个模型都有其自身支持的区域集合，你可以在模型页面上找到受支持区域的列表。

这会创建一个 `GoogleGenAiChatModel` 实现，你可以把它注入到自己的类中。下面是一个简单的 `@Controller` 类示例，它使用对话模型进行文本生成。

```java
@RestController
public class ChatController {

    private final GoogleGenAiChatModel chatModel;

    @Autowired
    public ChatController(GoogleGenAiChatModel chatModel) {
        this.chatModel = chatModel;
    }

    @GetMapping("/ai/generate")
    public Map generate(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        return Map.of("generation", this.chatModel.call(message));
    }

    @GetMapping("/ai/generateStream")
	public Flux<ChatResponse> generateStream(@RequestParam(value = "message", defaultValue = "Tell me a joke") String message) {
        Prompt prompt = new Prompt(new UserMessage(message));
        return this.chatModel.stream(prompt);
    }
}
```

## 手动配置 (Manual Configuration)

[GoogleGenAiChatModel](https://github.com/spring-projects/spring-ai/blob/main/models/spring-ai-google-genai/src/main/java/org/springframework/ai/google/genai/GoogleGenAiChatModel.java) 实现了 `ChatModel`，并使用 `com.google.genai.Client` 连接到 Google GenAI 服务。

把 `spring-ai-google-genai` 依赖添加到项目的 Maven `pom.xml` 文件中：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-google-genai</artifactId>
</dependency>
```

或者添加到 Gradle 的 `build.gradle` 构建文件中。

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-google-genai'
}
```

> **提示**：请参阅[依赖管理](https://docs.spring.io/spring-ai/reference/getting-started.html#dependency-management)一节，把 Spring AI BOM 添加到你的构建文件。

接下来，创建一个 `GoogleGenAiChatModel` 并用它进行文本生成：

### 使用 API Key (Using API Key)

```java
Client genAiClient = Client.builder()
    .apiKey(System.getenv("GOOGLE_API_KEY"))
    .build();

var chatModel = new GoogleGenAiChatModel(genAiClient,
    GoogleGenAiChatOptions.builder()
        .model(ChatModel.GEMINI_2_0_FLASH)
        .temperature(0.4)
    .build());

ChatResponse response = this.chatModel.call(
    new Prompt("Generate the names of 5 famous pirates."));
```

### 使用 Vertex AI (Using Vertex AI)

```java
Client genAiClient = Client.builder()
    .project(System.getenv("GOOGLE_CLOUD_PROJECT"))
    .location(System.getenv("GOOGLE_CLOUD_LOCATION"))
    .vertexAI(true)
    .build();

var chatModel = new GoogleGenAiChatModel(genAiClient,
    GoogleGenAiChatOptions.builder()
        .model(ChatModel.GEMINI_2_0_FLASH)
        .temperature(0.4)
    .build());

ChatResponse response = this.chatModel.call(
    new Prompt("Generate the names of 5 famous pirates."));
```

`GoogleGenAiChatOptions` 提供对话请求的配置信息。`GoogleGenAiChatOptions.Builder` 是流畅式选项构建器。

## 从 Vertex AI Gemini 迁移 (Migration from Vertex AI Gemini)

如果你之前使用的是已被移除的 Vertex AI Gemini 实现（`spring-ai-vertex-ai-gemini`），请迁移到 Google GenAI：

主要差异：

1. **SDK**：Google GenAI 使用新的 `com.google.genai.Client`，而非 `com.google.cloud.vertexai.VertexAI`
2. **鉴权**：同时支持 API key 和 Google Cloud 凭证（Vertex AI 模式）
3. **包名**：类位于 `org.springframework.ai.google.genai`，而非 `org.springframework.ai.vertexai.gemini`
4. **属性前缀**：使用 `spring.ai.google.genai`，而非 `spring.ai.vertex.ai.gemini`

Google GenAI 既支持用 API key 快速原型开发，也支持通过 Google Cloud 凭证在 Vertex AI 上进行生产部署。

## 底层 Java 客户端 (Low-level Java Client)

Google GenAI 实现基于新的 Google GenAI Java SDK 构建，该 SDK 提供了一套现代、精简的 API 来访问 Gemini 模型。

## 相关笔记

- [[015 Chat Models]]
- [[013 Multimodality]]
- [[065 Tool Calling]]
- [[068 ChatModel Tool Calling]]
