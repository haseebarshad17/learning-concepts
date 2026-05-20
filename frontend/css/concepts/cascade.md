# CSS Cascade System — Core Concept

CSS cascade determines which styles are applied when conflicts occur.

---

## Priority Rules

Order of priority:

1. Inline styles
2. IDs
3. Classes
4. Elements

---

## Specificity

More specific selectors override less specific ones.

---

## Order Rule

If specificity is equal:
- last written rule wins

---

## Important Flag

- !important overrides all rules
- should be avoided in large systems

---

## Cascade Purpose

Cascade allows multiple stylesheets to work together
without breaking each other