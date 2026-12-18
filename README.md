# Blog Post Page

A single-page, HTML-only blog post built to practice semantic HTML structure, accessible long-form text elements, descriptive links, and proper figure markup without CSS styling.

## Project URL

This project is a solution to the [Blog Post Page](https://roadmap.sh/projects/blog-post-page) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/blog-post-page

## Features

- **Semantic Page Regions:** Uses `<header>` for the site name and navigation, `<main>` containing a single `<article>` for the post, and `<footer>` for closing content such as copyright.
- **Proper Heading Hierarchy:** One `<h1>` for the post title, with `<h2>` and `<h3>` used sequentially for subsections without skipping levels.
- **Semantic Text Content:** Properly structures lists, quotes, code elements, and meaningful emphasis (`<em>` for stress and `<strong>` for importance).
- **Accessible Links:** Descriptive link text on every link (avoiding generic phrases like "click here" or "read more").
- **Figure & Image Accessibility:** Includes an article image wrapped in `<figure>` with a `<figcaption>` and descriptive `alt` text.
- **Head Metadata:** Properly configured `<title>`, `<meta charset="UTF-8">`, `<meta name="viewport">`, and a `<meta name="description">` summarizing the post.

## Project Structure

```text
blog-post-page/
├── index.html
└── README.md
