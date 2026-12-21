# Task List Utilities

A small JavaScript utility module providing immutable helper functions to manage a task list—adding, completing, removing, and counting tasks without mutating the original array.

## Project URL

This project is a solution to the [Task List Utilities](https://roadmap.sh/projects/js-task-list-utilities) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-task-list-utilities

## Features

- **`addTask(tasks, title)`:** Returns a new array with a new incomplete task added (assigned the next incremental `id`).
- **`completeTask(tasks, taskId)`:** Returns a new array where only the matching task has `completed: true`.
- **`removeTask(tasks, taskId)`:** Returns a new array without the task matching `taskId`.
- **`countIncompleteTasks(tasks)`:** Returns the number of incomplete tasks in the array.
- **Immutability:** Leaves the original `tasks` array unchanged after running any helper function.

## Sample Checks

```js
const tasks = [
  { id: 1, title: 'Review variables', completed: true },
  { id: 2, title: 'Practice functions', completed: false },
];

const withNewTask = addTask(tasks, 'Build task utilities');
console.log(withNewTask.map((task) => task.title));

const completed = completeTask(withNewTask, 2);
console.log(countIncompleteTasks(completed));

console.log(removeTask(completed, 1).map((task) => task.id));
console.log(tasks.length);
console.log(countIncompleteTasks(tasks));
