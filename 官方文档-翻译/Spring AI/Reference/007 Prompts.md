---
created: 2026-10-28
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/prompt.html
status: 已完成
---

# 提示词 (Prompts)

> 原文：https://docs.spring.io/spring-ai/reference/api/prompt.html（Spring AI 2.1.0 Reference）

提示词 (Prompt) 是引导 AI 模型生成特定输出的输入。提示词的设计与措辞会显著影响模型的回答。

在 Spring AI 中与 AI 模型交互的最低层次上，Spring AI 对提示词的处理方式与 Spring MVC 中管理「视图 (View)」有些相似。这涉及到创建包含占位符的大量文本，用于容纳动态内容。随后，这些占位符会根据用户请求或应用程序中的其他代码进行替换。另一个类比是包含占位符的 SQL 语句。

随着 Spring AI 的演进，它会引入更高层次的抽象来与 AI 模型交互。本节描述的基础类在角色和功能上可以类比为 JDBC。例如，`ChatModel` 类类似于 JDK 中的核心 JDBC 库。`ChatClient` 类可以类比为 `JdbcClient`，它构建在 `ChatModel` 之上，并通过 `Advisor` 提供更高级的结构，用于考虑与模型的历史交互、用额外的上下文文档增强提示词，以及引入代理式（agentic）行为。

提示词的结构在 AI 领域中随时间不断演化。最初，提示词只是简单的字符串。随着时间推移，它们逐渐包含像 "USER:" 这样的占位符，AI 模型能够识别这些占位符。OpenAI 通过在处理前将多条消息字符串按不同角色进行划分，为提示词引入了更多的结构化。

## API 概览 (API Overview)

### Prompt

通常使用 `ChatModel` 的 `call()` 方法，该方法接受一个 `Prompt` 实例并返回 `ChatResponse`。

`Prompt` 类作为一个容器，包含一组有序的 `Message` 对象和请求的 `ChatOptions`。每个 `Message` 都体现提示词中的唯一角色，内容和意图各不相同。这些角色可以涵盖多种元素，从用户询问到 AI 生成的响应，再到相关的背景信息。这种组织方式使得与 AI 模型的交互更加复杂和细致，因为提示词由多条消息构建而成，每条消息都在对话中承担特定的角色。

下面是 Prompt 类的截断版本，为简洁起见省略了构造方法和工具方法：

```java
public class Prompt implements ModelRequest<List<Message>> {

    private final List<Message> messages;

    private ChatOptions chatOptions;
}
```

#### 便捷方法 (Convenience Methods)

`Prompt` 类提供了若干便捷方法，用于按角色访问消息：

**单条消息访问：**

- `getUserMessage()`：返回提示词中最后一条用户消息，如果不存在则返回空的 `UserMessage`
- `getSystemMessage()`：返回提示词中第一条系统消息，如果不存在则返回空的 `SystemMessage`
- `getLastUserOrToolResponseMessage()`：返回最后一条用户或工具响应消息，对会话连续性很有用

**多条消息访问：**

- `getUserMessages()`：返回提示词中所有用户消息的列表，保持其原有顺序
- `getSystemMessages()`：返回提示词中所有系统消息的列表，保持其原有顺序

这些方法在处理多轮对话或需要按角色处理消息时特别有用。

### Message

`Message` 接口封装了 `Prompt` 的文本内容、一组元数据属性，以及一个称为 `MessageType` 的分类。

接口定义如下：

```java
public interface Content {

	String getContent();

	Map<String, Object> getMetadata();
}

public interface Message extends Content {

	MessageType getMessageType();
}
```

多模态消息类型还实现了 `MediaContent` 接口，提供 `Media` 内容对象的列表。

```java
public interface MediaContent extends Content {

	Collection<Media> getMedia();

}
```

`Message` 接口的各种实现对应于 AI 模型能够处理的不同消息类别。模型根据对话角色来区分消息类别。

![Spring AI Message API](https://docs.spring.io/spring-ai/reference/_images/spring-ai-message-api.jpg)

这些角色实际上通过下文讨论的 `MessageType` 来映射。

#### 角色 (Roles)

每条消息都被赋予特定的角色。这些角色对消息进行分类，使 AI 模型明确提示词每一部分的上下文和目的。这种结构化的方法增强了对 AI 沟通的细腻程度和有效性，因为提示词的每一部分都在交互中扮演独特且明确的角色。

主要角色有：

- 系统角色 (System Role)：引导 AI 的行为和响应风格，为 AI 如何解释和回应输入设定参数或规则。它类似于在开始对话之前向 AI 下达指令。
- 用户角色 (User Role)：代表用户的输入——他们对 AI 提出的问题、命令或陈述。这一角色至关重要，因为它是 AI 响应的基础。
- 助手角色 (Assistant Role)：AI 对用户输入的响应。它不仅仅是回答或反应，对维持对话流程也至关重要。通过跟踪 AI 之前的响应（即其 Assistant Role 消息），系统能够确保交互的一致性和上下文相关性。Assistant 消息还可以包含函数工具调用（Function Tool Call）请求信息。它就像是 AI 中的一个特殊功能，在需要时执行特定功能，例如计算、获取数据或其他超出单纯对话的任务。
- 工具/函数角色 (Tool/Function Role)：工具/函数角色专注于针对 Tool Call Assistant 消息返回附加信息。

在 Spring AI 中，角色用枚举表示，如下所示：

```java
public enum MessageType {

	USER("user"),

	ASSISTANT("assistant"),

	SYSTEM("system"),

	TOOL("tool");

    ...
}
```

### PromptTemplate

Spring AI 中提示词模板化的一个关键组件是 `PromptTemplate` 类，旨在便于创建结构化的提示词，然后将其发送给 AI 模型进行处理。

```java
public class PromptTemplate implements PromptTemplateActions, PromptTemplateMessageActions {

    // Other methods to be discussed later
}
```

该类使用 `TemplateRenderer` API 来渲染模板。默认情况下，Spring AI 使用 `StTemplateRenderer` 实现，它基于 Terence Parr 开发的开源 [StringTemplate](https://www.stringtemplate.org/) 引擎。模板变量通过 `{}` 语法识别，但你也可以配置分隔符以使用其他语法。

```java
public interface TemplateRenderer extends BiFunction<String, Map<String, Object>, String> {

	@Override
	String apply(String template, Map<String, Object> variables);

}
```

Spring AI 使用 `TemplateRenderer` 接口来处理将变量实际替换到模板字符串中。默认实现使用 [StringTemplate](#StringTemplate)。如果你需要自定义逻辑，可以提供自己的 `TemplateRenderer` 实现。对于不需要模板渲染的场景（例如模板字符串已经是完整的），你可以使用提供的 `NoOpTemplateRenderer`。

使用 `<` 和 `>` 作为分隔符的自定义 StringTemplate 渲染器的示例：

```java
PromptTemplate promptTemplate = PromptTemplate.builder()
    .renderer(StTemplateRenderer.builder().startDelimiterToken('<').endDelimiterToken('>').build())
    .template("""
            Tell me the names of 5 movies whose soundtrack was composed by <composer>.
            """)
    .build();

String prompt = promptTemplate.render(Map.of("composer", "John Williams"));
```

该类实现的接口支持提示词创建的不同方面：

`PromptTemplateStringActions` 专注于创建和渲染提示词字符串，代表最基本的提示词生成形式。

`PromptTemplateMessageActions` 专为通过生成和操作 `Message` 对象来创建提示词而设计。

`PromptTemplateActions` 旨在返回 `Prompt` 对象，可以将其传递给 `ChatModel` 以生成响应。

虽然这些接口在许多项目中可能不会大量使用，但它们展示了提示词创建的不同方法。

实现的接口如下：

```java
public interface PromptTemplateStringActions {

	String render();

	String render(Map<String, Object> model);

}
```

方法 `String render()`：在没有外部输入的情况下将提示词模板渲染为最终的字符串形式，适用于没有占位符或动态内容的模板。

方法 `String render(Map<String, Object> model)`：扩展渲染功能以包含动态内容。它使用 `Map<String, Object>`，其中键是提示词模板中的占位符名称，值是待插入的动态内容。

```java
public interface PromptTemplateMessageActions {

	Message createMessage();

    Message createMessage(List<Media> mediaList);

	Message createMessage(Map<String, Object> model);

}
```

方法 `Message createMessage()`：在没有额外数据的情况下创建 `Message` 对象，用于静态或预定义的消息内容。

方法 `Message createMessage(List<Media> mediaList)`：创建包含静态文本和媒体内容的 `Message` 对象。

方法 `Message createMessage(Map<String, Object> model)`：扩展消息创建以集成动态内容，接受 `Map<String, Object>`，其中每个条目表示消息模板中的一个占位符及其对应的动态值。

```java
public interface PromptTemplateActions extends PromptTemplateStringActions {

	Prompt create();

	Prompt create(ChatOptions modelOptions);

	Prompt create(Map<String, Object> model);

	Prompt create(Map<String, Object> model, ChatOptions modelOptions);

}
```

方法 `Prompt create()`：在没有外部数据输入的情况下生成 `Prompt` 对象，非常适合静态或预定义的提示词。

方法 `Prompt create(ChatOptions modelOptions)`：在没有外部数据输入的情况下生成 `Prompt` 对象，并带有针对聊天请求的特定选项。

方法 `Prompt create(Map<String, Object> model)`：扩展提示词创建能力以包含动态内容，接受 `Map<String, Object>`，其中每个映射条目是提示词模板中的占位符及其关联的动态值。

方法 `Prompt create(Map<String, Object> model, ChatOptions modelOptions)`：扩展提示词创建能力以包含动态内容，接受 `Map<String, Object>`，其中每个映射条目是提示词模板中的占位符及其关联的动态值，并带有针对聊天请求的特定选项。

## 使用示例 (Example Usage)

下面是一个摘自 [AI Workshop on PromptTemplates](https://github.com/Azure-Samples/spring-ai-azure-workshop/blob/main/2-README-prompt-templating.md) 的简单示例。

```java
PromptTemplate promptTemplate = new PromptTemplate("Tell me a {adjective} joke about {topic}");

Prompt prompt = promptTemplate.create(Map.of("adjective", adjective, "topic", topic));

return chatModel.call(prompt).getResult();
```

下面是一个摘自 [AI Workshop on Roles](https://github.com/Azure-Samples/spring-ai-azure-workshop/blob/main/3-README-prompt-roles.md) 的另一个示例。

```java
String userText = """
    Tell me about three famous pirates from the Golden Age of Piracy and why they did.
    Write at least a sentence for each pirate.
    """;

Message userMessage = new UserMessage(userText);

String systemText = """
  You are a helpful AI assistant that helps people find information.
  Your name is {name}
  You should reply to the user's request with your name and also in the style of a {voice}.
  """;

SystemPromptTemplate systemPromptTemplate = new SystemPromptTemplate(systemText);
Message systemMessage = systemPromptTemplate.createMessage(Map.of("name", name, "voice", voice));

Prompt prompt = new Prompt(List.of(userMessage, systemMessage));

List<Generation> response = chatModel.call(prompt).getResults();
```

这展示了如何使用 `SystemPromptTemplate` 创建具有系统角色的 `Message`（传入占位符值），从而构建 `Prompt` 实例。然后，具有 `user` 角色的消息与具有 `system` 角色的消息组合起来形成提示词。接着将提示词传递给 ChatModel 以获得生成式响应。

### 使用自定义模板渲染器 (Using a Custom Template Renderer)

你可以通过实现 `TemplateRenderer` 接口并将其传递给 `PromptTemplate` 构造函数来使用自定义模板渲染器。你也可以继续使用默认的 `StTemplateRenderer`，但使用自定义配置。

默认情况下，模板变量通过 `{}` 语法识别。如果你打算在提示词中包含 JSON，你可能希望使用不同的语法以避免与 JSON 语法冲突。例如，你可以使用 `<` 和 `>` 作为分隔符。

```java
PromptTemplate promptTemplate = PromptTemplate.builder()
    .renderer(StTemplateRenderer.builder().startDelimiterToken('<').endDelimiterToken('>').build())
    .template("""
            Tell me the names of 5 movies whose soundtrack was composed by <composer>.
            """)
    .build();

String prompt = promptTemplate.render(Map.of("composer", "John Williams"));
```

### 使用资源代替原始字符串 (Using Resources Instead of Raw Strings)

Spring AI 支持 `org.springframework.core.io.Resource` 抽象，因此你可以将提示词数据放在文件中，并直接在 `PromptTemplate` 中使用。例如，你可以在 Spring 管理的组件中定义一个字段来获取 `Resource`。

```java
@Value("classpath:/prompts/system-message.st")
private Resource systemResource;
```

然后将该资源直接传递给 `SystemPromptTemplate`。

```java
SystemPromptTemplate systemPromptTemplate = new SystemPromptTemplate(systemResource);
```

## 提示词工程 (Prompt Engineering)

在生成式 AI 中，创建提示词是开发人员的一项重要任务。这些提示词的质量和结构显著影响 AI 输出的有效性。在精心设计提示词上投入时间和精力，可以显著提升 AI 的结果。

在 AI 社区中，分享和讨论提示词是一种常见做法。这种协作方式不仅营造了共同学习的环境，还有助于发现和使用高度有效的提示词。

该领域的研究通常涉及分析和比较不同的提示词，以评估它们在各种情况下的有效性。例如，一项重要研究证明，以 "Take a deep breath and work on this problem step by step" 开头能显著提高问题解决的效率。这凸显了精心选择的语言对生成式 AI 系统性能的影响。

掌握提示词的最有效用法（尤其是在 AI 技术快速发展的背景下）是一项持续的挑战。你应该认识到提示词工程的重要性，并考虑利用社区和研究中的洞见来改进提示词创建策略。

### 创建有效的提示词 (Creating Effective Prompts)

在开发提示词时，重要的是整合若干关键组件以确保清晰性和有效性：

- **指令 (Instructions)**：向 AI 提供清晰直接的指令，就像与人类沟通一样。这种清晰度对于帮助 AI「理解」期望至关重要。
- **外部上下文 (External Context)**：在必要时，为 AI 的响应提供相关的背景信息或具体指导。这种「外部上下文」为提示词定界，帮助 AI 把握整体场景。
- **用户输入 (User Input)**：这是直白的部分——用户的直接请求或问题，构成提示词的核心。
- **输出指示 (Output Indicator)**：这一方面可能比较棘手。它涉及指定 AI 响应的期望格式，例如 JSON。但请注意，AI 并不总是严格遵循此格式。例如，它可能会在实际 JSON 数据之前添加 "here is your JSON" 之类的短语，或者有时生成一个并不准确的类 JSON 结构。

在创建提示词时，向 AI 提供预期问答格式的示例可能非常有益。这种做法帮助 AI「理解」查询的结构和意图，从而带来更精确、更相关的响应。虽然本文档未深入探讨这些技术，但它们为在 AI 提示词工程方面的进一步探索提供了起点。

以下是可供进一步研究的资源列表。

#### 简单技术 (Simple Techniques)

- **[文本摘要 (Text Summarization)](https://www.promptingguide.ai/introduction/examples.en#text-summarization)**：
  将大量文本缩减为简洁的摘要，捕捉关键要点和主要思想，同时省略不那么重要的细节。
- **[问答 (Question Answering)](https://www.promptingguide.ai/introduction/examples.en#question-answering)**：
  专注于根据用户提出的问题，从提供的文本中推导出具体的答案。它涉及针对查询精准定位并提取相关信息。
- **[文本分类 (Text Classification)](https://www.promptingguide.ai/introduction/examples.en#text-classification)**：
  系统地将文本分类到预定义的类别或组中，分析文本并根据其内容将其分配到最合适的类别。
- **[对话 (Conversation)](https://www.promptingguide.ai/introduction/examples.en#conversation)**：
  创建交互式对话，AI 可以与用户进行来回交流，模拟自然的对话流程。
- **[代码生成 (Code Generation)](https://www.promptingguide.ai/introduction/examples.en#code-generation)**：
  基于特定用户要求或描述生成功能性的代码片段，将自然语言指令转换为可执行的代码。

#### 高级技术 (Advanced Techniques)

- **[零样本 (Zero-shot)](https://www.promptingguide.ai/techniques/zeroshot)、[少样本学习 (Few-shot Learning)](https://www.promptingguide.ai/techniques/fewshot)**：
  使模型能够在几乎没有（甚至没有）特定问题类型先前示例的情况下做出准确的预测或响应，利用学习到的泛化能力理解并执行新任务。
- **[思维链 (Chain-of-Thought)](https://www.promptingguide.ai/techniques/cot)**：
  将多个 AI 响应链接起来，创建连贯且具有上下文意识的对话。它帮助 AI 保持讨论的主线，确保相关性和连续性。
- **[ReAct (Reason + Act)](https://www.promptingguide.ai/techniques/react)**：
  在这种方法中，AI 首先分析（推理）输入，然后确定最合适的行动或响应。它将理解与决策相结合。

#### Microsoft Guidance

- **[提示词创建与优化框架](https://github.com/microsoft/guidance)**：
  微软提供了一种结构化的方法来开发和改进提示词。该框架指导用户创建有效的提示词，以从 AI 模型中引出期望的响应，优化交互的清晰度和效率。

## 令牌 (Tokens)

令牌 (Token) 在 AI 模型处理文本中起着至关重要的作用，它作为一座桥梁，将单词（按我们的理解）转换为 AI 模型可以处理的格式。这种转换分两个阶段进行：单词在输入时被转换为令牌，然后这些令牌在输出时又被转换回单词。

分词 (Tokenization)——将文本分解为令牌的过程——是 AI 模型理解和处理语言的基础。AI 模型以这种分词后的格式来理解并响应提示词。

为了更好地理解令牌，可以将其视为单词的片段。通常，一个令牌大约代表四分之三个单词。例如，莎士比亚的全部作品总计约 900,000 个单词，将对应大约 120 万个令牌。

试试 [OpenAI Tokenizer UI](https://platform.openai.com/tokenizer)，看看单词是如何被转换为令牌的。

令牌除了其在 AI 处理中的技术角色外，还有实际的含义，尤其是在计费和模型能力方面：

- 计费 (Billing)：AI 模型服务通常根据令牌使用量计费。输入（提示词）和输出（响应）都计入总令牌数，因此较短的提示词更具成本效益。
- 模型限制 (Model Limits)：不同的 AI 模型有不同的令牌限制，这定义了它们的「上下文窗口 (Context Window)」——一次能处理的最大信息量。例如，GPT-3 的限制是 4K 令牌，而 Claude 2 和 Meta Llama 2 等其他模型的限制是 100K 令牌，一些研究模型甚至能处理多达 100 万个令牌。
- 上下文窗口 (Context Window)：模型的令牌限制决定了其上下文窗口。超出此限制的输入不会被模型处理。只发送处理所需的最小有效信息集至关重要。例如，当询问 "Hamlet" 时，没有必要包含莎士比亚其他所有作品的令牌。
- 响应元数据 (Response Metadata)：AI 模型响应的元数据包含所使用的令牌数量，这是管理使用量和成本的重要信息。

## 消息部件 (Message Parts) — 2.1 变更

`AbstractMessage` 的所有子类把内容保存为有序的 `MessagePart` 条目列表，通过 `getParts()` 获取。`getText()` 拼接 `TextPart` 条目，`getMedia()`（`UserMessage` 上）按部件顺序选取 `MediaPart` 条目，因此这两个访问器仍是部件之上的有效视图。文本与媒体因此可以在用户消息中交错：按希望送达模型的顺序添加部件。

```java
UserMessage message = UserMessage.builder()
    .part(TextPart.of("What is in this picture?"))
    .part(MediaPart.of(image))
    .part(TextPart.of("Answer in one sentence."))
    .build();
```

`text(...)` 与 `media(...)` builder 方法继续可用，并替换对应的部件，因此通过 `mutate().text(...)` 改写问题的 advisor 会保留媒体。不显式使用部件的 builder 产生遗留顺序：文本在前、媒体在后。`AssistantMessage` 的 builder 遵循同样的规则：`content(...)`、`toolCalls(...)`、`media(...)` 就地替换文本、工具调用和媒体部件，因此 `mutate().content(...)` 改写文本而不移动推理或工具调用，`mutate().toolCalls(List.of())` 移除工具调用。同样，`ToolResponseMessage` builder 上的 `responses(...)` 替换其工具结果部件。这些 setter 在消息构建时生效，因此也会替换在 setter 调用之后才添加到 builder 的同类型部件。当 builder 不持有某 setter 对应类型的部件时，新部件放在遗留顺序的位置：文本在工具调用和媒体部件之前，工具调用在媒体部件之前，媒体在最后。`getMedia()` 列表是不可变视图；请通过 builder 添加媒体。

## 相关笔记

- [[004 Chat Client API]]
- [[006 Recursive Advisors]]
- [[008 Chat Response Metadata]]
- [[009 Structured Output]]
