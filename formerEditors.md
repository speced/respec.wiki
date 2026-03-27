# `formerEditors`

**Type:** `Person[]`
**Default:** `[]`

An array of [person objects](person) listing past editors of the document. Shown below the current [`editors`](editors) list.

## Basic usage

```js "example": "List former editors"
var respecConfig = {
  editors: [
    { name: "Alice Smith", company: "Example Corp", w3cid: 11111 },
  ],
  formerEditors: [
    { name: "Bob Jones", company: "Old Corp", w3cid: 22222 },
    { name: "Carol White", retiredDate: "2022-06-30", w3cid: 33333 },
  ],
};
```

## Notes

- Use `formerEditors` to keep a clean current `editors` list while acknowledging past contributors
- Alternatively, add a `retiredDate` to a person in `editors` to show them inline as "until [date]"
- See [person](person) for full documentation of person object fields
