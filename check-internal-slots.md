# `check-internal-slots`

**Default:** `false`

Warns when an internal slot reference like `|obj|[[slot]]` is missing the required `.` separator — it should be `|obj|.[[slot]]`.

## Usage

```js "example": "Enable the rule"
var respecConfig = {
  lint: {
    "check-internal-slots": true,
  },
};
```

## What it checks

```html "example": "Incorrect — missing dot before [[slot]]"
<p>Set |request|[[credentials]] to "include".</p>
<!-- Should be: |request|.[[credentials]] -->
```

The correct pattern is `|obj|.[[slot]]` — the `.` makes clear that the slot is a property access on the object.

## Notes

- Off by default
- See [Writing-Algorithms](Writing-Algorithms) for internal slot markup patterns
