# Installing MonkeyFace MCP Server

MonkeyFace is a hosted, strictly read-only **Streamable HTTP** MCP server exposing live iOS App Store and Google Play market intelligence across 650K+ mobile apps (115 iOS & 46 Android countries).

No local installation, npm packages, Docker containers, or build steps are required.

## Option 1: Zero-Key Instant Preview (Recommended — 5 calls/UTC day)

Add the following entry to your MCP client configuration (`cline_mcp_settings.json`, `.cursor/mcp.json`, or `mcp.json`):

```json
{
  "mcpServers": {
    "monkeyface": {
      "type": "streamableHttp",
      "url": "https://monkeyface.co/mcp"
    }
  }
}
```

For clients using standard HTTP MCP transport syntax:

```json
{
  "mcpServers": {
    "monkeyface": {
      "type": "http",
      "url": "https://monkeyface.co/mcp"
    }
  }
}
```

## Option 2: Optional Personal API Key (Higher Daily Limits)

If the user has a personal MonkeyFace API key (`mf_live_...` from `https://app.monkeyface.co` → Account Settings), include it as a Bearer header:

```json
{
  "mcpServers": {
    "monkeyface": {
      "type": "streamableHttp",
      "url": "https://monkeyface.co/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MF_LIVE_KEY"
      }
    }
  }
}
```

## Verification

After adding the server, call `check_niche_crowding` with `{"idea": "ai calorie counter", "platform": "ios"}` or `get_predictor_track_record` with `{"horizon": 14, "limit": 5}` to confirm connectivity.

## Available Read-Only Tools (8)

1. `check_niche_crowding` — Score whether an app idea enters an overcrowded clone bubble or an open niche.
2. `find_market_gaps` — Find Localization Arbitrage (single-language earners) and iOS-only / Android-only Platform Gaps.
3. `find_stealable_opportunities` — Surface daily Beatable Cash Cows, Viral Rookies, High-RPD Gems, and Scaling Client Leads.
4. `get_app_xray` — Pull calibrated 30-day & worldwide est. revenue, installs, RPD, MAU, language count, and weakness signals for an app.
5. `generate_build_blueprint` — Draft a citation-backed Beat-This-App spec from real 1–2★ rival reviews, IAP pricing, and missing Tier-1 languages.
6. `get_predictor_track_record` — Inspect live self-audited 7d/14d climb and fade verification lift (including named misses).
7. `search_apps` — Search 650K+ iOS and Google Play apps by keyword, name, or store ID.
8. `get_daily_newsroom` — Read daily scored App Economy & Tech headlines.

## Documentation & Support

- Docs & live browser tester: https://monkeyface.co/mcp
- Support: login@monkeyface.co
