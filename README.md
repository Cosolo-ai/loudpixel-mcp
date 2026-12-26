# LoudPixel — AI Search Visibility & Agentic Commerce MCP Server

> See which AI engines cite your brand — and fix it — from inside your IDE.

LoudPixel is an **MCP-native** AI Search Visibility (GEO/AEO) and Agent Readiness platform. From Claude, ChatGPT, Cursor, VS Code, or any MCP client, your assistant can check citations across **ChatGPT, Google AI Overviews, Google AI Mode, Gemini, Perplexity, Claude, and Copilot** (plus country-specific engines in France, Japan, Korea, and China — 21 AI engines worldwide), compare competitors, audit pages for AI citability and agent readiness, track AI referral traffic, and generate fix directives your coding agent applies in your editor. **LoudPixel is observer-only — it never touches your codebase.**

- **Endpoint:** `https://loudpixel.ai/mcp` (Remote Streamable HTTP, OAuth 2.1 + PKCE `S256` + DCR/CIMD)
- **Website & Docs:** https://loudpixel.ai/mcp · **Changelog:** https://loudpixel.ai/changelog · **Privacy:** https://loudpixel.ai/privacy · **Terms:** https://loudpixel.ai/terms · **Support:** contact@loudpixel.ai
- **Publisher:** Prems AI Inc., Montréal, Québec, Canada

---

## One-click install

[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000)](cursor://anysphere.cursor-deeplink/mcp/install?name=loudpixel&config=eyJ1cmwiOiJodHRwczovL2xvdWRwaXhlbC5haS9tY3AifQ==)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-007ACC)](vscode:mcp/install?%7B%22name%22%3A%22loudpixel%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Floudpixel.ai%2Fmcp%22%7D)
[![Add to Replit](https://img.shields.io/badge/Add_to-Replit-F26207)](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6IkxvdWRQaXhlbCIsImJhc2VVcmwiOiJodHRwczovL2xvdWRwaXhlbC5haS9tY3AifQ==)

**Goose:** `goose://extension?type=streamable_http&url=https%3A//loudpixel.ai/mcp&id=loudpixel&name=LoudPixel&description=AI%20search%20visibility%20and%20agent%20readiness`

---

## Install by client

### Claude Code
```bash
claude mcp add --transport http loudpixel https://loudpixel.ai/mcp
```

### Cursor / Claude Desktop / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "loudpixel": {
      "url": "https://loudpixel.ai/mcp"
    }
  }
}
```

### Codex CLI
```bash
codex mcp add loudpixel --url https://loudpixel.ai/mcp
```

### Gemini CLI
```bash
gemini extensions install https://github.com/Cosolo-ai/loudpixel-mcp
```

---

## 16 annotated tools (zero destructive tools)

| Tool | Access | What it does |
|---|---|---|
| `loudpixel_explain` | Read-only | Explain AEO rules, engine rosters, plans, and docs |
| `loudpixel_account` | Writes | Account plan, credit balance, team, and client workspaces |
| `loudpixel_upgrade` | Read-only | Pricing ladder, human-in-browser Stripe Checkout & portal links |
| `loudpixel_connect` | Writes | Connect site pixel, analytics sources, and schedules |
| `loudpixel_track` | Writes | Track sites, buyer questions, pages, and visibility goals |
| `loudpixel_find` | Read-only | AI readiness, page citability & agentic commerce audit |
| `loudpixel_scan` | Read-only | Live multi-engine AI search visibility scan |
| `loudpixel_cited` | Read-only | Inspect stored AI citations and cited source passages |
| `loudpixel_compare` | Read-only | Compare competitors and share of voice |
| `loudpixel_earn` | Read-only | AI referral traffic, visits, and revenue attribution |
| `loudpixel_fix` | Writes | Generate and record AEO/Agent Readiness fix directives |
| `loudpixel_plan` | Writes | Plan pages, approvals, and outreach steps |
| `loudpixel_verify` | Writes | Verify live page and pixel changes |
| `loudpixel_report` | Writes | Generate and review client AEO reports |
| `loudpixel_watch` | Read-only | Monitor crawler logs, lift, decay, and deltas |
| `loudpixel_feedback` | Writes | Report a bug, request a feature, or flag a tool gap |

## Security & billing guarantee
- **Zero destructive tools:** `destructiveHint: false` on 100% of verbs; state-changing or credit-heavy operations require explicit confirmation.
- **Observer-only:** Never modifies your codebase or CMS directly; outputs reviewable PRDs and directives.
- **Human-in-browser payments:** Stripe Checkout and Billing Portal links open in your browser (`who_pays: "human"`).

---

*This repository holds only the public MCP manifest and install documentation. LoudPixel is proprietary SaaS operated by Prems AI Inc.; no application source code is published here.*
