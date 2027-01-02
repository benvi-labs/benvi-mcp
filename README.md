# Benvi — Shared-Expense Ledger MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-benvi-labs-benvi-mcp-6b50773c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-benvi-labs-benvi-mcp-6b50773c)

**Benvi** ([benvi.dev](https://benvi.dev)) is an agent-native shared-expense ledger exposed over the **Model Context Protocol (MCP)**. Connect any MCP-compatible AI assistant to `https://benvi.dev/mcp` to scan restaurant bills and order emails, block duplicate entries, prorate taxes and fees across exact dishes, manage trip and flatmate groups, and track who owes whom across currencies.

- **Remote MCP Endpoint:** `https://benvi.dev/mcp` (`streamable-http`, MCP `2025-11-25`)
- **Authentication:** OAuth 2.1 + PKCE + Dynamic Client Registration (`ledger:read` and `ledger` scopes)
- **Web Ledger & Settings:** [https://benvi.dev/app](https://benvi.dev/app) · [https://benvi.dev/app/settings](https://benvi.dev/app/settings)
- **Full Tool Reference:** [https://benvi.dev/docs](https://benvi.dev/docs)

---

## Key Capabilities

- **Receipt & Order Extraction:** Upload a bill photo or pass an order confirmation email; Benvi extracts line items, tax, fees, discounts, total, merchant, category, and order/UTR ID using zero-data-retention AI.
- **2-Layer Duplicate Blocking:** Automatically catches exact order/message/image-hash duplicates and fuzzy merchant + amount + date collisions before balances change.
- **Deterministic Integer Math:** All splits, unequal shares, and dish-by-dish tax/tip/discount proration run server-side in integer minor units — never delegated to LLM arithmetic.
- **Preview → Confirm Safety:** Every write operation (`preview_expense`, `preview_settlement`) generates a 15-minute preview summary first and only updates balances after user confirmation (`commit_expense`, `commit_settlement`).
- **Shareable Group Links & Insights:** Create trip or flatmate groups with `/join/...` invite links and query deterministic spending breakdowns by category, event, member, and timeline (`get_group_insights`).

---

## Quick Setup

### Claude (Web, Desktop & Mobile)
1. Open **Settings → Connectors → Add custom connector**.
2. Enter `https://benvi.dev/mcp` and complete OAuth sign-in.

### ChatGPT, OpenAI Dots & Codex
1. Open **Plugins → Add custom MCP server** (or install **Benvi** from the Plugins Directory).
2. Enter `https://benvi.dev/mcp` and complete OAuth sign-in — connected plugins are automatically available in ChatGPT, OpenAI Dots (`chatgpt.com/dots`), and Codex.

### Instinct (`instinct.com`)
1. Open `https://app.instinct.com` → **Settings → Connected apps / MCP connections** and enter `https://benvi.dev/mcp` (or text Instinct: *"Connect to Benvi's MCP server at https://benvi.dev/mcp and send me the sign-in link"*).
2. Approve Google OAuth sign-in on the Benvi consent page.

### Grok & Cursor
Add Benvi to your MCP configuration and approve the OAuth 2.1 PKCE prompt:

```json
{
  "mcpServers": {
    "benvi": {
      "type": "streamable-http",
      "url": "https://benvi.dev/mcp"
    }
  }
}
```

### OpenClaw & Hermes Agent
Configure `https://benvi.dev/mcp` as a remote `streamable-http` MCP server with OAuth enabled, or install the bundled [`skills/benvi/SKILL.md`](./skills/benvi/SKILL.md) skill.

### Gemini CLI & Antigravity CLI
Install directly as a Gemini CLI extension or remote HTTP MCP server:

```bash
gemini extensions install https://github.com/benvi-labs/benvi-mcp
# or add the remote MCP endpoint directly:
gemini mcp add --transport http --scope user benvi https://benvi.dev/mcp
```

Then run `/mcp auth benvi` inside the CLI to sign in.

---

## Tool Overview (20 Tools)

| Category | Tools |
| :--- | :--- |
| **Read (`ledger:read`)** | `list_groups`, `list_activity`, `get_balances`, `get_group_insights`, `list_receipt_drafts` |
| **Write (`ledger`)** | `request_receipt_upload`, `extract_receipt`, `save_receipt_draft`, `dismiss_receipt_draft`, `create_group`, `create_group_invite`, `join_group_by_invite`, `update_group`, `update_shadow_phone`, `preview_expense`, `commit_expense`, `edit_expense`, `preview_settlement` |
| **Sensitive Write (`ledger`)** | `commit_settlement`, `delete_entry` |

See complete schemas, error codes, and rate limits at [https://benvi.dev/docs](https://benvi.dev/docs).

---

## Privacy, Terms & Support

- **Privacy Policy:** [https://benvi.dev/privacy](https://benvi.dev/privacy)
- **Terms of Service:** [https://benvi.dev/terms](https://benvi.dev/terms)
- **Support:** `support@benvi.dev`
- **Security Disclosures:** `security@benvi.dev`
