---
name: markdown-docs
description: Build static GitBook-style documentation websites from Markdown directories using @sullux/markdown-docs (CLI and Node.js API with SUMMARY.md navigation, docs.yaml theming, client-side search, KaTeX math, and Mermaid diagrams). Use when scaffolding, configuring, or building documentation sites.
---

# @sullux/markdown-docs Skill

`@sullux/markdown-docs` compiles directories of Markdown files and `SUMMARY.md` navigation manifests into responsive, searchable static documentation websites with dual light/dark themes and zero external runtime dependencies.

## Documentation

* **Online Documentation (Recommended for users):** [https://sullux.com/projects/markdown/markdown-docs/](https://sullux.com/projects/markdown/markdown-docs/)
* **Local Package Docs (when installed via npm/yarn):** `node_modules/@sullux/markdown-docs/docs/SUMMARY.md`

---

## 1. CLI Usage

```bash
markdown-docs -i ./docs -o ./_site
# Or via npx:
npx @sullux/markdown-docs -i ./docs -o ./_site
```

| Flag | Description |
| :--- | :--- |
| `-i, --input <dir>` | Source documentation directory (default: current working directory) |
| `-o, --output <dir>` | Output build directory (default: `<input>/_site`) |
| `-b, --base-url <url>` | Base URL prefix for subpath hosting (e.g. `/docs`) |
| `-t, --title <title>` | Override `title` in `docs.yaml` |
| `-c, --config <file>` | Custom config file path (defaults to `docs.yaml`, `docs.yml`, or `docs.json`) |
| `-h, --help` | Print CLI usage |

---

## 2. Programmatic API

```js
const { generateSite, normalizeConfig } = require('@sullux/markdown-docs')

const result = generateSite({
  input: './docs',
  output: './_site',
  baseUrl: '/projects/my-app',
  title: 'My Project Docs',
})
// Returns { pageCount, output }
```

---

## 3. Directory Structure & `SUMMARY.md`

```text
docs/
├── docs.yaml          # Site metadata, links, logo, favicon, theme colors
├── SUMMARY.md         # Sidebar hierarchy (sections, nested links, unlinked category labels)
├── README.md          # Compiled to index.html
├── logo.svg
└── guide/
    └── quick-start.md
```

* **`SUMMARY.md`:** Supports `## Section` headers, nested bullet lists of `[Title](path.md)` links, and unlinked category labels (`- Category Name` with nested links).
* **`README.md`:** Automatically compiled to `index.html` at the site root (and directory roots).

---

## 4. `docs.yaml` Configuration

```yaml
title: "My Documentation"   # Leave empty ("") if logo already contains product name
logo: logo.svg              # Or { light: "logo-light.svg", dark: "logo-dark.svg" }
favicon: logo.svg
baseUrl: ""
math: false                 # Optional force-enable KaTeX; auto-detected per page from AST
links:
  - title: "GitHub"
    url: "https://github.com/org/repo"
theme:
  light:
    bg: "#ffffff"
    accent: "#6040ff"
    codeBg: "#f8fafc"
  dark:
    bg: "#121316"
    accent: "#6040ff"
    codeBg: "#0a0b0e"
```

### Automatic Client-Side Assets
* **Search:** Generates `search-index.json` and embeds client-side search (`/` shortcut).
* **Math & Diagrams:** Pages containing `$...$`, `$$...$$`, ```` ```math ````, or ```` ```mermaid ```` automatically inject KaTeX / Mermaid client-side scripts and dispatch `@sullux/markdown:theme` custom events on light/dark theme toggle.
