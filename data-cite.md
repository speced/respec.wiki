# `data-cite`

**Applies to:** any element

Manually links an element to a specific term, section, or spec — or scopes all xref lookups within a container to a specific spec.

## When to use `data-cite`

| Situation | Use |
|-----------|-----|
| Term is in the xref database | `[=term=]` shorthand (preferred) |
| Term is not exported by the defining spec | `data-cite="SPEC#anchor"` on a container |
| Linking to a section heading (not a term) | `[[[SPEC#section-id]]]` or `data-cite="SPEC#section-id"` |
| Linking to the spec itself (bibliography) | `data-cite="SPEC"` |
| Documenting a term defined elsewhere (re-exporting) | `<dfn data-cite="SPEC#dfn-id">` |

## Syntax

```
data-cite="[!]SPEC-ID[/path-to-doc][#fragment]"
```

- `!` — normative citation (omit for informative)
- `SPEC-ID` — shortname from [SpecRef](https://www.specref.org/)
- `/path-to-doc` — sub-path for multi-page specs
- `#fragment` — anchor ID in the target document

## Scoping xref lookups with `data-cite` on a container

ReSpec checks a container's `data-cite` spec first for xref lookups of `{{IDL}}`, `[=term=]`, `[^element^]`, and `<pre class="cddl">` type names inside it. A local `<dfn>` with the same term still wins over the container's `data-cite`. If an element has no `data-cite`, ReSpec falls back to `data-cite` on outer containers and `a.bibref` links in the closest `<section>`. CDDL type names from another spec only use xref inside a `data-cite` element. This is the preferred way to reference terms from specs not in your `xref` profile:

```html "example": "Scope a section's lookups to a specific spec"
<section data-cite="fileapi">
  <p>The {{Blob}} interface represents raw binary data.
  A {{File}} is a {{Blob}} with a name.</p>
</section>
```

```html "example": "Scope a single step to a specific spec"
<li data-cite="fileapi">Assert: |data| is a {{Blob}}.</li>
```

```html "example": "Scope an IDL block to resolve external types"
<pre class="idl" data-cite="fileapi">
typedef (DOMString or Blob) DataSource;
</pre>
```

This is far cleaner than manually writing `<a data-cite="fileapi#dom-blob">Blob</a>` for every reference. The scoped spec is also added to the document's bibliography automatically.

## Usage

```html "example": "Link to an external term (not in xref database)"
<a data-cite="FETCH#concept-request">request</a>
```

```html "example": "Normative citation"
<a data-cite="!FETCH#concept-request">request</a>
```

```html "example": "Re-export a term from another spec"
<p>The <dfn data-export data-cite="DOM#concept-event">event</dfn> is...</p>
```

```html "example": "Link to a section, not a term"
<a data-cite="HTML#event-loop">event loop section of HTML</a>
```

```html "example": "Cite a spec with no specific anchor (adds to bibliography)"
<p>This is defined in [[FETCH]] — see <a data-cite="FETCH">the Fetch Standard</a>.</p>
```

```html "example": "Multi-page spec with explicit path"
<a data-cite="HTML/webappapis.html#event-loop">event loop</a>
```

## `<dfn data-cite>` — re-exporting terms

When your spec needs to use and expose a term defined elsewhere, mark a local `<dfn>` with `data-cite` pointing to the canonical definition. This tells ReSpec where the term lives without defining it locally, and makes it linkable within your spec:

```html "example": "Making an external term locally linkable"
<!-- This lets other parts of your spec use [=request=] to link here -->
<p>A <dfn data-cite="FETCH#concept-request" data-export>request</dfn> is...</p>
```

## Notes

- Browse spec shortnames and anchor IDs at [respec.org/xref](https://respec.org/xref/)
- Always prefer `[=term=]` when the term is in the xref database — `data-cite` is for exceptions
- When using `data-cite="SPEC"` without a fragment, the spec is added to the bibliography automatically
- Add `data-noindex` to an `<a data-cite>` element to leave it out of the external terms index
- For names ending in a hyphen and digits, like `service-workers-1`, ReSpec also adds `service-workers` at a lower priority to the xref request
