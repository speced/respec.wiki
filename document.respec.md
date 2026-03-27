# `document.respec`

ReSpec adds a `respec` object to `document` when it loads. Use it to wait for processing to complete, access errors/warnings, or export the processed HTML.

## `document.respec.isReady`

A Promise that resolves when ReSpec finishes all processing.

```html "example": "Wait for ReSpec to finish"
<script>
  document.addEventListener("DOMContentLoaded", async () => {
    await document.respec.isReady;
    console.log("ReSpec done!", document.respec.errors);
  });
</script>
```

## `document.respec.errors`

An array of errors found during processing. Each item has:

| Property | Type | Description |
|----------|------|-------------|
| `message` | `string` | Error message text |
| `plugin` | `string` | Name of the ReSpec plugin that generated the error |
| `hint` | `string` | Optional hint for how to fix the error |

## `document.respec.warnings`

Same structure as `errors`, but for warnings.

## `document.respec.toHTML()`

Returns a Promise that resolves with the fully-processed document markup as a string — the same output produced by "Save as HTML".

```html "example": "Get processed HTML as a string"
<script>
  document.addEventListener("DOMContentLoaded", async () => {
    const html = await document.respec.toHTML();
    console.log("Processed HTML length:", html.length);
  });
</script>
```

## Notes

- All properties are available immediately when ReSpec loads — use `isReady` before reading `errors`/`warnings` since they may not be populated yet
- The deprecated `document.respecIsReady` was a Promise directly on `document` — the modern `document.respec.isReady` is preferred
