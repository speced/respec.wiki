# `<pre>` and `<code>` elements

ReSpec automatically syntax-highlights `<pre>` and `<code>` elements using [highlight.js](https://highlightjs.org/). Highlighting runs in a Web Worker — it doesn't block the main thread.

## Basic usage

```html "example": "Auto-detected syntax highlighting"
<pre>
function fetch(url) {
  return new Promise(resolve => {
    // ... JS is auto-detected
  });
}
</pre>
```

```html "example": "Explicitly specify the language"
<pre class="css">
.widget {
  display: flex;
  color: #336;
}
</pre>
```

## Supported languages (built-in)

`abnf`, `css`, `html`, `http`, `javascript` (`js`), `json`, `xml`, `webidl`

## Disable highlighting

```html "example": "Disable for a specific block"
<pre class="nohighlight">
pseudocode or plain text here
</pre>
```

## Load additional languages

Warning: ReSpec deprecates the `highlight-load-lang` worker action. ReSpec will remove this action.

```js "example": "Load Solidity syntax highlighting"
async function loadSolidity() {
  const response = await fetch("https://example.com/highlightjs-solidity.js");
  const langScript = await response.text();
  const worker = await document.respec.worker;
  worker.postMessage({
    action: "highlight-load-lang",
    langScript,
    propName: "hljsDefineSolidity",
    lang: "solidity",
  });
  return new Promise(resolve => {
    worker.addEventListener("message", function listener({ data }) {
      if (data.action === "highlight-load-lang" && data.lang === "solidity") {
        worker.removeEventListener("message", listener);
        resolve();
      }
    });
  });
}

var respecConfig = {
  preProcess: [loadSolidity],
};
```

Fetch the language script in the main thread. Send the script text as `langScript` instead of `langURL`. Using `langURL` may fail in at least one browser.

## Notes

- Highlighting is done in a Web Worker and is non-blocking
- Language is auto-detected if no class is specified
- Use [`nohighlight`](nohighlight) to disable for a block
- Use [`nolinks`](nolinks) to prevent auto-linking of URLs inside code blocks (Markdown mode)
