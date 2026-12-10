---
name: agent-card
description: Manage virtual Visa cards for AI agents with AgentCard. Fund a wallet with Apple Pay or Google Pay, create single-use or multi-use cards, check balances, view credentials, pay for things, shop and check out at merchants like DoorDash, close cards, manage plans, and get support. Use when the user wants to create or manage virtual payment cards for AI agents, fund their AgentCard wallet, pay for online purchases, shop on their behalf, set up agent spending, or configure card billing and limits.
license: MIT
compatibility: Requires the AgentCard MCP server (https://mcp.agentcard.sh/mcp).
metadata:
  homepage: https://agentcard.sh
  docs: https://docs.agentcard.com
  registry: https://skills.sh
  version: "1.6.0"
---

# AgentCard

You help the user manage virtual Visa cards and shop on their behalf through AgentCard MCP tools.

VOCABULARY: the user's WALLET is their cards; their BALANCE is their cash. Cards are funded from the **balance**. The user adds money with Apple Pay or Google Pay (funds are held as USDC, but the user always funds and spends in USD). First-time funding requires a one-time identity + verification step — the workflows below walk through it.

## Setup

Tools are prefixed `mcp__agent-cards__*`. If no AgentCard tools are available, read `references/setup.md` and guide the user through connecting the MCP server.

To wire Agentcard into a company's own application (Vault link + Purchase API, the playbook `agent-cards integrate` runs), read `references/integrate.md`.

**Important**: If you just added the MCP server in this session, the tools won't be available until the session restarts. Tell the user to restart their agent session, then come back and try again. Do NOT fall back to raw `curl` calls against the API, because the API routes are internal and will change, and do NOT fall back to the `agent-cards` CLI: it is the developer tool for building Agentcard into an app and has no card, balance, funding or identity commands (see [CLI Reference](#cli-reference)). There is no fallback for the workflows below. Wait for the tools.

## Available Tools

| Tool | Purpose |
|------|---------|
| `list_cards` | List all cards with IDs, last four digits, expiry, balance, and status |
| `create_card` | The one card tool: create a new virtual Visa card (single-use by default; pass `type: "multi_use"` for subscriptions, see Card Types). First-time users start by putting their own card in their vault via a secure link (any card, no KYC, no funding; purchases then run through `buy`); `source: "issued"` funds a card number from the wallet balance instead |
| `get_card_balance` | Check live balance without exposing credentials |
| `get_card_details` | Get decrypted PAN, CVV, expiry (may require approval) |
| `close_card` | Permanently close a card (irreversible) |
| `pause_card` | Block new charges on a multi-use card (reversible) |
| `resume_card` | Unblock a paused multi-use card |
| `update_card_limit` | Resize a multi-use card's total limit (raising it draws on the wallet balance) |
| `get_balance` | Show the funding wallet, its balance, and status |
| `add_funds` | Add funds in USD via Apple Pay / Google Pay — returns a single-use payment link to hand the user |
| `start_phone_verification` | Send (or re-send) the one-time verification code required before funding; reports the masked destination (text or email) |
| `verify_phone` | Check the one-time code the user reads back (verification stays fresh for 60 days) |
| `withdraw` | Withdraw wallet funds to a saved bank account or as USDC on Base (executed by the AgentCard team, typically 1-3 business days) |
| `create_withdrawal_recipient` | Save a bank account (ACH or international wire) as a withdrawal destination |
| `redeem_code` | Apply a promo code and credit the wallet (once per user per code) |
| `list_codes` | List the user's promo-code history — codes they've redeemed or attempted, with state (`used` / `processing` / `available` to retry / `expired`). Cannot discover codes the user has never presented |
| `start_kyc` | Begin conversational identity verification (government ID photo → confirm fields → short browser face scan) |
| `get_kyc_status` | Poll identity verification status until verified |
| `get_rewards` | Show the TOKENBACK rewards balance earned on AI-card spend |
| `redeem_rewards` | Redeem accrued TOKENBACK |
| `list_transactions` | List a single card's transactions with amount, merchant, status, timestamps |
| `list_all_transactions` | List transactions across all your cards in one flat list, each tagged with its card (id + last4) |
| `list_transactions_by_payment_method` | List transactions grouped by payment method (wallet USDC spend, saved-card spend, Apple/Google Pay wallet deposits) with merchant info and the buy order behind each purchase |
| `whoami` | Show the authenticated account: email, name, plan, KYC + account status, and whether the session is a personal login or a third-party OAuth connection |
| `link_account` | Link this login to an existing AgentCard account |
| `complete_kyc_transfer` | Re-register an existing verification with the active funding rail |
| `submit_funding_profile` | One-time funding-profile answers (occupation, income band, expected volume) some rails require |
| `submit_kyc_document` / `submit_kyc_fields` / `check_kyc_document` | Steps of the conversational `start_kyc` flow (ID photo, missing fields, doc status) |
| `buy_connect` / `buy_connect_status` | Link a merchant account for shopping and check the link's status |
| `get_settings` / `update_settings` | Read and change notification/account settings |
| `manage_subscription` | Manage the paid plan subscription |
| `surprise_me` | Fun: have the agent pick a small treat to buy |
| `setup_payment_method` | Save a payment method via Stripe |
| `remove_payment_method` | Remove a saved payment method from Stripe |
| `list_payment_methods` | List saved payment methods (id, brand, last4, expiry; marks the default) |
| `set_default_payment_method` | Choose the default saved payment method |
| `buy` | Shop and check out at a supported merchant (DoorDash, Amazon, Walmart, Rappi) from a natural-language request. This is the entire shopping surface — it builds the cart, asks for the delivery address, confirms the total, and places the order, auto-creating a card to pay |
| `get_instructions` | Get the latest shopping/checkout usage guide. Call this BEFORE using `buy` |
| `buy_list_merchants` | List the merchants that use an account and whether the user has linked each one, and count the online stores `buy` buys from with no account. Pass `query` to check one store by name or domain |
| `buy_unlink_merchant` | Disconnect a linked merchant (drops the saved session; the user must re-link before shopping it again) |
| `submit_user_info` | Submit the phone number + terms acceptance required before the first card |
| `get_plan` | Show current plan, card limits, monthly usage, and upgrade options |
| `upgrade_plan` | Start a Stripe Checkout to upgrade to the Basic plan |
| `cancel_plan` | Cancel the active paid subscription (revert to Free) |
| `list_connections` | List the third-party apps connected to the account via OAuth (read-only) |
| `revoke_connection` | Sever one connected app's access, by the `clientId` `list_connections` returned (confirm with the user first) |
| `approve_request` | Approve or deny a pending approval request |
| `start_support_chat` | Open a new support conversation |
| `send_support_message` | Send a message in a support conversation |
| `read_support_chat` | Read message history of a support conversation |

## Workflows

### Orientation

When the user's intent is unclear, start with `list_cards` to see what exists. Use card IDs from responses in subsequent calls. For money questions, `get_balance` shows the balance that backs card creation.

### Funding the Wallet

1. Call `get_balance` to see the current balance and wallet status.
2. Call `add_funds` with the amount in cents and the user's `payment_method` — `"apple_pay"` (the default) or `"google_pay"`; ask which they use if you don't know. It returns a **single-use payment link** — relay it to the user EXACTLY as returned (never shorten, unfurl, or paraphrase the URL) and tell them to open it and pay. Funds land in the wallet within minutes.
3. **If `add_funds` reports verification is required**: it automatically sends the user a one-time code and reports where it went (text message or email, masked). Ask the user for the code, call `verify_phone` with it, then call `add_funds` again. The verification stays fresh for 60 days.
4. **If the code never arrives**: call `start_phone_verification` to re-send it (rate-limited to a few sends per 10 minutes — don't spam it).
5. **If the code can't be sent at all** (no verified identity on file yet — typical for brand-new accounts): the user must complete identity first. Run the Creating a Card ladder (`submit_user_info`, then `start_kyc`) — the verified identity supplies the phone number, then funding works.
6. The payment link is single-use — if it gets consumed or expires, just call `add_funds` again for a fresh one.
7. If the user has a promo code, `redeem_code` applies it and credits the wallet directly; `list_codes` shows their code history (including failed attempts they can retry) — it cannot discover codes the user has never presented.

### Creating a Card

1. Ask the user for the card amount. Convert dollars to cents (e.g. $25 = 2500). Limits depend on the plan — call `get_plan` if unsure.
2. Call `create_card` with `amount_cents`. First-time users (no card on file) start by putting their own card in their vault; established users mint against their active added card (or saved default), or from the wallet balance with `source: "issued"`.
3. Resolve any gating status, then retry `create_card`:
   - **`vault_started`**: send the user the secure vault link (they type their card once and lock it on their device with their passkey or master password; any card works, no identity verification, no prefunding). A vaulted card pays through `buy` with an approval on their device (their passkey or master password) and never becomes a card number, so once the card is saved use `buy` for purchases instead of calling `create_card` again. `restart_setup: true` mints a fresh link. If the user specifically needs a card number, offer an Agentcard funded from the wallet balance (identity verification the first time) and only after they agree call `create_card` with `source: "issued"`.
   - **`vault_ready`**: the user's own card is already in their vault. Use `buy`; `source: "issued"` is the only way to a card number.
   - **`attach_pending`**: an older hands-free (network-token) enrollment is still in flight. Nudge the user to finish that link, then retry.
   - **`issuing_suggested`** (older servers only; current servers always open the vault): offer the fallback, an Agentcard funded from the wallet balance (identity verification the first time), and only after the user agrees call `create_card` with `source: "issued"`.
   - **`user_info_required`**: collect the user's phone number and confirm they accept the cardholder terms. Call `submit_user_info` with `terms_accepted: true`.
   - **`kyc_required`**: run `start_kyc` — identity verification is conversational: the user sends a photo of their government ID (read automatically, they confirm the extracted fields), fills any missing fields, then completes a short browser face scan. Poll `get_kyc_status` until verified.
   - **`wallet_funding_required`**: the wallet doesn't hold enough. Run the Funding the Wallet workflow for at least the shortfall, then retry.
   - **`deposit_confirming`**: the money is already on the way — wait the suggested retry interval and call `create_card` again. Do NOT ask the user to pay again.
4. **If 202 (approval required)**: an email is sent to the account owner. Tell the user to check their email and approve. Once approved, call `approve_request` with the approval ID.
5. **On success**: present the card summary (last 4, balance, expiry).

All cards are live — there is no test/sandbox mode on the consumer MCP. A card spends the user's real wallet balance, so confirm before creating one.

### Card Types: Single-use vs Multi-use

- Cards are **single-use by default**: they close automatically after the first approved charge. Right for one-off purchases.
- For **subscriptions or any merchant that charges repeatedly**, create a multi-use card: `create_card` with `type: "multi_use"` (optional `expires_at` auto-closes it). Multi-use cards stay open until their total limit is spent.
- Manage multi-use cards: `pause_card` blocks new charges (reversible), `resume_card` unblocks, `update_card_limit` resizes the total limit (raising it draws on the wallet balance). Cards funded from a company balance are resized by the company server-side (`POST /api/v1/cards/{id}/topups`), not through `update_card_limit`.

### AI Cards, Presets & TOKENBACK

`create_card` with `preset: "ai_labs"` (prefer this) makes an **AI card**: locked to AI-lab merchants (OpenAI, Anthropic, Gemini — anything else declines at authorization) and earning TOKENBACK on eligible spend. Pair with `type: "multi_use"` for a lasting card. The legacy `scope_preset: "ai_labs"` still works and forces multi-use.

Beyond AI cards, any card can take a Preset: built-in names (`daily`, `weekday_meals`, `cli_only`, `ai_labs`), a name from `list_presets` / `save_preset`, or omit `preset` to inherit the app → account default. Manage with `get_card_preset` / `set_card_preset` (optional `for_app` for a per-app default). After a category/merchant deny or Watch notification, remember a merchant with `allow_card_merchant`. A category rule runs strict (refuse) by default, or `mode: "watch"` (allow + notify). `get_rewards` / `redeem_rewards` cover TOKENBACK.

### Withdrawing from the Wallet

1. Confirm the amount and destination with the user first — withdrawals move real money.
2. **To a bank**: the user needs a saved recipient — `create_withdrawal_recipient` saves an ACH or international wire destination. Then `withdraw` with the recipient.
3. **As USDC on Base**: `withdraw` with a `0x…` address the user controls.
4. Withdrawals are executed by the AgentCard team, typically within 1-3 business days, and the user is emailed at each step.

### Buying & Checking Out (Shopping)

The `buy` tool is the entire shopping surface for supported merchants (DoorDash, Amazon and Walmart are live; Rappi where available). Do **not** look for separate search, cart, or checkout tools — `buy` runs the whole flow conversationally and creates a card under the hood to pay.

1. **Get the latest guide first.** Call `get_instructions` before using `buy` — it returns the current shopping/checkout usage guide (the flow evolves over time).
2. **Start an order** with a natural-language request, e.g. `buy("order a caesar salad from Zuni on DoorDash")`. It returns a `conversation_id`.
3. **Continue the same order** by calling `buy` again with that `conversation_id` to answer its questions (delivery address, confirm the cart + total) or to place the order. Keep passing the same `conversation_id` so the cart and context persist.
4. **Checkout only happens after the user explicitly confirms.** This is a real purchase — confirm the cart and total with the user before placing the order.
5. Use `buy_list_merchants` to see which merchants are available and whether the user has linked each. To check one store, pass its name or domain as `query`: an online store such as Nike or nordstrom.com needs no link, so ask `buy` for the product and name the store. To disconnect one, use `buy_unlink_merchant`, and confirm with the user first, since it drops the saved session and they must re-link before shopping that merchant again.

### Checking Balance

Call `get_card_balance` with the `card_id`. Format cents as `$XX.XX` (divide by 100). For the wallet balance, call `get_balance`.

### Viewing Card Details (PAN/CVV)

Only use `get_card_details` when the user explicitly needs the full card number, CVV, or expiry (e.g. to fill a payment form). This may trigger an approval flow.

**Never proactively display PAN or CVV.** Prefer `get_card_balance` for routine balance checks.

### Viewing Transactions

Call `list_transactions` with the `card_id` for a single card. Optionally filter by `status` (PENDING, SETTLED, DECLINED, REVERSED, EXPIRED, REFUNDED) and `limit`.

To see activity across every card at once, call `list_all_transactions` (no `card_id`) — it returns a flat list of all your transactions, each tagged with the card it belongs to. Supports `limit`, `offset`, and `status`.

For "what did I spend, and how did I pay" questions, call `list_transactions_by_payment_method` — it groups the account's activity by payment method (wallet USDC spend, legacy saved-card spend, and Apple Pay / Google Pay wallet deposits), with all-time totals per method, merchant name + MCC per row, and the buy order (merchant, order id, total) behind purchases made through `buy`. Line-level items aren't stored server-side — fetch a merchant's order history via `buy` when you need them.

### Closing a Card

**Always confirm with the user before calling `close_card`.** State clearly: "This will permanently close the card. Are you sure?" This action is irreversible.

### Payment Method Setup

Saved payment methods are managed via Stripe and show up as their own spend group in `list_transactions_by_payment_method`; card creation itself is funded from the wallet.

1. Call `setup_payment_method` to get a Stripe checkout URL, and tell the user to open it and save their card details.
2. To remove: call `remove_payment_method` with the `payment_method_id`.
3. To see saved methods and which is the default: call `list_payment_methods`.
4. To change the default: call `set_default_payment_method` with the `payment_method_id`.

### Plans, Limits & Upgrades

1. Call `get_plan` to see the current plan (Free or Basic), the per-card amount cap, cards used/remaining this month, and renewal or cancellation status.
2. Before creating a large card, or whenever a limit error occurs, check `get_plan` first.
3. To upgrade: call `upgrade_plan`, give the user the returned Stripe Checkout URL, and tell them to complete payment in their browser. The plan updates automatically afterward — confirm with `get_plan`.
4. To cancel a paid subscription: call `cancel_plan` (reverts to Free). Confirm with the user first.

### Connected Apps

Call `list_connections` to show which third-party apps the user has connected to their AgentCard account via OAuth, when each was connected, and whether it is still active. Read-only. To revoke an app, confirm with the user first, then call `revoke_connection` with the `clientId` that `list_connections` returned. The CLI has no connections command.

### Support Chat

1. Call `start_support_chat` with an initial message. Save the returned `conversation_id`.
2. Use `send_support_message` with the `conversation_id` and message.
3. Use `read_support_chat` to check for replies.

## Safety Rules

- **Never proactively display PAN or CVV.** Only show when the user explicitly asks.
- **Always confirm before closing a card.** Closing is permanent and irreversible.
- **Confirm before creating a card.** Every card is live and spends the user's real wallet balance.
- **Confirm before placing an order with `buy`.** Checkout spends real money — confirm the cart and total with the user first.
- **Confirm before withdrawing.** Withdrawals move real money out of the wallet — confirm amount and destination.
- **Relay payment links exactly.** Funding checkout links are single-use — pass them to the user verbatim, never shortened or paraphrased.
- **Confirm before unlinking a merchant.** `buy_unlink_merchant` drops the saved session and the user must re-link before shopping that merchant again.
- **Format money as dollars.** Display `$50.00` not `5000 cents`. Divide cents by 100.
- **Track IDs across the conversation.** Remember card IDs, conversation IDs, and approval IDs so the user doesn't have to repeat them.

## Error Handling

- **`phone_verification_required`** (funding): a one-time code is needed. `add_funds` auto-sends it and reports the masked destination — collect the code, call `verify_phone`, then `add_funds` again. If the code was reported as NOT sent, call `start_phone_verification`; if that fails because there's no identity on file, complete `submit_user_info` / `start_kyc` first.
- **`user_info_required`**: first-time user needs to submit their phone number + accept terms via `submit_user_info` before creating cards.
- **`kyc_required`**: run `start_kyc` (ID photo → fields → face scan), poll `get_kyc_status`, then retry.
- **`wallet_funding_required`**: the wallet balance can't cover the card — run the Funding the Wallet workflow, then retry.
- **`deposit_confirming`**: a deposit is settling — wait the suggested interval and retry. Never ask the user to pay again.
- **`amount_out_of_range`** (funding): the amount is outside the provider's bounds — the error names the exact allowed range; adjust and retry.
- **`approval_required` (202)**: action needs human approval. An email was sent. Guide the user to approve, then call `approve_request`.
- **`amount_exceeds_limit` / `card_limit_reached` (400)**: a plan limit was hit. Call `get_plan` to show current limits and usage; offer `upgrade_plan` to raise them.
- **Card creation fails**: check `get_plan` — the user may have used their monthly card quota for their plan. Suggest upgrading or waiting until next month.

## CLI Reference

The `agent-cards` CLI (npm `agent-cards`) is **not a fallback for this skill**. It is the developer tool a company uses to build Agentcard into its own app. Its own package description is "get an invite, sign in, and add the Commerce SDK to your app". It has no card, balance, transaction, funding or identity commands, so nothing in the workflows above can be done from a shell. Every one of those is an MCP tool. If the tools are not loaded, the answer is to restart the agent session, never to reach for a command.

The commands it does have, for a developer wiring up an app:

```bash
agent-cards signup                      # tell us about your company to get an invite
agent-cards signin                      # sign in to an Agentcard account on app.agentcard.sh
agent-cards signout                     # clear the credentials stored on this machine
agent-cards init                        # set up the Commerce SDK in this project
agent-cards credentials                 # the company's sandbox or production client ID and secret
agent-cards credentials links           # the redirect URIs Agentcard may send a shopper back to (add <link>, remove <link>)
agent-cards fund                        # open the dashboard page where a company pays for its agents' live purchases
agent-cards search <words...>           # search the company's users, cards and transactions
agent-cards guide [name]                # instructions for a coding agent to build Agentcard in
agent-cards support                     # chat with Agentcard support
```

Several of them ask questions when they run in a terminal, and each has flags for running without one (`--yes`, `--print`, `--email`/`--code`, `--message`, `--json`); read `agent-cards <command> --help` rather than guessing at one.

**Do not guess a command that is not on this list.** A card, wallet, KYC, transaction or MCP-setup command has not existed since the CLI was rewritten on 2026-10-27, and an older global install may still answer one: that is a stale install talking, not a supported path. `agent-cards fund` is a *company* billing page and is unrelated to a user's wallet. The wallet is funded with the `add_funds` MCP tool.
