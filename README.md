# Contact Form

A single-page, HTML-only contact form built with real labels, grouped controls, and native browser validation — without CSS styling or JavaScript.

## Project URL

This project is a solution to the [Contact Form](https://roadmap.sh/projects/contact-form) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/contact-form

## Features

- **Form Structure:** Uses a `<form>` element configured with a placeholder `action` URL and `method="post"`.
- **Accessible Labels:** Every form control is paired with a real `<label>` using matching `for` and `id` attributes.
- **Complete Form Fields:**
  - Full name (`type="text"`, `required`)
  - Email (`type="email"`, `required`)
  - Subject dropdown with at least three options
  - Message textarea (`required`, with `minlength`)
  - "How did you hear about us?" radio button group inside a `<fieldset>` with a `<legend>`
  - Optional newsletter checkbox
- **Native Validation:** Uses HTML validation attributes (`required`, `minlength`, `type="email"`) as a client-side UX layer.
- **Clear Submission Control:** Includes a submit `<button type="submit">` with descriptive text.
- **Head Metadata:** Properly configured `<title>`, `<meta charset="UTF-8">`, and `<meta name="viewport">`.

## Project Structure

```text
contact-form/
├── index.html
└── README.md
