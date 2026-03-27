# `wgURI`

**⚠️ Deprecated.** Use [`group`](group) instead.

Previously used to set the URL of the Working Group's public page. The [`group`](group) option auto-configures this.

## Migration

```js "example": "Replace wgURI with group"
// Before:
// wgURI: "https://www.w3.org/groups/wg/webapps/",

// After:
var respecConfig = {
  group: "webapps",
};
```
