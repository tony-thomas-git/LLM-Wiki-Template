---
type: concept
sources: []
updated: 2026-05-31
tags:
  - status/draft
  - scope/example
---

# The Three Layers

> **Summary.** This vault separates source material from synthesized
> knowledge: `raw/` holds originals, `wiki/` holds Claude-authored
> interlinked pages, and `logs/` records every ingest. The separation is
> what makes the synthesis trustworthy (source: `CLAUDE.md`).

The Karpathy LLM Wiki pattern rests on three folders, each with a distinct
role *(inferred — the schema in `CLAUDE.md` describes the folders, the
"trustworthy synthesis" framing is an interpretation)*:

- **`raw/`** is read-only. Every claim in `wiki/` must trace back to a
  file here. See [[index]] for the wiki's top-level navigation surface.
- **`wiki/`** is editable. Pages are interlinked with `[[wikilinks]]`
  and grouped by `type:` into the 9 folders in §4.5.1. The graph view
  renders these folders as color clusters.
- **`logs/`** is append-only. Every ingest gets recorded; see
  [[future-concept]] for the ingest workflow's full step list (this
  forward-link is intentionally unresolved — it demonstrates how the
  graph renders gaps as faded nodes you can fill in later).

## Why this matters

Storing sources without synthesizing them is a file dump. Synthesizing
without preserving sources is hearsay. Separating the two — and making the
synthesis prove its work via inline citations — is the discipline that
turns ingested material into a knowledge base the next question benefits
from.

## Related

- [[index]]
- [[scopes]]
- [[future-concept]]

---

*Delete this file once you have real content. It exists to demonstrate the
page shape: frontmatter, summary-first body, inline citation, resolved
and unresolved `[[wikilinks]]`, `*(inferred)*` mark, and a `## Related`
section.*
