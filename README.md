# Price Calculator

A small JavaScript utility that calculates discount, tax, and final price for a product using reusable helper functions. The discount is applied first, and tax is calculated on the discounted price.

## Project URL

This project is a solution to the [Price Calculator](https://roadmap.sh/projects/js-price-calculator) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-price-calculator

## Features

- **`calculateDiscount(price, discountPercent)`:** Returns the discount amount based on the original price and discount percentage.
- **`calculateTax(priceAfterDiscount, taxPercent)`:** Returns the tax amount calculated on the discounted price.
- **`calculateFinalPrice(price, discountPercent, taxPercent)`:** Subtracts the discount, adds the tax, and returns the final price.
- **`createPriceSummary(price, discountPercent, taxPercent)`:** Returns an object containing `price`, `discount`, `tax`, and `finalPrice`.
- **Dynamic Calculations:** Works for any valid prices and percentages without hardcoded example values.

## Sample Checks

```js
console.log(createPriceSummary(100, 20, 10));
console.log(createPriceSummary(200, 25, 5));
console.log(createPriceSummary(50, 0, 10));
