# Prijsverschil.nl MCP server

Read-only MCP server with public Dutch price data from [Prijsverschil.nl](https://prijsverschil.nl). Connect your AI assistant to current Dutch prices without an account or API key.

- **Server URL:** `https://prijsverschil.nl/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none
- **Official MCP Registry name:** `nl.prijsverschil/mcp`
- **Documentation:** https://prijsverschil.nl/ai
- **Install instructions (Claude, ChatGPT, Cursor):** https://prijsverschil.nl/mcp-server

## Tools

All tools are read-only.

| Tool | What it does |
| --- | --- |
| `product_prices` | Shop prices per product model and variant, also with a budget |
| `product_price_history` | Recorded new-offer article prices for a product |
| `sim_prices` | Complete SIM-only bundles, ranked on first-year cost |
| `internet_prices` | Internet packages for an address, only after an explicit request |
| `energy_prices` | Energy tariffs for actual yearly usage |
| `health_insurance_facts` | General, source-dated health insurance facts, no personal advice |
| `comparison_pages` | Links to the relevant comparison pages |
| `installer_quote_pages` | Links to quote pages for installers (heat pump, solar panels, etc.) |

## Example client configuration

Most clients that support remote MCP servers accept a URL. Exact keys differ per client:

```json
{
  "mcpServers": {
    "prijsverschil": {
      "url": "https://prijsverschil.nl/mcp"
    }
  }
}
```

## Example questions

- Which SIM-only bundles have 10-20 GB and unlimited calling for 12 months?
- Which current shop prices are there for Samsung Galaxy S25 256 GB?
- Which Samsung washing machines are available under EUR 600?
- Which public basic health insurance premiums are there for the current switching year, with source and date?

## What to expect

- Read-only: the server does not order anything and does not request quotes.
- Prices are recorded public prices. Current shop differences are not historical discounts.
- Savings are only claimed after confirmed equivalent use.
- Health information consists of general source-dated facts, not personal advice.

## Nederlands

Alleen-lezen MCP-server met openbare Nederlandse prijsdata van [Prijsverschil.nl](https://prijsverschil.nl). Verbind je AI-assistent zonder account of sleutel via `https://prijsverschil.nl/mcp` (Streamable HTTP). Uitleg en voorbeeldvragen: https://prijsverschil.nl/ai
