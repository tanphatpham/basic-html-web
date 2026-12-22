# Password Rule Checker

A small JavaScript password validator where each validation rule lives in its own helper function and the final validator reports whether the password is valid along with which rules failed.

## Project URL

This project is a solution to the [Password Rule Checker](https://roadmap.sh/projects/js-password-rule-checker) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-password-rule-checker

## Features

- **`hasMinimumLength(password)`:** Returns `true` when the password has at least 8 characters.
- **`hasNumber(password)`:** Returns `true` when the password contains at least one numeric character (`0`–`9`).
- **`hasUppercaseLetter(password)`:** Returns `true` when the password contains at least one uppercase letter (`A`–`Z`).
- **`getFailedRules(password)`:** Returns an array of missing rule names using `"minimum length"`, `"number"`, and `"uppercase letter"`.
- **`validatePassword(password)`:** Returns an object containing `valid` (`true` when no rules fail) and `failedRules`.

## Sample Checks

```js
console.log(validatePassword('hello'));
console.log(validatePassword('Hello123'));
console.log(validatePassword('hello123'));
console.log(validatePassword('HELLOABC'));
