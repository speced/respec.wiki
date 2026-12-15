# `<pre class="mermaid">`

ReSpec draws [Mermaid](https://mermaid.js.org/) diagrams from text. Wrap the diagram in a [`<figure>`](figure) and ReSpec numbers it, captions it, and lists it in the [Table of Figures](tof) like any other figure.

## Usage

```html "example": "A diagram in a figure"
<figure id="release-flow">
  <pre class="mermaid">
    flowchart LR
      A[Draft] --> B[Review] --> C[Publish]
  </pre>
  <figcaption>A change goes from draft to review before it is published</figcaption>
</figure>

<p>As shown in <a href="#release-flow"></a>, every change gets a review.</p>
```

The empty `<a href="#release-flow">` fills in "Figure N", the same as for any other [figure](figure).

In a [Markdown](markdown) document, a fenced block tagged `mermaid` becomes the same `<figure>`. A title after the tag becomes the `<figcaption>`:

````markdown "example": "A diagram in Markdown"
```mermaid "title": "A change goes from draft to review before it is published"
flowchart LR
  A[Draft] --> B[Review] --> C[Publish]
```
````

## Notes

- Write the diagram with Mermaid 12.1.0 syntax. ReSpec's tests cover flowcharts, sequence diagrams, class diagrams, state diagrams, and pie charts
- A `<figcaption>` is required, as for any other [figure](figure). A fence without a `"title"` has no caption, so ReSpec warns about the missing caption
- A Markdown fence has no `id`. To link to the diagram, write the `<figure>` in HTML and give it an `id`
- A `<pre class="mermaid">` outside a `<figure>` still draws, but it gets no number and ReSpec warns: "Diagrams should be inside a `<figure>`."
- A fence in a file pulled in with [`data-include`](data-include) works too, when the include uses `data-include-format="markdown"`
- The `<figcaption>` is the diagram's accessible name for screen readers
- Readers get a button that flips the diagram to its text and a button that copies the text
- A wide diagram switches to a narrow layout on a phone
- In [dark mode](dark-mode), the diagram follows the page colors
- Snapshots saved from the ReSpec menu keep the diagram and both buttons
- A mistake in the diagram text shows an error card in place of the drawing, with the failing line marked, and adds an error to the ReSpec pill
- "Could not load the diagram renderer." means the drawing code did not load. The diagrams stay as text. ReSpec loads `respec-pele.js` next to the ReSpec script first. If that fails, ReSpec tries a hosted copy at `https://www.w3.org/Tools/respec/respec-pele`. ReSpec runs the code as an inline script. You get this error if both fail to load or if a Content Security Policy blocks inline scripts. Preview your spec over `http://` instead of `file://` so ReSpec can load the local file
- "Could not draw the diagrams: the fonts were still loading." means a web font took too long to load. Check the font links in your document and reload
- "Could not draw a diagram." is a bug in ReSpec, not in your diagram. Please file an issue with the diagram text
- Set `diagrams` to `false` in your [`respecConfig`](Configuring-ReSpec) to leave every `<pre class="mermaid">` and `mermaid` fence alone
- Other ReSpec profiles do not draw diagrams. In them, a `mermaid` fence stays a normal code block
- Also see [Figures](ReSpec-Editor's-Guide#figures) in the Editor's Guide
