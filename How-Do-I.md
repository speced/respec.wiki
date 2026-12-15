# How Do I…

Common tasks for ReSpec spec editors.

---

## Link to a term in another spec

Use the `[= term =]` shorthand after enabling [`xref`](xref):

```js "example": "Enable xref"
var respecConfig = {
  xref: "web-platform", // or true, or ["FETCH", "DOM"]
};
```

```html "example": "Link to an external term"
<p>Run these steps to [=fetch=] a resource.</p>
<p>Fire an [=event=] named "load" at the {{Window}} object.</p>
```

Browse available terms at [respec.org/xref](https://respec.org/xref/).

---

## Define a term so other specs can link to it

```html "example": "Export a definition"
<p>The <dfn class="export">fetch</dfn> algorithm takes a request...</p>
```

The `class="export"` class makes the term available in the xref database after the spec is crawled (usually about 6 hours after publication). See [`class="export"`](data-export).

---

## Link to a section in the same document

```html "example": "Self-link to a section"
As described in <a href="#authentication"></a>.
<!-- Empty href auto-fills with "§ N Authentication" -->
```

---

## Add a normative or informative citation

```html "example": "Normative and informative citations"
This follows [[!FETCH]] (normative).
See also [[INFRA]] (informative).
```

The `!` prefix makes it normative. See the [Shorthands Guide](Shorthands-Guide).

---

## Link to a specific anchor in another spec

Use [`data-cite`](data-cite):

```html "example": "Link to specific anchor in another spec"
<a data-cite="FETCH#concept-request">request</a>
<a data-cite="!HTML#event-loop">event loop</a>
```

---

## Define a WebIDL interface

```html "example": "WebIDL interface with prose definitions"
<section data-dfn-for="Widget" data-link-for="Widget">
  <h2>The <code>Widget</code> interface</h2>
  <pre class="idl">
  [Exposed=Window]
  interface Widget {
    readonly attribute DOMString name;
    undefined update(optional WidgetOptions options = {});
  };
  </pre>
  <p>The <dfn>name</dfn> attribute returns the widget's name.</p>
  <p>The <dfn>update()</dfn> method updates the widget.</p>
</section>
```

See the [WebIDL Guide](WebIDL-Guide).

---

## Add browser support data

```js "example": "Add caniuse browser support table"
var respecConfig = {
  caniuse: "payment-request",
};
```

```js "example": "Add MDN compatibility annotations"
var respecConfig = {
  mdn: true, // uses shortName as key
};
```

---

## Include content from another file

```html "example": "Include an HTML section"
<section data-include="sections/api.html"></section>
```

```html "example": "Include a Markdown file"
<section data-include="sections/intro.md"
         data-include-format="markdown"></section>
```

Requires HTTP — see [`data-include`](data-include).

---

## Mark a section as non-normative

```html "example": "Informative section"
<section class="informative">
  <h2>Use Cases</h2>
  <p>This section is non-normative.</p>
</section>
```

ReSpec adds "This section is non-normative." automatically.

---

## Add a note, warning, or editor's note

```html "example": "Note box"
<div class="note">
  <p>Implementations should handle this case carefully.</p>
</div>
```

```html "example": "Editor's note (stripped before publication)"
<p class="ednote">TODO: clarify this algorithm.</p>
```

---

## Sort a list alphabetically

```html "example": "Auto-sorted list"
<ul data-sort>
  <li>Zebra</li>
  <li>Apple</li>
  <li>Mango</li>
</ul>
```

See [`data-sort`](data-sort).

---

## Link tests to an assertion

```html "example": "Annotate assertion with WPT tests"
<p data-tests="test-basic.https.html,test-error.html">
  The user agent MUST reject the Promise if...
</p>
```

Requires [`testSuiteURI`](testSuiteURI) in config. See [`data-tests`](data-tests).

---

## Suppress a linting warning

```html "example": "Suppress a lint warning on one element"
<table data-lint-ignore="no-captionless-tables">
  <tr><td>data without caption</td></tr>
</table>
```

See [`lint-ignore`](lint-ignore).

---

## Run code before/after ReSpec processes the document

```js "example": "preProcess and postProcess"
async function fetchData(config, document) {
  // runs before ReSpec
}

function cleanup(config, document) {
  // runs after ReSpec
}

var respecConfig = {
  preProcess: [fetchData],
  postProcess: [cleanup],
};
```

See [`preProcess`](preProcess) and [`postProcess`](postProcess).

---

## Know when ReSpec is done

```js "example": "Wait for ReSpec to finish"
await document.respec.ready;
// document is now fully processed
```

See [`document.respec`](document.respec).

---

## Export the spec to static HTML

Click the **ReSpec pill** (top-right corner) → **Save as HTML**.

This produces a standalone HTML file with all scripts removed — suitable for W3C publication.

Alternatively, calling `await document.respec.toHTML()` outputs the same HTML as a string programmatically. 