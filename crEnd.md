# `crEnd`

**Type:** `string`
**Default:** `undefined`

The end date of the Candidate Recommendation review period, in `"YYYY-MM-DD"` format. You must set `crEnd` when [`specStatus`](specStatus) is `"CR"` (not `"CRD"`) or `"PR"`. This date tells implementers how long they have before the spec may advance to Proposed Recommendation.

## Basic usage

```js "example": "Candidate Recommendation with end date"
var respecConfig = {
  specStatus: "CR",
  crEnd: "2025-09-01",
};
```

## Notes

- You must set `crEnd` for `"CR"` (not `"CRD"`) and `"PR"`. ReSpec shows an error if you leave it out.
- Also required for `"PR"` (alongside [`prEnd`](prEnd))
- Format must be `"YYYY-MM-DD"`
- This is the date the group commits to maintaining the document at its current maturity level until
