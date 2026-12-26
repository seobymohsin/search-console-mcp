# Search Console MCP by See Visibility

Your Google Search Console data inside Claude, free with a See Visibility account.

## What you get

**Connector** (remote MCP server at `https://mcp.seevisibility.com/mcp`, sign in with your See Visibility account):

| Tool | What it answers |
| --- | --- |
| `list_sites` | Which sites are connected |
| `get_performance_summary` | Clicks, impressions, CTR, position and the change vs a previous period or last year |
| `get_top_queries`, `get_top_pages` | What people search and which pages win, with page, country, device and branded filters |
| `compare_periods` | Biggest gainers and losers by query, page, country or device |
| `find_declining_pages` | Pages losing clicks and the searches behind each drop |
| `find_quick_wins` | Striking-distance keywords and low-CTR top rankings |
| `get_ai_search_performance` | AI Overviews and AI Mode clicks and impressions, share of all search |
| `get_indexing_issues`, `inspect_url` | Pages Google hasn't indexed and why; live URL inspection |
| `query_search_analytics` | Any other Search Console query |

**Skills** (run them by name or just ask):

- `/search-console` ready-made 30-day reports: `top-pages`, `errors` (including noindex), `lost`, `gained`, `impressions`, `low-clicks`
- `/search-console-mcp-by-seevisibility:seo-audit` full SEO health check
- `/search-console-mcp-by-seevisibility:traffic-drop` why traffic fell
- `/search-console-mcp-by-seevisibility:quick-wins` what to optimise next
- `/search-console-mcp-by-seevisibility:ai-search-report` AI Overviews and AI Mode report
- `/search-console-mcp-by-seevisibility:indexing-check` indexing problems and fixes

## Before you start

1. Create a free See Visibility account at https://seevisibility.com/sign-up.
2. Add your site and connect Google Search Console (Settings, Integrations, Connect with Google).

## Install

**Claude Code**

```
claude plugin marketplace add seobymohsin/search-console-mcp
claude plugin install search-console-mcp-by-seevisibility@search-console-mcp
```

Then run `/mcp`, pick `plugin:search-console-mcp-by-seevisibility:seevisibility-search-console` and sign in.

**Claude (web, desktop, Cowork)**: add it from the Claude directory, or add a custom connector with the URL `https://mcp.seevisibility.com/mcp` (Settings, Connectors, Add custom connector).

**ChatGPT and other MCP clients**: add `https://mcp.seevisibility.com/mcp` as a custom connector or remote MCP server; sign-in is OAuth.

## Privacy

The connector is read-only. It only reads the sites in your See Visibility account, through the Google account you linked there. Remove access any time by disconnecting the connector in your AI app.

[Privacy policy](https://seevisibility.com/privacy) · [Terms of service](https://seevisibility.com/terms) · Support: support@seevisibility.com
