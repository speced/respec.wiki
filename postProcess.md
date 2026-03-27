# `postProcess`

**Type:** `Array<(config: Object, document: Document) => void | Promise<void>>`
**Default:** `[]`

An array of functions that run **after** ReSpec has finished all processing. Use this to make final modifications to the generated document, add custom sections, or post-process generated markup.

## Usage

```js "example": "Add a custom section after processing"
function addBuildInfo(config, document) {
  const section = document.querySelector("#sotd");
  const p = document.createElement("p");
  p.textContent = `Built on ${new Date().toDateString()}.`;
  section.append(p);
}

var respecConfig = {
  postProcess: [addBuildInfo],
};
```

```js "example": "Async post-processing"
async function enrichWithAPIData(config, document) {
  const links = document.querySelectorAll("a[data-needs-version]");
  for (const link of links) {
    const version = await fetchVersion(link.dataset.needsVersion);
    link.textContent = `version ${version}`;
  }
}

var respecConfig = {
  postProcess: [enrichWithAPIData],
};
```

## Notes

- Functions run **in order**, awaiting async functions before proceeding
- The function receives `(config, document)` — the document is the fully-processed ReSpec output
- At this point, all headings, ToC, dfn panels, links, and boilerplate are already generated
- Changes made in `postProcess` appear in both the live preview and the saved HTML export
- For pre-processing before ReSpec starts, see [`preProcess`](preProcess)
- For reacting to when ReSpec is fully done (including postProcess), use [`respecIsReady`](respecIsReady)
