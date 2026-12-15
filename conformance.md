# `<section id="conformance">`

A `<section>` with `id="conformance"` tells ReSpec to insert the standard RFC 2119 conformance boilerplate. Add any spec-specific conformance text after the placeholder — ReSpec will prepend the boilerplate above it.

**If your spec uses RFC 2119 keywords** (MUST, SHOULD, MAY, etc.), you need this section. ReSpec will warn you if RFC 2119 keywords are present but the conformance section is missing:

```
Warning: Document uses RFC2119 keywords but lacks a conformance section.
Hint: Please add a <section id="conformance">.
```

## Usage

```html "example": "Conformance section with custom text"
<section id="conformance">
  <p>This specification defines conformance criteria that apply
  to a single product: the <em>widget</em>.</p>
</section>
```

## Suppressing the boilerplate

Add `class="override"` to take full control and write your own conformance text without any generated boilerplate:

```html "example": "Custom conformance text, no generated boilerplate"
<section id="conformance" class="override">
  <h2>Conformance</h2>
  <p>This document defines requirements for implementations. An implementation
  is conformant if it satisfies all the normative requirements herein.</p>
</section>
```

## Notes

- Required for specifications that contain normative material (MUST, SHALL, etc.)
- The boilerplate includes the RFC 2119 keyword definitions ("MUST", "SHOULD", "MAY", etc.)
- Your custom text follows the boilerplate — it can include additional conformance classes, profiles, or requirements
- If the section is empty, only the boilerplate is shown
- Conformance sections are always normative. If you add `class="informative"`, ReSpec removes it and warns you.
- `class="override"` skips all generated content. ReSpec still removes `class="informative"`.
