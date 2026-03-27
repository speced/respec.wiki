# `<h1 id="title">`

The `<title>` element is the recommended way to set a spec title, but when you need markup in the title (e.g., for internationalization or code formatting), use a single `<h1 id="title">` element in the body.

## Usage

```html "example": "Title with markup"
<body>
  <h1 id="title">The <code>Widget</code> Interface</h1>
  <section id="abstract">
    <p>This spec defines the Widget interface.</p>
  </section>
</body>
```

## Notes

- ReSpec warns if the `<title>` element text and the `<h1 id="title">` text content don't match — keep them in sync
- Only one `<h1 id="title">` is allowed
- The `<title>` element is still required for the HTML document — the `<h1>` overrides the rendered title only
