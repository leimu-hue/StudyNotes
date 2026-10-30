---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java14
  - Records
status: 已完成
---

# Java 14 新增特性

> 摘要：Java 14（2020-03-17）：switch 表达式转正，records 与 instanceof 模式匹配首次预览，文本块进入第二轮预览，NPE 报错信息变友好。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. switch 表达式正式（JEP 361）

```java
int numCode = switch (letter) {
    case 'A', 'B', 'C' -> 1;
    case 'X', 'Y', 'Z' -> 2;
    default            -> 0;
};
```

## 2. Records（预览，JEP 359）

不可变的「数据载体」类，自动生成构造器、`equals` / `hashCode` / `toString` 与访问器。

> 预览特性：编译与运行需加 `--enable-preview`。

```java
record Point(int x, int y) {}

Point p = new Point(3, 4);
p.x();              // 访问器方法名是 x()，不是 getX()
p.y();
p.toString();       // "Point[x=3, y=4]"
p.equals(new Point(3, 4));   // true

// 紧凑构造器：校验逻辑
record Age(int value) {
    Age {                       // 注意：不能写修饰符与参数列表
        if (value < 0 || value > 150) {
            throw new IllegalArgumentException("invalid age: " + value);
        }
    }
}
```

## 3. Helpful NullPointerExceptions（JEP 358）

NPE 异常信息直接指出是哪个变量为 null。

```java
user.getAddress().getCity().getName();
// 旧：NullPointerException
// 新（开启后）：Cannot invoke "Address.getCity()" because the return value of "User.getAddress()" is null
```

该特性在 JDK 14 中**默认关闭**，需显式加 `-XX:+ShowCodeDetailsInExceptionMessages` 才会输出细节消息；从 JDK 15 起改为默认开启，此时用 `-XX:-ShowCodeDetailsInExceptionMessages` 可关闭。

## 4. Pattern Matching for instanceof（预览，JEP 305）

`instanceof` 同时完成类型判定与强转、变量绑定。

> 预览特性：编译与运行需加 `--enable-preview`。

```java
// 旧写法
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// Java 14 预览
if (obj instanceof String s) {
    System.out.println(s.length());
}
```

> 15 第二轮预览（JEP 375），[16 正式（JEP 394）](<Java 16 Features.md#2-instanceof-模式匹配正式jep-394>)。

## 5. 打包工具 jpackage（孵化，JEP 343）

`jpackage` 工具把应用打包为平台安装包（.exe / .msi / .dmg / .deb），[16 正式（JEP 392）](<Java 16 Features.md#4-jpackage-正式jep-392>)。

## 6. 文本块第二轮预览（JEP 368）

13 首次预览（JEP 355）的文本块在 14 继续第二轮预览，[15 转正（JEP 378）](<Java 15 Features.md#1-文本块正式jep-378>)。这一轮新增两个转义：`\s`（一个空格）与行尾 `\`（抑制该处换行）。

> 预览特性：编译与运行需加 `--enable-preview`。

```java
String json = """
        {"name": "tom", "age": 18}
        """;
```

## 7. 其他

- **NUMA 感知的 G1 内存分配**（JEP 345）：G1 按 NUMA 节点分配对象，改善多路大内存机器上的吞吐。
- **JFR 事件流**（JEP 349）：`jdk.jfr.consumer.RecordingStream` 让应用持续消费 JFR 事件，不必先录成文件再读。
- **非易失性映射字节缓冲区**（JEP 352）：新增 `jdk.nio.mapmode` 模块里的 `ExtendedMapMode.READ_ONLY_SYNC` / `READ_WRITE_SYNC`，让 `FileChannel::map` 把 NVM（非易失内存）设备文件映射为 `MappedByteBuffer`（仅 Linux/x64、Linux/AArch64 支持）。
- **ZGC 支持 macOS / Windows**（JEP 364 / JEP 365）。
- **Foreign-Memory Access API 首次孵化**（JEP 370）：`jdk.incubator.foreign` 提供堆外内存的安全访问，15 第二次孵化（JEP 383）。
- **移除 CMS 垃圾收集器**（JEP 363）。
- **移除 Pack200 工具与 API**（JEP 367）。
- **废弃 Solaris / SPARC 移植**（JEP 362），15 正式移除（JEP 381）。
- **废弃 ParallelScavenge + SerialOld 组合**（JEP 366）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（修正 Helpful NPE 开关方向：14 默认关闭、需加 -XX:+ 开启，15 才改为默认开启；修正 JEP 352 为 ExtendedMapMode；补文本块第二轮预览 JEP 368，并补全 JEP 345 / 349 / 364 / 365 / 370 / 363 / 367 / 362 / 366 等清单项）。
