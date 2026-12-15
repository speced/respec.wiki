# `<section id="issue-summary">`

Generates a consolidated list of all [`issue`](issue) boxes referenced throughout the document.

## Usage

```html "example": "Issue summary appendix"
<div class="issue" data-number="42">
  <p>We need to decide the algorithm.</p>
</div>

<!-- Later in the document: -->
<section id="issue-summary" class="appendix">
  <!-- All issue boxes are listed here automatically -->
</section>
```

## Notes

- Collects all elements with `class="issue"` across the document
- Each entry includes the issue number (if `data-number` is set), the title (if `title` attribute is set), and a link back to the issue in the document
- ReSpec marks a `data-number` issue closed only when `github` has `apiBase` and the GitHub fetch returns state `CLOSED`. The summary puts a line through the closed entry. In the document, ReSpec puts a line through the issue type and number inside `span.issue-number`. That issue number also shows `(Closed)` after it.
- Useful for tracking all open issues in a spec at a glance during review
- Typically placed as an informative appendix
