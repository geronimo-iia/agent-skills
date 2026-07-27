---
name: research-paper
description: >-
  Process an academic paper (PDF or URL) into the agent-knowledge repository.
  Extracts text, produces a confidence-annotated structured analysis, and integrates
  findings into the appropriate topic. Use when asked to read, analyse, or integrate
  a research paper into the knowledge base. Do NOT use for general web pages or blog
  posts. For multi-source deep extraction, use research-extraction instead.
metadata:
  version: "0.2.0"
---

# Research Paper Processing

Processes an academic paper into the knowledge repository following the
`sources → extract → analysis → studies → synthesis` pipeline.
Produces confidence-annotated claims traceable to exact source sections.

## When to use

- Single paper (PDF or URL) to integrate into a topic KB
- Need structured analysis with traceable claims
- Want synthesis impact assessment against existing KB

For multiple sources requiring multi-axis extraction, use `research-extraction` instead.

## Confidence annotation

Every non-trivial claim carries one marker:

| Marker | Meaning | Required extra |
|---|---|---|
| `[DIRECT]` | Verbatim or near-verbatim | Fenced quote block with exact passage |
| `[INFERRED]` | Derived from 2+ passages | All section numbers + one-sentence reasoning |
| `[SPECULATIVE]` | Not grounded in specific passage | `> ⚠ SPECULATIVE:` block below |

KB divergence markers:

| Marker | Meaning |
|---|---|
| `> ⚠ DIVERGES FROM KB:` | Contradicts or extends existing KB |
| `> ✦ NEW:` | Not present in KB |
| `> ∅ NOT FOUND IN SOURCE:` | Paper is silent on this topic (absence is data) |

## Step 1 — Identify paper and topic

Ask the user (or infer from context):
- Paper source: URL or local PDF path
- Target topic directory within the knowledge base
- Create the topic directory if it does not exist

## Step 2 — Acquire the source

### URL

```bash
curl -L "<url>" -o "<topic>/sources/<slug>.pdf"
```

Skip if file already exists.

### Local PDF

Copy to `<topic>/sources/<filename>.pdf` if not already there.

## Step 3 — Extract text

Install marker-pdf if not already available:

```bash
uv tool install marker-pdf
```

```bash
# Academic papers (best quality — slower)
marker_single "<topic>/sources/<filename>.pdf" --use_llm --force_ocr --output_dir "<topic>/extract/"

# Standard PDFs (faster)
marker_single "<topic>/sources/<filename>.pdf" --output_dir "<topic>/extract/"

# Large PDFs — split by page range to avoid OOM
marker_single "<topic>/sources/<filename>.pdf" --page_range "0-49" --output_dir "<topic>/extract/part1"
marker_single "<topic>/sources/<filename>.pdf" --page_range "50-99" --output_dir "<topic>/extract/part2"

# Fallback if marker-pdf unavailable
pdftotext "<topic>/sources/<filename>.pdf" "<topic>/extract/<slug>.txt"
```

Output goes to `<topic>/extract/`. marker-pdf produces a subdirectory per document; pdftotext produces a single `.txt`.

## Step 4 — Produce a structured analysis

Read the extracted text and any existing KB documents in `<topic>/synthesis/` and
`<topic>/analysis/`. Write the analysis to `<topic>/analysis/analysis-<slug>-comprehensive.md`.

### Required sections

1. **Publication details** — title, authors, year, venue, DOI
2. **Core thesis** — main research question and central claim in 2–3 sentences `[DIRECT]`
3. **Key contributions** — bullet list, each with `[DIRECT]` or `[INFERRED]` citation
4. **Mathematical foundations** — equations, proofs, formal definitions (if present)
5. **Algorithms** — pseudocode or step-by-step for all algorithms, each with section reference
6. **Architecture / system design** — component relationships, diagrams described in prose
7. **Experimental results** — datasets, metrics, key findings with `[DIRECT]` citations
8. **Limitations and open problems** — what the paper acknowledges as unsolved
9. **Relation to existing KB** — cross-reference with `<topic>/analysis/` and `<topic>/synthesis/`; flag `⚠ DIVERGES FROM KB` or `✦ NEW` where relevant
10. **Glossary** — domain-specific terms introduced, each with `[DIRECT]` definition

### Frontmatter

```yaml
---
title: "Analysis: <Paper Title>"
summary: "<one-line summary>"
read_when:
  - <when to read this analysis>
status: active
last_updated: "<today>"
source: "<filename>.pdf"
---
```

## Step 5 — Update analysis index

If `<topic>/analysis/README.md` exists, add an entry for the new paper.
If it does not exist, create it with a minimal index.

## Step 6 — Assess synthesis impact

Read existing synthesis documents in `<topic>/synthesis/` and determine:

- Does this paper introduce concepts not yet in the synthesis? → flag `✦ NEW`
- Does it contradict or refine existing claims? → flag `⚠ DIVERGES FROM KB`
- Is the paper silent on key synthesis topics? → flag `∅ NOT FOUND IN SOURCE`

If impact is significant:
- Small addition → update the synthesis document directly
- Large integration → create a study in `<topic>/studies/` documenting the work needed

## Output summary

```
✓ Source:    <topic>/sources/<filename>.pdf
✓ Extract:   <topic>/extract/<slug>.txt (or marker-pdf output dir)
✓ Analysis:  <topic>/analysis/analysis-<slug>-comprehensive.md
✓ Index:     <topic>/analysis/README.md
~ Synthesis: <NEW / DIVERGES / no impact>
```
