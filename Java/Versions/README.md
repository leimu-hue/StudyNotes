---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - 版本特性
status: 已完成
---

# Java 版本特性总览

此目录按 JDK 版本逐一整理每个版本新增的语言与平台特性，**一个版本一个文件**，每篇笔记均配有可运行的代码示例。JDK 自 9 起采用「每半年一个版本」的发布节奏，LTS（长期支持）版本为 8、11、17、21、25。

当前覆盖 **JDK 8 ~ JDK 28**。其中 8~27 为已发布版本；28 尚未 GA（计划 2027-03-09），其笔记随官方 JEP 清单滚动更新，标注为「进行中」。

## 笔记目录

| 版本 | 发布时间 | LTS | 核心主题 | 笔记 |
| --- | --- | --- | --- | --- |
| 8 | 2014-03-18 | 是 | Lambda、Stream、Optional、java.time | [Java 8 Features](<Java 8 Features.md>) |
| 9 | 2017-09-21 | 否 | 模块系统、JShell、集合工厂 | [Java 9 Features](<Java 9 Features.md>) |
| 10 | 2018-03-20 | 否 | var 类型推断 | [Java 10 Features](<Java 10 Features.md>) |
| 11 | 2018-09-25 | 是 | String 增强、HttpClient 正式、Files 读写 | [Java 11 Features](<Java 11 Features.md>) |
| 12 | 2019-03-19 | 否 | switch 表达式（预览） | [Java 12 Features](<Java 12 Features.md>) |
| 13 | 2019-09-17 | 否 | 文本块（预览） | [Java 13 Features](<Java 13 Features.md>) |
| 14 | 2020-03-17 | 否 | switch 正式、records、友好 NPE | [Java 14 Features](<Java 14 Features.md>) |
| 15 | 2020-09-15 | 否 | 文本块正式、sealed（预览） | [Java 15 Features](<Java 15 Features.md>) |
| 16 | 2021-03-16 | 否 | records 正式、instanceof 模式匹配正式 | [Java 16 Features](<Java 16 Features.md>) |
| 17 | 2021-09-14 | 是 | sealed 正式、switch 模式匹配（预览） | [Java 17 Features](<Java 17 Features.md>) |
| 18 | 2022-03-22 | 否 | UTF-8 默认、简易 Web 服务器 | [Java 18 Features](<Java 18 Features.md>) |
| 19 | 2022-09-20 | 否 | 虚拟线程（预览）、Record Patterns（预览） | [Java 19 Features](<Java 19 Features.md>) |
| 20 | 2023-03-21 | 否 | 多项特性第二轮预览 | [Java 20 Features](<Java 20 Features.md>) |
| 21 | 2023-09-19 | 是 | 虚拟线程正式、switch 模式匹配正式、序列集合 | [Java 21 Features](<Java 21 Features.md>) |
| 22 | 2024-03-19 | 否 | 匿名变量与模式正式、FFM 正式 | [Java 22 Features](<Java 22 Features.md>) |
| 23 | 2024-09-17 | 否 | Markdown 文档注释 | [Java 23 Features](<Java 23 Features.md>) |
| 24 | 2025-03-18 | 否 | Stream Gatherers 正式、Class-File API 正式 | [Java 24 Features](<Java 24 Features.md>) |
| 25 | 2025-09-16 | 是 | 模块导入声明、紧凑源文件与实例 main 方法 | [Java 25 Features](<Java 25 Features.md>) |
| 26 | 2026-03-17 | 否 | HTTP/3、AOT 对象缓存支持任意 GC、final 字段收紧 | [Java 26 Features](<Java 26 Features.md>) |
| 27 | 2026-09-15 | 否 | G1 全环境默认、紧凑对象头默认、TLS 1.3 后量子混合密钥交换 | [Java 27 Features](<Java 27 Features.md>) |
| 28 | 2027-03-09（计划） | 否 | Value Objects（预览）、结构化并发正式、内置 Simple JSON API（孵化）、AOT 代码编译 | [Java 28 Features](<Java 28 Features.md>) |

## 术语说明

后文会反复出现以下术语，先集中解释：

| 术语 | 含义 |
| --- | --- |
| **JEP**（JDK Enhancement Proposal） | JDK 增强提案。每个进入 JDK 的特性都有唯一编号（如 JEP 444），文中用它标注特性出处 |
| **预览**（preview） | 特性已实现但未定稿：编译和运行需加 `--enable-preview`，后续版本可能改语法甚至取消，不能用于生产 |
| **孵化**（incubator） | 针对库 API 的“预览”：先放进带 `incubator` 字样的独立试验模块（如 `jdk.incubator.http`），不承诺接口兼容，成熟后才并入标准库 |
| **正式 / 转正** | 特性去掉了预览/孵化标记，进入标准语言或标准库，无需任何编译参数即可使用 |
| **LTS**（Long-Term Support） | 长期支持版本，多数厂商会提供多年维护（8、11、17、21、25） |
| **AOT**（Ahead-Of-Time） | 提前编译：把原本运行时才做的工作提前完成并缓存，以加快启动速度 |
| **GC**（Garbage Collection） | 垃圾收集：JVM 自动回收不再使用的内存，文中 ZGC、Shenandoah 都是具体的 GC 实现 |
| **pinning（钉住）** | 虚拟线程阻塞时一直占用它借用的真实平台线程（载体线程），导致该线程无法去服务其他虚拟线程 |

> 关于「预览」的一个常见误解：同一特性往往连续多轮预览（如结构化并发从 19 到 27 共七轮）。**轮次会变，API 也会随轮次改动**，所以看代码示例时必须先确认它属于哪一轮——本目录各篇笔记都在特性标题里标明了轮次。

## 更新记录

- 2026-09-28：建立目录，覆盖 JDK 8~25。
- 2026-10-30：补齐 JDK 26、27、28 三篇（28 尚未 GA，标注「进行中」）；按 openjdk.org 官方 Features 清单对 8~25 全部笔记逐条勘误；统一全部笔记的「更新记录」为按日期升序的列表格式。
