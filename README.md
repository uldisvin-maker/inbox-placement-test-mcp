<p align="center"><img src="logo.png" width="96" alt="Inbox Placement Test"></p>

# Inbox Placement Test: MCP server

Find out why your email lands in spam, from inside Claude, Cursor, Cline or any MCP client.

This is a **remote MCP server**: nothing to install or host. Your AI assistant starts a live deliverability test and tells you where to send a message. Then it reads the report: the real folder at Gmail and Outlook, the provider's own SPF/DKIM/DMARC verdict, blocklists and content. It walks you through the fixes, biggest impact first.

- **Server URL:** `https://app.inbox-placement-test.com/api/client/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 (dynamic client registration + PKCE). Sign in and press Allow, no key to copy. An API key in the `Authorization: Bearer` header also works.
- **Price:** free account, free limits
- **Registry:** `com.inbox-placement-test/deliverability` in the [official MCP Registry](https://registry.modelcontextprotocol.io/)
- **Docs:** https://inbox-placement-test.com/docs/api/

## Tools

| Tool | What it does |
|---|---|
| `start_test` | Starts a live inbox placement test and returns the code and the seed addresses to send to |
| `get_test` | Result of a test: inbox or spam at each provider, authentication, blocklists, content, fixes in order |
| `list_tests` | Your recent tests |
| `check_domain` | SPF, DKIM, DMARC, MX, BIMI and blocklists for a sending domain |
| `audit_message` | Audits a message you received (raw source) |
| `explain_headers` | Explains message headers: who sent it, which checks passed, where it was delayed |
| `explain_smtp_error` | Explains an SMTP bounce or error code and how to fix it |
| `check_template` | Checks a newsletter HTML template for spam triggers and broken markup |
| `verify_emails` | Checks whether addresses can receive mail |
| `account_status` | Your plan and remaining limits |

Every tool has a title and `readOnlyHint`/`destructiveHint` annotations. Only `start_test` creates anything, and nothing deletes data.

## Connect

### Claude (claude.ai, desktop, mobile)

1. Settings → Connectors → **Add custom connector**
2. URL: `https://app.inbox-placement-test.com/api/client/mcp`
3. **Connect** → sign in or create a free account → **Allow**

### Claude Code

```bash
claude mcp add --transport http inbox-placement-test https://app.inbox-placement-test.com/api/client/mcp
```

Then run `/mcp` inside Claude Code and choose **Authenticate**.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "inbox-placement-test": {
      "url": "https://app.inbox-placement-test.com/api/client/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

`.vscode/mcp.json`:

```json
{
  "servers": {
    "inbox-placement-test": {
      "type": "http",
      "url": "https://app.inbox-placement-test.com/api/client/mcp"
    }
  }
}
```

### Cline

MCP Servers → Remote Servers → name `inbox-placement-test`, URL `https://app.inbox-placement-test.com/api/client/mcp`. Or in `cline_mcp_settings.json`:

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

### Clients without remote OAuth (Windsurf, older clients)

Use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) as a local bridge:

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

### With an API key instead of OAuth

Create a key in your account (Claude, API and webhooks) and send it as a header:

```json
{
  "mcpServers": {
    "inbox-placement-test": {
      "type": "http",
      "url": "https://app.inbox-placement-test.com/api/client/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

## Things to ask

- "Why does my newsletter go to spam at Gmail? Test it."
- "Check the DNS of mydomain.com for email: SPF, DKIM, DMARC."
- "Here is a bounce I got: `550 5.7.26 ...`. What does it mean and how do I fix it?"
- "Here are the headers of a message that went to junk in Outlook: why?"

## Privacy

The server only sees your own account. Test messages are kept 2 days; reports of a signed-in user are kept 30 days. Nothing is sold or shared. Connected apps can be disconnected at any time in your account.

- Privacy policy: https://inbox-placement-test.com/privacy/
- Terms: https://inbox-placement-test.com/terms/
- Support: editor@inbox-placement-test.com

## About this repository

The service runs at inbox-placement-test.com; this repository holds its MCP listing: connection instructions, the registry entry (`server.json`) and the logo. Issues and questions are welcome here.
