---
name: seo-audit
description: Full SEO health check of a site from its Google Search Console data (traffic trend, top pages and queries, pages losing clicks, quick wins, AI Overviews and AI Mode, indexing). Use when someone asks for an SEO audit, a site review, an SEO report or "how is my site doing in Google".
argument-hint: "[site or domain] [days]"
---

# SEO audit from Search Console

You have the See Visibility Search Console tools (`list_sites`, `get_performance_summary`, `get_top_queries`, `get_top_pages`, `compare_periods`, `find_declining_pages`, `find_quick_wins`, `get_ai_search_performance`, `get_indexing_issues`, `inspect_url`, `query_search_analytics`). If they are missing, tell the person to connect the See Visibility connector (https://mcp.seevisibility.com/mcp) and stop.

Arguments: $ARGUMENTS (a site and optionally a window in days; default 28 days).

## Steps

1. **Pick the site.** If no site was given and `list_sites` returns more than one connected site, ask which one. If none is connected, explain how to connect Search Console in See Visibility (Settings, Integrations, Connect with Google) and stop.
2. **Gather data** (run independent calls together):
   - `get_performance_summary` with `include_daily: true` (vs previous period), and again with `compare: "year"` when the site has a year of data.
   - `get_performance_summary` with `branded: "non_branded"` to see organic demand without brand searches (skip if it errors about brand terms).
   - `get_top_pages` and `get_top_queries` (limit 15).
   - `find_declining_pages` (limit 10).
   - `find_quick_wins` (limit 15).
   - `get_ai_search_performance` (dimension `page`).
   - `get_indexing_issues`.
3. **Check, don't guess.** Before calling something a problem, confirm it in the data. For a page that dropped, look at `queries_that_dropped`: lost positions point to ranking loss; stable positions with fewer impressions point to lower demand or seasonality. Use `inspect_url` (sparingly, it has a daily limit) for the one or two most important pages that look deindexed.

## Report format

Write for a busy site owner. Lead with the verdict.

1. **Verdict** (2 to 3 sentences): overall direction with the headline numbers (clicks, impressions, CTR, position, and their change).
2. **What changed**: the biggest movers, with the reason the data supports.
3. **Top 5 actions**, ranked by expected click gain. Each: the page or query, the evidence (numbers), and the concrete fix (title/meta rewrite, content refresh, internal links, consolidation, technical fix).
4. **AI search**: AI Overview and AI Mode clicks, their share of all search clicks, and the pages that win there. Note that Google only reports this from 2026-05-18 and without queries.
5. **Indexing**: count of pages not indexed by reason, and which ones matter (pages with past traffic).
6. **Watch list**: things to re-check in two to four weeks.

Rules: quote numbers as given (CTR is already a percentage). Say "position improved" when `position_gained` is positive. Name the date ranges. Never invent data the tools did not return; say what is missing instead.
