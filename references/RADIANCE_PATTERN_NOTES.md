# Radiance — Pattern Notes

## Observed public architecture

- Entry: `index.html`.
- Public frontend bundle: `assets/index-c68af54d.js`; the README identifies this as built output and states the original authoring source is absent from this recovered snapshot.
- Public content scripts: `assets/public-content.js`, `assets/destination-universities.js`, `assets/destination-globe.js`, `assets/live-chat.js`, `assets/floating-controls.js`.
- Shared styles include `assets/public-content.css`, `assets/index-phase4.css`, `assets/destination-universities.css`, `assets/home-about-layout.css` and smaller scoped stylesheets.
- Backend: `server.mjs`, with Node >=22.13.0 specified by `package.json`.
- Data/docs: `data/`, `database/schema.sql`, `docs/`, `tests/`.

## Observed routes in SEO policy

`/`, `/about`, `/apply`, `/contact`, `/destinations`, `/gallery`, `/news`, `/offers`, `/reviews`, `/services`, `/test-prep`, with service records for career/profile counselling, university/course shortlisting, application processing, test preparation, visa-documentation support, pre-departure student support, scholarship guidance and language/communication support.

## Brand tokens recorded in project instructions

Manrope headings; DM Sans body/UI. Navy `#1E2263`, royal blue `#283A91`, red `#ED1C24`, CTA `#E31E24`, dark red `#C91520`, text `#18213A`, secondary `#475569`, white `#FFFFFF`, muted `#F7F9FC`, border `#E2E8F0`. Desktop/body and mobile type values are detailed in `REFERENCE_ANALYSIS.md`.

These values describe Radiance only. A new client must provide an independent palette.

## Reusable engineering observations

- Central design tokens are documented in a single shared public stylesheet.
- Dedicated modules handle managed content, SEO, gallery, leadership, news, destinations and floating UI.
- Destination selection has a WebGL globe and a fallback image; it also has country-list alternatives.
- Public content and details have separate data and rendering layers.
- SEO metadata is mapped per route.
- Browser audits test multiple routes and widths.
- Project rules explicitly preserve existing content, routes, integrations and shared shell during scoped visual refinements.
- Essential content must remain visible without IntersectionObserver success and reduced-motion layouts must not require scroll-triggered visibility.

## Reusable content sections

The walkthrough and source references show a clear homepage journey: hero, proof strip, country/destination discovery, student toolkit, ordered process, reviews/student stories, team/leadership and contact. Supporting pages include About, Destinations, Test Preparation, Gallery, News, Services, Reviews, Offers and Apply/Contact.

## Cautions

The repository includes admin, database, server, deployment and private runtime concerns that should not be imported into a generic public-facing skill. The original React authoring source is not present in this recovered snapshot. Do not hand-edit a minified build for large structural changes. Preserve production-owned configuration and private data. The generic skill should remain stack-neutral.
