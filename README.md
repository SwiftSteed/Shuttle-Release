<div align="center">

# Shuttle

**Use DeepSeek in Codex. One click.**

A lightweight desktop proxy that lets Codex talk to DeepSeek.

[English](./README.md) · [中文](./README.zh-CN.md)

</div>

---

## What is Shuttle?

Codex speaks the OpenAI Responses API. DeepSeek speaks Chat Completions. Shuttle runs a local HTTP server that translates between the two protocols — no Docker, no CLI.

Set your API key, click Start, and Codex works with DeepSeek.

<table>
  <tr>
    <td><img src="screenshot-chat.png" alt="Chat in Codex via DeepSeek" /></td>
    <td><img src="screenshot-tools.png" alt="Tool calls in Codex via DeepSeek" /></td>
  </tr>
</table>

## Download

Get the latest version from the [Releases](https://github.com/SwiftSteed/Shuttle-Release/releases) page.

| Platform | File |
|----------|------|
| macOS (Apple Silicon) | `Shuttle_x.x.x_macos-aarch64.dmg` |
| macOS (Intel) | `Shuttle_x.x.x_macos-x86_64.dmg` |
| Windows | `Shuttle_x.x.x_windows-x86_64.exe` |
| Linux | `Shuttle_x.x.x_linux-x86_64.AppImage` |

## Quick Start

### 1. Configure Shuttle

Launch Shuttle → **Settings**, enter your DeepSeek API Key ([get one here](https://platform.deepseek.com)), click **Save**, then **Start** on the Dashboard.

| Setting | Default |
|---------|---------|
| API Key | *(required)* |
| Port | 5200 |
| Model | deepseek-v4-pro |

### 2. Configure Codex

**Back up first:**

```bash
cp ~/.codex/config.toml ~/.codex/config.toml.backup
```

Edit `~/.codex/config.toml`. Set `model_provider` to `"shuttle"` and add the `[model_providers.shuttle]` section. If you already have other providers configured (e.g. `deepseek`), just leave them — they'll still work alongside Shuttle.

```toml
model_provider = "shuttle"
model = "deepseek-v4-pro"

[model_providers.shuttle]
name = "Shuttle"
base_url = "http://localhost:5200/v1"
wire_api = "responses"
requires_openai_auth = false
```

Fully quit Codex (including the tray icon), then restart.

### 3. Verify

Send a message in Codex. If you get a reply, it works.

## FAQ

**Codex says "Model not found"** — Make sure the `model` in `config.toml` matches the model in Shuttle Settings.

**Codex keeps reconnecting** — Check that Shuttle is running (green dot on Dashboard) and the port matches.

**Can't reach DeepSeek** — Check the Logs page (enable in Settings → Advanced) for error details.

## Privacy

Your API key is stored locally in `~/.shuttle/config.yaml` — a plain file on your own machine, nothing more.

Shuttle listens only on `127.0.0.1`. It never connects to any server other than the API endpoint you configure. No telemetry, no phoning home. Your key never leaves your computer.
