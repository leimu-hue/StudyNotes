---
created: 2026-09-28
updated: 2026-10-30
tags:
  - Java
  - Java18
  - UTF-8
status: 已完成
---

# Java 18 新增特性

> 摘要：Java 18（2022-03-22）：默认字符集改为 UTF-8，自带简易 Web 服务器，Javadoc 支持代码片段。

> 术语约定：**预览 / 孵化 / 正式**是特性所处的三个阶段，**JEP** 是特性编号——含义见 [术语说明](<README.md#术语说明>)。


## 1. 默认字符集改为 UTF-8（JEP 400）

`file.encoding` 默认值从平台相关（Windows 中文环境是 GBK）改为 UTF-8，跨平台行为一致。

```java
// 以前：依赖平台默认编码，中文 Windows 上默认是 GBK
new String(bytes)                    // 现在默认按 UTF-8 解码

// 读写文件时更推荐显式指定编码
Files.readString(path, StandardCharsets.UTF_8);
```

> 影响：读取旧的 GBK 文件需显式 `new String(bytes, charset)` 或 `Files.readString(path, StandardCharsets.GBK)`；也可以用 `-Dfile.encoding=COMPAT` 退回旧行为。注意 `System.out` / `System.err` 不在本次改动范围内：JEP 400 明确二者的字符集仍由控制台决定（`Console.charset()`），不要假定为 UTF-8。

## 2. 简易 Web 服务器（JEP 408）

自带 `jwebserver`，静态文件服务一行启动（仅用于开发/测试）。

```bash
jwebserver -p 8000 -d ./public
# 等价于 java -m jdk.httpserver/sun.net.httpserver.simpleserver.Main
```

## 3. Javadoc 代码片段（JEP 413）

`{@snippet}` 标签让文档中的示例代码可维护：

```java
/**
 * 示例：
 * {@snippet :
 * try (var in = new FileInputStream("a.txt")) {
 *     in.readAllBytes();
 * }
 * }
 */
public void demo() {}
```

## 4. 其他

- **用 MethodHandles 重新实现核心反射**（JEP 416）：为强封装内部 API 铺路。
- **Internet 地址解析 SPI**（JEP 418）：`InetAddressResolverProvider` 可替换主机名/IP 解析实现。
- **终结机制（Finalization）标记为待移除**（JEP 421）。
- switch 模式匹配第二轮预览（JEP 420）；FFM（Foreign Function & Memory，外部函数与内存）API 第二次孵化（JEP 419）；Vector API（向量运算 API）第三次孵化（JEP 417）。

## 更新记录

- 2026-09-28：初稿。
- 2026-10-30：勘误（修正 System.out / System.err 不在 JEP 400 范围内的表述，改为按 Console.charset() 决定；补 Internet 地址解析 SPI JEP 418）。
