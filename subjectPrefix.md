# `subjectPrefix`

**Type:** `string`
**Default:** `undefined`

Adds a prefix to mailing list feedback subjects. When set, feedback links in the document header will include this prefix in the `mailto:` subject line.

## Basic usage

```js "example": "Set mailing list subject prefix"
var respecConfig = {
  subjectPrefix: "[payment-request]",
};
```

## Notes

- Include brackets if you want them (e.g. `"[my-spec]"` not `"my-spec"`)
- Only relevant when using a mailing list for feedback (via [`wgPublicList`](wgPublicList) or similar)
- With [`github`](github) configured, GitHub issues are the preferred feedback channel
