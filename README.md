# Quiz Score Calculator

A small JavaScript utility that scores quiz answers by matching each question with the user's answer and returning a summary object containing the correct count, total questions, percentage score, and a result message.

## Project URL

This project is a solution to the [Quiz Score Calculator](https://roadmap.sh/projects/js-quiz-score-calculator) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-quiz-score-calculator

## Features

- **`isAnswerCorrect(question, userAnswer)`:** Returns `true` when the user's answer matches the question's `correctAnswer`, and `false` if the answer is missing or incorrect.
- **`countCorrectAnswers(questions, userAnswers)`:** Matches each question with its corresponding user answer and returns the total number of correct answers.
- **`calculatePercentage(correctCount, totalQuestions)`:** Returns the percentage score (returning `0` when `totalQuestions` is `0`).
- **`getResultMessage(percentage)`:** Returns a short result message based on the percentage score.
- **`createQuizResult(questions, userAnswers)`:** Reuses the helper functions to return an object with `correctCount`, `totalQuestions`, `percentage`, and `message`.

## Sample Checks

```js
const questions = [
  { id: 1, correctAnswer: 'B' },
  { id: 2, correctAnswer: 'A' },
  { id: 3, correctAnswer: 'D' },
  { id: 4, correctAnswer: 'C' },
];

const userAnswers = [
  { questionId: 1, answer: 'B' },
  { questionId: 2, answer: 'C' },
  { questionId: 3, answer: 'D' },
  { questionId: 4, answer: 'C' },
];

console.log(createQuizResult(questions, userAnswers));
console.log(countCorrectAnswers(questions, userAnswers));
console.log(calculatePercentage(3, questions.length));

const partialAnswers = [{ questionId: 1, answer: 'B' }];
console.log(createQuizResult(questions, partialAnswers));
