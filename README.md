# Rohlicek-

A workspace for using [Claude Code](https://claude.com/claude-code) with the
[Rohlik.cz](https://www.rohlik.cz) MCP server.

## What's here

| File        | Purpose                                                    |
|-------------|------------------------------------------------------------|
| `.mcp.json` | Project-scoped MCP config that registers the `rohlik-mcp` server |

## Setup

1. Clone the repo and open it in Claude Code:

   ```sh
   git clone https://github.com/Milano89/Rohlicek-.git
   cd Rohlicek-
   claude
   ```

2. When Claude Code asks, approve the project MCP server `rohlik-mcp`.

3. Check that it connected:

   ```sh
   claude mcp list
   ```

The server is configured as:

```json
{
  "mcpServers": {
    "rohlik-mcp": {
      "type": "http",
      "url": "https://mcp.rohlik.cz/mcp"
    }
  }
}
```

To add it manually instead, run:

```sh
claude mcp add --transport http rohlik-mcp https://mcp.rohlik.cz/mcp
```

## Claude Code on the web

Cloud sessions restrict outbound network access. To reach the server, add
`mcp.rohlik.cz` to **Allowed domains** in the environment's network settings
(see [network access](https://code.claude.com/docs/en/cloud-environments#network-access)),
then start a new session.
