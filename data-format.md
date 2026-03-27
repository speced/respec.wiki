# `data-format`

**Applies to:** `<section>` and other block elements

Marks the content of an element as Markdown, overriding the document's default format for that element. Use this to mix Markdown sections in an otherwise HTML document.

## Usage

```html "example": "Markdown section in an HTML document"
<section data-format="markdown">

## Introduction

This is **Markdown** content inside an HTML document.

- List item one
- List item two

</section>
```

## Notes

- Only supports `"markdown"` as a value
- The content is processed as GitHub Flavored Markdown — headings create nested `<section>` elements automatically
- For including external Markdown files, combine with [`data-include`](data-include) and [`data-include-format="markdown"`](data-include-format)
- See the [Markdown guide](markdown) for detailed usage
