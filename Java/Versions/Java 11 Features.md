---
created: 2026-09-28
updated: 2026-09-28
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

```java
list.forEach((var item) -> System.out.println(item));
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