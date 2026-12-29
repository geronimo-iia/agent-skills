---
name: research-paper
description: >-
  Process an academic paper (PDF or URL) into the agent-knowledge repository.
  Extracts text, produces a confidence-annotated structured analysis, and integrates
  findings into the appropriate topic. Use when asked to read, analyse, or integrate
  a research paper into the knowledge base. Do NOT use for general web pages or blog
  posts. For multi-source deep extraction, use research-extraction instead.
metadata:
  version: "0.6.0"
---

# Research Paper Processing

Processes an academic paper into the knowledge repository following the
`sources → extract → analysis → synthesis` pipeline.
Produces confidence-annotated claims traceable to exact source sections.

Apply `kb-conventions` for annotation markers, directory layout, frontmatter
schemas, and synthesis impact rules.

## When to use

- Single academic paper (PDF or URL) to integrate into a topic KB
- Structured analysis with section-traceable claims
- Synthesis impact assessment against existing KB pages

For multiple sources requiring multi-axis extraction, use `research-extraction` instead.

## Step 1 — Identify paper, topic, and slug

Determine from the user or context:
- **Source:** URL or local PDF path
- **Topic:** Target directory within the knowledge base (create layout per `kb-conventions` if absent)
- **Slug:** `<first-author>-<year>-<2-3-word-slug>` (lowercase, hyphenated, e.g., `vaswani-2017-attention`)

## Step 2 — Acquire the source

Create `<topic>/sources/<slug>/` if absent.

### URL

If given an arXiv abstract URL (`/abs/<id>`), rewrite it to `/pdf/<id>.pdf` before downloading.

```bash
mkdir -p "<topic>/sources/<slug>"
curl -fsSL "<pdf_url>" -o "<topic>/sources/<slug>/original.pdf"
file "<topic>/sources/<slug>/original.pdf" | grep -q "PDF document"
```

Skip download if `original.pdf` already exists and passes the `PDF document` check.

### Local PDF

Copy to `<topic>/sources/<slug>/original.pdf` if not already there.

### Create `source.md`

Create `<topic>/sources/<slug>/source.md` using the `kb-conventions` template.
Populate `title`, `type: paper`, `summary`, `tags`, `status: draft`, and `last_updated` from the title page or user context.
Leave `tldr`, `claims`, and `concepts` empty until Step 4c.

## Step 3 — Extract text

Invoke `pdf-parse` on `<topic>/sources/<slug>/original.pdf` and write the final Markdown to `<topic>/sources/<slug>/extracted.md`.

For scanned papers or heavy LaTeX math, escalate via `marker-pdf` (`--force_ocr` or `--use_llm --force_ocr`) or `docling` as specified in `pdf-parse`, then copy the resulting Markdown file to `<topic>/sources/<slug>/extracted.md`.

## Step 4 — Produce a structured analysis

Read `<topic>/sources/<slug>/extracted.md` alongside existing pages in `<topic>/synthesis/` and `<topic>/analysis/`. Write the analysis to `<topic>/analysis/<slug>.md` using the `kb-conventions` analysis frontmatter (`type: note` required).

### Sections

1. **Publication details** — title, authors, year, venue, DOI/arXiv ID
2. **Core thesis** — main research question and central claim in 2–3 sentences `[DIRECT]`
3. **Key contributions** — bullet list, each with `[DIRECT]`, `[INFERRED]`, or `[SPECULATIVE]` citation
4. **Mathematical foundations** *(if present)* — equations, proofs, formal definitions
5. **Algorithms** *(if present)* — step-by-step logic or pseudocode with section references
6. **Architecture / system design** *(if present)* — component relationships and data flow described in prose
7. **Experimental results** — datasets, metrics, and key findings with `[DIRECT]` citations
8. **Limitations and open problems** — failure modes and unsolved questions acknowledged by the authors
9. **Relation to existing KB** — cross-reference `<topic>/analysis/` and `<topic>/synthesis/`; use `> ⚠ DIVERGES FROM KB:` or `> ✦ NEW:` callouts where relevant
10. **Glossary** — domain-specific terms introduced, each with `[DIRECT]` definition

## Step 4b — Apply `anti-slop`

Apply `anti-slop` to `<topic>/analysis/<slug>.md` before proceeding.
Preserve all citation markers, confidence annotations, blockquotes, and code blocks verbatim — edit prose quality only.

## Step 4c — Update `source.md`

Update `<topic>/sources/<slug>/source.md`:
- `tldr`: one-sentence takeaway derived from Core thesis
- `status`: `active`
- `concepts`: slugs of `<topic>/synthesis/` pages this source informs
- `sources`: slugs of cited papers if this is a survey
- `confidence`: `0.8–1.0` if mostly `[DIRECT]`; `0.5–0.7` if mostly `[INFERRED]`; `0.1–0.4` if mostly `[SPECULATIVE]`
- `claims`: 3–7 key claims using the `kb-conventions` claim schema

## Step 5 — Update analysis index

Add a one-line entry to `<topic>/analysis/README.md` (create if absent) and verify parity with `ls <topic>/analysis/*.md`.

## Step 6 — Assess synthesis impact

Check `<topic>/synthesis/` for `✦ NEW`, `⚠ DIVERGES FROM KB`, or `∅ NOT FOUND IN SOURCES` impacts per `kb-conventions`. Apply small updates directly or stage major integrations in `<topic>/drafts/`.

## Output summary

```text
✓ Source:    <topic>/sources/<slug>/original.pdf
✓ Extract:   <topic>/sources/<slug>/extracted.md
✓ Metadata:  <topic>/sources/<slug>/source.md
✓ Analysis:  <topic>/analysis/<slug>.md
✓ Index:     <topic>/analysis/README.md
~ Synthesis: <NEW / DIVERGES / no impact>
```
