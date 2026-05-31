---
type: meta
sources: []
updated: 2026-05-31
tags:
  - status/draft
  - scope/example
---

# Scope Vocabulary

> **Summary.** Documents the open-vocab `scope/*` tag values used in this
> vault. Per §4.5.3 of [CLAUDE.md](../../CLAUDE.md), every wiki page needs
> at least one `scope/*` tag — define your slugs here.

Pick slugs for your project (typically your product name kebab-cased, or
distinct sub-areas like `v1`, `v2`, `infra`, `research`). Use each slug as
`scope/<slug>` in every relevant page's tags. List your scope vocabulary
in the table below.

| Tag | Meaning |
|---|---|
| `scope/example` | Placeholder used by template scaffolding (this page, `index.md`, `contradictions.md`, `example-page.md`). Delete once you replace those scaffolding files with real content. |

## Optional extra axes

The template contract requires `status/*` and `scope/*`. Forkers may add
other tag axes at their discretion — common ones include `layer/*` (e.g.
`layer/api`, `layer/ui`, `layer/db`), `domain/*`, or `team/*`. If you adopt
an extra axis, document it here so the vocabulary stays consistent.
