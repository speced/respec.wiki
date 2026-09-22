# Localizing ReSpec

ReSpec generates boilerplate text (headers, section titles, references, notes) in the language of the spec being authored. This guide explains how that works and how to contribute translations for a new language.

## How localization works

Each module that produces user-visible text maintains its own `localizationStrings` object. At the top of the module you'll find something like:

```js
const localizationStrings = {
  en: {
    references: "References",
    norm_references: "Normative references",
    info_references: "Informative references",
  },
  ja: {
    references: "参考文献",
    norm_references: "規範的参考文献",
    info_references: "参照用参考文献",
  },
};

const l10n = getIntlData(localizationStrings);
```

`getIntlData` returns a proxy backed by the `localizationStrings` object. At runtime it reads the [`lang`](lang) attribute on the `<html>` element and returns the matching locale's strings. If a key is missing for the active locale, it falls back to `en`; if `en` is missing it too, ReSpec throws. A region subtag also falls back to its base language, so `zh-Hans` finds the `zh` strings.

## Currently supported locales

| Code | Language   |
|------|------------|
| `cs` | Czech      |
| `de` | German     |
| `en` | English (default) |
| `es` | Spanish    |
| `fr` | French     |
| `ja` | Japanese   |
| `ko` | Korean     |
| `nl` | Dutch      |
| `zh` | Chinese (Simplified) |

Not every module has translations for all locales. Partial coverage is fine — missing keys fall back to English automatically.

## Adding a new language

### Step 1 — Find all modules with localizable strings

```bash
grep -rn "localizationStrings" src/ | grep -v "getIntlData\|l10n ="
```

46 modules carry `localizationStrings`. Run the command above rather than trusting this
table, which lists the main ones and goes stale:

| Path | What it localizes |
|------|-------------------|
| `src/w3c/templates/headers.js` | Document header labels (editor, author, this version, …) |
| `src/w3c/conformance.js` | Conformance section text and RFC 2119 keyword interpretation |
| `src/w3c/templates/sotd.js` | Status of This Document boilerplate |
| `src/w3c/abstract.js` | Abstract section heading |
| `src/w3c/level.js` | Level/version labels |
| `src/w3c/linter-rules/required-sections.js` | Missing-section warnings |
| `src/aom/*.js`, `src/dini/*.js` | The AOM and DINI profiles carry their own abstract, conformance and header strings |
| `src/core/render-biblio.js` | References section headings |
| `src/core/dfn-index.js` | Index section headings |
| `src/core/structure.js` | Table of Contents heading |
| `src/core/issues-notes.js` | Note/Warning/Issue/Example block labels |
| `src/core/examples.js` | Example block labels |
| `src/core/figures.js` | Figure captions |
| `src/core/tables.js` | Table captions |
| `src/core/informative.js` | "This section is non-normative." text |
| `src/core/data-tests.js` | Test suite link labels |
| `src/core/title.js` | Document title boilerplate |
| `src/core/inlines.js` | Inline variable/term labels |
| `src/core/id-headers.js` | Section link labels |
| `src/core/templates/show-people.js` | People list labels |
| `src/core/github.js` | GitHub integration labels |
| `src/core/best-practices.js` | Best practices labels |
| `src/core/mdn-annotation.js` | MDN annotation labels |
| `src/core/link-to-dfn.js` | Definition link error messages |
| `src/core/linter-rules/*.js` | Linter warning messages |
| `src/ui/*.js` | ReSpec UI strings |

### Step 2 — Add your locale to each module

Open each file above and add a new key to its `localizationStrings` object. Use an existing locale as a template:

```js
const localizationStrings = {
  en: {
    references: "References",
    norm_references: "Normative references",
    info_references: "Informative references",
  },
  // ... existing locales ...
  pt: {                                   // ← add your locale
    references: "Referências",
    norm_references: "Referências normativas",
    info_references: "Referências informativas",
  },
};
```

A few things to keep in mind:

- The locale code must match a valid [BCP 47 language tag](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) primary subtag (e.g. `pt`, `ar`, `hi`).
- Some string values are functions, not plain strings. For example, `keywordInterpretation` in `w3c/conformance.js` returns an `HTMLElement`. Translate the text inside the template literal, but keep the function signature and HTML structure intact.
- Partial coverage is welcome. Only add keys you are confident about. Missing keys fall back to English.

### Step 3 — Set the language in your spec

To test your translation, set the `lang` attribute on the spec's `<html>` element:

```html
<html lang="pt">
```

Set it on the `<html>` element. `lang` is not a `respecConfig` option: `core/l10n` reads
`document.documentElement.lang` when the module loads, so a value in `respecConfig` never
reaches it. For a right-to-left language, set [`dir`](dir) as well.

### Step 4 — Test in the browser

Open the spec in your browser. ReSpec reads `lang` and applies the matching strings. Check:

- Section headings (Abstract, References, Index, TOC)
- Header labels (Editor, Authors, This version)
- Note/Warning/Issue blocks
- The Conformance section (if your spec uses RFC 2119 keywords)

You can also temporarily set `document.documentElement.lang` in the browser console to switch locales without editing the source.

### Step 5 — Submit a pull request

1. Fork [speced/respec](https://github.com/speced/respec) and create a branch named `l10n-<locale>` (e.g. `l10n-pt`).
2. Commit your changes with a message like: `l10n: add Portuguese (pt) translations`.
3. Open a pull request against `main`. Reference issue [#4796](https://github.com/speced/respec/issues/4796) in the PR body.
4. A maintainer will review and may ask native speakers to verify the translations.

## Tips for translators

- **Do not translate element names or attribute names** that appear in error/warning messages. For example, `<section>`, `data-cite`, `testSuiteURI` should remain as-is.
- **Preserve pluralization logic** in function-valued strings. Languages differ in how they handle singular vs plural, so adapt the logic rather than collapsing it to one form.
- **Right-to-left languages** (Arabic, Hebrew, etc.): translations are welcome. Note that the CSS layout may need a separate fix to fully support RTL; open an issue to track that work alongside the strings PR.
- If you are unsure about a translation, leave a comment in the PR and mark it with `(needs review)`.
