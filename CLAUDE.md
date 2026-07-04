# Drive Max USA — Website Redesign (2026)

**Design-only project. No backend.** Plain HTML + CSS + **Bootstrap 5.3 (CDN)**. No build step, no `npm`, no `node_modules` — open any `.html` file directly in a browser and it works. (Migrated from Tailwind CDN → Bootstrap 5.3 for the dev team's stack; the brand design system in `css/tokens.css` is unchanged.)

## What this is
Full redesign of the Drive Max USA dealership site (drivemaxusa.com). A pre-owned & luxury car dealer in Woodbury, NY. Financing-first model; key differentiator = **ITIN / Tax ID financing ("No SSN or DOB")**.

We reuse the *meaning/structure* of the old site's sections — never its visual design or copy.

## File tree
```
index.html              ← Home page
srp.html                ← Search results page (inventory + filter sidebar)
vdp.html                ← Vehicle detail page (gallery, tabs, pricing, Carfax)
design.html             ← Design-system reference (colors, type, components)
css/
  tokens.css            ← SINGLE SOURCE OF TRUTH (tokens + type + components)
  bootstrap-bridge.css  ← Bootstrap↔tokens bridge: maps --bs-* vars + brand/alpha
                          utilities, section rhythm, hover/size/gap helpers
js/
  header.js             ← transparent header → solid on scroll
  carousel.js           ← featured-inventory arrow scroller
  (mobile drawer = Bootstrap offcanvas; search/detail tabs = Bootstrap tabs — no custom JS)
  cards.js              ← inventory-card quick actions (Save / Send to phone / Share)
  srp.js                ← SRP inventory data + client-side filter/sort/render
  vdp.js                ← VDP gallery (thumbnail → main image swap)
  reveal.js             ← tiny scroll-reveal (vanilla, no deps)
images/
  hero/  vehicles/  brand/(carfax.svg)  ← drop images here, reference as /images/...
CLAUDE.md
```

Planned pages: **index (Home) → SRP (search results) → VDP (vehicle detail).**

## How it works
Every page includes, in `<head>`, in this order (load order matters — ours must win over Bootstrap's Reboot):
1. Google Fonts — **Sora** (display/headings/price), **Inter** (body/UI), **JetBrains Mono** (eyebrow/data).
2. Bootstrap 5.3 CDN CSS: `<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />` (no SRI hash)
3. `<link rel="stylesheet" href="css/tokens.css" />`
4. `<link rel="stylesheet" href="css/bootstrap-bridge.css" />`

At the end of `<body>`: `<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>` before the page's own scripts (needed for offcanvas + tabs).

Then Bootstrap utilities (`d-flex`, `row`/`col-*`, `gap-*`, `align-items-center`…), the **bridge** utilities (`bg-navy`, `text-blue`, `text-white-70`, `rounded-md`, `sz-4`, `pt-section`, `hover-lift`, `zoom-img`…), and the component/type classes from `tokens.css` are all available. See `css/bootstrap-bridge.css` for the full list of custom utilities before adding new CSS.

## Single source of truth — `css/tokens.css`
All design decisions live here as CSS variables: colors, type scale, radius, shadows, layout.
**Change a value once → it updates across every page and `design.html`.** `css/bootstrap-bridge.css` re-points Bootstrap's `--bs-*` variables (primary, body, border, links…) at these same tokens, so Bootstrap components stay on-brand too.

### Token-driven classes (defined in tokens.css)
- **Typography (role-based):** `.t-display-xl .t-display-l .t-h1 .t-h2 .t-h3 .t-h4 .t-eyebrow .t-lead .t-body .t-body-sm .t-caption .t-label .t-button .t-price .t-data` — each carries the exact font/size(clamp)/line-height/letter-spacing/weight from the type scale.
- **Buttons:** `.btn` + `.btn--primary|secondary|outline|ghost|danger|link` + `.btn--xs|sm|lg|block`. Amber `.btn--primary` = primary CTA ONLY. Solid-blue actions use `.btn--secondary` (= `--color-blue`) — do NOT hardcode hex.
- **Forms:** `.field`, `.ctrl` (inputs/select/textarea — tighter `--radius-field: 8px`).
- **Badges:** `.badge` + `.badge--neutral|blue|success|danger|warning`.
- **Cards:** `.card`, `.card__media`, `.card__body`.
- **Layout:** `.container`.
- **Reveal:** add `data-reveal` (+ optional `data-reveal-delay="0.1"`) to animate in on scroll.

## Design rules (locked)
- Palette: light automotive — white/off-white surfaces; logo blues (navy `#1C1F53` / blue `#2B55A5` / cyan `#4CB8E9`) as ACCENTS, not fills; **amber `#F5A623` = primary CTA only**. Blue is `--color-blue` (`#2B55A5`) — the single source of truth; never hardcode a near-blue hex.
- Mood: clean / modern light.
- Do NOT use colors from the client reference screenshots — they were pattern refs only.
- Fonts: Sora / Inter / JetBrains Mono per the type scale.

## Conventions
- New page → copy the `<head>` block from `index.html` so fonts/Bootstrap/tokens/bridge load in the correct order.
- Reuse `tokens.css` components and `bootstrap-bridge.css` utilities before writing new CSS. If a value is reused, add it as a token in `tokens.css` (or a helper in the bridge), don't hardcode.
- The tokens.css component classes (`.btn`, `.card`, `.badge`, `.ctrl`, `.tabs/.tab`, `.t-*`) intentionally share names with / override Bootstrap's — they load after Bootstrap so they win. Keep that load order.
- Images go in `images/`, referenced as `/images/...`. Placeholders use soft token gradients with a `<!-- /images/... -->` note.
