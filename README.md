# Theme Switcher with CSS Variables

A pure HTML and CSS theme switcher that changes a preview card's appearance using CSS custom properties (design tokens) and state selectors — with no JavaScript.

## Project URL

This project is a solution to the [Theme Switcher with CSS Variables](https://roadmap.sh/projects/theme-switcher) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/theme-switcher

## Features

- **Design Token Layer:** Defines reusable CSS variables (such as `--color-bg`, `--color-surface`, `--color-text`, `--color-accent`, and `--radius-md`) at `:root`, avoiding hardcoded colors outside the token layer.
- **Multiple Theme Variants:** Overrides the exact same set of token names for at least three themes (light, dark, and one custom theme) so no token is left undefined when switching.
- **Pure CSS Switching (No JavaScript):** Uses three radio inputs paired with labels and CSS state selectors (`:has()` or the general sibling combinator) to switch themes dynamically.
- **Single Preview Card Markup:** Changes the look of one shared preview card (heading, short paragraph, and button) without duplicating the card HTML for each theme.
- **Accessible Controls:** Keeps the theme switcher controls visible and keyboard accessible.

## Project Structure

```text
theme-switcher/
├── index.html
├── style.css
└── README.md
