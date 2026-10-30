---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java13
  - 文本块
status: 已完成
---

# Java 13 新增特性

> 摘要：Java 13（2019-09-17）：文本块首次预览，switch 表达式第二轮预览。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 文本块（预览，JEP 355）

用三个双引号 `"""` 包裹多行字符串，自动处理换行与缩进，告别 `\n` 拼接和转义。

```java
// 旧写法
String json = "{\n" +
              "  \"name\": \"Alice\",\n" +
              "  \"age\": 18\n" +
              "}";

// Java 13 预览
json = """
        {
          "name": "Alice",
          "age": 18
        }
        """;
```

预览特性必须显式开启：

```bash
javac --enable-preview --release 13 TextBlockDemo.java
java --enable-preview TextBlockDemo
```

> 13 引入（预览），14 第二轮预览并新增两个转义序列：`\s` 与行尾反斜杠续行（JEP 368），[15 正式（JEP 378）](<Java 15 Features.md#1-文本块正式jep-378>)。

配套还新增了 `String.stripIndent()`（去掉公共缩进）与 `String.translateEscapes()`（解释转义），文本块的处理算法即由它们暴露给开发者。

## switch 表达式（第二轮预览，JEP 354）

switch 表达式在 13 进入**第二轮预览**，与 [12 的首轮预览](<Java 12 Features.md#1-switch-表达式预览jep-325>)相比唯一的语法变化是：从代码块返回值改用 `yield`，不再用 `break 值`。

```java
int numLetters = switch (day) {
    case "MON", "TUE" -> 1;
    default -> {
        int len = day.length();
        yield len;            // 13 起用 yield 返回，替代 12 的 break 值
    }
};
```

`yield` 只能用于 switch 表达式（不能用于 switch 语句），`break` 只能用于 switch 语句——两者分工明确。本版仍是预览，编译运行同样要加 `--enable-preview --release 13`；[14 正式定型（JEP 361）](<Java 14 Features.md#1-switch-表达式正式jep-361>)。

## 其他改进

- **动态 CDS 归档（JEP 350）**：应用退出时自动把本次加载的应用类与库类归档（`-XX:ArchiveClassesAtExit=app.jsa`），下次用 `-XX:SharedArchiveFile=app.jsa` 启动即可复用，省去 AppCDS 先试跑生成类列表的麻烦。

  ```bash
  java -XX:ArchiveClassesAtExit=app.jsa -cp app.jar com.example.App   # 首次运行，退出时生成归档
  java -XX:SharedArchiveFile=app.jsa -cp app.jar com.example.App      # 之后直接用归档启动
  ```

- **ZGC 归还未用内存（JEP 351）**：ZGC 会把长时间未使用的堆内存归还给操作系统，而非一直占着不放。
- **重写旧版 Socket API（JEP 353）**：`java.net.Socket` / `ServerSocket` 换成基于 NIO 的新实现，但仍保留旧实现以便回退（`-Djdk.net.usePlainSocketImpl`）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（补 switch 表达式第二轮预览 JEP 354、动态 CDS 归档、ZGC 归还内存与 Socket API 重写，并补 --enable-preview 说明）。