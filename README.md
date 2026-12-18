# Pricing Cards

A row of three pricing cards built with only HTML and CSS to practice combining the box model, Flexbox, typography hierarchy, and interaction states into a reusable UI component.

## Project URL

This project is a solution to the [Pricing Cards](https://roadmap.sh/projects/pricing-cards) challenge on roadmap.sh.

- Project Page: https://roadmap.sh/projects/pricing-cards

## Features

- **Three-Card Layout:** Displays three subscription tiers side by side using a shared base style, with the middle card highlighted as the recommended plan (slightly larger and visually emphasized).
- **Card Structure:** Each card includes a plan name, price, short tagline, list of included features, and a call-to-action button.
- **Equal Heights:** Uses Flexbox so all three cards stay the same height even with different feature list lengths, keeping the buttons aligned at the bottom.
- **Hover & Focus States:** Provides clear button hover and focus feedback using background changes or subtle shadows rather than relying on color alone.
- **Clean Box Model Spacing:** Applies `padding` for inner spacing and `gap` on the row container to space sibling cards consistently.
- **Typography Hierarchy:** Makes the price the most prominent element, with the plan name and feature list clearly positioned below it.

## Project Structure

```text
pricing-cards/
├── index.html
├── style.css
└── README.md
