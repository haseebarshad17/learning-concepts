# HTML Rendering System

Browser converts HTML into a visual interface using rendering engine.

---

## DOM Creation

HTML is parsed into DOM (Document Object Model):

- every tag becomes a node
- hierarchy is preserved
- DOM represents structure, not UI

---

## Parsing Process

Browser:

1. reads HTML line by line
2. builds DOM tree
3. applies CSS styles
4. renders pixels on screen

---

## Error Handling

HTML is forgiving:

- missing tags are auto-corrected
- broken structure still renders
- browser tries best-effort interpretation

---

## Structure vs UI

- HTML = structure model
- DOM = internal representation
- UI = rendered output