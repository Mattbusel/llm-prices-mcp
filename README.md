# LLM Prices MCP server

Live LLM API prices for your AI assistant, refreshed hourly: what any model costs per million tokens, which provider sells it cheapest, and what a job will cost before you run it.

Hosted MCP server (Streamable HTTP) from Tensorust LLC. Nothing to install: point any MCP client at the URL. The free tools need no key, account or OAuth. Pro tools (price history, change log, usage billing and the cost optimizer) take a key and otherwise reply with the upgrade link.

**Endpoint:** `https://prices.tensorust.com/mcp`
**One-click install (Claude, Cursor, VS Code, Windsurf):** https://tools.tensorust.com/mcp#llm-prices
**Official MCP Registry:** `com.tensorust/llm-prices`
**Plans and keys:** https://prices.tensorust.com/?channel=mcp-github · [Start Pro](https://prices.tensorust.com/checkout?plan=pro&channel=mcp-github)

## Install

Claude Code:

```
claude mcp add --transport http llm-prices https://prices.tensorust.com/mcp
```

Claude (claude.ai / Desktop): Settings, Connectors, Add custom connector, paste the URL.

Cursor (`~/.cursor/mcp.json`), Windsurf (`serverUrl`), VS Code (`"type": "http"`) and most other clients:

```json
{ "mcpServers": { "llm-prices": { "url": "https://prices.tensorust.com/mcp" } } }
```

Cline: see [llms-install.md](llms-install.md).

With a key, add the header `Authorization: Bearer lpp_live_...`.

## Tools

| tool | what it does |
|---|---|
| `get_price` | Current API price of an LLM (USD per 1M tokens: input, output, cache read/write, batch), from the table refreshed hourly. Accepts bare ids (gpt-5.5), provider/model ids or dated snapshots. |
| `compare_providers` | The same model at every provider that sells it, cheapest first. |
| `estimate_cost` | Cost in USD of a number of input and output tokens on a model. |
| `price_changes` | [Pro] Every LLM price change (old, new, percent) after a cursor, from the change log kept since tracking began. Filter by provider or model. |
| `price_history` | [Pro] Every price a model has had since tracking began. |
| `bill_usage` | [Pro] Exact monthly bill for usage: JSON rows {model, input_tokens, output_tokens, cached_input_tokens, date}, a CSV string, an OpenAI organization usage export or an Anthropic usage report. |
| `optimize_costs` | [Pro] Cheapest model mix for your usage that meets your constraints (providers, substitutes, min_context, require tools/vision/reasoning, batch_share, cache_hit_rate), with monthly and yearly savings. |

## License

The configuration in this repository is MIT. The hosted service is operated by Tensorust LLC; see https://prices.tensorust.com/?channel=mcp-github for terms.
