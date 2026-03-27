# `local-refs-exist` linting rule

**Default:** `true`

Warns when an `href="#fragment"` link points to an anchor that doesn't exist in the document.

## Example violation

```html
<section id="foo">...</section>

<!-- BAD: #bar doesn't exist in the document -->
<a href="#bar">link</a>
```

## How to fix

Either fix the `href` to point to an existing ID, or add the missing ID to the target element.

## How to disable

```js "example": "Disable this rule"
var respecConfig = {
  lint: { "local-refs-exist": false },
};
```
