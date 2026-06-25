# LLM Wiki Starter

This repository is a bare starter skeleton for an LLM-maintained wiki based on Andrej Karpathy's LLM Wiki pattern:

https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

The core idea is to keep immutable source material separate from an LLM-maintained Markdown knowledge layer. You provide sources and questions; the agent maintains summaries, concept pages, entity pages, comparisons, syntheses, cross-links, contradictions, an index, and an activity log.

## Getting Started

1. Clone this repository.
2. Edit `AGENTS.md`.
3. Replace the `Domain` section with the subject you want this wiki to track.
4. Add source documents under `raw/`.
5. Ask your coding agent to ingest sources, answer questions, or lint the wiki.

Example domain text:

```md
## Domain

Research material about coral reef restoration.
```

The `Domain` section matters because it tells future agent sessions what the wiki is about, how to interpret sources, and what kinds of concept and entity pages are likely to be useful.

## Repository Layout

This starter begins with `AGENTS.md`, which defines the operating rules for the agent. As the wiki grows, the intended structure is:

```text
raw/                  Immutable source documents
wiki/                 LLM-maintained knowledge layer
wiki/index.md         Master catalog of wiki pages
wiki/log.md           Append-only activity log
wiki/overview.md      High-level synthesis
wiki/hot.md           Short session cache, if useful
wiki/sources/         Source summary pages
wiki/concepts/        Concept pages
wiki/entities/        Entity pages
wiki/comparisons/     Comparison pages filed from queries
wiki/syntheses/       Synthesis pages filed from queries
```

Agents should never modify files in `raw/`. They own the `wiki/` layer and should keep `wiki/index.md` and `wiki/log.md` current.

## Using The Wiki

Common prompts:

```text
ingest raw/articles/example.md
```

```text
What does the wiki say about <topic>?
```

```text
lint the wiki
```

The ingest workflow reads one source, discusses key takeaways, writes a source summary, updates relevant concept and entity pages, links the new material into the wiki, and appends an entry to the log.

The query workflow reads the index first, opens relevant pages, answers with wiki-link citations, and can optionally file valuable analysis as a comparison or synthesis page.

The lint workflow checks the health of the wiki: contradictions, orphan pages, missing concept pages, stale claims, missing cluster metadata, and other maintenance issues.

## Obsidian

Install Obsidian to browse and navigate the wiki:

https://obsidian.md/

Open this repository as an Obsidian vault. Obsidian is useful for following `[[wiki-links]]`, browsing the graph view, inspecting backlinks, and reading the agent-maintained Markdown files while the agent edits them.

## Notes For Cloners

This repository is intentionally minimal. Before using it for your own topic:

- Update `AGENTS.md` so the `Domain` section matches your subject.
- Keep source material in `raw/`.
- Let the agent create and maintain `wiki/`.
- Use Git history to review how the wiki evolves.
- Revise `AGENTS.md` over time as your preferred workflow becomes clearer.
