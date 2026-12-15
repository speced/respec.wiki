# `data-export` / `.export`

**Applies to:** `<dfn>`

Exports a definition so other specs can link to it with [`xref`](xref). ReSpec exports WebIDL and CDDL definitions it makes. Use this for prose concepts.

## Usage

```html "example": "Export a concept definition"
<p>The <dfn data-export>fetch</dfn> algorithm takes a request and returns a response.</p>
```

The `class="export"` form also works:

```html "example": "Export using class syntax"
<dfn class="export">request</dfn>
```

## Prevent export

```html "example": "Explicitly prevent export"
<dfn data-noexport>internal algorithm</dfn>
```

## Notes

- Exported terms are indexed by [Webref](https://github.com/w3c/webref/) and become available in the xref database within ~6 hours of publication
- Your spec must be listed in [browser-specs](https://github.com/w3c/browser-specs/) to be indexed
- **Only export terms that other specifications actually need** — internal helper concepts should not be exported
- You do not need `class="export"` for definitions in WebIDL and CDDL blocks.
- Use `data-noexport` to explicitly prevent a definition from being exported (e.g. if it would shadow a same-named definition from another spec)
- ReSpec does not export a `<dfn>` you write in an informative section, so add `class="export"`.
- ⚠️ **Do not place exported `<dfn>` elements in `<section id="abstract">` or other unnumbered sections** (SotD, introductory sections). Doing so causes a crash in the terms index ([bug #5133](https://github.com/speced/respec/issues/5133)). Define terms in a numbered section such as a "Terminology" or "Definitions" section instead.
