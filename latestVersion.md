# `latestVersion`

**Type:** `string`
**Default:** auto-generated from `shortName`

The URL of the latest version of this specification. For W3C Working Groups, ReSpec sets this to `https://www.w3.org/TR/shortName/`, except for no-track documents. Set this for Community Groups, Business Groups, or to change the default.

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
