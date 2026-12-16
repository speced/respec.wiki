# `addSectionLinks`

**Type:** `boolean`
**Default:** `true`

Controls whether `§` self-link markers are added to section headings, allowing users to link directly to a section.

## Basic usage

```js "example": "Disable section self-links"
var respecConfig = {
  addSectionLinks: false,
};
```

## Notes

- Enabled by default: a `§` marker appears next to each heading
- Clicking a `§` link jumps to that section, so you can copy its URL from the address bar
- Disable if your document uses a custom heading layout where the markers cause visual issues
