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

## Notes

- When `data-number` is set and [`github`](github) is configured, ReSpec downloads the issue content from GitHub and embeds it
- The `title` attribute is interpreted as HTML — see [`title` attributes](title-attributes)
- Use [`issue-summary`](issue-summary) to generate a collected list of all issues in the document
- Issues are numbered automatically (e.g. "Issue 1", "Issue 2")
