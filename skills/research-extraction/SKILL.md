---
name: research-extraction
description: >-
  Multi-axis deep extraction of research corpora (theses, papers, reports) into
  confidence-annotated Markdown drafts in topic/drafts/. Uses disk-persisted
  state and reviewer verification per axis. Do NOT use for single-paper
  analysis — use research-paper instead.
metadata:
  version: "0.6.0"
---

# Research Extraction

Multi-axis, confidence-annotated extraction from a multi-document research corpus into `<topic>/drafts/`.

Apply `kb-conventions` for confidence markers (`[DIRECT]`, `[INFERRED]`, `[SPECULATIVE]`), divergence callouts (`> ⚠ DIVERGES FROM KB:`, `> ✦ NEW:`, `> ∅ NOT FOUND IN SOURCES:`), and directory layout.

## When to use

- Multiple raw sources (theses, papers, specs) covering one system or domain
- Extraction spans multiple technical axes too large for one context pass
- You need resumable, disk-persisted progress with independent review per axis

For a single paper, use `research-paper` instead.

## State & Directory Layout

All intermediate state lives in `<topic>/drafts/` so interrupted runs resume cleanly:

```text
<topic>/
  sources/<slug>/
    original.pdf
    extracted.md
    source.md
  drafts/
    extraction-state.json       # Tracks completed/failed phases & axes
    corpus-index.md             # Per-source TOC, exact headings, & entity map
    extract-<axis>.md           # One output file per extraction axis
```

## Execution Protocol

### Phase 1 — Initialize & Acquire Sources

1. Ask the user (or infer from prompt) for:
   - **Topic path** (`<topic>`)
   - **Sources** (local paths or URLs + `<slug>` per source)
   - **Extraction axes** (e.g., `architecture`, `messages`, `algorithms`, `formalisms`)
   - **Existing KB files** to cross-reference (`<topic>/synthesis/*.md`)
2. Create `<topic>/drafts/extraction-state.json` if absent (if present, skip phases already marked `"status": "passed"`).
3. For each source missing `<topic>/sources/<slug>/extracted.md`:
   - Acquire PDF (rewrite arXiv `/abs/` to `/pdf/`, verify `file original.pdf` is a PDF).
   - Extract text using `pdf-parse` (`xberg extract` first; escalate to `docling` or `marker-pdf` if word count is low or tables/math are garbled) into `<topic>/sources/<slug>/extracted.md`.
   - Create draft `<topic>/sources/<slug>/source.md` per `kb-conventions`.

### Phase 2 — Build Compact Corpus Index (`drafts/corpus-index.md`)

Do **not** dump full source texts into one giant working-memory file. Instead, read each `extracted.md` and write a compact index in `<topic>/drafts/corpus-index.md` containing, per source:
- **Scope:** 3–4 sentence summary of what the source covers and which axes it is silent on.
- **Heading & Section Map:** Exact H1/H2/H3 headings and section numbers (`§1.1`, `§2.3`) with line ranges in `extracted.md`.
- **Key Entities:** Named components, message types, algorithms, and equations with their exact section anchor.

Update `extraction-state.json` (`"corpus_index": "passed"`).

### Phase 3 — Sequential Axis Extraction + Independent Review

Run each axis one at a time, writing to `<topic>/drafts/extract-<axis>.md`:

#### 3A. Extract (`extract-<axis>.md`)
1. Read `corpus-index.md` and the relevant `<topic>/synthesis/*.md` files.
2. Read **only** the relevant line ranges from each source's `extracted.md` (use `sed -n 'START,ENDp' extracted.md` or targeted file reads) so context stays lean.
3. Write `<topic>/drafts/extract-<axis>.md`:
   - **H1:** `Extraction — <Axis Name>`
   - **Preamble:** One-sentence blockquote naming scope and source slugs.
   - **Body:** H2 per concept, H3 per sub-concept. Every non-trivial claim carries `[source-slug §N.N] [DIRECT|INFERRED|SPECULATIVE]`.
   - **Evidence rules:** `[DIRECT]` includes exact fenced quote; `[INFERRED]` cites all section numbers + reasoning; `[SPECULATIVE]` has `> ⚠ SPECULATIVE:` below; silent points have `> ∅ NOT FOUND IN SOURCES:` (including below any table containing `∅`).
   - **Code placeholders:** Do not write code inline during extraction; insert `<!-- SKETCH NEEDED: <spec> -->` where formal structs/signatures are needed.
   - **End table:** Cross-document data-flow table (`| Data object | Produced by | Consumed by | Source | Section |`) citing original source slugs—never `extract-<axis>.md`.

#### 3B. Review Gate (Separate Verification Pass)
Spawn a subagent (or run a clean verification pass reading **only** `extract-<axis>.md`, `corpus-index.md`, and `kb-conventions`) to audit:
- [ ] Every section/H3 has traceable `[DIRECT]` or `[INFERRED]` citations with real headings from `corpus-index.md`
- [ ] Every `[DIRECT]` has a fenced quote; every `[SPECULATIVE]` has a warning blockquote
- [ ] Every `∅` in a table has a standalone `> ∅ NOT FOUND IN SOURCES:` blockquote immediately below
- [ ] Data-flow table cites original source slugs, not the extraction file
- [ ] All `> ⚠ DIVERGES FROM KB:` and `> ✦ NEW:` markers are present

If any check fails, fix `extract-<axis>.md` and re-verify (max 2 retries). Once passed, mark the axis `"passed"` in `extraction-state.json`.

### Phase 4 — Formalization Pass (Optional)

If any `extract-<axis>.md` contains `<!-- SKETCH NEEDED: ... -->` markers:
1. Resolve each placeholder by appending a `## Formal Sketches` section at the bottom of that file with typed signatures/pseudocode tagged `[DIRECT]`, `[INFERRED]`, or `[SPECULATIVE]`.
2. Verify every `SKETCH NEEDED` marker has a matching entry.

### Phase 5 — Writing Hygiene (`anti-slop`)

Apply `anti-slop` across all `extract-*.md` files without altering citation markers, blockquotes, code blocks, or `SKETCH NEEDED` comments.

## Resuming Interrupted Runs

Read `<topic>/drafts/extraction-state.json` first. Skip any source with an existing `extracted.md` and any phase/axis marked `"passed"`.
