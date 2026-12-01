# Boka Marketing Site PRD

> This PRD describes the site as currently implemented.

## Summary

This is the marketing site for Boka, booking software for barbers, salons, and beauty professionals. It explains the product, shows pricing, links to live demos, and hosts a branded storefront page for each business.

The site is fully static. There is no backend, no authentication, and the contact form does not submit anywhere.

## Positioning

| Field | Current value |
| --- | --- |
| Product name | Boka |
| Category | Booking software for appointment-led service businesses |
| Audience | Barbers, salons, beauty professionals |
| Core promise | Get booked, get paid, and grow |
| Primary CTA | Start a free 1 month trial (routes to `/contact`) |
| Brand color | `#2d6dc3` |
| Accent color | `#fad13b` |
| Contact email | `siteConfig.mail` in `src/config/site.js` |

## Tech Stack

| Area | Implementation |
| --- | --- |
| Framework | Astro 6.4 |
| Build tooling | Vite 7.3 |
| Styling | Tailwind CSS v4, CSS custom properties, `@theme` tokens |
| Icons | `@lucide/astro` |
| Motion | AOS, CSS animation, `motion` dependency |
| SEO | `@astrojs/sitemap`, custom meta component |
| Type safety | TypeScript, `astro check` |
| Code quality | Biome |

## Routes

| Route | Purpose | Source |
| --- | --- | --- |
| `/` | Landing page | `src/pages/index.astro` |
| `/features` | Feature detail | `src/pages/features.astro` |
| `/pricing` | Plans, comparison, FAQ | `src/pages/pricing.astro` |
| `/about` | Why Boka exists and what it values | `src/pages/about.astro` |
| `/contact` | Demo contact form and contact channels | `src/pages/contact.astro` |
| `/businesses/[business]` | Per-business storefront page | `src/pages/businesses/[business]/index.astro` |
| `/docs/business-pages` | Explains how business pages work | `src/pages/docs/business-pages.astro` |
| `/404` | Not-found page | `src/pages/404.astro` |

## Navigation

Header navigation is defined in `src/collections/menu.json`: Home, Features, Pricing, About, Contact. The header also shows a trial CTA linking to `siteConfig.links.trial`.

Footer groups are defined in `src/components/sections/Footer.astro`:

- Product: Features, Pricing, Start free trial
- Demos: Barber booking site, Business dashboard
- Company: About, Contact

## Page Requirements

### Home

Source: `src/pages/index.astro`

- Hero with a phone-framed dashboard preview and demo links.
- Proof-point strip.
- Problem cards.
- Reasons section.
- Feature grid: online booking, online payments, financial dashboard, personal websites, staff management, automated alerts.
- Interactive dashboard preview that loads the live dashboard demo in a browser frame.
- Website section.
- Client success stories.
- Pricing preview.
- FAQ.
- Final trial CTA.

### Features

Source: `src/pages/features.astro`

A dashboard screenshot followed by six feature modules matching the home page feature grid, then a CTA.

### Pricing

Sources: `src/pages/pricing.astro`, `src/components/sections/Pricing.astro`

Starter, Growth, and Scale plans with a monthly/yearly toggle, a plan comparison table, a pricing FAQ, and a CTA. Plan data lives in `Pricing.astro`.

### About

Source: `src/pages/about.astro`

Why Boka exists, what it cares about, how it thinks about the product, and a contact prompt.

### Contact

Source: `src/pages/contact.astro`

A form with name, email, subject, and message, plus contact channels and response expectations. The form validates locally and shows a success state, but has no handler. The page says so, and that must stay true until a handler is connected.

### Business pages

Sources: `src/pages/businesses/[business]/index.astro`, `src/components/businesses/`, `src/data/businesses/`, `src/lib/businesses.js`, `src/styles/business.css`

One statically generated page per JSON config, themed with the business's own colors. Each page shows the business name, tagline, description, logo, prices, a booking CTA linking to an external booking URL, contact details, and opening hours. See `docs/business-pages.md`.

### 404

Source: `src/pages/404.astro`

A branded not-found page that routes visitors back into the site. It also serves unknown `/businesses/<slug>` URLs.

## Design System

Sources: `src/styles/global.css`, `docs/DESIGN.md`, `tailwind.config.mjs`

- Light-first interface with class-based dark mode.
- Primary blue and accent gold are the key brand colors.
- `Instrument Serif` for display headings, `Inter` for body and UI text.
- `--max-screen` is `1200px`; `--inner-screen` is `800px`.
- Motion is subtle and respects `prefers-reduced-motion`.
- Business pages take their colors from their own config, not from the site tokens.

## SEO And Analytics

- `src/layouts/Meta.astro` - title, description, Open Graph, and Twitter tags.
- `@astrojs/sitemap` - sitemap generated at build.
- `public/robots.txt`
- `src/components/widgets/TrackGa.astro` - optional GA4 and Umami.

Environment variables:

```env
PUBLIC_SITE_URL=https://your-domain.com
PUBLIC_GA4_ID=
PUBLIC_UMAMI_ID=
```

`PUBLIC_GA4_ID` and `PUBLIC_UMAMI_ID` are optional.

## Build And QA

```bash
pnpm dev
pnpm build
pnpm preview
pnpm check
```

Release quality is verified by:

- `pnpm build`
- `pnpm check`
- Manual review of every route above, in light and dark mode.
- Responsive review at mobile, tablet, and desktop widths.
- Sitemap review after setting `PUBLIC_SITE_URL`.

## Related Docs

- `docs/DESIGN.md` - design system.
- `docs/business-pages.md` - business pages.
- `docs/plan/` - page-level notes.
- `README.md` - setup.
