---
title: 关于 DOCTYPE
创建日期: 2026-12-10
更新时间: 2026-12-10
标签: [HTML, DOCTYPE, 渲染模式, 怪异模式]
状态: 已完成
---

# 关于 DOCTYPE

> 说明 `<!DOCTYPE html>` 的作用、规范依据，以及省略它对页面渲染的实际影响。

## 一、结论

- 每个 HTML 文件开头的 `<!DOCTYPE html>` 用于声明文档类型，告知浏览器按**标准模式（Standards Mode）**渲染。
- 省略后，浏览器会切换到**怪异模式（Quirks Mode）**，采用不兼容规范的旧渲染行为，页面样式易出现异常。
- 它不是 HTML 标签，而是 SGML 遗留的文档类型声明，现代 HTML 中只需固定写 `<!DOCTYPE html>`。

## 二、规范依据

来源：[HTML Standard - The DOCTYPE](https://html.spec.whatwg.org/multipage/syntax.html#the-doctype)

> DOCTYPEs are required for legacy reasons. When omitted, browsers tend to use a different rendering mode that is incompatible with some specifications. Including the DOCTYPE in a document ensures that the browser makes a best-effort attempt at following the relevant specifications.

译文：

> 出于历史遗留原因，DOCTYPE 是必需的。省略时，浏览器倾向于使用与部分规范不兼容的另一种渲染模式。在文档中包含 DOCTYPE，可确保浏览器尽最大努力遵循相关规范。

## 三、渲染模式对比

| 项目 | 标准模式 | 怪异模式 |
| --- | --- | --- |
| 触发条件 | 文档首行为 `<!DOCTYPE html>` | 缺少 DOCTYPE 或 DOCTYPE 过时 |
| 渲染依据 | CSS / HTML 规范 | 早期浏览器（IE5 及之前）的非标准行为 |
| 盒模型 | `width` 不含 `padding` / `border` | 视浏览器而定，部分场景包含 |
| 百分比高度 | 父元素高度为 `auto` 时，子元素 `height: 100%` 按 `auto` 处理 | 可按视口高度解析 |
| 图片间隙 | 行内图片基线对齐，底部留间隙 | 部分场景按底部对齐 |

## 四、验证示例

保存为 `.html` 文件，分别在「保留」与「删除」首行 `<!DOCTYPE html>` 两种情况下打开，对比红色区域高度。

```html
<!DOCTYPE html>

<html>
<head>
  <style>
    .outer {
      /* 父容器没有显式设置 height，默认为 auto */
      background: #eee;
      border: 2px solid #333;
    }

    .inner {
      /* 子元素高度设为 100% */
      height: 100%;
      background: lightcoral;
    }
  </style>

</head>
<body>
  <div class="outer">
    <div class="inner">我的高度是多少？</div>
  </div>
</body>
</html>
```

### 预期现象（Chrome）

| 场景 | 渲染模式 | `.inner` 高度 | 原因 |
| --- | --- | --- | --- |
| 保留 DOCTYPE | 标准模式 | 等于一行文字的高度 | 父元素 `.outer` 高度为 `auto`，百分比高度无法解析，退化为 `auto` |
| 删除 DOCTYPE | 怪异模式 | 撑满视口高度 | 怪异模式下百分比高度按祖先 / 视口高度解析 |

## 五、排查方式

在浏览器控制台执行：

```js
document.compatMode; // "CSS1Compat" → 标准模式；"BackCompat" → 怪异模式
```

## 六、要点

- DOCTYPE 必须位于文档首行，前面不能有注释或空白之外的异常内容。
- DOCTYPE 声明不区分大小写，`<!doctype html>` 与 `<!DOCTYPE html>` 等价。
- 只写 `<!DOCTYPE html>`，不要使用 HTML4 时代的冗长声明（如带 `PUBLIC` / `SYSTEM` 的版本）。

## 参考

- [HTML Standard - The DOCTYPE](https://html.spec.whatwg.org/multipage/syntax.html#the-doctype)
- [MDN - 怪异模式和标准模式](https://developer.mozilla.org/zh-CN/docs/Web/HTML/Quirks_mode_and_standards_mode)
