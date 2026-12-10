# React 常用组件与核心概念介绍

## 1. 概览

React 应用由**组件（Component）** 组合而成。理解 React 的关键，不在于记住每一个 API，而在于分清三件事：

- **组件如何分类** —— 函数组件 / 类组件、展示型 / 容器型、自定义 Hook、错误边界。
- **数据怎么流动** —— 一次请求从「触发」到「渲染」经过哪些角色。
- **状态存在哪一层** —— 局部状态、共享状态、全局状态、服务端状态，各自该用谁。

下面三张图分别对应这三件事：

| 主题     | 图示                                          |     |
| ------ | ------------------------------------------- | --- |
| 组件分类   | ![组件分类树](diagrams/react-component-tree.svg) |     |
| 请求生命周期 | ![请求生命周期](diagrams/react-data-fetching.svg) |     |
| 状态管理层级 | ![状态管理层级](diagrams/react-state-layers.svg)  |     |

---

## 2. 组件类型

现代 React 几乎**只写函数组件（Function Component）**。类组件（Class Component）仅在维护老代码或需要错误边界时才出现。

```
function Welcome({ name }) {
  return <h1>Hello, {name}</h1>;
}
```

### 2.1 按职责划分

| 类型 | 特点 | 典型场景 |
|------|------|----------|
| **展示组件（UI）** | 只接收 `props`，无自身状态，纯渲染 | Button、Card、List |
| **容器组件（Container）** | 持有状态 / 发请求，向下传递数据 | Page、UserList |
| **自定义 Hook** | 把可复用的状态逻辑抽成 `useX()` | `useFetch`、`useToggle` |
| **有状态类组件** | 老写法，使用 `this.state` | 历史代码 |
| **错误边界** | 捕获子树渲染错误，需类组件实现 | 全局兜底 UI |

> 错误边界是目前**唯一必须用类组件**才能实现的特性（React 暂无等效 Hook）：

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(error, info) { report(error, info); }
  render() {
    return this.state.hasError ? <Fallback /> : this.props.children;
  }
}
```

### 2.2 受控与非受控

- **受控组件**：表单值由 React state 驱动（`value={state}`）。
- **非受控组件**：用 `ref` 直接读 DOM（`defaultValue` + `useRef`）。

---

## 3. 常用 Hooks

Hooks 是函数组件「拥有状态与生命周期」的能力来源。

| Hook | 作用 | 注意点 |
|------|------|--------|
| `useState` | 声明局部状态 | 基础状态单元 |
| `useEffect` | 副作用（请求、订阅、DOM） | 依赖数组写错会重复执行或漏执行 |
| `useContext` | 跨层读取上下文 | 避免层层 `props` 透传 |
| `useReducer` | 复杂状态机 | 适合多字段、多动作 |
| `useRef` | 可变引用（不触发渲染） | 存 DOM、定时器 id |
| `useMemo` | 缓存计算结果 | 仅用于开销大的计算 |
| `useCallback` | 缓存函数引用 | 配合 `React.memo` 防无效重渲染 |

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const increment = useCallback(() => setCount(c => c + 1), []);
  return <button onClick={increment}>{count}</button>;
}
```

**自定义 Hook** 是复用逻辑的推荐方式：

```jsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn(v => !v), []);
  return [on, toggle];
}
```

---

## 4. 数据请求（重点）

React 没有内置请求方案，生态里分两派：

1. **原生 / axios** —— 自己管理 `loading`、`data`、`error` 三态。
2. **SWR / React Query** —— 内置缓存、自动重新校验（stale-while-revalidate）、重试、分页，几乎成为现代标准。

### 4.1 一次请求的生命周期

下图展示「Hook 读取缓存 → 同时向 API 重新校验 → 响应回写缓存 → 触发渲染」的完整链路（焦点为 `revalidate` 这一步）：

![数据请求生命周期](diagrams/react-data-fetching.svg)

### 4.2 三种实现对比

```jsx
// 1) 原生 fetch（手写三态）
function UserProfile({ id }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  useEffect(() => {
    const controller = new AbortController();
    fetch(`/api/user/${id}`, { signal: controller.signal })
      .then(r => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json();
      })
      .then(d => { setData(d); setError(null); })
      .catch(e => { if (e.name !== 'AbortError') setError(e); })
      .finally(() => setLoading(false));
    return () => controller.abort(); // 取消过期请求，避免竞态
  }, [id]);
  if (loading) return <Spinner />;
  if (error) return <Error />;
  return <div>{data.name}</div>;
}
```

```jsx
// 2) SWR（缓存 + 自动重新校验）
import useSWR from 'swr';
const fetcher = url => fetch(url).then(r => r.json());
function UserProfile({ id }) {
  const { data, error, isLoading } = useSWR(`/api/user/${id}`, fetcher);
  if (isLoading) return <Spinner />;
  if (error) return <Error />;
  return <div>{data.name}</div>;
}
```

```jsx
// 3) React Query（适合复杂服务端状态）
import { useQuery } from '@tanstack/react-query';
function UserProfile({ id }) {
  const { data, isPending, isError } = useQuery({
    queryKey: ['user', id],
    queryFn: () => fetch(`/api/user/${id}`).then(r => r.json()),
  });
  if (isPending) return <Spinner />;
  if (isError) return <Error />;
  return <div>{data.name}</div>;
}
```

> 更完整的 TanStack Query 用法（Query Key、重要默认值 `staleTime` / `gcTime`、查询失效、Mutations 与乐观更新等）见 [`TanStack Query 使用文档`](TanStack%20Query/使用文档.md)。

**选型建议**：个人 / 简单项目用 SWR；中大型、需分页 / 乐观更新 / 离线缓存用 React Query。**服务端状态 ≠ 客户端状态**，别把它塞进 Redux。

---

## 5. 状态管理（重点）

状态管理最容易过度设计。**先问：这个状态需要被谁看到？** 再按作用域由小到大选择：

![状态管理层级](diagrams/react-state-layers.svg)

### 5.1 分层选择

| 层级          | 方案                          | 适用                                                                                   |
| ----------- | --------------------------- | ------------------------------------------------------------------------------------ |
| L1 局部       | `useState` / `useReducer`   | 单个组件内部                                                                               |
| L2 共享       | `useContext` + `useReducer` | 少量、低频更新的跨组件状态（主题、用户）                                                                 |
| L3 轻量 Store | **Zustand** / Jotai         | 中等规模、避免 Context 重渲染                                                                  |
| L4 范式化全局    | **Redux Toolkit**           | 大型应用                                                                                 |
| L5 服务端状态    | **React Query / SWR**       | 任何来自接口的数据（≠ 客户端状态）。React Query 详解见 [`TanStack Query 使用文档`](TanStack%20Query/使用文档.md) |
|             |                             |                                                                                      |

```jsx
// Zustand：极简全局 store
import { create } from 'zustand';
const useStore = create(set => ({
  count: 0,
  inc: () => set(s => ({ count: s.count + 1 })),
}));
function Comp() {
  const count = useStore(s => s.count);
  const inc = useStore(s => s.inc); // Hook 一律在顶层调用，不要写在 JSX 表达式里
  return <button onClick={inc}>{count}</button>;
}
```

```jsx
// Redux Toolkit：结构化、可扩展
import { createSlice, configureStore } from '@reduxjs/toolkit';
const slice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: { inc: s => { s.value += 1; } },
});
const store = configureStore({ reducer: { counter: slice.reducer } });
```

**经验法则**：能用 `useState` + 提升（lifting state up）解决的，就不要上 Context（案例见 7.1）；能用 Context 的，就不要上 Redux。

---

## 6. 路由

React 本身不带路由，Web 端标准方案是 **React Router**：

```jsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
const router = createBrowserRouter([
  { path: '/', element: <Home /> },
  { path: '/user/:id', element: <UserProfile /> },
]);
function App() { return <RouterProvider router={router} />; }
```

- 动态参数：`useParams()` 取 `:id`。
- 查询参数：`useSearchParams()`。
- 编程跳转：`useNavigate()`。

---

## 7. 组件通信方式

| 场景 | 方式 |
|------|------|
| 父 → 子 | `props` |
| 子 → 父 | 回调 `props.onChange` |
| 跨层 | `Context` |
| 全局 | 外部 Store（Zustand / Redux） |
| 兄弟组件 | 状态提升（lifting state up）到共同父级（见 7.1） |

### 7.1 案例：状态提升（lifting state up）

**问题**：两个兄弟组件各自 `useState`，状态互相独立、无法同步——比如摄氏 / 华氏输入框，改一个另一个不会跟着变：

```jsx
// ❌ 各存各的，两边无法联动
function TemperatureInput() {
  const [temp, setTemp] = useState("");
  /* ... */
}
```

**解决**：把 state 从子组件移到它们**最近的共同父组件**，数据与回调都通过 `props` 传递：

```jsx
// 单位换算辅助函数
const toCelsius = f => ((f - 32) * 5) / 9;
const toFahrenheit = c => (c * 9) / 5 + 32;

function Calculator() {
  // ① 状态提升到最近的共同父组件：单一数据源
  const [temperature, setTemperature] = useState("");
  const [scale, setScale] = useState("c"); // 记录最后编辑的是哪个输入框

  // 由同一份数据换算出两个输入框的显示值
  const celsius = scale === "c" ? temperature : toCelsius(temperature);
  const fahrenheit = scale === "f" ? temperature : toFahrenheit(temperature);

  return (
    <>
      <TemperatureInput scale="c" value={celsius}
        onChange={v => { setTemperature(v); setScale("c"); }} />
      <TemperatureInput scale="f" value={fahrenheit}
        onChange={v => { setTemperature(v); setScale("f"); }} />
    </>
  );
}

function TemperatureInput({ scale, value, onChange }) {
  // ② 子组件不再自持状态，变成受控组件：值来自 props，修改通过回调上报
  return <input value={value} onChange={e => onChange(e.target.value)} />;
}
```

**要点**：

- **单一数据源**：共享数据只存一处，天然同步，不存在副本不一致。
- **受控组件**：子组件的值由父组件 `props` 决定，修改通过回调通知父组件（即 2.2 的受控模式）。
- **记录「谁最后编辑」**：换算型联动还需要 `scale` 标记编辑来源，否则换算会形成精度回环、输入抖动。
- **代价**：父组件变「重」，状态离使用它的地方变远。

**何时停止提升**：如果共享状态需要透传超过两三层 `props`，提升就不再划算，改用 `useContext` 或外部 Store（见 5.1 分层选择）。

---

## 8. 最佳实践清单

- **默认写函数组件**，只在错误边界用类组件。
- **Hooks 只在顶层调用**，不要在循环 / 条件里调用。
- **`useEffect` 依赖要写全**，避免闭包陷阱；用 ESLint `react-hooks` 规则兜底。
- **服务端数据交给 React Query / SWR**，别存进 Redux。
- **状态分层选型**，由小到大，避免过度设计。
- **用 `useMemo` / `useCallback` 要克制**，九成场景不需要。
- **错误边界包裹高风险子树**（请求、第三方组件）。
- **拆分展示组件与容器组件**，提升可测试性与复用性。

---

## 附：图示索引

| 文件 | 内容 |
|------|------|
| `diagrams/react-component-tree.svg` | 组件分类树（函数 / 类、展示 / 容器 / Hook / 错误边界） |
| `diagrams/react-data-fetching.svg` | 数据请求生命周期（视图 / Hook / 缓存 / API 四角色） |
| `diagrams/react-state-layers.svg` | 状态管理层级（局部 → 共享 → 轻量 Store → 全局 → 服务端） |
