# `check-charset`

**Default:** `false`

Verifies the document has exactly one `<meta charset="utf-8">` in the `<head>`. Warns if it is missing or if multiple charset declarations are present.

## Usage

```js "example": "Enable the rule"
var respecConfig = {
  lint: {
    "check-charset": true,
  },
};
```

## What it checks

```html "example": "Correct"
<head>
  <meta charset="utf-8" />
  <!-- only one charset declaration — OK -->
</head>
```

```html "example": "Incorrect — missing charset"
<head>
  <!-- no <meta charset> — will warn -->
</head>
```

## Notes

- Off by default
- The ReSpec starter templates include `<meta charset="utf-8">` so this rule is mainly useful as a safety check on legacy documents
