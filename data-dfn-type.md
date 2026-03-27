# `data-dfn-type`

**Applies to:** `<dfn>`

Declares the type of a definition. Used with [`data-link-type`](data-link-type) to enable type-specific linking.

## Usage

```html "example": "Explicit dfn types"
<!-- A concept definition -->
<dfn data-dfn-type="dfn">request</dfn>

<!-- An IDL attribute definition -->
<dfn data-dfn-type="attribute" data-dfn-for="Request">method</dfn>
```

## Valid values

| Value | Use for |
|-------|---------|
| `dfn` | Concepts, abstract terms, prose definitions (default) |
| `abstract-op` | Abstract operations |
| `attribute` | IDL attributes |
| `callback` | IDL callbacks |
| `constructor` | IDL constructors |
| `dict-member` | IDL dictionary members |
| `dictionary` | IDL dictionaries |
| `enum` | IDL enumerations |
| `enum-value` | IDL enumeration values |
| `event` | DOM events |
| `extended-attribute` | IDL extended attributes |
| `http-header` | HTTP headers |
| `interface` | IDL interfaces |
| `method` | IDL methods |
| `namespace` | IDL namespaces |
| `typedef` | IDL typedefs |

## Notes

- You usually don't need this attribute — ReSpec infers the type from context:
  - Inside a WebIDL block → type is inferred from the IDL
  - With `data-dfn-for` set → treated as IDL
  - Otherwise → defaults to `"dfn"`
- The `[= term =]` shorthand links to `dfn` type; `{{ term }}` links to IDL types
