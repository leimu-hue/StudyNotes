---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - Java9
  - Java10
  - Java11
  - 模块系统
status: 已完成
---

# Java 9-11 新增特性

> 摘要：Java 9（2017-09-21）带来模块系统与 JShell；Java 10（2018-03-20）引入 var 类型推断；Java 11（2018-09-25，LTS）新增 String 便捷方法、HttpClient 正式版与文件读写工具。
>
> 术语约定：标题中的**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。

## 一、Java 9 特性

### 1. 模块系统（Project Jigsaw，JEP 261）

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

### 2. JShell 交互式命令行（REPL）

JDK 自带的交互式工具，一行行敲代码立即出结果（REPL：Read-Eval-Print Loop，即「读入→求值→输出」循环），适合试 API、验证想法。

```text
$ jshell
jshell> List<String> list = new ArrayList<>();
jshell> list.add("hello")
jshell> list.stream().map(String::toUpperCase).collect(Collectors.toList())
$2 ==> [HELLO]
jshell> /exit
```

### 3. 接口私有方法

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

### 4. 集合工厂方法

一行创建不可变集合：创建后不可增删，且不允许 null 元素（遇 null 抛 `NullPointerException`）。

```java
List<String> a = List.of("java", "python", "go");   // 不可变，不允许 null（遇 null 抛 NPE）
Set<Integer>  b = Set.of(1, 2, 3);
Map<String, Integer> c = Map.of("a", 1, "b", 2);
Map<String, Integer> d = Map.copyOf(Map.of("a", 1));    // 从已有 Map 拷贝
```

### 5. Stream 新方法

Java 9 补充了 4 个方法，解决两类常见需求：**按条件截断**（数据流到某个点就停）和**安全处理 null**。

| 方法 | 作用 |
| --- | --- |
| `takeWhile(p)` | 从头开始，连续取满足 `p` 的元素；一旦遇到不满足的就**整个停止**（后面再出现满足的也不取） |
| `dropWhile(p)` | 反过来：跳过开头连续满足 `p` 的元素，从第一个不满足的开始**全部保留** |
| `ofNullable(v)` | `v` 是 null 就返回空流，否则返回单元素流——把“可能为 null 的值”安全地接入流式处理 |
| `iterate(seed, f, p)` | 从 `seed` 出发反复用 `f` 变换出下一个值，但只保留满足 `p` 的，不满足即停（给无限序列“装上刹车”） |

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

// 三参 iterate：从 1 开始翻倍，只保留 <100 的：1, 2, 4, 8, 16, 32, 64
// （下一个值 128 不满足条件，流在此结束；没有条件的话无限翻倍永远不会停）
Stream<Integer> powers = Stream.iterate(1, n -> n * 2)
        .takeWhile(n -> n < 100);

// 四参 iterate：自带终止条件的序列：0, 1, 2, 3, 4
Stream<Integer> seeded = Stream.iterate(0, n -> n < 5, n -> n + 1);
```

适用场景：`takeWhile` 适合“按阈值截断”（如读日志读到超出目标日期就停）；`dropWhile` 适合跳过排序后开头的一段无用数据。

### 6. Optional 增强

针对“为空时怎么办”补了三个常用方法：

```java
Optional<String> opt = Optional.of("java");
Optional<String> orElseOpt = Optional.<String>empty().or(() -> Optional.of("fallback"));  // 空则提供另一个 Optional
opt.ifPresentOrElse(v -> System.out.println(v), () -> System.out.println("none"));
List<String> list = opt.stream().collect(Collectors.toList());   // [java]
```

### 7. HttpClient（孵化阶段，JEP 110）

支持 HTTP/2 的客户端。此时它还处于**孵化**阶段（见[术语说明](<README.md#术语说明>)）：API 放在独立的试验模块 `jdk.incubator.http` 中，用法如下：

```java
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://example.com"))
        .header("Accept", "application/json")
        .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.statusCode());
```

> [Java 11 中该 API 正式进入 `java.net.http` 模块](#5-httpclient-正式版jep-321)。

### 8. 其他改进

- **匿名类也支持菱形语法 `<>`**（diamond：尖括号内的类型由编译器推断）：`new ArrayList<>() {}`。
- **try-with-resources 的资源可以是 effectively final 变量**（effectively final：只要中途没被重新赋值，即使没写 `final`），无需在 try 后再声明一遍。
- **ProcessHandle**：查询与管理子进程。
  ```java
  ProcessHandle.current().pid();
  ProcessHandle.of(pid).ifPresent(h -> h.destroy());
  ```

## 二、Java 10 特性

### var：局部变量类型推断（JEP 286）

编译器根据初始化表达式推断类型，减少冗余。仅用于**带初始化器的局部变量**（含 for / try-with-resources），不能用于字段、方法返回值，也不能用 `var x;` 后赋值。

```java
var list = new ArrayList<String>();          // 推断为 ArrayList<String>
var stream = list.stream();                  // 推断为 Stream<String>

for (var item : list) {                      // for 循环变量
    System.out.println(item);
}

try (var in = Files.newInputStream(path)) {  // try-with-resources
    // ...
}

// 反例（编译报错）：
// private var name = "x";        // 字段不行
// public var getName() { ... }   // 返回类型不行
// var x = null;                  // 无法推断
```

## 三、Java 11 特性（LTS）

### 1. String 新增方法

Java 11 为 `String` 新增 6 个方法：`isBlank`、`strip`、`stripLeading`、`stripTrailing`、`repeat`、`lines`。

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

### 2. var 扩展到 Lambda 参数与部分场景

```java
list.forEach((var item) -> System.out.println(item));
```

### 3. Optional.isEmpty

```java
Optional<String> opt = Optional.ofNullable(name);
if (opt.isEmpty()) {
    // ...
}
```

### 4. Files 便捷读写

```java
Path path = Path.of("config.txt");

String content = Files.readString(path);                 // 整体读为字符串（UTF-8）
List<String> lines = Files.readAllLines(path, StandardCharsets.UTF_8);
Files.writeString(path, "hello\nworld");                 // 整体写入（UTF-8，默认覆盖）
Files.writeString(path, "append", StandardOpenOption.APPEND);

Path.of("a", "b", "c.txt");   // Path.of 替代 Paths.get（同在 11）
```

### 5. HttpClient 正式版（JEP 321）

从 [Java 9 起的孵化阶段](#7-httpclient孵化阶段jep-110)（先放在独立试验模块中试用、接口可能变）**转正**，进入标准库模块 `java.net.http`，并新增异步与 WebSocket 支持。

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

### 6. 单文件源码直接运行

```bash
java HelloWorld.java    # 无需 javac，编译 + 运行一步完成
```

### 7. 运行时与移除项

- **ZGC 实验性引入**：低延迟垃圾收集器（GC，Garbage Collection，自动回收内存）：`java -XX:+UseZGC`。
- **Epsilon：不干活的 GC**（只分配不回收，用于基准测试对比）。
- **移除 Java EE 与 CORBA 模块**（`java.xml.bind` 等，需自行引入依赖；CORBA 是老的分布式对象协议）。
- **JFR（Java Flight Recorder，低开销运行时诊断工具）开源**，可用 `java -XX:StartFlightRecording` 直接录制。

## 更新记录

- 2026-09-28：初稿，覆盖 Java 9 ~ 11。
