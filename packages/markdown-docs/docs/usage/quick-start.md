# Quick Start

Get your static documentation site up and running in seconds with `@sullux/markdown-docs`.

## Start With My Agent

Copy and paste this prompt to your AI coding agent to install `@sullux/markdown-docs` along with its skill and get started immediately:

```text
Install the @sullux/markdown-docs tool and its agent skill in this project:
1. Install the package with the project's package manager (e.g. `yarn add -D @sullux/markdown-docs` or `npm install -D @sullux/markdown-docs`).
2. Install the skill with `npx skills add Sullux/markdown --skill markdown-docs -y` (or read `node_modules/@sullux/markdown-docs/skills/markdown-docs/SKILL.md`).

Load the `markdown-docs` skill, then ask me what documentation site I would like to build.
```

---

## Start By Hand

### Installation

Run `@sullux/markdown-docs` directly using `npx` or install it globally:

```bash
# Global installation via npm
npm i -g @sullux/markdown-docs

# Global installation via yarn
yarn global add @sullux/markdown-docs

# Or run instantly via npx
npx @sullux/markdown-docs -i ./docs -o ./_site
```

### Basic Compilation

To compile a documentation directory into a static HTML website:

```bash
markdown-docs -i ./my-docs -o ./_site
```

This command scans `./my-docs` for Markdown source files and `SUMMARY.md`, applies your `docs.yaml` configuration, bundles static assets (PNGs, SVGs), and outputs a complete, responsive site into `./_site`.
