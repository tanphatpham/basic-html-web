# String Formatter

A small JavaScript string cleanup and formatting utility that normalizes names with inconsistent spacing and casing by composing reusable helper functions.

## Project URL

This project is a solution to the [String Formatter](https://roadmap.sh/projects/js-string-formatter) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-string-formatter

## Features

- **`cleanText(text)`:** Removes leading and trailing spaces from a string.
- **`capitalize(text)`:** Uppercases the first character and lowercases the rest of the string.
- **`formatDisplayName(firstName, lastName)`:** Reuses the smaller helper functions to clean and capitalize both names and return the full display name.
- **Reusable Helpers:** Keeps string cleanup and formatting modular instead of repeating logic.

## Sample Checks

```js
console.log(formatDisplayName(' ava', 'STONE '));
console.log(formatDisplayName('nOAh', ' kim'));
console.log(formatDisplayName(' mINA ', 'pATEL'));
