# Lianex — Australian price comparison for AI assistants (MCP)

Compare prices on products sold in Australia — eBay Australia, Amazon, JB Hi-Fi and [more](https://lianex.ai/stores) — in one search.

Lianex helps Australian shoppers find the best price. Ask your AI assistant about a product and Lianex searches its
catalogue of products sold in Australia, showing every seller's current price side by side, with a link to buy.

- Search products by name or description ("cordless vacuum under $400")
- Browse shopping categories
- Open a product with all its sellers and prices
- Compare two products head to head
- Open a comparison someone shared

**Free. No account, no API key.** Prices are in AUD. Website: [lianex.ai](https://lianex.ai) ·
Developer docs: [lianex.ai/developers](https://lianex.ai/developers)

**Server address (Streamable HTTP):** `https://api.lianex.ai/api/public/mcp`

## Add Lianex to your AI app

| App | How |
|---|---|
| **Claude** (web, desktop, Claude Code) | Directory: [claude.ai/directory/connectors/lianex](https://claude.ai/directory/connectors/lianex) → **Add**. Claude Code: `claude mcp add --transport http lianex https://api.lianex.ai/api/public/mcp` |
| **Cursor** | [Add to Cursor](https://cursor.com/install-mcp?name=lianex&config=eyJ1cmwiOiAiaHR0cHM6Ly9hcGkubGlhbmV4LmFpL2FwaS9wdWJsaWMvbWNwIn0=) — or add the `.mcp.json` below to `~/.cursor/mcp.json` |
| **VS Code** (GitHub Copilot) | [Install in VS Code](https://vscode.dev/redirect/mcp/install?name=lianex&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//api.lianex.ai/api/public/mcp%22%7D) — or `code --add-mcp '{"name":"lianex","type":"http","url":"https://api.lianex.ai/api/public/mcp"}'` |
| **Gemini CLI** | `gemini extensions install https://github.com/lianex-ai/lianex-mcp` |
| **ChatGPT** (web) | Plugins → **+** → **Add custom MCP server** → name "Lianex" → Connection: the address above → Authentication: **No authentication** → tick "I understand and want to continue" → **Create as a plugin**, then install it. (Pro, Business, Enterprise/Edu plans) |
| **Any other MCP client** (Antigravity, Windsurf, Cline, Zed …) | The address above, transport Streamable HTTP, no authentication |

```json
{
  "mcpServers": {
    "lianex": { "url": "https://api.lianex.ai/api/public/mcp" }
  }
}
```

Also listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=lianex) as `ai.lianex/lianex`.

## Tools

`lianex_search` · `lianex_browse` · `lianex_browse_by_slug` · `lianex_products` · `lianex_product_by_safe_id` ·
`lianex_resolve_compare` · `lianex_vs` · `lianex_vs_by_slug` · `lianex_share_comparison_by_snapshot_id`

Read-only. Lianex earns from affiliate links: when you buy through a store link, the store may pay Lianex a small fee.
Privacy: [lianex.ai/privacy](https://lianex.ai/privacy) · Terms: [lianex.ai/terms](https://lianex.ai/terms)
