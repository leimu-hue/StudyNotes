---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - Java15
  - Sealed
status: 已完成
---

# Java 15 新增特性

> 摘要：Java 15（2020-09-15）：文本块转正，sealed 类首次预览，移除 Nashorn JS 引擎。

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

## 3. 其他

- **隐藏类（Hidden Classes，JEP 371）**：运行时动态生成、不可被常规类加载器发现，供 Lambda/代理等框架使用。
- 移除 Nashorn JS 引擎（15）；移除 RMI Activation 系为 17（见 [17 移除与清理](<Java 17 Features.md#3-移除与清理>)）。