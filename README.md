# Pricing Comparison Table

A single-page, HTML-only pricing comparison built using a real, accessible HTML table without CSS styling. This project focuses on semantic page structure, proper table markup, and screen-reader accessibility.

## Project URL

This project is a solution to the [Pricing Comparison Table](https://roadmap.sh/projects/pricing-comparison-table) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/pricing-comparison-table

## Features

- **Semantic Page Structure:** Uses `<header>`, `<main>`, and `<footer>` to organize the page.
- **Accessible HTML Table:** Implements `<table>`, `<caption>`, `<thead>`, and `<tbody>` to properly separate headers from data rows.
- **Header Scopes:** Uses `scope="col"` on column headers and `scope="row"` on plan-name row headers for screen-reader context.
- **Merged Cells:** Includes meaningful `colspan` / `rowspan` usage for section headings or highlight rows.
- **Head Metadata:** Properly configured `<title>`, `<meta charset="UTF-8">`, and `<meta name="viewport">`.

## Project Structure

```text
pricing-comparison-table/
├── index.html
└── README.md
