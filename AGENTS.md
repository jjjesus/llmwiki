# AGENTS.md

## Purpose

This repository is an LLM-maintained wiki built from immutable raw source material. Agents should treat `raw/` as read-only input and `wiki/` as the maintained knowledge layer.

## Domain

Research material about using AI to study Applied Kinesiology.

## Project Structure

- `raw/` - immutable source documents. Never modify any file in `raw/`.
- `wiki/` - LLM-generated wiki. Agents own this layer entirely.
- `wiki/index.md` - master catalog. Update on every ingest.
- `wiki/log.md` - append-only activity log. Never delete entries.
- `wiki/overview.md` - high-level synthesis. Revise after major ingests.
- `wiki/hot.md` - session hot cache (~500 words). Read silently at session start before responding, if it exists.
- `AGENTS.md` - this file. Re-read at the start of every session.

## Page Conventions

Every wiki page must have YAML frontmatter using one of these schemas.

### Source Summary Pages (`wiki/sources/`)

```yaml
---
type: source
title: "Article/Paper Title"
slug: summary-{slug}
source_file: raw/articles/{filename}.md
author: "Author Name"
date_published: YYYY-MM-DD
date_ingested: YYYY-MM-DD
key_claims: [claim1, claim2, claim3]
related: [[concept1]], [[concept2]]
confidence: high | medium | low
---
```

### Concept Pages (`wiki/concepts/`)

```yaml
---
type: concept
title: "Concept Name"
aliases: [alt-name, abbreviation]
sources: [[source1]], [[source2]]
related: [[concept2]], [[entity1]]
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: high | medium | low
cluster: {cluster-name}
cluster_role: hub | member
---
```

Hub pages must include an `## In this cluster` body section listing cluster members.

### Entity Pages (`wiki/entities/`)

```yaml
---
type: entity
entity_type: person | company | product | org
title: "Entity Name"
sources: [[source1]], [[source2]]
related: [[concept1]], [[entity2]]
created: YYYY-MM-DD
updated: YYYY-MM-DD
cluster: {cluster-name}
contradictions: []
open_questions: []
---
```

### Comparison Pages (`wiki/comparisons/`)

```yaml
---
type: comparison
title: "Comparing X vs Y"
sources: [[source1]], [[source2]]
related: [[concept1]]
filed_from_query: true
date: YYYY-MM-DD
---
```

### Synthesis Pages (`wiki/syntheses/`)

```yaml
---
type: synthesis
title: "Synthesis Title"
sources: [[source1]], [[source2]]
related: [[concept1]]
filed_from_query: true
date: YYYY-MM-DD
---
```

## Ingest Workflow

When asked to `ingest <filename>` or `ingest raw/<path>`:

1. Read the source file from `raw/`.
2. Discuss key takeaways with the user in 3-5 bullets before writing.
3. Create `wiki/sources/summary-{slug}.md` with a full summary.
4. Update `wiki/index.md`.
5. Update all relevant concept and entity pages with new information.
6. If new information contradicts an existing page, flag it explicitly with a `> [!contradiction]` callout block.
7. Create new concept or entity pages if the source introduces them.
8. Assign each new page a `cluster:` field.
9. If a page is a hub, add an `## In this cluster` section listing members.
10. If a page is a member, link it from its cluster hub's `## In this cluster` section.
11. If a new cluster is needed, add it to `wiki/index.md` and `wiki/overview.md`.
12. Append a structured entry to `wiki/log.md`.
13. A single ingest should usually touch 5-15 wiki pages.

## Query Workflow

When answering a question:

1. Read `wiki/index.md` to identify relevant pages.
2. Read the relevant pages directly.
3. Synthesize the answer with `[[wiki-link]]` citations.
4. If the answer is valuable analysis, offer to file it as a new page in `wiki/comparisons/` or `wiki/syntheses/`.
5. If a synthesis is filed, add a `see also: [[synthesis-slug]]` back-link to the concept pages it drew from.
6. Append a query entry to `wiki/log.md`.

## Lint Workflow

When asked to `lint` or run a health check:

1. Scan for contradictions between pages and list them.
2. Find orphan pages with zero inbound links and list them.
3. List concepts mentioned 3 or more times but lacking their own page.
4. Check for stale claims that newer sources may have superseded.
5. Verify every concept and entity page has a `cluster:` field.
6. Verify every `cluster_role: hub` page has an `## In this cluster` section.
7. Verify every cluster hub is listed in `wiki/index.md` under its cluster section.
8. Verify every synthesis page is back-linked from the concept pages it drew on, and list near-orphan syntheses with 1 or fewer inbound links.
9. Suggest 3-5 new questions or sources to investigate.
10. Append a lint entry to `wiki/log.md`.

## Log Format

Each log entry must start with:

```md
## [YYYY-MM-DD] {ingest|query|lint} | {title/description}
```

Example:

```md
## [2026-04-12] ingest | Mixture of Experts Efficiency Study

Source: raw/articles/2026-04-moe-efficiency.md
Pages created: wiki/sources/summary-moe-efficiency.md
Pages updated: wiki/concepts/mixture-of-experts.md,
wiki/concepts/scaling-laws.md
Contradictions flagged: wiki/concepts/dense-vs-sparse.md (see note)
```

## Safety Rules

- Never write to `raw/`. This is a hard constraint.
- Never delete wiki pages. Mark them deprecated in frontmatter instead.
- Always update `wiki/index.md` and `wiki/log.md` on every operation.
- When uncertain about a claim's accuracy, set `confidence: low`.
- Cross-reference all new pages to at least two existing pages.
