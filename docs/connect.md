# Connect an AI app

Server URL: `https://app.iclasser.com/api/mcp/courses`

The first time an app connects, iClasser opens in your browser. Sign in, check the app's name and account, then choose **Allow**. Menus differ between versions of these apps, so check the app's own help if a step doesn't match.

## Claude, ChatGPT and Grok

Add a custom connector in the app's connector settings and paste the server URL. In Grok, open [grok.com/connectors](https://grok.com/connectors), choose **New Connector**, then **Custom**.

## Claude Code

```bash
claude mcp add --transport http iclasser https://app.iclasser.com/api/mcp/courses
```

Then run `/mcp` in Claude Code and sign in.

## Cursor

`~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "iclasser": { "url": "https://app.iclasser.com/api/mcp/courses" }
  }
}
```

## VS Code

`.vscode/mcp.json`

```json
{
  "servers": {
    "iclasser": { "type": "http", "url": "https://app.iclasser.com/api/mcp/courses" }
  }
}
```

## Apps that can't sign in

Create a personal key in [iClasser Settings](https://app.iclasser.com/d/settings), under **AI apps (MCP)**. That page also shows the setup for several apps. The key is sent as a header:

```
Authorization: Bearer YOUR_KEY
```

Treat the key like a password. Don't put it in a file you share or commit.

## For developers

- Transport: streamable HTTP, JSON responses
- Discovery: `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server` on `app.iclasser.com`
- OAuth 2.1 authorization code flow with PKCE (`S256`), scope `courses`
- Dynamic client registration for public clients (no client secret)
- Access tokens last one hour. Refresh tokens last 90 days and are replaced each time they are used.
