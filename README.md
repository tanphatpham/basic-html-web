# Cart Total Calculator

A small JavaScript utility that summarizes shopping cart totals from arrays of item objects, calculating subtotal, discount, tax, and final total using reusable helper functions.

## Project URL

This project is a solution to the [Cart Total Calculator](https://roadmap.sh/projects/js-cart-total-calculator) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-cart-total-calculator

## Features

- **`calculateSubtotal(items)`:** Sums `price * quantity` for every item in the cart array.
- **`calculateDiscount(subtotal, discountPercent)`:** Returns the discount amount based on the subtotal and discount percentage.
- **`calculateTax(amountAfterDiscount, taxPercent)`:** Returns the tax amount calculated after the discount is applied.
- **`createCartSummary(items, discountPercent, taxPercent)`:** Returns an object containing `subtotal`, `discount`, `tax`, and `total`.
- **Dynamic Summary:** Works with any array of cart item objects containing `price` and `quantity`.

## Sample Checks

```js
const cartItems = [
  { name: 'Notebook', price: 10, quantity: 2 },
  { name: 'Pen', price: 2, quantity: 5 },
  { name: 'Bag', price: 30, quantity: 1 },
];

console.log(createCartSummary(cartItems, 10, 5));
console.log(calculateSubtotal(cartItems));

const singleItemCart = [{ name: 'Mouse', price: 25, quantity: 2 }];
console.log(createCartSummary(singleItemCart, 0, 10));
