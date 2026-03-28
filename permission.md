# `.permission` / `data-dfn-type="permission"`

Marks a `<dfn>` as defining a browser permission string, as used in the [Permissions API](https://www.w3.org/TR/permissions/). The permission name should be a quoted string.

## Usage

```html "example": "Define a browser permission"
<p>
  The Geolocation API is identified by the powerful feature name
  <dfn class="permission">"geolocation"</dfn>.
</p>
```

Or equivalently:

```html "example": "Define a permission using data-dfn-type"
<dfn data-dfn-type="permission">"geolocation"</dfn>
```

## Notes

- Permission names are quoted strings per the Permissions API spec (e.g., `"geolocation"`, `"camera"`)
- Using `class="permission"` is equivalent to `data-dfn-type="permission"`
- Permission definitions are exported and linkable via xref
