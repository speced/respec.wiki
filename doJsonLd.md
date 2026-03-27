# `doJsonLd`

**Type:** `boolean`
**Default:** `false`

Adds a `<script type="application/ld+json">` element with schema.org metadata describing the document. Useful for search engine discoverability.

## Basic usage

```js "example": "Enable JSON-LD metadata"
var respecConfig = {
  doJsonLd: true,
  canonicalURI: "TR",
  license: "w3c-software-doc",
};
```

## Notes

- Also requires [`canonicalURI`](canonicalURI) and [`license`](license) to be set for the JSON-LD to be complete
- Generated metadata includes: document title, editors, abstract, citations, publish date, copyright
- The JSON-LD uses the `TechArticle` schema.org type
