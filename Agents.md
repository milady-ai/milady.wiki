# Agents

Milady supports multiple named agents running under a single Gateway. Agent configuration lives under `agents` in `~/.milady/milady.json`. The schema is defined in `src/config/types.agents.ts` and `src/config/types.agent-defaults.ts`.

---

## Structure

```json
{
  "agents": {
    "defaults": { },
    "list": [
      { "id": "main", "default": true, "name": "mila" },
      { "id": "helper", "name": "helper-agent" }
    ]
  }
}
```

`defaults` applies to all agents. Per-agent entries in `list` override defaults for that agent.

---

## AgentConfig fields

| Field | Description |
|---|---|
| `id` | Unique agent identifier |
| `default` | If true, handles unrouted messages |
| `name` | Display name |
| `model` | Model string (e.g. "anthropic/claude-opus-4-5") or object with `primary` and `fallbacks` |
| `workspace` | Agent working directory |
| `skills` | Allowlist of skill names (omit = all; empty = none) |
| `identity` | elizaOS IdentityConfig |
| `bio` | Bio lines (set from vibe preset during onboarding) |
| `system` | System prompt |
| `style` | Communication style rules: `all`, `chat`, `post` |
| `adjectives` | Personality adjectives |
| `topics` | Topics the agent engages with |
| `tools` | Per-agent tool policy (AgentToolsConfig) |
| `sandbox` | Sandbox isolation settings |
| `subagents` | Sub-agent spawning policy |
| `cloud` | Cloud deployment metadata |

---

## AgentDefaultsConfig (applies to all agents)

| Field | Description |
|---|---|
| `model` | Default model list (primary + fallbacks) |
| `workspace` | Default working directory |
| `adminEntityId` | Stable owner/admin entity ID for trust policies |
| `thinkingDefault` | Default thinking level: off, minimal, low, medium, high, xhigh |
| `verboseDefault` | Default verbose level: off, on, full |
| `elevatedDefault` | Default elevated mode: off, on, ask, full |
| `blockStreamingDefault` | Block streaming: off, on |
| `contextTokens` | Optional context window cap |
| `maxConcurrent` | Max concurrent agent runs (default: 1) |
| `timeoutSeconds` | Per-run timeout |
| `typingMode` | Typing indicator: never, instant, thinking, message |
| `userTimezone` | IANA timezone (used in system prompt) |
| `timeFormat` | Time format: auto, 12, 24 |
| `envelopeTimestamp` | Include timestamps in envelopes: on/off |
| `skipBootstrap` | Skip BOOTSTRAP.md creation |
| `enableBootstrapProviders` | Enable bootstrap providers (default: true) |

---

## Heartbeat

Periodic background runs on a schedule:

```json
{
  "agents": {
    "defaults": {
      "heartbeat": {
        "every": "30m",
        "target": "last",
        "activeHours": {
          "start": "09:00",
          "end": "22:00",
          "timezone": "user"
        }
      }
    }
  }
}
```

| Field | Description |
|---|---|
| `every` | Interval (duration string, default unit: minutes) |
| `target` | Delivery target: "last", "none", or a channel ID |
| `to` | Delivery override (E.164 for WhatsApp, chat ID for Telegram) |
| `session` | Session key for heartbeat runs |
| `prompt` | Override the heartbeat prompt |
| `activeHours` | Optional time window (start/end HH:MM, timezone) |
| `model` | Model override for heartbeat runs |
| `includeReasoning` | Deliver reasoning payload as a separate message |

---

## Context pruning

Prune old tool results from context to reduce token usage:

```json
{
  "agents": {
    "defaults": {
      "contextPruning": {
        "mode": "cache-ttl",
        "ttl": "30m",
        "keepLastAssistants": 3
      }
    }
  }
}
```

---

## Compaction

Control context compaction (summarization when context fills):

```json
{
  "agents": {
    "defaults": {
      "compaction": {
        "mode": "safeguard",
        "maxHistoryShare": 0.5,
        "memoryFlush": { "enabled": true }
      }
    }
  }
}
```

---

## Sandbox

Isolate sessions in Docker containers:

```json
{
  "agents": {
    "defaults": {
      "sandbox": {
        "mode": "non-main",
        "workspaceAccess": "rw",
        "scope": "session",
        "docker": {
          "image": "node:22-bookworm",
          "memory": "512m",
          "network": "none"
        }
      }
    }
  }
}
```

Sandbox `mode`: "off", "non-main" (sandbox non-main sessions only), "all".
Workspace access: "none", "ro" (read-only), "rw" (read/write).
Scope: "session", "agent", "shared".

---

## Sub-agents

```json
{
  "agents": {
    "defaults": {
      "subagents": {
        "maxConcurrent": 2,
        "archiveAfterMinutes": 60,
        "model": "anthropic/claude-haiku-3-5",
        "thinking": "low"
      }
    }
  }
}
```

---

## CLI backend (text-only fallback)

```json
{
  "agents": {
    "defaults": {
      "cliBackends": {
        "claude": {
          "command": "claude",
          "output": "json",
          "sessionArg": "--resume",
          "modelArg": "--model"
        }
      }
    }
  }
}
```

---

## Agent bindings

Route messages from a specific channel/peer to a specific agent — see [[Connectors]].