---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java11
  - LTS
  - HttpClient
status: 已完成
---

# Java 11 新增特性

> 摘要：Java 11（2018-09-25，LTS）以补库为主：String 便捷方法、Files 整读整写、HttpClient 正式转正、单文件直接运行，另有 ZGC 实验与历史模块移除。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. String 新增方法

Java 11 为 `String` 新增 6 个方法：`isBlank`、`strip`、`stripLeading`、`stripTrailing`、`repeat`、`lines`（`indent` / `transform` 是 [Java 12 引入](<Java 12 Features.md#3-其他>)，勿记成 11）。

```java
String s = "  Hello, Java 11  ";

s.isBlank();               // false：是否全部由空白字符组成
"   \t\n".isBlank();       // true
s.strip();                 // "Hello, Java 11"：按 Unicode 空白裁剪（trim 只裁 ASCII <= ' '）
s.stripLeading();          // 仅去左侧空白
s.stripTrailing();         // 仅去右侧空白
"ab".repeat(3);            // "ababab"
"a\nb\nc".lines().count();  // 3：按行拆分为 Stream<String>
```

## 2. var 扩展到 Lambda 参数与部分场景

`var` 现在也能用在 Lambda 形参上（JEP 323，正式特性，无需 `--enable-preview`），前提是同一个 Lambda 的形参要么全写 `var`、要么全不写，不能混用。

```java
list.forEach((var item) -> System.out.println(item));

// 好处是可以给形参加注解（注解须为 TYPE_USE 类型注解）
list.forEach((@NonNull var item) -> System.out.println(item));
```

## 3. Optional.isEmpty

```java
Optional<String> opt = Optional.ofNullable(name);
if (opt.isEmpty()) {
    // ...
}
```

## 4. Files 便捷读写

```java
Path path = Path.of("config.txt");

String content = Files.readString(path);                 // 整体读为字符串（UTF-8）
List<String> lines = Files.readAllLines(path, StandardCharsets.UTF_8);
Files.writeString(path, "hello\nworld");                 // 整体写入（UTF-8，默认覆盖）
Files.writeString(path, "append", StandardOpenOption.APPEND);

Path.of("a", "b", "c.txt");   // Path.of 替代 Paths.get（同在 11）
```

## 5. HttpClient 正式版（JEP 321）

从 [Java 9 起的孵化阶段](<Java 9 Features.md#7-httpclient孵化阶段jep-110>)（先放在独立试验模块中试用、接口可能变）**转正**，进入标准库模块 `java.net.http`，并新增异步与 WebSocket 支持。

```java
HttpClient client = HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(10))
        .build();

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://httpbin.org/get"))
        .GET()
        .build();

// 同步
HttpResponse<String> resp = client.send(request, HttpResponse.BodyHandlers.ofString());

// 异步
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
      .thenApply(HttpResponse::body)
      .thenAccept(System.out::println)
      .join();

// WebSocket
client.newWebSocketBuilder().buildAsync(URI.create("wss://echo"), listener);
```

## 6. 单文件源码直接运行

```bash
java HelloWorld.java    # 无需 javac，编译 + 运行一步完成
```

## 7. 运行时与移除项

- **ZGC 实验性引入**：低延迟垃圾收集器（GC，Garbage Collection，自动回收内存）：`java -XX:+UseZGC`。
- **Epsilon：不干活的 GC**（只分配不回收，用于基准测试对比）。
- **移除 Java EE 与 CORBA 模块**（`java.xml.bind` 等，需自行引入依赖；CORBA 是老的分布式对象协议）。
- **JFR（Java Flight Recorder，低开销运行时诊断工具）开源**，可用 `java -XX:StartFlightRecording` 直接录制。

## 8. 其他重要特性

- **TLS 1.3（JEP 332）**：JSSE 支持 TLS 1.3（协议名 `TLSv1.3`，新增 `TLS_AES_128_GCM_SHA256`、`TLS_AES_256_GCM_SHA384` 等密码套件），默认启用向后兼容模式；应用可自行开关 TLS 1.3。
- **嵌套访问控制（JEP 181）**：编译器不再为内部类与外部类之间的私有成员访问生成桥接方法，反射侧新增 `getNestHost()`、`getNestMembers()`、`isNestmateOf()`。
  ```java
  Class<?> host = Outer.Inner.class.getNestHost();               // class Outer
  boolean mate = Outer.class.isNestmateOf(Outer.Inner.class);    // true
  ```
- **Unicode 10（JEP 327）**：`Character`、`String` 等 API 升级到 Unicode 10.0。
- **新增加密算法**：Curve25519 / Curve448 密钥协商（JEP 324）与 ChaCha20-Poly1305 加密算法（JEP 329）。
- **低开销堆分析（JEP 331）**：用 JVMTI 以低开销方式采样堆分配，定位「谁在分配」而不必开完整 profiler。
- **动态类文件常量（JEP 309）**：常量池支持 `CONSTANT_Dynamic`，把常量创建推迟到运行期，主要面向编译器与语言实现者。
- **弃用 Nashorn（JEP 335）与 Pack200（JEP 336）**：Nashorn 引擎和 Pack200 压缩工具/API 标记为弃用（Nashorn 在 Java 15 正式移除）。
- 库内小增强：`Predicate.not(...)`（配合方法引用取反）、`Collection.toArray(IntFunction)`、`Optional.isEmpty()`（见第 3 节）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（补 TLS 1.3、嵌套访问控制、Unicode 10 等官方特性，并补 JEP 323 的 var 形参规则）。