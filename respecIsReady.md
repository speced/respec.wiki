# `respecIsReady`

**⚠️ Deprecated.** Use `document.respec.isReady` instead. See [`document.respec`](document.respec).

Previously exposed as `document.respecIsReady`, a Promise that resolves when ReSpec finishes processing.

## Migration

```js "example": "Old approach (deprecated)"
// Before:
await document.respecIsReady;
```

```js "example": "New approach"
await document.respec.isReady;
```
