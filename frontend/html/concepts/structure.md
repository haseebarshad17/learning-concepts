# HTML Structure — Core Concept

HTML follows a strict document structure that the browser parses into a DOM tree.

---

## Document Skeleton

Every HTML page follows this structure:

- `<!DOCTYPE html>` → tells browser to use HTML5 standard mode
- `<html>` → root of the document
- `<head>` → metadata and configurations
- `<body>` → visible UI content

---

## Head Section (Non-UI Layer)

The `<head>` contains data that is NOT rendered visually:

- page title
- meta information (charset, viewport)
- CSS links
- scripts (sometimes)

This layer controls how the browser behaves, not what user sees.

---

## Body Section (UI Layer)

The `<body>` contains all visible content:

- text
- images
- buttons
- layouts
- components

Everything user interacts with lives here.

---

## HTML Parsing Flow

Browser processes HTML in this order:

1. Reads document top to bottom
2. Builds DOM tree
3. Applies CSS rules
4. Executes scripts

Structure directly affects rendering behavior.

---

## Nesting Rules

HTML elements must follow proper nesting rules:

- Elements must be properly closed
- Child elements must stay inside valid parents
- Invalid nesting is auto-corrected by browser (not recommended)