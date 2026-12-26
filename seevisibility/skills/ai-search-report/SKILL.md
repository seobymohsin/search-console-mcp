---
name: ai-search-report
description: Report on a site's Google AI Overviews and AI Mode performance from Search Console (clicks, impressions, share of all search, winning pages, countries, devices, trend). Use when someone asks about AI Overviews, AI Mode, generative AI search traffic or how AI is affecting their Google traffic.
argument-hint: "[site] [days]"
---

# Google AI Overviews and AI Mode report

Use the See Visibility Search Console tools. Arguments: $ARGUMENTS.

Facts to keep straight: Google reports AI feature numbers from 2026-05-18 on. They cover AI Overviews and AI Mode (surface `web`), Lens and Circle to Search answers (`webMultimodal`) and Discover's AI features (`discover`). There are no queries and no positions for AI features, only pages, countries, devices and dates.

1. `get_ai_search_performance` with `dimension: "date"` for the trend, then `dimension: "page"` (limit 20), `"country"` and `"device"`.
2. `get_performance_summary` for the same window to set AI numbers against all search.
3. For the top AI pages, `get_top_queries` with `page_contains` shows the regular searches the page ranks for, which hints at the questions AI answers cite it for (say that this is an inference).
4. Compare AI CTR with the site's overall CTR: lower AI CTR on pages that lost overall clicks suggests the AI answer satisfies the search without a click.

Report: headline (AI clicks, impressions and share of all search, with change), the pages that win in AI answers and what they have in common (format, depth, freshness, structured answers), pages with AI impressions but few clicks (make the page the obvious next click: unique data, tools, comparisons), and three recommendations.
