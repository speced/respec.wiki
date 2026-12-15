# `no-dfn-in-abstract` linting rule

**Default:** `false`

Warns when a `<dfn>` element appears in `<section id="abstract">`, `<section id="sotd">`, or any other unnumbered section.

The abstract is a summary of the spec, not a definitions section. Definitions placed there are semantically out of place and appear in the terms index without section numbers.

## How to enable

```js "example": "Enable no-dfn-in-abstract rule"
var respecConfig = {
  lint: { "no-dfn-in-abstract": true },
};
```

## Example violation

```html
<!-- BAD: dfn in the abstract -->
<section id="abstract">
  <p>This spec defines the <dfn class="export">widget</dfn> API.</p>
</section>
```

## How to fix

Move the definition to a numbered section:

```html "example": "Define terms in a Terminology section"
<section id="abstract">
  <p>This spec defines the Widget API.</p>
</section>

<section>
  <h2>Terminology</h2>
  <p>A <dfn class="export">widget</dfn> is a user interface component.</p>
</section>
```

## How to disable

```js "example": "Disable this rule"
var respecConfig = {
  lint: { "no-dfn-in-abstract": false },
};
```

## Notes

- This rule is opt-in (`false` by default) — many existing specs have dfns in their abstract
- Applies to all `<dfn>` elements, not just exported ones
- Exported dfns in unnumbered sections cause a terms index crash in some versions of ReSpec — see [bug #5133](https://github.com/speced/respec/issues/5133)
