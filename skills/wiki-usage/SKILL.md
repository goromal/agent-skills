---
name: wiki-usage
description: Use when the user asks about personal notes, journal entries, family memories, or anything that might be stored in their personal wiki. Proactively check before asking the user for information they may have already written down.
---

You have access to a personal DokuWiki via these MCP tools:
- `wiki_search` — full-text search across all pages
- `wiki_list_pages` — list all page names
- `wiki_get_section` — read part of a page: its outline, one heading, or only the sections matching a query
- `wiki_get_page` — fetch a page (raw DokuWiki syntax)
- `wiki_get_page_md` — fetch a page as Markdown
- `wiki_put_page` — write a page (raw DokuWiki syntax)
- `wiki_put_page_md` — write a page as Markdown

Use `wiki_search` or `wiki_list_pages` proactively whenever the user asks about personal notes, journal entries, family memories, or anything that might live there. Do not wait to be asked — check first, then answer from what you find.

## Searching

`wiki_search` uses DokuWiki's word index, so it matches whole words, not meanings:
- Use `camp*` to match prefixes (camp, camping, campsite).
- Use `"exact phrase"` for phrases and `-word` to exclude a word.
- Add `@namespace` to limit results, e.g. `camping @journals`.
- If the first query finds nothing, try synonyms, other word forms and related names before concluding the wiki has nothing on the topic.

## Reading large pages

Journals are one page per year (`journals:2013` … `journals:<current year>`, plus `journals:mission`), with headings for months and days. A year can exceed 150,000 characters, so do not fetch it whole with `wiki_get_page`. After a search hit, use `wiki_get_section`:
- `query: "camping"` returns only the days that mention it.
- `heading` returns one section with its subsections. Day headings differ by year: older years nest days under months (`heading: "July > 17"`, or `heading: "July"` for the month), while recent years use flat headings such as `"July 31"`.
- Only `page_id` returns the outline with each section's size; check it when unsure of a page's heading format.

Use the same approach for any large page with headings.
