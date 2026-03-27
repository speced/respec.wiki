# `xref`

**Type:** `boolean | string | string[] | XrefOptions`
**Default:** `true` (W3C profile)

Enables automatic cross-reference linking. When a term is wrapped in `[= =]` or `{{ }}` shorthand syntax, ReSpec automatically links it to the defining specification.

## Basic usage

```js "example": "Enable xref with web-platform profile"
var respecConfig = {
  xref: "web-platform",
};
```

Then write terms naturally — ReSpec links them automatically:

```html "example": "Automatic term linking"
<p>
  [=Queue a task=] to [=fire an event=] named "fetch"
  at the {{Window}} object.
</p>
```

## Configuration forms

### Boolean

```js "example": "Enable xref (minimal)"
var respecConfig = {
  xref: true,
};
```

### Profile name

```js "example": "Use web-platform profile"
var respecConfig = {
  xref: "web-platform",
};
```

The `"web-platform"` profile includes: HTML, INFRA, URL, WEBIDL, DOM, FETCH.

### Array of spec shortnames

```js "example": "Limit xref to specific specs"
var respecConfig = {
  xref: ["FETCH", "DOM"],
};
```

### Object (advanced)

```js "example": "Profile + additional specs"
var respecConfig = {
  xref: {
    profile: "web-platform",
    specs: ["PERMISSIONS", "SCREEN-WAKE-LOCK"],
  },
};
```

## Options

| Option | Type | Description |
|--------|------|-------------|
| `profile` | `string` | Pre-defined profile name (e.g. `"web-platform"`) |
| `specs` | `string[]` | Additional spec shortnames to include in lookups |
| `url` | `string` | Custom xref API URL (advanced — not normally needed) |

## Notes

- When both `profile` and `specs` are set, both sets of specs are used for disambiguation
- To manually cite a specific spec for a term, use [`data-cite`](data-cite) on the element
- Browse and test xref lookups at [respec.org/xref](https://respec.org/xref/)
- If a term isn't found, ask the defining spec's editors to export it with [`data-export`](data-export)
- See [Auto-linking external references](Auto-linking-external-references) for detailed usage
