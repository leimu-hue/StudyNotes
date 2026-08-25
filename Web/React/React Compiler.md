# React Compiler

> [!info] 一句话概括
> React 官方推出的**构建时（build-time）自动优化工具**。自动为应用添加 memoization，免去手动编写 `useMemo`、`useCallback`、`React.memo`。兼容普通 JavaScript，理解 [Rules of React](https://react.dev/reference/rules)，无需改写现有代码。

---

## 目录

1. [它解决了什么问题](#它解决了什么问题)
2. [工作原理：添加什么样的 memoization](#工作原理添加什么样的-memoization)
3. [使用前后对比](#使用前后对比)
4. [与手动 memoization 的关系](#与手动-memoization-的关系)
5. [什么情况下不会自动优化](#什么情况下不会自动优化)
6. [支持与稳定性](#支持与稳定性)
7. [入门路径](#入门路径)

---

## 它解决了什么问题

React 通常已足够快，但某些场景需要**手动 memoization** 来保持响应：

- 父组件 state 变化导致整棵子树**级联重渲染**（cascading re-renders）
- 渲染过程中执行**昂贵的外部计算**（如处理超大数组）

手动 memoization 的三大痛点：**繁琐、易错、增加维护成本**。

> [!warning] 一个常见陷阱
> 即便 `handleClick` 用 `useCallback` 包裹，下面这行仍会在每次渲染创建新函数，破坏 memoization：
> ```jsx
> <Item onClick={() => handleClick(item)} />
> ```
> React Compiler 能正确优化此写法，`Item` 只在 `props.onClick` 真正变化时才重渲染。

---

## 工作原理：添加什么样的 memoization

编译器聚焦**更新性能**（重渲染已有组件），覆盖两类场景：

| 场景 | 说明 |
| --- | --- |
| 跳过级联重渲染 | 父组件重渲染不再无谓波及整棵子树（fine-grained reactivity） |
| 跳过昂贵计算 | 组件或 Hook 内调用的重计算被记忆化 |

> [!note] 适用范围
> 编译器**只** memoize 组件和 Hook，不 memoize 普通函数；且缓存**不跨组件/Hook 共享**。复用型昂贵计算应在函数自身实现独立缓存，并先 profiling 确认它真的昂贵。

---

## 使用前后对比

### 之前 · 手动 memoization

```jsx
import { useMemo, useCallback, memo } from 'react';

const ExpensiveComponent = memo(function ExpensiveComponent({ data, onClick }) {
  const processedData = useMemo(() => expensiveProcessing(data), [data]);
  const handleClick = useCallback((item) => onClick(item.id), [onClick]);
  return (
    <div>
      {processedData.map(item => (
        <Item key={item.id} onClick={() => handleClick(item)} />
      ))}
    </div>
  );
});
```

### 之后 · React Compiler

```jsx
function ExpensiveComponent({ data, onClick }) {
  const processedData = expensiveProcessing(data);
  const handleClick = (item) => onClick(item.id);
  return (
    <div>
      {processedData.map(item => (
        <Item key={item.id} onClick={() => handleClick(item)} />
      ))}
    </div>
  );
}
```

> 编译器自动应用最优 memoization，应用只在必要时重渲染。

---

## 与手动 memoization 的关系

- 默认按分析结果自动 memoize，通常比手写更精确
- `useMemo` / `useCallback` 仍可作**逃生舱（escape hatch）**，用于精确控制（如作为 effect 依赖，避免 effect 反复触发）
- **新代码**：建议依赖编译器，仅在需要精确控制时使用 `useMemo`/`useCallback`
- **老代码**：保留现有 memoization（移除可能改变编译输出），或谨慎测试后再移除

---

## 什么情况下不会自动优化

编译器并非“无脑”优化全部代码，以下场景会跳过或干脆不优化：

### 1. 违反 Rules of React → 跳过（bail out）

组件/Hook 必须是纯函数并遵守 Hooks 规则。当编译器**无法静态证明**安全性（可变全局状态、render 中写副作用、违反 Hooks 调用规则等），会**跳过该函数的编译**，退回到手动 memoization 行为，而非强行优化。官方因此强调先用 [Strict Mode](https://react.dev/reference/react/StrictMode) + `eslint-plugin-react-hooks` / `eslint-plugin-react-compiler` 清理代码库。

> [!warning] 跳过 ≠ 报错
> 违反规则不会让编译失败，只会让那部分“不被优化”，性能仍依赖你手动 memoization。

### 2. 只 memoize 组件/Hook，不 memoize 普通函数

```jsx
// 不会被编译器 memoize（不是组件也不是 Hook）
function expensivelyProcessAReallyLargeArrayOfObjects() { /* ... */ }
```

### 3. 缓存不跨组件/Hook 共享

同一份昂贵计算被多个组件调用时，**每个组件各自重新执行**，不会共享缓存。

### 4. 非确定性 / 不可控状态

结果依赖随机数、时间戳、`Date.now()`、可变模块级变量等无法判定“同输入同输出”的逻辑，编译器通常也不优化。

### 5. 显式退出：`"use no memo"`

```js
function SpecialCase() {
  "use no memo"; // 主动不被优化，需注明原因并计划移除
  return <ThirdPartyComponent />;
}
```

### 6. 编译模式影响范围

`compilationMode` 决定哪些函数被编译：

- **`annotation`**：仅标注 `"use memo"` 的函数被优化
- **`infer`**（默认）：编译器自行判断，难以判断安全的会被跳过
- **`all`**：尽量全部编译，`"use no memo"` 仍可排除

---

## 支持与稳定性

- 现已 **stable**，在 Meta 等公司生产环境广泛验证
- 构建工具：Babel、Vite、Metro、Rsbuild；Next.js 15.3.1+ 可通过 swc 启用
- 核心与 Babel 解耦，未来提供 swc / oxc 一流支持
- 兼容 React 17、18、19（target 配置）

---

## 入门路径

- [安装](https://react.dev/learn/react-compiler/installation) — 安装并配置构建工具
- [React 版本兼容](https://react.dev/reference/react-compiler/target) — 支持 17/18/19
- [配置](https://react.dev/reference/react-compiler/configuration) — 自定义编译器
- [渐进式采用](https://react.dev/learn/react-compiler/incremental-adoption) — 老代码库逐步推广
- [调试与排错](https://react.dev/learn/react-compiler/debugging) — 区分编译器错误与运行时问题
- [编译库](https://react.dev/reference/react-compiler/compiling-libraries) — 发布预编译库最佳实践
- [React Compiler Working Group](https://github.com/reactwg/react-compiler) — 额外讨论与信息

---

## 相关

- [[react-components]]
- [[使用文档]]
