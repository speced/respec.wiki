# `localBiblio`

**Type:** `Object`
**Default:** `{}`

Adds custom bibliography entries that are not in the [SpecRef database](https://www.specref.org/), or overrides existing entries for this document.

## Basic usage

```js "example": "Add a custom bibliography entry"
var respecConfig = {
  localBiblio: {
    "MY-SPEC": {
      title: "My Custom Specification",
      href: "https://example.org/my-spec/",
      status: "ED",
      publisher: "Example Community Group",
    },
  },
};
```

Then cite it in the document as `[[MY-SPEC]]` (informative) or `[[!MY-SPEC]]` (normative).

## Entry fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | `string` | **Required.** The title of the referenced document |
| `href` | `string` | URL of the document |
| `status` | `string` | Publication status (e.g. `"ED"`, `"WD"`, `"REC"`) |
| `publisher` | `string` | Publishing organization |
| `pages` | `string` | Page numbers (adds `pp.` before the value, with or without a publisher) |
| `authors` | `string[]` | List of author names |
| `date` | `string` | Publication date |
| `id` | `string` | Identifier (if different from the key) |
| `aliasOf` | `string` | Makes this entry an alias of another reference key |

## Notes

- **Prefer contributing to [SpecRef](https://www.specref.org/)** — `localBiblio` should be a last resort. Entries in SpecRef benefit all specs, not just yours.
- To override a SpecRef entry for this document only, use the same key with your custom values
- Keys are case-insensitive in citations (`[[fetch]]` and `[[FETCH]]` refer to the same entry)
