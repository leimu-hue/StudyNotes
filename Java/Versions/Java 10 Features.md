---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - Java10
  - 类型推断
status: 已完成
---

# Java 10 新增特性

> 摘要：Java 10（2018-03-20）的主角是 var——局部变量类型推断，一个小而专的语法糖版本。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## var：局部变量类型推断（JEP 286）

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

