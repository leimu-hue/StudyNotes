---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/advisors-recursive.html
status: 已完成
---

# 递归式 Advisors (Recursive Advisors)

> 原文：https://docs.spring.io/spring-ai/reference/api/advisors-recursive.html（Spring AI 2.0.2 Reference）

## 什么是递归 Advisor？

![Advisors Recursive](https://docs.spring.io/spring-ai/reference/_images/advisors-recursive.png)

递归 Advisor (Recursive Advisor) 是一种特殊的 Advisor，可以多次循环遍历下游 Advisor 链。当你需要反复调用 LLM、直到满足某个条件时，这种模式非常有用，例如：

- 循环执行工具调用 (tool call)，直到没有更多需要调用的工具
- 校验结构化输出，如果校验失败则重试
- 实现会修改请求的评估逻辑
- 实现会修改请求的重试逻辑

`CallAdvisorChain.copy(CallAdvisor after)` 方法是实现递归 Advisor 模式的关键工具。它创建一条新的 Advisor 链，其中只包含原链中位于指定 Advisor 之后的那些 Advisor，使递归 Advisor 可以按需调用这个子链。这种方式确保了：

- 递归 Advisor 可以循环遍历链中剩余的 Advisor
- 链中的其他 Advisor 可以观察并拦截每一次迭代
- Advisor 链保持正确的顺序与可观察性
- 递归 Advisor 不会重复执行位于它之前的 Advisor

## 内置递归 Advisors

Spring AI 内置了两个递归 Advisor 来演示这种模式。

### `ToolCallingAdvisor`

`ToolCallingAdvisor` 将工具调用循环实现为 Advisor 链的一部分，而不是依赖各 `ChatModel` 的内部执行。只要存在工具，它就会由 `DefaultChatClient` 自动注册，也是 `ChatClient` 驱动工具增强对话的默认机制。

要点：

- 循环遍历 Advisor 链，直到 `ToolExecutionEligibilityChecker` 报告没有更多工具调用。
- 使用 `callAdvisorChain.copy(this)` 为递归调用创建子链——其他 Advisor 可以观察并拦截每一次迭代。
- 支持 return-direct：当工具结果带有 `returnDirect = true` 时，该 Advisor 会中断循环，并将工具结果直接返回给调用方，而不再发送回 LLM。
- 实现 `ToolAdvisor` 标记接口，`DefaultChatClient` 用它来强制"单一工具 Advisor"的约束——自定义子类会透明地注册为替代品。
- 跨循环的每一次迭代累积 token 用量，因此最终的 `ChatResponse` 报告的是所有模型调用的累积用量，而不只是最后一次（参见 [[Java/Spring AI/Reference/008 Chat Response Metadata|多步骤流程中的累积使用量#_cumulative_usage_across_multi_step_flows]]）。

简短示例：

```java
var toolCallingAdvisor = ToolCallingAdvisor.builder()
    .toolCallingManager(toolCallingManager)
    .advisorOrder(BaseAdvisor.HIGHEST_PRECEDENCE + 300)
    .build();

var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(toolCallingAdvisor)
    .build();
```

完整的 builder API、钩子方法、配置选项、memory-advisor 排序交互、用户控制的执行模式以及自定义子类的扩展模式，参见 [[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor]]。

关于工具循环如何融入更广泛的工具调用架构的概念性概述，参见 [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用：工具调用循环#the-tool-calling-loop]]。

关于使用 `ToolCallingAdvisor` 扩展钩子来实现渐进式工具披露 (progressive tool disclosure) 的具体子类，参见 [[Java/Spring AI/Reference/Tool Calling/067 Tool Search Tool]]。

### `StructuredOutputValidationAdvisor`

`StructuredOutputValidationAdvisor` 根据 JSON Schema 校验结构化的 JSON 输出，校验失败时重试该调用，重试次数可配置。

主要特性：

- 从期望的输出类型派生 JSON Schema，或接受预先提供的 schema 字符串。
- 将 LLM 响应与 schema 进行校验。
- 校验失败时重试调用（默认：最多 3 次尝试）。
- 在重试时把校验错误信息附加到 prompt 中，帮助模型自我修正。
- 使用 `callAdvisorChain.copy(this)` 为递归调用创建子链。
- 跨每一次校验尝试累积 token 用量，因此返回的 `ChatResponse` 报告的是所有重试的累积用量，而不只是最后一次尝试（参见 [[Java/Spring AI/Reference/008 Chat Response Metadata|多步骤流程中的累积使用量#_cumulative_usage_across_multi_step_flows]]）。
- 可选支持自定义的 `JsonMapper`。

该 Advisor 可通过 `outputType`（自动派生 schema）或 `outputJsonSchema`（预先提供的 schema 字符串）进行配置，两个选项互斥。

使用 `outputType` 的示例：

```java
var validationAdvisor = StructuredOutputValidationAdvisor.builder()
    .outputType(MyResponseType.class)
    .maxRepeatAttempts(3)
    .build();

var chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(validationAdvisor)
    .build();
```

使用预先提供的 JSON schema 的示例：

```java
var validationAdvisor = StructuredOutputValidationAdvisor.builder()
    .outputJsonSchema(myConverter.getJsonSchema())
    .build();
```

或者，通过 `EntityParamSpec` 消费者直接在 `entity()` 调用上启用 schema 校验，而无需手动配置该 Advisor：

```java
ActorFilms actorFilms = chatClient.prompt()
    .user("Generate the filmography for a random actor.")
    .call()
    .entity(ActorFilms.class, spec -> spec.validateSchema());
```

高层级的用法参见 [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction]]。

## 在自定义递归 Advisor 中累积 Token 使用量

递归 Advisor 在一次调用中会进行不止一次模型调用，因此它必须累积每一次调用的 token 用量，才能报告正确的累计总量；否则调用方只能看到最后一次调用的用量。Spring AI 提供了 `org.springframework.ai.chat.client.advisor.UsageAccumulator`，让这一点变得简单。每次 `adviseCall` 调用创建一个实例（流式场景下则在 `Flux.defer` 内部为每次流订阅创建一个，使其保持订阅局部性），用 `addRoundResponse(…)` 把每一轮响应折叠进去，最后用 `applyAccumulatedUsage(…)` 将累计总量标记到最终响应上：

```java
UsageAccumulator usage = new UsageAccumulator();
ChatClientResponse response;
do {
    response = callAdvisorChain.copy(this).nextCall(request);
    usage.addRoundResponse(response.chatResponse());
    // ... decide whether to loop again ...
}
while (loopAgain);
return usage.applyAccumulatedUsage(response);
```

底层的 token 计算位于 `org.springframework.ai.support.UsageCalculator`（`accumulateResponseUsage` 和 `withUsage`），`UsageAccumulator` 对其进行了封装。

## 相关笔记

- [[Java/Spring AI/Reference/005 Advisors]]
- [[Java/Spring AI/Reference/Tool Calling/066 ToolCallingAdvisor]]
- [[Java/Spring AI/Reference/Structured Output/010 Schema Validation and Self-Correction]]
- [[Java/Spring AI/Reference/008 Chat Response Metadata]]
