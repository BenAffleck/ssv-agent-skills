# SSV Agent Skills

Agent skills for SSV Network DAO governance.

## Skills

| Skill | Description |
| ------- | ------------- |
| `ssv-snapshot` | Query live governance proposals and votes from Snapshot.org via a local MCP |
| `ssv-discord-announcements` | Generate Discord announcements from proposal URLs |
| `ssv-forum-announcements` | Generate Forum vote announcements from proposal URLs |

## Getting Started

### ssv-snapshot

The skill requires a local `mcp-graphql` instance to be registered.

**Claude Code:**

`.claude.json`

```json
"mcpServers": {
    "mcp-snapshot-graphql": {
        "type": "stdio",
        "command": "cmd",
        "args": [
        "/c",
        "npx",
        "-y",
        "mcp-graphql"
        ],
        "env": {
        "ENDPOINT": "https://hub.snapshot.org/graphql"
        }
    }
}
```

**Claude Desktop:**

On Windows, add the following to `%USERPROFILE%\AppData\Roaming\Claude\claude_desktop_config.json` or use `claude mcp add --transport stdio mcp-snapshot-graphql -- cmd /c npx -y @mcp-graphql`. Note that a bug in the `claude mcp add` command prevents adding the ENDPOINT variable, which needs to be added manually.

```json
"mcpServers": {
    "mcp-snapshot-graphql": {
        "command": "npx",
        "args": [
        "mcp-graphql"
        ],
        "env": {
        "ENDPOINT": "https://hub.snapshot.org/graphql"
        }
    }
}
```