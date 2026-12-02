---
created: 2026-10-30
updated: 2026-12-02
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/api/chat/azure-openai-chat.html
status: 已完成
---

# Azure OpenAI 对话模型 (Azure OpenAI Chat)

> 原文：https://docs.spring.io/spring-ai/reference/api/chat/azure-openai-chat.html（Spring AI 2.1.0 Reference）

## Azure OpenAI 对话模型 (Azure OpenAI Chat)

自 Spring AI `2.0.0-M5` 起，应使用 [[030 OpenAI|OpenAI Chat]] 来访问部署在 Azure / Microsoft Foundry 上的 OpenAI 模型。

## 自定义 Microsoft Entra 凭据 (Custom Microsoft Entra credentials) — 2.1 新增

用 `AzureOpenAiCredentials` 通过自定义 Azure `TokenCredential`（例如用户分配的托管身份）认证：

```java
TokenCredential tokenCredential = new DefaultAzureCredentialBuilder()
    .managedIdentityClientId(clientId)
    .build();

OpenAiChatOptions options = OpenAiChatOptions.builder()
    .credential(AzureOpenAiCredentials.from(tokenCredential))
    .build();
```

使用 Microsoft Entra 认证时，请把 `com.azure:azure-identity` 加入应用依赖。

## 相关笔记

- [[030 OpenAI|OpenAI 对话模型]]
- [[014 Models|模型总览]]
- [[004 Chat Client API|聊天客户端 API]]
