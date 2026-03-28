# Quick Start

Copy this template, open it over HTTP, and you have a working ReSpec spec in under a minute.

```html "example": "Minimal working spec"
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <title>My Spec</title>
  <script src="https://www.w3.org/Tools/respec/respec-w3c"
          class="remove" async></script>
  <script class="remove">
    var respecConfig = {
      specStatus: "ED",
      editors: [{ name: "Your Name", url: "https://your-site.example/" }],
      github: "your-org/your-repo",
      shortName: "my-spec",
    };
  </script>
</head>
<body>
  <section id="abstract">
    <p>One paragraph describing what this spec does.</p>
  </section>
  <section id="sotd"></section>
  <section id="conformance"></section>
</body>
</html>
```

**Open it over HTTP** — not `file://` (CORS restrictions). Run a local server:

```bash
npx serve .        # Node.js
python3 -m http.server  # Python
```

## Next steps

Read the **[ReSpec Editor's Guide](ReSpec-Editor's-Guide)** — it covers sections, definitions, linking, WebIDL, references, and W3C-specific options.

For specific tasks: **[How Do I…](How-Do-I)**

For all configuration options: browse the sidebar or use browser Find.
