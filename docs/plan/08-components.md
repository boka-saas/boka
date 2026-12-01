# Component Map

Source directory: `src/components/`

## Current Groups

| Group | Purpose |
| --- | --- |
| `businesses/` | Layout and sections for per-business pages |
| `elements/` | Generic structural elements such as page and section headers |
| `home/` | Home-page-specific hero component |
| `sections/` | Larger page sections such as header, footer, pricing, FAQ |
| `ui/` | Small reusable UI primitives |
| `widgets/` | Page utilities such as analytics and back-to-top |

## Components In Use

- `businesses/BusinessLayout.astro`
- `businesses/BusinessHeader.astro`
- `businesses/BusinessHero.astro`
- `businesses/BusinessPrices.astro`
- `businesses/BusinessBooking.astro`
- `businesses/BusinessContact.astro`
- `businesses/BusinessFooter.astro`
- `elements/PageHeader.astro`
- `elements/SectionHeader.astro`
- `home/HeroSection.astro`
- `sections/Header.astro`
- `sections/Footer.astro`
- `sections/Pricing.astro`
- `sections/FAQ.astro`
- `ui/AccordionItem.astro`
- `ui/AnimatedText.astro`
- `ui/Badge.astro`
- `ui/BrowserFrame.astro`
- `ui/Button.astro`
- `ui/Logo.astro`
- `ui/PhoneFrame.astro`
- `ui/PricingToggle.astro`
- `ui/TopBg.astro`
- `widgets/ToTop.astro`
- `widgets/TrackGa.astro`

## Rules

- Use existing components before adding new ones.
- Keep props simple and aligned with current usage.
- Preserve dark-mode styles.
- Use tokens from `global.css`.
- Use Lucide icons through `@lucide/astro` when available.
