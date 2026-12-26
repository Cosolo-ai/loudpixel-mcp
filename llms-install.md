# Install LoudPixel MCP

LoudPixel is a hosted remote MCP server over Streamable HTTP with OAuth 2.1 sign-in in the browser. No API key or local install is required.

- **Endpoint:** `https://loudpixel.ai/mcp`
- **Transport:** Streamable HTTP (`http`)
- **Authentication:** OAuth 2.1 + PKCE `S256` (browser sign-in on first call)

## Claude Code
```bash
claude mcp add --transport http loudpixel https://loudpixel.ai/mcp
```

## Cursor / VS Code / Windsurf / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "loudpixel": {
      "url": "https://loudpixel.ai/mcp"
    }
  }
}
```

## Verify setup
After connecting and signing in through the browser prompt, call `loudpixel_explain` to inspect engine coverage, capabilities, and plans.
