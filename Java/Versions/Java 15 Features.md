---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java15
  - Sealed
status: 已完成
---

# Java 15 新增特性

> 摘要：Java 15（2020-09-15）：文本块转正，sealed 类首次预览，records 与 instanceof 模式匹配进入第二轮预览，移除 Nashorn JS 引擎。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. 文本块正式（JEP 378）

```java
String html = """
        <html>
            <body><p>hello</p></body>
        </html>
        """;

// 行尾反斜杠：去掉该换行，把下一行直接拼接上来
String sql = """
        SELECT id, name \
        FROM user
        """;          // "SELECT id, name FROM user\n"

// \s：字面量空格，不会被“行尾空白剥离”规则吃掉，可用来保留行尾空格
String padded = """
        abc\s
        def""";       // "abc \ndef"（保留了 abc 后面的空格）
```

## 2. Sealed 类（预览，JEP 360）

显式限制哪些类/接口可以继承自己，与 `permits`、`non-sealed`、`sealed` 配合，让编译器知道继承体系的全集（配合模式匹配 switch 非常有用）。

> 预览特性：编译与运行需加 `--enable-preview`。

```java
public sealed interface Shape
        permits Circle, Rectangle, Triangle {}

final class Circle implements Shape {
    final double radius;
    Circle(double radius) { this.radius = radius; }
}

final class Rectangle implements Shape {
    final double width, height;
    Rectangle(double width, double height) { this.width = width; this.height = height; }
}

// 不想被约束？用 non-sealed，继承链在此处重新变为开放
non-sealed class Triangle implements Shape {}
```

> 约束：被许可的子类必须与父类同包/同模块，且只能是 `final`、`sealed`、`non-sealed` 三者之一。16 第二轮预览（JEP 397），[17 正式（JEP 409）](<Java 17 Features.md#1-sealed-正式jep-409>)。

## 3. Records（第二轮预览，JEP 384）

14 首次预览（JEP 359），15 继续第二轮预览，[16 正式（JEP 395）](<Java 16 Features.md#1-records-正式jep-395>)。

> 预览特性：编译与运行需加 `--enable-preview`。

```java
record Point(int x, int y) {}

// record 隐式 final，天然适合与 sealed 组成「和类型」
sealed interface Expr permits ConstantExpr, PlusExpr {}

record ConstantExpr(int i) implements Expr {}

record PlusExpr(Expr a, Expr b) implements Expr {}
```

## 4. Pattern Matching for instanceof（第二轮预览，JEP 375）

14 首次预览（JEP 305），15 继续第二轮预览，[16 正式（JEP 394）](<Java 16 Features.md#2-instanceof-模式匹配正式jep-394>)。

> 预览特性：编译与运行需加 `--enable-preview`。

```java
if (obj instanceof String s && s.length() > 3) {
    System.out.println(s);      // 模式变量 s 在 && 右侧与 if 块内都可用
}
```

## 5. 其他

- **隐藏类（Hidden Classes，JEP 371）**：运行时动态生成、不可被常规类加载器发现，供 Lambda/代理等框架使用。
- **EdDSA 签名算法**（JEP 339）：新增 `EdDSA`（Ed25519 / Ed448）签名实现。
- **重新实现遗留 DatagramSocket API**（JEP 373）。
- **禁用并废弃偏向锁**（JEP 374）。
- **ZGC 转为正式特性**（JEP 377）。
- **Shenandoah 转为正式特性**（JEP 379）。
- **移除 Solaris / SPARC 移植**（JEP 381）。
- **Foreign-Memory Access API 第二次孵化**（JEP 383）：接 14 的 JEP 370。
- **移除 Nashorn JS 引擎**（JEP 372）。
- **废弃 RMI Activation**（JEP 385），[17 正式移除（JEP 407）](<Java 17 Features.md#3-移除与清理>)。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（补 Records 第二轮预览 JEP 384 与 instanceof 第二轮预览 JEP 375 两节；补 EdDSA JEP 339、ZGC 转正 JEP 377、Shenandoah 转正 JEP 379 等清单项；明确 RMI Activation 于 15 废弃 JEP 385、17 移除 JEP 407）。
