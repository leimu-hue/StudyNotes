---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - StreamGatherers
  - 虚拟线程
status: 已完成
---

# Java 22-25 新增特性

> 摘要：Java 22 ~ 25 延续「预览特性逐步转正」的节奏：FFM（外部函数与内存 API）与匿名变量在 22 正式，Stream Gatherers 与 Class-File API 在 24 正式，25（LTS）落地模块导入声明、紧凑源文件与可变构造器。
>
> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。

## 一、Java 22（2024-03-19）

### 1. 匿名变量与模式（Unnamed Variables & Patterns，正式，JEP 456）

用 `_` 声明「我不关心」的变量与模式组件，编译器保证同作用域内 `_` 可重复出现。

```java
try (var _ = openLock()) {          // 不关心返回的资源
    // ...
} catch (IOException _) {           // 不关心异常内容
    // ignore
}

for (var _ : list) {               // 纯遍历，不使用元素
    // ...
}

if (obj instanceof Point(_, int y)) {   // 只关心 y
    System.out.println(y);
}
```

### 2. super(...) 之前的语句（预览，JEP 447）

构造器允许在调用 `super(...)` / `this(...)` 之前执行语句（但不能引用 `this`），便于统一前置校验与计算。

```java
class Parent {
    final int value;
    Parent(int value) { this.value = value; }
}

class Child extends Parent {
    Child(int raw) {
        if (raw < 0) throw new IllegalArgumentException();  // super 之前做校验
        super(compute(raw));        // 以前：super() 必须是第一条语句
    }

    static int compute(int raw) { return raw * 2; }
}
```

> 该特性经 23（JEP 482）、24（JEP 492）两轮预览后，于 [25 正式（JEP 513，更名为 Flexible Constructor Bodies）](#3-可变构造器flexible-constructor-bodies正式jep-513)。

### 3. Foreign Function & Memory API（正式，JEP 454）

JNI（Java Native Interface，Java 调用 C 代码的老接口）的现代替代品：类型安全地操作堆外内存、调用 C 函数库，此前经过四轮孵化/预览。

```java
// 调用 C 库的 strlen
Linker linker = Linker.nativeLinker();
MethodHandle strlen = linker.downcallHandle(
        linker.defaultLookup().find("strlen").orElseThrow(),
        FunctionDescriptor.of(ValueLayout.JAVA_LONG, ValueLayout.ADDRESS));

try (Arena arena = Arena.ofConfined()) {
    MemorySegment str = arena.allocateFrom("hello");   // 分配并写入 C 字符串
    long len = (long) strlen.invoke(str);              // 5
}

// 堆外内存读写
try (Arena arena = Arena.ofConfined()) {
    MemorySegment seg = arena.allocate(4 * ValueLayout.JAVA_INT.byteSize());
    for (int i = 0; i < 4; i++) {
        seg.set(ValueLayout.JAVA_INT, i * 4L, i + 1);
    }
    int first = seg.get(ValueLayout.JAVA_INT, 0);       // 1
}
```

> 在未命名模块中使用原生访问会收到警告，后续 JDK 将默认禁止；正式环境请加 `--enable-native-access=ALL-UNNAMED`（或将代码放入命名模块）。

### 4. Class-File API（预览，JEP 457）

官方字节码读写 API，替代第三方 ASM（广泛使用的字节码操作库）。

```java
ClassFile cf = ClassFile.of();
ClassModel model = cf.parse(classBytes);                        // 解析字节码
byte[] out = cf.transformClass(model, ClassTransform.ACCEPT_ALL); // 变换后重新生成
// 也可用 ClassTransform.dropping / transformingMethods 等按需修改
```

### 5. 多文件源码直接启动（JEP 458）

```bash
java Main.java      # Main.java 引用的其他 .java 源文件会一并编译运行
```

### 6. String Templates 第二轮预览（JEP 459）

```java
String msg = STR."Hello \{name}, age is \{age}";
```

> 状态：[21 首轮（JEP 430）](<Java 18-21 Features.md#5-string-templates预览jep-430>)、22 次轮后**未在 23+ 继续推进**，处于暂停状态，勿在生产中依赖。

### 7. 其他

| JEP | 特性 | 状态 |
| --- | --- | --- |
| 461 | Stream Gatherers | 预览（[24 正式](#1-stream-gatherers正式jep-485)） |
| 462 | Structured Concurrency（结构化并发） | 第二轮预览 |
| 463 | 隐式声明类与实例 main 方法 | 第二轮预览（[25 正式](#2-紧凑源文件与实例-main-方法正式jep-512)） |
| 464 | Scoped Values（作用域值） | 第二轮预览（[25 正式](#4-scoped-values-正式jep-506)） |
| 460 | Vector API（向量运算 API） | 第七次孵化 |
| 423 | G1 垃圾收集器的 Region 固定 | 并发标记期停顿优化 |

## 二、Java 23（2024-09-17）

### 1. Markdown 文档注释（JEP 467，正式）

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

### 2. 基本类型的模式匹配（预览，JEP 455）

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

### 3. 模块导入声明（预览，JEP 476）

一次性导入模块导出的所有包，书写更简洁（[25 正式](#1-模块导入声明正式jep-511)）。

```java
import module java.net.http;    // 导入 java.net.http 模块导出的全部包

class Demo {
    HttpClient client = HttpClient.newHttpClient();   // 无需 import java.net.http
}
```

### 4. 其他

- **ZGC 默认开启分代模式**（JEP 474；ZGC 是一款低延迟垃圾收集器），[非分代模式 24 移除](#7-其他-1)。
- **弃用 sun.misc.Unsafe 的内存访问方法**（JEP 471），为最终移除铺路。
- Class-File API 第二轮预览（JEP 466）；Stream Gatherers 第二轮预览（JEP 473）；隐式声明类第三轮预览（JEP 477）；可变构造器第二轮预览（JEP 482）；Structured Concurrency / Scoped Values 第三轮预览（JEP 480 / 481）；Vector API 第八次孵化（JEP 469）。

## 三、Java 24（2025-03-18）

### 1. Stream Gatherers（正式，JEP 485）

允许为 Stream 编写**自定义中间操作**，补齐 map/flatMap 之外的流式变换（窗口、扫描、并发映射等），内置实现位于 `java.util.stream.Gatherers`。

```java
import java.util.stream.Gatherers;

List<Integer> nums = List.of(1, 2, 3, 4, 5);

// 固定窗口：每 3 个一组
List<List<Integer>> windows = nums.stream()
        .gather(Gatherers.windowFixed(3))
        .toList();
// [[1, 2, 3], [4, 5]]

// 滑动窗口
nums.stream().gather(Gatherers.windowSliding(3)).toList();
// [[1,2,3], [2,3,4], [3,4,5]]

// 前缀和（每一步的中间结果）
List<Integer> prefixSums = List.of(1, 2, 3, 4).stream()
        .gather(Gatherers.scan(() -> 0, Integer::sum))
        .toList();
// [1, 3, 6, 10]

// fold：整流归约为单值（流结束时才输出一个元素）
int total = List.of(1, 2, 3, 4).stream()
        .gather(Gatherers.fold(() -> 0, Integer::sum))
        .findFirst()
        .orElse(0);        // 10

// 限制并发度的异步映射（替代手工维护线程池）
List<String> fetched = ids.stream()
        .gather(Gatherers.mapConcurrent(8, this::fetch))
        .toList();
```

### 2. Class-File API（正式，JEP 484）

```java
import java.lang.classfile.ClassFile;
import java.lang.classfile.ClassModel;
import java.lang.classfile.ClassTransform;

ClassFile cf = ClassFile.of();
ClassModel model = cf.parse(bytes);                             // 解析已有类文件
byte[] out = cf.transformClass(model,                           // 按需修改后输出
        ClassTransform.transformingMethods((builder, element) -> { /* 改方法体 */ }));
```

### 3. 永久禁用 Security Manager（JEP 486）

```java
System.setSecurityManager(sm);   // 永远抛 UnsupportedOperationException
```

### 4. 虚拟线程不再被 synchronized 钉住（JEP 491）

虚拟线程在 `synchronized` 块内阻塞时不再占用（pin）载体线程，老代码无需改写即可受益。

### 5. 紧凑源文件与实例 main 方法（预览，JEP 495）

初学者程序无需显式写 `class`（21 的 JEP 445 → 24 的 495 → [25 正式](#2-紧凑源文件与实例-main-方法正式jep-512)）：

```java
// Hello.java
void main() {
    System.out.println("Hello, Java 24");
}
```

### 6. AOT 类加载与链接（JEP 483）

用 AOT（Ahead-Of-Time，提前编译，见[术语说明](<README.md#术语说明>)）把类加载/链接结果提前生成并缓存，缩短启动时间：

```bash
# 第一步：录制运行数据
java -XX:AOTMode=record -XX:AOTConfiguration=app.conf MyApp
# 第二步：由录制数据生成 AOT 缓存
java -XX:AOTMode=create -XX:AOTCache=app.cache -XX:AOTConfiguration=app.conf MyApp
# 之后：自动使用缓存加速启动
java -XX:AOTMode=auto -XX:AOTCache=app.cache MyApp
# AOTMode 可选值（JDK 25 实测）：off / record / create / auto / on
```

> 25 的 JEP 514 进一步优化了上述命令行用法。

### 7. 其他

- **移除非分代 ZGC**（JEP 490）：`-XX:+UseZGC` 只有分代模式。
- 分代 Shenandoah（另一款低延迟垃圾收集器，JEP 404 起为实验特性）；紧凑对象头（缩小对象内存头，实验，JEP 450）——两项均在 [25 正式](#6-其他)。
- 量子抗性算法 ML-KEM / ML-DSA 正式（JEP 496 / 497）。
- 限制 JNI（JEP 472）、KDF API 预览（JEP 478）、模块导入第二轮预览（JEP 494）、可变构造器第三轮预览（JEP 492）、Structured Concurrency 第四轮预览（JEP 499）、Vector API 第九次孵化（JEP 489）。

## 四、Java 25（2025-09-16，LTS）

> JDK 25 是继 21 之后的 LTS 版本，多数厂商提供长期支持。

### 1. 模块导入声明（正式，JEP 511）

```java
import module java.base;          // 导入 java.base 导出的所有包
import module java.net.http;

class Demo {
    List<String> list = List.of();          // java.util.List 可直接使用
    HttpClient client = HttpClient.newHttpClient();
}
```

### 2. 紧凑源文件与实例 main 方法（正式，JEP 512）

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

### 3. 可变构造器（Flexible Constructor Bodies，正式，JEP 513）

预览的「super 之前允许语句」正式落地（示例见 [22 的 super(...) 之前的语句](#2-super-之前的语句预览jep-447)）。

### 4. Scoped Values 正式（JEP 506）

不可变的线程内共享值，与虚拟线程配合替代 `ThreadLocal` 的大部分场景：

```java
final static ScopedValue<String> USER = ScopedValue.newInstance();

ScopedValue.where(USER, "alice").run(() -> {
    IO.println(USER.get());        // "alice"，作用域内可见，作用域结束自动消失
});
```

### 5. Stable Values（预览，JEP 502）

线程安全的「只算一次」惰性值，适合缓存常量：

```java
static final Supplier<Config> CONFIG =
        StableValue.supplier(() -> loadConfig());   // 首次 get 才初始化，之后全局共享

// 编译/运行需 --enable-preview
```

### 6. 其他

- **紧凑对象头正式（JEP 519）**：`-XX:+UseCompactObjectHeaders`，降低对象内存开销。
- **分代 Shenandoah 正式（JEP 521）**。
- **AOT 命令行优化（JEP 514）与 AOT 方法 profiling（性能剖析，JEP 515）**：与 `java -XX:AOTCache` / `-XX:AOTMode` 配套。
- **JFR（Java Flight Recorder，低开销运行时诊断工具）增强**：CPU 时间采样（JEP 509）、协作采样（JEP 518）、方法耗时与追踪（JEP 520）。
- 基本类型模式匹配第三轮预览（JEP 507）；Structured Concurrency 第五轮预览（JEP 505）；PEM 编码（密钥/证书常用的文本文件格式）预览（JEP 470）；移除 32 位 x86 架构支持（JEP 503）；Vector API 第十次孵化（JEP 508）。

## 更新记录

- 2026-09-28：初稿，覆盖 Java 22 ~ 25；JEP 清单来自 openjdk.org.
