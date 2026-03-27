# Getting Started with ReSpec

ReSpec turns plain HTML into beautiful, correctly-formatted W3C specifications. You write the content; ReSpec adds the boilerplate, ToC, cross-references, and styling automatically.

## Minimal working spec

Create an HTML file with this template:

```html "example": "Minimal ReSpec specification"
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>My Awesome API</title>
  <script src="https://www.w3.org/Tools/respec/respec-w3c"
          class="remove" defer></script>
  <script class="remove">
    var respecConfig = {
      specStatus: "ED",
      editors: [{
        name: "Your Name",
        company: "Your Company",
        companyURL: "https://example.org/",
      }],
      github: "your-org/your-repo",
      shortName: "my-awesome-api",
    };
  </script>
</head>
<body>
  <section id="abstract">
    <p>This spec defines the Awesome API.</p>
  </section>

  <section id="sotd">
    <!-- ReSpec fills this in automatically — leave empty or add custom text -->
  </section>

  <section>
    <h2>Introduction</h2>
    <p>This is an <em class="rfc2119">informative</em> introduction.</p>
  </section>

  <section id="conformance">
    <!-- RFC 2119 boilerplate is added automatically -->
  </section>
</body>
</html>
```

## Preview locally

**Important:** `data-include` and some features require HTTP, not `file://`. Use a local server:

```bash
# Node.js
npx serve .

# Python
python3 -m http.server

# Then open http://localhost:3000/your-spec.html
```

Opening the file directly via `file:///` will work for basic specs but will break `data-include` and other network-dependent features.

## Required configuration

Every ReSpec spec needs at minimum:

| Config | Why |
|--------|-----|
| [`specStatus`](specStatus) | What kind of document this is (`"ED"`, `"WD"`, `"REC"`, etc.) |
| [`editors`](editors) | Who is responsible for the document |

Everything else is optional for `"ED"` (Editor's Draft) status.

## Required sections

| Section | Why |
|---------|-----|
| `<section id="abstract">` | The one-paragraph document summary |
| `<section id="sotd">` | Status of This Document — ReSpec generates boilerplate, you add custom text |
| `<section id="conformance">` | Required if the spec has normative requirements (MUST, SHALL, etc.) |

## Next steps

Once you have a working spec:

1. **Add cross-references** using [shorthands](Shorthands-Guide): `[=fetch=]`, `{{Request}}`, `[[FETCH]]`
2. **Link to external terms** with [`xref`](xref): `respecConfig.xref = "web-platform"`
3. **Add browser compat data** with [`caniuse`](caniuse) or [`mdn`](mdn)
4. **Break into sections** with [`data-include`](data-include) for large specs

## Before publishing to W3C TR/

1. Set [`specStatus`](specStatus) to the appropriate TR status (e.g. `"WD"`, `"CR"`)
2. Set [`publishDate`](publishDate) to today's date
3. Set [`previousPublishDate`](previousPublishDate) and [`previousMaturity`](previousMaturity) if republishing
4. Associate with your Working Group using [`group`](group)
5. Export to static HTML: click the ReSpec pill → "Save as HTML"
