# Grade Report Generator

A small JavaScript utility that turns numeric scores into structured grade report objects using reusable helper functions for grading, pass/fail evaluation, and feedback messages.

## Project URL

This project is a solution to the [Grade Report Generator](https://roadmap.sh/projects/js-grade-report-generator) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-grade-report-generator

## Features

- **`getLetterGrade(score)`:** Returns `"A"`, `"B"`, `"C"`, `"D"`, or `"F"` based on the numeric score.
- **`hasPassed(score)`:** Returns `true` when the score is `60` or higher.
- **`getFeedback(grade)`:** Returns a short feedback message corresponding to the letter grade.
- **`createGradeReport(name, score)`:** Combines the helper functions to return a single object containing `name`, `score`, `grade`, `passed`, and `feedback`.

## Sample Checks

```js
console.log(createGradeReport('Ava', 92));
console.log(createGradeReport('Noah', 48));
console.log(createGradeReport('Mina', 75));
console.log(createGradeReport('Sam', 60));
