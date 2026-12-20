# CLIO × ALL DAY PROJECT — Website Redesign (UX Case)

UX redesign concept for portfolio use. **Not an official CLIO website.**
Live: https://clio-design.vercel.app

## Structure
```
/                     Project overview (case page)
/site/                Responsive prototype built to match the design screens
/design/              Original design screens (full resolution)
/design/web/          Web-optimized copies used on the overview page
```

| # | Screen | File |
|---|--------|------|
| 01 | Main | `design/01-main.png` |
| 02 | Collection | `design/02-collection.png` |
| 03 | Shop All | `design/03-shop.jpg` |
| 04 | Product Detail | `design/04-product-detail.jpg` |

## Prototype features
- Built to match `design/` 1:1 — photos, logos, shade table and detail content are cropped from the design screens (`site/img/`)
- Pages: Main (wordmark intro animation), Collection (line tabs), Shop All, Product Detail, About, Search
- Option select with quantity & live total, shade guide → option select
- Cart drawer (localStorage), KRW ↔ USD toggle
- Detail expand / flip up, review carousel, mobile menu, swipe gallery

## Run locally
Open `index.html` (overview) or `site/index.html` (prototype) in a browser — no build step.
For root-relative links on the overview page, serve the folder: `npx serve .`

## Deploy
Static site on Vercel (Framework Preset: Other). Every push to `main` redeploys.

Designed by Katherine Choi.
