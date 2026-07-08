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
| *(+1 more — fill in)* | |

**Resources** — `resource://market/topics`: curated research topic list agents can pull as context

**Prompts** — reusable research prompt template(s)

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
