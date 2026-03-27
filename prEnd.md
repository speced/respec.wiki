# `prEnd`

**Type:** `string`
**Default:** `undefined`

The end date of the Proposed Recommendation review period, in `"YYYY-MM-DD"` format. Required when [`specStatus`](specStatus) is `"PR"`.

## Basic usage

```js "example": "Proposed Recommendation with review end date"
var respecConfig = {
  specStatus: "PR",
  crEnd: "2025-06-01",
  prEnd: "2025-08-01",
};
```

## Notes

- Required for `"PR"` — ReSpec will warn if missing
- `"PR"` also requires [`crEnd`](crEnd)
- Format must be `"YYYY-MM-DD"`
