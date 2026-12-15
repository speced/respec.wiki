# `<section id="sotd" class="updateable-rec">`

Marks a Proposed Recommendation as intending to [allow new features](https://www.w3.org/2020/Process-20200915/#allow-new-features) once it becomes a W3C Recommendation. ReSpec adds the required boilerplate text automatically.

## Usage

```html "example": "Mark spec as allowing future additions"
<section id="sotd" class="updateable-rec">
  <p>This specification may be amended by adding new features
  in future levels.</p>
</section>
```

## Notes

- ReSpec reads this class only on `#sotd`. ReSpec adds the new features text on `"CR"`, `"PR"`, and `"REC"` documents. ReSpec skips this text on `"DISC"` or `"NOTE"`, and on `"CRD"` or `"CRYD"` when `pubMode` is `"LS"`.
- Enables the W3C Process 2020 mechanism for publishing updated Recommendations
- ReSpec validates consistency between `specStatus` and this class
- ReSpec shows an error when a `"REC"` document has additions or corrections without this class. This includes proposed changes.
- ReSpec finds proposed additions with `.addition.proposed`. It finds proposed corrections with `.correction.proposed`.
