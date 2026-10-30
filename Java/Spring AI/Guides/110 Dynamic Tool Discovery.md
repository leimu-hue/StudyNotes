---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/guides/dynamic-tool-search.html
status: 已完成
---

# 动态工具发现 (Dynamic Tool Discovery)

> 原文：https://docs.spring.io/spring-ai/reference/guides/dynamic-tool-search.html（Spring AI 2.0.2 Reference）

随着 AI Agent 接入越来越多的服务——Slack、GitHub、Jira、MCP 服务端——工具库会迅速膨胀。一个典型的多服务端（multi-server）环境很容易拥有 50+ 个工具，在对话尚未开始前就消耗掉大量 token。更糟的是，当模型面对 30+ 个名称相似的工具时，工具选择的准确率会下降。

**工具搜索工具（Tool Search Tool）** 模式由 [Anthropic 首创 (pioneered by Anthropic)](https://www.anthropic.com/engineering/advanced-tool-use)，解决了这一问题：它不再预先加载所有工具定义，而是让模型按需发现工具。模型最初只收到一个搜索工具，在需要某项能力时发起查询，随后相关工具定义会被展开到上下文中。

Spring AI 的实现可在 OpenAI、Anthropic 与 Gemini 模型上实现 **34-64% 的 token 缩减**，同时保持对数百个工具的完整访问能力。

## 简介 (Introduction)

工具搜索工具扩展了 Spring AI 的 [[Java/Spring AI/Reference/006 Recursive Advisors|递归顾问器 (Recursive Advisors)]]，实现了适用于 Spring AI 所支持的**任意 LLM 提供商**的动态工具发现。

**主要收益：**

* **节省 token（Token savings）** —— 只有被发现的工具定义才会发送给 LLM
* **提升准确率（Improved accuracy）** —— 从更小、更相关的工具集合中选择工具，模型表现更可靠
* **可扩展性（Scalability）** —— 可以管理数百个工具而不造成上下文膨胀
* **可移植性（Portability）** —— 可用于 OpenAI、Anthropic、Gemini、Ollama 等

## 博客文章 (Blog Post)

📖 **完整教程（Full Tutorial）：**[Smart Tool Selection: Achieving 34-64% Token Savings with Spring AI's Dynamic Tool Discovery](https://spring.io/blog/2025/12/11/spring-ai-tool-search-tools-tzolov)

该博客文章涵盖了完整的实现细节、性能基准以及高级用例。

## 快速开始 (Quick Start)

### 依赖 (Dependencies)

使用 Spring Boot 启动器是最简单的配置方式（包含 Lucene 与自动配置）：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-tool-search-advisor</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-starter-tool-search-advisor'
}
```

使用该启动器时，只需在 `application.properties` 中启用顾问器——无需任何 Java 配置：

```properties
spring.ai.chat.client.tool-search-advisor.enabled=true
```

完整的配置属性列表与 `ToolIndex` 选择方式，请参阅 [[Java/Spring AI/Reference/Tool Calling/067 Tool Search Tool|工具搜索工具自动配置 (Tool Search Tool auto-configuration)]]。

另一种方式只添加库依赖，自行通过 `@Bean` 进行手动配置：

**Maven**

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-tool-search-advisor</artifactId>
</dependency>
```

**Gradle**

```groovy
dependencies {
    implementation 'org.springframework.ai:spring-ai-tool-search-advisor'
}
```

### 基本用法 (Basic Usage)

```java
@SpringBootApplication
public class Application {

    @Bean
    CommandLineRunner demo(ChatClient.Builder builder, ToolIndex toolIndex) {
        return args -> {
            var advisor = ToolSearchToolCallingAdvisor.builder()
                .toolIndex(toolIndex)
                .build();

            ChatClient chatClient = builder
                .defaultTools(new MyTools())  // 100s of tools registered but NOT sent to LLM initially
                .defaultAdvisors(advisor)     // Activate Tool Search Tool
                .build();

            var answer = chatClient.prompt("""
                Help me plan what to wear today in Amsterdam.
                Please suggest clothing shops that are open right now.
                """).call().content();
            
            System.out.println(answer);
        };
    }

    static class MyTools {
        @Tool(description = "Get the weather for a given location at a given time")
        public String weather(String location, 
            @ToolParam(description = "YYYY-MM-DDTHH:mm") String atTime) {
            // implementation
        }

        @Tool(description = "Get clothing shop names for a given location at a given time")
        public List<String> clothing(String location,
                @ToolParam(description = "YYYY-MM-DDTHH:mm") String openAtTime) {
            // implementation
        }

        @Tool(description = "Current date and time for a given location")
        public String currentTime(String location) {
            // implementation
        }
        
        // ... potentially hundreds more tools
    }
}
```

## 工作原理 (How It Works)

`ToolSearchToolCallingAdvisor` 继承 Spring AI 的 `ToolCallingAdvisor`，以实现动态工具发现：

![工具搜索工具流程 (Tool Search Tool Flow)](https://raw.githubusercontent.com/spring-io/spring-io-static/refs/heads/main/blog/tzolov/20251208/spring-ai-tool-search-tool-calling-flow.png)

1. **建立索引（Indexing）**：对话开始时，所有已注册工具都会在 `ToolIndex` 中建立索引（但**不**发送给 LLM）
2. **初始请求（Initial Request）**：只有**工具搜索工具**的定义会被发送给 LLM
3. **发现调用（Discovery Call）**：当 LLM 需要某项能力时，它会用查询调用搜索工具
4. **搜索与展开（Search & Expand）**：`ToolIndex` 找到匹配的工具，它们的定义会被添加到下一次请求中
5. **工具调用（Tool Invocation）**：此时 LLM 既能看见搜索工具，也能看见已发现的工具定义
6. **工具执行（Tool Execution）**：执行已发现的工具并返回结果
7. **响应（Response）**：LLM 生成最终答案

## 搜索策略 (Search Strategies)

`ToolIndex` 接口支持多种搜索实现：

| 策略 (Strategy) | 实现 (Implementation) | 适用场景 (Best For) |
| --- | --- | --- |
| **语义（Semantic）** | `VectorToolIndex` | 自然语言查询、模糊匹配 |
| **关键词（Keyword）** | `LuceneToolIndex` | 精确词项匹配、已知工具名称 |
| **正则（Regex）** | `RegexToolIndex` | 工具名称模式（如 `get_*_data`） |

所有可用实现与配置选项请参阅 [[Java/Spring AI/Reference/Tool Calling/067 Tool Search Tool|工具搜索工具 (Tool Search Tool)]]。

## 性能 (Performance)

使用 28 个工具的初步基准测试显示出显著的 token 节省：

| 模型 (Model) | 使用工具搜索 (With Tool Search) | 不使用 (Without) | 节省 (Savings) |
| --- | --- | --- | --- |
| Gemini | 2,165 tokens | 5,375 tokens | **60%** |
| OpenAI | 4,706 tokens | 7,175 tokens | **34%** |
| Anthropic | 6,273 tokens | 17,342 tokens | **64%** |

## 何时使用 (When to Use)

| 适合工具搜索工具方式 (Tool Search Tool Approach) | 适合传统方式 (Traditional Approach) |
| --- | --- |
| 系统中拥有 20+ 个工具 | 工具库较小（<20 个工具） |
| 工具定义消耗超过 5K tokens | 所有工具在每次会话中都会被频繁使用 |
| 构建由多个服务端支撑的 MCP 系统 | 工具定义非常紧凑 |
| 遇到工具选择准确率问题 | |

## 相关文档 (Related Documentation)

* [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling|工具调用 (Tool Calling)]]
* [[Java/Spring AI/Reference/006 Recursive Advisors|递归顾问器 (Recursive Advisors)]]
* [[Java/Spring AI/Reference/004 Chat Client API|ChatClient]]

## 参考资料 (References)

* [Anthropic Advanced Tool Use](https://www.anthropic.com/engineering/advanced-tool-use) - 原始模式描述
* [Spring AI Recursive Advisors Blog](https://spring.io/blog/2025/11/04/spring-ai-recursive-advisors) - 工具搜索实现的基础

## 相关笔记

- [[Java/Spring AI/Reference/Tool Calling/067 Tool Search Tool]]
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling]]
- [[Java/Spring AI/Reference/006 Recursive Advisors]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
- [[Java/Spring AI/Guides/109 Getting Started with MCP]]
