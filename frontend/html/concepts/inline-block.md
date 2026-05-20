# HTML Layout Model — Inline vs Block

HTML elements follow a layout system controlled by display behavior.

---

## Block Elements

Block elements:

- take full width of parent
- start on new line
- stack vertically

Examples:
- div
- p
- h1-h6
- section

---

## Inline Elements

Inline elements:

- take only content width
- stay in same line
- ignore width/height in many cases

Examples:
- span
- a
- strong

---

## Inline-Block Behavior

Inline-block combines both:

- stays inline
- supports width/height
- respects margins/padding

Used when layout flexibility is needed.

---

## IMG Special Behavior

`<img>` is a replaced element:

- behaves like inline element
- but accepts width/height
- has intrinsic dimensions

This is why image layout behaves differently from normal inline elements.

---

## Layout Rule Summary

- block → layout structure
- inline → text flow
- inline-block → hybrid control