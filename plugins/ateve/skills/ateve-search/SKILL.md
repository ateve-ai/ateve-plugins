---
name: ateve-search
description: Use Ateve MCP tools for web search, clean Markdown URL fetching, image/video search, and structured evaluations. Trigger whenever you need current documentation, library APIs, error explanations, recent releases, live facts, or full page content from URLs.
---

# Ateve Search

When this plugin is enabled, prefer the bundled `ateve` MCP server (`https://mcp.ateve.ai/mcp`) for external web research and page reading.

## Available MCP Tools

- `ateve_web_search`: Search the web for current documentation, GitHub issues, release notes, news, and technical references. Available without an API key at free tier limits, or with higher limits when authenticated.
- `ateve_fetch`: Read a known URL and return its page title and clean Markdown content. Available without an API key at free tier limits. Use this after `ateve_web_search` when snippets are not enough.
- `ateve_image_search`: Find relevant images and their source pages (requires sign-in or API key).
- `ateve_video_search`: Find relevant videos and their watch pages (requires sign-in or API key).
- `ateve_jev`: Run structured choice, score, or yes/no evaluations (requires sign-in or API key).

## Workflow

1. **Search first**: Call `ateve_web_search` with a concise, targeted query. Use domain filters (such as official docs domains) or date ranges when looking for recent releases or specific library documentation.
2. **Fetch when depth matters**: Call `ateve_fetch` on the most authoritative URL(s) returned by search when you need complete code examples, full specifications, or exact quotes.
3. **Cite sources**: Include clickable source URLs for factual claims, versions, and documentation references retrieved via Ateve.
4. **Authentication**: The hosted Ateve MCP server supports OAuth sign-in (`https://app.ateve.ai`) and API key authentication (`Authorization: Bearer <ATEVE_API_KEY>`). If a tool call reports an authentication error, prompt the user to complete Ateve sign-in in their client.
