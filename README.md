# LLM Pulse MCP Server

> AI search visibility data for AI agents. Connect [LLM Pulse](https://llmpulse.ai) to Claude, Cursor, VS Code and any [Model Context Protocol](https://modelcontextprotocol.io/) client to query brand visibility, mentions, citations, share of voice and AI-referred traffic across ChatGPT, Perplexity, Gemini and Google AI Overviews.

LLM Pulse is an all-in-one AI search platform (GEO/AEO). It exposes its analytics over a REST API and a hosted MCP server. This repository documents the MCP server: how to connect it, what tools it exposes, and how to use it in agent pipelines.

- Website: https://llmpulse.ai
- MCP endpoint: `https://llmpulse.ai/api/v1/mcp` (Streamable HTTP)
- Transport: Streamable HTTP (remote)
- Auth: Bearer API key (same key as the REST API)

## Quick start

### Claude Desktop / Claude Code

```json
{
  "mcpServers": {
    "llm-pulse": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://llmpulse.ai/api/v1/mcp",
        "--header",
        "Authorization: Bearer ${LLMPULSE_API_KEY}"
      ],
      "env": { "LLMPULSE_API_KEY": "your-api-key" }
    }
  }
}
```

### Native remote URL (clients that support Streamable HTTP)

```json
{
  "mcpServers": {
    "llm-pulse": {
      "url": "https://llmpulse.ai/api/v1/mcp",
      "headers": { "Authorization": "Bearer your-api-key" }
    }
  }
}
```

Create an API key in your LLM Pulse account at https://llmpulse.ai.

## What it can do

The server exposes AI-search-visibility tools, including:

- **Projects**: list projects and project details.
- **Metrics**: visibility summary, time series, and share of voice over time.
- **Prompts**: list tracked prompts and their results across AI models.
- **Mentions and citations**: list brand mentions and the source URLs AI engines cite.
- **Competitors**: list competitors and compare visibility.
- **Sources**: top cited domains and pages.
- **AI traffic**: agent and AI-referral traffic to your site.
- **Recommendations**: actionable GEO/AEO recommendations.
- **Models and locales**: available AI models and locales.

It covers ChatGPT, Perplexity, Gemini, Google AI Overviews and more. See the full tool and endpoint reference at https://llmpulse.ai (API docs).

## Why MCP

MCP lets an assistant pull your AI-search data inline: ask "how did our share of voice in ChatGPT change this month, and which competitor gained?" and the agent calls the time-series and share-of-voice tools and answers directly. The same server plugs LLM Pulse into automated reporting and optimization workflows.

## Links

- Product: https://llmpulse.ai
- MCP spec: https://modelcontextprotocol.io/
- API docs: https://llmpulse.ai/api-docs

## License

MIT. See [LICENSE](LICENSE).
