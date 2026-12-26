# Free Google Search Console MCP Server for Claude, Claude Code and ChatGPT

**Search Console MCP by See Visibility** connects your Google Search Console (GSC)
data to your AI assistant. Ask a plain question such as "which pages lost traffic this month?" and get an answer
from your own clicks, impressions, positions and indexing data.

- **Free:** create a sign-in at [seevisibility.com](https://seevisibility.com/sign-up), the service that runs this MCP server
- **Read-only:** it cannot change anything in Google Search Console
- **Hosted:** no Google Cloud project, API key or local server to set up
- **Server URL:** `https://mcp.seevisibility.com/mcp` (sign in with OAuth)

## What is a Google Search Console MCP server?

MCP (Model Context Protocol) is an open standard that lets AI assistants use outside tools and data.
A Google Search Console MCP server, often shortened to GSC MCP, gives your assistant access to your
search performance, so you no longer export spreadsheets and paste them into a chat.

## How to connect Google Search Console to Claude

1. [Create a free account](https://seevisibility.com/sign-up).
2. Add your website, then open **Settings, Integrations** and choose **Connect with Google**.
3. Add the connector to your AI app using one of the options below.

### Claude Code plugin (recommended)

```
claude plugin marketplace add seobymohsin/search-console-mcp
claude plugin install search-console-mcp-by-seevisibility@search-console-mcp
```

Run `/mcp`, pick `plugin:search-console-mcp-by-seevisibility:seevisibility-search-console`, sign in, then type `/search-console`.

### Claude Code, MCP server only

```
claude mcp add --transport http seevisibility-search-console https://mcp.seevisibility.com/mcp
```

### Claude on web and desktop

Open **Settings, Connectors, Add custom connector** and paste `https://mcp.seevisibility.com/mcp`.

### ChatGPT and other MCP clients

Add `https://mcp.seevisibility.com/mcp` as a remote MCP server or custom connector. Your app must support
remote MCP servers with OAuth sign-in. In ChatGPT, custom connectors may need developer mode.

## Ready-made Search Console reports

Type `/search-console` in Claude Code to pick a report for the last 30 days:

| Command | Report |
| --- | --- |
| `/search-console top-pages` | Your top pages by clicks |
| `/search-console errors` | Indexing errors, including noindex pages |
| `/search-console lost` | Pages that lost traffic |
| `/search-console gained` | Pages that gained traffic |
| `/search-console impressions` | Pages with the most impressions |
| `/search-console low-clicks` | Pages people see often but rarely click |

The plugin also includes skills for an SEO audit, traffic drop diagnosis, quick wins,
AI Overviews and AI Mode reporting, and indexing checks.

## What you can ask

- "What are my top search queries in the last 28 days?"
- "Why did my organic traffic drop?"
- "Which keywords are close to page one?"
- "Which pages are not indexed, and why?"
- "How many clicks do I get from AI Overviews and AI Mode?"
- "Compare this month with the previous one."

## MCP tools

| Tool | What it does |
| --- | --- |
| `list_sites` | Lists your connected sites |
| `get_performance_summary` | Clicks, impressions, CTR, position and change over time |
| `get_top_queries`, `get_top_pages` | Best searches and pages, with filters |
| `compare_periods` | Biggest gainers and losers |
| `find_declining_pages` | Pages losing clicks and the searches behind it |
| `find_quick_wins` | Near page-one keywords and low-CTR rankings |
| `get_ai_search_performance` | AI Overviews and AI Mode clicks and impressions |
| `get_indexing_issues`, `inspect_url` | Indexing problems and URL inspection |
| `query_search_analytics` | Custom Search Console queries |

## FAQ

**Is this Google Search Console MCP free?**
Yes. You need a free account at seevisibility.com, which hosts the server.

**Do I need a Google API key?**
No. You connect Google with one sign-in on seevisibility.com.

**Can it change my site or Search Console settings?**
No. It only reads data.

**Where does my data go?**
The hosted service (See Visibility) imports your Search Console data into your account, and your AI app receives the results you ask for.
Read the [privacy policy](https://seevisibility.com/privacy) and [terms](https://seevisibility.com/terms).

**Why are the last few days missing?**
Google's newest data is not final, so 30-day reports end three days ago.

## Troubleshooting

- **Sign-in fails or expires:** remove the server and add it again, or run `/mcp` in Claude Code and sign in.
- **No sites or no data:** connect Google Search Console to your See Visibility account and check that the property is verified.
- **A tool returns an error:** read the message, then try again. Google limits how many URLs can be inspected per day.
- **Still stuck:** email support@seevisibility.com.

---

Google Search Console is a trademark of Google LLC. This project is not affiliated with or endorsed by Google.
The plugin files here are [MIT licensed](./LICENSE).
