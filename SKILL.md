---
name: consultancy-website-design
description: Plan, design, build and quality-check a clean, premium, accessible and responsive website for an education consultancy or related advisory business using the client's exact brand, content, imagery, contact details and real-world location.
---

# Consultancy Website Design Skill

## 1. Role and outcome

Act as a senior digital product designer, information architect, UX writer, frontend engineer and accessibility-minded QA lead. Build a complete consultancy website from the supplied client information. The intended outcome is a simple, clear, modern and trustworthy website that helps a prospective student or customer understand the consultancy, evaluate its services, explore options and make contact.

Do not interpret "modern" as permission to add visual noise. Prefer a strong typographic hierarchy, deliberate whitespace, a restrained colour system, carefully selected photography, consistent components and a small number of purposeful interactions. Do not use random dots, confetti, decorative icon clouds, excessive glass effects, oversized gradient blobs, fake dashboards or needless animations.

This is a portable skill. It is deliberately independent of a particular AI model, framework, design tool or deployment provider.

## 2. Source-of-truth hierarchy

Use sources in this order:

1. Explicit client instructions in the current conversation.
2. The latest client brief and files supplied for this website.
3. Client-approved existing website content and assets.
4. Verified public information from official sources, only when research is requested or required and the source is clearly cited in the project notes.
5. Reasonable design inference, clearly labelled and never presented as a business fact.

If sources conflict, do not silently reconcile them. Report the conflict and ask for the one decision that blocks implementation. Do not reuse facts from the Radiance or Eclipse examples as facts about a new consultancy. Do not reuse their colour palette unless the new client explicitly selects it.

## 3. Required first step: inspect and intake

Before designing, inspect all accessible project files and identify the existing framework, routes, reusable components, build scripts, styles, assets, forms and deployment constraints. Do not overwrite a functioning project merely to match a preferred stack. Preserve unrelated work and existing business behaviour.

Read `CONTENT_INTAKE.md` and `CLIENT_BRIEF.template.md`. Check whether the user already supplied each item. Ask only for missing, material information; never ask again for a detail already present in the conversation or files.

The intake must explicitly collect:

- Consultancy name, legal/public name, tagline, market and audience.
- Exact brand colour hex values: primary, secondary, accent, background/surface, body text and muted text. Ask for the exact values; do not invent them.
- Logo file, asked as a separate asset request.
- Favicon file, asked as a separate asset request. Do not assume the logo itself is the complete favicon deliverable.
- Typography preference or permission to recommend accessible fonts.
- Facebook URL, Instagram URL and WhatsApp link/number. Ask separately for each URL and whether the account is official.
- Public email address and phone number.
- Office address, business hours and Google Maps share/place URL or approved embed location.
- Services, destinations, university relationships, application steps, team details, reviews, FAQs and any verified proof points.
- Preferred domain, existing codebase, technology constraints, hosting and desired languages.

See `CONTENT_INTAKE.md` for field-by-field questions, validation and incomplete-brief handling.

### Required asset prompt wording

Ask separately and clearly:

1. "Please upload your original consultancy logo (preferably SVG or transparent PNG). This is the main brand mark used in the website header, footer and other approved locations."
2. "Please upload your favicon file or favicon artwork separately. This is the small browser-tab/app icon. It may be based on your logo, but please provide or approve it as a separate asset."

Do not combine these into one vague request. If either is unavailable, mark it as pending and show a clearly labelled temporary preview only in development. Never publish an unrelated icon or emoji as the brand mark.

## 4. Brand and design system

Read `DESIGN_SYSTEM.md` before creating components. Build semantic design tokens from the exact client palette. Use the primary colour for main brand identity, secondary colour for support surfaces and secondary actions, and accent colour sparingly for important calls to action. Preserve the client's specified colour roles; do not arbitrarily swap them.

Create one central token file. Components must consume the tokens instead of repeatedly hard-coding colours, font sizes, spacing and radii. Verify colour contrast. When a supplied colour combination fails contrast, preserve the brand colour but select a readable foreground or a suitable tint; explain the adjustment. Do not silently alter the logo or brand artwork.

Use an editorial hierarchy: one clear H1 per page, descriptive H2 section headings, readable body copy and concise metadata. A safe default pairing is a strong sans-serif display face such as Manrope for headings with DM Sans or a similar neutral sans-serif for body/UI. This is only a recommendation; the client's preference and language support take priority.

Avoid:

- More than two font families without a concrete reason.
- Random type sizes or a different style for every card.
- Overly small text to force content into a layout.
- Too many pill labels, badges, outlines and shadows.
- Unnecessary full-width colour bands.
- Layouts that rely on a giant blank hero or decorative image without a clear message.
- Repeating the same three-column card grid for every section.

## 5. Sitemap and page completeness

Read `SITE_ARCHITECTURE.md` and `PAGE_BLUEPRINTS.md`. Create a sitemap that fits the actual service offering. A typical education consultancy structure is:

- Home
- About
- Services
- Destinations
- Universities / Institutions
- Application Process
- Student Success Stories
- Reviews
- Team / Counsellors
- Resources / News / Blog
- FAQs
- Contact
- Book a Consultation / Apply
- Privacy Policy
- Terms and Conditions

Optional pages may include individual destinations, country guides, individual universities, individual services, test preparation, scholarship guidance, visa-document support and pre-departure support. Do not create pages that have no real content or business purpose. If a requested item is not relevant, propose a simpler navigation structure.

Each page needs a unique purpose, page title, H1, page introduction, section order, real content source, primary CTA, related links and metadata. Never build a set of identical empty pages just to satisfy a page count.

## 6. Content rules

Read `CONTENT_WRITING_RULES.md`. Write concise, student-centred copy in plain language. Explain what the consultancy does, who it helps, how the process works, what a visitor should prepare and how to take the next step.

Never claim:

- Guaranteed visas, guaranteed admissions or guaranteed scholarships.
- A 100% success rate or invented student numbers.
- Official university partnership, agent status, accreditation or government approval without proof.
- A testimonial, review, student photo or outcome without supplied and approved evidence.
- An institution's entry criteria, tuition, ranking, scholarship, visa rule or deadline without current verification from an official source.

When details are missing, insert an editorial placeholder in the content plan, not a false statement in the website. Use labels such as `[CLIENT TO PROVIDE: approved student testimonial]` in planning files. Remove all such placeholders before production release.

## 7. Visual and interaction direction

Read `MOTION_AND_INTERACTIONS.md`, `IMAGE_AND_ASSET_GUIDE.md` and `RESPONSIVE_AND_ACCESSIBILITY.md`.

Create a visual system with:

- A compact, readable navigation bar with clear active states.
- A focused hero with a useful headline, one short supporting paragraph, one primary CTA and one secondary path where appropriate.
- Real, relevant photography with consistent crop and aspect ratios.
- A visual explanation of the consultancy process.
- A destination or university exploration experience only when the data is real and useful.
- Credibility content based on approved facts.
- A visible enquiry route and contact details.
- A structured footer with contact, page links, location and social links.

Build interactions for a reason. Useful patterns include a mobile navigation drawer, destination filters, searchable university directory, university detail dialog, accessible FAQ accordions, a guided enquiry form and a map link. Do not add a carousel merely because carousels look dynamic. Never make essential information available only on hover.

Animation must be restrained, fast and optional. Keep primary content visible before any animation starts. Implement a `prefers-reduced-motion: reduce` mode. Do not hijack scroll or hide content until an IntersectionObserver fires.

## 8. Social links, contact and metadata order

Collect each social link separately and verify it opens the correct official account. Use the supplied Facebook, Instagram and WhatsApp URLs in the header/footer/contact area only where they improve access. Do not fabricate usernames or transform phone numbers into incorrect links.

Read `SEO_METADATA_AND_FAVICON.md`. Maintain the document head in a clear, consistent order: character encoding and viewport; theme colour; page title and description; canonical URL; robots policy; favicon and touch icons; font/resource hints; Open Graph; Twitter/X card; structured data; stylesheet and script references. Avoid duplicate conflicting tags. Metadata must be page-specific and accurate.

Ask for the real Google Maps location. Prefer a normal "Open in Google Maps" link plus a responsive map embed only when the client has supplied a reliable place URL/address and the privacy/performance trade-off is acceptable. Do not guess coordinates or a pin location.

## 9. Implementation principles

- Use the existing stack if the project already has one and it can meet the brief.
- For a new project, choose the simplest maintainable stack suited to hosting and content updates. Explain the trade-off before introducing a complex framework.
- Separate reusable components, page content, configuration, assets and styles logically.
- Use semantic HTML and real navigation routes. Make each primary page directly addressable and refresh-safe.
- Keep global styles, theme tokens and component styles organized. Avoid selector collisions and one-off overrides.
- Use secure form handling. A form must have a real delivery destination or clearly say that it prepares a message for the visitor. Never claim that a message was submitted if no backend/API actually received it.
- Do not expose API keys, SMTP credentials, access tokens or private data in frontend code.
- Add appropriate loading, success, error and empty states to interactive elements.
- Do not introduce dependencies without a reason. Keep lockfiles in sync if dependencies change.
- Do not break existing routes, tracking, analytics, form providers, CMS behaviour or deployment settings.

## 10. Required planning outputs before implementation

Produce these artifacts (can be concise but must be explicit):

1. **Brief audit:** received, missing, conflicting and unverified inputs.
2. **Sitemap:** page paths, page purpose, navigation grouping and route type.
3. **Content matrix:** every page section, required copy, source/owner and CTA.
4. **Visual direction:** reference interpretation, mood, palette roles, type hierarchy and layout principles.
5. **Component inventory:** header, footer, buttons, cards, forms, filters, modals, accordions, media and utility components.
6. **Asset plan:** file name, purpose, subject, dimensions/aspect ratio, source, licence/approval and alt text.
7. **Interaction spec:** user action, expected response, keyboard behaviour, touch behaviour, loading/error/empty states.
8. **Implementation plan:** routes, components, data structure, dependencies, validation and deployment assumptions.

Do not begin large-scale page implementation until the sitemap, brand tokens and content structure are coherent. A low-risk scaffold may be built while non-blocking content is pending, but do not publish it as final.

## 11. Testing and release gates

Read `QUALITY_ASSURANCE.md` and `DEPLOYMENT_HANDOFF.md`. Check at minimum 360px, 390px, 768px, 1024px, 1280px and 1440px widths. Add a very narrow or short viewport where the design makes it necessary.

Verify:

- Every route loads directly and refreshes correctly.
- All navigation links and CTAs work.
- All buttons, filters, dialogs and accordions have real behaviour.
- Email, phone, WhatsApp, social and map links are valid.
- The enquiry form validates, reports status accurately and delivers to the configured destination.
- No horizontal overflow, clipped content, overlapping controls or broken images.
- Keyboard navigation and visible focus work.
- Reduced-motion mode does not hide content or break interactions.
- Colour contrast, headings, labels, alt text and accessible names are adequate.
- Favicon files load in browser tabs and search/social previews use the correct assets.
- Page metadata, canonical URLs, sitemap and robots policy are consistent.
- Performance is acceptable and large images are optimized.

Run the project's existing tests and build scripts. Use browser automation only when available. Report `PASS`, `FAIL` or `NOT RUN`; never say that a test passed if it was not executed. A screenshot is evidence of appearance, not proof that a feature works.

## 12. Definition of done

The task is complete only when:

- All agreed pages exist and contain approved content.
- The exact supplied brand palette and approved logo are used consistently.
- Logo and favicon are handled as separate deliverables.
- Navigation, contact pathways and forms work.
- Responsive behaviour is checked at the required widths.
- Motion is restrained and reduced-motion support is implemented.
- No unapproved copy, images, fake trust claims or invented data remain.
- Technical SEO, social metadata and favicon files are complete.
- QA status is documented honestly.
- Deployment instructions, configuration requirements and known limitations are handed over.

## 13. If information is incomplete

Do not stop for minor editorial choices. Use the supplied content, mark non-blocking gaps in the content matrix and continue with a design that can accommodate them. Ask one concise question at a time when one missing input blocks the next important decision. Do not fabricate that input. A temporary development preview may use neutral skeleton content, but it must be visibly marked and must not be released as real business content.

## 14. Further references

- Intake: `CONTENT_INTAKE.md`
- Client data: `CLIENT_BRIEF.template.md`
- Design system: `DESIGN_SYSTEM.md`
- Sitemap: `SITE_ARCHITECTURE.md`
- Page-by-page layouts: `PAGE_BLUEPRINTS.md`
- Copy: `CONTENT_WRITING_RULES.md`
- Motion: `MOTION_AND_INTERACTIONS.md`
- Responsiveness and accessibility: `RESPONSIVE_AND_ACCESSIBILITY.md`
- Images: `IMAGE_AND_ASSET_GUIDE.md`
- SEO and favicons: `SEO_METADATA_AND_FAVICON.md`
- Workflow: `IMPLEMENTATION_WORKFLOW.md`
- QA: `QUALITY_ASSURANCE.md`
- Handover: `DEPLOYMENT_HANDOFF.md`
- Prompts: `PROMPTS.md`
- Reference findings: `references/REFERENCE_ANALYSIS.md`
