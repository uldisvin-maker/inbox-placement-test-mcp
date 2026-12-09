# Installing the Inbox Placement Test MCP server

This is a remote server. Do not clone, build or run anything locally.

Add this entry to the MCP settings:

```json
{
  "mcpServers": {
    "inbox-placement-test": {
      "type": "streamableHttp",
      "url": "https://app.inbox-placement-test.com/api/client/mcp"
    }
  }
}
```

The server uses OAuth. On the first call the client opens a browser window: the user signs in (or creates a free account) at app.inbox-placement-test.com and presses Allow. Do not ask the user for a password.

If the client cannot do remote OAuth, use the bridge instead:

```json
{
  "mcpServers": {
    "inbox-placement-test": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://app.inbox-placement-test.com/api/client/mcp"]
    }
  }
}
```

To check it works, call `check_domain` with any domain, for example `{"domain": "example.com"}`.
