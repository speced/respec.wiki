# `preProcess`

**Type:** `Array<(config: Object, document: Document) => void | Promise<void>>`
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
  section.innerHTML = `<h2>Dynamic Content</h2><p>Generated at ${new Date().toISOString()}</p>`;
  document.body.insertAdjacentElement("beforeend", section);
}

var respecConfig = {
  preProcess: [addDynamicSection],
};
```

## Notes

- Functions are run **in order**, and ReSpec waits for each to complete before running the next
- `async` functions are fully supported — ReSpec `await`s each function
- The function receives `(config, document)` — `config` is the `respecConfig` object; `document` is the HTML document
- `preProcess` runs before structure, definitions, xref, and all other ReSpec processing — the document is still in its original source form
- For post-processing after ReSpec is done, see [`postProcess`](postProcess)
