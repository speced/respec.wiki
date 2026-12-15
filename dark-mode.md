# Dark mode

W3C specs get the theme toggle unless you set `darkMode` to `false`. Readers choose light, dark, or auto from it. A spec opts into *following the reader's system preference by default* with the `color-scheme` meta tag.

## Following the system preference

```html "example": "Enable light/dark mode support"
<head>
  <meta name="color-scheme" content="light dark">
</head>
```

With this, a reader whose system asks for dark gets the dark theme without touching the toggle. Without it, the spec renders light by default and the reader can still pick dark from the toggle.

Unless you set `darkMode` to `false`, ReSpec loads the official W3C dark stylesheet from [tr-design](https://www.w3.org/StyleSheets/TR/2021/README.html#dark).

## The toggle

W3C's `fixup.js` renders the toggle and drives the theme. It stores the reader's choice in `localStorage` under `tr-theme`, enables or disables the dark stylesheet to match, and puts a `darkmode` class on `<body>` while dark is active.

It also clears the `media` attribute on the dark stylesheet as it loads, so the `(prefers-color-scheme: dark)` you see in the source is gone by the time you inspect the DOM. That is expected.

## Writing custom CSS for dark mode

A spec's own CSS has to cover two cases: the reader's system preference, and the reader picking a theme from the toggle. `light-dark()` covers both in one declaration for real properties:

```css
.my-custom-element {
  background: light-dark(#fff, #1a1a1a);
}
```

This works with the toggle because ReSpec sets the CSS `color-scheme` property on `<body>` to match whichever option the reader has checked, and `light-dark()` resolves against that.

Where `light-dark()` does not fit, write both:

```css
/* System preference */
@media (prefers-color-scheme: dark) {
  .my-custom-element { background: #1a1a1a; }
}

/* The reader picked dark from the toggle */
body:has(input[name='color-scheme'][value='dark']:checked) .my-custom-element {
  background: #1a1a1a;
}
```

ReSpec's own stylesheets use that `:has()` selector. `fixup.js` also sets `body.darkmode`, so `body.darkmode .my-custom-element` works as well.

## A dark rule needs a light counterpart

A bare `@media (prefers-color-scheme: dark)` block applies whenever the reader's system asks for dark, including when they have chosen **light** from the toggle. If you write one, pair it with a rule that wins back when the reader picks light, or use `light-dark()` instead.

## Notes

- Dark mode styles come from the W3C TR design system, so they are only available for W3C specs
- The toggle appears on every W3C spec unless `darkMode` is `false`, even without the meta tag
- Set `darkMode` to `false` in `respecConfig` to turn off dark styles and the toggle
