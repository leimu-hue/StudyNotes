---
created: 2026-09-28
updated: 2026-10-30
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

> `var` 是「保留类型名」（reserved type name），不是关键字，所以仍然可以写名为 `var` 的变量、方法或包。

## 其他改进

- **基于时间的版本号（JEP 322）**：版本号改为 `$FEATURE.$INTERIM.$UPDATE.$PATCH` 形式（如 `10.0.1`），并固定「每半年一个特性版本」的节奏；LTS 另按 8、11、17、21、25 的次序发布。
  ```bash
  java -version    # 输出形如 10.0.1
  ```
- **应用类数据共享（AppCDS，JEP 310）**：CDS 从只覆盖 JDK 自带类扩展到应用类，把常用类一并归档，缩短启动时间、减少内存占用。
- **G1 的并行 Full GC（JEP 307）**：G1 触发 Full GC 时改为并行执行，最坏情况的停顿时间明显下降。
- **内置根证书（JEP 319）**：JDK 的 `cacerts` 预置一批受信任的 CA 根证书，开箱即可完成 TLS 证书校验，不再需要手工导入。
- **线程本地握手（JEP 312）**：把「让所有线程进入安全点」的全局操作改成可在单个线程上执行的握手，减少全局停顿。
- **GC 接口（JEP 304）**：引入统一的垃圾收集器接口，新的 GC 实现更容易接入 HotSpot，不必改动大量非 GC 代码。
- **实验性基于 Java 的 JIT 编译器（JEP 317）**：Graal 可作为实验性 JIT 使用，用 `-XX:+UnlockExperimentalVMOptions -XX:+UseJVMCICompiler` 启用。
- **移除 javah（JEP 313）**：JNI 头文件改由 `javac -h` 生成。
  ```bash
  javac -h headers src/com/example/Native.java    # 替代已移除的 javah
  ```
- 另有 JEP 296（JDK 各仓库合并为单一仓库）、JEP 314（Unicode 语言标签扩展）、JEP 316（允许把 Java 堆分配到其他内存设备）等工程与平台改动。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（补时间驱动版本号、AppCDS、G1 并行 Full GC、内置根证书等官方特性，并注明 var 是保留类型名）。