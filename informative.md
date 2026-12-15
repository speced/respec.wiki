# `.informative`

Marks a section as non-normative. ReSpec automatically prepends the standard "This section is non-normative." paragraph.

## Usage

```html "example": "Informative section"
<section class="informative">
  <h2>Background and Motivation</h2>
  <p>This section explains the history behind this feature…</p>
</section>
```

## Notes

- Use for introductions, use cases, examples, and explanatory material that readers are not required to implement
- The "This section is non-normative." prefix is added automatically — don't add it manually
- Combine with [`class="appendix"`](appendix) for informative appendices: `class="appendix informative"`
- Note that [`ednote`](ednote) sections are also non-normative and are typically stripped before publication
- In the W3C profile, do not add `class="informative"` to `<section id="conformance">`. ReSpec removes the class and shows a warning. Conformance sections are normative.
- ReSpec does not export `<dfn>` definitions inside an informative section. To export one, add `data-export` or `class="export"` to the `<dfn>`. You can also place it in a nested `<section class="normative">`.
