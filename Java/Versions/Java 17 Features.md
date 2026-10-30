---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java17
  - LTS
  - Sealed
status: 已完成
---

# Java 17 新增特性

> 摘要：Java 17（2021-09-14，LTS）：sealed 转正，switch 模式匹配预览，新增增强伪随机数生成器，移除 RMI Activation 等历史包袱。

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

> 注意：上面这段 `switch` 用的是 switch 模式匹配，在 17 里仍属预览特性（JEP 406），编译运行需加 `--enable-preview`；sealed 本身已是正式特性。

## 2. Pattern Matching for switch（预览，JEP 406）

switch 支持对任意类型做模式匹配，含守卫条件

> 预览特性：编译与运行需加 `--enable-preview`。

```java
static String classify(Object obj) {
    return switch (obj) {
        case null                 -> "null";
        case Integer i && (i > 0) -> "正整数 " + i;
        case Integer i            -> "整数 " + i;
        case String s             -> "字符串[" + s + "]";
        case int[] arr            -> "数组，长度 " + arr.length;
        default                   -> "其他";
    };
}
```

> 18 第二轮预览（JEP 420），19 第三轮预览（JEP 427），21 正式（JEP 441）。

## 3. 移除与清理

- **移除 RMI Activation**（JEP 407）。
- **移除实验性 AOT/JIT 编译器**（JEP 410）。AOT = Ahead-Of-Time（提前编译），JIT = Just-In-Time（边运行边编译）；这里指 `jaotc` 工具（JDK 9 引入，JEP 295）和 Graal 这个用 Java 写的实验性 JIT 编译器（JDK 10 引入，JEP 317），二者在 17 被整体移除，但 Java 级编译器接口 JVMCI 保留。
- **`--illegal-access` 选项作废**（JEP 403）：无论写成 `permit`、`warn`、`debug` 还是 `deny` 都不再生效，只会打印一条警告；要放开某个包只能用 `--add-opens`。
- **上下文特定反序列化过滤器**（JEP 415）。
- **废弃 Applet API**（JEP 398）：标记为待移除。
- **废弃 Security Manager**（JEP 411）：标记为待移除。
- **恢复「始终严格」浮点语义**（JEP 306）：浮点运算回到 Java SE 1.2 之前那种始终严格的语义，不再分 strict 与 default 两种模式；`strictfp` 修饰符从此没有实际作用（多余的用法会得到 `javac` 的 lint 警告）。

## 4. 增强伪随机数生成器（JEP 356）

新增 `RandomGenerator` 接口族，`Random`、`SecureRandom`、`SplittableRandom` 都实现它，并可按名字挑选具体算法：

```java
RandomGenerator gen = RandomGenerator.of("L64X128MixRandom");
int n = gen.nextInt(100);

// 也可以从工厂取，指定种子便于复现
RandomGeneratorFactory<RandomGenerator> factory =
        RandomGeneratorFactory.of("Xoshiro256PlusPlus");
RandomGenerator g2 = factory.create(42L);
```

## 5. 孵化器与移植

- **Foreign Function & Memory API 首次孵化**（JEP 412）。
- **Vector API 第二次孵化**（JEP 414）。
- **macOS/AArch64 移植**（JEP 391）。
- **新的 macOS 渲染管线**（JEP 382）。

## 6. LTS 升级提示

17 相比 11 的主要不兼容点：强封装 JDK 内部 API（JEP 403，`--add-opens` 仅临时开）、GC（垃圾收集）默认参数调整、移除实验特性。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（修正 switch 模式匹配守卫语法：17 用 p && e，when 属 19 的写法；补 JEP 356 增强伪随机数生成器；补 --illegal-access 于 17 作废 JEP 403、JEP 306 中 strictfp 失效的说明、JEP 410 版本号更正为 JDK 9 与 JDK 10）。
