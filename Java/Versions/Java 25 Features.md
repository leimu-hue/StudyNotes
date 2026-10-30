---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java25
  - LTS
  - 紧凑源文件
status: 已完成
---

# Java 25 新增特性

> 摘要：Java 25（2025-09-16，LTS）：模块导入声明、紧凑源文件与实例 main 方法、可变构造器、Scoped Values 转正。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


> JDK 25 是继 21 之后的 LTS 版本，多数厂商提供长期支持。

## 1. 模块导入声明（正式，JEP 511）

```java
import module java.base;          // 导入 java.base 导出的所有包
import module java.net.http;

class Demo {
    List<String> list = List.of();          // java.util.List 可直接使用
    HttpClient client = HttpClient.newHttpClient();
}
```

## 2. 紧凑源文件与实例 main 方法（正式，JEP 512）

```java
// Hello.java —— 无 class 声明
import java.util.*;

void main() {
    IO.println("Hello, Java " + Runtime.version().feature());
    IO.println(List.of(1, 2, 3).reversed());
}
```

```bash
java Hello.java        # 本机实测：Hello, Java 25 / [3, 2, 1]
```

要点：

- 入口可为实例方法 `void main()`，也可 `static void main(String[] args)`；
- 控制台 I/O 用 `java.lang.IO`（`IO.println` / `IO.readln`），隐式导入、无需 import；
- 程序长大后平滑改写为普通 `class` 结构。

## 3. 可变构造器（Flexible Constructor Bodies，正式，JEP 513）

预览的「super 之前允许语句」正式落地（示例见 [22 的 super(...) 之前的语句](<Java 22 Features.md#2-super-之前的语句预览jep-447>)）。

## 4. Scoped Values 正式（JEP 506）

不可变的线程内共享值，与虚拟线程配合替代 `ThreadLocal` 的大部分场景：

```java
final static ScopedValue<String> USER = ScopedValue.newInstance();

ScopedValue.where(USER, "alice").run(() -> {
    IO.println(USER.get());        // "alice"，作用域内可见，作用域结束自动消失
});
```

## 5. Stable Values（预览，JEP 502）

线程安全的「只算一次」惰性值，适合缓存常量：

```java
static final Supplier<Config> CONFIG =
        StableValue.supplier(() -> loadConfig());   // 首次 get 才初始化，之后全局共享

// 编译/运行需 --enable-preview
```

## 6. 其他

- **紧凑对象头正式（JEP 519）**：`-XX:+UseCompactObjectHeaders`，降低对象内存开销。
- **分代 Shenandoah 正式（JEP 521）**。
- **KDF API 正式（JEP 510）**：密钥派生函数 API 转正（[24 为预览，JEP 478](<Java 24 Features.md#7-其他>)）。
- **AOT 命令行优化（JEP 514）与 AOT 方法 profiling（性能剖析，JEP 515）**：与 `java -XX:AOTCache` / `-XX:AOTMode` 配套。
- **JFR（Java Flight Recorder，低开销运行时诊断工具）增强**：CPU 时间采样（JEP 509）、协作采样（JEP 518）、方法耗时与追踪（JEP 520）。
- 基本类型模式匹配第三轮预览（JEP 507）；Structured Concurrency 第五轮预览（JEP 505）；PEM 编码（密钥/证书常用的文本文件格式）预览（JEP 470）；移除 32 位 x86 架构支持（JEP 503）；Vector API 第十次孵化（JEP 508）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（补 KDF API 正式 JEP 510）。
