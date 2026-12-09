# SEO Metadata, Favicon and Technical Discovery

Read SEO_AEO_GEO.md for the complete SEO/AEO/GEO, Search Console and Analytics workflow. This file covers page metadata and branded browser assets.

## 1. Per-page metadata

Every public indexable page needs:
- Unique, descriptive title.
- Unique meta description that accurately describes the page.
- Absolute canonical URL using the real production origin.
- Intentional robots directive.
- Open Graph title, description, type, URL and image.
- Twitter/X metadata when useful for sharing.
- Accurate structured data only when eligible and supported by visible content.

Do not duplicate homepage metadata across routes, use placeholder domains or stuff keywords. Draft, duplicate, preview and private pages need deliberate noindex/auth handling.

## 2. Head order

Keep related metadata organized:
1. Charset and viewport.
2. Theme colour.
3. Title and meta description.
4. Canonical and robots directive.
5. Favicon, touch icon and optional web manifest.
6. Resource hints only for resources actually used.
7. Open Graph and Twitter/X tags.
8. Valid JSON-LD structured data.
9. Stylesheet and script references.

Analytics/tag-manager code must follow client approval, privacy and consent requirements.

## 3. Favicon set

Ask for favicon artwork separately from the main logo. Create the relevant icon set:
- favicon.ico for legacy browser contexts.
- 16×16 and 32×32 PNG.
- 180×180 Apple touch icon.
- 192×192 and 512×512 PNG when a web app/manifest uses them.
- SVG favicon where supported.
- site.webmanifest only if PWA metadata is intentionally configured.

At 16×16, use an approved brand mark/monogram that remains legible. Test contrast on light and dark tabs. Do not link files that do not exist. Inspect the deployed public paths and check for stale cache when debugging.

Example markup (replace with real paths and approved theme colour):

    <link rel="icon" href="/favicon.ico" sizes="any">
    <link rel="icon" type="image/svg+xml" href="/assets/brand/favicon.svg">
    <link rel="icon" type="image/png" sizes="32x32" href="/assets/brand/favicon-32x32.png">
    <link rel="apple-touch-icon" sizes="180x180" href="/assets/brand/apple-touch-icon.png">
    <meta name="theme-color" content="CLIENT_APPROVED_THEME_COLOR">

## 4. Social previews

Use an approved branded social image with the correct aspect ratio for each platform. Keep logo and key text away from edges. Ensure Open Graph image paths are publicly reachable and match page content. Do not place private contact information in preview metadata.

## 5. Structured data and trust

Structured data must reflect visible, verifiable facts. Potential types include Organization, EducationalOrganization, a qualifying LocalBusiness, Person, Article, BreadcrumbList and VideoObject. Use review/FAQ types only when current platform policies and page eligibility allow them. Never invent review ratings or university relationships. Mark video content accurately and link to the source where appropriate.

## 6. Technical discovery files

Generate sitemap.xml from canonical public indexable routes. Keep robots.txt consistent with actual crawl policy and include the absolute sitemap URL. Optional llms.txt may summarize selected public content as an emerging convention; it is not required for Google and does not replace standard SEO files. Read SEO_AEO_GEO.md for rules and limitations.

## 7. Verification checklist

- Unique title/description/canonical and correct robots policy for each route.
- No placeholder URL, duplicate H1 or metadata conflicts.
- Open Graph/social image loads and matches page.
- All favicon file paths return successfully in production.
- Structured data is valid and corresponds to visible content.
- Sitemap contains correct canonical URLs only.
- robots.txt is public, intentional and not blocking essential resources.
- llms.txt, if added, contains only public approved links and no private information.
- Internal search is functional and excludes draft/private content.
