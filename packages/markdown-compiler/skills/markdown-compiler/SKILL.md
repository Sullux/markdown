---
name: markdown-compiler
description: Parse, transform, construct, and stringify Markdown ASTs using @sullux/markdown-compiler (zero-dependency CommonMark 0.31.2 + GFM + YAML frontmatter + math + generic attribute lists). Use when parsing Markdown, building AST nodes via Node.*, parsing YAML frontmatter, or stringifying ASTs back to Markdown.
---

# @sullux/markdown-compiler Skill

`@sullux/markdown-compiler` is a zero-dependency, purely functional Markdown AST parser, stringifier, and `Node.*` construction DSL with 100% CommonMark 0.31.2 conformance, GFM extensions, YAML frontmatter, math, and generic `{...}` attribute lists.

## Documentation

* **Online Documentation (Recommended for users):** [https://sullux.com/projects/markdown/markdown-compiler/](https://sullux.com/projects/markdown/markdown-compiler/)
* **Local Package Docs (when installed via npm/yarn):** `node_modules/@sullux/markdown-compiler/docs/SUMMARY.md`

---

## 1. Core API

```js
const {
  parse,
  stringify,
  parseAttributeList,
  extractTrailingAttributes,
  parseYaml,
  Node,
} = require('@sullux/markdown-compiler')
```

### Parsing Markdown (`parse(markdown, options)`)
Returns `{ frontmatter, blocks }`:
* `frontmatter`: Parsed YAML object from leading `--- ... ---` block (`{}` if none).
* `blocks`: Array of AST block nodes.
* `options`: Optional `{ wikilinks: false }` to disable `[[target|display]]` parsing.

### Stringifying AST (`stringify(ast)`)
Compiles `{ frontmatter, blocks }` back to canonical Markdown text.

### YAML Parsing (`parseYaml(yamlString)`)
Zero-dependency YAML parser supporting primitives, nested dicts/lists, inline JSON flow collections, and literal (`|`, `|-`, `|+`) / folded (`>`) block scalars.

---

## 2. AST Node Model & `Node.*` Builders

**Block Nodes:**
* `Node.header(level, children)` -> `{ type: 'header', level, children, id?, classes?, attributes? }`
* `Node.paragraph(children)` -> `{ type: 'paragraph', children, id?, classes?, attributes? }`
* `Node.codeBlock(language, value)` -> `{ type: 'codeBlock', language, value, languageMetadata? }`
* `Node.blockquote(children)` -> `{ type: 'blockquote', children }`
* `Node.callout(style, title, children)` -> `{ type: 'callout', style, title, children }` (GitHub `> [!NOTE]` & GitBook `{% hint %}`)
* `Node.bulletList(children, tight)` -> `{ type: 'bulletList', tight, children, id?, classes?, attributes? }`
* `Node.orderedList(children, start, tight)` -> `{ type: 'orderedList', start, tight, children, id?, classes?, attributes? }`
* `Node.listItem(children, checked)` -> `{ type: 'listItem', children, checked?, id?, classes?, attributes? }`
* `Node.table(alignments, rows)` -> `{ type: 'table', alignments, rows }` (`alignments`: `'left' | 'center' | 'right' | 'default'`)
* `Node.hr()` / `Node.html(value)` / `Node.mathBlock(value)` (`$$...$$`)

**Inline Nodes:**
* `Node.text(value)`, `Node.bold(children)`, `Node.italic(children)`, `Node.strikethrough(children)`, `Node.code(value)`
* `Node.link(url, children)` (supports optional `title`, `id`, `classes`, `attributes`)
* `Node.wikilink(target, display)`
* `Node.image(url, alt)` (supports `width`, `height`, `title`, `id`, `classes`, `attributes`)
* `span`: `{ type: 'span', children, id?, classes?, attributes? }`
* `Node.checkbox(checked)`, `Node.html(value)`, `Node.inlineMath(value)` (`$...$`), `Node.br()`

---

## 3. Generic Attribute Lists (`{...}` / `{:...}`)

Attributes are tokenized into `{ id, classes, attributes }` without domain coupling:
* **Headings & Paragraphs:** `# Title {#hero .display}` or `Caption {.caption #cap}`
* **Bracketed Spans:** `[highlighted text]{#badge .pill}`
* **List Items:** `- Step 1 {.done #s1}`
* **List Containers:** Standalone `{: #my-list .grid}` line immediately before `- item`
* **Images & Links:** `![Alt](img.png){#pic .fade width="400px" clip=false}` or `[Docs](url){.btn}`
* **Image Dimensions Shorthand:** Also supports Obsidian (`![alt|400x200](img.png)`), GitLab/Pandoc (`{width=400px}`), GitHub/VS Code (`=400x200`).
