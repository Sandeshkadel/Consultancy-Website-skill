# Reusable Prompts for AI Website Work

Use these prompts with the complete skill folder attached or installed. Replace bracketed information only with real client data.

## 1. Start a new consultancy website

```text
Read the entire Consultancy Website Design skill pack, beginning with SKILL.md. Treat the supplied client brief and assets as the source of truth. First inspect the existing repository and report its framework, routes, reusable components, deployment constraints and existing behaviour. Then audit the brief and identify missing or conflicting information. Do not invent business facts, palette values, social links, contact details, testimonials, university relationships or credentials. Ask only for the highest-impact missing item. Do not begin a large redesign until the sitemap, exact colour tokens and homepage content structure are coherent.
```

## 2. Build the homepage specification

```text
Using PAGE_BLUEPRINTS.md and the approved client brief, create a complete homepage section plan. For every section include its purpose, exact content required, real source/owner, layout composition, image requirement, responsive behaviour, CTA and related internal links. Keep the page clean, calm and conversion-focused. Avoid decorative dots, arbitrary gradients, excessive cards and fake metrics. Do not draft unsupported claims. Return the section plan and a desktop/mobile wireframe description before coding.
```

## 3. Establish the exact brand system

```text
Read DESIGN_SYSTEM.md. Create the central design tokens using only the client's exact approved HEX values and font preferences. Do not invent or substitute the palette. Map each colour to semantic roles, test contrast and document any approved foreground/tint adjustment. Define the responsive type scale, content widths, gutters, section spacing, card radius, control height and motion tokens. Produce a token sheet and sample shared components before applying it across the site.
```

## 4. Create page content and sitemap

```text
Read SITE_ARCHITECTURE.md, PAGE_BLUEPRINTS.md and CONTENT_WRITING_RULES.md. Build a sitemap based on the actual services and available content. For each page, define purpose, route, H1, intro, section order, required facts, source/owner, image, CTA, internal links and SEO metadata. Only create pages that have real purpose and enough approved content. Mark missing content as a planning task; do not fill it with invented copy.
```

## 5. Implement the full site

```text
Follow IMPLEMENTATION_WORKFLOW.md and the rest of this skill. Preserve the existing stack and unrelated work unless there is a documented reason to change them. Build the shared header/footer and token system first, then implement each approved route and real interactions. Ensure the site remains useful without animation and supports reduced motion. Do not add unnecessary visual decoration or dependencies. Connect the form only to a verified destination and report any feature that is not implemented or not tested.
```

## 6. Add imagery and assets

```text
Read IMAGE_AND_ASSET_GUIDE.md. Build an asset manifest that records page, section, subject, dimensions, aspect ratio, source, licence/approval and alt text. Ask for the logo and favicon separately. Use real client-approved photographs for real people, office and success stories. Generated imagery may be used only for generic illustration and must not be presented as documentary evidence. Do not reuse photos or logos from reference sites.
```

## 7. Build motion and interactions

```text
Follow MOTION_AND_INTERACTIONS.md. Audit every animation and interactive element. For each one, specify the user purpose, default state, pointer/touch/keyboard behaviour, loading/error state and reduced-motion fallback. Keep content visible before animation. Do not use scroll-gated opacity, auto-rotating testimonials, unnecessary parallax or an interaction that has no user value.
```

## 8. Responsive and accessibility audit

```text
Follow RESPONSIVE_AND_ACCESSIBILITY.md and QUALITY_ASSURANCE.md. Inspect the site at 360, 390, 430, 768, 1024, 1280 and 1440 CSS pixels. Check 200% zoom, keyboard-only use, visible focus, forms, dialogs, reduced motion, colour contrast, labels, image alt text and overflow. Fix root causes rather than shrinking text. Return only evidence-based PASS, FAIL and NOT RUN statuses.
```

## 9. SEO and favicon audit

```text
Read SEO_METADATA_AND_FAVICON.md. Audit every public route for unique title, description, canonical URL, robots, Open Graph, social image, structured data eligibility, sitemap and correct status. Verify the favicon is a separate approved asset and all linked file paths exist. Do not invent a location, address, phone number or business category. Return the exact missing metadata/assets and the files that need changes.
```

## 10. Final release review

```text
Run the release gates in QUALITY_ASSURANCE.md and DEPLOYMENT_HANDOFF.md. Execute available build, tests and browser checks. Verify live contact links and the actual form delivery path using an approved safe test. Inspect screenshots rather than assuming the layout is correct. Report commit/revision, routes, viewports, PASS, FAIL, NOT RUN, limitations and approvals required. Do not deploy, modify production data or send real outbound communications without the required approval.
```

## 11. Fix one visual defect without redesigning everything

```text
Inspect the relevant page, DOM/component, CSS selector, screenshot and existing design tokens. State the exact defect and affected viewport. Make the smallest scoped correction that preserves unrelated content, interactions, routes and brand rules. Do not add a second design system or rewrite the page unless the existing architecture demonstrably prevents a safe fix. Capture before/after screenshots at the affected and neighbouring breakpoints and run the relevant interaction tests.
```

## 12. Generate client handover

```text
Use DEPLOYMENT_HANDOFF.md to create a project-specific handover. Include framework/runtime, local commands, routes, hosting process, environment variable names without values, form delivery path, content editing steps, asset/favicon replacement procedure, test status, backups/rollback, limitations and future maintenance tasks. Do not include passwords, tokens or private customer data.
```
