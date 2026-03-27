# MCP

Milady supports the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) for connecting external tools and data sources to your agent. MCP servers are configured under the `mcp` key in `~/.milady/milady.json`.

## Configuration

```json
{
  "mcp": {
    "servers": {
      "my-server": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"],
        "env": {
          "SOME_VAR": "value"
        }
      }
    }
  }
}
```

Each key under `servers` is a server ID. The config accepts:

| Field | Description |
|---|---|
| `command` | Command to launch the MCP server process |
| `args` | Arguments to pass to the command |
| `env` | Optional environment variables for the server process |
| `enabled` | Set `false` to disable without removing the entry |

## How it works

At agent startup, Milady launches each enabled MCP server as a subprocess and connects over stdio. The tools exposed by each server become available to the agent alongside built-in tools.

MCP server processes are managed by the Gateway and restarted automatically if they crash.

## Example: filesystem server

```json
{
  "mcp": {
    "servers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "~/Documents"]
      }
    }
  }
}
```

This exposes read/write access to `~/Documents` to your agent as MCP tools.

## Example: GitHub server

```json
{
  "mcp": {
    "servers": {
      "github": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-github"],
        "env": {
          "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..."
        }
      }
    }
  }
}
```

## Tool allow/deny per MCP server

Use the agent's tools config to restrict which MCP tools are available:

```json
{
  "agents": {
    "defaults": {
      "tools": {
        "mcpAllow": ["filesystem/*", "github/create_issue"],
        "mcpDeny": ["filesystem/write_file"]
      }
    }
  }
}
```

## CLI

There is no dedicated MCP CLI command. MCP servers are managed through the config file. Changes take effect on the next `milady` restart.