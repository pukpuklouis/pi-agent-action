# Pi Agent OpenRouter Action

[![Pi Agent](https://img.shields.io/badge/Pi-Agent-ff6b00?style=flat-square&logo=terminal&logoColor=white)](https://pi.dev)
[![OpenRouter](https://img.shields.io/badge/OpenRouter-compatible-6d5efc?style=flat-square)](https://openrouter.ai)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-composite-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/features/actions)

在 GitHub Actions 中使用 [OpenRouter](https://openrouter.ai/) 執行 [Pi](https://pi.dev)。

[English](README.md) | [繁體中文](README.zh-TW.md)

## 預設值

- 提供者: `openrouter`
- 模型: `google/gemma-4-26b-a4b-it:free`
- 由 action 透過 npm 自動安裝 Pi

## 使用方式

```yaml
name: AI Review
on: [pull_request]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Pi Review
        uses: pukpuklouis/pi-agent-action@v1
        with:
          api_key: ${{ secrets.OPENROUTER_API_KEY }}
          prompt: 'Review this PR for bugs, security issues, and code quality.'
          tools: 'read,bash'
```

## 輸入

| 名稱 | 必填 | 預設值 | 說明 |
|------|------|--------|------|
| `api_key` | ✅ | - | 所選 provider 的 API 金鑰 |
| `prompt` | ✅ | - | 傳給 Pi 的提示詞 |
| `tools` | ❌ | `''` | 以逗號分隔的工具白名單，例如 `read,bash,edit` |
| `provider` | ❌ | `openrouter` | Pi 提供者 |
| `model` | ❌ | `google/gemma-4-26b-a4b-it:free` | Pi 模型 ID |
| `working_directory` | ❌ | `.` | 工作目錄 |
| `no_session` | ❌ | `true` | 停用 session 持久化 |
| `no_context_files` | ❌ | `false` | 停用 AGENTS.md / CLAUDE.md 載入 |
| `thinking_level` | ❌ | `''` | `off`, `minimal`, `low`, `medium`, `high`, `xhigh` |

## 輸出

| 名稱 | 說明 |
|------|------|
| `response` | Pi 的最終回應文字 |

## 注意事項

- 此 action 會在每次執行時透過 npm 安裝 Pi。
- 這個 action 會把 `api_key` 對應到該 provider 的環境變數（預設為 OpenRouter）。
- 如果你只想使用 Pi 的預設工具組，請把 `tools` 留空或設為 `All`。

