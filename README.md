# Personal Profile Page

A single-file, dependency-free personal portfolio page — my first hand-written HTML/CSS/JS project,
cleaned up and made responsive.

## What's inside

- Semantic layout: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`
- Sticky-free anchor navigation (`#about`, `#skills`, `#portfolio`, `#contact`)
- Responsive layout that works from 320px up, including a mobile-friendly header and form
- Accessible contact form: labels on every field, `autocomplete`, `aria-live` status message,
  and a `mailto:` hand-off so the form does something without a backend
- Optimised portrait with explicit `width`/`height` to avoid layout shift

## Run it

No build step. Either:

```bash
# 1. open the file directly
start index.html          # Windows
open index.html           # macOS
xdg-open index.html       # Linux
```

or serve it locally:

```bash
python -m http.server 8000   # then visit http://localhost:8000
```

## Publish with GitHub Pages

The page is `index.html` at the repository root, so it can be served directly:
**Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.

## Stack

HTML5 · CSS3 (custom properties, flexbox, media queries) · vanilla JavaScript

## Notes

- The contact form has no backend; it opens the visitor's mail client. Swap `fazi@example.com`
  for the address you actually want to receive messages at.
