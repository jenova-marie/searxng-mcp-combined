# SearXNG + MCP Setup

Private metasearch engine with Claude Code MCP integration via HTTP transport.

## Quick Start

```bash
docker compose up -d
```

## Endpoints (via Caddy with SPIRE TLS)

| URL | Description |
|-----|-------------|
| https://searxng.rso | Search engine UI |
| https://searxng.rso/mcp | MCP streamable HTTP endpoint |
| https://searxng.rso/health | MCP health check |

## MCP Integration

Add to your Claude Code config (`~/.claude.json` or project `.mcp.json`):

```json
{
  "mcpServers": {
    "searxng": {
      "type": "http",
      "url": "https://searxng.rso/mcp"
    }
  }
}
```

## Available MCP Tools

- **searxng_web_search** - Web search with pagination, time filtering, language selection
- **web_url_read** - Fetch and extract URL content as markdown

## Configuration

- **SearXNG settings**: `./searxng/settings.yml`
- **Redis**: `redis.rso:6379`

## Logs

```bash
docker compose logs -f
```
