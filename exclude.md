# `.exclude`

Opts an element out of specific ReSpec processing.

## Usage

```html "example": "Exclude from abbreviation expansion"
<p>
  <abbr class="exclude" title="Application Programming Interface">API</abbr>
  is not automatically expanded here.
</p>
```

```html "example": "Exclude WebIDL block from the IDL index"
<aside class="example" title="Hypothetical API">
  <pre class="idl exclude">
  interface Example {
    undefined hypotheticalMethod();
  };
  </pre>
</aside>
```

## Supported elements

| Element | Effect of `.exclude` |
|---------|---------------------|
| `<abbr class="exclude">` | Prevents the abbreviation from being automatically expanded |
| `<pre class="idl exclude">` | Excludes this WebIDL block from the [`idl-index`](idl-index) |

## Notes

- Use on IDL blocks that are illustrative examples, not normative definitions that should appear in the IDL index
- The `.exclude` class does not prevent the element from being rendered — it only opts out of specific ReSpec transformations
