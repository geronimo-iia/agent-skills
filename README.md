# Agent Skills

A Claude Code plugin providing skills for AI-assisted development — research papers, Python projects, and GitHub Pages setup.

## Installation

```bash
claude plugin add https://github.com/geronimo-iia/agent-skills
```

Or local:

```bash
claude --plugin-dir ./agent-skills
```

## Skills

| Skill | Description |
|---|---|
| [research-paper](skills/research-paper/SKILL.md) | Process academic papers (PDF or URL) into a knowledge base via extract → analysis → synthesis pipeline |
| [research-extraction](skills/research-extraction/SKILL.md) | Deep extraction of research corpora into structured knowledge documents using a subagent/reviewer pattern |
| [python-setup](skills/python-setup/SKILL.md) | Scaffold Python projects and run quality checks with uv, ruff, pyright, pytest |
| [github-pages-setup](skills/github-pages-setup/SKILL.md) | Set up GitHub Pages with MkDocs Material and automatic deployment workflow |

## License

[MIT](LICENSE.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
