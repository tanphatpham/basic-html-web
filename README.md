# Photo Showcase

A single-page, HTML-only photo showcase built to practice handling images, captions, decorative image accessibility, and embedded video in HTML without CSS styling.

## Project URL

This project is a solution to the [Photo Showcase](https://roadmap.sh/projects/photo-showcase) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/photo-showcase

## Features

- **Semantic Page Structure:** Uses `<header>`, `<main>`, and `<footer>` to organize page regions.
- **Accessible Image Gallery:** Displays at least six `<img>` elements inside `<main>`, each with `src`, descriptive `alt` text, and explicit `width` and `height` attributes to reserve layout space and prevent layout shifts.
- **Figures & Captions:** Wraps three or more images in `<figure>` with `<figcaption>` to provide visible context alongside screen-reader `alt` text.
- **Decorative Image Handling:** Includes one decorative image with `alt=""` so screen readers skip it.
- **Embedded Video:** Features an embedded `<video>` element with `controls`, a `poster` image, and fallback text between the opening and closing tags.
- **Head Metadata:** Properly configured `<title>`, `<meta charset="UTF-8">`, and `<meta name="viewport">`.

## Project Structure

```text
photo-showcase/
├── index.html
└── README.md
