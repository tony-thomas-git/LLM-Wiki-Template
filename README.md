# LLM Wiki

> **The core value:** the wiki is a *pre-compiled context payload*. Rather than re-reading a sprawling corpus on every query, the LLM loads a small, dense, interlinked synthesis that preloads a coherent understanding of the entire corpus — for a tiny fraction of the tokens. Cheap to consume, comprehensive in reach.

An LLM-maintained knowledge base — an implementation of [Andrej Karpathy's LLM Wiki pattern](vault/raw/karpathy-llm-wiki-gist.md).

Instead of RAG (upload files, retrieve chunks, re-derive an answer on every query), the LLM **incrementally compiles a persistent, interlinked wiki** that sits between users and raw sources. Knowledge is compiled once and kept current — cross-references, contradiction flags, and synthesis already exist by query time. Sources are curated and questions are asked; the LLM handles the bookkeeping.

> Obsidian is the IDE, the LLM is the programmer, the wiki is the codebase.

## How it works

Three layers, all under [`vault/`](vault/):

| Layer | Path | Owner | Rule |
|-------|------|-------|------|
| **Raw sources** | [`vault/raw/`](vault/raw/) | You | Immutable source of truth. The LLM reads, never edits. |
| **The wiki** | [`vault/wiki/`](vault/wiki/) | The LLM | Interlinked markdown pages. The LLM creates, updates, restructures. |
| **The schema** | [`vault/CLAUDE.md`](vault/CLAUDE.md) | Both | The operating contract — page format, ingest/query/lint workflows. Co-evolved over time. |

Activity is tracked in [`vault/logs/`](vault/logs/) (`CHANGELOG.md` human-readable, `ingest-log.md` machine-grep).

## Operations

- **Ingest** — Drop a source in `raw/` and tell the LLM to process it. It reads the source, plans, then creates/updates pages, cross-links them, checks for contradictions, updates the index, and logs the ingest. One source can touch 10–15 pages.
- **Query** — Ask a question. The LLM consults the wiki first (via [`index.md`](vault/wiki/index.md)), synthesizes an answer with citations, and can file good answers back as new pages.
- **Lint** — Periodically health-check the wiki: contradictions, stale claims, orphan pages, missing cross-references, gaps worth researching.

## Getting started

1. Open [`vault/`](vault/) as an [Obsidian](vault/wiki/obsidian.md) vault.
2. Open your LLM agent (e.g. Claude Code) in this repo. It reads [`vault/CLAUDE.md`](vault/CLAUDE.md) on entry, which defines the full operating contract.
3. Add a source to [`vault/raw/`](vault/raw/) and say *"I added a new source"* to begin an ingest.

The wiki is just a git repo of markdown files — you get version history, branching, and diffing for free.

## Current focus

The vault is currently seeded with sources about the LLM Wiki concept itself (Karpathy's guide and related transcripts). The schema is topic-agnostic — narrow it to your own domain by editing §1 of [`vault/CLAUDE.md`](vault/CLAUDE.md).

## Reference

- Concept document: [`vault/raw/karpathy-llm-wiki-gist.md`](vault/raw/karpathy-llm-wiki-gist.md)
- Schema & operating rules: [`vault/CLAUDE.md`](vault/CLAUDE.md)
