# GeoBroll — Remote MCP Server & Editorial Globe B-Roll API

Deterministic **1080p 30fps H.264 (`yuv420p`) dot-matrix editorial globe MP4 animations** (*Vox / Johnny Harris / The Times* aesthetic) via stateless Remote MCP (`https://geobroll.com/mcp`) and REST API (`https://geobroll.com/api/v1/renders`).

- **Zero headless Chrome / Puppeteer / Remotion / After Effects** (~15s serverless cloud render)
- **Exact `ISO_A3` country borders**, animated geodesic arrows, callout boxes, and multi-stop camera paths (`16:9` & `9:16` Shorts)
- **3 free trial renders** via Google/YouTube or TikTok SSO at [geobroll.com](https://geobroll.com/#connect), then **$5 one-time for 20 clean renders** ($0.25/clip, credits never expire)

## Quick Install

### Claude Code
```bash
claude mcp add --transport http geobroll https://geobroll.com/mcp \
  --header "Authorization: Bearer gm_live_YOUR_API_KEY"
```

### OpenAI Codex CLI
```bash
export GEOBROLL_API_KEY="gm_live_YOUR_API_KEY"
codex mcp add geobroll --url https://geobroll.com/mcp --bearer-token-env-var GEOBROLL_API_KEY
```

### Cursor (`.cursor/mcp.json`) / VS Code (`.vscode/mcp.json`)
```json
{
  "mcpServers": {
    "geobroll": {
      "url": "https://geobroll.com/mcp",
      "headers": {
        "Authorization": "Bearer gm_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Gemini CLI
```bash
export GEOBROLL_API_KEY="gm_live_YOUR_API_KEY"
gemini extensions install https://github.com/bartoszgolebiowski/geobroll-mcp
```

## Tools
1. `list_globe_themes` (0 credits) — Built-in themes (`editorial_light`, `dark_minimal`, `newspaper_sepia`, `blueprint`) and limits.
2. `render_globe_animation` (1 credit) — Submits an async 1080p MP4 render job (`camera_path`, `highlight_countries`, `arrows`, `callouts`, `sequential_points`, `start_delay_sec`, `end_delay_sec`, `arrow_speed`).
3. `get_render_status` (0 credits) — Polls job status and returns a 24-hour S3 Presigned MP4 URL.

## Free n8n Workflow
Import [`n8n/n8n-geopolitics-shorts.json`](./n8n/n8n-geopolitics-shorts.json) into n8n to automate geopolitics YouTube Shorts end-to-end.
