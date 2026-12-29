---
name: kb-conventions
description: >-
  Shared conventions for the agent-knowledge repository: directory layout,
  confidence annotation markers, KB divergence markers, and frontmatter schemas
  for sources, analysis, and synthesis. Read whenever writing or reviewing any
  KB document. Referenced by research-paper and research-extraction.
metadata:
  version: "0.3.0"
---

# KB Conventions

Canonical rules for the `agent-knowledge` repository. Every document written
into the KB must follow these conventions so claims remain traceable, 
machine-indexable, and consistent across skills.

## Directory layout

```
<topic>/
  sources/
    <slug>/
      original.pdf        # Raw input (PDF, HTML snapshot, etc.)
      extracted.md        # Text output from pdf-parse — kept under git
      source.md           # llm-wiki page (paper.json schema) — source metadata + claims
  analysis/
    README.md             # Index of all analyses for this topic
    <slug>.md             # Per-source structured analysis
  drafts/                 # WIP integration notes, large synthesis tasks in progress
  synthesis/              # Authoritative KB documents for this topic
```

Keep one subdirectory per source under `sources/` so original artifacts,
extracted text, and wiki metadata stay co-located.

## Frontmatter schemas

### 1. Source (`sources/<slug>/source.md`)

Create when acquiring a source. Populate known fields immediately; update
`claims` and `concepts` after analysis.

```yaml
---
title: "<Source Title>"
type: paper
summary: "<one-line scope>"
tldr: "<one-sentence key takeaway — fill after reading>"
status: draft
last_updated: "<YYYY-MM-DD>"
tags:
  - <lowercase-hyphenated>
read_when:
  - <when is this source the right thing to reach for>
sources: []          # slugs of works this source cites
concepts: []         # slugs of synthesis/ pages this source informs
confidence: 0.5      # raise toward 1.0 as claims are verified
claims: []           # fill after analysis — see claim schema below
---
```

Valid `type` values: `paper`, `article`, `documentation`, `clipping`,
`transcript`, `note`, `data`, `book-chapter`, `thread`.

### 2. Analysis (`<topic>/analysis/<slug>.md`)

```yaml
---
title: "Analysis: <Document Title>"
type: note
summary: "<one-line summary>"
read_when:
  - <condition under which this analysis is the right thing to read>
status: active
last_updated: "<YYYY-MM-DD>"
source: "sources/<slug>/original.pdf"
---
```

**Critical:** `type: note` is mandatory — the wiki indexer silently skips
analysis pages without it.

### 3. Synthesis (`<topic>/synthesis/<concept>.md`)

```yaml
---
title: "<Concept or Topic Title>"
type: note
subtype: synthesis
summary: "<one-line scope>"
read_when:
  - <when an agent or reader should load this synthesis>
status: active
last_updated: "<YYYY-MM-DD>"
sources:
  - <slug-1>
  - <slug-2>
supersedes: []       # optional: older synthesis slugs replaced by this page
---
```

Keep `type: note` alongside `subtype: synthesis` so the wiki indexer indexes
synthesis pages reliably while preserving distinction for queries.

## Claim schema (`source.md`)

Each entry in `claims` records a verifiable finding mapped from confidence
markers:

| Annotation | `confidence` |
|---|---|
| `[DIRECT]` | 0.9 – 1.0 |
| `[INFERRED]` | 0.6 – 0.8 |
| `[SPECULATIVE]` | 0.1 – 0.4 |

```yaml
claims:
  - text: "<factual statement>"
    confidence: 0.9
    source: "<slug>"
    section: "§2.3"
```

## Confidence annotation

Every non-trivial claim in `analysis/` and `synthesis/` carries one marker:

| Situation | Marker | Required evidence |
|---|---|---|
| Verbatim or near-verbatim from source | `[DIRECT]` | In `analysis/`: exact passage in a blockquote (`> "exact text"`). In `synthesis/`: compact citation `(slug §2.3)` — use verbatim blockquotes only for foundational or disputed claims. |
| Derived from 2+ passages | `[INFERRED]` | All section numbers + one-sentence reasoning |
| Plausible, not grounded in passage | `[SPECULATIVE]` | `> ⚠ SPECULATIVE:` block below the claim |
| Source is silent on this topic | — | `> ∅ NOT FOUND IN SOURCES:` + which sources checked |

Absence is data — always record when a source does not address a topic.

**`∅` in table cells:** if a `∅` shorthand appears inside a table cell, add a
standalone blockquote immediately after the table:

```markdown
> ∅ NOT FOUND IN SOURCES: <which sources checked, what topic>
```

## KB divergence & conflict resolution

Use these callouts when a new claim intersects with existing KB content:

| Marker | Meaning |
|---|---|
| `> ⚠ DIVERGES FROM KB:` | Contradicts or refines an existing KB claim |
| `> ✦ NEW:` | Information not present anywhere in the KB |
| `> ∅ NOT FOUND IN SOURCES:` | Source is silent on a topic the KB covers |

**Resolving contradictions in `synthesis/`:**
- Do not leave contradictory claims unaddressed.
- If a newer or higher-confidence source refines or overturns an existing claim, update the main synthesis text to reflect the current consensus, cite both `(old-slug §X, new-slug §Y)`, and note the shift under a `## Revisions` section at the bottom of the page.
- If the conflict remains unresolved across credible sources, state both positions explicitly with their conditions and source slugs.

## Analysis index (`<topic>/analysis/README.md`)

Maintain `<topic>/analysis/README.md` as a flat one-line-per-entry index:
`- [<Title>](./<slug>.md) (`<slug>`) — <one-sentence summary>`

Before finishing any analysis task, verify every `.md` file in `<topic>/analysis/`
(except `README.md`) appears in the index.

## Writing quality

Apply `anti-slop` before writing any `synthesis/`, `analysis/`, or `drafts/`
document.

## Synthesis impact assessment & validation

After writing or updating an analysis:
1. Check existing `<topic>/synthesis/` pages for `✦ NEW`, `⚠ DIVERGES FROM KB`, or `∅ NOT FOUND IN SOURCES` impacts.
2. Apply small additions directly to `synthesis/`; stage large multi-page integrations in `<topic>/drafts/`.
3. Verify invariants before finishing:
   - Every file in `analysis/` and `synthesis/` has `type: note` in frontmatter.
   - Every `∅` inside a Markdown table has a matching `> ∅ NOT FOUND IN SOURCES:` blockquote immediately below the table.
   - `<topic>/analysis/README.md` matches the actual files in `<topic>/analysis/
