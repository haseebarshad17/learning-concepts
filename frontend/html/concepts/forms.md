# HTML Forms — Core Concept

HTML forms are used to collect user input and send data to a server.

---

## Form System

A form works as a data container:

- user inputs data
- data is packaged by browser
- data is sent via HTTP request

---

## Input System

Input elements define what type of data is collected:

- text → general input
- email → validated email format
- password → hidden text
- number → numeric input

Input type changes browser behavior automatically.

---

## Label System

Labels connect text description with input fields.

- improves accessibility
- improves usability
- enables click-to-focus behavior

Connection is done using `for` and `id`.

---

## Form Submission

On submit:

1. browser collects input values
2. creates request payload
3. sends to server (action URL)

Without JavaScript, forms still work natively.

---

## Validation System

HTML provides built-in validation:

- required fields
- input type validation
- pattern matching

This reduces need for manual validation in simple cases