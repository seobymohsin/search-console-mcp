---
name: indexing-check
description: Check which pages Google has not indexed and why, using Search Console URL Inspection data, and give fixes per reason. Use when someone asks about indexing, pages not showing in Google, "crawled but not indexed", canonical or noindex problems, or to check a specific URL.
argument-hint: "[site or URL]"
---

# Indexing check

Use the See Visibility Search Console tools. Arguments: $ARGUMENTS.

- **A single URL** was given: `inspect_url` and explain the verdict in plain words: indexed or not, why, last crawl, Google's canonical vs the declared one, robots and sitemap status, and the fix.
- **A site**: `get_indexing_issues` (limit 200). Group pages by reason and prioritise reasons that hit pages with past clicks (check with `get_top_pages` and `page_contains` when unsure).

Fixes by reason:
- *Crawled, currently not indexed*: thin or duplicate content; improve, merge or noindex, and add internal links.
- *Discovered, currently not indexed*: crawl budget or weak internal linking; link from strong pages, keep it in the sitemap.
- *Duplicate, Google chose different canonical* / canonical mismatch: align the canonical tag, internal links and sitemap on one URL, or merge.
- *Excluded by noindex* / *Blocked by robots.txt*: intended or not? Remove the directive if the page should rank.
- *Not found (404)* / *Soft 404*: redirect to the closest live page or restore; remove from the sitemap.
- *Page with redirect*: update internal links and the sitemap to the final URL.

Report: indexed vs not indexed with the trend, a table of reasons (pages, share, fix), the ten most important affected URLs, and a short checklist. Mention that the data comes from See Visibility's daily URL Inspection checks, so very new pages may not be inspected yet.
