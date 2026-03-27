# `wgPublicList`

**⚠️ Deprecated.** Use [`group`](group) instead.

Previously used to set the short name of the group's public mailing list. The [`group`](group) option auto-configures this.

## Migration

```js "example": "Replace wgPublicList with group"
// Before:
// wgPublicList: "public-webapps",

// After:
var respecConfig = {
  group: "webapps",
};
```
