---
created: 2026-12-07
updated: 2026-12-07
tags:
  - 测试
  - vitest
  - vite
  - 单元测试
status: 已完成
source: https://vitest.dev
version: Vitest 5.1.x
---

# Vitest 使用手册

> Vitest 是基于 Vite 的测试框架：与 Vite 共享配置与转换管线，开箱支持 TS / ESM / JSX、并发隔离、快照、覆盖率、浏览器模式。
> 本笔记以 **Vitest 5.x** 为准（Node >= 22.12、Vite >= 6.4）；4.x 差异单独标注。

## 一句话结论

`describe/it` 写用例、`expect` 断言、`vi` 做 mock、`vitest.config.ts` 定环境；CI 用 `vitest run --coverage`，覆盖率阈值直接当门禁。

## 一、现状与前置条件

| 项 | 值 |
| --- | --- |
| 最新版本 | 5.1.x（`vitest@5`） |
| Node | >= 22.12 |
| Vite | >= 6.4（peer 依赖，Yarn 需显式装 `vite`） |
| 测试文件名 | 默认须含 `.test.` 或 `.spec.` |
| 产物目录 | `.vitest/`，需加入 `.gitignore` |

## 二、安装与脚本

```bash
pnpm add -D vitest
# React 组件测试补充
pnpm add -D jsdom @testing-library/react @testing-library/user-event @testing-library/jest-dom
# 覆盖率（v8 为默认 provider）
pnpm add -D @vitest/coverage-v8
```

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:ui": "vitest --ui",
    "coverage": "vitest run --coverage"
  }
}
```

注意：Bun 必须用 `bun run test`，`bun test` 会走 Bun 自带 runner。

## 三、配置

Vitest 默认读 `vite.config.*`，复用其中的 `plugins` / `resolve.alias`；需测试专属配置时用 `vitest.config.*`（**优先级更高，并完全覆盖** `vite.config`）。

```ts
// vitest.config.ts
import { defineConfig, configDefaults } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',            // node | jsdom | happy-dom
    globals: true,                    // 省去 import { describe, it }
    setupFiles: ['./src/test/setup.ts'],
    include: ['src/**/*.{test,spec}.{ts,tsx}'],
    exclude: [...configDefaults.exclude, 'e2e/**'],
    clearMocks: true,                 // 5.x 默认已是 true
    testTimeout: 5000,
    coverage: {
      provider: 'v8',
      include: ['src/**/*.{ts,tsx}'],
      exclude: ['src/**/*.d.ts', 'src/main.tsx'],
      reporter: ['text', 'html', 'lcov'],
      thresholds: { lines: 80, functions: 80, branches: 70, statements: 80 },
    },
  },
})
```

`globals: true` 时 TS 需补类型：

```json
{ "compilerOptions": { "types": ["vitest/globals", "@testing-library/jest-dom"] } }
```

`setup.ts`：

```ts
import '@testing-library/jest-dom/vitest'
```

关键配置项：

| 键 | 作用 |
| --- | --- |
| `environment` | 运行环境；DOM 测试选 `jsdom` / `happy-dom` |
| `globals` | 注入全局 API；不开则显式 `import { test, expect } from 'vitest'` |
| `setupFiles` | 每个测试文件运行前执行的初始化脚本 |
| `include` / `exclude` | 用例收集范围；排除项建议基于 `configDefaults.exclude` 扩展 |
| `pool` | `forks`（默认）/ `threads`；`isolate` 默认 `true` |
| `restoreMocks` | 每例前 `vi.restoreAllMocks()`，spy 实现回退 |
| `clearMocks` | 每例前清空调用记录（5.x 默认 `true`） |

## 四、编写用例

### 基本结构

```ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest'

describe('Calculator', () => {
  let calc: Calculator

  beforeEach(() => { calc = new Calculator() })
  afterEach(() => { /* 清理 */ })

  it('adds numbers', () => {
    expect(calc.add(1, 2)).toBe(3)
  })

  it('throws on overflow', () => {
    expect(() => calc.add(Number.MAX_VALUE, Number.MAX_VALUE)).toThrow(/overflow/)
  })
})
```

钩子：`beforeAll` / `afterAll`（套件级）、`beforeEach` / `afterEach`（用例级）。默认同一文件内顺序执行。

### 用例修饰符

| 写法 | 语义 |
| --- | --- |
| `it.only` | 只跑此例（CI 中出现 `only` 会报错，可配 `allowOnly`） |
| `it.skip` / `it.skipIf(cond)` | 跳过 / 条件跳过 |
| `it.runIf(cond)` | 条件运行 |
| `it.todo` | 占位待办 |
| `it.fails` | 预期失败：失败即通过，用于登记 bug |
| `it.concurrent` | 并发执行（同步用例仍顺序跑） |
| `it('n', { timeout: 10_000, retry: 2 }, fn)` | 选项写法 |

`it.sequential` 在 5.x **已移除**，等价写法 `{ concurrent: false }`。

### 常用断言

| 匹配器 | 用途 |
| --- | --- |
| `toBe` / `toEqual` | 严格相等 / 深比较 |
| `toStrictEqual` | 深比较且校验类型、类、undefined 键 |
| `toBeTruthy` / `toBeNull` / `toBeUndefined` | 值状态 |
| `toContain` / `toHaveLength` / `toMatch` | 数组/字符串/正则 |
| `toThrow` / `rejects.toThrow` | 同步 / 异步抛错 |
| `toBeCloseTo` | 浮点近似 |
| `toMatchObject` | 子集匹配 |
| `toHaveBeenCalled` / `toHaveBeenCalledWith` / `toHaveBeenCalledTimes` | mock 调用断言 |
| `toMatchSnapshot` / `toMatchInlineSnapshot` | 快照 |
| `toBeInTheDocument` / `toBeVisible` | DOM（来自 jest-dom） |

`toThrow('')` 在 5.x 按子串处理，空串匹配**任意**错误；断言空消息用 `/^$/`。

### 异步

```ts
it('resolves user', async () => {
  await expect(fetchUser(1)).resolves.toMatchObject({ id: 1 })
})

it('rejects', async () => {
  await expect(fetchUser(-1)).rejects.toThrow('invalid id')
})
```

`resolves` / `rejects` / `toMatchFileSnapshot` **必须 await**；5.x 未 await 直接判失败（4.x 仅告警）。

### 数据驱动

```ts
it.each([
  [1, 1, 2],
  [1, 2, 3],
])('add(%i, %i) -> %i', (a, b, expected) => {
  expect(a + b).toBe(expected)
})

// 表格语法
it.each`
  a    | b    | expected
  ${1} | ${1} | ${2}
`('add($a, $b) -> $expected', ({ a, b, expected }) => {
  expect(a + b).toBe(expected)
})
```

`each` 会展开数组；`for` 不展开且能拿到 `TestContext`：

```ts
it.for([[1, 1, 2]])('add(%i, %i) -> %i', ([a, b, expected]) => {
  expect(a + b).toBe(expected)
})
```

## 五、Mock（vi）

### 函数与对象

```ts
const fn = vi.fn((n: number) => n * 2)
fn(2)
expect(fn).toHaveReturnedWith(4)
fn.mockReturnValueOnce(10).mockResolvedValueOnce({ ok: true })

const spy = vi.spyOn(api, 'getUser').mockResolvedValue({ id: 1 })
expect(spy).toHaveBeenCalledTimes(1)
```

mock 类方法必须用 `function` 或 `class`（箭头函数不能被 `new`）。

### 模块 mock

```ts
// 提升到文件顶部，先于所有 import 执行
vi.mock('./api', async (importOriginal) => {
  const actual = await importOriginal<typeof import('./api')>()
  return { ...actual, getUser: vi.fn().mockResolvedValue({ id: 1 }) }
})
```

| API | 用途 |
| --- | --- |
| `vi.mock(path, factory?)` | 静态 mock，**必须顶层调用**（5.x 在函数/块内调用直接抛错） |
| `vi.doMock(path, factory)` | 不提升，可运行时调用，配合 `vi.resetModules()` |
| `vi.mock(path, { spy: true })` | 自动包装为 spy，保留原实现 |
| `vi.mocked(obj.method)` | 仅为 TS 类型转换，运行时不改动 |
| `vi.hoisted(() => ({ ... }))` | 在 import 前求值，供 factory 引用外部变量 |
| `vi.unmock` / `vi.unstubAllGlobals` | 撤销 mock / 全局桩 |

factory 内不能直接引用外部变量，需 `vi.hoisted`：

```ts
const { send } = vi.hoisted(() => ({ send: vi.fn() }))
vi.mock('./mailer', () => ({ send }))
```

mock 默认导出要给 `default` 键：`() => ({ default: { foo: vi.fn() } })`。

### 假定时器

```ts
vi.useFakeTimers()
const fn = vi.fn()
setTimeout(fn, 1000)

vi.advanceTimersByTime(1000)
expect(fn).toHaveBeenCalled()

vi.runAllTimers()
vi.setSystemTime(new Date('2026-01-01'))
vi.useRealTimers()
```

异步定时器用 `vi.advanceTimersByTimeAsync()`；`process.nextTick` 与 `queueMicrotask` 默认不 fake，需 `{ toFake: [...] }`。

### 等待与轮询

```ts
await vi.waitFor(() => expect(el.textContent).toBe('done'), { timeout: 1000 })

await expect.poll(() => counter.value).toBe(3)
```

`vi.waitFor` 抛错会重试（默认 1000ms / 50ms 间隔）；`vi.waitUntil` 抛错立即中断。5.x 起 `expect.poll` 超时**判失败**，不再静默通过。

## 六、React 组件测试（jsdom + Testing Library）

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { expect, it } from 'vitest'
import { Counter } from './Counter'

it('increments on click', async () => {
  const user = userEvent.setup()
  render(<Counter />)

  await user.click(screen.getByRole('button', { name: /increment/i }))

  expect(screen.getByText('1')).toBeInTheDocument()
})
```

要点：

- Testing Library 会基于 `afterEach` 自动 `cleanup`，无需手写。
- 优先 `getByRole` + `name`（可访问性语义），次选 `getByLabelText` / `getByText`；`getBy*` 找不到即抛错，`queryBy*` 返回 null。
- 交互统一 `userEvent`，不要 `fireEvent`（前者模拟真实事件序列）。
- `act` 警告多半来自未 await 的 `user.click()` 或自定义异步状态更新。
- 若组件依赖 `window.matchMedia`、`ResizeObserver` 等未实现 API，在 `setup.ts` 中补桩。

## 七、快照

```ts
it('renders list', () => {
  expect(tree).toMatchSnapshot()
})

it('has stable markup', () => {
  expect(markup).toMatchInlineSnapshot(`"<div />"`)
})
```

- 更新快照：`vitest -u`（或 `--update`）。
- 快照文件默认与测试文件同目录的 `__snapshots__/`。
- 快照用于稳定性回归，不要用它断言业务逻辑分支。

## 八、覆盖率

| provider | 包 | 特点 |
| --- | --- | --- |
| `v8`（默认） | `@vitest/coverage-v8` | 快、无需插桩；依赖 V8（Node / Chromium） |
| `istanbul` | `@vitest/coverage-istanbul` | 源码插桩，适用任意运行时，开销大 |

- 默认只统计**测试期间被 import 的文件**，要覆盖全量需显式 `coverage.include`。
- `thresholds` 不达标时 `vitest run --coverage` **非零退出**，可直接卡 CI。
- `perFile: true` 按文件校验，避免大文件掩盖低覆盖。
- 忽略分支：`/* v8 ignore next -- @preserve */`（`-- @preserve` 必带，否则 esbuild 会删除注释）。
- 5.x 变更：`include`/`exclude` 改为相对项目根匹配，无通配符的 pattern 视作**目录**（`'src'` 等价 `src/**`）；`perFile` 不再被 glob 阈值继承。

## 九、CLI 速查

| 命令 / 参数 | 作用 |
| --- | --- |
| `vitest` | 交互终端 watch，CI 自动退化为 run |
| `vitest run` | 单次执行（CI / pre-push） |
| `vitest related src/a.ts` | 只跑 import 了该文件的用例 |
| `vitest list` | 列出匹配用例，不执行 |
| `vitest --ui` | 图形界面 |
| `vitest foo.test.ts:10` | 定位到文件与行号 |
| `-t/--testNamePattern <re>` | 按用例名过滤（5.x 用 `' > '` 拼接套件链） |
| `--project <name>` | 只跑指定 project，可多次传参，支持 `*` / `!` |
| `--changed [since]` | 只跑受 git 变更影响的用例 |
| `--shard=1/3` | 分片，CI 并行 |
| `--bail=1` | 首个失败即停 |
| `--coverage` | 生成覆盖率 |
| `--typecheck` | 启用类型检查（`checker: 'tsc'`） |
| `--reporter=dot --reporter=json` | 多报告器，重复传参 |
| `--pool=threads --no-isolate` | 换运行池 / 关闭隔离（更快，但串味风险） |

## 十、多环境：projects

`workspace` 自 3.2 起废弃，统一用 `test.projects`（同进程跑多套配置，适合 monorepo / Node + DOM 混合）。

```ts
export default defineConfig({
  test: {
    projects: [
      {
        test: { name: 'unit', environment: 'node', include: ['src/**/*.node.test.ts'] },
      },
      {
        test: { name: 'dom', environment: 'jsdom', include: ['src/**/*.dom.test.ts'] },
        extends: true,   // 5.x 内联项目默认 true，继承根配置
      },
      'packages/*',      // 目录 / 配置文件 / glob 均可
    ],
  },
})
```

- 项目名唯一，否则启动报错。
- 项目配置内用 `defineProject`；`coverage` / `reporters` 只能在根配置定义。
- 引用配置文件或目录形式的项目**不继承**根配置，需 `mergeConfig` 手动合并。
- 单跑：`vitest --project unit`。

## 十一、浏览器模式（真实浏览器）

```bash
pnpm add -D @vitest/browser-playwright playwright
# 或用 npx vitest init browser 自动配置
```

```ts
import { playwright } from '@vitest/browser-playwright'

export default defineConfig({
  test: {
    browser: {
      enabled: true,
      provider: playwright(),        // 函数调用，不是字符串
      headless: true,
      instances: [{ browser: 'chromium' }],
    },
  },
})
```

```ts
import { page, userEvent } from 'vitest/browser'
import { render } from 'vitest-browser-react'

it('renders', async () => {
  render(<App />)
  await userEvent.fill(page.getByLabelText(/name/i), 'Bob')
  await expect.element(page.getByText('Hello Bob')).toBeVisible()
})
```

差异点：

- `expect.element()` 返回异步断言，必须 `await`。
- 5.x `toHaveTextContent` 改为**严格相等**且不接受正则，部分匹配用 `toMatchTextContent`。
- 定位器默认严格（`exact: true`），宽松匹配设 `browser.locators.exact: false`。
- 浏览器内**无法 `vi.spyOn` 模块导出**（ESM 命名空间密封），用 `vi.mock(path, { spy: true })`。

## 十二、常见坑

1. `vi.mock` 只能顶层调用，5.x 在 `describe`/`it`/函数内调用**直接抛错**；动态场景改 `vi.doMock`。
2. 5.x `clearMocks` 默认 `true`：`beforeAll` 或模块顶层记录的调用会在断言前被清空，需要时显式设 `clearMocks: false`。
3. 忘记 `await` 异步断言：5.x 判失败，报错指向未 await 的 `resolves` / `rejects`。
4. `environment: 'jsdom'` 未装 `jsdom` 会在启动时报缺包。
5. `globals: true` 但 TS 报 `describe` 未定义 → `tsconfig` 缺 `vitest/globals`。
6. 覆盖率只统计被 import 的文件，不放 `include` 会误以为覆盖率高。
7. CI 出现 `it.only` 直接失败，提交前清理。
8. `--no-isolate` 提速明显但共享模块状态，仅适合纯函数项目。
9. 计时器相关用例忘 `vi.useRealTimers()` 会污染同文件后续用例。
10. 配置文件自 5.x 不再向父目录查找，子目录执行需 `--config`。

## 十三、最小可用模板

```ts
// src/test/setup.ts
import '@testing-library/jest-dom/vitest'
import { afterEach, vi } from 'vitest'
import { cleanup } from '@testing-library/react'

afterEach(() => {
  cleanup()
  vi.restoreAllMocks()
})
```

```ts
// src/utils/sum.test.ts
import { expect, it } from 'vitest'
import { sum } from './sum'

it('sums', () => {
  expect(sum(1, 2)).toBe(3)
})
```
