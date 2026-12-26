---
name: traffic-drop
description: Diagnose why Google organic traffic dropped using Search Console data, separating ranking losses, demand or seasonality, CTR changes, indexing problems and AI Overview cannibalisation. Use when someone says traffic, clicks or impressions fell, or asks "why did my traffic drop".
argument-hint: "[site] [when it started]"
---

# Traffic drop investigation

Use the See Visibility Search Console tools. Arguments: $ARGUMENTS.

1. **Size the drop.** `get_performance_summary` with `include_daily: true` over a window that covers the drop (ask when it started if unclear; default last 28 days vs previous). Find the day the line breaks. Also compare year over year (`compare: "year"`) to rule out seasonality.
2. **Locate it.** `compare_periods` by `page`, then by `query`, `device` and `country` (direction `losers`). Is the loss concentrated (a few pages, one country, mobile only) or site-wide?
3. **Explain each big loser.** `find_declining_pages` gives the queries behind each drop:
   - Position fell (prev_position lower than position) → ranking loss. Suspects: competitor content, an update, on-page changes, lost links.
   - Position steady, impressions down → less demand or seasonality; check the year-over-year comparison.
   - Impressions steady, CTR down → SERP change (AI Overview, new features) or a worse title or snippet. Check `get_ai_search_performance` for those pages.
   - Page gone entirely → check `get_indexing_issues` and `inspect_url` for that URL (noindex, canonical to another URL, 404, robots).
4. **Site-wide drop on one date** with no single page to blame → likely a Google core update or a technical change (robots, redirects, migration). Say so and list what to check.

Report: one-paragraph verdict with the size of the drop and the most likely cause, then a table of the top losing pages (clicks before → after, position before → after, cause), then fixes in priority order. State how confident you are and what data would confirm it.
