---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/effective-agents.html
status: 已完成
---

# 构建高效 Agent (Building Effective Agents)

> 原文：https://docs.spring.io/spring-ai/reference/api/effective-agents.html（Spring AI 2.0.2 Reference）

在最近一份研究出版物 [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) 中，Anthropic 分享了关于构建高效大语言模型（LLM）Agent 的宝贵洞见。这份研究尤为有趣之处在于，它强调简洁性与可组合性（composability）优先于复杂框架。下面我们来看看这些原则如何使用 [Spring AI](https://docs.spring.io/spring-ai/reference/index.html) 转化为实际实现。

![Agent 系统 (Agent Systems)](https://raw.githubusercontent.com/spring-io/spring-io-static/refs/heads/main/blog/tzolov/spring-ai-agentic-systems.jpg)

虽然模式描述与图示来自 Anthropic 的原始出版物，但我们将聚焦于如何使用 Spring AI 的模型可移植性与结构化输出特性来实现这些模式。建议先阅读原始论文。

spring-ai-examples 仓库中的 [agentic-patterns](https://github.com/spring-projects/spring-ai-examples/tree/main/agentic-patterns) 目录包含了后续所有示例的代码。

## Agent 系统 (Agentic Systems)

该研究出版物对两类 Agent 系统做了重要的架构区分：

1. *工作流（Workflows）*：由预定义代码路径来编排 LLM 与工具的系统（例如规定式的系统）
2. *Agent*：由 LLM 动态主导自身流程与工具使用的系统

关键洞见在于：虽然完全自主的 Agent 看似很吸引人，但对于定义明确的任务，工作流往往能提供更好的可预测性与一致性。这与企业对可靠性和可维护性的要求完全契合。

下面我们来看 Spring AI 如何通过五种基本模式实现这些概念，每种模式服务于特定用例：

### 1. [链式工作流 (Chain Workflow)](https://github.com/spring-projects/spring-ai-examples/tree/main/agentic-patterns/chain-workflow)

链式工作流（Chain Workflow）模式体现了把复杂任务拆解为更简单、更易管理步骤的原则。

![提示词链式工作流 (Prompt Chaining Workflow)](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F7418719e3dab222dccb379b8879e1dc08ad34c78-2401x1000.png&w=3840&q=75)

*何时使用：*

- 具有明确顺序步骤的任务
- 当你希望用延迟换取更高准确率时
- 当每一步都建立在前一步输出之上时

下面是一个来自 Spring AI 实现的实用示例：

```java
public class ChainWorkflow {
    private final ChatClient chatClient;
    private final String[] systemPrompts;

    public String chain(String userInput) {
        String response = userInput;
        for (String prompt : systemPrompts) {
            String input = String.format("{%s}\n {%s}", prompt, response);
            response = chatClient.prompt(input).call().content();
        }
        return response;
    }
}
```

该实现体现了若干关键原则：

- 每一步都有聚焦的职责
- 一步的输出会成为下一步的输入
- 该链条易于扩展与维护

### 2. [并行化工作流 (Parallelization Workflow)](https://github.com/spring-projects/spring-ai-examples/tree/main/agentic-patterns/parallelization-workflow)

LLM 可以同时处理多个任务，并以编程方式聚合它们的输出。

![并行化工作流 (Parallelization Workflow)](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F406bb032ca007fd1624f261af717d70e6ca86286-2401x1000.png&w=3840&q=75)

*何时使用：*

- 处理大量相似但相互独立的项
- 需要多个独立视角的任务
- 处理时间很关键、且任务可并行时

```java
List<String> parallelResponse = new ParallelizationWorkflow(chatClient)
    .parallel(
        "Analyze how market changes will impact this stakeholder group.",
        List.of(
            "Customers: ...",
            "Employees: ...",
            "Investors: ...",
            "Suppliers: ..."
        ),
        4
    );
```

### 3. [路由工作流 (Routing Workflow)](https://github.com/spring-projects/spring-ai-examples/tree/main/agentic-patterns/routing-workflow)

路由（Routing）模式实现了智能的任务分派，支持针对不同类型的输入采用专门处理。

![路由工作流 (Routing Workflow)](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F5c0c0e9fe4def0b584c04d37849941da55e5e71c-2401x1000.png&w=3840&q=75)

*何时使用：*

- 输入类别差异明显的复杂任务
- 不同输入需要专门处理时
- 分类可以准确完成时

```java
@Autowired
private ChatClient chatClient;

RoutingWorkflow workflow = new RoutingWorkflow(chatClient);

Map<String, String> routes = Map.of(
    "billing", "You are a billing specialist. Help resolve billing issues...",
    "technical", "You are a technical support engineer. Help solve technical problems...",
    "general", "You are a customer service representative. Help with general inquiries..."
);

String input = "My account was charged twice last week";
String response = workflow.route(input, routes);
```

### 4. [编排器-工作者 (Orchestrator-Workers)](https://github.com/spring-projects/spring-ai-examples/tree/main/agentic-patterns/orchestrator-workers)

![编排工作流 (Orchestration Workflow)](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F8985fc683fae4780fb34eab1365ab78c7e51bc8e-2401x1000.png&w=3840&q=75)

*何时使用：*

- 子任务无法预先预测的复杂任务
- 需要不同方法或视角的任务
- 需要自适应问题求解的情形

```java
public class OrchestratorWorkersWorkflow {
    public WorkerResponse process(String taskDescription) {
        // 1. Orchestrator analyzes task and determines subtasks
        OrchestratorResponse orchestratorResponse = // ...

        // 2. Workers process subtasks in parallel
        List<String> workerResponses = // ...

        // 3. Results are combined into final response
        return new WorkerResponse(/*...*/);
    }
}
```

使用示例：

```java
ChatClient chatClient = // ... initialize chat client
OrchestratorWorkersWorkflow workflow = new OrchestratorWorkersWorkflow(chatClient);

WorkerResponse response = workflow.process(
    "Generate both technical and user-friendly documentation for a REST API endpoint"
);

System.out.println("Analysis: " + response.analysis());
System.out.println("Worker Outputs: " + response.workerResponses());
```

### 5. [评估器-优化器 (Evaluator-Optimizer)](https://github.com/spring-projects/spring-ai-examples/tree/main/agentic-patterns/evaluator-optimizer)

![评估器-优化器工作流 (Evaluator-Optimizer Workflow)](https://www.anthropic.com/_next/image?url=https%3A%2F%2Fwww-cdn.anthropic.com%2Fimages%2F4zrzovbb%2Fwebsite%2F14f51e6406ccb29e695da48b17017e899a6119c7-2401x1000.png&w=3840&q=75)

*何时使用：*

- 存在清晰的评估标准
- 迭代精炼能带来可衡量的价值
- 任务能从多轮批评中获益

```java
public class EvaluatorOptimizerWorkflow {
    public RefinedResponse loop(String task) {
        Generation generation = generate(task, context);
        EvaluationResponse evaluation = evaluate(generation.response(), task);
        return new RefinedResponse(finalSolution, chainOfThought);
    }
}
```

使用示例：

```java
ChatClient chatClient = // ... initialize chat client
EvaluatorOptimizerWorkflow workflow = new EvaluatorOptimizerWorkflow(chatClient);

RefinedResponse response = workflow.loop(
    "Create a Java class implementing a thread-safe counter"
);

System.out.println("Final Solution: " + response.solution());
System.out.println("Evolution: " + response.chainOfThought());
```

## Spring AI 的实现优势 (Spring AI's Implementation Advantages)

Spring AI 对这些模式的实现带来了若干收益，与 Anthropic 的建议一致：

### [模型可移植性 (Model Portability)](https://docs.spring.io/spring-ai/reference/api/chat/comparison.html)

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

### [结构化输出 (Structured Output)](https://docs.spring.io/spring-ai/reference/api/structured-output.html)

```java
EvaluationResponse response = chatClient.prompt(prompt)
    .call()
    .entity(EvaluationResponse.class);
```

### [一致的 API (Consistent API)](https://docs.spring.io/spring-ai/reference/api/chatclient.html)

- 在不同 LLM 提供商之间保持统一接口
- 内置错误处理与重试
- 灵活的提示词管理

## 最佳实践与建议 (Best Practices and Recommendations)

- **从简单开始（Start Simple）**
  - 在增加复杂度之前先从基础工作流入手
  - 使用能满足需求的最简单模式
  - 仅在确有需要时才增加精巧程度

- **为可靠性而设计（Design for Reliability）**
  - 实现清晰的错误处理
  - 尽可能使用类型安全的响应
  - 在每一步都内置校验

- **考虑权衡（Consider Trade-offs）**
  - 在延迟与准确率之间权衡
  - 评估何时使用并行处理
  - 在固定工作流与动态 Agent 之间做选择

## 未来工作 (Future Work)

这些指南将更新，以探索如何构建更高级的 Agent，把上述基础模式与更复杂的特性结合起来：

*模式组合（Pattern Composition）*
- 组合多种模式以创建更强大的工作流
- 构建融合各模式优势的混合系统
- 创建能够适应需求变化的灵活架构

*高级 Agent 记忆管理（Advanced Agent Memory Management）*
- 在对话之间实现持久化记忆
- 高效管理上下文窗口
- 制定长期知识保留的策略

*工具与模型上下文协议（MCP）集成（Tools and Model-Context Protocol (MCP) Integration）*
- 通过标准化接口利用外部工具
- 实现 MCP 以增强模型交互
- 构建可扩展的 Agent 架构

## 结论 (Conclusion)

Anthropic 的研究洞见与 Spring AI 的实际实现相结合，为构建高效的基于 LLM 的系统提供了强大的框架。

遵循这些模式与原则，开发者可以创建健壮、易维护且有效的 AI 应用，在交付真正价值的同时避免不必要的复杂度。

关键在于记住：有时最简单的方案就是最有效的。从基础模式开始，深入理解你的用例，并且只有在能够明确证明可提升系统性能或能力时才引入复杂度。

## 相关笔记

- [[Java/Spring AI/Guides/112 Prompt Engineering Patterns]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Reference/Structured Output/009 Structured Output]]
- [[Java/Spring AI/Reference/Models/015 Chat Models]]
- [[Java/Spring AI/Guides/111 LLM-as-a-Judge Evaluation]]
