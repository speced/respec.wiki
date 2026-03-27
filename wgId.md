# `wgId`

**⚠️ Deprecated.** Use [`group`](group) instead.

Previously used to specify the numeric W3C Working Group identifier. The [`group`](group) option replaces this automatically.

## Migration

```js "example": "Replace wgId with group"
// Before:
// wgId: 107714,

// After:
var respecConfig = {
  group: "webapps", // short name — see respec.org/w3c/groups/
};
```
