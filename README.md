# Temperature Converter

A small JavaScript temperature conversion and formatting utility that keeps math logic separate from display text, giving each helper function one clear responsibility.

## Project URL

This project is a solution to the [Temperature Converter](https://roadmap.sh/projects/js-temperature-converter) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-temperature-converter

## Features

- **`celsiusToFahrenheit(celsius)`:** Converts a Celsius temperature to Fahrenheit and returns the result as a number.
- **`fahrenheitToCelsius(fahrenheit)`:** Converts a Fahrenheit temperature to Celsius and returns the result as a number.
- **`formatTemperature(value, unit)`:** Formats a numeric value and unit into display text (for example, `"77 F"` or `"20 C"`).
- **Separation of Concerns:** Keeps conversion calculations purely numeric and delegates string formatting to its own helper function.

## Sample Checks

```js
const fahrenheit = celsiusToFahrenheit(25);
console.log(formatTemperature(fahrenheit, 'F'));

const celsius = fahrenheitToCelsius(68);
console.log(formatTemperature(celsius, 'C'));

const freezingFahrenheit = celsiusToFahrenheit(0);
console.log(formatTemperature(freezingFahrenheit, 'F'));

const freezingCelsius = fahrenheitToCelsius(32);
console.log(formatTemperature(freezingCelsius, 'C'));
