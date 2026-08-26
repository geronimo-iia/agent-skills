---
name: pdf-parse
description: >-
  Extract text and structure from PDF files into Markdown or plain text.
  Selects the right tool automatically: xberg for machine-readable PDFs (fast,
  Rust core, no ML overhead), marker-pdf for scanned or image-heavy PDFs
  (OCR + layout detection). Includes tool installation, update, and cleanup.
  Use before any task that requires reading PDF content.
metadata:
  version: "0.1.0"
---

# PDF Parsing

Dual-path extraction pipeline. Selects tool based on PDF type.

## Tool overview

| Tool | Best for | Backend | Install |
|---|---|---|---|
| **xberg** | Machine-readable PDFs | pdfium + Rust | `brew install xberg-io/tap/xberg` |
| **marker-pdf** | Scanned / image PDFs | ML OCR + layout | `uvx marker-pdf` |
| **pdftotext** | Fallback (text-only) | poppler | system package |

## Step 1 — Ensure tools are installed

### xberg

```bash
# Check
xberg --version

# Install (macOS)
brew install xberg-io/tap/xberg

# Install (Linux / no brew)
# Download binary from https://github.com/xberg-io/xberg/releases
# or via Docker: docker pull ghcr.io/xberg-io/xberg:latest
```

### marker-pdf

marker-pdf is invoked via `uvx` — no persistent install needed.

```bash
# Verify uvx is available
uvx --version

# Test marker-pdf is resolvable
uvx marker-pdf --version
```

If `uvx` is missing, install uv first: `curl -LsSf https://astral.sh/uv/install.sh | sh`

### pdftotext (fallback)

```bash
# macOS
brew install poppler

# Debian/Ubuntu
apt-get install poppler-utils
```

## Step 2 — Detect PDF type

```bash
# Preferred: xberg detect
xberg detect "<path/to/file.pdf>"

# Alternative: pdfinfo (poppler)
pdfinfo "<path/to/file.pdf>"
```

**Decision rule:**

- xberg detect reports machine-readable / text-based → Step 3A (xberg)
- xberg detect reports image / scanned → Step 3B (marker-pdf)
- xberg unavailable: pdfinfo shows `Pages: N` with no text metadata → Step 3B (marker-pdf)
- Neither tool available → Step 3C (pdftotext fallback)

## Step 3 — Extract

### 3A — Machine-readable PDF → xberg

```bash
# Markdown output (default, RAG-friendly)
xberg extract "<path/to/file.pdf>" --format markdown --output "<output/file.md>"

# JSON output (structured tree)
xberg extract "<path/to/file.pdf>" --format json --output "<output/file.json>"

# Batch extraction
xberg batch "<input_dir/" --format markdown --output-dir "<output_dir/"

# Page range
xberg extract "<path/to/file.pdf>" --format markdown --pages "1-50" --output "<output/part1.md>"

# Large file: stream to avoid OOM
xberg extract "<path/to/file.pdf>" --format markdown --stream --output "<output/file.md>"
```

### 3B — Scanned / image PDF → marker-pdf

```bash
# Standard scanned PDF
uvx marker-pdf marker_single "<path/to/file.pdf>" --output_dir "<output_dir/"

# Academic paper — LLM-enhanced (best quality, slower, requires OPENAI_API_KEY or compatible)
uvx marker-pdf marker_single "<path/to/file.pdf>" --use_llm --force_ocr --output_dir "<output_dir/"

# Force OCR without LLM
uvx marker-pdf marker_single "<path/to/file.pdf>" --force_ocr --output_dir "<output_dir/"

# Large scanned PDF — split by page range to avoid OOM
uvx marker-pdf marker_single "<path/to/file.pdf>" --page_range "0-49" --output_dir "<output_dir/part1/"
uvx marker-pdf marker_single "<path/to/file.pdf>" --page_range "50-99" --output_dir "<output_dir/part2/"
```

marker-pdf produces a subdirectory per document containing `<slug>.md` and images.

### 3C — Fallback → pdftotext

```bash
pdftotext "<path/to/file.pdf>" "<output/file.txt>"

# Preserve layout (tables, columns)
pdftotext -layout "<path/to/file.pdf>" "<output/file.txt>"
```

## Step 4 — Verify output

```bash
# Quick sanity check — word count and line count
wc -w -l "<output/file.md>"

# Check for garbled content (non-UTF8 sequences)
file "<output/file.md>"
```

If word count is suspiciously low (< 200 words for a multi-page PDF), retry with the other tool path.

## Tool maintenance

### Update xberg

```bash
brew upgrade xberg-io/tap/xberg
xberg --version
```

### Update marker-pdf

uvx always pulls the latest version on first invocation per session. To force refresh of cached venv:

```bash
uvx --reinstall marker-pdf marker_single --version
```

### Update pdftotext

```bash
# macOS
brew upgrade poppler

# Debian/Ubuntu
apt-get upgrade poppler-utils
```

### Diagnose xberg

```bash
xberg doctor
```

Reports missing system deps (tesseract, pdfium), OCR language packs, and version info.

### Clean xberg cache

```bash
# Show cache stats
xberg cache stats

# Clear all cached extractions
xberg cache clear

# Clear cache for one file
xberg cache clear "<path/to/file.pdf>"
```

### Uninstall

```bash
# xberg
brew uninstall xberg

# marker-pdf (no persistent install — clear uvx cache)
uvx cache clean marker-pdf
# or wipe all uvx caches
rm -rf "$(uvx env --path 2>/dev/null || echo ~/.cache/uv/tool-environments)"
```

## Quick decision table

| Scenario | Command |
|---|---|
| Machine-readable PDF → Markdown | `xberg extract file.pdf --format markdown` |
| Scanned PDF, no LLM | `uvx marker-pdf marker_single file.pdf --force_ocr --output_dir out/` |
| Academic paper, best quality | `uvx marker-pdf marker_single file.pdf --use_llm --force_ocr --output_dir out/` |
| Large PDF (> 100 pages), machine-readable | `xberg batch` or `xberg extract --pages` in chunks |
| Large scanned PDF | marker-pdf with `--page_range` in chunks |
| CI / no ML deps allowed | `xberg extract` only |
| Fallback / minimal env | `pdftotext file.pdf out.txt` |
