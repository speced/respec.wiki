# `check-punctuation` linting rule

**Default:** `false`

Warns when a `<p>` element does not end with punctuation. Helps maintain consistent typographic quality in specifications.

## Example violation

```html
<!-- BAD: paragraph ends without punctuation -->
<p>The widget is initialized during construction</p>
```

## How to fix

Add a period (or other appropriate punctuation) at the end of the paragraph.

## How to enable

```js "example": "Enable check-punctuation"
var respecConfig = {
  lint: {
    "check-punctuation": true,
  },
};
```

## How to disable

```js "example": "Disable this rule"
var respecConfig = {
  lint: { "check-punctuation": false },
};
```
