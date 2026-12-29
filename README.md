# Lasiberry Guide

Official Lasiberry product website built with Node.js, semantic HTML, CSS, and minimal vanilla JavaScript. All public content is generated at build time into `dist/`.

The homepage visual hierarchy follows the Achoxen reference screenshot supplied for this project, while using Lasiberry-specific content and product assets.

## Build

Run `npm run build`. Publish `dist` on Render Static Sites. Run `npm run validate` for local structural checks.

## Configuration

- `config/site.json`: production origin, affiliate URL, publisher label, update date, GTM container ID, and Search Console verification values.
- `config/pricing.json`: centralized package offers and verification date.
- `config/asset-map.json`: supplied product asset mapping.

All commercial links use the affiliate URL in `config/site.json`. Google Tag Manager is loaded globally; the container owner is responsible for configured tags and consent behavior. The site does not configure a GA4 measurement ID directly.

## Content and evidence

This site is operated by the Lasiberry manufacturer. Purchase links open the Lasiberry checkout and preserve affiliate/campaign tracking parameters, which may result in referral compensation. Product-specific clinical evidence was not identified on the reviewed product page. The reference Achoxen site itself was inaccessible to the inspector; the homepage styling follows the screenshot supplied for this project. Prices, serving directions, bonus eligibility, and refund advertising are dated observations and should be confirmed at checkout.

## Render

Use `npm run build` as the build command and `dist` as the publish directory. The repository includes `render.yaml`.
