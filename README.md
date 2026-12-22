# JSON Response Normalizer

A small JavaScript utility that normalizes API-shaped JSON data into a concise list of published article summaries without mutating the original response object.

## Project URL

This project is a solution to the [JSON Response Normalizer](https://roadmap.sh/projects/js-json-response-normalizer) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/js-json-response-normalizer

## Features

- **`getPublishedArticles(response)`:** Returns only articles where `status` is `"published"`.
- **`toArticleSummary(article)`:** Returns a simplified object containing `id`, `title`, `authorName`, and `views`.
- **`normalizeArticles(response)`:** Reuses the helper functions to return summaries for published articles only.
- **Immutability:** Leaves the original `apiResponse` object unchanged.

## Sample Checks

```js
const apiResponse = {
  data: [
    {
      id: 'a1',
      title: 'Learning JavaScript',
      status: 'published',
      author: { name: 'Ava Stone' },
      stats: { views: 1200 },
    },
    {
      id: 'a2',
      title: 'Draft Notes',
      status: 'draft',
      author: { name: 'Noah Kim' },
      stats: { views: 50 },
    },
    {
      id: 'a3',
      title: 'Async Basics',
      status: 'published',
      author: { name: 'Mina Patel' },
      stats: { views: 900 },
    },
  ],
  meta: {
    total: 3,
  },
};

console.log(normalizeArticles(apiResponse));
console.log(getPublishedArticles(apiResponse).length);
console.log(toArticleSummary(apiResponse.data[0]));
