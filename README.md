# User Profile Formatter

A small JavaScript utility that transforms nested user data into a cleaner profile summary object using reusable helper functions for formatting display names, locations, contact details, and account status.

## Project URL

This project is a solution to the [User Profile Formatter](https://roadmap.sh/projects/js-user-profile-formatter) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-user-profile-formatter

## Features

- **`getDisplayName(user)`:** Returns the user's first and last name combined as one string.
- **`getLocation(user)`:** Returns the formatted location as `"City, Country"`.
- **`getContactSummary(user)`:** Returns an object containing `email` and `phone` (keeping `phone` as `null` when unavailable).
- **`isAccountActive(user)`:** Returns `true` when `account.status` is `"active"`.
- **`createProfileSummary(user)`:** Reuses the helper functions to return a summary object with `displayName`, `location`, `contact`, `active`, and `plan`.

## Sample Checks

```js
const user = {
  id: 42,
  firstName: 'Ava',
  lastName: 'Stone',
  email: 'ava@example.com',
  phone: null,
  address: {
    city: 'London',
    country: 'UK',
  },
  account: {
    status: 'active',
    plan: 'pro',
  },
};

console.log(createProfileSummary(user));
console.log(getDisplayName(user));
console.log(isAccountActive(user));
console.log(getContactSummary(user));
