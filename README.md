# Waypoint — Responsive Landing Page (Task 2)

A single-page, fully responsive marketing homepage for **Waypoint**, a
fictional async project-management tool for remote teams. Built with
plain HTML5 and CSS3 — no frameworks, no build step.

## File structure

```
waypoint-landing/
├── index.html          # Full one-page landing site
├── styles/
│   └── main.css         # Design tokens, layout, responsive rules
├── scripts/
│   └── main.js           # Mobile nav toggle + newsletter form feedback
└── README.md
```

## Sections

- **Header** — sticky nav with logo, in-page links, and auth actions;
  collapses to a hamburger menu on mobile
- **Hero** — headline, CTA buttons, and a CSS-only mock UI illustration
  (no external images needed)
- **Logo strip** — "trusted by" social proof row
- **Feature highlights** — a 6-card grid (`display: grid`) covering the
  product's core value props
- **Testimonials** — 3 fictional customer quotes in a card grid
- **CTA banner** — full-width gradient callout before the footer
- **Footer** — brand blurb + newsletter signup, plus link columns for
  Product/Company/Legal and social links

## Layout techniques

- **CSS Grid** for the hero (`hero-grid`), feature grid, testimonial
  grid, and footer columns — each collapses from 3 → 2 → 1 columns via
  media queries at 900px and 768px.
- **Flexbox** for the nav bar, button groups, testimonial person rows,
  and the newsletter form's input+button pairing.
- A single **768px breakpoint** switches the nav to a hamburger menu
  (mirroring the pattern used across the other TaskFlow project pages);
  a secondary **900px breakpoint** softens the feature/testimonial
  grids from 3 to 2 columns before the full mobile collapse.

## Design choices

- **Palette** — deep aubergine ink (`#1f1b2e`) on pale lavender paper
  (`#f4f1fa`), with a vivid indigo (`#5b4fe8`) for primary actions and
  a coral (`#ff6b57`) used sparingly as a secondary highlight —
  intentionally distinct from the earlier TaskFlow projects' sage/pine
  palette, since this is a separate fictional product.
- **Type** — Space Grotesk for headings (a geometric, startup-y
  display face), Inter for body copy, IBM Plex Mono for small
  eyebrow/label text.
- **Hero visual** — built entirely in CSS (a fake task-list "mock UI"
  card) rather than a placeholder image, so the file has zero external
  image dependencies.

## Running locally

Open `index.html` directly in a browser, or use VS Code's Live Server
extension for auto-reload while editing (right-click `index.html` →
"Open with Live Server"). No build step or dependencies required.

## Possible next steps

- Swap the CSS mock UI for real product screenshots
- Add scroll-in animations (see the Task 8 animations pattern used on
  the portfolio site — the same `.reveal` + `IntersectionObserver`
  approach would drop in here unchanged)
- Wire the newsletter form to a real email provider (Mailchimp,
  ConvertKit, etc.) instead of the placeholder `alert()`
