 MarketIntel — FastMCP Market Intelligence Server

An MCP (Model Context Protocol) server that gives AI agents live market-research
capabilities: company profiling, competitor mapping, product portfolio analysis
and pricing snapshots, powered by Tavily search + extraction.

Built with [FastMCP](https://github.com/jlowin/fastmcp) and consumed by an
n8n agent running Google Gemini.

## Architecture

n8n Agent (Gemini) ⇄ MCP Protocol ⇄ MarketIntel Server ⇄ Tavily Search/Extract API

## What it exposes

**5 Tools**
| Tool | Purpose |
|---|---|
| `company_overview` | Founding, HQ, products, business model, recent news |
| `list_competitors` | Competitor mapping incl. upstart challengers, by category/region |
| `product_portfolio` | Portfolio mapping + deep content extraction from product pages |
| `pricing_snapshot` | Pricing intelligence by region/currency |
|  `recent_news_pulse` | Recent news scan for a company over a configurable window (default 30 days) |

**Resources** — `resource://market/topics`: curated research topic list agents can pull as context

**Prompts** — `competitor_analysis_prompt`: reusable competitor-analysis prompt template, parameterised by company, region and category

## Why MCP?

Instead of wiring Tavily calls into one agent, the server exposes research
capabilities over a standard protocol — any MCP-compatible client (Claude
Desktop, n8n, custom agents) can consume the same tools with zero code changes.

## Running it

1. Clone the repo
2. `pip install fastmcp tavily-python python-dotenv`
3. Create a `.env` file: `TAVILY_API_KEY=your-key`
4. `python server.py`

## Built with

Python · FastMCP · Tavily (advanced search + extract) · n8n · Google Gemini

## Run with Docker

The server ships with a `Dockerfile` and `docker-compose.yml`, so it runs identically on any machine with Docker installed — no local Python setup required.

```bash
docker compose up --build
```

The MCP endpoint is then reachable at `http://localhost:8000/sse` for any MCP client. The n8n Research Agent workflow points its MCP Client node at this URL.

Stop with `docker compose down`.

### Notes

- **Secrets stay out of the image.** `TAVILY_API_KEY` is injected at runtime from a local `.env` file; `.dockerignore` excludes `.env` from the build context entirely, and `.gitignore` keeps it out of version control.
- **The server binds `0.0.0.0`, not localhost.** Inside a container, binding to `127.0.0.1` makes the service unreachable from the host even with the port published — `server.py` is configured accordingly.
- **Dependencies install in their own layer** before the source is copied, so editing code doesn't trigger a full reinstall on rebuild.

Verified end-to-end: `curl -i http://localhost:8000/sse` returns `200 OK` with `content-type: text/event-stream` and an MCP endpoint handshake.
