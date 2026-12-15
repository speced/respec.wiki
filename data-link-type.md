# `data-link-type`

**Applies to:** `<a>`

Constrains a link to match only definitions of a specific type. Mostly set automatically by the shorthand syntax. You rarely need to set this manually.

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

- ReSpec adds `data-link-type` for `[= =]`, `{{ }}`, and `[[]]`, except for `[[SHORTNAME]]` self-citations and `{{ }}` inside `<dfn>` or `<a>`. Inside those elements, `{{ }}` renders as a plain `<code>` element with no `data-link-type`. Use shorthands instead of setting this attribute by hand.
- When no `data-link-type` is set on an `<a>`, ReSpec infers the type from context (inside a WebIDL block → IDL; in prose → dfn)
- See [Shorthands Guide](Shorthands-Guide) for the full shorthand syntax reference
