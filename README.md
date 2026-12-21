# Greeting Builder

A small JavaScript greeting helper built from reusable string functions to practice functions, conditionals, and string formatting.

## Project URL

This project is a solution to the [Greeting Builder](https://roadmap.sh/projects/js-greeting-builder) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-greeting-builder

## Features

- **`formatName(firstName, lastName)`:** Returns the first and last name combined as a single string.
- **`getGreeting(timeOfDay)`:** Returns `"Good morning"`, `"Good afternoon"`, or `"Good evening"` based on the time of day.
- **`createGreeting(firstName, lastName, timeOfDay)`:** Composes the other two helper functions to return the final formatted greeting string.
- **Pure Return Values:** All functions return strings directly, with `console.log` used only for testing.

## Sample Checks

```js
console.log(createGreeting('Ava', 'Stone', 'morning'));
console.log(createGreeting('Noah', 'Kim', 'evening'));
console.log(createGreeting('Mina', 'Patel', 'afternoon'));
