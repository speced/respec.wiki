# `latestVersion`

**Type:** `string`
**Default:** auto-generated from `shortName`

The URL of the latest version of this specification. For a W3C Working Group, or a group list that includes one, ReSpec sets this to `https://www.w3.org/TR/shortName/`. ReSpec does not set a URL or show a link for Working Group documents with a no-track status. Set this explicitly for Community Groups, Business Groups, or to override the default.

## Basic usage

```js "example": "Set latest version URL for a CG report"
var respecConfig = {
  latestVersion: "https://wicg.github.io/my-feature/",
};
```

## Notes

- For standard W3C Working Group specs, you normally don't need to set this
- Set to `null` to suppress the "Latest Published Version" link entirely
- For Community Groups publishing on GitHub Pages, set this to your GitHub Pages URL
