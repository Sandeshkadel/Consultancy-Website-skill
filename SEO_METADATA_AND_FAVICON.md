# SEO, Social Metadata and Favicon Standard

## 1. Per-page metadata

Every indexable page should have:

- Unique, descriptive title.
- Unique meta description that accurately summarizes the page.
- Canonical URL using the real production origin.
- Appropriate robots directive.
- Open Graph title, description, type, URL and image.
- Twitter/X card metadata when supported by the intended sharing channels.
- Relevant structured data only when the page actually qualifies.

Do not copy the homepage description to every route. Do not create duplicate title tags or conflicting canonical URLs. Avoid keyword stuffing and unsupported claims.

## 2. Recommended document head order

Keep related metadata together in a readable order and avoid duplicate definitions:

1. `charset` and `viewport`.
2. `theme-color`.
3. Page `<title>`.
4. `meta name="description"`.
5. `canonical` link.
6. `robots` directive.
7. Favicon and touch-icon links / web manifest.
8. `preconnect` / `preload` hints where useful.
9. Open Graph metadata.
10. Twitter/X metadata.
11. Structured data (`application/ld+json`) where accurate.
12. Stylesheets and scripts.

Analytics and tag-manager scripts should follow consent and performance requirements. Avoid loading scripts or fonts that are not actually used.

## 3. Favicon set

Ask the client for the favicon file separately from the logo. Then create and verify the approved icon family as required by browser/platform support:

- `favicon.ico` containing common legacy sizes where practical;
- 16×16 PNG;
- 32×32 PNG;
- 48×48 PNG if useful for browser contexts;
- 180×180 Apple touch icon;
- 192×192 PNG for Android/web app contexts;
- 512×512 PNG for web app/PWA contexts if a manifest is used;
- SVG favicon where supported;
- `site.webmanifest` only if PWA metadata is intentionally configured.

A favicon must remain recognisable at 16×16. Do not use the entire long wordmark if it becomes unreadable; use an approved monogram or brand symbol. Keep transparent/solid background choice consistent with the brand and check both light and dark browser themes.

### Example links (update file names and theme color)

```html
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" type="image/svg+xml" href="/assets/brand/favicon.svg">
<link rel="icon" type="image/png" sizes="32x32" href="/assets/brand/favicon-32x32.png">
<link rel="apple-touch-icon" sizes="180x180" href="/assets/brand/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="CLIENT_APPROVED_THEME_COLOR">
```

Do not include links to files that do not exist. Confirm the public root paths match the deployed files. Check favicon requests in browser developer tools and test a fresh browser profile because favicons are cached aggressively.

## 4. Open Graph and social previews

Use a real, branded 1200×630 preview image where supported. Keep the logo and key text away from edges. Use a concise title and description. Test with the appropriate platform preview validator. Do not embed large blocks of client contact details into metadata.

## 5. Structured data

Use structured data only for facts present and visible on the page. Depending on the real business and page, candidates may include `Organization`, `EducationalOrganization` where valid, `LocalBusiness` only when the business category fits, `Person`, `Article`, `BreadcrumbList` and `FAQPage` where current search-engine policies permit. Do not add ratings/reviews markup for fabricated or selectively manipulated content. Do not claim that structured data guarantees a rich result.

Verify address, name, phone, logo and URL consistency across visible content and metadata. Never place private contact information in structured data.

## 6. Sitemap and robots

- Generate `sitemap.xml` from real, canonical, indexable routes.
- Do not include drafts, preview URLs, admin routes, query-only states or duplicate pages.
- Keep `robots.txt` consistent with the sitemap and privacy/security needs.
- Do not use `robots.txt` as an access-control mechanism for private data.
- Add redirects for changed public routes.
- Return correct HTTP status codes, especially 404 for missing detail pages.

## 7. Search snippets and local SEO

Use the real public business name, address, email and phone consistently. Local SEO content must match the actual location and service area. Do not add fake branches or coordinates. Encourage the client to verify their official business listing separately; do not claim to have edited it unless that operation was done.

For location pages, include a written address, practical directions if supplied and a Google Maps link. An embedded map is optional. Avoid keyword-stuffed city names in every heading.

## 8. Metadata validation checklist

- Each page has one unique title and description.
- Canonical URL is absolute and points to the current production route.
- No placeholder domain or title remains.
- Open Graph URL/title/description/image are correct.
- Social image is reachable and has appropriate dimensions.
- Favicon links point to real files and return success.
- Favicon is visible at small sizes and on light/dark tabs.
- Structured data parses and matches visible content.
- Sitemap includes all intended public routes and excludes non-public routes.
- Robots policy is intentional.
- No duplicate or contradictory metadata is present.
