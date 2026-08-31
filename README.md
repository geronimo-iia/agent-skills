# Agent Skills

A Claude Code plugin providing skills for knowledge-base research, PDF extraction, and slop-free writing.

## Installation

From the marketplace:

```bash
/plugin marketplace add geronimo-iia/agent-skills
/plugin marketplace update geronimo-agent-skills
/plugin install geronimo-skills@geronimo-agent-skills
```

Or local (session only):

```bash
claude --plugin-dir ./agent-skills
```

## Skills

| Skill | Description |
|---|---|
| [research-paper](skills/research-paper/SKILL.md) | Process a single paper (PDF or URL) into a KB topic — extraction, structured analysis, confidence-annotated claims, synthesis impact |
| [research-extraction](skills/research-extraction/SKILL.md) | Deep extraction of multi-source corpora with multi-axis review, resumable workflow, and status tracking |
| [pdf-parse](skills/pdf-parse/SKILL.md) | Dual-path PDF extraction: xberg for machine-readable PDFs, marker-pdf for scanned/image PDFs, pdftotext fallback |
| [kb-conventions](skills/kb-conventions/SKILL.md) | Canonical KB layout, source.md schema, confidence annotation markers, analysis frontmatter, synthesis impact rules |
| [anti-slop](skills/anti-slop/SKILL.md) | Strip AI slop from written artifacts — structural rules, slop-pattern detection, formatting rules, self-audit checklist |
| [coding-agent](skills/coding-agent/SKILL.md) | Orchestrate Claude Code as background processes — parallel PR reviews, parallel issue fixing with git worktrees |
| [oracle](skills/oracle/SKILL.md) | Second-model review pattern: bundle prompt + files for cross-validation, debugging, or independent analysis |
| [summarize](skills/summarize/SKILL.md) | Composable pipeline for summarizing URLs, PDFs, audio, and YouTube — llm + markitdown + Jina Reader + fabric |
| [wiki-ingest-pdf](skills/wiki-ingest-pdf/SKILL.md) | Add one or more PDFs as wiki sources — folder layout, extraction, structured analysis, index update, and ingest. Requires [llm-wiki](https://github.com/geronimo-iia/llm-wiki) and [llm-wiki-skills](https://github.com/geronimo-iia/llm-wiki-skills). |

MIT licensed. Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
