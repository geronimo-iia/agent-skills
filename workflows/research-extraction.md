---
description: Multi-axis deep extraction of a research corpus into confidence-annotated KB drafts
---

# Workflow: `/research-extraction`

Run a resumable, multi-axis extraction over a research corpus following the `research-extraction`, `kb-conventions`, `pdf-parse`, and `anti-slop` skills.

## Step 1 — Gather inputs and initialize state

1. Confirm the following parameters from the user's prompt (ask only for missing items):
   - **`<topic>`**: Target topic directory path in the KB
   - **`sources`**: List of local PDF paths or URLs + `<slug>` per source (`<first-author>-<year>-<short-title>`)
   - **`axes`**: Ordered list of extraction axes (e.g., `architecture`, `messages`, `algorithms`, `forms`)
   - **`formalize`**: Whether to run the `<!-- SKETCH NEEDED -->` formalization pass (`true` / `false`, default `true`)
   - **`antislop`**: Whether to run the final `anti-slop` pass (`true` / `false`, default `true`)
2. Ensure `<topic>/sources/`, `<topic>/analysis/`, `<topic>/drafts/`, and `<topic>/synthesis/` exist.
3. Check if `<topic>/drafts/extraction-state.json` exists:
   - **If it exists:** Load it and skip any source or phase already marked `"passed"`.
   - **If absent:** Initialize `<topic>/drafts/extraction-state.json`:
     ```json
     {
       "topic": "<topic>",
       "sources": {},
       "corpus_index": "pending",
       "axes": {},
       "formalization": "pending",
       "antislop": "pending"
     }
     ```

## Step 2 — Acquire and extract sources

For each source not yet marked `"passed"` in `extraction-state.json`:

1. Create `<topic>/sources/<slug>/`.
2. Acquire `<topic>/sources/<slug>/original.pdf`:
   - If URL: rewrite arXiv `/abs/` to `/pdf/` + `.pdf`, run `curl -fsSL "<url>" -o "<topic>/sources/<slug>/original.pdf"`.
   - If local path: copy to `<topic>/sources/<slug>/original.pdf`.
   - Verify with `file "<topic>/sources/<slug>/original.pdf" | grep -q "PDF document"`.
3. Extract text to `<topic>/sources/<slug>/extracted.md` using `pdf-parse`:
   - Run `xberg extract "<topic>/sources/<slug>/original.pdf" --content-format markdown --output "<topic>/sources/<slug>/extracted.md"`.
   - Check `wc -w -l` and inspect formatting; if word count is low (`< 100` words) or tables/math are garbled, escalate to `uvx docling` or `uvx marker-pdf` and copy the resulting Markdown to `extracted.md`.
4. Create draft `<topic>/sources/<slug>/source.md` per `kb-conventions` (`status: draft`).
5. Update `extraction-state.json` (`"sources.<slug>": "passed"`).

## Step 3 — Build compact corpus index (`corpus-index.md`)

Skip if `"corpus_index": "passed"` in `extraction-state.json`.

1. Read each `<topic>/sources/<slug>/extracted.md` and list all headings with line numbers (`grep -n '^#' "<topic>/sources/<slug>/extracted.md"`).
2. Write `<topic>/drafts/corpus-index.md` containing, for each source:
   - **Scope:** 3–4 sentence summary of coverage and which target axes the source is silent on.
   - **Section & Line Map:** Exact H1/H2/H3 headings, section numbers (`§1.1`), and line ranges (`L120–L340`).
   - **Entity & Equation Index:** Named components, message types, algorithms, and equations with exact section anchors.
3. Update `extraction-state.json` (`"corpus_index": "passed"`).

## Step 4 — Sequential axis extraction + review gate

For each `<axis>` in `axes` not yet marked `"passed"` in `extraction-state.json`:

1. **Extract (`<topic>/drafts/extract-<axis>.md`):**
   - Read `<topic>/drafts/corpus-index.md` and relevant `<topic>/synthesis/*.md` pages.
   - Read **only** the relevant line ranges from each `extracted.md` (using `sed -n 'START,ENDp'`) to keep context lean.
   - Write `<topic>/drafts/extract-<axis>.md` following `kb-conventions` and `research-extraction`:
     - Exact `[source-slug §N.N] [DIRECT|INFERRED|SPECULATIVE]` markers on every non-trivial claim.
     - Fenced blockquotes for `[DIRECT]`; all section numbers + reasoning for `[INFERRED]`; `> ⚠ SPECULATIVE:` below `[SPECULATIVE]`.
     - Standalone `> ∅ NOT FOUND IN SOURCES:` blockquotes for silent points (including immediately below any table containing `∅`).
     - `> ⚠ DIVERGES FROM KB:` and `> ✦ NEW:` callouts where applicable.
     - `<!-- SKETCH NEEDED: <spec> -->` placeholders instead of inline code.
     - End with cross-document data-flow table citing original source slugs.
2. **Verify (Review Gate — max 2 retries):**
   - Audit `<topic>/drafts/extract-<axis>.md` against `corpus-index.md` and `kb-conventions`:
     - Verify every cited section heading actually exists in `corpus-index.md`.
     - Verify no `[DIRECT]` lacks a quote block, no `[SPECULATIVE]` lacks a warning block, and no `∅` table cell lacks a trailing blockquote.
     - Verify the end data-flow table cites original source slugs rather than `extract-<axis>.md`.
   - Fix any violations in place and re-check.
3. Update `extraction-state.json` (`"axes.<axis>": "passed"`).

## Step 5 — Formalization pass

If `formalize` is `true` and `"formalization"` is not `"passed"`:

1. Search all `<topic>/drafts/extract-*.md` files for `<!-- SKETCH NEEDED: ... -->`.
2. For each file containing markers, append a `## Formal Sketches` section at the bottom implementing each requested signature/struct/pseudocode with its source citation and confidence tag (`[DIRECT]`, `[INFERRED]`, or `[SPECULATIVE]`).
3. Verify every `SKETCH NEEDED` marker has a matching entry, then set `"formalization": "passed"` in `extraction-state.json`.

## Step 6 — Writing hygiene (`anti-slop`)

If `antislop` is `true` and `"antislop"` is not `"passed"`:

1. Apply `anti-slop` rules to each `<topic>/drafts/extract-*.md` file.
2. Preserve all citation markers, confidence tags, blockquotes, tables, code blocks, and `SKETCH NEEDED` comments verbatim.
3. Set `"antislop": "passed"` in `extraction-state.json`.

## Step 7 — Final report

Print a concise completion summary listing:
- Output files written in `<topic>/drafts/`
- Any `> ⚠ DIVERGES FROM KB:` or `> ✦ NEW:` findings that warrant updating `<topic>/synthesis/`
