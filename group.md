# `group`

**Type:** `string | string[]`
**Default:** `undefined`

Associates the specification with a W3C working group (or other group type). ReSpec uses this to automatically configure patent policy boilerplate, group links, and the status section.

**This replaces the old [`wg`](wg), [`wgId`](wgId), [`wgURI`](wgURI), [`wgPatentURI`](wgPatentURI), and [`wgPublicList`](wgPublicList) options.**

## Basic usage

```js "example": "Associate with a Working Group"
var respecConfig = {
  group: "webapps",
};
```

```js "example": "Multiple groups (joint deliverable)"
var respecConfig = {
  group: ["webapps", "css"],
};
```

```js "example": "Disambiguate group type"
var respecConfig = {
  group: "wg/wot",  // "wg/", "cg/", "ig/", or "bg/" prefix
};
```

## Valid `specStatus` values per group type

The `group` type determines which [`specStatus`](specStatus) values are valid. Using the wrong combination produces an error.

| Group type | Examples | Valid `specStatus` values |
|------------|---------|--------------------------|
| Working Group (`wg/`) | `"webapps"`, `"css"` | `"ED"`, `"FPWD"`, `"WD"`, `"CR"`, `"CRD"`, `"PR"`, `"REC"`, `"NOTE"`, `"DNOTE"`, … |
| Community Group (`cg/`) | `"wicg"`, `"webassembly"` | `"CG-DRAFT"`, `"CG-FINAL"` |
| Business Group (`bg/`) | | `"BG-DRAFT"`, `"BG-FINAL"` |
| Interest Group (`ig/`) | | `"NOTE"`, `"DNOTE"` |

```js "example": "Community Group document — must use CG-DRAFT not ED"
var respecConfig = {
  group: "wicg",
  specStatus: "CG-DRAFT",  // NOT "ED" — that's for Working Groups
};
```

## Notes

- Browse available group short names at [respec.org/w3c/groups/](https://respec.org/w3c/groups/)
- The `group` option auto-populates patent policy, group homepage link, mailing list, and participant count
- For closed groups not listed at respec.org/w3c/groups/, use the `type/shortname` form (e.g. `"wg/csv"`) and refer to [w3.org/groups/](https://www.w3.org/groups/) to find the correct values
- When a CG and WG share the same shortname, use the prefix form to disambiguate: `"cg/wot"` vs `"wg/wot"`
- **Replaces:** `wg`, `wgId`, `wgURI`, `wgPatentURI`, `wgPublicList` — do not use those deprecated options alongside `group`
