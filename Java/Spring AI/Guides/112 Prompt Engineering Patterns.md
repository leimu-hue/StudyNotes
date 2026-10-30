---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/prompt-engineering-patterns.html
status: 已完成
---

# 提示工程模式 (Prompt Engineering Patterns)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/prompt-engineering-patterns.html（Spring AI 2.0.2 Reference）

基于这份全面的 [Prompt Engineering 指南 (Prompt Engineering Guide)](https://www.kaggle.com/whitepaper-prompt-engineering)，本文给出提示工程（Prompt Engineering）技术的实用实现。该指南涵盖有效提示工程的理论、原则与模式，而本文则演示如何使用 Spring AI 的流畅式 [[Java/Spring AI/Reference/004 Chat Client API|ChatClient API]] 把这些概念转化为可运行的 Java 代码。本文使用的示例源码位于：[Prompt Engineering Patterns Examples](https://github.com/spring-projects/spring-ai-examples/tree/main/prompt-engineering/prompt-engineering-patterns)。

## 1. 配置 (Configuration)

配置部分说明如何用 Spring AI 搭建并调优大语言模型（LLM）。它涵盖为你的用例选择合适的 LLM 提供商，以及配置那些控制模型输出质量、风格与格式的重要生成参数。

### LLM 提供商选择 (LLM Provider Selection)

进行提示工程时，你首先要选择一个模型。Spring AI 支持[多种 LLM 提供商 (multiple LLM providers)](https://docs.spring.io/spring-ai/reference/api/chat/comparison.html)（例如 OpenAI、Anthropic、Google GenAI、AWS Bedrock、Ollama 等），让你无需改动应用代码即可切换提供商——只需更新配置即可。你只需添加所选启动器依赖 `spring-ai-starter-model-<MODEL-PROVIDER-NAME>`。例如，下面演示如何启用 Anthropic Claude API：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-anthropic</artifactId>
</dependency>
```

你可以这样指定 LLM 模型名称：

```java
.options(ChatOptions.builder()
        .model("claude-sonnet-4-6")  // Use Anthropic's Claude model
        .build())
```

有关如何启用各个模型的详细信息，请参阅[[Java/Spring AI/Reference/Models/015 Chat Models|参考文档 (reference docs)]]。

### LLM 输出配置 (LLM Output Configuration)

![对话选项流程 (chat options flow)](https://docs.spring.io/spring-ai/reference/_images/chat-options-flow.jpg)

在深入提示工程技术之前，理解如何配置 LLM 的输出行为至关重要。Spring AI 提供了若干配置项，让你可以通过 [[Java/Spring AI/Reference/Models/015 Chat Models|ChatOptions]] 构建器控制生成的各个方面。

所有配置既可以像下面示例那样以编程方式应用，也可以在启动时通过 Spring 应用属性设置。

#### Temperature

Temperature 控制模型响应的随机性或「创造力」。

* *较低的值（0.0-0.3）*：更确定、更聚焦的响应。更适合事实性问题、分类任务，或对一致性要求很高的任务。
* *中等值（0.4-0.7）*：在确定性与创造力之间取得平衡。适合一般用例。
* *较高的值（0.8-1.0）*：更具创造性、更多样、也可能更出人意料的响应。更适合创意写作、头脑风暴或生成多种备选方案。

```java
.options(ChatOptions.builder()
        .temperature(0.1)  // Very deterministic output
        .build())
```

理解 temperature 对提示工程至关重要，因为不同技术受益于不同的 temperature 设置。

#### 输出长度 (MaxTokens)

`maxTokens` 参数限制模型在响应中可以生成多少个 token（词片段）。

* *低值（5-25）*：用于单词、短语或分类标签。
* *中等值（50-500）*：用于段落或简短说明。
* *高值（1000+）*：用于长篇内容、故事或复杂解释。

```java
.options(ChatOptions.builder()
        .maxTokens(250)  // Medium-length response
        .build())
```

设置合适的输出长度很重要，可确保你得到完整的响应而不会有不必要的啰嗦。

#### 采样控制（Top-K 与 Top-P）(Sampling Controls (Top-K and Top-P))

这些参数让你在生成过程中对 token 选择过程进行细粒度控制。

* *Top-K*：把 token 选择限制在最可能的 K 个候选中。较高的值（例如 40-50）会带来更多多样性。
* *Top-P（核采样，nucleus sampling）*：从累计概率超过 P 的最小 token 集合中动态选择。常见取值如 0.8-0.95。

```java
.options(ChatOptions.builder()
        .topK(40)      // Consider only the top 40 tokens
        .topP(0.8)     // Sample from tokens that cover 80% of probability mass
        .build())
```

这些采样控制会与 temperature 共同作用，塑造响应的特征。

#### 结构化响应格式 (Structured Response Format)

除了纯文本响应（使用 `.content()`），Spring AI 还让你可以轻松地用 `.entity()` 方法把 LLM 响应直接映射为 Java 对象。

```java
enum Sentiment {
    POSITIVE, NEUTRAL, NEGATIVE
}

Sentiment result = chatClient.prompt("...")
        .call()
        .entity(Sentiment.class);
```

当你配合指示模型返回结构化数据的系统提示词时，这一特性尤为强大。

#### 模型特定的选项 (Model-Specific Options)

可移植的 `ChatOptions` 在不同 LLM 提供商之间提供一致接口，与此同时 Spring AI 也提供模型特定的选项类，用于暴露提供商特有的功能与配置。这些模型特定选项让你能够利用每个 LLM 提供商的独特能力。

```java
// Using OpenAI-specific options
OpenAiChatOptions openAiOptions = OpenAiChatOptions.builder()
        .model("gpt-4o")
        .temperature(0.2)
        .frequencyPenalty(0.5)      // OpenAI-specific parameter
        .presencePenalty(0.3)       // OpenAI-specific parameter
        .responseFormat(new ResponseFormat("json_object"))  // OpenAI-specific JSON mode
        .seed(42)                   // OpenAI-specific deterministic generation
        .build();

String result = chatClient.prompt("...")
        .options(openAiOptions)
        .call()
        .content();

// Using Anthropic-specific options
AnthropicChatOptions anthropicOptions = AnthropicChatOptions.builder()
        .model("claude-sonnet-4-6")
        .temperature(0.2)
        .topK(40)                   // Anthropic-specific parameter
        .thinkingEnabled(1000)                              // Anthropic-specific thinking configuration
        .build();

String result = chatClient.prompt("...")
        .options(anthropicOptions)
        .call()
        .content();
```

每个模型提供商都有自己的对话选项实现（例如 `OpenAiChatOptions`、`AnthropicChatOptions`、`MistralAiChatOptions`），它们在暴露提供商特有参数的同时仍实现公共接口。这种方式让你可以灵活选择：需要跨提供商兼容时使用可移植选项，需要访问特定提供商的独有特性时使用模型特定选项。

请注意，使用模型特定选项会让你的代码与该提供商绑定，从而降低可移植性。这是在访问高级提供商特有特性与保持应用提供商无关性之间的权衡。

## 2. 提示工程技术 (Prompt Engineering Techniques)

下面的每一节都实现了指南中的某种提示工程技术。结合「Prompt Engineering」指南与这些实现一起阅读，你不仅能全面理解有哪些提示工程技术可用，还能理解如何在生产级 Java 应用中有效地实现它们。

### 2.1 零样本提示 (Zero-Shot Prompting)

零样本提示（Zero-shot prompting）指不提供任何示例，直接要求 AI 执行某项任务。这种方式检验模型从零开始理解并执行指令的能力。大语言模型在海量文本语料上训练，因此无需显式示例即可理解「翻译」「摘要」或「分类」这类任务的含义。

当任务较为直接、模型很可能在训练中见过类似示例，且你希望尽量缩短提示词长度时，零样本方式是理想选择。不过其表现会随任务复杂度以及指令表述质量而变化。

```java
// Implementation of Section 2.1: General prompting / zero shot (page 15)
public void pt_zero_shot(ChatClient chatClient) {
    enum Sentiment {
        POSITIVE, NEUTRAL, NEGATIVE
    }

    Sentiment reviewSentiment = chatClient.prompt("""
            Classify movie reviews as POSITIVE, NEUTRAL or NEGATIVE.
            Review: "Her" is a disturbing study revealing the direction
            humanity is headed if AI is allowed to keep evolving,
            unchecked. I wish there were more movies like this masterpiece.
            Sentiment:
            """)
            .options(ChatOptions.builder()
                    .model("claude-sonnet-4-6")
                    .temperature(0.1)
                    .maxTokens(5)
                    .build())
            .call()
            .entity(Sentiment.class);

    System.out.println("Output: " + reviewSentiment);
}
```

该示例展示了在不提供示例的情况下对电影评论情感进行分类。注意其中较低的 temperature（0.1）以获得更确定的结果，以及直接通过 `.entity(Sentiment.class)` 映射到 Java 枚举。

*参考：* Brown, T. B., et al. (2020). "Language Models are Few-Shot Learners." arXiv:2005.14165. [https://arxiv.org/abs/2005.14165](https://arxiv.org/abs/2005.14165)

### 2.2 单样本与少样本提示 (One-Shot & Few-Shot Prompting)

少样本提示（Few-shot prompting）向模型提供一个或多个示例，以帮助引导其响应，对于需要特定输出格式的任务尤其有用。通过展示期望的输入-输出对示例，模型可以学到其中的模式并应用到新输入上，而无需显式更新参数。

单样本（One-shot）只提供一个示例，适用于示例成本较高或模式相对简单的场景。少样本使用多个示例（通常是 3-5 个），帮助模型更好地理解更复杂任务中的模式，或展示正确输出的不同变体。

```java
// Implementation of Section 2.2: One-shot & few-shot (page 16)
public void pt_one_shot_few_shots(ChatClient chatClient) {
    String pizzaOrder = chatClient.prompt("""
            Parse a customer's pizza order into valid JSON

            EXAMPLE 1:
            I want a small pizza with cheese, tomato sauce, and pepperoni.
            JSON Response:
            ```
            {
                "size": "small",
                "type": "normal",
                "ingredients": ["cheese", "tomato sauce", "pepperoni"]
            }
            ```

            EXAMPLE 2:
            Can I get a large pizza with tomato sauce, basil and mozzarella.
            JSON Response:
            ```
            {
                "size": "large",
                "type": "normal",
                "ingredients": ["tomato sauce", "basil", "mozzarella"]
            }
            ```

            Now, I would like a large pizza, with the first half cheese and mozzarella.
            And the other tomato sauce, ham and pineapple.
            """)
            .options(ChatOptions.builder()
                    .model("claude-sonnet-4-6")
                    .temperature(0.1)
                    .maxTokens(250)
                    .build())
            .call()
            .content();
}
```

少样本提示对于需要特定格式、处理边界情况、或任务定义缺少示例就容易产生歧义的场景尤其有效。示例的质量与多样性会显著影响表现。

*参考：* Brown, T. B., et al. (2020). "Language Models are Few-Shot Learners." arXiv:2005.14165. [https://arxiv.org/abs/2005.14165](https://arxiv.org/abs/2005.14165)

### 2.3 系统、上下文与角色提示 (System, contextual and role prompting)

#### 系统提示 (System Prompting)

系统提示（System prompting）为语言模型设定整体上下文与目的，界定模型应当做些什么的「全局图景」。它确立模型响应的行为框架、约束与高层目标，并与具体的用户查询相区分。

系统提示在整段对话中充当持久的「使命声明」，让你可以设置输出格式、语气、伦理边界或角色定义等全局参数。与聚焦具体任务的用户提示不同，系统提示规定了应如何解读所有用户提示。

```java
// Implementation of Section 2.3.1: System prompting
public void pt_system_prompting_1(ChatClient chatClient) {
    String movieReview = chatClient
            .prompt()
            .system("Classify movie reviews as positive, neutral or negative. Only return the label in uppercase.")
            .user("""
                    Review: "Her" is a disturbing study revealing the direction
                    humanity is headed if AI is allowed to keep evolving,
                    unchecked. It's so disturbing I couldn't watch it.

                    Sentiment:
                    """)
            .options(ChatOptions.builder()
                    .model("claude-sonnet-4-6")
                    .temperature(1.0)
                    .topK(40)
                    .topP(0.8)
                    .maxTokens(5)
                    .build())
            .call()
            .content();
}
```

当系统提示与 Spring AI 的实体映射能力结合时尤为强大：

```java
// Implementation of Section 2.3.1: System prompting with JSON output
record MovieReviews(Movie[] movie_reviews) {
    enum Sentiment {
        POSITIVE, NEUTRAL, NEGATIVE
    }

    record Movie(Sentiment sentiment, String name) {
    }
}

MovieReviews movieReviews = chatClient
        .prompt()
        .system("""
                Classify movie reviews as positive, neutral or negative. Return
                valid JSON.
                """)
        .user("""
                Review: "Her" is a disturbing study revealing the direction
                humanity is headed if AI is allowed to keep evolving,
                unchecked. It's so disturbing I couldn't watch it.

                JSON Response:
                """)
        .call()
        .entity(MovieReviews.class);
```

系统提示在多轮对话中尤其有价值，可确保在多个查询之间保持一致行为，也适合用于确立应作用于所有响应的格式约束（如 JSON 输出）。

*参考：* OpenAI. (2022). "System Message." [https://platform.openai.com/docs/guides/chat/introduction](https://platform.openai.com/docs/guides/chat/introduction)

#### 角色提示 (Role Prompting)

角色提示（Role prompting）指示模型采用特定角色或人格，从而影响其生成内容的方式。通过为模型指定特定的身份、专业能力或视角，你可以影响其响应的风格、语气、深度与叙述框架。

角色提示利用了模型模拟不同专业领域与沟通风格的能力。常见角色包括专家型（例如「你是一位经验丰富的数据科学家」）、职业型（例如「充当一名导游」）或风格化角色（例如「像莎士比亚那样解释」）。

```java
// Implementation of Section 2.3.2: Role prompting
public void pt_role_prompting_1(ChatClient chatClient) {
    String travelSuggestions = chatClient
            .prompt()
            .system("""
                    I want you to act as a travel guide. I will write to you
                    about my location and you will suggest 3 places to visit near
                    me. In some cases, I will also give you the type of places I
                    will visit.
                    """)
            .user("""
                    My suggestion: "I am in Amsterdam and I want to visit only museums."
                    Travel Suggestions:
                    """)
            .call()
            .content();
}
```

角色提示还可以配合风格指令一起使用：

```java
// Implementation of Section 2.3.2: Role prompting with style instructions
public void pt_role_prompting_2(ChatClient chatClient) {
    String humorousTravelSuggestions = chatClient
            .prompt()
            .system("""
                    I want you to act as a travel guide. I will write to you about
                    my location and you will suggest 3 places to visit near me in
                    a humorous style.
                    """)
            .user("""
                    My suggestion: "I am in Amsterdam and I want to visit only museums."
                    Travel Suggestions:
                    """)
            .call()
            .content();
}
```

这一技术在以下场景尤为有效：需要专门领域知识、需要在多次响应间保持统一语气、以及希望创建更具吸引力与个性化的用户交互。

*参考：* Shanahan, M., et al. (2023). "Role-Play with Large Language Models." arXiv:2305.16367. [https://arxiv.org/abs/2305.16367](https://arxiv.org/abs/2305.16367)

#### 上下文提示 (Contextual Prompting)

上下文提示（Contextual prompting）通过传入上下文参数为模型提供额外背景信息。这一技术充实了模型对具体情境的理解，从而在不使主指令变得杂乱的前提下给出更相关、更贴合需求的响应。

通过提供上下文信息，你帮助模型理解与当前查询相关的特定领域、受众、约束或背景事实。这会带来更准确、更相关、且框架更恰当的响应。

```java
// Implementation of Section 2.3.3: Contextual prompting
public void pt_contextual_prompting(ChatClient chatClient) {
    String articleSuggestions = chatClient
            .prompt()
            .user(u -> u.text("""
                    Suggest 3 topics to write an article about with a few lines of
                    description of what this article should contain.

                    Context: {context}
                    """)
                    .param("context", "You are writing for a blog about retro 80's arcade video games."))
            .call()
            .content();
}
```

Spring AI 通过 `param()` 方法注入上下文变量，让上下文提示变得非常简洁。当模型需要特定领域知识、当需要让响应适配特定受众或场景、以及当需要确保响应符合特定约束或要求时，这一技术尤其有价值。

*参考：* Liu, P., et al. (2021). "What Makes Good In-Context Examples for GPT-3?" arXiv:2101.06804. [https://arxiv.org/abs/2101.06804](https://arxiv.org/abs/2101.06804)

### 2.4 退一步提示 (Step-Back Prompting)

退一步提示（Step-back prompting）通过先获取背景知识，把复杂请求拆解为更简单的步骤。这一技术鼓励模型先「退后一步」，从更宽的语境、基本原理或与问题相关的一般性知识出发思考，然后再处理具体查询。

通过把复杂问题分解为更易处理的组成部分并先建立基础知识，模型可以对困难问题给出更准确的响应。

```java
// Implementation of Section 2.4: Step-back prompting
public void pt_step_back_prompting(ChatClient.Builder chatClientBuilder) {
    // Set common options for the chat client
    var chatClient = chatClientBuilder
            .defaultOptions(ChatOptions.builder()
                    .model("claude-sonnet-4-6")
                    .temperature(1.0)
                    .topK(40)
                    .topP(0.8)
                    .maxTokens(1024)
                    .build())
            .build();

    // First get high-level concepts
    String stepBack = chatClient
            .prompt("""
                    Based on popular first-person shooter action games, what are
                    5 fictional key settings that contribute to a challenging and
                    engaging level storyline in a first-person shooter video game?
                    """)
            .call()
            .content();

    // Then use those concepts in the main task
    String story = chatClient
            .prompt()
            .user(u -> u.text("""
                    Write a one paragraph storyline for a new level of a first-
                    person shooter video game that is challenging and engaging.

                    Context: {step-back}
                    """)
                    .param("step-back", stepBack))
            .call()
            .content();
}
```

退一步提示对复杂推理任务、需要专门领域知识的问题、以及当你希望得到更全面细致的响应而非即时答案时尤为有效。

*参考：* Zheng, Z., et al. (2023). "Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models." arXiv:2310.06117. [https://arxiv.org/abs/2310.06117](https://arxiv.org/abs/2310.06117)

### 2.5 思维链（CoT）(Chain of Thought (CoT))

思维链提示（Chain of Thought prompting）鼓励模型对问题逐步推理，从而提升复杂推理任务的准确率。通过显式要求模型展示其推理过程、按逻辑步骤思考问题，你可以大幅提升需要多步推理的任务表现。

CoT 的工作方式是：鼓励模型在给出最终答案前生成中间推理步骤，这与人类解决复杂问题的方式类似。这让模型的思考过程变得显式，并帮助它得出更准确的结论。

```java
// Implementation of Section 2.5: Chain of Thought (CoT) - Zero-shot approach
public void pt_chain_of_thought_zero_shot(ChatClient chatClient) {
    String output = chatClient
            .prompt("""
                    When I was 3 years old, my partner was 3 times my age. Now,
                    I am 20 years old. How old is my partner?

                    Let's think step by step.
                    """)
            .call()
            .content();
}

// Implementation of Section 2.5: Chain of Thought (CoT) - Few-shot approach
public void pt_chain_of_thought_singleshot_fewshots(ChatClient chatClient) {
    String output = chatClient
            .prompt("""
                    Q: When my brother was 2 years old, I was double his age. Now
                    I am 40 years old. How old is my brother? Let's think step
                    by step.
                    A: When my brother was 2 years, I was 2 * 2 = 4 years old.
                    That's an age difference of 2 years and I am older. Now I am 40
                    years old, so my brother is 40 - 2 = 38 years old. The answer
                    is 38.
                    Q: When I was 3 years old, my partner was 3 times my age. Now,
                    I am 20 years old. How old is my partner? Let's think step
                    by step.
                    A:
                    """)
            .call()
            .content();
}
```

关键短语「Let's think step by step」会触发模型展示其推理过程。CoT 对数学问题、逻辑推理任务以及任何需要多步推理的问题尤其有价值。它通过让中间推理显式化来帮助减少错误。

*参考：* Wei, J., et al. (2022). "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models." arXiv:2201.11903. [https://arxiv.org/abs/2201.11903](https://arxiv.org/abs/2201.11903)

### 2.6 自洽性 (Self-Consistency)

自洽性（Self-consistency）指多次运行模型并汇总结果，以获得更可靠的答案。这一技术针对 LLM 输出的波动性，通过对同一问题采样多条不同的推理路径，并用多数投票选出最一致的答案。

通过用不同的 temperature 或采样设置生成多条推理路径，再汇总最终答案，自洽性提升了复杂推理任务的准确率。本质上它是针对 LLM 输出的一种集成（ensemble）方法。

```java
// Implementation of Section 2.6: Self-consistency
public void pt_self_consistency(ChatClient chatClient) {
    String email = """
            Hi,
            I have seen you use Wordpress for your website. A great open
            source content management system. I have used it in the past
            too. It comes with lots of great user plugins. And it's pretty
            easy to set up.
            I did notice a bug in the contact form, which happens when
            you select the name field. See the attached screenshot of me
            entering text in the name field. Notice the JavaScript alert
            box that I inv0k3d.
            But for the rest it's a great website. I enjoy reading it. Feel
            free to leave the bug in the website, because it gives me more
            interesting things to read.
            Cheers,
            Harry the Hacker.
            """;

    record EmailClassification(Classification classification, String reasoning) {
        enum Classification {
            IMPORTANT, NOT_IMPORTANT
        }
    }

    int importantCount = 0;
    int notImportantCount = 0;

    // Run the model 5 times with the same input
    for (int i = 0; i < 5; i++) {
        EmailClassification output = chatClient
                .prompt()
                .user(u -> u.text("""
                        Email: {email}
                        Classify the above email as IMPORTANT or NOT IMPORTANT. Let's
                        think step by step and explain why.
                        """)
                        .param("email", email))
                .options(ChatOptions.builder()
                        .temperature(1.0)  // Higher temperature for more variation
                        .build())
                .call()
                .entity(EmailClassification.class);

        // Count results
        if (output.classification() == EmailClassification.Classification.IMPORTANT) {
            importantCount++;
        } else {
            notImportantCount++;
        }
    }

    // Determine the final classification by majority vote
    String finalClassification = importantCount > notImportantCount ? 
            "IMPORTANT" : "NOT IMPORTANT";
}
```

自洽性对高风险决策、复杂推理任务、以及当你需要比单次响应更有信心的答案时尤其有价值。代价是由于多次 API 调用而增加了计算成本与延迟。

*参考：* Wang, X., et al. (2022). "Self-Consistency Improves Chain of Thought Reasoning in Language Models." arXiv:2203.11171. [https://arxiv.org/abs/2203.11171](https://arxiv.org/abs/2203.11171)

### 2.7 思维树（ToT）(Tree of Thoughts (ToT))

思维树（Tree of Thoughts，ToT）是一个高级推理框架，它通过同时探索多条推理路径来扩展思维链。它把问题求解视为一个搜索过程：模型生成不同的中间步骤，评估其前景，并探索最有希望的路径。

对于存在多种可能解法的复杂问题，或在找到最优路径前需要探索各种替代方案时，这一技术尤为强大。

> **注意**：原始的「Prompt Engineering」指南并未提供 ToT 的实现示例，很可能是因为其复杂性。下面是一个简化示例，用于演示其核心概念。

游戏求解的 ToT 示例：

```java
// Implementation of Section 2.7: Tree of Thoughts (ToT) - Game solving example
public void pt_tree_of_thoughts_game(ChatClient chatClient) {
    // Step 1: Generate multiple initial moves
    String initialMoves = chatClient
            .prompt("""
                    You are playing a game of chess. The board is in the starting position.
                    Generate 3 different possible opening moves. For each move:
                    1. Describe the move in algebraic notation
                    2. Explain the strategic thinking behind this move
                    3. Rate the move's strength from 1-10
                    """)
            .options(ChatOptions.builder()
                    .temperature(0.7)
                    .build())
            .call()
            .content();
    
    // Step 2: Evaluate and select the most promising move
    String bestMove = chatClient
            .prompt()
            .user(u -> u.text("""
                    Analyze these opening moves and select the strongest one:
                    {moves}
                    
                    Explain your reasoning step by step, considering:
                    1. Position control
                    2. Development potential
                    3. Long-term strategic advantage
                    
                    Then select the single best move.
                    """).param("moves", initialMoves))
            .call()
            .content();
    
    // Step 3: Explore future game states from the best move
    String gameProjection = chatClient
            .prompt()
            .user(u -> u.text("""
                    Based on this selected opening move:
                    {best_move}
                    
                    Project the next 3 moves for both players. For each potential branch:
                    1. Describe the move and counter-move
                    2. Evaluate the resulting position
                    3. Identify the most promising continuation
                    
                    Finally, determine the most advantageous sequence of moves.
                    """).param("best_move", bestMove))
            .call()
            .content();
}
```

*参考：* Yao, S., et al. (2023). "Tree of Thoughts: Deliberate Problem Solving with Large Language Models." arXiv:2305.10601. [https://arxiv.org/abs/2305.10601](https://arxiv.org/abs/2305.10601)

### 2.8 自动提示工程 (Automatic Prompt Engineering)

自动提示工程（Automatic Prompt Engineering，APE）使用 AI 生成并评估替代提示词。这一元技术利用语言模型自身来创建、精炼并基准测试不同的提示词变体，以找出特定任务的最优表述。

通过系统地生成并评估提示词变体，APE 可以找到比人工工程更有效的提示词，对复杂任务尤其如此。它本质上是用 AI 来提升自身表现的一种方式。

```java
// Implementation of Section 2.8: Automatic Prompt Engineering
public void pt_automatic_prompt_engineering(ChatClient chatClient) {
    // Generate variants of the same request
    String orderVariants = chatClient
            .prompt("""
                    We have a band merchandise t-shirt webshop, and to train a
                    chatbot we need various ways to order: "One Metallica t-shirt
                    size S". Generate 10 variants, with the same semantics but keep
                    the same meaning.
                    """)
            .options(ChatOptions.builder()
                    .temperature(1.0)  // High temperature for creativity
                    .build())
            .call()
            .content();

    // Evaluate and select the best variant
    String output = chatClient
            .prompt()
            .user(u -> u.text("""
                    Please perform BLEU (Bilingual Evaluation Understudy) evaluation on the following variants:
                    ----
                    {variants}
                    ----

                    Select the instruction candidate with the highest evaluation score.
                    """).param("variants", orderVariants))
            .call()
            .content();
}
```

APE 对于优化生产系统的提示词、应对人工提示工程已到瓶颈的困难任务、以及在大规模上系统性提升提示词质量尤为有价值。

*参考：* Zhou, Y., et al. (2022). "Large Language Models Are Human-Level Prompt Engineers." arXiv:2211.01910. [https://arxiv.org/abs/2211.01910](https://arxiv.org/abs/2211.01910)

### 2.9 代码提示 (Code Prompting)

代码提示（Code prompting）指用于代码相关任务的专门技术。这些技术利用 LLM 理解与生成编程语言的能力，使它们能够编写新代码、解释既有代码、调试问题以及在语言之间翻译。

有效的代码提示通常包含清晰的规格说明、恰当的上下文（库、框架、风格指南），有时还包括相似代码的示例。为了更确定性的输出，temperature 通常设置得更低（0.1-0.3）。

```java
// Implementation of Section 2.9.1: Prompts for writing code
public void pt_code_prompting_writing_code(ChatClient chatClient) {
    String bashScript = chatClient
            .prompt("""
                    Write a code snippet in Bash, which asks for a folder name.
                    Then it takes the contents of the folder and renames all the
                    files inside by prepending the name draft to the file name.
                    """)
            .options(ChatOptions.builder()
                    .temperature(0.1)  // Low temperature for deterministic code
                    .build())
            .call()
            .content();
}

// Implementation of Section 2.9.2: Prompts for explaining code
public void pt_code_prompting_explaining_code(ChatClient chatClient) {
    String code = """
            #!/bin/bash
            echo "Enter the folder name: "
            read folder_name
            if [ ! -d "$folder_name" ]; then
            echo "Folder does not exist."
            exit 1
            fi
            files=( "$folder_name"/* )
            for file in "${files[@]}"; do
            new_file_name="draft_$(basename "$file")"
            mv "$file" "$new_file_name"
            done
            echo "Files renamed successfully."
            """;

    String explanation = chatClient
            .prompt()
            .user(u -> u.text("""
                    Explain to me the below Bash code:
                    ```
                    {code}
                    ```
                    """).param("code", code))
            .call()
            .content();
}

// Implementation of Section 2.9.3: Prompts for translating code
public void pt_code_prompting_translating_code(ChatClient chatClient) {
    String bashCode = """
            #!/bin/bash
            echo "Enter the folder name: "
            read folder_name
            if [ ! -d "$folder_name" ]; then
            echo "Folder does not exist."
            exit 1
            fi
            files=( "$folder_name"/* )
            for file in "${files[@]}"; do
            new_file_name="draft_$(basename "$file")"
            mv "$file" "$new_file_name"
            done
            echo "Files renamed successfully."
            """;

    String pythonCode = chatClient
            .prompt()
            .user(u -> u.text("""
                    Translate the below Bash code to a Python snippet:                        
                    {code}                        
                    """).param("code", bashCode))
            .call()
            .content();
}
```

代码提示对自动化代码文档、原型开发、学习编程概念以及编程语言之间的翻译尤其有价值。它的效果还可以通过结合少样本提示或思维链等技术进一步提升。

*参考：* Chen, M., et al. (2021). "Evaluating Large Language Models Trained on Code." arXiv:2107.03374. [https://arxiv.org/abs/2107.03374](https://arxiv.org/abs/2107.03374)

## 结论 (Conclusion)

Spring AI 为实现所有主流提示工程技术提供了一套优雅的 Java API。把这些技术与 Spring 强大的实体映射和流畅式 API 结合，开发者可以用简洁、易维护的代码构建复杂的 AI 应用。

最有效的方式往往是把多种技术组合起来——例如系统提示词配合少样本示例，或思维链配合角色提示。Spring AI 灵活的 API 让这些组合的实现变得直接。

对生产级应用，请记住：

1. 用不同的参数（temperature、top-k、top-p）测试提示词
2. 关键决策考虑使用自洽性
3. 利用 Spring AI 的实体映射获得类型安全的响应
4. 使用上下文提示提供应用特定的知识

有了这些技术与 Spring AI 强大的抽象，你可以构建健壮的 AI 应用，持续交付一致、高质量的结果。

## 参考资料 (References)

1. Brown, T. B., et al. (2020). "Language Models are Few-Shot Learners." arXiv:2005.14165.
2. Wei, J., et al. (2022). "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models." arXiv:2201.11903.
3. Wang, X., et al. (2022). "Self-Consistency Improves Chain of Thought Reasoning in Language Models." arXiv:2203.11171.
4. Yao, S., et al. (2023). "Tree of Thoughts: Deliberate Problem Solving with Large Language Models." arXiv:2305.10601.
5. Zhou, Y., et al. (2022). "Large Language Models Are Human-Level Prompt Engineers." arXiv:2211.01910.
6. Zheng, Z., et al. (2023). "Take a Step Back: Evoking Reasoning via Abstraction in Large Language Models." arXiv:2310.06117.
7. Liu, P., et al. (2021). "What Makes Good In-Context Examples for GPT-3?" arXiv:2101.06804.
8. Shanahan, M., et al. (2023). "Role-Play with Large Language Models." arXiv:2305.16367.
9. Chen, M., et al. (2021). "Evaluating Large Language Models Trained on Code." arXiv:2107.03374.
10. [Spring AI Documentation](https://docs.spring.io/spring-ai/reference/index.html)
11. [ChatClient API Reference](https://docs.spring.io/spring-ai/reference/api/chatclient.html)
12. [Google's Prompt Engineering Guide](https://www.kaggle.com/whitepaper-prompt-engineering)

## 相关笔记

- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Reference/Models/015 Chat Models]]
- [[Java/Spring AI/Reference/007 Prompts]]
- [[Java/Spring AI/Reference/Structured Output/009 Structured Output]]
- [[Java/Spring AI/Reference/Models/chat/016 Chat Models Comparison]]
