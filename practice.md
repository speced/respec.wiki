# `.practice` / `.practicedesc` / `.practicelab`

A set of CSS classes for marking up best practices in a specification. Generates a numbered best practice box with a label and description.

## Usage

```html "example": "Best practice box"
<div class="practice">
  <p class="practicedesc">
    <span class="practicelab">Use semantic HTML</span>
    Use the most semantically appropriate HTML element for each piece of content.
    Do not use `<div>` where a `<section>`, `<article>`, or `<nav>` would be more appropriate.
  </p>
</div>
```

## Custom labels

Practices use the label `Best Practice` by default. Add `data-label` to `.practicelab` to set your own label. Each label counts on its own. Two `Principle` practices appear in the summary as `Principle 1: P1` and `Principle 2: P2`, and the self link in the document reads `Principle 2`. A blank `data-label` uses the default.

Add `<section id="bp-summary"></section>` to list all practices under `Best Practices Summary`. Add `data-label` to that section to change the heading. To list only one label, use `class="bp-summary"` and set `data-for` to that label. Use `data-for="Best Practice"` to list unlabeled practices. If no practice matches `data-for`, that summary does not appear.

```html
<div class="practice">
  <p class="practicelab" data-label="Principle">P1</p>
  <p class="practicedesc">Keep names short.</p>
</div>
<div class="practice">
  <p class="practicelab" data-label="Principle">P2</p>
  <p class="practicedesc">Keep rules clear.</p>
</div>

<section id="principles" class="bp-summary" data-for="Principle" data-label="Principles Summary"></section>
```

## Classes

| Class | Applied to | Purpose |
|-------|-----------|---------|
| `.practice` | `<div>` | Container for the best practice |
| `.practicedesc` | `<p>` | The description text |
| `.practicelab` | `<span>` inside `.practicedesc` | The label/name of the practice |

## Notes

- Best practices are automatically numbered
- Less commonly used than [`note`](note) or [`example`](example) — mainly used by older W3C specs that use this pattern
