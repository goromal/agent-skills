---
name: folio-usage
description: Use when reading, searching, highlighting, tagging, or annotating books in the folio app via the folio MCP tools (mcp__folio__*), or when making anything that cites or links to a book in folio (a timeline, summary, HTML page, note, wiki page, task). Covers how to build links that open folio at a passage, chapter or paragraph, the book/chapter/block model, and the highlight → tag → note workflow, including the non-obvious text→block mapping step.
---

folio is a personal reading app. The `mcp__folio__folio_*` tools let you read a book's text, locate passages, and attach highlights, tags, and notes that show up in the user's live reader.

## Data model

- **book → chapter → block.** A *block* is one paragraph of prose (a quoted extract is its own block).
- Highlights, tags, and notes never attach to raw text — they attach to a **passage**, which is a span defined by `(start_block, start_off) → (end_block, end_off)`.
- To highlight a whole paragraph, make a passage over a single block with `start_off = 0` and a large `end_off` (see below).

## Orientation

```
folio_list_books                      # -> [{id, title, author}]
folio_get_toc(book_id)                # -> chapters [{id, title, first_block_id}]; if a title
                                      #    is a filename, the real one is the first line
                                      #    of the chapter text
folio_goto(block_id | passage_id)     # move the user's live reader view
```

## Reading text

`folio_get_section_text(book_id[, chapter_id])` returns plain text **with no block IDs**.

- The payload is a JSON string with escaped newlines. Decode it, then split on `\n\n` to get paragraphs.
- A whole-book pull (`book_id` only) is ~1 MB and will overflow the tool result to a file. **Do not read it into context** — `grep`/slice it on disk. Splitting into paragraphs and matching keyword sets is a cheap way to survey the entire book.
- Quoted extracts appear **2–3 times consecutively** in the text (an ingestion quirk — see Gotchas).

## Mapping text → block_id (the key step)

`folio_get_section_text` gives you *what* to highlight but not *where*. Two ways to get the `block_id`:

```
folio_get_blocks(book_id[, chapter_id])   # -> [{id, chapter_id, text, ...}] WITH ids
folio_search(book_id, query, limit)       # -> ranked [{block_id, chapter_id, snippet, url}]
```

- `folio_get_blocks` is the direct route — same text as `get_section_text` but each block carries its `id`. Match your target paragraph to a block and take its `id`.
- `folio_search` is faster when you already know a distinctive word. It is **FTS5 with AND semantics**: multi-word natural-language queries almost always return `[]`, so use **single distinctive keywords** (or a few words you know co-occur in the same paragraph).
- Either way, quoted extracts appear as **duplicate blocks** (2–3 identical consecutive ids). Use the **lowest** id.
- A search snippet is enough to confirm the right block; for argument/context judgement, grep the on-disk section text instead.

## Linking to a place in a book

Every paragraph already has a permanent link. **Making one is string formatting: it writes nothing, needs no lease, and needs no passage.** When you produce something about a book, link its claims, quotes and events this way without being asked how.

| To open | Link |
| --- | --- |
| a paragraph (**the default**) | `https://ats.local/folio/#/block/<block_id>` |
| a chapter | `https://ats.local/folio/#/block/<first_block_id>`, from `folio_get_toc` (null if the chapter has no text) |
| an existing passage, with its highlight and notes panel | `https://ats.local/folio/#/passage/<passage_id>` |
| a book, wherever the user last left off | `https://ats.local/folio/#/book/<book_id>` |

- **Where ids come from:** `folio_get_blocks` gives each paragraph's `id`. `folio_search` hits, `folio_get_passage` and `folio_create_passage` return a ready-made `url`; use it as is. If a `url` starts with a different address than `https://ats.local/folio/`, use that address for all your links.
- **Block or passage?** Use a block link unless the user already highlighted or annotated that spot, or wants you to. Never create passages just to have something to link to: they clutter the user's book, need the lease, and the link dies if one is deleted.
- **Web or app link?** Use the `https://` links above unless asked otherwise. They work on every device, the user's phone included. `folio://block/<id>` and `folio://passage/<id>` open the desktop app instead (or the web page if the app can't show it), but do nothing on a device without the app. There is no `folio://book/`.
- Never link to `localhost`, even if that is the API address you use, or to `/book/<id>?focus=...`, which is folio's internal form.
- Keep the `#` as it is; don't encode it. Following a link does not lose the user's reading place.
- Links work until the book is deleted; adding it again gives it new ids.

### Example: an HTML timeline with a link per event

1. `folio_list_books` for the `book_id`, then `folio_get_toc` for the chapters.
2. `folio_get_blocks(book_id, chapter_id)` chapter by chapter. Read for events, and note the `id` of the paragraph where each one happens. (Search finds a name or date you already know; it won't find events for you.)
3. Write one entry per event, with the link on it:

   ```html
   <li>
     <time>1805</time> The army crosses the river.
     <a href="https://ats.local/folio/#/block/4211" target="_blank" rel="noopener">Read the passage</a>
   </li>
   ```

4. Check before handing it over: every linked id is one you saw in `folio_get_blocks` **for this book**, and that paragraph's text really describes the event. Never guess an id or work one out by counting. With many events, keep `{event, block_id, quote}` in a data file, generate the HTML from it with a script, and have the script confirm that each quote is in its block's text.

In Markdown (notes, wiki, tasks): `[Read the passage](https://ats.local/folio/#/block/4211)`. In a folio note, such a link opens in place.

## Highlight / tag / note recipe

```
p = folio_create_passage(book_id, start_block=B, start_off=0, end_block=B, end_off=20000)
folio_add_highlight(passage_id=p.id, color="yellow")   # palette: yellow, green, blue, pink, red
folio_add_tag(passage_id=p.id, name="SomeTag")
folio_add_note(passage_id=p.id, body="...")            # note attaches to exactly one of
                                                       # passage_id | chapter_id | book_id
```

- `end_off` past the end of the block **clamps to the block end**, so a large constant (e.g. `20000`) reliably selects "the whole paragraph." Because `start_block == end_block`, the highlight can never bleed into a neighbouring block.
- Do the `create_passage` calls first (they return the ids), then batch the highlight/tag/note calls.
- **Note bodies render as Markdown** in the reader UI (the passage panel and the Notes page), so `folio_add_note` bodies may use Markdown — headings, `**bold**`/`*italic*`, `` `code` ``, fenced code blocks, links, blockquotes and nested lists. Summaries render the same way. Plain text still works unchanged.

## Deleting a book: only with explicit approval

Deleting a book is permanent and takes every highlight, note, and tag in it. There is deliberately no MCP tool for it.

- Never delete a book on your own initiative, including to fix, re-ingest, or de-duplicate it. Prefer asking the user to do it in the library UI.
- If the user asks you to, first show them the exact title and the counts from `GET /books/{id}/deletion-impact`, and wait for an explicit yes to that specific book. A general request such as "clean up my library" is not approval.
- Only then call `DELETE /books/{id}?confirm_title=<exact title>`. Without the exact title it returns `428`. That response is a stop sign, not an instruction to retry.
- Never work around the guard: no SQL on `folio.db`, no writing `book_delete_confirmations` rows, no dropping triggers, no replacing the database file.

## Gotchas

- **`folio_get_passage` does NOT return resolved text** — only anchors plus attached `highlights`/`tags`/`notes`. Verify a highlight landed by checking those fields, not the text.
- **Cleanup exists but is coarse.** `folio_delete_passage` removes a passage and its highlights/tags/notes; `folio_delete_highlight`, `folio_delete_tag`, and `folio_delete_note` remove individual items. Still, prefer not to create throwaway/test passages against real content.
- **Block duplication is upstream data, not a search bug.** Picking the lowest of the duplicate `block_id`s highlights the copy the reader sees first.
