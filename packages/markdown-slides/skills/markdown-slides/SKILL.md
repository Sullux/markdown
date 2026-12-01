---
name: markdown-slides
description: Build zero-dependency Markdown presentation decks using @sullux/markdown-slides (CLI `ms` / `markdown-slides`, composable built-in & Markdown `.md` templates, `Main.md` chrome, 2D `Canvas` layout, fenced sub-documents `:::`, file transclusion, stepped transitions, speaker notes, and dual-screen presenter view). Use when creating, editing, or compiling slide decks.
---

# @sullux/markdown-slides Skill

`@sullux/markdown-slides` compiles directories of Markdown slides and sub-decks into self-contained, uniformly scaled HTML presentations with dual-screen presenter mode, stepped transitions, and zero runtime dependencies.

## Documentation

* **Online Documentation (Recommended for users):** [https://sullux.com/projects/markdown/markdown-slides/](https://sullux.com/projects/markdown/markdown-slides/)
* **Local Package Docs (when installed via npm/yarn):** `node_modules/@sullux/markdown-slides/docs/SUMMARY.md`

---

## 1. CLI & Programmatic API

Commands (`ms` is the short alias for `markdown-slides`):
```bash
ms -i ./my-deck -o ./_slides            # Build deck
ms add 03-architecture -t Split         # Scaffold slide and register in slides.yaml
ms --templates                          # List built-in & custom templates
ms update                               # Update global @sullux/markdown-slides
```

Programmatic API:
```js
const { buildDeck, parseArgs } = require('@sullux/markdown-slides')
const res = await buildDeck({ input: './my-deck', output: './_slides' })
// Returns { slideCount, output }
```

---

## 2. Deck Configuration (`slides.yaml`)

```yaml
title: "Architecture Review"
ratio: "16:9"          # "16:9" (1920x1080) or "4:3" (1440x1080)
theme: "dark"          # "dark" or "light"
main: Main.md          # Optional root layout template (auto-discovered if Main.md exists)
slides:
  - 01-cover.md
  - 02-overview.md
  - title: "Deep Dive" # Nested sub-deck
    slides:
      - deep-dive/01-model.md
```

---

## 3. Built-in Templates

Select per slide via YAML frontmatter `template: <Name>` (defaults to `Title/Content`):

| Template | Layout Behavior |
| :--- | :--- |
| `Cover` | Centered title (`#`), subtitle (`##`), and metadata paragraphs. |
| `Title/Content` | Header (`#`) separated from scrolling-free body content. |
| `Header/Columns/Footer` | Partitions blocks by `---` into header, *N* equal columns, and footer. |
| `Split` | Partitions blocks by `---` into *N* equal side-by-side columns. |
| `Media` | Unpadded edge-to-edge canvas for full-bleed images/diagrams. |
| `Quote` | Centers a single blockquote or statement callout. |
| `Canvas` | 2D spatial positioning using frontmatter `layout: { id: [x, y] }` coordinates. |

---

## 4. Custom & `Main.md` Markdown Templates

Create `<Name>.md` in the deck root or `templates/` directory (or `Main.md` for global deck chrome/CSS):
* Use `<slot />` (or `<slot name="header" />`) to inject slide content.
* Use `base: TemplateName` in frontmatter to inherit from built-in or parent templates.
* Include `<style>...</style>` and HTML elements (with relative `images/...` assets auto-collected).
* Sub-documents (fenced containers and transclusions) do **not** inherit `Main.md` chrome.

---

## 5. 2D Canvas, Fenced Sub-Documents (`:::`), & Transclusion

* **File Transclusion:** `![diagram](./sub-diagram.md)` compiles and inlines an external Markdown file (with cyclic include protection).
* **Fenced Sub-Document Container:**
  ```markdown
  ::: Canvas {height="400px"}
  ---
  clip: false
  layout:
    hero: [65%, 20%]
    caption: [65%, 75%]
  transitions: ['#hero', '#caption']
  ---

  ![Hero](./images/hero.jpg){#hero .fade-edges}

  Photo caption {.caption #caption}
  :::
  ```
  * Attach `#id`, `.class`, and attributes directly to Markdown blocks/spans (`{#id .cls}`) rather than raw HTML.
  * `clip: false` (or `overflow="visible"`) allows canvas items to spill outside the container box without clipping (contained at the 1920x1080 `.deck-canvas` boundary).

---

## 6. Speaker Notes, Transitions, & Presenter Controls

* **Speaker Notes:** Frontmatter `notes:` (supports multiline YAML `|` block scalars; inline HTML comments are ignored).
* **Stepped Transitions:** `steps: true` in frontmatter reveals list items/columns sequentially; `transitions: ['#a', '#b']` reveals selectors in order.
* **Keyboard Shortcuts:** `Right`/`Space`/`l` (next step/slide), `Left`/`h` (prev), `S` (notes drawer), `P` (dual-screen presenter window via `BroadcastChannel`), `F` (fullscreen).
