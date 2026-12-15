# `data-link-for`

**Applies to:** `<a>`, `<section>`, `<p>`, other elements

Sets the default lookup context (scope) for links — matches definitions that have a corresponding [`data-dfn-for`](data-dfn-for). Use this when two interfaces have members with the same name.

## Usage

```html "example": "Link to a scoped definition"
<!-- Link to Request's url, not Response's url -->
<a data-link-for="Request">url</a>

<!-- Preferred shorthand: -->
[= Request/url =]
{{ Request/url }}
```

```html "example": "Set scope for a whole section"
<section data-link-for="Request">
  <p>The <a>method</a> attribute returns the HTTP method.</p>
  <p>The <a>url</a> attribute returns the request URL.</p>
</section>
```

## Notes

- Set `data-link-for` on a `<section>` (or `<p>`) to apply the scope to all links within it — avoids repeating on every `<a>`
- Write an internal slot link with no interface name to use the nearest `data-link-for`: `<section data-link-for="Request"> ... {{ [[body]] }} ... </section>` links `[[body]]` to the internal slot of `Request`.
- The `[= Interface/member =]` and `{{ Interface/member }}` shorthands are preferred over `data-link-for` on individual links
- Use [`data-dfn-for`](data-dfn-for) to set scope on **definitions** (not links)
- See the [Shorthands Guide](Shorthands-Guide) for the `[= =]` and `{{ }}` syntaxes
