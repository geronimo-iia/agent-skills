---
name: python-setup
description: >-
  Scaffold new Python projects and run quality checks (format, lint, type check, tests).
  Use when starting a new Python project, setting up project structure, or running
  code quality checks. Covers uv, ruff, pyright, pytest, and GitHub Actions CI.
title: "Python Setup & Quality"
summary: "Scaffold Python projects and run quality checks with uv, ruff, pyright, pytest"
read_when:
  - Starting new Python projects
  - Setting up Python development environment
  - Running code quality checks
  - Setting up CI/CD for Python projects
status: active
last_updated: "2026-07-27"
---

# Python Setup & Quality

## Project structure

```
my-project/
├── pyproject.toml
├── README.md
├── .gitignore
├── my_project/         # or src/my_project/ for src layout
│   ├── __init__.py
│   └── py.typed
└── tests/
    └── test_my_project.py
```

## Init new project

```bash
mkdir my-project && cd my-project
uv init
uv add --dev ruff pyright pytest pytest-cov
```

## `pyproject.toml` template

```toml
[project]
name = "my-project"
version = "0.1.0"
description = "Short description"
authors = [{ name = "Your Name", email = "you@example.com" }]
readme = "README.md"
license = "MIT"
requires-python = ">=3.11,<4"
dependencies = []

[dependency-groups]
dev = [
    "ruff ~= 0.9",
    "pyright ~= 1.1",
    "pytest >= 9",
    "pytest-cov >= 7",
]

[tool.uv]
package = true
cache-dir = "./.cache"

[tool.coverage.paths]
source = ["my_project"]

[tool.coverage.run]
branch = true
data_file = ".cache/coverage"
source = ["my_project"]
omit = ["tests/*", ".venv/*"]

[tool.coverage.report]
exclude_lines = ["pragma: no cover", "raise NotImplementedError"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--strict-markers -r sxX --cov=my_project --cov-report=html --cov-report=term-missing:skip-covered"
cache_dir = ".cache"

[tool.ruff]
cache-dir = ".cache/ruff"
line-length = 120
indent-width = 4
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "UP", "B", "C4", "A", "N", "SIM", "I", "TCH", "RUF"]
ignore = ["E501"]
fixable = ["ALL"]

[tool.ruff.format]
quote-style = "double"
indent-style = "space"
docstring-code-format = true

[tool.pyright]
include = ["my_project"]
exclude = ["**/node_modules", "**/__pycache__"]
ignore = ["tests"]
reportMissingImports = true
reportMissingTypeStubs = false
pythonVersion = "3.11"

[build-system]
requires = ["setuptools>=82"]
build-backend = "setuptools.build_meta"
```

## `.gitignore`

```
.venv/
.cache/
__pycache__/
*.egg-info/
dist/
site/
```

## Install and sync

```bash
uv sync
```

## Quality checks

### Format

```bash
uv run ruff format --check .   # check only
uv run ruff format .           # apply
```

### Lint

```bash
uv run ruff check .            # check only
uv run ruff check --fix .      # auto-fix
```

### Type check

```bash
uv run pyright
```

### Tests

```bash
uv run pytest                          # all tests with coverage
uv run pytest tests/test_foo.py        # single file
uv run pytest tests/test_foo.py::test_bar  # single test
uv run pytest --no-cov                 # skip coverage (faster)
```

### Full check

```bash
uv run ruff format --check . && uv run ruff check . && uv run pyright && uv run pytest
```

### Fix then check

```bash
uv run ruff format . && uv run ruff check --fix . && uv run pyright && uv run pytest
```

## GitHub Actions CI

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12", "3.13"]

    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v5
        with:
          version: "latest"

      - name: Set up Python ${{ matrix.python-version }}
        run: uv python install ${{ matrix.python-version }}

      - name: Install dependencies
        run: uv sync

      - name: Format check
        run: uv run ruff format --check .

      - name: Lint
        run: uv run ruff check .

      - name: Type check
        run: uv run pyright

      - name: Tests
        run: uv run pytest
```

## Release to PyPI

`.github/workflows/release.yml`:

```yaml
name: Release

on:
  push:
    tags:
      - "v*"

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v5

      - name: Build
        run: uv build

      - name: Publish to PyPI
        uses: pypa/gh-action-pypi-publish@release/v1
        with:
          password: ${{ secrets.PYPI_API_TOKEN }}
```
