---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java23
  - Javadoc
status: 已完成
---

# Java 23 新增特性

> 摘要：Java 23（2024-09-17）：Markdown 文档注释转正，基本类型模式、模块导入声明进入预览，ZGC 默认分代。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. Markdown 文档注释（JEP 467，正式）

Javadoc 注释可直接写 Markdown（代码块、列表、表格、链接）。

````java
/**
 * # `UserService`
 *
 * 用户查询服务。
 *
 * - 支持按名称、邮箱查询
 * - 返回值可能为 `null`
 *
 * ```java
 * User u = service.find("alice");
 * ```
 */
public class UserService { }
````

## 2. 基本类型的模式匹配（预览，JEP 455）

`instanceof` 与 `switch` 支持基本类型模式（含拆装箱与守卫）。

```java
Object o = 42;

if (o instanceof int i && i > 0) {           // 基本类型 instanceof
    System.out.println("正整数 " + i);
}

String desc = switch (o) {
    case int i when i % 2 == 0  -> "偶数 " + i;
    case int i                  -> "奇数 " + i;
    case double d when d > 0    -> "正小数";
    case null                   -> "空值";
    default                     -> "其他";
};
```

> 预览特性：编译与运行需加 `--enable-preview`。

## 3. 模块导入声明（预览，JEP 476）

一次性导入模块导出的所有包，书写更简洁（[25 正式](<Java 25 Features.md#1-模块导入声明正式jep-511>)）。

```java
import module java.net.http;    // 导入 java.net.http 模块导出的全部包

class Demo {
    HttpClient client = HttpClient.newHttpClient();   // 无需 import java.net.http
}
```

> 预览特性：编译与运行需加 `--enable-preview`。

## 4. 其他

- **ZGC 默认开启分代模式**（JEP 474；ZGC 是一款低延迟垃圾收集器），[非分代模式 24 移除](<Java 24 Features.md#7-其他>)。
- **弃用 sun.misc.Unsafe 的内存访问方法**（JEP 471），为最终移除铺路。
- Class-File API 第二轮预览（JEP 466）；Stream Gatherers 第二轮预览（JEP 473）；隐式声明类第三轮预览（JEP 477）；可变构造器第二轮预览（JEP 482）；Structured Concurrency / Scoped Values 第三轮预览（JEP 480 / 481）；Vector API 第八次孵化（JEP 469）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（JEP 455 与 JEP 476 两处预览示例补 --enable-preview 提示，其余核对无需改动）。
