# `highlightVars`

**Type:** `boolean`
**Default:** `false`

Enables click-to-highlight for `<var>` elements in algorithms. When a reader clicks a variable, all instances of that variable in the same algorithm are highlighted, making it easier to trace variable usage through long algorithms.

## Basic usage

```js "example": "Enable variable highlighting"
var respecConfig = {
  highlightVars: true,
};
```

## Notes

- Variables must be marked up with `<var>` elements: `Let <var>request</var> be a new request.`
- Highlighting is scoped to the nearest enclosing `<ol>` algorithm step list
- The `|variable|` shorthand in Markdown mode automatically generates `<var>` elements
