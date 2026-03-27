# `<section id="idl-index">`

Generates a consolidated WebIDL index — all the WebIDL definitions in the spec gathered into one place, formatted as a single block.

## Usage

```html "example": "IDL index appendix"
<section id="idl-index" class="appendix">
  <!-- All WebIDL from across the document appears here -->
</section>
```

```html "example": "IDL index with custom heading and intro"
<section id="idl-index" class="appendix">
  <h2>Complete API Definition</h2>
  <p>The following shows the complete WebIDL for this specification.</p>
  <!-- WebIDL is inserted after the custom content -->
</section>
```

## Notes

- Collects every `<pre class="idl">` block in the document and combines them
- If the spec has no WebIDL, the section still appears with a note saying there's no IDL
- Add custom content (heading, intro paragraph) before the IDL — ReSpec appends the IDL after it
- Typically placed as an informative appendix
