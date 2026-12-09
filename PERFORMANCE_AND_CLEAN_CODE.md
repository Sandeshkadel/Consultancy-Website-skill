# Performance, Maintainability and Lean Testing

## 1. Goal
Deliver a fast, stable website with the least complexity that satisfies the actual business requirements. Measure real behaviour; do not optimise only for a Lighthouse screenshot.

## 2. Core Web Vitals targets
Use these field-performance goals:
- LCP: 2.5 seconds or less.
- INP: under 200 milliseconds.
- CLS: under 0.1.

These targets refer to the 75th percentile of real-user visits. A local Lighthouse run is diagnostic, not proof of field performance. Check current definitions at https://developers.google.com/search/docs/appearance/core-web-vitals.

## 3. Practical initial budgets
| Area | Starting guardrail |
|---|---|
| Initial JS | Keep lean; around 200 KB compressed or less for a simple marketing site before optional chunks |
| Initial CSS | Aim near or below 100 KB compressed and remove proven unused rules |
| Fonts | One or two families, required weights only |
| Hero image | Responsive/compressed; preload only if it is the LCP asset |
| Below-fold media | Lazy-load and responsive sizes |
| Video | Poster first; no large autoplay by default |
| Third-party scripts | Required only; defer and measure |
| Layout shift | Reserve image/embed dimensions |
| Interaction | Avoid long main-thread tasks and unnecessary hydration |

Budgets are guardrails, not universal laws; explain justified exceptions.

## 4. Media and fonts
Use AVIF/WebP for photos where supported with fallback; responsive widths; width/height or aspect-ratio; lazy loading below the fold; priority only for actual critical assets; sanitised SVG; required font weights only; system fallbacks; explicit video play controls. Avoid multi-megabyte base64 images and excessive preloads.

## 5. JavaScript and CSS
Prefer native HTML/CSS for simple interactions. Split heavy maps, globes, galleries and video from initial route. Avoid duplicated state, expensive synchronous work, unneeded rerenders, broad global selectors, unnecessary backdrops/filters and continuous offscreen animation. Clean up listeners and observers. Centralise tokens, navigation and contact values.

## 6. Clean code
Keep modules focused and named clearly. Separate content from layout. Maintain one canonical source for email, phone, WhatsApp number/link, address, map, socials and brand tokens. Use reusable components when structure truly repeats. Avoid one giant page component and dozens of trivial wrappers. Validate CMS/API content, handle errors deliberately, remove dead code only after checking dynamic references, avoid speculative dependencies and never commit secrets, private enquiries, databases or logs.

## 7. Lean testing policy
Use the smallest useful suite that protects real behaviour:
1. Static checks: formatter, lint, type check and build.
2. Unit tests: URL validation, WhatsApp URL building, content schemas and filters.
3. Component tests: complex navigation/dialog/accordion behaviour only.
4. Browser smoke tests: critical routes, 404, mobile menu and WhatsApp links.
5. Visual checks: representative Home, detail, Contact and error layouts.

Do not delete valuable tests just to make the suite green. Remove/consolidate a test only when it is obsolete, duplicated, tied to deleted behaviour or flaky for a known reason; preserve its important coverage. Avoid repeated static-string tests, snapshotting every paragraph, huge viewport matrices in unit tests and adding a test framework for a single trivial function.

This form-free website must test the WhatsApp URL helper and rendered destination; do not add form submission tests.

## 8. Cleanup workflow
Inspect current scripts; trace references before deleting assets/dependencies; remove only proven unused code; keep manifest/lockfiles synchronized; run targeted tests after edits; run release checks at the end; compare measurements before/after; document removed items and limitations.

## 9. Performance report
Record tool/version, route, device/network profile, LCP/INP/CLS or available diagnostics, bundle sizes, largest assets, console/network errors, exact optimisations and what was not measured. Do not invent metrics or present lab scores as field results.
