# SearXNG + MCP Server

Self-hosted privacy-respecting web search with MCP (Model Context Protocol) support for AI assistants.

## What's Included

- **SearXNG** - Privacy-respecting metasearch engine
- **MCP Server** - HTTP transport server for AI assistant integration

## Quick Start

```bash
# Clone the repo
git clone https://github.com/your-username/searxng-mcp.git
cd searxng-mcp

# Copy and customize settings
cp settings.yml.example settings.yml

# Start services
docker compose up -d
```

## Services

| Service | Port | Description |
|---------|------|-------------|
| SearXNG | 8080 | Web search UI |
| MCP Server | 3100 | MCP HTTP endpoint |

## MCP Configuration

Add to your MCP client config:

```json
{
  "mcpServers": {
    "searxng": {
      "url": "http://localhost:3100/mcp"
    }
  }
}
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SEARXNG_BASE_URL` | `http://localhost:8080` | Public URL for SearXNG |

## License

MIT
