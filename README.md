# Thirdwatch MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-thirdwatch-dev-thirdwatch-mcp-server-c8e48d5b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-thirdwatch-dev-thirdwatch-mcp-server-c8e48d5b)

Thirdwatch MCP is a hosted remote MCP server that gives your AI assistant live public web data: jobs, candidates, company employees, local businesses, reviews, products and Indian property listings, with links back to the source.

- **Endpoint:** `https://mcp.thirdwatch.dev/mcp` (Streamable HTTP)
- **Auth:** OAuth sign-in, or a Thirdwatch API key as a bearer token ([get a key](https://thirdwatch.dev/dashboard/keys))
- **Official MCP Registry:** `dev.thirdwatch.mcp/research`
- **Website and setup guide:** https://thirdwatch.dev/mcp

This repository documents the hosted server. There is nothing to install or run locally.

## Connect

### Claude
Open Customize → Connectors → Add → Add custom connector. Name it Thirdwatch, enter `https://mcp.thirdwatch.dev/mcp`, and authorize your Thirdwatch account when asked.

### Cursor, Claude Code and other MCP clients
Add a remote (HTTP) server with the URL `https://mcp.thirdwatch.dev/mcp`. Clients that support OAuth will ask you to sign in. Clients that use headers can send `Authorization: Bearer <your Thirdwatch API key>`.

```json
{
  "mcpServers": {
    "thirdwatch": {
      "url": "https://mcp.thirdwatch.dev/mcp"
    }
  }
}
```

First call to try: ask your assistant to run `get_account_info`, then `estimate_cost` for a search before fetching data.

## Tools (14)

3 free helpers:

| Tool | What it does |
| --- | --- |
| `professional_search` | Suggests the right tool for your question. Does not fetch data. |
| `estimate_cost` | Previews the credit cost of any tool call before running it. |
| `get_account_info` | Current credit balance and recent usage. |

11 data tools:

| Area | Tool | What it does |
| --- | --- | --- |
| Talent | `search_jobs` | Cross-platform job search. |
| Talent | `search_candidates` | Candidate finder by skills, seniority and location. |
| Talent | `get_company_employees` | Employees of a company, with an optional title filter. |
| Competitive | `competitive_snapshot` | Company brief from review, hiring and news sources. |
| Competitive | `brand_sentiment` | Review, discussion and news data for a brand. |
| Business | `search_businesses` | Local business search (country `IN` adds JustDial and IndiaMART). |
| Business | `verify_business` | GST and Maps cross-check for one business. |
| Business | `enrich_company` | Reviews and employer ratings for one company. |
| Ecommerce | `search_products` | Products across Amazon, AliExpress, Flipkart, Noon and Shopify stores. |
| Real estate | `search_properties` | Indian listings from NoBroker, MagicBricks, 99acres and CommonFloor. |
| Real estate | `analyze_property_market` | Median, p25, p75, listing counts and optional rent yield. |

Availability varies by tool and geography. Use `tools/list` for current argument types.

## Pricing

New accounts get 100 free credits with no card. After that, one-time credit packs: $5 for 500, $15 for 2,000, $50 for 10,000. No subscription. See https://thirdwatch.dev/pricing.

## More from Thirdwatch

- 300+ ready-made web scrapers on the Apify Store: https://apify.com/thirdwatch
- Scraper catalog: https://thirdwatch.dev/actors
- Developer docs and agent guide: https://thirdwatch.dev/docs
- Agent skills for web scraping: https://github.com/thirdwatch-dev/scraping-skills

Support: support@thirdwatch.dev
