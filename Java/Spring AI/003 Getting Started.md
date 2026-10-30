---
created: 2026-10-28
updated: 2026-10-28
tags:
  - spring-ai
  - java
source: https://docs.spring.io/spring-ai/reference/getting-started.html
status: 已完成
---

# 快速入门 (Getting Started)

> 原文：https://docs.spring.io/spring-ai/reference/getting-started.html（Spring AI 2.0.2 Reference）

本节提供了开始使用 Spring AI 的若干切入点。

请根据你的需求，按照以下各节中的步骤进行操作。

> **注意：** Spring AI 2.0.x 支持 Spring Boot 4.0.x 和 4.1.x。

## Spring Initializr

前往 [start.spring.io](https://start.spring.io/)，选择你想在新应用中使用哪些 AI Models（AI 模型）与 Vector Stores（向量存储）。

## 构件仓库 (Artifact Repositories)

### 正式版 (Releases) - 使用 Maven Central

Spring AI 构件（artifacts）已在 Maven Central 上发布，无需额外配置仓库。只需确保你的构建文件中已启用 Maven Central。

**Maven**

```xml
<!-- Maven Central is included by default in Maven builds.
     You usually don’t need to configure it explicitly,
     but it's shown here for clarity. -->
<repositories>
    <repository>
        <id>central</id>
        <url>https://repo.maven.apache.org/maven2</url>
    </repository>
</repositories>
```

**Gradle**

```groovy
repositories {
    mavenCentral()
}
```

### 快照版 (Snapshots) - 添加快照仓库

要使用最新的开发版本（例如 `2.0.0-SNAPSHOT`），你需要在构建文件中添加以下快照仓库。

在你的 Maven 或 Gradle 构建文件中添加以下仓库定义：

**Maven**

```xml
<repositories>
  <repository>
    <id>spring-snapshots</id>
    <name>Spring Snapshots</name>
    <url>https://repo.spring.io/snapshot</url>
    <releases>
      <enabled>false</enabled>
    </releases>
  </repository>
  <repository>
    <name>Central Portal Snapshots</name>
    <id>central-portal-snapshots</id>
    <url>https://central.sonatype.com/repository/maven-snapshots/</url>
    <releases>
      <enabled>false</enabled>
    </releases>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
  </repository>
</repositories>
```

**Gradle**

```groovy
repositories {
  mavenCentral()
  maven { url 'https://repo.spring.io/milestone' }
  maven { url 'https://repo.spring.io/snapshot' }
  maven {
    name = 'Central Portal Snapshots'
    url = 'https://central.sonatype.com/repository/maven-snapshots/'
  }
}
```

> **注意：** 使用 Maven 配合 Spring AI 快照版时，请注意你的 Maven 镜像配置。如果你在 `settings.xml` 中这样配置了镜像：
>
> ```xml
> <mirror>
>     <id>my-mirror</id>
>     <mirrorOf>*</mirrorOf>
>     <url>https://my-company-repository.com/maven</url>
> </mirror>
> ```
>
> 通配符 `*` 会将所有仓库请求重定向到你的镜像，导致无法访问 Spring 快照仓库。要修复此问题，请修改 `mirrorOf` 配置以排除 Spring 仓库：
>
> ```xml
> <mirror>
>     <id>my-mirror</id>
>     <mirrorOf>*,!spring-snapshots,!central-portal-snapshots</mirrorOf>
>     <url>https://my-company-repository.com/maven</url>
> </mirror>
> ```
>
> 这样配置后，Maven 可以直接访问 Spring 快照仓库，而其他依赖仍使用你的镜像。

## 依赖管理 (Dependency Management)

Spring AI 的物料清单 (Bill of Materials, BOM) 声明了某一版本 Spring AI 所使用的所有依赖的推荐版本。这是一个纯 BOM 版本，只包含依赖管理，没有插件声明，也没有对 Spring 或 Spring Boot 的直接引用。你可以使用 Spring Boot 的 parent POM，或使用 Spring Boot 的 BOM（`spring-boot-dependencies`）来管理 Spring Boot 的版本。

将 BOM 添加到你的项目中：

**Maven**

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>2.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**Gradle**

```groovy
dependencies {
  implementation platform("org.springframework.ai:spring-ai-bom:2.0.0")
  // Replace the following with the specific module dependencies (e.g., spring-ai-openai) or starter modules (e.g., spring-ai-starter-model-openai) that you wish to use
  implementation 'org.springframework.ai:spring-ai-openai'
}
```

Gradle 用户也可以利用 Gradle 的原生支持——使用 Maven BOM 声明依赖约束——来使用 Spring AI BOM。实现方式是在 Gradle 构建脚本的 dependencies 部分添加 `platform` 依赖处理器方法。

## 添加特定组件的依赖

文档中的以下各节展示了你需要在项目构建系统中添加哪些依赖：

- [[Java/Spring AI/Reference/Models/015 Chat Models|聊天模型 (Chat Models)]]
- [[Java/Spring AI/Reference/Models/embeddings/032 Embedding Models|嵌入模型 (Embedding Models)]]
- [[Java/Spring AI/Reference/Models/image/047 Image Models|图像生成模型 (Image Models)]]
- [[Java/Spring AI/Reference/Models/audio/053 Transcription API|转录模型 (Transcription API)]]
- [[Java/Spring AI/Reference/Models/audio/057 Text-to-Speech API|语音合成 (TTS) 模型 (Text-to-Speech API)]]
- [[Java/Spring AI/Reference/Vector Databases/084 Vector Databases|向量数据库 (Vector Databases)]]

## Spring AI 示例 (Spring AI Samples)

有关 Spring AI 的更多资源和示例，请参阅 [此页面](https://github.com/spring-ai-community/awesome-spring-ai)。

## 相关笔记

- [[Java/Spring AI/002 AI Concepts]]
- [[Java/Spring AI/Reference/004 Chat Client API]]
