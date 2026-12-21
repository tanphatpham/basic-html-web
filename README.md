# Product Search and Filter

A small JavaScript utility module providing search and filter helper functions for a product list, practicing array methods (`filter`, `find`) and case-insensitive string matching without mutating the original array.

## Project URL

This project is a solution to the [Product Search and Filter](https://roadmap.sh/projects/js-product-search-and-filter) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-product-search-and-filter

## Features

- **`filterByCategory(products, category)`:** Returns products in the matching category.
- **`filterByMaxPrice(products, maxPrice)`:** Returns products priced at or below `maxPrice`.
- **`getInStockProducts(products)`:** Returns products where `inStock` is `true`.
- **`findProductById(products, productId)`:** Returns the single matching product object, or `undefined` if not found.
- **`searchProducts(products, searchText)`:** Returns products whose `name` includes `searchText` (case-insensitive).
- **Immutability:** Leaves the original `products` array unchanged.

## Sample Checks

```js
const products = [
  { id: 1, name: 'Notebook', category: 'stationery', price: 10, inStock: true },
  { id: 2, name: 'Desk Lamp', category: 'home', price: 35, inStock: false },
  { id: 3, name: 'Pen Set', category: 'stationery', price: 6, inStock: true },
  { id: 4, name: 'Water Bottle', category: 'fitness', price: 18, inStock: true },
];

console.log(filterByCategory(products, 'stationery').map((product) => product.name));
console.log(filterByMaxPrice(products, 20).map((product) => product.name));
console.log(findProductById(products, 3));
console.log(searchProducts(products, 'pen').map((product) => product.name));
console.log(getInStockProducts(products).map((product) => product.name));
console.log(findProductById(products, 99));
