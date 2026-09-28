---
title: OpenCodeReview
type: tool
created: 2026-09-18
updated: 2026-09-18
tags:
  - tool
  - code-review
  - ai
  - alibaba
---

# OpenCodeReview
- GitHub: [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
- 官网: [open-codereview.ai](https://open-codereview.ai)
- 前置：Git >= 2.41

---

## 安装

```bash
npm install -g @alibaba-group/open-code-review
```

---

## 配置模型

### 交互式

```bash
ocr config provider    # 选供应商、填 API Key
ocr config model       # 选模型
ocr llm test           # 验证连通性
```

### 非交互式（CI / 无 TUI 环境）

```bash
ocr config set provider      anthropic
ocr config set model         claude-opus-4-6
ocr config set providers.anthropic.api_key sk-ant-xxxxxxxxxx
```

### 内置供应商

选完只需填 API Key，Base URL 和协议已预设：

| 名称 | 协议 | Base URL | 环境变量 |
|---|---|---|---|
| `anthropic` | anthropic | `https://api.anthropic.com` | `ANTHROPIC_API_KEY` |
| `openai` | openai | `https://api.openai.com/v1` | `OPENAI_API_KEY` |
| `openai-responses` | openai-responses | `https://api.openai.com/v1` | `OPENAI_RESPONSES_API_KEY` |
| `gemini` | openai | `https://generativelanguage.googleapis.com/v1beta/openai` | `GEMINI_API_KEY` |
| `dashscope` | openai | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `DASHSCOPE_API_KEY` |
| `deepseek` | openai | `https://api.deepseek.com` | `DEEPSEEK_API_KEY` |
| `kimi` | openai | `https://api.moonshot.cn/v1` | `MOONSHOT_API_KEY` |
| `bedrock` | anthropic-bedrock | 由 `aws_region` 决定 | AWS 凭证链 |

完整列表见 [配置文档](https://open-codereview.ai/docs/configuration)。

### 自定义供应商

不在上面列表里的都算自定义，至少要设 `url` 和 `protocol`：

```bash
ocr config set provider                             my-gateway
ocr config set custom_providers.my-gateway.url      https://gateway.internal.com/v1
ocr config set custom_providers.my-gateway.protocol openai
ocr config set custom_providers.my-gateway.model    llama-3-70b
ocr config set custom_providers.my-gateway.api_key  "$MY_API_KEY"
```

`protocol` 支持：`anthropic`、`openai`、`openai-responses`、`anthropic-bedrock`。

### Ollama 本地模型

```bash
ocr config set provider                          ollama
ocr config set custom_providers.ollama.url       http://127.0.0.1:11434/v1
ocr config set custom_providers.ollama.protocol  openai
ocr config set custom_providers.ollama.model     qwen3:32b
ocr config set custom_providers.ollama.api_key   ollama
```

模型本身要支持原生 tool calling，详见 [FAQ](https://open-codereview.ai/docs/faq)。

### 覆盖内置供应商的 Base URL

```bash
ocr config set providers.anthropic.url https://gateway.internal:8000/v1
```

设了就用你设的，没设就用预设默认值。

### API Key 从命令获取
不存明文 Key，改从密钥管理器运行时拉取：

```bash
ocr config set providers.anthropic.api_key_cmd "op read op://dev/anthropic/api-key"

# macOS Keychain
ocr config set providers.anthropic.api_key_cmd \
  "security find-generic-password -s ocr-anthropic -w"
```

优先级：静态 `api_key` > `api_key_cmd` > 环境变量。

### 超时

默认 300 秒。调大：

```bash
ocr config set providers.ollama.timeout_sec 900
```

或环境变量 `OCR_LLM_TIMEOUT`（整数秒）覆盖所有。

### 其他配置项

```bash
# 审查语言
ocr config set language 中文

# 审查轮数：low=1, medium=2(默认), high=3
ocr config set effort high

# 单次 prompt token 上限
ocr config set max_tokens 400000

# 重试的 HTTP 状态码
ocr config set llm.retry_codes 403,400
```

---

## 审查命令

### `ocr review` — 审 diff

```bash
# 工作区模式（默认）：审所有暂存 + 未暂存 + 未跟踪的改动
ocr review

# 分支范围：feature-branch 相对于 main 的改动
ocr review --from main --to feature-branch

# 单个 commit
ocr review --commit abc123
ocr review -c abc123

# 恢复中断的审查
ocr session list
ocr review --from main --to feature-branch --resume <session-id>

# 输出到文件
ocr review --format json --output result.json

# 预览哪些文件会被审（不调 LLM）
ocr review --preview

# 单次临时换模型
ocr review --provider anthropic --model claude-opus-4-6

# 注入业务上下文
ocr review --background "This PR adds payment processing"
ocr review -B ./docs/requirements.md

# 自定义规则文件（绕过项目和全局层）
ocr review --rule ./.review-rules.json
```

### `ocr scan` — 扫整个文件

不看 diff，直接审文件内容，适合审计不熟悉的代码库：

```bash
ocr scan                        # 扫整个仓库
ocr scan --path internal/agent  # 扫指定目录或文件
ocr scan --resume <session-id>
```

### `ocr rules` — 调试规则

```bash
ocr rules check src/main/java/com/example/UserService.java
# 输出：匹配到哪层、哪个 pattern、规则内容
```

### `ocr session` — 管理会话

```bash
ocr session list                        # 列出所有会话
ocr session show <id>                   # 看某个会话详情
ocr session comments <id>               # 看审查意见
ocr session compare <before> <after>    # 比较两次审查
```

### `ocr viewer` — 浏览器查看

```bash
ocr viewer    # 启动 localhost:5483
```

---

## 规则配置

### 四层优先级

每审一个文件，按顺序找规则，先匹配到的赢：

| 优先级 | 来源 | 路径 | 说明 |
|---|---|---|---|
| 1（最高） | `--rule` 参数 | 用户指定 | CLI 覆盖，总是赢 |
| 2 | 项目配置 | `<repoDir>/.opencodereview/rule.json` | 可以提交到仓库 |
| 3 | 全局配置 | `~/.opencodereview/rule.json` | 个人偏好，所有仓库生效 |
| 4（最低） | 内置默认 | `system_rules.json` | 随二进制分发，覆盖常见语言 |

某一层的文件不存在就跳过，不报错。

### 规则文件格式

```json
{
  "include": ["src/**/*.{ts,tsx}", "src/**/*.go"],
  "exclude": ["**/*.test.ts", "**/generated/**"],
  "rules": [
    {
      "path": "src/api/**/*.go",
      "rule": "All exported handlers must validate request bodies before use."
    },
    {
      "path": "**/*mapper*.xml",
      "rule": "Check SQL for injection risks, parameter errors, and missing closing tags."
    }
  ]
}
```

- `include` — 选填。绕过内置测试文件排除。不是白名单。
- `exclude` — 选填。这些文件不审，优先级比 `include` 高。
- `rules` — `{path, rule}` 数组，按声明顺序匹配，第一个 glob 命中的赢。

glob：`*` 匹配除 `/` 外任意字符，`**` 跨目录，`{a,b}` 花括号展开。不区分大小写。

### 文件过滤

六道关：二进制 → 密钥路径保护 → 用户 exclude → 用户 include → 不支持的扩展名 → 内置测试排除。过了才送 LLM。

要审测试文件，加到 `include` 里。

### 自定义规则示例

```bash
# 项目级，存到 .opencodereview/rule.json，提交到仓库
# 单个 PR 临时覆盖
ocr review --rule ./.review-rules-only-for-this-pr.json

# 全局个人偏好，放 ~/.opencodereview/rule.json
```

内置规则覆盖几十种语言/文件类型，完整列表见 [review-rules](https://open-codereview.ai/docs/review-rules)。

---

## 输出格式

| 格式 | 命令 | 说明 |
|---|---|---|
| text（默认） | `ocr review` | 人类可读，带颜色 |
| json | `--format json` | 结构化，可管道处理 |
| sarif | `--format sarif` | GitHub Code Scanning 兼容 |

```bash
# JSON 输出到文件，同时终端看进度
ocr review --format json > result.json

# 纯静默模式（CI 用）
ocr review --format json --audience agent

# 管道到其他工具
ocr review --commit HEAD | gh issue comment 123 --body-file -
```

---

## 委托模式

不用配 API Key，让编程 Agent（Cursor、Claude Code 等）用自身 LLM 审：

```bash
ocr delegate preview                    # 预览选了哪些文件和规则
ocr delegate rule src/main.go src/handler.go  # 输出规则给 Agent 用
```
