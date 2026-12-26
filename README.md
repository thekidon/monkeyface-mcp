# MonkeyFace App Store & Google Play MCP Server

**Gives blind AI coding agents live App Store & Google Play ground truth (`650K+` mobile apps across `115` iOS & `46` Android countries): estimated revenue, clone-bubble crowding checks, missing Android or language gaps, 1–2★ rival complaints, and self-audited breakout receipts.**

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.thekidon%2Fmonkeyface--mcp-1D4ED8)](https://registry.modelcontextprotocol.io/v0/servers?search=monkeyface)
[![Glama MCP](https://img.shields.io/badge/Glama-Rated%20A%20%C2%B7%20Verified-10B981)](https://glama.ai/mcp/servers)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-1E222A)](https://monkeyface.co/mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-6B7280)](./LICENSE)

- **Hosted Endpoint:** `https://monkeyface.co/mcp` (Streamable HTTP JSON-RPC 2.0 · strictly read-only)
- **Zero API Key Required to Try:** Start immediately with **5 free tool calls/day** anonymously, or sign in for a free personal `mf_live_` key (**10 calls/day**).
- **Interactive Docs & Live Browser Tester:** [https://monkeyface.co/mcp](https://monkeyface.co/mcp)

---

## 10-Second Setup (Zero API Key Needed)

### Claude Code (1-Line Command)
```bash
claude mcp add --transport http monkeyface https://monkeyface.co/mcp
```

### Cursor (1-Click Install or `.cursor/mcp.json`)
Visit [https://monkeyface.co/mcp](https://monkeyface.co/mcp) and click **Add to Cursor**, or add to `.cursor/mcp.json`:
```json
{
  "mcpServers": {
    "monkeyface": {
      "url": "https://monkeyface.co/mcp"
    }
  }
}
```

### Windsurf, Antigravity & Claude Desktop
Add to your `mcp_config.json` / `claude_desktop_config.json` (or in Claude Desktop: **Settings → Connectors → Add custom connector** → `https://monkeyface.co/mcp`):
```json
{
  "mcpServers": {
    "monkeyface": {
      "url": "https://monkeyface.co/mcp"
    }
  }
}
```

### Optional: Higher Quotas & Full Build Blueprints (`mf_live_` API Key)
Generate a free personal read-only key (`10` calls/day) or unlock unlimited daily queries & full PRDs with **App Builder** at [https://app.monkeyface.co/account/settings](https://app.monkeyface.co/account/settings), then pass the `Authorization` header:
```json
{
  "mcpServers": {
    "monkeyface": {
      "url": "https://monkeyface.co/mcp",
      "headers": {
        "Authorization": "Bearer mf_live_YOUR_API_KEY"
      }
    }
  }
}
```

---

## 8 Read-Only Tools

All 8 tools are strictly read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`). Revenue, installs, RPD, and MAU are empirically calibrated modeled estimates ([methodology](https://monkeyface.co/methodology)), and off-store commerce apps are separated from IAP estimates.

| Tool | What It Returns |
| :--- | :--- |
| `check_niche_crowding` | Scores whether a mobile app idea is entering an overcrowded AI clone bubble vs. an open boring monopoly (`6m`/`12m` launches, AI buzzword density, median RPD, stale/weak-rated earners, entrenched giants). |
| `find_market_gaps` | Surfaces **Localization Arbitrage** (profitable single-language apps missing Tier-1 languages like ES/DE/FR/JA) and **iOS ↔ Android Platform Gaps** (strong on one store, missing on the other). |
| `find_stealable_opportunities` | Daily vetted **Beatable Cash Cows** (high revenue + low ratings or stale updates), **Viral Rookies**, **High-RPD Gems**, and **Scaling Client Leads**. |
| `get_app_xray` | Full single-app snapshot: calibrated 30-day & worldwide est. revenue, installs, RPD (`$/dl`), MAU, localization count, review moat, and top pain clusters. |
| `generate_build_blueprint` | Citation-backed **Beat-This-App Build Blueprint** (PRD + ready-to-paste coding prompt) combining revenue ceiling, verbatim 1–2★ user complaints, IAP ladder, missing Tier-1 languages, rivals, and a 14-day MVP plan. |
| `get_predictor_track_record` | Live self-audited 7-day & 14-day Predictor climb/fade lift and named Hit & Miss verification receipts. |
| `search_apps` | Search `650K+` iOS App Store & Google Play apps by name, keyword, or store ID. |
| `get_daily_newsroom` | Daily scored App Economy & Tech headlines filtered by editorial desk. |

---

## Example Prompts to Try Right Away

1. **Avoid AI Clone Bubbles:**
   > *"Use MonkeyFace `check_niche_crowding` on `'ai calorie counter'` vs. `'invoice scanner'`, then use `find_market_gaps` to find a boring iOS app making $50K+/mo with no Android version."*
2. **Localization Arbitrage:**
   > *"Use MonkeyFace `find_market_gaps` in Productivity to find a profitable single-language earner missing Spanish and German, and draft localized App Store metadata."*
3. **Competitor 1–2★ Teardown:**
   > *"Run MonkeyFace `get_app_xray` and `generate_build_blueprint` on Calm (iOS ID `571800810`) and list the top 3 recurring 1–2★ user complaints to fix in v1 onboarding."*

---

## Plans & Quotas

| Tier | Quota | Included |
| :--- | :--- | :--- |
| **Anonymous Preview (`$0`)** | `5` calls/UTC day · no key | Live capped previews across all 8 tools. |
| **Free Personal Key (`$0`)** | `10` calls/UTC day · `mf_live_` key | Doubles free daily quota via Account Settings. |
| **App Builder (`$39/mo` annual · `$59/mo` monthly)** | Unlimited daily (`50` req/min) | Full `650K+` catalog filters, all verbatim 1–2★ quotes, top 10 crowding incumbents, complete Build Blueprint PRDs & prompts. |
| **Agency / Growth (`$129/mo` annual · `$179/mo` monthly)** | Unlimited daily (`90` req/min) | Everything in App Builder + priority MCP throughput, Growth/Ad Briefs, MMP/SDK/AdNetwork filters & Watchlist alerts. |

---

## Links & Support
- **MCP Docs & Live Tester:** [https://monkeyface.co/mcp](https://monkeyface.co/mcp)
- **Methodology & Calibration:** [https://monkeyface.co/methodology](https://monkeyface.co/methodology)
- **Web App:** [https://app.monkeyface.co](https://app.monkeyface.co)
- **Contact:** `login@monkeyface.co`

*This repository contains the public documentation and Official MCP Registry manifest (`server.json`) for MonkeyFace's hosted Streamable HTTP MCP server.*
