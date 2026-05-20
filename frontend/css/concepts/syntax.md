# CSS Syntax System — Core Concept

CSS is a rule-based styling language used to style HTML elements.

---

## CSS Rule Structure

A CSS rule has 3 parts:

- Selector → targets HTML element
- Property → what to change
- Value → new style

Example:
```css
p {
  color: red;
}
```

---

## How CSS Works

Browser applies CSS in this order:

1. Reads HTML structure
2. Matches selectors
3. Applies styles
4. Resolves conflicts using cascade rules

---

## Invalid CSS Behavior

If a rule is invalid:
- browser ignores that rule
- rest of CSS continues working normally

CSS is tolerant to errors