<div align="center">

# Shuttle

**在 Codex 中使用 DeepSeek，一键启动。**

一个轻量级桌面代理，让 Codex 与 DeepSeek 无缝对话。

[English](./README.md) · [中文](./README.zh-CN.md)

</div>

---

## Shuttle 是什么？

Codex 使用 Responses API，DeepSeek 使用 Chat Completions。Shuttle 在本地启动 HTTP 服务，实时翻译两种协议——无需 Docker，无需命令行。

填入 API Key，点击启动，Codex 就能用 DeepSeek。

<table>
  <tr>
    <td><img src="screenshot-chat.png" alt="在 Codex 中通过 DeepSeek 对话" /></td>
    <td><img src="screenshot-tools.png" alt="在 Codex 中通过 DeepSeek 使用工具" /></td>
  </tr>
</table>

## 下载

从 [Releases](https://github.com/SwiftSteed/Shuttle-Release/releases) 页面获取最新版本。

| 平台 | 文件 |
|------|------|
| macOS (Apple Silicon) | `Shuttle_x.x.x_macos-aarch64.dmg` |
| macOS (Intel) | `Shuttle_x.x.x_macos-x86_64.dmg` |
| Windows | `Shuttle_x.x.x_windows-x86_64.exe` |
| Linux | `Shuttle_x.x.x_linux-x86_64.AppImage` |

## 快速开始

### 1. 配置 Shuttle

启动 Shuttle → **设置**，填入 DeepSeek API Key（[在此获取](https://platform.deepseek.com)），点击**保存**，回到**控制台**点击**启动服务**。

| 配置项 | 默认值 |
|--------|--------|
| API Key | *（必填）* |
| 端口号 | 5200 |
| 模型 | deepseek-v4-pro |

### 2. 配置 Codex

**先备份现有配置：**

```bash
cp ~/.codex/config.toml ~/.codex/config.toml.backup
```

编辑 `~/.codex/config.toml`，将 `model_provider` 改为 `"shuttle"`，并添加 `[model_providers.shuttle]` 部分。如果文件中已有其他 provider（如 `deepseek`），保留即可，不会影响使用。

```toml
model_provider = "shuttle"
model = "deepseek-v4-pro"

[model_providers.shuttle]
name = "Shuttle"
base_url = "http://localhost:5200/v1"
wire_api = "responses"
requires_openai_auth = false
```

**完全退出** Codex（包括系统托盘），再重新启动。

### 3. 验证

在 Codex 中发一条消息，收到回复即配置成功。

## 常见问题

**Codex 提示 "Model not found"** — 确认 `config.toml` 中的 `model` 与 Shuttle 设置中的模型名一致。

**Codex 一直重连** — 确认 Shuttle 控制台显示绿色运行状态，端口号一致。

**无法连接 DeepSeek** — 在设置 → 高级中开启日志页面，查看错误详情。

## 隐私

你的 API Key 存储在 `~/.shuttle/config.yaml` — 只是本机上一份普通文件，没有其他任何地方。

Shuttle 只监听 `127.0.0.1`，除了你配置的 API 地址之外，不会连接任何其他服务器。无遥测，不回传。你的密钥永远不会离开你的电脑。
