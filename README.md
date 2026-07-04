# Drive Max USA — Website Redesign (2026)

Static front-end redesign for **Drive Max USA** — a pre-owned & luxury car dealership in Woodbury, NY. Financing-first model; the key differentiator is **ITIN / Tax ID financing ("No SSN or DOB required")**.

**Design/front-end only — there is no backend.** All data on the SRP/VDP pages is mock data rendered client-side.

---

## Tech stack

- Plain **HTML + CSS**
- **Bootstrap 5.3** (via CDN — grid, utilities, and the offcanvas / tabs JS components)
- A small brand layer on top of Bootstrap: `css/tokens.css` (design tokens + components) and `css/bootstrap-bridge.css` (Bootstrap ↔ token bridge)
- Vanilla JS for behavior with no Bootstrap equivalent (no frameworks, no jQuery)
- **No build step. No `npm`, no bundler, no `node_modules`.**

> Migrated from Tailwind CDN → Bootstrap 5.3 so the codebase drops into a Bootstrap-based stack. The brand design system in `css/tokens.css` was preserved unchanged through the migration.

## Running it

It's fully static — just open a file:

```
open index.html          # or double-click it
```

Everything (Bootstrap, Google Fonts, Leaflet map, the mesh-gradient shader on the home page) loads from CDNs, so an **internet connection is required** for the page to look right. For a local server (nicer for relative paths):

```
python -m http.server 8000      # then visit http://localhost:8000
# or:  npx serve
```

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Home page (hero, search tabs, We-Buy-Cars, featured inventory carousel, experience, benefits, certified panel, Instagram, reviews, footer) |
| `srp.html`   | Search Results Page — inventory grid + filter bar (sliders, chips, keyword, sort). Data & filtering in `js/srp.js` |
| `vdp.html`   | Vehicle Detail Page — image gallery + fullscreen lightbox, spec grid, tabs, payment calculator, Carfax, similar vehicles |
| `design.html`| Design-system reference (colors, type scale, buttons, forms, badges, cards, radius, elevation, spacing) |

## Project structure

```
index.html  srp.html  vdp.html  design.html
css/
  tokens.css            ← SINGLE SOURCE OF TRUTH: colors, type scale, radius,
                          shadows + the component classes (.btn .card .badge
                          .ctrl .tabs .t-* …). Framework-agnostic.
  bootstrap-bridge.css  ← Re-points Bootstrap's --bs-* vars at the brand tokens
                          and adds utilities Bootstrap doesn't ship (brand +
                          white/ink-alpha colors, section rhythm, hover-lift /
                          image-zoom, fixed-size sz-* helpers, gap-6/7/8, snap
                          carousel, empty-hide, etc.)
js/
  header.js     ← transparent header → solid on scroll
  carousel.js   ← featured-inventory arrow scroller (home)
  cards.js      ← inventory-card quick actions (Save / Send to phone / Share)
  srp.js        ← SRP mock inventory + client-side filter/sort/render
  vdp.js        ← VDP gallery (thumbnail swap, arrows, lightbox, payment calc)
  reveal.js     ← tiny scroll-reveal (IntersectionObserver, respects reduced-motion)
images/         ← all assets, referenced as /images/...
CLAUDE.md       ← notes for AI-assisted edits (safe to ignore for hand editing)
```

Bootstrap's own JS bundle handles the **mobile menu (offcanvas)** and the **search/detail tabs (nav-tabs)** — there is no custom JS for those.

## How the styling is layered

Load order in every page's `<head>` is deliberate — **do not reorder**:

```html
1. Google Fonts (Sora / Inter / JetBrains Mono)
2. Bootstrap 5.3 CDN CSS
3. css/tokens.css          ← loads AFTER Bootstrap so brand rules win
4. css/bootstrap-bridge.css
```

Bootstrap JS bundle is loaded at the end of `<body>`, before the page's own scripts.

Three class families are available together in the markup:
- **Bootstrap utilities** — `d-flex`, `row` / `col-*`, `gap-*`, `align-items-center`, `position-*`, `text-center`, `border`, `rounded-*` …
- **Bridge utilities** (see `css/bootstrap-bridge.css`) — `bg-navy`, `text-blue`, `text-white-70`, `pt-section`, `pb-3xl`, `hover-lift`, `zoom-img`, `sz-4`, `img-fill`, `social-ic`, `hide-empty` …
- **Token components** from `tokens.css` — `.btn .btn--primary`, `.card`, `.badge`, `.ctrl`, `.t-h2`, `.t-price` …

> `tokens.css` component classes (`.btn .card .badge .ctrl .tabs .container`) intentionally share names with Bootstrap's and **override** them — that only works because tokens.css loads after Bootstrap. Keep the order.

## Design rules (locked)

- **Palette:** light automotive — white / off-white surfaces. Logo blues (navy `#1C1F53`, blue `#2B55A5`, cyan `#4CB8E9`) are **accents**, not fills.
- **Amber `#F5A623` = the primary CTA only** (`.btn--primary`). Nothing else.
- Blue is `--color-blue` (`#2B55A5`) — the single source; never hardcode a near-blue hex.
- Fonts: **Sora** (display/headings/price), **Inter** (body/UI), **JetBrains Mono** (eyebrow/data).

## Editing conventions

- **Change a design value once** in `css/tokens.css` → it updates across every page (and `design.html`). Bootstrap components stay on-brand because the bridge maps `--bs-*` to those same tokens.
- Reuse existing token components + bridge utilities before writing new CSS. If a value repeats, add a token (or a bridge helper), don't hardcode a hex/px.
- New page → copy the `<head>` block from `index.html` so fonts / Bootstrap / tokens / bridge load in the correct order.
- Images live in `images/`, referenced as `/images/...`.

## Notes / gotchas

- **CDN, no SRI hashes.** Bootstrap is loaded without `integrity` attributes. If your build pipeline requires Subresource Integrity, add the correct hashes for your pinned Bootstrap patch version.
- The home page's Certified-Inventory panel uses a **Paper Design mesh-gradient shader** (ESM from CDN) with a CSS-gradient fallback, and the footer uses a **Leaflet** map (CartoDB tiles, no API key).
- Verified rendering in Chromium (Edge) — all four pages match the intended design; the SRP filters, VDP tabs and payment calculator are functional.
