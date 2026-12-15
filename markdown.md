# Using Markdown with ReSpec

ReSpec supports [GitHub Flavored Markdown (GFM)](https://github.github.com/gfm/) for writing specification content.

## Enable globally

```js "example": "Enable Markdown for the whole document"
var respecConfig = {
  format: "markdown",
};
```

With `format: "markdown"`, the entire `<body>` is treated as Markdown. Keep all content flushed to the left — whitespace is significant in Markdown.

## Enable for a single section

```html "example": "Markdown for one included section"
<section data-include="my-section.md"
         data-include-format="markdown"></section>
```

## Automatic sectioning

Markdown headings create nested `<section>` elements automatically:

```markdown "example": "Headings become sections"
## Introduction

Some text.

### Background

More text.
```

## Custom heading IDs

```markdown "example": "Custom heading ID"
## My Heading {#my-custom-id}
```

## Figures

An image with a title becomes a `<figure>` with `<figcaption>`:

```markdown "example": "Markdown figure"
![alt text](diagram.svg "Caption for the figure")
```

## Code blocks

Use triple-backtick fences with a language hint:

````markdown "example": "Syntax-highlighted code block"
```js
async function fetchData() {
  return await fetch("/api/data.json");
}
```
````

For WebIDL blocks:

````markdown "example": "WebIDL block in Markdown"
```webidl
[Exposed=Window]
interface Example {
  undefined doThing();
};
```
````

For Mermaid diagrams:

````markdown "example": "Mermaid diagram in Markdown"
```mermaid "title": "Request flow"
graph LR
  Client --> Server
```
````

When `diagrams` is on, a `mermaid` fence becomes a diagram figure. The W3C profile turns `diagrams` on by default. Add `"title"` after `mermaid` to set the figure caption. When `diagrams` is off, the fence stays a plain code block.

## Mixing HTML and Markdown

HTML elements and Markdown can be mixed, but require a blank line between the tag and the content:

```markdown "example": "HTML and Markdown mixed"
<div class="note">

This is **Markdown** inside an HTML element.

</div>
```

## Notes

- Markdown is interpreted as GFM — standard Markdown plus tables, strikethrough, and task lists
- All ReSpec HTML features (xref, dfn panels, WebIDL, lint rules) work inside Markdown content
- To prevent auto-linking of URLs in code blocks, add `class="nolinks"` to the `<pre>` element
- Whitespace matters — keep Markdown content aligned to the left margin
