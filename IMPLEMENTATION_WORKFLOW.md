# Implementation Workflow

## Phase 0 — Repository and source inspection

1. Confirm the project root, branch, working-tree state, framework, runtime, package manager and existing deployment target.
2. List all routes and identify the actual public entry point.
3. Inspect global styles, tokens, shared shell, page components, forms, data providers and external services.
4. Inspect asset names, dimensions, formats, licensing/approval notes and missing files.
5. Read project instructions such as `AGENTS.md`, README files, contributing notes and deployment documentation.
6. Check for private data, local databases, secrets and generated build output. Do not copy them into public skill documentation.
7. Identify working behaviour that must remain unchanged.
8. Record the baseline before editing.

**Output:** repository audit, constraints, keep/change list and baseline test status.

## Phase 1 — Client brief and content inventory

1. Reuse all information already supplied by the client.
2. Complete `CLIENT_BRIEF.md` or record missing fields.
3. Verify brand HEX values and obtain logo and favicon separately.
4. Verify service scope and primary conversion action.
5. Collect contact details, official social URLs and Google Maps location.
6. Inventory every real content item and image, including permissions.
7. Identify unverified claims and remove them from production content.

**Output:** approved brief, missing-input list, content matrix and asset manifest.

## Phase 2 — Information architecture

1. Select the pages that have enough purpose and content.
2. Define page routes, templates and navigation hierarchy.
3. Define relationships between services, destinations, institutions, stories and resources.
4. Identify repeated content blocks and data structures.
5. Define page-level metadata and canonical route policy.
6. Mark optional pages that should wait until content is ready.

**Output:** sitemap, route registry, content relationships and proposed navigation.

## Phase 3 — Visual direction and design system

1. Apply exact client colour values to semantic tokens.
2. Select accessible typography with fallbacks and script coverage.
3. Define type scale, widths, gutters, section spacing, card treatment, control sizes and interaction states.
4. Choose the imagery direction and map each required asset to a page and section.
5. Create reusable header, footer, buttons, cards, forms, filters, modals and accordions.
6. Prepare a homepage wireframe and one representative interior page.
7. Check contrast and initial responsive geometry.

**Output:** token sheet, component inventory, visual direction, homepage wireframe and asset plan.

## Phase 4 — Content and page specifications

For every page, use `PAGE_BLUEPRINTS.md` to define section order, purpose, content source, required media, CTA and related links. Keep copy concise and accurate. Use planning placeholders for missing material; do not publish them.

**Output:** approved page plans and content drafts.

## Phase 5 — Architecture and implementation

1. Choose the smallest maintainable implementation compatible with the existing stack and hosting.
2. Build or refine the shared shell first.
3. Build typography, token and component primitives.
4. Implement the homepage and one complete detail page.
5. Review visual direction before expanding the remaining page families.
6. Implement each route with unique page content and metadata.
7. Connect forms, social links, email/phone/WhatsApp, maps and any integrations.
8. Add loading, empty, error, success and disabled states.
9. Add only purposeful motion and interactions.
10. Keep essential content in the DOM and visible when scripts/observers fail.
11. Update dependencies only when justified; keep lockfiles in sync.
12. Preserve existing business behaviour, analytics, form delivery and deployment settings.

**Output:** implemented website with all agreed routes and functional interactions.

## Phase 6 — Responsive refinement

Test at 360, 390, 430, 768, 1024, 1280 and 1440 CSS px. Fix layout and content structure; do not solve problems by shrinking type. Test short screen heights and zoom. Recheck all media crops and fixed/floating controls.

**Output:** responsive screenshots and a list of any accepted exceptions.

## Phase 7 — Accessibility, SEO and performance

1. Check landmarks, headings, keyboard flow, focus, labels, errors and contrast.
2. Verify reduced-motion behaviour and static fallbacks.
3. Validate title, description, canonical, Open Graph, structured data, sitemap and robots.
4. Validate favicon requests and browser-tab appearance.
5. Optimize images and fonts; minimize unused JavaScript and CSS.
6. Check layout shift, loading states and console errors.

**Output:** accessibility/SEO/performance checklist.

## Phase 8 — Functional and regression QA

Use the detailed matrix in `QUALITY_ASSURANCE.md`. Run existing tests and project builds. Test real contact links and form delivery safely. Do not send real marketing messages or production enquiries without permission. Compare before/after behaviour for every preserved feature.

**Output:** pass/fail/not-run QA report with evidence.

## Phase 9 — Client content and visual approval

Show the client the homepage, key page templates, exact colour usage, logo placement, favicon, mobile menu, contact details, form and map. Obtain approval for content, image use, reviews and public credentials. Do not treat a test pass as client approval.

**Output:** approval record and final content freeze.

## Phase 10 — Release and handover

1. Confirm production domain, environment variables, form destination and hosting setup.
2. Back up existing production assets/configuration where relevant.
3. Build and deploy using the project's documented process.
4. Check the live routes, assets, forms, contact links, favicon and metadata.
5. Monitor initial errors and fix only scoped regressions.
6. Hand over repository, configuration names, hosting/runtime requirements, maintenance steps and known limitations.

**Output:** release URL, handover document and final QA status.

## Change safety

Use an isolated branch for significant changes. Do not force-push, delete branches, modify production databases, migrate data, expose secrets, send outbound emails, or deploy without the required owner approval. Do not trigger expensive/disabled CI workflows if project instructions prohibit it. Preserve unrelated work and report exactly what changed.
