# Whop RenewalDigest MCP Starter

Free remote MCP server + ROI model for Whop creators who triage failed renewals in Discord.

- Live site: https://whop-renewal-digest.listingrail.com/
- Comparison: https://whop-renewal-digest.listingrail.com/compare/
- Free ROI calculator: https://whop-renewal-digest.listingrail.com/tools/
- MCP endpoint (Streamable HTTP, no key): `https://whop-renewal-digest.listingrail.com/mcp`
- Server card: https://whop-renewal-digest.listingrail.com/.well-known/mcp/server-card.json

RenewalDigest sends one 08:00 UTC Discord embed of Whop failed renewals (inside Whop's 5-day
retry window) and last-24h cancellations. Free: weekly Monday digest. Pro: $9/mo daily digest,
skip-quiet-days, 30-day log. It requests 5 read/webhook scopes only and never member email/phone PII.

## Connect an MCP client

```bash
claude mcp add --transport http renewal-digest https://whop-renewal-digest.listingrail.com/mcp
```

Cursor / Windsurf / VS Code (`.mcp.json`):

```json
{
  "mcpServers": {
    "renewal-digest": {
      "type": "streamable-http",
      "url": "https://whop-renewal-digest.listingrail.com/mcp"
    }
  }
}
```

Smoke test with raw JSON-RPC:

```bash
curl -s https://whop-renewal-digest.listingrail.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Tools

| Tool | What it does |
| --- | --- |
| `preview_renewal_digest` | Renders the exact 08:00 UTC Discord embed format |
| `calculate_churn_recovery_roi` | Estimates MRR at risk in the 5-day retry window and payback vs $9/mo Pro |
| `validate_discord_webhook` | Checks a Discord webhook URL against the SSRF host allowlist |
| `draft_member_recovery_dm` | Drafts a calm staff check-in message (human sends it; no auto-DM) |
| `get_plans_scopes_and_comparison` | Plans, the 5 scopes, and vs Zapier/Save Queue/EmailSync |

## ROI formula (same math as the free calculator)

```
failed_per_month = max(1, round(active_members * failed_rate_pct / 100))   # default 6.5%
mrr_at_risk      = failed_per_month * avg_plan_price_usd
annual_at_risk   = mrr_at_risk * 12
saved_members    = max(1, round(failed_per_month * recovery_lift_pct / 100))  # default 30%
months_of_pro    = avg_plan_price_usd / 9
```

Example output (`calculate_churn_recovery_roi`, 250 members, $29 plan):
16 failed renewals/month, $464 MRR at risk, $5,568/year.

## Alternatives compared

RenewalDigest Pro is $9/mo ($108/yr). Zapier Professional is $29.99/mo ($359.88/yr) with
per-event pings; Save Queue is $29/mo with 14 Whop permissions incl. email/phone;
EmailSync starts at $29.95/mo with 36 permissions. Full table:
https://whop-renewal-digest.listingrail.com/compare/

## License

MIT — see `LICENSE`. Sample schema in `schema/sample-digest.json`.
