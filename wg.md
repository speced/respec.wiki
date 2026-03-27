# `wg`

**⚠️ Deprecated.** Use [`group`](group) instead.

Previously used to set the full name of the Working Group. The `group` option replaces this and all related `wg*` options — it auto-configures the group name, patent policy, homepage, and mailing list from a single short name.

## Migration

```js "example": "Old approach (deprecated)"
var respecConfig = {
  wg: "Web Payments Working Group",
  wgURI: "https://www.w3.org/groups/wg/payments/",
  wgPatentURI: "https://www.w3.org/groups/wg/payments/ipr",
  wgPublicList: "public-payments-wg",
};
```

```js "example": "New approach"
var respecConfig = {
  group: "payments",
};
```

See [`group`](group) for the full list of available group short names.
