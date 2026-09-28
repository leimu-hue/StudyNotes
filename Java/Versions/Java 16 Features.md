---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - Java16
  - 模式匹配
status: 已完成
---

# Java 16 新增特性

> 摘要：Java 16（2021-03-16）：records 与 instanceof 模式匹配转正，Stream.toList、jpackage 落地，JDK 内部 API 默认强封装。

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

预览标记移除，正式可用。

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

## 5. 其他

- **强封装 JDK 内部 API**（JEP 396）：默认拒绝反射访问非公开内部 API，`--illegal-access` 参数不再默认开启（17 彻底移除该参数）。
- **基于嵌套的访问控制（Nest-Based Access Control）**：同巢类间私有成员访问不再依赖访问器合成。
