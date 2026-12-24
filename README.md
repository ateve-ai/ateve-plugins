# Ateve Plugins

Official Ateve Search plugin marketplace and hosted MCP setup for **Claude Code**, **OpenAI Codex**, and **Cursor**.

> **Keyless by default**: `https://mcp.ateve.ai/mcp` works out of the box without registration or an API key for `ateve_web_search` and `ateve_fetch`. Sign in via OAuth or add a Bearer API key anytime for higher limits and full tool access (`ateve_image_search`, `ateve_video_search`, `ateve_jev`).

## Quick Start (One-Line Keyless MCP)

### Claude Code

```bash
# Option A: Plugin bundle (MCP + ateve-search skill)
claude plugin marketplace add ateve-ai/ateve-plugins
claude plugin install ateve@ateve

# Option B: Direct remote MCP (no API key required)
claude mcp add --transport http ateve https://mcp.ateve.ai/mcp
```

### OpenAI Codex

```bash
# Option A: Plugin bundle (MCP + ateve-search skill)
codex plugin marketplace add ateve-ai/ateve-plugins
codex plugin add ateve@ateve

# Option B: Direct remote MCP (no API key required)
codex mcp add ateve --url https://mcp.ateve.ai/mcp
```

### Cursor

Add to `~/.cursor/mcp.json` (no API key required):

```json
{
  "mcpServers": {
    "ateve": {
      "url": "https://mcp.ateve.ai/mcp"
    }
  }
}
```

## What's Included

- **`plugins/ateve`**: Connects to Ateve's hosted MCP server (`https://mcp.ateve.ai/mcp`) and bundles the `ateve-search` skill for web search (`ateve_web_search`), clean Markdown URL reading (`ateve_fetch`), media search (`ateve_image_search`, `ateve_video_search`), and structured evaluations (`ateve_jev`).

## Documentation & Links

- Website: [ateve.ai](https://ateve.ai/)
- MCP Documentation: [docs.ateve.ai/get-started/mcp](https://docs.ateve.ai/get-started/mcp)
- MCP Server Source: [ateve-ai/ateve-mcp](https://github.com/ateve-ai/ateve-mcp)
- Agent Skills Package: [ateve-ai/ateve-agent-skills](https://github.com/ateve-ai/ateve-agent-skills)

## License

Apache-2.0. See [LICENSE](LICENSE).
