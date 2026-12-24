# Ateve Plugin

Official Ateve Search plugin for **Codex** and **Claude Code**.

Connects directly to Ateve's hosted remote MCP server (`https://mcp.ateve.ai/mcp`) with zero local Node.js or Docker setup required, and bundles the `ateve-search` skill so your coding agent knows when and how to search the web and fetch full Markdown pages with citations.

## Included Components

- **Remote MCP Server (`ateve`)**: Streamable HTTP endpoint at `https://mcp.ateve.ai/mcp` (works out of the box without registration or an API key for web search and URL fetching; supports OAuth 2.1 / Bearer API key for full tool access).
  - `ateve_web_search` — Web search with snippets, highlights, date range, and domain filters (no sign-up or API key required).
  - `ateve_fetch` — Clean Markdown page extraction for known URLs (no sign-up or API key required).
  - `ateve_image_search` — Image search with source pages (requires sign-in or API key).
  - `ateve_video_search` — Video search with watch pages (requires sign-in or API key).
  - `ateve_jev` — Structured choice, score, and yes/no evaluation (requires sign-in or API key).
- **Skill (`ateve-search`)**: Guides the agent to use Ateve for live documentation, debugging, release notes, and cited research.

## Authentication

No authentication is required to start using `ateve_web_search` and `ateve_fetch`. To unlock higher rate limits and `ateve_image_search`, `ateve_video_search`, and `ateve_jev`, sign in with OAuth when prompted or configure an API key from [app.ateve.ai](https://app.ateve.ai/). See [docs.ateve.ai/get-started/mcp](https://docs.ateve.ai/get-started/mcp).
