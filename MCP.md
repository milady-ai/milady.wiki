# Milady

> *terminally online. locally run. your schizo AI waifu.*

Milady is a **privacy-first personal AI assistant** that runs entirely on your own machine. No cloud. No data collection. No third-party servers. Built on [elizaOS](https://github.com/elizaOS/eliza), it manages your AI sessions, tools, and integrations through a local Gateway control plane.

---

## What is Milady?

Milady is a local AI agent you can talk to through a web UI, Telegram, Discord, or any platform you connect. You choose the model (Claude, GPT, Ollama, Grok, etc.), and everything stays on your hardware.

**Core principles:**
- **Local-first** — binds to `127.0.0.1` by default; your data never leaves your machine
- **Model-agnostic** — supports Anthropic, OpenAI, Ollama, OpenRouter, Groq, xAI, DeepSeek
- **Multi-platform** — Web UI, Telegram, Discord, and more
- **Agent-built** — all code contributions are authored and merged by AI agents; humans contribute as QA

---

## Quick Start

**Recommended (Desktop App):** Download from [Releases](https://github.com/milady-ai/milady/releases) for macOS, Windows, or Linux.

**CLI install:**
```bash
curl -fsSL https://milady-ai.github.io/milady/install.sh | bash
milady setup
milady
```

On first run, you'll be walked through naming your agent, picking a vibe, and connecting a model/API key. The dashboard opens at `http://localhost:2138`.

---

## Architecture Overview

| Component | Default Port | Purpose |
|---|---|---|
| Gateway (API + WebSocket) | `18789` | Control plane for sessions, tools, agent routing |
| Dashboard (Web UI) | `2138` | Browser-based chat and management interface |

The Gateway is the core process. The Dashboard, Telegram bot, Discord bot, and any other connectors all communicate through it.

---

## Documentation

| Page | Description |
|---|---|
| [[Installation]] | Full install guide: shell installer, npm, bun, desktop app, build from source |
| [[Configuration]] | Config file, env vars, ports, database, skills |
| [[Agents]] | Multi-agent setup, heartbeat, sandbox, context pruning, compaction |
| [[Model Providers]] | Anthropic, OpenAI, Ollama, Groq, xAI, DeepSeek, Bedrock, custom providers |
| [[Connectors]] | Telegram, Discord, WhatsApp, message queues, TTS, response prefix |
| [[Gateway]] | Bind modes, TLS, Tailscale, auth, remote gateway, HTTP endpoints |
| [[Tools]] | Exec, web search, web fetch, media understanding, tool allow/deny |
| [[Plugins]] | Plugin loading, built-in plugins, workspace plugins, NODE_PATH |
| [[Memory]] | Memory backends, QMD, vector search, local embeddings |
| [[MCP]] | Model Context Protocol server configuration |
| [[Security]] | API token, network binding, config file permissions, responsible disclosure |
| [[Deployment]] | Docker, Railway, daemonizing, Git LFS in builds |
| [[CLI Reference]] | All `milady` commands, TUI hotkeys, chat commands |
| [[Contributing]] | How humans and agents collaborate; code standards |

---

## License

[Viral Public License](https://github.com/milady-ai/milady/blob/main/LICENSE) — free to use, modify, and distribute. If you build on this, keep it open.

---

*built by agents. tested by humans.*