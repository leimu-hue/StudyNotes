---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java9
  - 模块系统
status: 已完成
---

# Java 9 新增特性

> 摘要：Java 9（2017-09-21）带来模块系统（Project Jigsaw）、JShell、接口私有方法、集合工厂与 Stream/Optional 增强，HttpClient 在本版进入孵化阶段。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. 模块系统（Project Jigsaw，JEP 261）

把 JDK 拆分为显式声明依赖的模块，解决「classpath 地狱」，实现强封装（默认不反射访问内部 API）。

```java
// 文件：module-info.java（位于模块源码根目录）
module com.app.core {
    exports com.app.core.api;     // 对外暴露的包
    requires java.net.http;        // 依赖的其他模块
    requires transitive java.logging;  // 传递依赖：使用本模块者也可见
    opens com.app.core.model to com.app.serialization;  // 仅允许指定模块反射
}
```

常用命令：

```bash
java --module-path lib -m com.app.main/com.app.main.Main
javac --module-source-path src -d out $(find . -name "*.java")
```

> 说明：`exports` 控制编译期可见性，`opens` 控制运行期反射可见性，`requires transitive` 让依赖传递。

## 2. JShell 交互式命令行（REPL）

JDK 自带的交互式工具，一行行敲代码立即出结果（REPL：Read-Eval-Print Loop，即「读入→求值→输出」循环），适合试 API、验证想法。

```text
$ jshell
jshell> List<String> list = new ArrayList<>();
jshell> list.add("hello")
jshell> list.stream().map(String::toUpperCase).collect(Collectors.toList())
$2 ==> [HELLO]
jshell> /exit
```

## 3. 接口私有方法

把多个默认方法的公共逻辑抽成 `private` 方法，不暴露给实现类。

```java
public interface Logger {
    default void info(String msg)  { log("INFO", msg); }
    default void warn(String msg)  { log("WARN", msg); }

    private void log(String level, String msg) {
        System.out.println("[" + level + "] " + msg);
    }
}
```

## 4. 集合工厂方法

一行创建不可变集合：创建后不可增删，且不允许 null 元素（遇 null 抛 `NullPointerException`）。

```java
List<String> a = List.of("java", "python", "go");   // 不可变，不允许 null（遇 null 抛 NPE）
Set<Integer>  b = Set.of(1, 2, 3);
Map<String, Integer> c = Map.of("a", 1, "b", 2);
Map<String, Integer> d = Map.copyOf(Map.of("a", 1));    // 从已有 Map 拷贝
```

## 5. Stream 新方法

Java 9 补充了 4 个方法，解决两类常见需求：**按条件截断**（数据流到某个点就停）和**安全处理 null**。

| 方法 | 作用 |
| --- | --- |
| `takeWhile(p)` | 从头开始，连续取满足 `p` 的元素；一旦遇到不满足的就**整个停止**（后面再出现满足的也不取） |
| `dropWhile(p)` | 反过来：跳过开头连续满足 `p` 的元素，从第一个不满足的开始**全部保留** |
| `ofNullable(v)` | `v` 是 null 就返回空流，否则返回单元素流——把“可能为 null 的值”安全地接入流式处理 |
| `iterate(seed, hasNext, next)` | 先判断 `hasNext`，满足则保留当前值并用 `next` 算出下一个值；不满足即停（给无限序列“装上刹车”） |

以数据 `[1, 2, 3, 1, 5]` 为例：

```java
List<Integer> nums = Arrays.asList(1, 2, 3, 1, 5);

// 截取开头连续 <3 的元素，碰到 3 就停：结果 [1, 2]
// 注意：后面第 4 个元素 1 虽然也 <3，但流已停止，不会再取
nums.stream().takeWhile(n -> n < 3).collect(Collectors.toList());

// 跳过开头连续 <3 的，从 3 起全部保留：结果 [3, 1, 5]
nums.stream().dropWhile(n -> n < 3).collect(Collectors.toList());

// null 安全：getName() 返回 null 时得到空流，而不是到处判空
Stream<String> nullable = Stream.ofNullable(getName());

// 两参 iterate（Java 8 已有）+ takeWhile：从 1 开始翻倍，只保留 <100 的：1, 2, 4, 8, 16, 32, 64
// （下一个值 128 不满足条件，流在此结束；没有条件的话无限翻倍永远不会停）
Stream<Integer> powers = Stream.iterate(1, n -> n * 2)
        .takeWhile(n -> n < 100);

// 三参 iterate：终止条件交给 iterate 自己：0, 1, 2, 3, 4
Stream<Integer> seeded = Stream.iterate(0, n -> n < 5, n -> n + 1);
```

适用场景：`takeWhile` 适合“按阈值截断”（如读日志读到超出目标日期就停）；`dropWhile` 适合跳过排序后开头的一段无用数据。

## 6. Optional 增强

针对“为空时怎么办”补了三个常用方法：

```java
Optional<String> opt = Optional.of("java");
Optional<String> orElseOpt = Optional.<String>empty().or(() -> Optional.of("fallback"));  // 空则提供另一个 Optional
opt.ifPresentOrElse(v -> System.out.println(v), () -> System.out.println("none"));
List<String> list = opt.stream().collect(Collectors.toList());   // [java]
```

## 7. HttpClient（孵化阶段，JEP 110）

支持 HTTP/2 的客户端。此时它还处于**孵化**阶段（见[术语说明](<README.md#术语说明>)）：API 放在独立的试验模块 `jdk.incubator.http` 中，不保证以后不改，用法如下：

```java
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://example.com"))
        .header("Accept", "application/json")
        .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.statusCode());
```

> 孵化模块默认不参与编译和运行，需显式加 `--add-modules jdk.incubator.http`（编译时还要 `--add-exports jdk.incubator.http/jdk.incubator.http=ALL-UNNAMED`）。

> [Java 11 中该 API 正式进入 `java.net.http` 模块](<Java 11 Features.md#5-httpclient-正式版jep-321>)。

## 8. 其他改进

- **匿名类也支持菱形语法 `<>`**（diamond：尖括号内的类型由编译器推断）：`new ArrayList<>() {}`。
- **try-with-resources 的资源可以是 effectively final 变量**（effectively final：只要中途没被重新赋值，即使没写 `final`），无需在 try 后再声明一遍。
- **ProcessHandle**（JEP 102）：查询与管理子进程。
  ```java
  ProcessHandle.current().pid();
  ProcessHandle.of(pid).ifPresent(h -> h.destroy());
  ```
- **G1 成为默认垃圾收集器**（JEP 248）：启动时不再需要 `-XX:+UseG1GC`，默认即为 G1。
- **紧凑字符串**（Compact Strings，JEP 254）：`String` 内部存储由 `char[]` 改为 `byte[]` + 编码标志，纯拉丁文内容的内存占用减半。
- **多版本 JAR**（Multi-Release JAR，JEP 238）：在 `META-INF/versions/9/` 下放针对不同 JDK 版本的类，一个 JAR 可同时兼容多版本。
- **Flow 响应式流**（JEP 266）：新增 `java.util.concurrent.Flow`（`Publisher` / `Subscriber` / `Processor` / `Subscription`），与 Reactive Streams 规范对齐。
- **增强的 `@Deprecated`**（JEP 277）：注解新增 `since` 与 `forRemoval` 属性，可区分“已过时”与“将要移除”。
- **变量句柄**（Variable Handles，JEP 193）：新增 `java.lang.invoke.VarHandle`，替代 `sun.misc.Unsafe` 做字段的原子/内存序访问。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（修正 Stream.iterate 三参签名描述与示例标注，补 HttpClient 孵化模块用法及 G1 默认、紧凑字符串、多版本 JAR、Flow 等官方特性）。