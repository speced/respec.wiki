# `data-cite`

**Applies to:** `<a>`, `<dfn>`

Manually links an element to a specific term or section in another specification. Use this when [`xref`](xref) automatic linking doesn't work or when you need to link to a specific fragment.

**Note:** Prefer automatic `xref` linking where possible. `data-cite` is for cases where the term isn't in the xref database or when you need a precise anchor.

## Syntax

```
data-cite="SPEC-ID[/path-to-doc]#fragment"
```

- `SPEC-ID` — the spec's shortname from [SpecRef](https://www.specref.org/) (e.g. `"FETCH"`, `"HTML"`)
- `/path-to-doc` — optional sub-path within a multi-page spec
- `#fragment` — the anchor ID in the target document

Prefix with `!` to make the citation normative: `data-cite="!FETCH#concept-fetch"`

## Usage

```html "example": "Link to a definition in another spec"
<a data-cite="FETCH#concept-request">request</a>
```

```html "example": "Normative citation"
<a data-cite="!FETCH#concept-request">request</a>
```

```html "example": "Define a term as being defined in another spec"
<dfn data-cite="DOM#concept-event">event</dfn>
```

```html "example": "Link to a spec without a specific term"
<a data-cite="FETCH">the Fetch Standard</a>
```

```html "example": "Multi-page spec with path"
<a data-cite="HTML/webappapis.html#event-loop">event loop</a>
```

## Notes

- Using `data-cite="SPEC"` without a `#fragment` links to the spec itself and adds it to the bibliography
- Using `data-cite="SPEC#fragment"` links to the exact anchor — the element's text becomes the link text
- To link to a heading in another spec, use the heading's ID as the fragment
- You can browse spec shortnames and fragments at [respec.org/xref](https://respec.org/xref/) or [specref.org](https://www.specref.org/)
