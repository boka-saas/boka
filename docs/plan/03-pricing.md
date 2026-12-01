# Pricing Page

Sources:

- `src/pages/pricing.astro`
- `src/components/sections/Pricing.astro`
- `src/components/ui/PricingToggle.astro`

## Purpose

The pricing page shows Boka's plans and helps visitors compare them.

## Implemented Content

- Page header.
- Starter, Growth, and Scale cards.
- Monthly/yearly pricing toggle.
- Plan comparison table.
- Pricing FAQ.
- Bottom CTA.

Plan names, prices, and descriptions are defined in `Pricing.astro`, which is also used on the home page.

## Behavior

`PricingToggle.astro` dispatches a custom event consumed by `Pricing.astro`. Prices, suffixes, and plan descriptions update locally without a backend.

## QA

- Verify monthly/yearly state changes update every plan.
- Verify animation respects reduced-motion settings.
- Verify plan cards and the comparison table stay readable on mobile.
- Verify dark-mode card borders and text contrast.
