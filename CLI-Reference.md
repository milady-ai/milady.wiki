# CLI Reference

All commands are run via the `milady` binary. Multiple aliases are registered: `milady`, `milady.ai`, `milady-ai`, `miladyai`, `milaidy`.

---

## Starting and running

| Command | Description |
|---|---|
| `milady` | Start the agent runtime (default) |
| `milady start` | Same as above |
| `milady start --headless` | Start without opening a browser popup |
| `milady start --verbose` | Start with log level set to info |
| `milady start --debug` | Start with log level set to debug |

### Custom ports

```bash
MILADY_GATEWAY_PORT=19000 MILADY_PORT=3000 milady start
```

---

## Setup and config

| Command | Description |
|---|---|
| `milady setup` | First-time setup or workspace refresh after update |
| `milady configure` | Interactive config wizard |
| `milady config get <key>` | Read a single config value |
| `milady config set <key> <value>` | Write a single config value |

---

## Dashboard

| Command | Description |
|---|---|
| `milady dashboard` | Open the web UI in your browser |
| `milady dashboard --port 3000` | Open on a custom port |

---

## Models

| Command | Description |
|---|---|
| `milady models` | List configured model providers |
| `milady models add` | Add a new provider interactively |
| `milady models test` | Test whether your API keys are working |

---

## Plugins

| Command | Description |
|---|---|
| `milady plugins list` | List installed plugins |
| `milady plugins add <name>` | Install a plugin |
| `milady plugins remove <name>` | Remove a plugin |

---

## Diagnostics

| Command | Description |
|---|---|
| `milady doctor` | Diagnose common issues |
| `milady --version` | Print the installed version |
| `milady --help` | Show help text |

---

## Database

| Command | Description |
|---|---|
| `milady db reset` | Reset the local database |

---

## TUI

| Command | Description |
|---|---|
| `milady tui` | Launch the terminal UI directly |

---

## TUI hotkeys (when running)

| Key | Action |
|---|---|
| q | Quit gracefully |
| r | Restart gateway |
| d | Open dashboard in browser |
| l | Toggle log view |
| c | Compact/clear activity |
| ? | Show help |
| Up/Down | Scroll activity |

---

## Chat commands (in any session)

These commands are typed in the chat interface and work across all connectors (web, Telegram, Discord, etc.):

| Command | Description |
|---|---|
| `/status` | Show session status, token count, and cost |
| `/new` or `/reset` | Clear memory and start a fresh session |
| `/compact` | Compress context (the agent summarizes the conversation) |
| `/think <level>` | Set reasoning level: off, minimal, low, medium, high, max |
| `/verbose on|off` | Toggle verbose responses |
| `/usage off|tokens|full` | Control per-message token display |
| `/model <id>` | Switch model mid-session |
| `/restart` | Restart the gateway |
| `/help` | List available commands |

---

## Headless and daemon mode

Run without the TUI:

```bash
milady start --headless
```

Logs go to `~/.milady/logs/`. Use your preferred process manager (systemd, pm2, launchd, etc.) to daemonize.

---

## Profiles

The CLI supports named profiles set via `--profile <name>` or the `MILADY_PROFILE` env var. Profiles apply predefined env overrides. The built-in `dev` profile sets development defaults.

```bash
MILADY_PROFILE=dev milady start
```
