# Installing the LLM Prices MCP server (for Cline and other AI agents)

This is a hosted (remote) MCP server. There is nothing to clone, build or run locally. Setup is one entry in the MCP settings file.

- Endpoint: `https://prices.tensorust.com/mcp`
- Transport: Streamable HTTP
- Auth: none for the free tools (`get_price`, `compare_providers`, `estimate_cost`). Pro tools reply with an upgrade link until a `lpp_live_` key is added.

## Steps for Cline

1. Open Cline's MCP settings file (`cline_mcp_settings.json`; in VS Code: MCP Servers, Configure, "Configure MCP Servers").
2. Add this entry under `mcpServers`, keeping any servers already there:

```json
{
  "mcpServers": {
    "llm-prices": {
      "type": "streamableHttp",
      "url": "https://prices.tensorust.com/mcp",
      "timeout": 60,
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Save the file. Cline connects on its own; no restart is needed.

Notes:

- Keep `"type": "streamableHttp"`. Cline treats an entry with a `url` and no `type` as a legacy SSE server, and this endpoint does not serve SSE.
- Do not add an `Authorization` header unless the user gives you a key. With a key, add `"headers": { "Authorization": "Bearer lpp_live_..." }` to the same entry.

## Check that it works

After saving, the server should show as connected. Ask Cline to call `get_price` with `{"model": "gpt-4o"}`. It returns the input and output price per 1M tokens and the date it was checked.

From a shell:

```bash
curl -s -X POST https://prices.tensorust.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
```

## Other clients

Claude Code: `claude mcp add --transport http llm-prices https://prices.tensorust.com/mcp`

Cursor, Windsurf and most other clients take the same URL. One-click buttons: https://tools.tensorust.com/mcp#llm-prices
