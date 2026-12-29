---
description: Process a single academic paper (PDF or URL) into a confidence-annotated KB analysis
---

# Workflow: `/research-paper`

Ingest a single academic paper into the knowledge base following `research-paper`, `kb-conventions`, `pdf-parse`, and `anti-slop`.

## Step 1 — Gather inputs

1. Confirm from the user's prompt (ask only for missing items):
   - **`source`**: Local PDF path or URL
   - **`topic`**: Target topic directory path in the KB
   - **`slug`**: `<first-author>-<year>-<2-3-word-slug>` (lowercase, hyphenated)
2. Ensure `<topic>/sources/<slug>/`, `<topic>/analysis/`, `<topic>/drafts/`, and `<topic>/synthesis/` exist.

## Step 2 — Acquire source & draft metadata

1. Acquire `<topic>/sources/<slug>/original.pdf`:
   - If URL: rewrite arXiv `/abs/` to `/pdf/` + `.pdf`, run `curl -fsSL "<url>" -o "<topic>/sources/<slug>/original.pdf"`.
   - If local path: copy to `<topic>/sources/<slug>/original.pdf`.
   - Verify with `file "<topic>/sources/<slug>/original.pdf" | grep -q "PDF document"`.
2. Create draft `<topic>/sources/<slug>/source.md` using the `kb-conventions` template (`status: draft`, leaving `tldr`, `claims`, and `concepts` empty).

## Step 3 — Extract text (`pdf-parse`)

1. Run `xberg extract "<topic>/sources/<slug>/original.pdf" --content-format markdown --output "<topic>/sources/<slug>/extracted.md"`.
2. Inspect `wc -w -l` and formatting; if word count is low (`< 100` words) or math/tables are garbled, escalate via `uvx marker-pdf` (`--force_ocr` or `--use_llm --force_ocr`) or `uvx docling` and copy the resulting Markdown to `extracted.md`.

## Step 4 — Write structured analysis

1. Read `<topic>/sources/<slug>/extracted.md` alongside `<topic>/synthesis/` and `<topic>/analysis/`.
2. Write `<topic>/analysis/<slug>.md` using the `kb-conventions` analysis frontmatter (`type: note` required) and the 10-section structure from `research-paper` (omitting optional math/algorithm/architecture sections if absent from the paper).
3. Enforce `[DIRECT]` fenced blockquotes, `[INFERRED]` section numbers + reasoning, `[SPECULATIVE]` warning blocks, and `> ⚠ DIVERGES FROM KB:` / `> ✦ NEW:` markers.

## Step 5 — Polish & finalize metadata

1. Apply `anti-slop` to `<topic>/analysis/<slug>.md` without altering citation markers, blockquotes, or code blocks.
2. Update `<topic>/sources/<slug>/source.md`: populate `tldr`, `concepts`, `sources`, `confidence`, 3–7 `claims`, and set `status: active`.
3. Add a one-line entry to `<topic>/analysis/README.md` (create if absent) and verify parity against `ls <topic>/analysis/*.md`.

## Step 6 — Assess synthesis impact & report

1. Check `<topic>/synthesis/` for `✦ NEW`, `⚠ DIVERGES FROM KB`, or `∅ NOT FOUND IN SOURCES` impacts; apply minor updates directly or stage major changes in `<topic>/drafts/`.
2. Output the `research-paper` completion summary.
