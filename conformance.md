# `<section id="conformance">`

A `<section>` with `id="conformance"` tells ReSpec to insert the standard RFC 2119 conformance boilerplate. Add any spec-specific conformance text after the placeholder — ReSpec will prepend the boilerplate above it.

## Usage

```html "example": "Conformance section with custom text"
<section id="conformance">
  <p>This specification defines conformance criteria that apply
  to a single product: the <em>widget</em>.</p>
</section>
```

## Notes

- Required for specifications that contain normative material (MUST, SHALL, etc.)
- The boilerplate includes the RFC 2119 keyword definitions ("MUST", "SHOULD", "MAY", etc.)
- Your custom text follows the boilerplate — it can include additional conformance classes, profiles, or requirements
- If the section is empty, only the boilerplate is shown
