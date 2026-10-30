---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java24
  - StreamGatherers
status: 已完成
---

# Java 24 新增特性

> 摘要：Java 24（2025-03-18）：Stream Gatherers 与 Class-File API 转正，永久禁用 Security Manager，synchronized 不再钉住虚拟线程。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. Stream Gatherers（正式，JEP 485）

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

## 2. Class-File API（正式，JEP 484）

```java
import java.lang.classfile.ClassFile;
import java.lang.classfile.ClassModel;
import java.lang.classfile.ClassTransform;

ClassFile cf = ClassFile.of();
ClassModel model = cf.parse(bytes);                             // 解析已有类文件
byte[] out = cf.transformClass(model,                           // 按需修改后输出
        ClassTransform.transformingMethods((builder, element) -> { /* 改方法体 */ }));
```

## 3. 永久禁用 Security Manager（JEP 486）

```java
System.setSecurityManager(sm);   // 永远抛 UnsupportedOperationException
```

## 4. 虚拟线程不再被 synchronized 钉住（JEP 491）

虚拟线程在 `synchronized` 块内阻塞时不再占用（pin）载体线程，老代码无需改写即可受益。

## 5. 紧凑源文件与实例 main 方法（预览，JEP 495）

初学者程序无需显式写 `class`（21 的 JEP 445 → 24 的 495 → [25 正式](<Java 25 Features.md#2-紧凑源文件与实例-main-方法正式jep-512>)）：

```java
// Hello.java
void main() {
    System.out.println("Hello, Java 24");
}
```

> 预览特性：编译与运行需加 `--enable-preview`。

## 6. AOT 类加载与链接（JEP 483）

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

## 7. 其他

- **移除非分代 ZGC**（JEP 490）：`-XX:+UseZGC` 只有分代模式。
- 分代 Shenandoah（另一款低延迟垃圾收集器，JEP 404 起为实验特性）；紧凑对象头（缩小对象内存头，实验，JEP 450）——两项均在 [25 正式](<Java 25 Features.md#6-其他>)。
- 量子抗性算法 ML-KEM / ML-DSA 正式（JEP 496 / 497）。
- 限制 JNI（JEP 472）、KDF API 预览（JEP 478）、模块导入第二轮预览（JEP 494）、可变构造器第三轮预览（JEP 492）、Structured Concurrency 第四轮预览（JEP 499）、Scoped Values 第四轮预览（JEP 487）、基本类型模式匹配第二轮预览（JEP 488）、Vector API 第九次孵化（JEP 489）。
- 移除 Windows 32 位 x86 移植（JEP 479）、弃用 32 位 x86 移植以便后续移除（JEP 501）；G1 屏障延迟展开（JEP 475）、无需 JMOD 即可链接运行时镜像（JEP 493）、使用 `sun.misc.Unsafe` 内存访问方法时发出警告（JEP 498）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（补 JEP 487/488 两项预览特性与 475/479/493/498/501 五项缺失特性；紧凑源文件示例补 --enable-preview 提示）。
