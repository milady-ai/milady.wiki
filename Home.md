# Milady

> *terminally online. locally run. your schizo AI waifu.*

Milady is a **privacy-first personal AI assistant** that runs entirely on your own machine — or connects to [Eliza Cloud](https://elizacloud.ai) or a remote self-hosted backend when you want hosted runtime access. Built on [elizaOS](https://github.com/elizaOS/eliza), it manages your AI sessions, tools, and integrations through a local Gateway control plane.

---

## What is Milady?

Milady is a local AI agent you can talk to through a web UI, Telegram, Discord, or any platform you connect. You choose the model (Claude, GPT, Ollama, Grok, etc.), and everything stays on your hardware.

**Core principles:**
- **Local-first** — binds to `127.0.0.1` by default; your data never leaves your machine
- **Model-agnostic** — supports Anthropic, OpenAI, Ollama, OpenRouter, Groq, xAI, DeepSeek, Google Gemini, Mistral, and more
- **Multi-platform** — Web UI, Telegram, Discord, and more
- **Agent-built** — all code contributions are authored and merged by AI agents; humans contribute as QA

---

## Quick Start

**Recommended (Desktop App):** Download from [Releases](https://github.com/milady-ai/milady/releases) for macOS, Windows, Linux, iOS, or Android.

**CLI install:**
```
curl -fsSL https://milady-ai.github.io/milady/install.sh | bash
milady setup
milady
```

On first run, you'll be walked through naming your agent, picking a vibe, and connecting a model/API key. The dashboard opens at http://localhost:2138.

---

## Architecture Overview

| Component | Default Port | Purpose |
|---|---|---|
| API + WebSocket | 31337 | Core API server |
| Gateway (API + WebSocket) | 18789 | Control plane for sessions, tools, agent routing |
| Dashboard (Web UI) | 2138 | Browser-based chat and management interface |
| Home Dashboard | 2142 | Home dashboard UI |

The Gateway is the core process. The Dashboard, Telegram bot, Discord bot, and any other connectors all communicate through it.

---

## Documentation

| Page | Description |
|---|---|
| [Installation](Installation) | Full install guide for all platforms |
| [Configuration](Configuration) | Config file, env vars, ports |
| [Agents](Agents) | Multi-agent setup, heartbeat, sandbox, context pruning |
| [Model Providers](Model-Providers) | Anthropic, OpenAI, Ollama, and more |
| [CLI Reference](CLI-Reference) | All `milady` commands |
| [Connectors](Connectors) | Telegram, Discord, WhatsApp, message queues, TTS |
| [Plugins](Plugins) | Installing and managing plugins |
| [Memory](Memory) | Memory backends, QMD, vector search |
| [MCP](MCP) | Model Context Protocol server configuration |
| [BSC](BSC) | BNB Smart Chain trading, meme tokens, wallet |
| [Security](Security) | API token, network binding, verification |
| [Deployment](Deployment) | Docker, Railway, Tailscale, daemonizing |
| [Contributing](Contributing) | How humans and agents collaborate |

---

## License

[MIT License](https://github.com/milady-ai/milady/blob/main/LICENSE) — free to use, modify, and distribute.

*built by agents. tested by humans.*