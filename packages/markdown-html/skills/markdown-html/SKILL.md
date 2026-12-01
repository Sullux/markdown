---
name: markdown-html
description: Convert between Markdown and clean semantic HTML using @sullux/markdown-html (zero-dependency bidirectional converter with syntax highlighting, KaTeX/Mermaid head asset collection, custom renderers, and AST attribute serialization). Use when rendering Markdown to HTML or converting HTML back to GFM Markdown.
---

# @sullux/markdown-html Skill

`@sullux/markdown-html` provides fast, dependency-free bidirectional conversion between Markdown (or `@sullux/markdown-compiler` ASTs) and clean, semantic HTML.

## Documentation

* **Online Documentation (Recommended for users):** [https://sullux.com/projects/markdown/markdown-html/](https://sullux.com/projects/markdown/markdown-html/)
* **Local Package Docs (when installed via npm/yarn):** `node_modules/@sullux/markdown-html/docs/SUMMARY.md`

---

## 1. Core API

```js
const {
  markdownToHtml,
  htmlToMarkdown,
  toMarkdown,
  parseHtml,
  toAst,
} = require('@sullux/markdown-html')
```

---

## 2. Converting Markdown to HTML (`markdownToHtml`)

`markdownToHtml(markdownOrAst, options)` returns `{ html, head, toString() }`:
* `html`: Rendered HTML string (`toString()` also returns `html`, so template literals work directly).
* `head`: Deduplicated array of `<link>` / `<script>` asset tags required by detected features (KaTeX for `$...$` / `$$...$$` / ```` ```math ````, Mermaid for ```` ```mermaid ````).

```js
const { html, head } = markdownToHtml('# Hello\n\n$E = mc^2$')
```

### Key Options
* `headingIds` (`boolean`, default `true`): Auto-generate slugified `id` attributes on headings (explicit `{#my-id}` overrides the slug).
* `slugify` (`(text, usedSlugs) => string`): Custom heading slug generator.
* `wikilinks` (`boolean`, default `true`): Toggle `[[wikilink]]` parsing.
* `codeRenderers` (`Record<string, (node, options) => string | { html, head }>`): Override rendering for fenced code block languages (e.g. `mermaid`, `math`, custom DSLs).
* `mathBlockRenderer` / `inlineMathRenderer`: Override default semantic math containers (`<div class="math-display">` / `<span class="math-inline">`).
* `tokenizers` (`Record<string, Tokenizer>`): Extend built-in compile-time syntax highlighting (`js`, `json`, `yaml`, `bash`, `html`, `sql`).

### Element Attribute Rendering
Generic AST `id` and `classes` from `{...}` attribute lists serialize directly to standard HTML `id="..."` and `class="..."` on `<h1-h6>`, `<p>`, `<ul>`/`<ol>`, `<li>`, `<a>`, `<img>`, and `<span>` (`[text]{...}`). Image `width`/`height` render as inline `style="width: ...; height: ...;"`.

---

## 3. Converting HTML to Markdown (`htmlToMarkdown`)

```js
const md = htmlToMarkdown('<h1>Title</h1><p><strong>Bold</strong> and <a href="https://sullux.com">link</a>.</p>')
```

Features:
* Strips `<script>`, `<style>`, and HTML comments.
* Maps semantic tags (`h1`–`h6`, `p`, `strong`, `em`, `del`, `code`, `pre`, `blockquote`, `ul`, `ol`, `table`, `img`, `a`, `br`, `hr`).
* Handles inline CSS promotion (`font-weight: bold`, `font-style: italic`, large heading promotion) and flattens layout tables while preserving GFM data tables with column alignments.
* Reconstructs `$...$` and `$$...$$` from `.math-inline` / `.math-display` elements (`data-latex`).
* `parseHtml(html)` / `toAst(html)` expose the intermediate DOM and compiler AST for custom pipelines.
