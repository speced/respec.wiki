# `crEnd`

**Type:** `string`
**Default:** `undefined`

The end date of the Candidate Recommendation review period, in `"YYYY-MM-DD"` format. Required when [`specStatus`](specStatus) is `"CR"` or `"CRD"`. This date tells implementers how long they have before the spec may advance to Proposed Recommendation.

## Basic usage

```js "example": "Candidate Recommendation with end date"
var respecConfig = {
  specStatus: "CR",
  crEnd: "2025-09-01",
};
```

## Notes

- Required for `"CR"` and `"CRD"` — ReSpec will warn if missing
- Also required for `"PR"` (alongside [`prEnd`](prEnd))
- Format must be `"YYYY-MM-DD"`
- This is the date the group commits to maintaining the document at its current maturity level until
