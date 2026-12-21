# Number Checker

A small JavaScript utility that uses reusable boolean helper functions to inspect a number and return a structured summary object describing its properties.

## Project URL

This project is a solution to the [Number Checker](https://roadmap.sh/projects/js-number-checker) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-number-checker

## Features

- **`isPositive(number)`:** Returns `true` when the number is greater than `0`.
- **`isNegative(number)`:** Returns `true` when the number is less than `0`.
- **`isZero(number)`:** Returns `true` when the number is strictly equal to `0`.
- **`isEven(number)`:** Returns `true` when the number is even.
- **`describeNumber(number)`:** Combines the helper functions to return a new object with `positive`, `negative`, `zero`, `even`, and `odd` boolean properties.

## Sample Checks

```js
console.log(describeNumber(8));
console.log(describeNumber(-3));
console.log(describeNumber(0));
console.log(describeNumber(7));
