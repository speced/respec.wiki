# `submissionCommentNumber`

**Type:** `string`
**Default:** `undefined`

The W3C Team comment number for a Member Submission. Required when [`specStatus`](specStatus) is `"Member-SUBM"`.

## Basic usage

```js "example": "Member Submission with comment number"
var respecConfig = {
  specStatus: "Member-SUBM",
  submissionCommentNumber: "03",
};
```

## Notes

- Generates a link to `https://www.w3.org/Submission/[year]/[number]/Comment/` in the header
- W3C staff assigns this number as part of the submission process
