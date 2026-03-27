# `preProcess`

**Type:** `Array<(config: Object, document: Document, utils: Object) => void | Promise<void>>`
**Default:** `[]`

An array of functions that run **before** ReSpec begins processing. Use this to fetch external data, modify the DOM before ReSpec sees it, or set up configuration that depends on async operations.

## Usage

```js "example": "Fetch data before processing begins"
async function loadFeatureData(config, document) {
  const res = await fetch("/api/features.json");
  const data = await res.json();
  // Make data available to the spec
  window.featureData = data;
}

var respecConfig = {
  preProcess: [loadFeatureData],
};
```

```js "example": "Modify the DOM before ReSpec processes it"
function addDynamicSection(config, document) {
  const section = document.createElement("section");
  section.innerHTML = `<h2>Generated on</h2><p>${new Date().toDateString()}</p>`;
  document.body.append(section);
}

var respecConfig = {
  preProcess: [addDynamicSection],
};
```

## Function signature

Each function receives three arguments:

| Argument | Type | Description |
|----------|------|-------------|
| `config` | `Object` | The `respecConfig` object (plus internal ReSpec state) |
| `document` | `Document` | The HTML document in its original, unprocessed form |
| `utils` | `Object` | ReSpec utility functions (e.g. for showing errors) |

## Notes

- Functions run **in order**, and ReSpec awaits each one before running the next
- `async` functions are fully supported
- `preProcess` runs before structure, definitions, xref, and all other ReSpec processing
- For post-processing after ReSpec is done, see [`postProcess`](postProcess)
