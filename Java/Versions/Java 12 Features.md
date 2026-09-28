---
created: 2026-09-28
updated: 2026-09-28
tags:
  - Java
  - Java12
  - Switch表达式
status: 已完成
---

# Java 12 新增特性

> 摘要：Java 12（2019-03-19）：switch 表达式首次预览，另有 teeing 收集器、紧凑数字格式与动态 CDS 归档。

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

> 13 起可用 `yield` 从代码块返回值（JEP 354 第二轮预览）；[14 正式定型（JEP 361）](<Java 14 Features.md#1-switch-表达式正式jep-361>)。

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
- **动态 CDS 归档（JEP 350）**：CDS 即 Class Data Sharing（类数据共享），把类的元数据预先打包，让 JVM 启动时不必重新处理；动态模式下应用运行时自动生成归档，加速下次启动。
