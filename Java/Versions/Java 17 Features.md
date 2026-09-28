---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - Java17
  - LTS
  - Sealed
status: 已完成
---

# Java 17 新增特性

> 摘要：Java 17（2021-09-14，LTS）：sealed 转正，switch 模式匹配预览，移除 RMI Activation 等历史包袱。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. Sealed 正式（JEP 409）

```java
public sealed interface Shape
        permits Circle, Rectangle, Triangle {}

record Circle(double r) implements Shape {}
record Rectangle(double w, double h) implements Shape {}
record Triangle(double base, double height) implements Shape {}

static double area(Shape s) {
    return switch (s) {               // 编译器知道 Shape 只有三种，default 可省略
        case Circle c      -> Math.PI * c.r() * c.r();
        case Rectangle r   -> r.w() * r.h();
        case Triangle t    -> 0.5 * t.base() * t.height();
    };
}
```

## 2. Pattern Matching for switch（预览，JEP 406）

switch 支持对任意类型做模式匹配，含守卫条件（`when`）：

```java
static String classify(Object obj) {
    return switch (obj) {
        case null                 -> "null";
        case Integer i when i > 0 -> "正整数 " + i;
        case Integer i            -> "整数 " + i;
        case String s             -> "字符串[" + s + "]";
        case int[] arr            -> "数组，长度 " + arr.length;
        default                   -> "其他";
    };
}
```

> 18 第二轮预览（JEP 420），21 正式（JEP 441）。

## 3. 移除与清理

- **移除 RMI Activation**（JEP 407）。
- **移除实验性 AOT/JIT 编译器**（JEP 410）。AOT = Ahead-Of-Time（提前编译），JIT = Just-In-Time（边运行边编译）；此处指 JDK 11 引入的实验性 Graal 编译器，17 起彻底移除。
- **上下文反序列化过滤器**（JEP 415）。
- **恢复「始终严格」浮点语义**（默认浮点计算不再受 `strictfp` 控制、始终严格）。

## 4. LTS 升级提示

17 相比 11 的主要不兼容点：强封装 JDK 内部 API（`--add-opens` 仅临时开）、GC（垃圾收集）默认参数调整、移除实验特性。
