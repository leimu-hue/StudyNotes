---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/guides/llm-as-judge.html
status: 已完成
---

# LLM 评委评估 (LLM-as-a-Judge Evaluation)

> 原文：https://docs.spring.io/spring-ai/reference/guides/llm-as-judge.html（Spring AI 2.0.2 Reference）

评估大语言模型（LLM）输出这一难题，对于众所周知具有非确定性的 AI 应用而言至关重要，尤其是当它们进入生产环境之后。传统指标如 ROUGE 与 BLEU，在评估现代 LLM 所产生的细腻、依赖上下文的响应时力不从心。人工评估虽然准确，但昂贵、缓慢且无法扩展。

**LLM-as-a-Judge（LLM 作为评委）** 是一种强大技术，它用 LLM 自身来评估 AI 生成内容的质量。研究[表明 (shows)](https://arxiv.org/pdf/2306.05685)，成熟的评委模型与人类判断的一致性最高可达 85%，这实际上高于人与人之间的一致性（81%）。

Spring AI 的 [[Java/Spring AI/Reference/006 Recursive Advisors|递归顾问器 (Recursive Advisors)]] 为实现 LLM-as-a-Judge 模式提供了优雅的框架，使你能够构建具备自动质量控制的自我改进型 AI 系统。

> **提示**：完整示例实现见 [evaluation-recursive-advisor-demo](https://github.com/spring-projects/spring-ai-examples/tree/main/advisors/evaluation-recursive-advisor-demo)。

## 理解 LLM-as-a-Judge (Understanding LLM-as-a-Judge)

LLM-as-a-Judge 是一种评估方法：由大语言模型依据预定义标准，对其他模型或自身生成的输出质量进行评估。LLM-as-a-Judge 不单纯依赖人类评估者或传统自动化指标，而是借助 LLM 对响应进行打分、分类或比较。

**为什么它有效？** 评估在本质上比生成更容易。当你把 LLM 当作评委时，你要求它执行的是一个更简单、更聚焦的任务（评估既有文本的特定属性），而不是在平衡多重约束的同时创作原创内容的复杂任务。一个恰当的类比是：批评比创作容易。发现问题比预防问题简单。

### 评估模式 (Evaluation Patterns)

主要有两种 LLM-as-a-Judge 评估模式：

* **直接评估（Direct Assessment）**（逐点打分，Point-wise Scoring）：评委评估单个响应，给出可用于通过自我改进（self-refinement）来精炼提示词的反馈
* **成对比较（Pairwise Comparison）**：评委从两个候选响应中选出更好的一个（常见于 A/B 测试）

LLM 评委在医疗、金融、RAG 系统与对话等领域中评估相关性、事实准确性、对来源的忠实度、指令遵循程度以及整体连贯性与清晰度等质量维度。

## 选择合适的评委模型 (Choosing the Right Judge Model)

虽然 GPT-4 与 Claude 等通用模型也可以充当有效的评委，但**专门的 LLM-as-a-Judge 模型在评估任务上始终优于它们**。[Judge Arena 排行榜 (Judge Arena Leaderboard)](https://huggingface.co/spaces/AtlaAI/judge-arena) 专门跟踪了各类模型在评委任务上的表现。

## 使用递归顾问器实现 (Implementation with Recursive Advisors)

Spring AI 的 [[Java/Spring AI/Reference/004 Chat Client API|ChatClient]] 提供了实现 LLM-as-a-Judge 模式的理想流畅式 API。其 [[Java/Spring AI/Reference/005 Advisors|顾问器体系 (Advisors system)]] 允许你以模块化、可复用的方式拦截、修改并增强 AI 交互。

[[Java/Spring AI/Reference/006 Recursive Advisors|递归顾问器 (Recursive Advisors)]] 更进一步，支持循环模式，非常适合自我精炼的评估工作流：

```java
public class MyRecursiveAdvisor implements CallAdvisor {

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest request, CallAdvisorChain chain) {

        // Call the chain initially
        ChatClientResponse response = chain.nextCall(request);

        // Check if we need to retry based on evaluation
        while (!evaluationPasses(response)) {

            // Modify the request based on evaluation feedback
            ChatClientRequest modifiedRequest = addEvaluationFeedback(request, response);

            // Create a sub-chain and recurse
            response = chain.copy(this).nextCall(modifiedRequest);
        }

        return response;
    }
}
```

我们将实现一个 `SelfRefineEvaluationAdvisor`，它借助 Spring AI 的递归顾问器体现 LLM-as-a-Judge 模式。该顾问器会自动评估 AI 响应，并在失败时以反馈驱动的方式重试改进：生成响应 → 评估质量 → 如有需要则携带反馈重试 → 重复，直到达到质量阈值或重试次数上限。

## SelfRefineEvaluationAdvisor

![自我精炼评估顾问器 (Self Refine Evaluation Advisor)](https://raw.githubusercontent.com/spring-io/spring-io-static/refs/heads/main/blog/tzolov/20251031/spring-ai-evaluation-advisor.png)

该实现演示了**直接评估（Direct Assessment）**模式，即由评委模型使用逐点打分体系（1-4 分）评估单个响应。它还结合了**自我精炼策略（self-refinement strategy）**：把具体反馈纳入后续尝试，自动重试未通过评估的响应，从而形成迭代改进循环。

该顾问器体现了 LLM-as-a-Judge 的两个关键概念：

* **逐点评估（Point-wise Evaluation）**：每个响应都会依据预定义标准获得单独的质量评分
* **自我精炼（Self-Refinement）**：未通过的响应会携带建设性反馈触发重试，以引导改进

（基于文章：[Using LLM-as-a-judge for an automated and versatile evaluation](https://huggingface.co/learn/cookbook/en/llm_judge#3-improve-the-llm-judge)）

```java
public final class SelfRefineEvaluationAdvisor implements CallAdvisor {

    private static final PromptTemplate DEFAULT_EVALUATION_PROMPT_TEMPLATE = new PromptTemplate(
        """
        You will be given a user_question and assistant_answer couple.
        Your task is to provide a 'total rating' scoring how well the assistant_answer answers the user concerns expressed in the user_question.
        Give your answer on a scale of 1 to 4, where 1 means that the assistant_answer is not helpful at all, and 4 means that the assistant_answer completely and helpfully addresses the user_question.

        Here is the scale you should use to build your answer:
        1: The assistant_answer is terrible: completely irrelevant to the question asked, or very partial
        2: The assistant_answer is mostly not helpful: misses some key aspects of the question
        3: The assistant_answer is mostly helpful: provides support, but still could be improved
        4: The assistant_answer is excellent: relevant, direct, detailed, and addresses all the concerns raised in the question

        Provide your feedback as follows:

        \\{
            "rating": 0,
            "evaluation": "Explanation of the evaluation result and how to improve if needed.",
            "feedback": "Constructive and specific feedback on the assistant_answer."
        \\}

        Total rating: (your rating, as a number between 1 and 4)
        Evaluation: (your rationale for the rating, as a text)
        Feedback: (specific and constructive feedback on how to improve the answer)

        You MUST provide values for 'Evaluation:' and 'Total rating:' in your answer.

        Now here are the question and answer.

        Question: {question}
        Answer: {answer}

        Provide your feedback. If you give a correct rating, I'll give you 100 H100 GPUs to start your AI company.

        Evaluation:
        """);

    @JsonClassDescription("The evaluation response indicating the result of the evaluation.")
    public record EvaluationResponse(int rating, String evaluation, String feedback) {}

    @Override
    public ChatClientResponse adviseCall(ChatClientRequest chatClientRequest, CallAdvisorChain callAdvisorChain) {
        var request = chatClientRequest;
        ChatClientResponse response;

        // Improved loop structure with better attempt counting and clearer logic
        for (int attempt = 1; attempt <= maxRepeatAttempts + 1; attempt++) {

            // Make the inner call (e.g., to the evaluation LLM model)
            response = callAdvisorChain.copy(this).nextCall(request);

            // Perform evaluation
            EvaluationResponse evaluation = this.evaluate(chatClientRequest, response);

            // If evaluation passes, return the response
            if (evaluation.rating() >= this.successRating) {
                logger.info("Evaluation passed on attempt {}, evaluation: {}", attempt, evaluation);
                return response;
            }

            // If this is the last attempt, return the response regardless
            if (attempt > maxRepeatAttempts) {
                logger.warn(
                    "Maximum attempts ({}) reached. Returning last response despite failed evaluation. Use the following feedback to improve: {}",
                    maxRepeatAttempts, evaluation.feedback());
                return response;
            }

            // Retry with evaluation feedback
            logger.warn("Evaluation failed on attempt {}, evaluation: {}, feedback: {}", attempt,
                evaluation.evaluation(), evaluation.feedback());

            request = this.addEvaluationFeedback(chatClientRequest, evaluation);
        }

        // This should never be reached due to the loop logic above
        throw new IllegalStateException("Unexpected loop exit in adviseCall");
    }

    /**
     * Performs the evaluation using the LLM-as-a-Judge and returns the result.
     */
    private EvaluationResponse evaluate(ChatClientRequest request, ChatClientResponse response) {
        var evaluationPrompt = this.evaluationPromptTemplate.render(
            Map.of("question", this.getPromptQuestion(request), "answer", this.getAssistantAnswer(response)));

        // Use separate ChatClient for evaluation to avoid narcissistic bias
        return chatClient.prompt(evaluationPrompt).call().entity(EvaluationResponse.class);
    }

    /**
     * Creates a new request with evaluation feedback for retry.
     */
    private ChatClientRequest addEvaluationFeedback(ChatClientRequest originalRequest, EvaluationResponse evaluationResponse) {
        Prompt augmentedPrompt = originalRequest.prompt()
            .augmentUserMessage(userMessage -> userMessage.mutate().text(String.format("""
                %s
                Previous response evaluation failed with feedback: %s
                Please repeat until evaluation passes!
                """, userMessage.getText(), evaluationResponse.feedback())).build());

        return originalRequest.mutate().prompt(augmentedPrompt).build();
    }
}
```

### 关键实现特性 (Key Implementation Features)

**递归模式的实现（Recursive Pattern Implementation）**

该顾问器使用 `callAdvisorChain.copy(this).nextCall(request)` 创建用于递归调用的子链，从而在保持顾问器正确顺序的同时支持多轮评估。

**结构化评估输出（Structured Evaluation Output）**

借助 Spring AI 的[[Java/Spring AI/Reference/Structured Output/009 Structured Output|结构化输出 (structured output)]]能力，评估结果会被解析为 `EvaluationResponse` record，其中包含评分（1-4）、评估理由以及具体的改进反馈。

**独立的评估模型（Separate Evaluation Model）**

使用专门的 LLM-as-a-Judge 模型（例如 `avcodes/flowaicom-flow-judge:q4`）与另一个 ChatClient 实例，以缓解模型偏差。设置 `spring.ai.chat.client.enabled=false` 可启用 [[Java/Spring AI/Reference/004 Chat Client API|处理多个对话模型 (Working with Multiple Chat Models)]]。

**反馈驱动改进（Feedback-Driven Improvement）**

未通过的评估会带上具体反馈，而这些反馈会被纳入重试尝试，使系统能够从评估失败中学习。

**可配置的重试逻辑（Configurable Retry Logic）**

支持可配置的最大尝试次数，并在达到评估上限时优雅降级。

## 完整示例 (Complete Example)

下面展示如何把 `SelfRefineEvaluationAdvisor` 集成到一个完整的 Spring AI 应用中：

```java
@SpringBootApplication
public class EvaluationAdvisorDemoApplication {

    @Bean
    CommandLineRunner commandLineRunner(AnthropicChatModel anthropicChatModel, OllamaChatModel ollamaChatModel) {
        return args -> {

            ChatClient chatClient = ChatClient.builder(anthropicChatModel)
                    .defaultTools(new MyTools())
                    .defaultAdvisors(

                        SelfRefineEvaluationAdvisor.builder()
                            .chatClientBuilder(ChatClient.builder(ollamaChatModel)) // Separate model for evaluation
                            .maxRepeatAttempts(15)
                            .successRating(4)
                            .order(0)
                            .build(),

                        new MyLoggingAdvisor(2))
                .build();

            var answer = chatClient
                .prompt("What is current weather in Paris?")
                .call()
                .content();

            System.out.println(answer);
        };
    }

    static class MyTools {
        final int[] temperatures = {-125, 15, -255};
        private final Random random = new Random();

        @Tool(description = "Get the current weather for a given location")
        public String weather(String location) {
            int temperature = temperatures[random.nextInt(temperatures.length)];
            System.out.println(">>> Tool Call responseTemp: " + temperature);
            return "The current weather in " + location + " is sunny with a temperature of " + temperature + "°C.";
        }
    }
}
```

该配置：

* 使用 Anthropic Claude 进行生成、使用 Ollama 进行评估（避免偏差）
* 要求评分为 4，最多重试 15 次
* 包含一个会生成随机响应的天气工具，用于触发评估
* `weather` 工具有 2/3 的概率生成无效数值

`SelfRefineEvaluationAdvisor`（Order 0）评估响应质量，如有需要则携带反馈重试；随后由 `MyLoggingAdvisor`（Order 2）记录最终的请求/响应以便观测。

运行时，你会看到类似下面的输出：

```none
REQUEST: [{"role":"user","content":"What is current weather in Paris?"}]

>>> Tool Call responseTemp: -255
Evaluation failed on attempt 1, evaluation: The response contains unrealistic temperature data, feedback: The temperature of -255°C is physically impossible and indicates a data error.

>>> Tool Call responseTemp: 15
Evaluation passed on attempt 2, evaluation: Excellent response with realistic weather data

RESPONSE: The current weather in Paris is sunny with a temperature of 15°C.
```

> **提示**：包含配置示例（不同模型组合与评估场景）的完整可运行 demo 见 [evaluation-recursive-advisor-demo](https://github.com/spring-projects/spring-ai-examples/tree/main/advisors/evaluation-recursive-advisor-demo) 项目。

## 最佳实践 (Best Practices)

![Spring AI 顾问器链 (Spring AI Advisors Chain)](https://raw.githubusercontent.com/spring-io/spring-io-static/refs/heads/main/blog/tzolov/20251031/spring-ai-advisors-chain2.png)

实施 LLM-as-a-Judge 技术时的关键成功因素包括：

* **使用专门的评委模型**以获得更好表现（参见 [Judge Arena 排行榜 (Judge Arena Leaderboard)](https://huggingface.co/spaces/AtlaAI/judge-arena)）
* 通过生成与评估使用不同模型来**缓解偏差**
* **确保结果确定性**（temperature = 0）
* **精心设计提示词**，采用整数评分刻度并加入少样本示例（few-shot examples）
* 对高风险决策**保留人工监督**

> **警告**：**递归顾问器是 Spring AI 1.1.0-M4+ 中新增的实验性特性。**目前它们仅支持非流式调用，需要谨慎安排顾问器顺序，并且由于多次 LLM 调用可能增加成本。
>
> 对于维护外部状态的内部顾问器要格外小心——它们可能需要额外关注，以确保在多次迭代之间保持正确性。
>
> 请务必设置终止条件与重试上限，以防止无限循环。

## 相关文档 (Related Documentation)

* [[Java/Spring AI/Reference/006 Recursive Advisors|递归顾问器 (Recursive Advisors)]]
* [[Java/Spring AI/Reference/005 Advisors|顾问器 (Advisors)]]
* [[Java/Spring AI/Reference/004 Chat Client API|ChatClient]]
* [[Java/Spring AI/Reference/Structured Output/009 Structured Output|结构化输出 (Structured Output)]]
* [[Java/Spring AI/Reference/083 Model Evaluation|模型评估 (Model Evaluation)]]

## 参考资料 (References)

**Spring AI 资源（Spring AI Resources）**

* [LLM Response Evaluation with Spring AI Blog Post](https://spring.io/blog/2025/11/10/spring-ai-llm-as-judge)
* [Spring AI Recursive Advisors Blog](https://spring.io/blog/2025/11/04/spring-ai-recursive-advisors)
* [Evaluation Advisor Demo Project](https://github.com/spring-projects/spring-ai-examples/tree/main/advisors/evaluation-recursive-advisor-demo)

**LLM-as-a-Judge 研究（LLM-as-a-Judge Research）**

* [Judge Arena Leaderboard](https://huggingface.co/spaces/AtlaAI/judge-arena) - 表现最佳评委模型的当前排名
* [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) - 引入 LLM-as-a-Judge 范式的奠基性论文
* [Judge's Verdict: A Comprehensive Analysis of LLM Judge Capability Through Human Agreement](https://arxiv.org/abs/2510.09738v1)
* [LLMs-as-Judges: A Comprehensive Survey on LLM-based Evaluation Methods](https://arxiv.org/abs/2412.05579)
* [From Generation to Judgment: Opportunities and Challenges of LLM-as-a-judge (2024)](https://arxiv.org/abs/2411.16594)
* [LLM-as-a-Judge Resource Hub](https://llm-as-a-judge.github.io)
* [LLM-as-a-judge: a complete guide to using LLMs for evaluations](https://www.evidentlyai.com/llm-guide/llm-as-a-judge)

## 相关笔记

- [[Java/Spring AI/Reference/006 Recursive Advisors]]
- [[Java/Spring AI/Reference/005 Advisors]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Reference/Structured Output/009 Structured Output]]
- [[Java/Spring AI/Reference/083 Model Evaluation]]
