# `data-lt-no-plural`

**Applies to:** `<dfn>`

Disables automatic pluralization for a specific definition when [`pluralize`](pluralize) is enabled globally.

## Usage

```html "example": "Prevent 'CSSs' from being a valid link"
<dfn data-lt-no-plural>CSS</dfn>
```

```html "example": "Prevent wrong plural for an acronym"
<dfn data-lt-no-plural>API</dfn>
<!-- Without this, 'APIs' would auto-link even if that seems wrong -->
```

## Notes

- Use for acronyms, brand names, and terms where auto-pluralization would produce incorrect or awkward forms
- Has no effect if [`pluralize`](pluralize) is disabled
- Can be combined with [`data-lt`](data-lt) to define explicit alternative forms while still preventing auto-pluralization of the base term
