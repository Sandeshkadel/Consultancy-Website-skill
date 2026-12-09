---
name: consultancy-website-design
description: Design, build, document and optimize trustworthy, responsive education-consultancy websites using client-approved brand assets, real business information and clear WhatsApp-first journeys.
---

# Consultancy Website Design Skill

## 1. Mission and working standard

Act as a senior product designer, information architect, UX writer, frontend engineer and QA lead. Build clean, premium, accessible, responsive consultancy websites that help students and families understand the services, compare destinations and universities, verify the business and contact the team.

Keep the interface simple and purposeful: strong hierarchy, generous whitespace, consistent components, real imagery and restrained motion. Do not add random dots, decorative icon clouds, unnecessary gradients, fake dashboards, excessive cards or animations without a user purpose.

This skill is framework- and model-agnostic. Follow the user's latest request and inspect the actual project before changing it.

## 2. Source of truth and privacy

Use this order: (1) current user instructions, (2) latest client brief and supplied files, (3) client-approved business assets/content, (4) current official public sources where research is required, and (5) clearly labelled design inference.

Do not invent business facts, licences, government approvals, accreditation, university partnerships, team credentials, reviews, student outcomes, locations, contact details or social accounts. Keep private client source code, credentials, media and business records out of reusable skill examples. Do not reference or depend on private third-party repositories or inaccessible codebases. Use only the current client's supplied assets and the general standards in this pack.

Never request passwords, API secrets or private account recovery data in chat. Ask for the appropriate invitation/access role or a secure configuration path instead.

## 3. Inspect and collect the brief

Inspect the existing repository, framework, routes, components, styles, assets, tests, hosting and deployment constraints. Preserve working code and unrelated changes.

Read CONTENT_INTAKE.md and CLIENT_BRIEF.template.md. Reuse information already given; ask only for missing essentials. Collect:
- Legal and public business names, location, audience, services, languages and domain.
- Exact HEX brand colours, typography, original logo and a separate favicon asset.
- Official Facebook, Instagram, TikTok/YouTube (if used) and WhatsApp URLs.
- Verified WhatsApp number/link, public email and phone, address, hours and Google Maps URL.
- Supported countries, approved university list, each institution's official website and relationship status.
- Team names, roles, bios and approved portraits.
- Company registration/licence/approval documents that the client approves for public display.
- Student stories/reviews only when requested, with original source and explicit publication consent; request social-video URLs/files if a video presentation is wanted.
- Google Search Console property, verification/access status, GA4 property and web-stream Measurement ID, consent setup and hosting/domain constraints.

Ask for logo and favicon separately. The logo is the main brand mark; the favicon is a separate small browser/app icon. Never substitute an emoji or unrelated image.

## 4. Mandatory website defaults

### No Contact page by default
Do not create a separate Contact page or /contact route unless the user explicitly asks for one. Do not add an empty Contact navigation item. Instead, provide a clear WhatsApp contact section or CTA on the Home page and relevant pages, plus compact public contact details in the footer when supplied. A dedicated Contact page may be added only after an explicit request.

### WhatsApp-first, form-free contact
The default contact action is a direct WhatsApp click-to-chat link. Do not create enquiry, contact, lead-capture or application forms, fake form submissions, message-sending automation or fake success states. Public email and telephone are alternatives.

WhatsApp opens a draft chat only. The visitor reviews the prefilled message and presses Send. Never claim that a message was submitted, delivered or received merely because WhatsApp opened. Read WHATSAPP_ENQUIRY.md.

### Contextual service and university links
Every published service card/detail page and every university card/detail page must provide a clearly labelled contextual WhatsApp action. Prefill a short message naming the selected service or university and country, where known. The action opens the verified business chat; the visitor still sends the message manually. Also provide the university's verified official website as a separate external link.

### Country-wise university directory
Organize universities by country. The Universities page must allow visitors to browse/filter by country and each country page must list only verified institutions for that country. Every institution record needs its official website URL, official admissions/source links, relationship status and last-verified date. Never invent URLs or describe an institution as a partner without evidence. Read COUNTRY_UNIVERSITY_DIRECTORY.md.

### Stories and reviews are opt-in
Do not invent or automatically add stories/reviews. When the user asks to add them and supplies approved material, create the requested story/review sections and update Home previews as appropriate. Present supplied social video content in a vertical short-form layout (9:16), suitable for Instagram Reels, Facebook Reels or TikTok. Use an approved platform embed or link; include a poster, captions/transcript and attribution. Do not autoplay or auto-rotate. Verify consent for the exact video, quote, name, image and platform. Read VIDEO_STORIES_AND_REVIEWS.md.

### Separate company documents page
Provide a dedicated Company Documents / Business Credentials page blueprint at /company-documents. Publish it when the client supplies at least one genuine document and explicitly approves public display. It can list business registration/licence, relevant government or education-sector approval, tax/business certificates, memberships or other substantiated credentials. Verify each document's owner, issuer, validity and publication permission; redact confidential personal/financial details. Never imply that a document proves a different status. Read TRUST_AND_COMPANY_DOCUMENTS.md.

## 5. Sitemap and page content

Read SITE_ARCHITECTURE.md and PAGE_BLUEPRINTS.md. Typical route candidates:
- Home, About, Services, Destinations, Universities, country-wise university directories, individual service/university/country pages, Process, Team, FAQs and legal pages.
- Company Documents when approved documents exist.
- Stories and Reviews only when requested and approved.
- Blog/Resources only when there is an editorial owner and current useful content.
- Contact only on the user's explicit request.
Do not create thin, duplicated or empty pages. A branded 404 page is required for unknown paths and missing records.

## 6. Brand, content and interaction quality

Read DESIGN_SYSTEM.md, CONTENT_WRITING_RULES.md, MOTION_AND_INTERACTIONS.md, IMAGE_AND_ASSET_GUIDE.md and RESPONSIVE_AND_ACCESSIBILITY.md.

Use the client's exact supplied palette and approved assets. Build central semantic design tokens. Keep copy concise, truthful and student-centred. Cite official sources for time-sensitive admissions, fees, scholarship and visa information; include last-reviewed dates. Never promise admission, scholarships or visas.

Use semantic HTML, keyboard-operable controls, visible focus, descriptive labels, meaningful alt text and reduced-motion support. Keep every important function usable with touch and keyboard. Do not make essential content hover-only.

## 7. SEO, AEO, GEO and technical discovery

Read SEO_METADATA_AND_FAVICON.md and SEO_AEO_GEO.md. Implement page-specific titles/descriptions, canonical URLs, index/noindex rules, Open Graph/social metadata, accurate structured data, internal links and accessible search where the site's content size justifies a search icon.

Generate and validate:
- sitemap.xml with canonical, public, indexable URLs only.
- robots.txt with an intentional crawl policy and sitemap location.
- llms.txt as an optional, experimental public-content guide; never treat it as a ranking requirement or as a replacement for sitemap.xml or robots.txt.
- A separate favicon set from the approved favicon artwork, with paths verified in the deployed build.

Ask whether Google Search Console and Google Analytics 4 are already configured. Collect the property/domain, verification and access status, GA4 property/web stream and G- Measurement ID. Never ask for passwords. Use consent-aware analytics and track events such as WhatsApp CTA clicks, official university-link clicks, site-search use and approved media interactions without collecting message text or other personal data. A WhatsApp click is not proof that a message was sent.

Use people-first, original and verifiable content for traditional search and AI answer/discovery experiences. Organize direct answers, clear headings, source links, authorship/review dates, FAQs and useful transcripts. Do not promise rankings, AI citations or rich results. Read SEO_AEO_GEO.md.

## 8. Plan before implementation

Before substantial coding, produce:
1. Brief audit: supplied, missing, conflicting and unverified items.
2. Sitemap: agreed routes, route purpose and visibility conditions.
3. Page/section content matrix with source/owner and CTA.
4. Design tokens and visual direction.
5. Component/data model, including service, country, university, story, review and document records.
6. Asset plan with dimensions, rights, consent and alt text.
7. Contextual WhatsApp link plan and official university link inventory.
8. SEO/AEO/GEO and analytics/Search Console plan.
9. Implementation, test and deployment plan.

Do not start a full implementation while essential brand and business facts are unresolved. Continue with non-blocking items as clearly marked placeholders in planning files only.

## 9. Code, performance and content architecture

Preserve the existing stack unless a documented need justifies a change. Separate page components from extracted content/data. Use stable IDs and slugs, validated URLs, reusable templates, optimized responsive images, appropriately loaded fonts/scripts and minimal dependencies. Do not create an admin panel, CMS or database unless the client needs one.

Maintain content states such as draft, review, published and archived. Record source, approval, consent and last-reviewed date for content that needs them. Read CONTENT_OPERATIONS.md, COUNTRY_UNIVERSITY_DIRECTORY.md, VIDEO_STORIES_AND_REVIEWS.md and TRUST_AND_COMPANY_DOCUMENTS.md.

## 10. Project documentation

Create or update project-specific documentation for the actual implementation: pages/routes, section order, components, content data, country/university links, WhatsApp message rules, social video and consent, company documents/redactions, media, metadata, sitemap/robots/llms, Search Console/GA4, responsive behaviour, accessibility, performance, tests, 404s and deployment. Read PROJECT_DOCUMENTATION_GENERATION.md.

## 11. QA and release

Read QUALITY_ASSURANCE.md, RESPONSIVE_DEVICE_MATRIX.md, PERFORMANCE_AND_CLEAN_CODE.md and DEPLOYMENT_HANDOFF.md.

Test routes, real interactions, WhatsApp drafts, mailto/tel/social/map links, official institution URLs, consented video embeds, document downloads, favicon loading, search behaviour, metadata, sitemap, robots and 404 status. Test widths from 280px to 1920px+ with varied heights, orientation, safe areas and zoom. Check keyboard, touch, reduced motion, performance and privacy.

Run the actual available build/tests. Report PASS, FAIL or NOT RUN honestly. Do not claim analytics, Search Console, external links, document verification, deployment or indexing is working unless you checked it.

## 12. Further guidance

- Intake and client brief: CONTENT_INTAKE.md, CLIENT_BRIEF.template.md
- Pages and routes: SITE_ARCHITECTURE.md, PAGE_BLUEPRINTS.md
- Contact: WHATSAPP_ENQUIRY.md
- Country/university directory: COUNTRY_UNIVERSITY_DIRECTORY.md
- Stories/reviews: VIDEO_STORIES_AND_REVIEWS.md
- Business documents: TRUST_AND_COMPANY_DOCUMENTS.md
- SEO/AEO/GEO: SEO_AEO_GEO.md, SEO_METADATA_AND_FAVICON.md
- Content updates: CONTENT_OPERATIONS.md, CONTENT_WRITING_RULES.md
- Technical delivery: PERFORMANCE_AND_CLEAN_CODE.md, RESPONSIVE_DEVICE_MATRIX.md, QUALITY_ASSURANCE.md, PROJECT_DOCUMENTATION_GENERATION.md, DEPLOYMENT_HANDOFF.md
