# Agent Skills

Collection of skills for AI-assisted development. Each skill provides specific capabilities that agents can discover and load.

## Skills

| Skill | Description |
|---|---|
| [python-setup](python-setup/SKILL.md) | Scaffold Python projects and run quality checks with uv, ruff, pyright, pytest |
| [github-pages-setup](github-pages-setup/SKILL.md) | Set up GitHub Pages with MkDocs Material and automatic deployment workflow |
| [research-paper](research-paper/SKILL.md) | Process academic papers (PDF or URL) into a knowledge base via extract → analysis → synthesis pipeline |
| [research-extraction](research-extraction/SKILL.md) | Deep extraction of research corpora into structured knowledge documents using a subagent/reviewer pattern |


## Skill Structure

Each skill lives in its own directory with:

- `SKILL.md` — machine-readable YAML frontmatter + instructions
- `lifecycle.yaml` — install/update/uninstall hooks (optional)
- `scripts/` — helper scripts (optional)
- `assets/` — templates and examples (optional)
- `references/` — detailed documentation (optional)

## License

[MIT](LICENSE.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
