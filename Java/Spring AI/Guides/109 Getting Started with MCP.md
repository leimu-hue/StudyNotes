---
created: 2026-10-30
updated: 2026-10-30
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/guides/getting-started-mcp.html
status: 已完成
---

# MCP 入门 (Getting Started with MCP)

> 原文：https://docs.spring.io/spring-ai/reference/guides/getting-started-mcp.html（Spring AI 2.0.2 Reference）

模型上下文协议（Model Context Protocol，MCP）标准化了 AI 应用与外部工具、资源之间的交互方式。

Spring 很早就以重要贡献者的身份加入了 MCP 生态，帮助开发并维护了作为 Java 版 MCP 实现基础的[官方 MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk)。在这一贡献之上，Spring AI 通过 Boot 启动器（Boot Starter）与注解提供了 MCP 支持，让服务端与客户端的构建都变得简单。

## 介绍视频 (Introduction Video)

**[Model Context Protocol（MCP）简介 - YouTube (Introduction to Model Context Protocol (MCP) - YouTube)](https://www.youtube.com/watch?v=FLpS7OfD5-s)**

从这里开始了解模型上下文协议的整体介绍，其中解释了核心概念与架构。

## 完整教程与源码 (Complete Tutorial and Source Code)

**📖 博客教程（Blog Tutorial）：**[Connect Your AI to Everything](https://spring.io/blog/2025/09/16/spring-ai-mcp-intro-blog)

**💻 完整源码（Complete Source Code）：**[MCP Weather 示例仓库 (MCP Weather Example Repository)](https://github.com/tzolov/spring-ai-mcp-blogpost)

该教程涵盖了使用 Spring AI 进行 MCP 开发的基础知识，包括高级特性与部署模式。下面所有代码示例都取自该教程。

## 快速开始 (Quick Start)

最快的上手方式是使用 Spring AI 基于注解的方式。以下示例取自博客教程：

### 简单的 MCP 服务端 (Simple MCP Server)

```java
@Service
public class WeatherService {

    @McpTool(description = "Get current temperature for a location")
    public String getTemperature(
            @McpToolParam(description = "City name", required = true) String city) {
        return String.format("Current temperature in %s: 22°C", city);
    }
}
```

添加依赖并进行配置：

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

```properties
spring.ai.mcp.server.protocol=STREAMABLE
```

### 简单的 MCP 客户端 (Simple MCP Client)

```java
@Bean
public CommandLineRunner demo(ChatClient chatClient, ToolCallbackProvider mcpTools) {
    return args -> {
        String response = chatClient
            .prompt("What's the weather like in Paris?")
            .tools(mcpTools)
            .call()
            .content();
        System.out.println(response);
    };
}
```

添加依赖并进行配置：

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-mcp-client</artifactId>
</dependency>
```

```yaml
spring:
  ai:
    mcp:
      client:
        streamable-http:
          connections:
            weather-server:
              url: http://localhost:8080
```

## 学习资源 (Learning Resources)

### 实现视频 (Implementation Video)

**[Spring AI 模型上下文协议（MCP）集成 - YouTube (Spring AI Model Context Protocol (MCP) Integration - YouTube)](https://www.youtube.com/watch?v=hmEVUtulHTI)**

一段关于 Spring AI 的 MCP 集成的视频讲解，涵盖服务端与客户端两种实现。

## 更多示例仓库 (Additional Examples Repository)

除了教程中的示例，[Spring AI 示例 (Spring AI Examples)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol) 仓库还包含大量 MCP 实现。

### 推荐起点 (Recommended Starting Points)

*基于注解的示例（Annotation-based examples）*

* [完整注解示例 (Complete Annotations Example)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/mcp-annotations/) - 覆盖所有注解特性（客户端与服务端）
* [基于注解的采样 (Sampling with Annotations)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/sampling/annotations/) - 高级双向 AI（客户端与服务端）
* [MCP Weather 教程 (MCP Weather Tutorial)](https://github.com/tzolov/spring-ai-mcp-blogpost) - 完整教程源码（客户端与服务端）

### 按用例划分 (By Use Case)

**天气服务（Weather Services）：**

* [WebFlux 天气服务端 (WebFlux Weather Server)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/weather/starter-webflux-server)
* [OAuth2 安全天气服务端 (OAuth2 Secured Weather Server)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/weather/starter-webmvc-oauth2-server)

**数据集成（Data Integration）：**

* [SQLite AI 聊天机器人 (SQLite AI Chatbot)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/sqlite/chatbot)
* [文件系统访问服务端 (Filesystem Access Server)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/filesystem)

**Web 集成（Web Integration）：**

* [Brave 搜索聊天机器人 (Brave Search Chatbot)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/web-search/brave-chatbot)

**客户端示例（Client Examples）：**

* [基础 MCP 客户端 (Basic MCP Client)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/client-starter/starter-default-client)
* [注解客户端 (Annotations Client)](https://github.com/spring-projects/spring-ai-examples/tree/main/model-context-protocol/mcp-annotations/mcp-annotations-client)

## 社区资源 (Community Resources)

* [Awesome Spring AI](https://github.com/spring-ai-community/awesome-spring-ai) - 社区示例与资源
* [官方 MCP 规范 (Official MCP Specification)](https://modelcontextprotocol.org/)
* [官方 MCP Java SDK (Official MCP Java SDK)](https://github.com/modelcontextprotocol/java-sdk) - 由 Spring 团队开发的 Java SDK
* [MCP Java SDK 文档 (MCP Java SDK Documentation)](https://modelcontextprotocol.io/sdk/java/mcp-overview)

## 参考文档 (Reference Documentation)

* [[Java/Spring AI/Reference/MCP/069 MCP Overview|MCP 概览与架构 (MCP Overview and Architecture)]]
* [[Java/Spring AI/Reference/MCP/076 MCP Annotations|MCP 注解指南 (MCP Annotations Guide)]]
* [[Java/Spring AI/Reference/MCP/071 MCP Server Boot Starters|服务端启动器 (Server Boot Starters)]]
* [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters|客户端启动器 (Client Boot Starters)]]

## 相关笔记

- [[Java/Spring AI/Reference/MCP/069 MCP Overview]]
- [[Java/Spring AI/Reference/MCP/076 MCP Annotations]]
- [[Java/Spring AI/Reference/MCP/070 MCP Client Boot Starters]]
- [[Java/Spring AI/Reference/MCP/071 MCP Server Boot Starters]]
- [[Java/Spring AI/Reference/Tool Calling/065 Tool Calling]]
