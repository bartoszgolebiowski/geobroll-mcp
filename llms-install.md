# Installing GeoBroll MCP in Cline

1. Get a free 3-render API token at https://geobroll.com/#connect (Google/YouTube or TikTok SSO).
2. Add the remote MCP server in Cline's `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "geobroll": {
      "url": "https://geobroll.com/mcp",
      "type": "streamableHttp",
      "headers": {
        "Authorization": "Bearer gm_live_YOUR_API_KEY"
      }
    }
  }
}
```
