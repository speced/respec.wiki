# `isPreview`

**Type:** `boolean`
**Default:** `false`

Adds a prominent red warning banner to the document indicating that this is a preview and should not be cited or referenced. Used for preview deployments (e.g. from pull request previews) to distinguish them from official versions.

## Basic usage

```js "example": "Mark document as a preview"
var respecConfig = {
  isPreview: true,
};
```

## Notes

- Shows a large red "Preview" banner — intentionally attention-grabbing
- Useful for PR preview deployments to avoid readers accidentally citing a draft-of-a-draft
- Do not set in production specs
