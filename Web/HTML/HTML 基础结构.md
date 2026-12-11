---
创建日期: 2026-12-11
更新时间: 2026-12-11
title: HTML 基础结构
标签:
  - HTML
  - 文档结构
  - head
  - meta
---

# HTML 基础结构

一个 HTML 文件的最小必要结构，以及 `html` / `head` / `body` 各标签的作用。

## 最小结构

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>页面标题</title>
</head>
<body>
</body>
</html>
```

| 部分 | 作用 |
| --- | --- |
| `<!DOCTYPE html>` | 声明文档类型，让浏览器以标准模式渲染 |
| `html` | 文档根元素，所有其他元素都是它的后代 |
| `head` | 元信息容器，内容不渲染到页面 |
| `body` | 可见内容容器 |

## html

- 文档根元素，JS 中通过 `document.documentElement` 访问。`head`、`body` 是它的直接子节点。
- `lang` 属性声明内容语言，影响三件事：屏幕阅读器的发音、搜索引擎的语言判定、浏览器的翻译与断词。
- 类比：类似 Java 的类声明，用一个外壳包裹所有成员 —— 区别是 HTML 这里只有「包含」关系，没有访问控制。

## head

`head` 内的元素只提供元信息，不会出现在页面上。上面示例声明了三个子元素，逐个说明。

### meta charset

```html
<meta charset="UTF-8">
```

- 声明文件的字符编码，浏览器据此把字节流解码成字符。
- 必须放在 `head` 最前面（规范要求在前 1024 字节内），否则可能已被按错误编码解析。

### meta viewport

响应式布局的前提。不写此标签时，移动浏览器会按约 980px 的虚拟视口渲染再整体缩小，页面文字变得很小。

- `width=device-width`：布局视口宽度等于设备宽度。
- `initial-scale=1`：初始缩放比例 1:1，不放大也不缩小。

### title

- 设置页签名称，同时用于：收藏夹默认名称、搜索结果标题、无标题窗口的标识。
- 每个页面应唯一且具体，例如「订单详情 - 后台管理」。

## 可省略的部分

- `head`、`body` 的开始/结束标签可以省略，浏览器解析时会自动补齐。
- 但 `title` 必须位于 `head` 内，省略 `head` 后仍需保证其位置正确 —— 实践中不建议省略，显式写出更易读。
