# `canonicalURI`

**Type:** `string | "edDraft" | "TR"`
**Default:** `undefined`

Sets the `<link rel="canonical">` URL for the document, helping search engines identify the authoritative version.

## Basic usage

```js "example": "Point canonical to TR/ location"
var respecConfig = {
  shortName: "payment-request",
  canonicalURI: "TR",
};
```

```js "example": "Point canonical to Editor's Draft"
var respecConfig = {
  canonicalURI: "edDraft",
};
```

```js "example": "Explicit canonical URL"
var respecConfig = {
  canonicalURI: "https://respec.org/docs/",
};
```

## Keyword values

| Value | Generates |
|-------|-----------|
| `"TR"` | `https://www.w3.org/TR/shortName/` |
| `"edDraft"` | The value of [`edDraftURI`](edDraftURI) |

## Notes

- Use `"TR"` for the published version to ensure search engines index the stable W3C TR/ URL rather than the Editor's Draft
- Omit for documents where canonicalization isn't needed (e.g. unofficial drafts)
