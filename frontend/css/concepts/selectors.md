# CSS Selectors System — Core Concept

Selectors define how CSS targets HTML elements.

---

## Basic Selectors

- Element selector → targets tag name
- Class selector → targets `.class`
- ID selector → targets `#id`

---

## Selector Priority

- ID > Class > Element
- More specific selector wins

---

## Grouping Selectors

Multiple elements can share same styles:

```css
h1, h2, p {
  color: black;
}
```

---

## Descendant Selector

Targets elements inside other elements:

```css
div p {
  color: blue;
}
```

---

## Child Selector

Targets direct children only:

```css
div > p {
  color: green;
}
```