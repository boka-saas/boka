# Home Page

Source: `src/pages/index.astro`

## Purpose

The home page introduces Boka to barbers, salons, and beauty professionals and routes them toward the live demos, pricing, and the free trial.

## Implemented Sections

1. Hero: `src/components/home/HeroSection.astro`, with a phone-framed dashboard preview and demo links
2. Proof-point strip
3. Problem cards
4. Reasons section
5. Feature grid
6. Interactive dashboard preview in a browser frame
7. Website section
8. Client success stories
9. Pricing preview: `src/components/sections/Pricing.astro`
10. FAQ: `src/components/sections/FAQ.astro`
11. Final trial CTA

## Content Notes

- Demo links and the trial link come from `siteConfig.links` in `src/config/site.js`.
- The dashboard preview shows a screenshot first and loads the live dashboard demo in an iframe on interaction.

## Key Components

- `Layout.astro`
- `HeroSection.astro`
- `SectionHeader.astro`
- `BrowserFrame.astro`
- `PhoneFrame.astro`
- `Pricing.astro`
- `FAQ.astro`
- `Button.astro`

## QA

- Check the hero and dashboard preview in light/dark mode.
- Check responsive stacking at 375px and 768px.
- Check the dashboard preview loads the demo and falls back to the screenshot.
- Check pricing toggle interaction.
- Check FAQ accordion interaction.
