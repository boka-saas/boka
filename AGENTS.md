# AGENTS.md

This file gives AI coding assistants the working context and conventions needed when editing this repository.

## Project

This is the marketing site for Boka, booking software for barbers, salons, and beauty professionals. It also hosts a branded storefront page for each business at `/businesses/<slug>`.

The site is fully static, with no backend. The contact form is a demo that does not submit anywhere.

Primary docs:

- `docs/PRD.md` - current implemented scope.
- `docs/DESIGN.md` - design tokens and UI rules.
- `docs/business-pages.md` - how the per-business pages work.
- `docs/plan/` - page-level notes.
- `README.md` - setup docs.

## Current Stack

| Layer | Choice |
| --- | --- |
| Framework | Astro 6.4 |
| Styling | Tailwind CSS v4 with `@theme` tokens |
| Icons | `@lucide/astro` |
| Motion | AOS, CSS animation, `motion` dependency |
| SEO | `@astrojs/sitemap`, custom meta component |
| Type checking | TypeScript, `astro check` |
| Lint/format | Biome |
| Images | Static assets, `sharp` |

The dev server is configured for port `5200` in `astro.config.mjs`.

## Commands

```bash
pnpm install
pnpm dev
pnpm build
pnpm preview
pnpm check
pnpm astro
```

`pnpm build` runs `astro check && astro build`.

## Repository Layout

```text
src/
  assets/js/main.js        Header behavior, dark mode, mobile menu, AOS init
  collections/             JSON data for the menu
  components/
    businesses/            Business page layout and sections
    elements/              PageHeader, SectionHeader
    home/                  HeroSection
    sections/              Header, Footer, Pricing, FAQ
    ui/                    Button, Badge, Logo, BrowserFrame, PhoneFrame, PricingToggle, etc.
    widgets/               ToTop, TrackGa, etc.
  config/site.js           Site identity, metadata, demo links, email
  data/businesses/         One JSON config per business
  layouts/                 Layout, PageLayout, Meta
  lib/businesses.js        Business config loader and validation
  pages/                   Astro routes
  styles/                  Global tokens, business theme, article styles, AOS overrides
public/
  assets/                  Images, including per-business logos
  favicon.png
  favicon.svg
  og.jpg
  robots.txt
docs/
  PRD.md
  DESIGN.md
  business-pages.md
  plan/
```

## Routes

Current routes:

- `/`
- `/features`
- `/pricing`
- `/about`
- `/contact`
- `/businesses/[business]`
- `/docs/business-pages`
- `/404`

There are no blog, changelog, or auth routes. `src/content.config.js` exports no collections.

## Business Pages

- Each business is one JSON file in `src/data/businesses/<slug>.json`; the `slug` must match the filename.
- `src/lib/businesses.js` loads and validates the configs at build time.
- Business pages use `BusinessLayout.astro`, not the marketing `Layout.astro`, and do not load `src/assets/js/main.js`.
- Per-business colors are injected as CSS variables and consumed by `src/styles/business.css`.
- Read `docs/business-pages.md` before changing them.

## Design System

Design tokens live in `src/styles/global.css` and are documented in `docs/DESIGN.md`.

Important tokens and rules:

- Primary color: `--color-primary` = `#2d6dc3`
- Accent color: `--color-accent` = `#fad13b`
- Light canvas: `--color-bg-primary` = `#fdfaf5`
- Dark canvas: `--color-bg-primary-dark` = `#0b1220`
- Display font: `--font-brand` = Instrument Serif
- UI/body font: `--font-sans` = Inter
- Main max width: `--max-screen` = `1200px`
- Inner max width: `--inner-screen` = `800px`
- Use `.site-container` for regular sections.
- Use `.inner-container` for narrow article/content layouts.
- Dark mode is class-based and stored in `localStorage` as `dark_mode`.

When adding UI:

- Use existing tokens before adding new values.
- Use existing components before creating new ones.
- Keep light and dark mode styles together.
- Keep motion subtle and respect `prefers-reduced-motion`.
- Prefer Lucide icons via `@lucide/astro`.
- Do not introduce a new dependency for simple UI behavior.

## Astro Rules

- Use `import.meta.env` for environment variables.
- Public client-exposed env vars must use the `PUBLIC_` prefix.
- `getStaticPaths()` params should be strings.

## Component Conventions

- Page-level sections go in `src/components/sections/`.
- Small reusable primitives go in `src/components/ui/`.
- Structural text/layout helpers go in `src/components/elements/`.
- Business page components go in `src/components/businesses/`.
- Page utilities go in `src/components/widgets/`.
- Site identity should come from `src/config/site.js` when practical.
- Navigation comes from `src/collections/menu.json`.

## Styling Conventions

- Prefer Tailwind utilities plus project tokens.
- Avoid one-off hex values unless extending the token system deliberately.
- Avoid inline styles for colors and layout unless dynamic CSS variables are genuinely needed.
- Use `font-brand` only for display headings.
- Use the default sans font for body, forms, labels, navigation, and buttons.
- Major marketing sections commonly use `py-16 md:py-24`.
- Use dashed borders where the existing visual language does.
- Ensure text fits on mobile before finishing UI work.

## Motion Conventions

- AOS is initialized in `src/assets/js/main.js`.
- Custom AOS styles live in `src/styles/aos-custom.css`.
- Common reveal attributes:

```html
data-aos="fade-up-xs"
data-aos-once="true"
```

- Use staggered delays sparingly, usually `data-aos-delay={i * 100}`.
- Use CSS transitions/animations for small local effects.
- Use `motion` only when orchestration is worth the dependency.

## SEO And Analytics

Relevant files:

- `src/config/site.js`
- `src/layouts/Meta.astro`
- `src/components/widgets/TrackGa.astro`
- `public/og.jpg`
- `public/robots.txt`

Environment variables:

```env
PUBLIC_SITE_URL=https://your-domain.com
PUBLIC_GA4_ID=
PUBLIC_UMAMI_ID=
```

Analytics are optional. Do not require analytics IDs for local development.

## Before Editing

1. Read the relevant page/component first.
2. Check `docs/PRD.md` for current scope.
3. Check `docs/DESIGN.md` before changing visual patterns.
4. Check the matching `docs/plan/*.md` file when changing a page.
5. Preserve unrelated user changes in the working tree.

## After Editing

For code changes, run the narrowest useful verification:

- `pnpm build` for route/content/type changes.
- `pnpm check` for formatting/lint-sensitive edits.
- Manual browser review for visual/layout changes.

For docs-only changes, a text scan is usually enough.

Useful scan:

```bash
rg -n "TODO|FIXME|\\[ \\]" docs README.md AGENTS.md
```

## Do Not

- Do not reintroduce the old template's branding or positioning.
- Do not recreate removed planning docs unless explicitly asked.
- Do not add new public claims that are not reflected in the current code.
- Do not make the static contact page sound like a real backend feature.
- Do not add real secrets or private credentials.
- Do not replace the established Astro + Tailwind stack without an explicit request.
