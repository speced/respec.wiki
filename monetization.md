# `monetization`

**Type:** `boolean | string | MonetizationOptions`
**Default:** ReSpec's payment pointer

Adds a Web Monetization `<meta>` payment pointer tag to the document. By default uses ReSpec's own payment pointer. Stripped from saved HTML unless `removeOnSave: false` is set.

## Basic usage

```js "example": "Use your own payment pointer"
var respecConfig = {
  monetization: "$wallet.example.com/my-wallet",
};
```

```js "example": "Disable monetization entirely"
var respecConfig = {
  monetization: false,
};
```

```js "example": "Keep pointer in saved HTML"
var respecConfig = {
  monetization: {
    paymentPointer: "$wallet.example.com/my-wallet",
    removeOnSave: false,
  },
};
```

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `paymentPointer` | `string` | ReSpec's pointer | The payment pointer URL |
| `removeOnSave` | `boolean` | `true` | Strip the meta tag when saving to static HTML |

## Notes

- [Web Monetization](https://webmonetization.org/) is an emerging payment standard for the web
- Setting `false` disables monetization and removes the default ReSpec pointer
