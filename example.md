# `.example`

Marks a `<pre>`, `<aside>`, or other element as a numbered example. Adds an "Example N" heading with an optional title.

## Usage

```html "example": "Code example"
<pre class="example">
  const result = navigator.credentials.get({ password: true });
</pre>
```

```html "example": "Example with a title"
<aside class="example" title="Using the Fetch API">
  <p>Here is how to make a request:</p>
  <pre>
    const res = await fetch("/data.json");
  </pre>
</aside>
```

```html "example": "Counter-example (illegal usage)"
<pre class="illegal-example">
  document.write("&lt;!-- don't do this --&gt;");
</pre>
```

## Notes

- Examples are numbered automatically ("Example 1", "Example 2", …)
- A self-link (`§`) is generated so readers can link directly to a specific example
- The `title` attribute is interpreted as HTML — see [`title` attributes](title-attributes)
- Use `class="illegal-example"` to mark a counter-example (renders with a different style)
- `<aside class="example">` can contain nested `<pre>` elements with mixed prose and code
