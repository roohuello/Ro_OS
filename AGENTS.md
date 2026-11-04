---
tags: 
created: Mon, 02-Nov-2026, 11:24 pm
modified: Mon, 02-Nov-2026, 11:25 pm
---
# AGENTS.md

## Pages
- Start each note with `# Title`.
- Then the page description as a callout:
  `> [!note]`
  `> Description.`
- Then `---`, then the page body.
- No additional `---` dividers in the body.
- Preserve source text verbatim: wording, order, punctuation, headings, lists, links.
- Do not rewrite, summarize, or reflow.
- Adapt only Notion wrapper syntax to Obsidian.

## Metadata
- Keep `tags`, `created`, `modified`.
- No `aliases`, `notion_id`, or Notion URLs.
- Tags: lowercase topic tags.

## Paths
- Category overview notes live inside category folders as `_Category.md`.
- `_Category.md` MOCs inherit their category folder's Iconize icon and color.
- MOC links are bulleted lists, one per line.
- Root pages stay at root (e.g. `Profile.md`).
- No `Databases/`, templates, or Canvas.

## Databases
- One standalone `.base` per real Notion database.
- Store each Base and its row notes in `_bases/<Category> - <Database>/`.
- Skip linked database views and empty duplicates.
- Exception: a database chosen as a single Markdown table stays on its page note (e.g. `Todos.md`, `Career/Job Hunt/Companies.md`); no `.base`.
- In `.base` `order`/`sort`, use bare property names (e.g. `Category`); `note["..."]` works in filters/formulas only.
- Row note filenames and H1 use the `Model` value; `Item` keeps the item type.

## Attachments
- Store non-catalog attachments in the folder of the page that references them.
- Product-catalog images may use external URLs; never use Notion-hosted signed URLs.
- Do not keep local image copies when a stable external source exists.

## Migration
- Migrate one category at a time.
- Validate exact text, counts, truncation, links, and absence of Notion URLs.
- Assign Iconize icons to visible folders/files.
