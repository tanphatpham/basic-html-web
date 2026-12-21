# Expense Summary

A small JavaScript utility that calculates spending totals and finds the largest expense from arrays of expense objects by composing reusable helper functions.

## Project URL

This project is a solution to the [Expense Summary](https://roadmap.sh/projects/js-expense-summary) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-expense-summary

## Features

- **`calculateTotal(expenses)`:** Returns the total amount spent across all expenses.
- **`calculateCategoryTotal(expenses, category)`:** Returns the total amount spent for a specific category.
- **`findLargestExpense(expenses)`:** Returns the full expense object with the largest `amount`.
- **`createExpenseSummary(expenses)`:** Reuses the smaller helper functions to return an object containing `total`, `foodTotal`, `transportTotal`, and `largestExpense`.

## Sample Checks

```js
const expenses = [
  { id: 1, category: 'food', amount: 24 },
  { id: 2, category: 'transport', amount: 15 },
  { id: 3, category: 'food', amount: 18 },
  { id: 4, category: 'books', amount: 40 },
];

console.log(createExpenseSummary(expenses));
console.log(calculateCategoryTotal(expenses, 'food'));
console.log(calculateCategoryTotal(expenses, 'health'));
console.log(findLargestExpense(expenses));
