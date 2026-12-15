# `data-link-type`

**Applies to:** `<a>`

Limits a link to definitions of one type. Shorthands set this for you, so you rarely need to set it.

## Values

| Value | Use for | Shorthand |
|-------|---------|-----------|
| `"dfn"` | Prose concept definitions | `[= term =]` |
| `"idl"` | WebIDL definitions | `{{ term }}` |
| `"biblio"` | Bibliography references | `[[SPEC]]` |
| `"element"` | HTML/SVG element names | `[^ element ^]` |
| `"cddl-type"` | CDDL type definitions | `{^ type ^}` |
| `"cddl-key"` | CDDL key definitions | `{^ type/key ^}` |
| `"cddl-value"` | CDDL value definitions | `{^ type/"value" ^}` |

## Notes

- Use shorthands instead of setting this attribute by hand. `[= =]`, `{{ }}`, and `[[]]` set `data-link-type` for you, except when citing your own spec or using `{{ }}` inside `<dfn>` or `<a>`.
- When no `data-link-type` is set on an `<a>`, ReSpec infers the type from context (inside a WebIDL block → IDL; in prose → dfn)
- See [Shorthands Guide](Shorthands-Guide) for the full shorthand syntax reference
