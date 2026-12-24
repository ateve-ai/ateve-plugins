# Ateve Plugin

Official Ateve Search plugin for **Codex** and **Claude Code**.

Connects directly to Ateve's hosted remote MCP server (`https://mcp.ateve.ai/mcp`) with zero local Node.js or Docker setup required, and bundles the `ateve-search` skill so your coding agent knows when and how to search the web and fetch full Markdown pages with citations.

## Included Components

- **Remote MCP Server (`ateve`)**: Streamable HTTP endpoint at `https://mcp.ateve.ai/mcp` with OAuth 2.1 discovery (`https://app.ateve.ai`).
  - `ateve_web_search` — Web search with snippets, highlights, date range, and domain filters (free tier available without an API key).
  - `ateve_fetch` — Clean Markdown page extraction for known URLs (free tier available without an API key).
  - `ateve_image_search` — Image search with source pages (requires sign-in or API key).
  - `ateve_video_search` — Video search with watch pages (requires sign-in or API key).
  - `ateve_jev` — Structured choice, score, and yes/no evaluation (requires sign-in or API key).
- **Skill (`ateve-search`)**: Guides the agent to use Ateve for live documentation, debugging, release notes, and cited research.

## Authentication

Sign in with your Ateve account when prompted by Codex or Claude Code (OAuth), or configure an API key from [app.ateve.ai](https://app.ateve.ai/). See [docs.ateve.ai/get-started/mcp](https://docs.ateve.ai/get-started/mcp).
