---
name: search-console
description: Ready-made Google Search Console reports for the last 30 days (top pages, indexing errors and noindex pages, pages that lost or gained traffic, most impressions, pages that need more clicks). Use when someone types /search-console or asks for one of these reports.
argument-hint: "[top-pages | errors | lost | gained | impressions | low-clicks] [site]"
---

# Search Console reports

Use the See Visibility Search Console tools. Arguments: $ARGUMENTS (a report name, then an optional site).

If the tools are missing, tell the person to run `/mcp` (Claude Code) or connect the See Visibility connector (https://mcp.seevisibility.com/mcp), sign in, and try again. Stop there.

## Pick the site

If no site was given and `list_sites` shows more than one connected site, ask which one. If none is connected, say: add your site in See Visibility, then Settings, Integrations, Connect with Google. Stop there.

## Pick the report

With no report name, show this menu and ask for a number:

1. `top-pages`: top pages in the last 30 days
2. `errors`: indexing errors, including noindex pages
3. `lost`: pages that lost traffic
4. `gained`: pages that gained traffic
5. `impressions`: pages with the most impressions
6. `low-clicks`: pages that are seen often but clicked too little

A plain request such as "which pages dropped?" counts as naming the report.

## Run it

Pass `site` to every call. "Last 30 days" means `days: 30`, which ends 3 days ago because newer Google data is not final.

- **top-pages**: `get_top_pages` with `days: 30`, `sort_by: "clicks"`, `limit: 20`.
- **errors**: `get_indexing_issues` with `limit: 200`. Show the count for each reason, then the affected pages, with noindex, robots.txt, 404 and canonical problems first. If there is no inspection data yet, say that See Visibility checks pages daily and offer to check specific URLs now with `inspect_url` (it has a daily limit). Never report "no errors" when nothing has been inspected.
- **lost**: `find_declining_pages` with `days: 30`, `limit: 20`. Include the searches behind the biggest drops.
- **gained**: `compare_periods` with `days: 30`, `dimension: "page"`, `direction: "gainers"`, `limit: 20`.
- **impressions**: `get_top_pages` with `days: 30`, `sort_by: "impressions"`, `limit: 20`.
- **low-clicks**: `find_quick_wins` with `days: 30`, then `get_top_pages` with `days: 30`, `sort_by: "impressions"`, `limit: 100`. List pages with many impressions and a CTR well below the site's others, each with the searches from the quick wins and a fix (title, description, or content).

## Answer

Start with one sentence that says what matters most. Then a table of at most 20 rows with the numbers the tools returned, and the date range. End with up to three next actions. Never invent numbers; say what is missing.
