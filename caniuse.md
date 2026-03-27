# `caniuse`

**Type:** `string | CaniuseOptions`
**Default:** `undefined`

Adds a browser support table to the document header, sourced from [caniuse.com](https://caniuse.com).

## Basic usage

```js "example": "Browser support table for payment-request"
var respecConfig = {
  caniuse: "payment-request",
};
```

## With options

```js "example": "Show only specific browsers"
var respecConfig = {
  caniuse: {
    feature: "payment-request",
    browsers: ["chrome", "firefox", "safari", "edge"],
  },
};
```

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `feature` | `string` | required | caniuse.com feature key (the slug from the URL, e.g. `"payment-request"`) |
| `browsers` | `string[]` | all major | Browser IDs to include in the table |
| `removeOnSave` | `boolean` | `true` | Strip the widget when saving as HTML; replace with a link to caniuse.com |
| `maxAge` | `number` | `86400000` | Cache duration in milliseconds. Set to `0` for fresh data on every load. |

## Supported browser IDs

`chrome`, `edge`, `firefox`, `safari`, `ios_saf`, `and_chr`, `and_ff`, `samsung`, `op_mob`

## Notes

- The caniuse widget requires JavaScript — in saved/exported HTML it is replaced by a plain link to caniuse.com
- The feature key is the slug from the caniuse.com URL: `https://caniuse.com/FEATURE-KEY`
- `wf-*` prefixed features (Baseline/web-features) are not yet supported — they come from a different data source than the traditional caniuse dataset
- To find the right feature key, browse [caniuse.com](https://caniuse.com) and copy the URL slug
