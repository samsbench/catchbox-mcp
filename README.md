# CatchBox MCP — Zero-Signup Webhook, Mock API & HMAC-SHA256 Testbench for AI Agents

**CatchBox MCP** is a zero-signup **Remote Streamable-HTTP MCP Server** for Claude Code, Cursor, and VS Code Copilot. Let your coding agent spin up live HTTPS webhook capture endpoints, inspect real incoming requests, mock custom API responses, and generate/replay Stripe, GitHub, Shopify, Whop & Svix HMAC-SHA256 signed webhooks.

- **Website & Docs:** https://catchbox.samsbench.com
- **Remote MCP Endpoint:** `https://catchbox.samsbench.com/mcp`

## Install in 10 Seconds (Zero Signup)

```bash
claude mcp add --transport http catchbox https://catchbox.samsbench.com/mcp
```

Or `.vscode/mcp.json` / `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "catchbox": {
      "type": "http",
      "url": "https://catchbox.samsbench.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_OPTIONAL_PRO_KEY"
      }
    }
  }
}
```

## Tools
- `create_webhook_endpoint` — Instant HTTPS webhook URL (`https://catchbox.samsbench.com/hook/<id>`); Pro adds persistent slugs & programmable mock HTTP status/body.
- `get_captured_webhooks` — Inspect captured method, headers, query params, JSON body & raw SHA-256 hash.
- `sign_and_send_test_webhook` *(Pro)* — Generate authentic Stripe, GitHub, Shopify, Whop & Svix HMAC-SHA256 signatures and optionally POST to a public HTTPS staging URL (SSRF-hardened).
- `list_endpoints` — Check active URLs and daily quota.

## Pricing (30-Day Full Refund)
- **Free:** 5 webhook captures/day, 15-min TTL, zero signup.
- **Pro Monthly ($12/mo):** 5,000 captures/mo, 7-day retention, 25 persistent URLs, custom mock responses, HMAC signing & replay — [Subscribe](https://whop.com/checkout/ch_A56oWoFtb04G5Uj/)
- **90-Day Pass ($29 one-time):** All Pro features for 90 days, no recurring subscription — [Buy Pass](https://whop.com/checkout/ch_4wETH4VjADONS4d/)

Activate your key instantly at https://catchbox.samsbench.com/welcome.
