# Quick Start

Get started with `@sullux/markdown-slides` in your project.

## Start With My Agent

Copy and paste this prompt to your AI coding agent to install `@sullux/markdown-slides` along with its skill and get started immediately:

```text
Install the @sullux/markdown-slides tool and its agent skill in this project:
1. Install the package with the project's package manager (e.g. `yarn add -D @sullux/markdown-slides` or `npm install -D @sullux/markdown-slides`).
2. Install the skill with `npx skills add Sullux/markdown --skill markdown-slides -y` (or read `node_modules/@sullux/markdown-slides/skills/markdown-slides/SKILL.md`).

Load the `markdown-slides` skill, then ask me what presentation deck I would like to build.
```

---

## Start By Hand

### Installation

Install the package via Yarn or NPM:

```bash
yarn add @sullux/markdown-slides
```

Or install globally to use the CLI anywhere:

```bash
yarn global add @sullux/markdown-slides
```

### Basic Usage

#### 1. Create a Slide Deck Directory

Create a folder for your slides containing a `slides.yaml` and some Markdown slides:

```text
my-presentation/
├── slides.yaml
├── 01-intro.md
└── 02-architecture.md
```

#### 2. Configure `slides.yaml`

```yaml
title: "Quarterly Review"
ratio: "16:9"
theme: "dark"

slides:
  - 01-intro.md
  - 02-architecture.md
```

#### 3. Write Slide Content

In `01-intro.md`:

```markdown
# Quarterly Architecture Review

## Sullux Engineering

Charles Sullivan & Natasha Sullivan
```

In `02-architecture.md`:

```markdown
# Core Infrastructure

---

### High-Throughput Engine
* Zero runtime dependencies
* Sub-millisecond cold starts

---

### Client Presentation
* Responsive 16:9 canvas
* Stepped transitions
```

#### 4. Build the Presentation

Run the `markdown-slides` command:

```bash
markdown-slides -i ./my-presentation -o ./dist
```

Open `./dist/index.html` in your browser to begin presenting!

### Presentation Controls

The presentation shell supports full keyboard navigation out of the box:

| Action | Shortcut |
| :--- | :--- |
| **Next Step / Slide** | `→`, `Space`, `PageDown`, `L` |
| **Previous Step / Slide** | `←`, `PageUp`, `H` |
| **First Slide** | `Home` |
| **Last Slide** | `End` |
| **Toggle Fullscreen** | `F` |
| **Toggle Speaker Notes** | `S` (or `Esc` to close) |

### Discovering Templates

To list all available slide templates directly from the CLI:

```bash
# List built-in templates
markdown-slides --templates

# List built-in and project-specific custom templates
markdown-slides -i ./my-presentation --templates
```
