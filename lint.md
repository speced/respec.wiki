# `lint`

**Type:** `boolean | LintRules`
**Default:** `true`

Controls ReSpec's built-in linter. When enabled, the linter checks the document for common mistakes and best practice violations, showing warnings in the document header.

## Basic usage — enable all rules

```js "example": "Linting is on by default"
var respecConfig = {
  // lint: true is the default — no need to set it explicitly
};
```

## Disable all linting

```js "example": "Disable linter entirely"
var respecConfig = {
  lint: false,
};
```

## Enable or disable individual rules

```js "example": "Configure individual lint rules"
var respecConfig = {
  lint: {
    "no-http-props": false,       // disable (was on by default)
    "no-unused-dfns": true,       // enable (was off by default)
    "check-punctuation": "warn",  // warn instead of error
  },
};
```

## Available rules

| Rule | Default | What it checks |
|------|---------|----------------|
| [`a11y`](a11y) | `false` | Accessibility issues |
| [`check-charset`](check-charset) | `false` | Missing or duplicate `<meta charset="utf-8">` |
| [`check-internal-slots`](check-internal-slots) | `false` | Internal slot references missing the `.` separator (`\|obj\|.[[slot]]`) |
| [`check-punctuation`](check-punctuation) | `false` | Missing punctuation at end of paragraphs |
| [`informative-dfn`](informative-dfn) | `false` | Definitions in informative sections |
| [`local-refs-exist`](local-refs-exist) | `true` | Local `#fragment` links that don't resolve |
| [`no-captionless-tables`](no-captionless-tables) | `true` | Tables without a `<caption>` |
| [`no-dfn-in-abstract`](no-dfn-in-abstract) | `false` | `<dfn>` elements in abstract, SotD, or other unnumbered sections |
| [`no-headingless-sections`](no-headingless-sections) | `true` | Sections without a heading |
| [`no-http-props`](no-http-props) | `true` | Non-HTTPS URLs in config |
| [`no-unused-dfns`](no-unused-dfns) | `false` | Defined terms never referenced |
| [`no-unused-vars`](no-unused-vars) | `false` | WebIDL variables never used |
| [`privsec-section`](privsec-section) | `false` | Missing Privacy and Security Considerations section |
| [`wpt-tests-exist`](wpt-tests-exist) | `false` | `data-tests` attributes pointing to non-existent WPT tests |

## Suppress a single violation inline

Use `data-lint-ignore` to suppress a specific warning on an element:

```html "example": "Suppress a lint warning on one element"
<table data-lint-ignore="no-captionless-tables">
  <tr><td>data</td></tr>
</table>
```

## Notes

- Rule severity can be `true` (error), `"warn"` (warning), or `false` (disabled)
- Linting errors appear as red banners in the document header; warnings appear as yellow
