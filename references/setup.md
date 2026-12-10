# AgentCard MCP Server Setup

Connect the AgentCard MCP server so your AI agent can manage virtual cards directly.

## Step 1: Install CLI and Create Account

A user does not need the CLI to use AgentCard. A new account is created by the browser sign-in the MCP server opens on first use, and that is the path to prefer. The CLI is the developer tool for building Agentcard into an app; `agent-cards signup` in it asks for a *company* invite, not a user account.

If a user does want to sign in on this machine:

```bash
npm install -g agent-cards
agent-cards signin                                  # opens a browser sign-in
agent-cards signin --email their@email.com          # no browser: emails them a code
agent-cards signin --email their@email.com --code 123456
```

## Step 2: Connect the MCP Server

### Claude Code

```bash
claude mcp add --transport http agent-cards https://mcp.agentcard.sh/mcp
```

(The CLI's old `setup-mcp` shortcut was removed in the 2026-10-27 rewrite. Add the server with the command above.)

**Important**: After adding the MCP server, the user must restart their Claude Code session for the tools to load. Tell them: "Please restart Claude Code (exit and re-enter) so the AgentCard tools load."

### Cursor / Windsurf / Other MCP-compatible agents

Add to the agent's MCP config file (`.cursor/mcp.json`, `.windsurf/mcp.json`, etc.):

```json
{
  "mcpServers": {
    "agent-cards": {
      "url": "https://mcp.agentcard.sh/mcp"
    }
  }
}
```

### Claude.ai (Web)

1. Go to **Settings > Integrations** in Claude.ai
2. Click **Add Integration**
3. Enter the MCP server URL: `https://mcp.agentcard.sh/mcp`
4. OAuth handles authentication automatically

### Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "agent-cards": {
      "url": "https://mcp.agentcard.sh/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

Get the token: `cat ~/.agent-cards/config.json | grep jwt`

## Step 3: Verify

After restarting, call `list_cards`. If it returns a response (even an empty list), the connection is working.

## There Is No CLI Fallback

If the MCP tools aren't loaded yet, wait for the session restart. The `agent-cards` CLI has had no card, balance, transaction or payment-method commands since it was rewritten on 2026-10-27, so there is nothing to fall back to and no command worth guessing. An older global install may still answer one of the removed commands: that is a stale install, not a supported path, and what it reports about a card or a balance should not be trusted.
