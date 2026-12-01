# Features Page

Source: `src/pages/features.astro`

## Purpose

The features page gives visitors a deeper look at the product capabilities introduced on the home page.

## Implemented Content

The page covers six capability areas:

- Online booking
- Payments
- Business dashboard
- Custom website connected to bookings
- Staff availability and appointment control
- Automated alerts

## Page Pattern

- `Layout.astro` wraps the page.
- `PageHeader.astro` introduces the route.
- A dashboard screenshot sits in a `BrowserFrame`.
- Feature modules are defined in the `featureModules` array in the page.
- The page ends with a conversion CTA.

## QA

- Verify feature visual panels do not collapse on mobile.
- Verify copy remains aligned with the home page feature language.
- Verify light and dark mode contrast.
- Verify CTA links point to the intended route.
