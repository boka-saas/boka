# Boka

Marketing site for Boka, booking software for barbers, salons, and beauty professionals. It also hosts a branded storefront page for each business at `/businesses/<slug>`.

The site is fully static: Astro 6, Tailwind CSS v4, no backend.

## Requirements

- Node.js `>=22.12.0`
- pnpm `>=9`

## Getting started

```bash
pnpm install
pnpm dev
```

The dev server runs on http://localhost:5200.

## Commands

```bash
pnpm dev       # dev server on port 5200
pnpm build     # astro check && astro build → dist/
pnpm preview   # serve the production build
pnpm check     # biome lint + format (applies fixes)
```

## Environment variables

All are optional for local development. Put them in `.env`.

```env
PUBLIC_SITE_URL=https://your-domain.com
PUBLIC_GA4_ID=
PUBLIC_UMAMI_ID=
```

Set `PUBLIC_SITE_URL` to the real domain before deploying; the sitemap and site metadata are built from it. Without it, the site falls back to `https://boka.io`.

## Routes

| Route | Source |
| --- | --- |
| `/` | `src/pages/index.astro` |
| `/features` | `src/pages/features.astro` |
| `/pricing` | `src/pages/pricing.astro` |
| `/about` | `src/pages/about.astro` |
| `/contact` | `src/pages/contact.astro` |
| `/businesses/<slug>` | `src/pages/businesses/[business]/index.astro` |
| `/docs/business-pages` | `src/pages/docs/business-pages.astro` |
| `/404` | `src/pages/404.astro` |

The contact form is a static demo and does not submit anywhere.

## Business pages

Each business gets a statically generated page, styled with its own colors, from one JSON file. The markup is shared; only the config changes.

To add a business:

1. Add a logo at `public/assets/businesses/<slug>/logo.svg` (or `.png`).
2. Add `src/data/businesses/<slug>.json`. The `slug` must match the filename. Copy `alis-barber.json` as a starting point.
3. Run `pnpm build`. The page is served at `/businesses/<slug>`.

Configs are loaded and validated in `src/lib/businesses.js`, and theme colors are injected as CSS variables consumed by `src/styles/business.css`. Full details are in [docs/business-pages.md](docs/business-pages.md).

## Project structure

```text
src/
  assets/js/main.js         Header behavior, dark mode, mobile menu, AOS init
  collections/menu.json     Main navigation
  components/
    businesses/             Business page layout and sections
    home/ sections/         Marketing page sections
    elements/ ui/ widgets/  Shared building blocks
  config/site.js            Site name, metadata, contact email, demo links
  data/businesses/          One JSON config per business
  layouts/                  Marketing page layouts
  lib/businesses.js         Business config loader and validation
  pages/                    Routes
  styles/                   Design tokens (global.css), business theme, AOS overrides
public/assets/              Images, including per-business logos
docs/                       Design system and page notes
```

## Customizing

- Site identity, metadata, and demo links: `src/config/site.js`
- Navigation: `src/collections/menu.json`
- Design tokens (colors, fonts, widths): `src/styles/global.css`, documented in [docs/DESIGN.md](docs/DESIGN.md)

## Deployment

`pnpm build` outputs a static site to `dist/`, which any static host can serve.
