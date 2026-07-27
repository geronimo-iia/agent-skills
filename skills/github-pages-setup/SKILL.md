---
name: github-pages-setup
description: >-
  Set up GitHub Pages with MkDocs Material for documentation sites with automatic deployment.
  Use when creating documentation websites, setting up project documentation, or deploying
  markdown content to GitHub Pages. Do not use for static HTML sites or Jekyll projects.
compatibility: Requires GitHub repository with Actions enabled
---

# GitHub Pages Setup

## Setup process

### 1. Create `mkdocs.yml`

Write this file to the project root, updating `site_name`, `site_url`, `repo_url`, and `repo_name`:

```yaml
site_name: Your Project Name
site_description: Brief description of your project
site_url: https://username.github.io/repository-name/
repo_url: https://github.com/username/repository-name
repo_name: username/repository-name

theme:
  name: material
  palette:
    - scheme: default
      primary: blue
      accent: blue
      toggle:
        icon: material/brightness-7
        name: Switch to dark mode
    - scheme: slate
      primary: blue
      accent: blue
      toggle:
        icon: material/brightness-4
        name: Switch to light mode
  features:
    - navigation.tabs
    - navigation.sections
    - navigation.expand
    - navigation.path
    - navigation.top
    - search.highlight
    - search.share
    - content.code.copy
    - content.code.annotate

plugins:
  - search:
      lang: en
  - mermaid2:
      arguments:
        theme: |
          ^(JSON.parse(__md_get("__palette").index == 1)) ?
          'dark' : 'light'

markdown_extensions:
  - admonition
  - pymdownx.details
  - pymdownx.highlight:
      anchor_linenums: true
  - pymdownx.inlinehilite
  - pymdownx.snippets
  - pymdownx.superfences:
      custom_fences:
        - name: mermaid
          class: mermaid
          format: !!python/name:pymdownx.superfences.fence_code_format
  - attr_list
  - md_in_html
  - pymdownx.emoji:
      emoji_index: !!python/name:materialx.emoji.twemoji
      emoji_generator: !!python/name:materialx.emoji.to_svg
  - toc:
      permalink: true
      title: On this page

nav:
  - Home: README.md

copyright: Copyright &copy; 2025 Your Name

extra:
  social:
    - icon: fontawesome/brands/github
      link: https://github.com/username
```

### 2. Create `.github/workflows/pages-build-deployment.yml`

```yaml
name: pages-build-deployment

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.x'

      - name: Cache dependencies
        uses: actions/cache@v3
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
          restore-keys: |
            ${{ runner.os }}-pip-

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install "mkdocs-material<9.0"
          pip install mkdocs-mermaid2-plugin

      - name: Build MkDocs
        run: mkdocs build --verbose

      - name: Setup Pages
        uses: actions/configure-pages@v3

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v2
        with:
          path: ./site

  deploy:
    if: github.ref == 'refs/heads/main'
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v2
```

### 3. Configure GitHub Pages

- Go to repository Settings → Pages
- Set Source to "GitHub Actions"
- Optionally add custom domain in "Custom domain" field

## File structure created

```
project/
├── mkdocs.yml
└── .github/workflows/
    └── pages-build-deployment.yml
```

## Troubleshooting

- **Navigation not appearing**: Check file paths in `mkdocs.yml` nav section
- **Mermaid not rendering**: Ensure `mermaid2` plugin is installed and configured
- **Build failures**: Check GitHub Actions logs for missing dependencies
- **Custom domain issues**: Verify CNAME file and DNS configuration
