# Discrete Pleasures

Intimate wellness, elevated — a single-page storefront experience.

A scroll-driven luxury storefront: a cinematic unboxing that scrubs as you
scroll, three switchable color themes (Onyx / Champagne / Terracotta), a
craftsmanship triptych, product detail pages, and a discreet checkout drawer.

## Stack

Static site — no build step. React 18 + Babel run in the browser via CDN,
so the site can be served directly from any static host.

- `index.html` — entry point, theme tokens, fonts
- `src/*.jsx` — React components (loaded as `text/babel`)
- `assets/` — photography and the unboxing video

## Run locally

Serve the folder with any static server, e.g.:

```
npx serve .
```

Then open the printed URL.

## Deploy

Hosted on Vercel as a static site (see `vercel.json`). Pushes to `main`
deploy automatically.
