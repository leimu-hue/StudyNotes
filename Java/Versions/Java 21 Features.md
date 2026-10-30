---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java21
  - LTS
  - 虚拟线程
status: 已完成
---

# Java 21 新增特性

> 摘要：Java 21（2023-09-19，LTS）：虚拟线程、switch 模式匹配、Record Patterns 集中转正，新增序列集合，String Templates 首轮预览。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. 虚拟线程正式（JEP 444）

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
- 虚拟线程运行时会借用一个真实的平台线程，被借用的这个叫**载体线程**；虚拟线程阻塞时若死占着载体线程不放，就叫 **pinning（钉住）**，等于白占一个平台线程（详见[术语说明](<README.md#术语说明>)）。`sleep`、I/O 等普通阻塞不会钉住；但**在 `synchronized` 块内阻塞会钉住**，这一点直到 [24 的 JEP 491 才解决](<Java 24 Features.md#4-虚拟线程不再被-synchronized-钉住jep-491>)；
- 不要用池化——虚拟线程按需创建，量级可达百万。

## 2. Pattern Matching for switch 正式（JEP 441）
- 由 `&&` 改为 `when`: 为防止产生歧义，最终子句守卫改为使用 `when` 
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

## 3. Record Patterns 正式（JEP 440）

```java
record Pair<T>(T first, T second) {}

static <T> T firstOf(Pair<T> pair) {
    return switch (pair) {
        case Pair(var f, var s) -> f;   // 解构 + 泛型
    };
}
```

## 4. Sequenced Collections（JEP 431）

统一「有顺序（可按头尾访问）的集合」抽象：

- `SequencedCollection<E>`：新增 `getFirst` / `getLast` / `addFirst` / `addLast` / `removeFirst` / `removeLast` / `reversed`；`List`、`Deque` 直接继承它；
- `SequencedSet<E> extends Set, SequencedCollection`：`LinkedHashSet` 直接实现，`SortedSet`（含 `TreeSet`）继承；
- `SequencedMap<K, V>`：`SortedMap`（含 `TreeMap`）继承，提供 `getFirstKey` / `getLastKey` / `reversed` 等；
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

## 5. String Templates（预览，JEP 430）

在字符串中嵌入表达式，让拼接更直观、可读：

```java
String name = "Alice";
int age = 18;
String msg = STR."Hello \{name}, you are \{age} years old.";
```

> 预览特性：编译与运行需加 `--enable-preview`。

> 状态说明：21 首轮预览、[22 第二轮预览（JEP 459）](<Java 22 Features.md#6-string-templates-第二轮预览jep-459>)后**暂停推进，未进入正式版**；处理 SQL/HTML 等场景前请关注后续动向，生产代码暂勿依赖。

## 6. 其他

- **Unnamed Patterns and Variables（预览，JEP 443，需 `--enable-preview`，[22 正式](<Java 22 Features.md#1-匿名变量与模式unnamed-variables--patterns正式jep-456>)）**：用 `_` 表示不关心的变量。
  ```java
  try { ... } catch (Exception _) { }        // 忽略异常内容
  if (obj instanceof Point(_, int y)) { }    // 只关心 y
  ```
- **Generational ZGC（JEP 439）**：ZGC（一款低延迟垃圾收集器）改为分代设计（[24 起移除非分代模式](<Java 24 Features.md#7-其他>)）。
- **Scoped Values（预览，JEP 446）**、**Structured Concurrency（预览，JEP 453）**：与虚拟线程配套的并发 API。
- **Unnamed Classes and Instance Main Methods（预览，JEP 445）**：入门级「单文件程序」简化。
- **Foreign Function & Memory API（第三轮预览，JEP 442）**：FFM API 的最后一轮预览，[22 正式（JEP 454）](<Java 22 Features.md#3-foreign-function--memory-api正式jep-454>)。
- **Vector API（第六次孵化，JEP 448）**：仍在孵化中的 SIMD（单指令多数据）向量计算 API。
- **弃用 Windows 32 位 x86 移植（JEP 449）**：为移除铺路（[24 已移除](<Java 24 Features.md#7-其他>)）。
- **KEM API（JEP 452）**：抗量子密钥封装。
- **准备限制动态加载 Agent（JEP 451）**：Agent 指运行时挂到 JVM 上的探针类代码（如监控、字节码增强工具）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（SequencedMap 改为双类型参数 K、V；补 JEP 442/448/449 三项缺失特性；预览示例补 --enable-preview 提示）。
