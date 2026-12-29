---
name: summarize
description: >-
  Extract clean text or generate one-shot summaries from URLs, local files
  (PDF, DOCX, PPTX, audio), and YouTube videos using `summarize` CLI, with
  `markitdown` and `fabric` fallbacks. Use when you need fast extraction or
  a one-shot summary without indexing into the knowledge base.
metadata:
  version: "2.0.0"
---

# Summarize

Extract clean text for host-agent reasoning, or delegate heavy summarization to the local inference stack.

## Install

```bash
brew install summarize          # Primary all-in-one CLI (or: npm i -g @steipete/summarize)
uv tool install llm             # Optional: stdin/pipe fallback
```
*(Note: `markitdown` and `fabric` run zero-install via `uvx`.)*

## Routing Strategy (Antigravity + Local Stack)

Choose the execution mode based on input size and task goal:

### Mode A: Host-Agent Reasoning (Default for short/medium inputs & QA)
Use `--extract --plain --metrics off` to pull clean text into Antigravity's context without spawning a nested LLM call:

```bash
summarize "https://example.com" --extract --plain --metrics off
summarize "document.pdf" --extract --plain --metrics off
summarize "https://youtu.be/<id>" --youtube auto --extract --plain --metrics off
```

### Mode B: Local Stack Delegation (For huge docs, long videos, or batch runs)
Omit `--extract` to delegate summarization to the default local model configured in `~/.summarize/config.json` (via `agentgateway` / `rapid-mlx` / Ollama), or override explicitly:

```bash
# Uses default local endpoint from ~/.summarize/config.json
summarize "https://example.com" --length medium
summarize "large-report.pdf" --length long
summarize "https://youtu.be/<id>" --youtube auto --slides --slides-ocr

# Explicit provider overrides
summarize "https://example.com" --model ollama/gemma4
summarize "https://example.com" --model google/gemini-3-flash-preview
```

> **Important:** Never pass `--cli agy` when running inside Antigravity to avoid recursive agent spawning.

## Structured Extraction Patterns (`fabric`)

Pipe extracted text into `fabric` when you need opinionated analysis rather than a generic summary:

```bash
summarize "https://example.com" --extract --plain | uvx fabric --pattern extract_wisdom
summarize "notes.txt" --extract --plain | uvx fabric --pattern extract_ideas
```

## Zero-Install Fallback (`markitdown` + `llm`)

Use only if `summarize` is unavailable in the current environment:

```bash
uvx markitdown file.docx
curl -s "https://jina.ai"
```

## When NOT to Use

Use `ctx_fetch_and_index` instead when the content needs to be indexed and searchable later in the same session. Outputs from this skill are one-shot and not stored in the knowledge base.
