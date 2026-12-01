<p align="center">
  <img src="docs/logo.svg" alt="Markdown Docs" width="160" height="160" />
</p>

# @sullux/markdown-docs

A zero-dependency, local-first static documentation website generator compiling GitBook-style Markdown documentation folders into fast, responsive, searchable HTML websites.

📖 **Official Documentation:** [https://sullux.com/projects/markdown/markdown-docs/](https://sullux.com/projects/markdown/markdown-docs/)

## Overview

Built on `@sullux/markdown-compiler` and `@sullux/markdown-html`, `@sullux/markdown-docs` compiles directories of Markdown files into production-ready static documentation sites with zero third-party dependencies. It operates both as a standalone CLI utility and as a Node.js library.

It features automatic `SUMMARY.md` navigation hierarchy parsing, embedded client-side search, a responsive 3-column layout with mobile navigation drawers, native dual light/dark themes with system preference tracking and toggle persistence, static asset bundling, and declarative `docs.yaml` site configuration.

## Quick Start

### Start With My Agent

Copy and paste this prompt to your AI coding agent:

```text
Install the @sullux/markdown-docs tool and its agent skill in this project:
1. Install the package with the project's package manager (e.g. `yarn add -D @sullux/markdown-docs` or `npm install -D @sullux/markdown-docs`).
2. Install the skill with `npx skills add Sullux/markdown --skill markdown-docs -y` (or read `node_modules/@sullux/markdown-docs/skills/markdown-docs/SKILL.md`).

Load the `markdown-docs` skill, then ask me what documentation site I would like to build.
```

### Start By Hand

#### Installation

```bash
yarn add @sullux/markdown-docs
# or install globally
yarn global add @sullux/markdown-docs
```

#### Usage (CLI)

```bash
# Generate static HTML site from a docs directory
markdown-docs -i ./docs -o ./_site -t "Project Documentation"
```

#### Usage (Programmatic)

```javascript
const { generateSite } = require('@sullux/markdown-docs')

const result = generateSite({
  input: './docs',
  output: './dist',
  baseUrl: '/docs',
})

console.log(`Generated ${result.pageCount} pages at ${result.output}`)
```

For complete guides, configuration options, and CLI references, see the [official documentation](https://sullux.com/projects/markdown/markdown-docs/).

## Contributing & License

Please see the [Monorepo README](../../README.md) for contribution guidelines, testing instructions, and license details.
