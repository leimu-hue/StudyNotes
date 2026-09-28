---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - 虚拟线程
  - SequencedCollections
status: 已完成
---

# Java 18-21 新增特性

> 摘要：Java 18 ~ 21 的主线是「并发现代化」：虚拟线程从预览到正式（21，LTS），配合 Record Patterns、switch 模式匹配定型，以及序列集合（Sequenced Collections）等库增强。本篇按版本分节，JEP 编号已对照 openjdk.org 核实。
>
> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。

## 一、Java 18（2022-03-22）

### 1. 默认字符集改为 UTF-8（JEP 400）

`file.encoding` 默认值从平台相关（Windows GBK）改为 UTF-8，跨平台行为一致。

```java
// 以前：依赖平台默认编码，中文 Windows 上默认是 GBK
new String(bytes)                    // 现在默认按 UTF-8 解码

// 读写文件时更推荐显式指定编码
Files.readString(path, StandardCharsets.UTF_8);
```

> 影响：读取旧的 GBK 文件需显式 `new String(bytes, charset)` 或 `Files.readString(path, StandardCharsets.GBK)`；`System.out` 输出中文在重定向场景下编码也变为 UTF-8。

### 2. 简易 Web 服务器（JEP 408）

自带 `jwebserver`，静态文件服务一行启动（仅用于开发/测试）。

```bash
jwebserver -p 8000 -d ./public
# 等价于 java -m jdk.httpserver/sun.net.httpserver.simpleserver.Main
```

### 3. Javadoc 代码片段（JEP 413）

`{@snippet}` 标签让文档中的示例代码可维护：

```java
/**
 * 示例：
 * {@snippet :
 * try (var in = new FileInputStream("a.txt")) {
 *     in.readAllBytes();
 * }
 * }
 */
public void demo() {}
```

### 4. 其他

- **用 MethodHandles 重新实现核心反射**（JEP 416）：为强封装内部 API 铺路。
- **终结机制（Finalization）标记为待移除**（JEP 421）。
- switch 模式匹配第二轮预览（JEP 420）；FFM（Foreign Function & Memory，外部函数与内存）API 第二次孵化（JEP 419）；Vector API（向量运算 API）第三次孵化（JEP 417）。

## 二、Java 19（2022-09-20）

### 1. 虚拟线程（预览，JEP 425）

由 JVM 调度、不占用平台线程的轻量级线程，让「每个任务一个线程」的同步阻塞风格回归。

```java
// 创建并启动虚拟线程
Thread vt = Thread.ofVirtual().start(() -> {
    System.out.println("running on " + Thread.currentThread());
});

// 工厂写法
ThreadFactory factory = Thread.ofVirtual().factory();
Thread t = new Thread(factory, task);

// 批量执行
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 10_000).forEach(i -> executor.submit(() -> {
        Thread.sleep(Duration.ofSeconds(1));   // 阻塞不占平台线程
        return i;
    }));
}
// 1 万个任务约 1 秒完成；若用平台线程则受线程数限制
```

> 20 第二轮预览（JEP 436），[21 正式（JEP 444）](#1-虚拟线程正式jep-444)。

### 2. Record Patterns（预览，JEP 405）

在模式中解构 record 的组件：

```java
record Point(int x, int y) {}
record Line(Point start, Point end) {}

static void print(Line line) {
    if (line instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
        System.out.printf("(%d,%d) -> (%d,%d)%n", x1, y1, x2, y2);
    }
}
```

> 20 第二轮预览（JEP 432），[21 正式（JEP 440）](#3-record-patterns-正式jep-440)。

### 3. 其他

- Foreign Function & Memory API 首次预览（JEP 424，[22 正式](<Java 22-25 Features.md#3-foreign-function--memory-api正式jep-454>)）。
- Structured Concurrency（结构化并发：子任务随父任务一起启动、取消、汇总）首次孵化（JEP 428）。
- Pattern Matching for switch 第三轮预览（JEP 427）。
- JDK 移植到 Linux/RISC-V 硬件架构（JEP 422）。

## 三、Java 20（2023-03-21）

本版本主要是既有特性的第二/四轮预览，无新的正式语言特性：

| JEP | 特性 | 状态 |
| --- | --- | --- |
| 436 | 虚拟线程 | 第二轮预览 |
| 432 | Record Patterns | 第二轮预览 |
| 433 | Pattern Matching for switch | 第四轮预览 |
| 434 | Foreign Function & Memory API | 第二轮预览 |
| 437 | Structured Concurrency（结构化并发） | 第二次孵化 |
| 429 | Scoped Values（作用域值） | 首次孵化 |
| 438 | Vector API | 第五次孵化 |

## 四、Java 21（2023-09-19，LTS）

### 1. 虚拟线程正式（JEP 444）

```java
// 方式一：直接创建
Thread.startVirtualThread(() -> handleRequest());

// 方式二：执行器（推荐），每个任务一个虚拟线程
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<String>> results = IntStream.range(0, 100)
            .mapToObj(i -> executor.submit(() -> fetch(i)))
            .toList();
    for (var f : results) System.out.println(f.get());
}
```

使用要点：

- 虚拟线程适合 **I/O 密集** 任务，不适合跑 CPU 密集计算；
- 虚拟线程运行时会借用一个真实的平台线程，被借用的这个叫**载体线程**；虚拟线程阻塞时若死占着载体线程不放，就叫 **pinning（钉住）**，等于白占一个平台线程（详见[术语说明](<README.md#术语说明>)）。`sleep`、I/O 等普通阻塞不会钉住；但**在 `synchronized` 块内阻塞会钉住**，这一点直到 [24 的 JEP 491 才解决](<Java 22-25 Features.md#4-虚拟线程不再被-synchronized-钉住jep-491>)；
- 不要用池化——虚拟线程按需创建，量级可达百万。

### 2. Pattern Matching for switch 正式（JEP 441）

```java
static String objInfo(Object o) {
    return switch (o) {
        case null          -> "null";
        case Integer i     -> "int: " + i;
        case String s when s.length() > 5 -> "长字符串";
        case String s      -> "字符串: " + s;
        case int[] arr     -> "数组: " + Arrays.toString(arr);
        default            -> o.getClass().getSimpleName();
    };
}
```

### 3. Record Patterns 正式（JEP 440）

```java
record Pair<T>(T first, T second) {}

static <T> T firstOf(Pair<T> pair) {
    return switch (pair) {
        case Pair(var f, var s) -> f;   // 解构 + 泛型
    };
}
```

### 4. Sequenced Collections（JEP 431）

统一「有顺序（可按头尾访问）的集合」抽象：

- `SequencedCollection<E>`：新增 `getFirst` / `getLast` / `addFirst` / `addLast` / `removeFirst` / `removeLast` / `reversed`；`List`、`Deque` 直接继承它；
- `SequencedSet<E> extends Set, SequencedCollection`：`LinkedHashSet` 直接实现，`SortedSet`（含 `TreeSet`）继承；
- `SequencedMap<E>`：`SortedMap`（含 `TreeMap`）继承，提供 `getFirstKey` / `getLastKey` / `reversed` 等；
- 注意：`Set` 与 `Map` 接口**本身不继承**序列集合接口——`HashSet` / `HashMap` 没有这些方法。

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
list.getFirst();                 // "a"
list.getLast();                  // "c"
list.addFirst("z");              // 头部插入
list.removeLast();               // 尾部移除
list.reversed();                 // 逆序视图（不再需要 Collections.reverse(list)）

Deque<Integer> deque = new ArrayDeque<>(List.of(1, 2, 3));
deque.getFirst();                // 1
deque.addLast(4);
deque.reversed();

SequencedSet<String> set = new LinkedHashSet<>(List.of("a", "b"));
set.getFirst();                  // "a"（按插入顺序）
set.reversed();                  // 返回 SequencedSet

SortedSet<Integer> sorted = new TreeSet<>(Set.of(3, 1, 2));
sorted.getFirst();               // 1（按排序顺序）

// 反例：HashSet 不是序列集合，以下编译不过
// new HashSet<String>().getFirst();
```

### 5. String Templates（预览，JEP 430）

在字符串中嵌入表达式，让拼接更直观、可读：

```java
String name = "Alice";
int age = 18;
String msg = STR."Hello \{name}, you are \{age} years old.";
```

> 状态说明：21 首轮预览、[22 第二轮预览（JEP 459）](<Java 22-25 Features.md#6-string-templates-第二轮预览jep-459>)后**暂停推进，未进入正式版**；处理 SQL/HTML 等场景前请关注后续动向，生产代码暂勿依赖。

### 6. 其他

- **Unnamed Patterns and Variables（预览，JEP 443，[22 正式](<Java 22-25 Features.md#1-匿名变量与模式unnamed-variables--patterns正式jep-456>)）**：用 `_` 表示不关心的变量。
  ```java
  try { ... } catch (Exception _) { }        // 忽略异常内容
  if (obj instanceof Point(_, int y)) { }    // 只关心 y
  ```
- **Generational ZGC（JEP 439）**：ZGC（一款低延迟垃圾收集器）改为分代设计（[24 起移除非分代模式](<Java 22-25 Features.md#7-其他-1>)）。
- **Scoped Values（预览，JEP 446）**、**Structured Concurrency（预览，JEP 453）**：与虚拟线程配套的并发 API。
- **Unnamed Classes and Instance Main Methods（预览，JEP 445）**：入门级「单文件程序」简化。
- **KEM API（JEP 452）**：抗量子密钥封装。
- **准备限制动态加载 Agent（JEP 451）**：Agent 指运行时挂到 JVM 上的探针类代码（如监控、字节码增强工具）。

## 更新记录

- 2026-09-28：初稿，覆盖 Java 18 ~ 21，JEP 状态已对照 openjdk.org 核实。
