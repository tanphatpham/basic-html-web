# Order Status Helper

A small JavaScript utility that summarizes nested order data for a support dashboard, exposing payment status, shipping status, total item count, delivery message, and whether the order needs attention.

## Project URL

This project is a solution to the [Order Status Helper](https://roadmap.sh/projects/js-order-status-helper) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-order-status-helper

## Features

- **`isPaid(order)`:** Returns `true` when `payment.status` is `"paid"`.
- **`hasShipped(order)`:** Returns `true` when `shipping.status` is `"shipped"`.
- **`getDeliveryMessage(order)`:** Returns a shipping status message including `estimatedDelivery` when the order has shipped (or `"Order has not shipped yet."` otherwise).
- **`needsAttention(order)`:** Returns `true` when the order is unpaid or has not shipped.
- **`createOrderSummary(order)`:** Reuses the helper functions and sums item quantities (rather than counting item rows) to return an object with `id`, `customerName`, `paid`, `shipped`, `itemCount`, `deliveryMessage`, and `needsAttention`.

## Sample Checks

```js
const order = {
  id: 'ORD-1001',
  customer: {
    name: 'Ava Stone',
    email: 'ava@example.com',
  },
  payment: {
    status: 'paid',
  },
  shipping: {
    status: 'shipped',
    estimatedDelivery: '2026-06-18',
  },
  items: [
    { name: 'Notebook', quantity: 2 },
    { name: 'Pen Set', quantity: 1 },
  ],
};

console.log(createOrderSummary(order));
console.log(isPaid(order));
console.log(hasShipped(order));

const pendingOrder = {
  ...order,
  payment: { status: 'unpaid' },
  shipping: { status: 'processing', estimatedDelivery: '2026-06-18' },
};

console.log(needsAttention(pendingOrder));
console.log(getDeliveryMessage(pendingOrder));
