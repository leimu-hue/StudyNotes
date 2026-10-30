---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java16
  - 模式匹配
status: 已完成
---

# Java 16 新增特性

> 摘要：Java 16（2021-03-16）：records 与 instanceof 模式匹配转正，sealed 类第二次预览，Stream.toList、jpackage 落地，JDK 内部 API 默认强封装。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. Records 正式（JEP 395）

```java
record User(String name, int age) {}

// record 可以实现接口、但不能继承其他类（隐式 extends java.lang.Record）
record Student(String name, int age) implements Person {
    // 可以定义额外方法与静态字段
    String greeting() { return "hi, " + name; }
}
```

## 2. instanceof 模式匹配正式（JEP 394）

预览标记移除，正式可用；14 首次预览（JEP 305）、15 第二轮预览（JEP 375）。

## 3. Stream.toList()

`Stream.toList()` 成为 `collect(Collectors.toList())` 的便捷替代，返回不可修改的列表：

```java
List<String> list = names.stream()
        .filter(n -> n.length() > 3)
        .toList();      // 不可变（与 Collectors.toList() 的可变结果不同）
```

## 4. jpackage 正式（JEP 392）

```bash
jpackage --name myapp --input lib --main-jar app.jar --type app-image
```

## 5. Sealed 类第二次预览（JEP 397）

15 首次预览（JEP 360），16 继续第二轮预览，[17 正式（JEP 409）](<Java 17 Features.md#1-sealed-正式jep-409>)。

> 预览特性：编译与运行需加 `--enable-preview`。

```java
public sealed interface Shape permits Circle, Square {}

record Circle(double r) implements Shape {}      // record 隐式 final

non-sealed class Square implements Shape {       // 此处放开继承
    double side;
}
```

## 6. 其他

- **强封装 JDK 内部 API**（JEP 396）：`--illegal-access` 的默认值由 `permit` 改为 `deny`，用反射访问 JDK 内部元素默认会失败，但关键内部 API（如 `sun.misc.Unsafe`）仍保持可用；需要旧行为时还能显式加 `--illegal-access=permit` 临时放开。该选项自 [17 起作废](<Java 17 Features.md#3-移除与清理>)，之后只能靠 `--add-opens` 逐个开包。
- **Unix-Domain Socket 通道**（JEP 380）：`SocketChannel` / `ServerSocketChannel` 支持 `UnixDomainSocketAddress`。
- **对基于值的类发出警告**（JEP 390）：对 `Integer` 这类基于值的实例做 `synchronized` 同步会收到 `javac` 警告，运行期也可用 `-XX:DiagnoseSyncOnValueBasedClasses` 打开同类警告；包装类构造器则被标记为待移除。
- **Vector API 首次孵化**（JEP 338）：试验模块 `jdk.incubator.vector`。
- **Foreign Linker API 孵化**（JEP 389）、**Foreign-Memory Access API 第三次孵化**（JEP 393）：17 起两者统一为 FFM API（JEP 412）。
- **Elastic Metaspace**（JEP 387）：元空间占用的内存可归还给操作系统。
- **ZGC 并发处理线程栈**（JEP 376）。
- **移植：Alpine Linux**（JEP 386）、**Windows/AArch64**（JEP 388）。
- 构建与仓库迁移：启用 C++14（JEP 347）、从 Mercurial 迁到 Git（JEP 357）、迁到 GitHub（JEP 369）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（移除串版本的「基于嵌套的访问控制」= Java 11 JEP 181；补 sealed 第二轮预览 JEP 397；修正 --illegal-access 默认值改为 deny 但仍可用 permit 放开的表述；收紧 JEP 390 警告措辞并补 -XX:DiagnoseSyncOnValueBasedClasses）。
