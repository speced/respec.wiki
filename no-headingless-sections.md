# `no-headingless-sections` linting rule

**Default:** `true`

Warns when a `<section>` element does not begin with a heading element (`<h2>`–`<h6>`).

## Example violation

```html
<!-- BAD: no heading -->
<section id="intro">
  <p>Content without a heading.</p>
</section>
```

## How to fix

```html
<section id="intro">
  <h2>Introduction</h2>
  <p>Content with a heading.</p>
</section>
```

## How to disable

```js "example": "Disable this rule"
var respecConfig = {
  lint: { "no-headingless-sections": false },
};
```

## Notes

- Sections without headings are inaccessible — screen readers and ToC generation depend on headings
- This rule skips `<section>` elements with class `head` or `introductory`, or with id `abstract` or `sotd`.
