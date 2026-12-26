---
name: quick-wins
description: Find the fastest SEO wins in Search Console data, such as striking-distance keywords on page two, low-CTR top rankings that need better titles, and pages to refresh. Use when someone asks what to optimise next, for low-hanging fruit, or for an SEO to-do list.
argument-hint: "[site] [number of items]"
---

# SEO quick wins

Use the See Visibility Search Console tools. Arguments: $ARGUMENTS (default 10 items).

1. `find_quick_wins` for the last 28 days (add `branded: "non_branded"` if brand terms are set, so brand searches don't crowd the list).
2. For striking-distance rows, group by page: one page often ranks 4 to 20 for several related searches, and one refresh helps them all. Use `get_top_queries` with `page_contains` for that page to see its full query set.
3. For low-CTR rows, read the query intent and draft a better title (under 60 characters) and meta description (under 155) that match it. Do not promise rankings.
4. Add `find_declining_pages` (limit 5) as "refresh candidates" if any page lost more than 20% of its clicks.

Output a numbered list, best first. Each item: page, target searches with impressions and position, the change to make, and the estimated extra clicks if it reached the next position (use typical CTRs: position 1 about 27%, 2 about 15%, 3 about 10%, 4 to 5 about 6%, 6 to 10 about 2 to 4%). Keep each item to three lines.
