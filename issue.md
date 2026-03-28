# `.issue`

Marks content as an open issue box. When used with [`github`](github), can automatically embed a GitHub issue by number.

## Usage

```html "example": "Inline issue note"
<div class="issue">
  <p>We need to decide whether this should be synchronous.</p>
</div>
```

```html "example": "Embed a GitHub issue by number"
<div class="issue" data-number="363"></div>
```

```html "example": "Issue with a title"
<p class="issue" title="Needs resolution">
  Should this be normative?
</p>
```

```html "example": "Feature at Risk (W3C Rec-track docs)"
<div class="issue atrisk" data-number="42">
  <p>This feature may be removed before publication.</p>
</div>
```

## Feature at Risk

Adding `class="atrisk"` alongside `class="issue"` renders the heading as "(Feature at Risk) Issue N" — the W3C Process convention for marking features under review during CR.

When [`atRiskBase`](issueBase) is configured, `data-number` links to that tracker instead of [`issueBase`](issueBase):

```js "example": "atRiskBase config"
var respecConfig = {
  issueBase: "https://github.com/example/repo/issues/",
  atRiskBase: "https://github.com/example/repo/issues/",
};
```

## Notes

- When `data-number` is set and [`github`](github) is configured, ReSpec downloads the issue content from GitHub and embeds it
- GitHub issues with `state: "CLOSED"` render with a `closed` CSS class
- The `title` attribute is interpreted as HTML — see [`title` attributes](title-attributes)
- Works inline: `<span class="issue">…</span>` renders as a compact inline issue marker
- Use [`issue-summary`](issue-summary) to generate a collected list of all issues in the document
- Issues are numbered automatically (e.g. "Issue 1", "Issue 2")
