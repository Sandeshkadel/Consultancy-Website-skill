# Project-Specific Documentation Generation

## 1. Rule

Create or maintain documentation for the actual website implementation, not an imagined architecture. Use the repository's existing docs convention; otherwise create docs/. Update existing guides instead of adding duplicate documentation.

## 2. Required project documents

- README.md: purpose, actual framework, setup, routes, build/test commands and deployment summary.
- docs/PROJECT_OVERVIEW.md: audience, business objective, approved scope and key decisions.
- docs/SITE_ARCHITECTURE.md: actual routes, navigation, country/university route structure, visibility conditions and 404.
- docs/DESIGN_SYSTEM.md: approved HEX tokens, typography, breakpoints, components, states and motion.
- docs/PAGE_GUIDE.md: one entry for every route/section, content source, CTA, image, responsive behaviour and QA.
- docs/COMPONENTS.md: component purpose, props/data, accessibility and use.
- docs/CONTENT_OPERATIONS.md: add/edit/reorder/approve/publish/unpublish/archive processes.
- docs/COUNTRIES_AND_UNIVERSITIES.md: countries, universities, official URLs, relationship labels and verification dates.
- docs/CONTACT_AND_SOCIAL_LINKS.md: canonical WhatsApp, email, phone, address, hours, map and social links; state no Contact page by default and no forms.
- docs/TEAM_AND_MESSAGES.md: About-page image cards, Team page profiles, individual approved messages and media permissions.
- docs/STORIES_REVIEWS_AND_CONSENT.md: only when requested; original sources, consent, platform embed, 9:16 media, captions/transcripts and removal process.
- docs/COMPANY_DOCUMENTS.md: public document list, issuer, scope, status, approval/redactions and verification dates.
- docs/ASSETS_AND_MEDIA.md: logo, favicon, images, videos, source, usage rights, dimensions, alt text and optimization.
- docs/SEO_AEO_GEO.md: page metadata, structured data, internal links, sitemap, robots, optional llms, GSC and GA4 status.
- docs/RESPONSIVE_BEHAVIOUR.md and docs/ACCESSIBILITY.md.
- docs/PERFORMANCE.md and docs/TESTING_AND_QA.md.
- docs/ERROR_HANDLING.md: 404, missing record, network/media and empty states.
- docs/DEPLOYMENT.md: host/runtime/build, environment variable names, DNS, rollback and production checks.
- CHANGELOG.md: date, summary, affected routes/files and release status.

## 3. Page guide entry

For each actual route include:
- Page name and URL.
- Purpose and audience.
- Unique title, description, canonical and robots policy.
- H1 and exact section order.
- Content source/owner and approval state.
- Component/data record.
- Media path, permission and alt/transcript.
- CTA label and exact destination.
- WhatsApp message context where used.
- Official university/government links where applicable.
- Responsive layout, interactions, keyboard/touch behaviour and error/empty state.
- QA: PASS / FAIL / NOT RUN; last reviewed date.

Include /contact only if the user explicitly asked for it. Include /company-documents only when approved public documents exist. Include story/review routes only when requested and consented. Document About team cards and the Team page/member messages when implemented.

## 4. Change documentation

After any material content or code change:
1. Identify canonical record, changed files and affected routes.
2. Update the content inventory, sources and approval/consent notes.
3. Update university country links and verification date when needed.
4. Update story/review consent, video source and captions when media changes.
5. Update the company document manifest and redaction record when documents change.
6. Update team profile and message approvals when team content changes.
7. Update page guides, SEO metadata, sitemap and internal search index when routes/content change.
8. Update changelog and run relevant tests.
9. Report local/preview/deployed status truthfully.

## 5. Security and privacy

Never publish passwords, API keys, analytics secrets, private verification tokens, personal IDs, bank records or unredacted confidential company documents. Record environment variable names only, never values. Do not store raw consent forms or sensitive student records in public documentation.

## 6. Final handover gate

Confirm every public route is documented; each service and university has a tested contextual WhatsApp link; country-wise official university links are recorded; company documents are approved and redacted; requested video stories/reviews have consent and captions; favicon, sitemap/robots/optional llms files are accurate; Search Console/GA4 status is stated; and setup/build/test/deployment instructions match the actual project.
