# Pi Agent OpenRouter Action

[![Pi Agent](https://img.shields.io/badge/Pi-Agent-ff6b00?style=flat-square&logo=terminal&logoColor=white)](https://pi.dev)
[![OpenRouter](https://img.shields.io/badge/OpenRouter-compatible-6d5efc?style=flat-square)](https://openrouter.ai)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-composite-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/features/actions)

Run [Pi](https://pi.dev) in GitHub Actions using [OpenRouter](https://openrouter.ai/).

[English](README.md) | [繁體中文](README.zh-TW.md)

## Defaults

- Provider: `openrouter`
- Model: `google/gemma-4-26b-a4b-it:free`
- Installed automatically by the action via npm

## Usage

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

## Inputs

| Name | Required | Default | Notes |
|------|----------|---------|-------|
| `api_key` | ✅ | - | API key for the selected provider |
| `prompt` | ✅ | - | Prompt sent to Pi |
| `tools` | ❌ | `''` | Comma-separated allowlist, e.g. `read,bash,edit` |
| `provider` | ❌ | `openrouter` | Pi provider |
| `model` | ❌ | `google/gemma-4-26b-a4b-it:free` | Pi model ID |
| `working_directory` | ❌ | `.` | Working directory |
| `no_session` | ❌ | `true` | Disable session persistence |
| `no_context_files` | ❌ | `false` | Disable AGENTS.md / CLAUDE.md loading |
| `thinking_level` | ❌ | `''` | `off`, `minimal`, `low`, `medium`, `high`, `xhigh` |

## Output

| Name | Description |
|------|-------------|
| `response` | Final Pi response text |

## Notes

- This action installs Pi via npm on each run.
- The action maps `api_key` to the provider-specific env var (OpenRouter by default).
- If you want Pi to use only the default toolset, leave `tools` empty or set it to `All`.

