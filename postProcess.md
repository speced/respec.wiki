# `postProcess`

**Type:** `Array<(config: Object, document: Document, utils: Object) => void | Promise<void>>`
**Default:** `[]`

An array of functions that run **after** ReSpec has finished all processing. Use this to make final modifications to the generated document, add custom markup, or run validation.

## Usage

```js "example": "Add a custom paragraph after processing"
function addBuildInfo(config, document) {
  const p = document.createElement("p");
  p.textContent = `Built on ${new Date().toDateString()}.`;
  document.querySelector("#sotd").append(p);
}

var respecConfig = {
  postProcess: [addBuildInfo],
};
```

```js "example": "Async post-processing"
async function addVersionBadges(config, document) {
  const links = document.querySelectorAll("a[data-needs-version]");
  for (const link of links) {
    const version = await fetchVersion(link.dataset.needsVersion);
    link.textContent = `v${version}`;
  }
}

var respecConfig = {
  postProcess: [addVersionBadges],
};
```

## Function signature

Each function receives three arguments:

| Argument | Type | Description |
|----------|------|-------------|
| `config` | `Object` | The `respecConfig` object (plus internal ReSpec state) |
| `document` | `Document` | The fully-processed ReSpec document |
| `utils` | `Object` | ReSpec utility functions (e.g. for showing errors) |

## Notes

- Functions run **in order**, awaiting async functions before proceeding
- At this point, all headings, ToC, dfn panels, links, and boilerplate are already generated
- Changes made in `postProcess` appear in both the live preview and the saved HTML export
- For pre-processing before ReSpec starts, see [`preProcess`](preProcess)
- To be notified when ALL processing (including postProcess) is done, use [`respecIsReady`](respecIsReady)
