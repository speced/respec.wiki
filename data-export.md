# `data-export` / `.export`

**Applies to:** `<dfn>`

Marks a definition as exported: other specifications can link to it with [`xref`](xref). ReSpec automatically exports generated WebIDL and CDDL definitions. It also exports WebIDL `<dfn>` elements you write unless they have `data-noexport` or are in an informative section. ReSpec automatically exports any `<dfn>` with a non-empty `data-dfn-type` other than `dfn`, unless it has `data-noexport` or `data-cite`. ReSpec automatically exports shorthand prose CDDL forms like `cddl-type` only when the page has a `<pre class="cddl">` block without `data-no-cddl`. Use this for prose concepts.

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
- ReSpec **automatically exports** generated WebIDL definitions (like interfaces, attributes, methods, and dictionary members) and generated CDDL definitions (types, keys, values). It also exports WebIDL `<dfn>` elements you write unless they have `data-noexport` or are in an informative section. ReSpec automatically exports any `<dfn>` with a non-empty `data-dfn-type` other than `dfn`, unless it has `data-noexport` or `data-cite`. ReSpec automatically exports shorthand prose CDDL forms like `cddl-type` only when the page has a `<pre class="cddl">` block without `data-no-cddl`. You do not need `data-export` for those definitions.
- Use `data-noexport` to explicitly prevent a definition from being exported (e.g. if it would shadow a same-named definition from another spec)
- ReSpec automatically adds `data-noexport` to `<dfn>` elements you write in `<section class="informative">`, not generated WebIDL or CDDL definitions. Add `data-export` or `.export`, or put the definition in a `<section class="normative">` subsection, to override this.
- ⚠️ **Do not place exported `<dfn>` elements in `<section id="abstract">` or other unnumbered sections** (SotD, introductory sections). Doing so causes a crash in the terms index ([bug #5133](https://github.com/speced/respec/issues/5133)). Define terms in a numbered section such as a "Terminology" or "Definitions" section instead.
