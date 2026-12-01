# SEO And Meta

Sources:

- `astro.config.mjs`
- `src/config/site.js`
- `src/layouts/Meta.astro`
- `src/components/widgets/TrackGa.astro`
- `public/robots.txt`
- `public/og.jpg`

## Current SEO Features

- Page-level title and description props through layouts.
- Site-level metadata in `src/config/site.js`.
- Open Graph and Twitter card tags from `src/layouts/Meta.astro`, used by both the marketing and business layouts.
- Sitemap integration through `@astrojs/sitemap`, including business pages.
- Robots file in `public/robots.txt`.
- Optional analytics through public environment variables.

## Environment Variables

```env
PUBLIC_SITE_URL=https://your-domain.com
PUBLIC_GA4_ID=
PUBLIC_UMAMI_ID=
```

`PUBLIC_SITE_URL` should be set before deployment so the sitemap and site URL point to the production domain. Without it, both `astro.config.mjs` and `src/config/site.js` fall back to `https://boka.io`.

## QA

- Verify every page has a meaningful title.
- Verify every page has a meaningful description.
- Verify sitemap generation during production build.
- Verify `public/og.jpg` exists.
- Verify analytics scripts are omitted when IDs are empty.
