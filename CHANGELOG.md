# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).


## [1.4.0] -  [Unreleased]

### Changed

- `research-extraction` skill — replaced Workflow script with a plain-language execution protocol; corpus-index replaces working-memory dump; axis extraction now uses targeted line-range reads; review gate is a separate verification pass; `extraction-state.json` tracks resumable state; formalization and anti-slop phases retained
- `research-paper` skill v0.6.0 — simplified prerequisites (removed settings.json block); slug naming convention documented; arXiv `/abs/` → `/pdf/` rewrite noted; `pdf-parse` escalation path clarified; analysis sections marked optional where appropriate; synthesis impact step made actionable
- `oracle` skill v0.3.0 — removed dated Agent tool / Workflow script Option B; `code2prompt` is now the sole documented approach
- `summarize` skill v2.0.0 — rewritten around `summarize` CLI as primary tool; introduced host-agent reasoning mode (`--extract --plain`) vs. local stack delegation; `markitdown` + `llm` demoted to zero-install fallback; `fabric` patterns retained via pipe

### Removed

- `coding-agent` skill — obsolete; Claude Code's native subagent (Task tool) and `--print` flag cover all documented patterns

## [1.3.0] - 2026-08-31

### Added

- `wiki-ingest-pdf` skill — add one or more PDFs as first-class wiki sources; folder layout (`sources/<slug>/extracted/`, `analysis/`), PDF extraction via `pdf-parse`, structured analysis via `research-paper`, source.md creation, `sources/index.md` update, and `wiki_ingest` ingest. Requires [llm-wiki](https://github.com/geronimo-iia/llm-wiki) and [llm-wiki-skills](https://github.com/geronimo-iia/llm-wiki-skills).

### Changed

- `plugin.json` v1.3.0 — added `wiki-ingest-pdf` to `longDescription`, `keywords`, and `defaultPrompt`
- `marketplace.json` — updated description to mention wiki ingest
- README — added `wiki-ingest-pdf` to skills table with llm-wiki/llm-wiki-skills dependency links

## [1.2.0] - 2026-08-31

### Added

- `coding-agent` skill — orchestrate Claude Code as background processes; parallel PR reviews via `git diff` refs; parallel issue fixing with git worktrees + tmux
- `oracle` skill v0.3.0 — second-model cross-validation pattern; `code2prompt` as recommended bundler (`--tokens`, `--diff`, `--include`/`--exclude`, `--template`); exhaustive prompt construction discipline (top/middle/bottom structure); Agent tool model override as fallback
- `summarize` skill v1.1.0 — composable pipeline (llm + markitdown + Jina Reader + fabric); URL via `curl r.jina.ai`; PDF via `uvx markitdown`; YouTube/audio via `summarize` CLI or `yt-dlp + whisper`; `fabric` patterns (`extract_wisdom`, `extract_ideas`, `summarize`); local model support via `llm-ollama`

### Changed

- `.claude-plugin/plugin.json` — renamed plugin from `agent-skills` to `geronimo-skills`; `agent-skills` name is reserved by Anthropic for official marketplace plugins
- `.claude-plugin/marketplace.json` — renamed plugin entry to `geronimo-skills`; fixed `source` from relative `"./"` to absolute `"https://github.com/geronimo-iia/agent-skills"` (relative path fails when fetched from GitHub)
- README — updated install command to `geronimo-skills@geronimo-iia`; added coding-agent, oracle, summarize to skills table

## [1.1.0] - 2026-08-26

### Added

- `pdf-parse` skill — dual-path PDF extraction: xberg for machine-readable PDFs, marker-pdf via uvx for scanned/image PDFs, pdftotext fallback; includes tool install, update, cache, and uninstall
- `kb-conventions` skill — canonical KB directory layout (`sources/<slug>/`, `analysis/`, `drafts/`, `synthesis/`), source.md template (paper.json schema), confidence annotation markers, analysis frontmatter schema, synthesis impact rules, anti-slop reference
- `anti-slop` skill — structural writing rules, four slop-pattern detectors (confidence theater, false enumeration, balance theater, fake precision), formatting rules (no `---` separators, header discipline, bold discipline, table theater, concept inflation), self-audit checklist
- `.claude-plugin/marketplace.json` — repo registered for Claude Code marketplace discovery

### Changed

- `research-paper` skill v0.4.0 — delegates PDF extraction to `pdf-parse`; delegates KB conventions to `kb-conventions`; adds source.md creation at Step 2 and population at Step 4b; updated directory layout to `sources/<slug>/extracted.md`
- `research-extraction` skill — new `Acquisition` phase runs research-paper Steps 1–3 per source automatically (mkdir, acquire, pdf-parse, source.md creation); adds status file (`extraction-status.md`), runId persistence (`extraction-runid.txt`), per-axis issue logs (`review-issues-<axis>.md`), axis idempotency; updated paths to `sources/<slug>/` layout
- `.claude-plugin/plugin.json` v1.1.0 — added `skills` pointer, `interface` block with all skills described, updated keywords
- README — updated description and skill table to include pdf-parse, kb-conventions, anti-slop

### Removed

- `mkdocs.yml` and `.github/workflows/pages-build-deployment.yml` — MkDocs/GitHub Pages removed; consumer is Claude Code, not a browser; `docs_dir: mkdocs_temp` pattern was fragile
- `github-pages-setup` skill — moved to `deprecated/`; inconsistent to provide a skill that automates a pattern we removed from this repo
- `python-setup` skill — moved to `deprecated/`; to be replaced by an llm-wiki Python conventions page

## [1.0.0] - 2026-07-27

### Added

- `.claude-plugin/plugin.json` — repo is now a Claude Code plugin (`claude plugin add`)
- `research-extraction` skill — deep multi-source corpus extraction with subagent/reviewer pattern and confidence annotation
- `python-setup` skill — unified Python project scaffold + quality checks (uv, ruff, pyright, pytest)

### Changed

- Skills moved into `skills/` subdirectory to match Claude plugin convention
- `research-paper` skill v0.2.0 — confidence annotation system (`[DIRECT]`/`[INFERRED]`/`[SPECULATIVE]`), KB divergence markers, inline PDF extraction (marker-pdf tips merged in)
- `github-pages-setup` skill — templates inlined, removed external file dependencies
- README — installation instructions added, skill order by value

### Removed

- `agentctl` artifacts: `agentctl.toml`, `index.json`, all `lifecycle.yaml` files, CI agentctl pipeline
- `python-scaffold`, `python-quality`, `semantic-commit`, `asdf`, `jq`, `handoff` skills (deprecated)
- `marker-pdf` skill (key content merged into `research-paper`)
- `agentctl` skill (superseded by native Claude Code tooling)

## [0.3.0] - 2026-07-16

### Added

- `research-paper` skill — process academic papers (PDF or URL) into a knowledge base following the `sources → extract → analysis → studies → synthesis` pipeline
- `github-pages-setup` skill for setting up GitHub Pages with MkDocs Material and automatic deployment
- GitHub Pages documentation site with MkDocs Material theme
- Automatic deployment workflow for documentation updates

### Changed

- `agentctl` skill updated to v0.5.1 — added `--force` flag to `hub refresh` command for cache bypass
- README — skills listed as table, consistent formatting

## [0.2.0] - 2026-07-16

### Changed

- `agentctl` skill updated to v0.4.0 — expanded description, title, and `read_when` to cover hub registry, skill management, and config commands

## [0.1.0] - 2025-01-16

### Added
- Initial skills: `agentctl`, `python-scaffold`, `python-quality`, `semantic-commit`, `marker-pdf`, `asdf`, `jq`
- `index.json` generated via `agentctl`
- CI workflow publishing `index.json` on push to `main`
- `agentctl.toml` with hub id `geronimo-iia/agent-skills`
