# TradeHouse MCP client examples

One normalized API for Polymarket, Kalshi, Limitless and Thales. Free tier, Pro from $49/month. Not owned by any exchange.

This repository holds small, working examples for the hosted **TradeHouse** MCP server. It is maintained by Elite AI Empire. The server itself is hosted; nothing here runs it.

- Product: https://tradehouse.eliteaiempire.com/
- MCP endpoint (streamable HTTP): `https://tradehouse.eliteaiempire.com/mcp`
- OpenAPI: https://tradehouse.eliteaiempire.com/openapi.json
- Pricing, machine readable: https://tradehouse.eliteaiempire.com/pricing.json
- Discovery file: https://tradehouse.eliteaiempire.com/.well-known/mcp.json

## Tools

| Tool | What it does |
|---|---|
| `get_company_info` | What this company sells, who it is for, and every agent/API entry point. No account needed. |
| `list_pricing` | Current plans and prices in USD (monthly/yearly/one-time). No account needed. |
| `get_checkout_link` | Opens a Stripe Checkout Session for one plan and returns its cs_live_ URL. Nothing is charged until the buyer pays. Plans: tickvault_slice, tickvault_history, t |
| `search_site` | Find pages on this site by keyword; returns url, title and summary. |

## Try it

```bash
bash examples/initialize.sh
python3 examples/client.py
```

`examples/client.py` uses only the Python standard library. It sends `initialize` and `tools/list` and prints the result. No key is needed for the public read tools. Tools that need an account say so in their description.

## Registry

Listed in the official MCP registry. Server manifest: `server.json`.

## Licence

MIT. See `LICENSE`.
