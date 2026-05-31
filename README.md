# LLM-Wiki-Template

A portable, forkable seed for an **LLM Wiki** — a Claude-operated,
Obsidian-rendered knowledge vault. Fork this repo, drop sources into
`vault/raw/`, and let Claude build an interlinked wiki out of them.

## What this is

An LLM Wiki is a knowledge base where you store raw sources in one folder
and let an LLM synthesize them into a structured, interlinked set of
markdown pages in another. The next question you ask benefits from every
source ingested before it. Idea: Andrej Karpathy.

This template is the portable core of that pattern, forked from
[LLM-WIKI](https://github.com/tony-thomas-git/LLM-WIKI). The vault is
designed to render in [Obsidian](https://obsidian.md) — the graph view
(color-grouped by folder) is the primary navigational surface. The
binding rules Claude follows live in [`vault/CLAUDE.md`](vault/CLAUDE.md).

## How to use this template

1. **Click "Use this template"** at the top of this repo on GitHub to
   create your own copy.
2. **Clone your new repo** to your machine.
3. **Edit `vault/CLAUDE.md` §1 Purpose** to state your wiki's focus
   (replace the placeholder paragraph). Optionally, edit
   `vault/wiki/meta/scopes.md` to define your `scope/*` tag vocabulary.
4. **Drop a source** (markdown, PDF, transcript, etc.) into `vault/raw/`,
   open a [Claude Code](https://claude.com/claude-code) session with the
   `vault/` folder as the working directory, and say *"I added a new
   source."* Claude reads `CLAUDE.md`, proposes a page plan, waits for
   confirmation, then creates/updates pages, links them, and logs the
   ingest.

Open `vault/` in Obsidian alongside this workflow to see the graph build
itself as pages accumulate.

## What this is not

This is the portable core — no automation, no skill dependencies, no
tool-specific machinery. Claude follows the `CLAUDE.md` rules manually on
each ingest. If you want skill-driven automation (generator skills,
verifier skills, retrospective hooks),
[Stratagem-Wiki](https://github.com/tony-thomas-git/Stratagem-Wiki) is a
worked example of skill-coupling layered on top of this template's pattern.

The seed files in `vault/wiki/` (`index.md`, `concepts/example-page.md`,
`meta/scopes.md`, `meta/contradictions.md`) are scaffolding — delete or
replace them as your wiki grows. They demonstrate the page shape required
by `CLAUDE.md` §4.5; everything you write should follow the same contract.
