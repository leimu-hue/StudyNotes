---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java12
  - Switch表达式
status: 已完成
---

# Java 12 新增特性

> 摘要：Java 12（2019-03-19）：switch 表达式首次预览，另有 teeing 收集器、紧凑数字格式与默认 CDS 归档。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. switch 表达式（预览，JEP 325）

switch 首次从「语句」扩展为「表达式」，用 `->` 替代 `break`，避免忘写 break 导致的贯穿 bug。

```java
// 旧写法
String result;
switch (day) {
    case "MON":
    case "TUE":
        result = "work";
        break;
    default:
        result = "rest";
}

// Java 12 预览（-> 形式，无贯穿）
result = switch (day) {
    case "MON", "TUE", "WED", "THU", "FRI" -> "work";
    case "SAT", "SUN"                       -> "rest";
    default                                 -> "unknown";
};
```

预览特性必须显式开启，编译和运行都要加参数：

```bash
javac --enable-preview --release 12 SwitchDemo.java
java --enable-preview SwitchDemo
```

> 12 的预览版用 `break 值` 从代码块返回值，13 起改为 `yield`（JEP 354 第二轮预览）；[14 正式定型（JEP 361）](<Java 14 Features.md#1-switch-表达式正式jep-361>)。

## 2. Teeing 收集器

把一个流的元素「分流给两个收集器，再合并结果」。

```java
List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5);
var stats = nums.stream().collect(
        Collectors.teeing(
                Collectors.maxBy(Integer::compareTo),
                Collectors.minBy(Integer::compareTo),
                (max, min) -> "max=" + max.orElse(0) + ", min=" + min.orElse(0)));
// "max=5, min=1"
```

## 3. 其他

- `String.indent(n)`、`String.transform(f)`（这两项才是 Java 12 新增，参见 [Java 11 笔记 String 一节的备注](<Java 11 Features.md#1-string-新增方法>)）。
- 紧凑数字格式：`NumberFormat.getCompactNumberInstance(Locale.CHINA, NumberFormat.Style.SHORT)` → `1.2万`。
- **默认 CDS 归档（JEP 341）**：CDS 即 Class Data Sharing（类数据共享），把类的元数据预先打包，让 JVM 启动时不必重新处理；本版在 JDK 构建时就用默认类列表生成好归档，用户不必再手动跑 `java -Xshare:dump` 即可享受启动加速。
- **Shenandoah：低停顿 GC（实验，JEP 189）**：停顿时间与堆大小无关的垃圾收集器，用 `-XX:+UnlockExperimentalVMOptions -XX:+UseShenandoahGC` 启用。
- **G1 可中止的混合收集（JEP 344）**：混合收集若可能超出停顿目标，可中途放弃本次收集、把剩余区域留到下次，避免偶发的超长停顿。
- **G1 及时归还未用内存（JEP 346）**：G1 空闲时把未使用的已提交堆内存还给操作系统，容器环境下更友好。
- **JVM 常量 API（JEP 334）**：新增 `java.lang.invoke.constant` 包（`ClassDesc`、`MethodTypeDesc`、`DynamicConstantDesc` 等），供字节码操纵库以符号化方式描述类文件常量池条目。
- **微基准测试套件（JEP 230）**：JDK 源码树内置一套基于 JMH 的基准测试，便于对比 JDK 自身性能。
- **合并 AArch64 端口（JEP 340）**：移除旧的 `arm64` 端口，只保留 `aarch64` 一套实现，减少维护重复。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（修正动态 CDS 归档 JEP 350 的归属版本，应为 13 而非 12，并补 --enable-preview 说明）。