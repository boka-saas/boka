# Navigation And Footer

Sources:

- `src/collections/menu.json`
- `src/components/sections/Header.astro`
- `src/components/sections/Footer.astro`
- `src/config/site.js`

These apply to the marketing pages. Business pages have their own header and footer; see `docs/business-pages.md`.

## Header

The header reads navigation items from `src/collections/menu.json`.

Current structure:

- Home
- Features
- Pricing
- About
- Contact

The header also shows a trial CTA linking to `siteConfig.links.trial`. `Header.astro` supports dropdown items via a `children` array, though the current menu has none.

Header behavior is supported by `src/assets/js/main.js`:

- Sticky style after scroll.
- Mobile menu open/close.
- Active route styling.
- Dark mode toggle.

## Footer

Footer links are defined inside `src/components/sections/Footer.astro`.

Current groups:

- Product: Features, Pricing, Start free trial
- Demos: Barber booking site, Business dashboard
- Company: About, Contact

Footer also includes:

- Logo.
- Copyright line.
- Social links from `socialLinks` in `src/config/site.js` (currently empty).
- Back-to-top widget.

## QA

- Verify mobile menu open/close.
- Verify active nav item styles.
- Verify the demo links open correctly.
- Verify the footer looks right with no social links.
