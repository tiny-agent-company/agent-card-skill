# Agentcard Skill

Let your AI agent buy anything online. This skill teaches an agent how to use the [Agentcard](https://agentcard.com/?utm_source=github&utm_medium=readme&utm_campaign=agent-card-skill) MCP tools: search and buy across millions of online stores, pay with the user's own card saved in the Agentcard Vault, issue one-time and multi-use virtual cards, and track orders. The user approves each purchase with a passkey, Face ID or their voice, or sets a rule ahead of time for the purchases that need no tap.

It works with Claude Code, Cursor, Cline, Windsurf and the other agents listed on [skills.sh](https://skills.sh).

## Install

```bash
npx skills add tiny-agent-company/agent-card-skill
```

Then connect the MCP server, which gives the agent the tools. In Claude Code:

```bash
claude mcp add --transport http agentcard https://mcp.agentcard.sh/mcp
```

In Cursor, Windsurf and other MCP clients, add it to the MCP config file (`.cursor/mcp.json`, `~/.codeium/windsurf/mcp_config.json` and so on):

```json
{
  "mcpServers": {
    "agentcard": {
      "url": "https://mcp.agentcard.sh/mcp"
    }
  }
}
```

Restart the agent session after adding the server, because the tools load when a session starts. The first tool call opens a browser to sign in with OAuth, so there is no key to paste.

## Setup prompt

Paste this into your agent to have it set everything up:

```
Set up Agentcard so this agent can buy things for me.

1. Install the skill: npx skills add tiny-agent-company/agent-card-skill
2. Connect the MCP server: claude mcp add --transport http agentcard https://mcp.agentcard.sh/mcp
   (in another client, add https://mcp.agentcard.sh/mcp to its MCP config instead)
3. Tell me to restart this session so the tools load. Don't call the tools before the restart,
   and don't fall back to curl or raw API calls.

After the restart I'll ask you to run whoami to check the connection.
```

## What's included

`SKILL.md` teaches the agent when and how to use each tool: saving a card in the Vault, buying and checking out with `buy`, issuing single-use and multi-use cards, funding a balance, approvals and support. It also carries the safety rules, such as never showing a card number unless the user asks and confirming before an order is placed or a card is closed.

`references/setup.md` holds the connection steps, which the agent reads when the tools aren't loaded yet.

## What your agent can do

| Capability | Tools |
|-----------|-------|
| Shop and check out | `buy`, `get_instructions`, `buy_list_merchants`, `buy_connect`, `buy_connect_status`, `buy_unlink_merchant`, `surprise_me` |
| Recurring deliveries | `manage_subscription` |
| Save the user's card | `create_card`, `get_wallet_link`, `list_added_cards`, `remove_added_card` |
| Issue and manage cards | `create_card`, `list_cards`, `get_card_balance`, `get_card_details`, `name_card`, `pause_card`, `resume_card`, `update_card_limit`, `close_card`, `recommend_card`, `allow_card_merchant` |
| Card rules | `save_preset`, `list_presets`, `set_card_preset`, `get_card_preset`, `delete_preset` |
| Approvals | `approve_request`, `list_pending_approvals` |
| Fund a balance | `get_balance`, `add_funds`, `start_phone_verification`, `verify_phone`, `redeem_code` |
| Verify identity | `start_kyc`, `get_kyc_status`, `submit_kyc_fields`, `submit_kyc_document`, `check_kyc_document`, `submit_user_info` |
| Spending and rewards | `list_transactions`, `get_rewards`, `redeem_rewards` |
| Account | `whoami`, `get_settings`, `get_plan`, `upgrade_plan`, `list_payment_methods`, `setup_payment_method`, `list_connections`, `revoke_connection`, `link_account` |
| Support | `start_support_chat`, `send_support_message`, `read_support_chat` |

## How it works

The skill is knowledge and the MCP server is the tools, and the agent needs both. The skill is a markdown file loaded into the agent's context that says which tool to call and in what order. The server runs the calls.

```
User: "Buy me a pack of AA batteries"
  ↓
The agent reads SKILL.md and knows the buy workflow
  ↓
The agent calls buy("a pack of AA batteries") through MCP
  ↓
The user approves the total with a passkey, and the order is placed
```

## Links

- [Agentcard](https://agentcard.com/?utm_source=github&utm_medium=readme&utm_campaign=agent-card-skill)
- [Docs](https://docs.agentcard.com/?utm_source=github&utm_medium=readme&utm_campaign=agent-card-skill)
- [MCP server](https://github.com/tiny-agent-company/agentcard-mcp)
- [skills.sh](https://skills.sh)

## License and security

MIT, see [LICENSE](LICENSE). Report a security issue as [SECURITY.md](SECURITY.md) says, or email security@agentcard.com. This repo is a read-only mirror of the skill in the Agentcard monorepo, so a change here is overwritten by the next sync. The published copy is checksummed at `agentcard.sh/.well-known/agent-skills/index.json`.
