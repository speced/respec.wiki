# `lang`

**Type:** `string`
**Default:** `"en"`

Sets the language of the document. Corresponds to the `lang` attribute on the `<html>` element.

## Basic usage

```html "example": "French-language document"
<html lang="fr">
```

## Notes

- Set directly on the `<html>` element, not in `respecConfig`
- Use [BCP 47 language tags](https://www.ietf.org/rfc/bcp/bcp47.txt) (e.g. `"en"`, `"fr"`, `"zh-Hans"`, `"ar"`)
- Some ReSpec-generated strings are localized for supported languages (see i18n support)
- Always pair with the correct [`dir`](dir) attribute for RTL languages
