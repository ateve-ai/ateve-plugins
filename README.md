# Ateve Plugins

Official Ateve Search plugin marketplace for **OpenAI Codex** and **Anthropic Claude Code**.

## Install in Codex

```bash
codex plugin marketplace add ateve-ai/ateve-plugins
codex plugin add ateve@ateve
```

## Install in Claude Code

```bash
claude plugin marketplace add ateve-ai/ateve-plugins
claude plugin install ateve@ateve
```

Or inside an interactive Claude Code session:

```text
/plugin marketplace add ateve-ai/ateve-plugins
/plugin install ateve@ateve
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
