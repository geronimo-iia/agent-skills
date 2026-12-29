---
name: pdf-parse
description: >-
  Extract text, tables, and structure from PDF files into Markdown or JSON.
  Uses xberg as the primary Rust extraction engine (including built-in OCR),
  falling back to docling or marker-pdf for complex multi-column academic
  layouts, heavy LaTeX math, or degraded scans. Invoke before reading PDFs.
metadata:
  version: "0.3.0"
---

# PDF Parsing

Tiered extraction pipeline: fast native Rust extraction first (`xberg`), escalating to VLM/layout models (`docling` or `marker-pdf`) only when output quality requires it.

## Tool routing

| Tool | Best for | Invocation |
| :--- | :--- | :--- |
| **xberg** (primary) | Digital PDFs, standard tables, and basic OCR | `xberg extract` (native binary) |
| **docling** | Complex tables, structured reports, MIT-licensed CPU/GPU parsing | `uvx docling` |
| **marker-pdf** | Multi-column academic papers, heavy LaTeX math, degraded scans | `uvx marker-pdf` |
| **pdftotext** | Minimal fallback when neither `xberg` nor `uvx` is available | `pdftotext` (poppler) |

## Step 1 — Preflight check

```bash
command -v xberg >/dev/null || echo "missing: xberg (brew install xberg-io/tap/xberg)"
command -v uvx >/dev/null || echo "missing: uvx (curl -LsSf https://astral.sh | sh)"
```

## Step 2 — Primary extraction (`xberg`)

Always pass `--output` so `WARN` log lines printed to stdout do not pollute the Markdown file.

```bash
# Standard Markdown extraction
xberg extract "<path/to/file.pdf>" --content-format markdown --output "<output/file.md>"

# Large PDFs (> 50 pages) — embed page markers for downstream chunking
xberg extract "<path/to/file.pdf>" --content-format markdown --page-markers true --output "<output/file.md>"

# Structured JSON tree
xberg extract "<path/to/file.pdf>" --content-format json --output "<output/file.json>"
```

### Verify output density

```bash
wc -w -l "<output/file.md>"
file "<output/file.md>"
```

Escalate to Step 3 if **any** of the following hold:
- Word count is suspiciously low (`< 100` words on a multi-page PDF, indicating a scanned document where built-in OCR did not trigger or failed).
- Tables or multi-column academic text collapsed into unreadable interleaved lines.
- Heavy mathematical notation (`LaTeX`) rendered as garbled symbols.

## Step 3 — Escalation for complex layouts & scans

### 3A — Structured documents & complex tables → `docling`

```bash
uvx docling "<path/to/file.pdf>" --to md --output "<output_dir/"
```

### 3B — Academic papers, math, & hard scans → `marker-pdf`

```bash
# Standard VLM/OCR pass
uvx marker-pdf marker_single "<path/to/file.pdf>" --output_dir "<output_dir/"

# Force OCR on degraded scans
uvx marker-pdf marker_single "<path/to/file.pdf>" --force_ocr --output_dir "<output_dir/"

# LLM-assisted math/table cleanup (requires OPENAI_API_KEY or compatible endpoint)
uvx marker-pdf marker_single "<path/to/file.pdf>" --use_llm --force_ocr --output_dir "<output_dir/"

# Chunk large scanned PDFs to avoid OOM
uvx marker-pdf marker_single "<path/to/file.pdf>" --page_range "0-49" --output_dir "<output_dir/part1/"
```

*(Note: `marker-pdf` writes `<output_dir>/<slug>/<slug>.md` alongside extracted figures. If aligning with `kb-conventions`, copy or rename that file to `sources/<slug>/extracted.md`.)*

### 3C — Minimal fallback → `pdftotext`

```bash
pdftotext -layout "<path/to/file.pdf>" "<output/file.txt>"
```

## Diagnostics

If `xberg` fails or drops OCR text, run `xberg doctor` to verify `pdfium`/Tesseract dependencies or `xberg cache clear` to purge stale extractions.
