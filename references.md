# `<section id="references">`

Adding a `<section id="references">` lets you add custom content to the references section. ReSpec appends the auto-generated normative and informative references after any custom content.

## Usage

```html "example": "References section with custom intro"
<section id="references">
  <p>Unless otherwise specified, all references are to the
  latest published version of the respective specification.</p>
  <!-- Normative and informative references follow automatically -->
</section>
```

## Notes

- If you don't add `<section id="references">`, ReSpec still generates the references section automatically
- Custom content is placed before the auto-generated reference lists
- References are generated from `[[CITE]]` usage throughout the document plus any [`localBiblio`](localBiblio) entries
- A `[[CITE]]` that matches the spec's own `shortName` adds no reference entry. ReSpec shows the spec title in a `<cite>` element, or the `shortName` as written in `[[CITE]]` if the spec has no title.
