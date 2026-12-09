# Website Quality Assurance and Release Checklist

## 1. QA principles

A build that compiles is not necessarily a working website. A screenshot does not prove that a route, filter, WhatsApp link, embed or document download works. Report PASS, FAIL and NOT RUN truthfully.

## 2. Routes and content

- [ ] All approved routes load directly and refresh correctly.
- [ ] No separate /contact route exists unless explicitly requested.
- [ ] Every public page has unique title, description, H1 and useful content.
- [ ] No placeholders, fake claims, invented reviews, results, credentials or partnerships.
- [ ] About-page team image cards use approved portraits/names/titles.
- [ ] Team page messages are approved by the people they are attributed to.
- [ ] Unknown routes and missing records return a real 404 where supported.

## 3. Service, university and WhatsApp actions

- [ ] Each service item has a contextual WhatsApp CTA naming that service.
- [ ] Each university item has a contextual WhatsApp CTA naming institution and country.
- [ ] Every listed university has a separate verified official website link.
- [ ] Country filters and country-specific university routes return the correct items.
- [ ] WhatsApp opens the correct account with URL-encoded draft text.
- [ ] Visitor knows they must press Send; click is not described as a sent enquiry.
- [ ] Email, phone, maps and social alternatives work.
- [ ] No enquiry/contact/application forms or fake submit states exist.

## 4. Stories, reviews and business documents

- [ ] Stories/reviews are present only when requested and consented.
- [ ] Video uses a 9:16 layout, valid allowed platform embed/source, poster and controls.
- [ ] Captions/transcript and source attribution are available.
- [ ] No autoplay or auto-rotation; videos work on mobile/desktop.
- [ ] Company Documents page contains only authentic client-approved files.
- [ ] Issuer, legal entity, scope, status/dates, permission and redactions are checked.
- [ ] No private IDs, bank records, personal signatures or unredacted originals are exposed.

## 5. Responsive and accessibility

Test 280px, 320px, 360px, 390px, 430px, 768px, 1024px, 1280px, 1440px and 1920px+ where possible. Also test short heights, landscape, zoom and safe areas.

- [ ] No horizontal overflow, clipped text or controls.
- [ ] Keyboard navigation, focus, landmarks and headings work.
- [ ] Touch targets and mobile menus work.
- [ ] Contrast, image alt text and accessible names are appropriate.
- [ ] Video captions/transcripts are available.
- [ ] Reduced-motion mode remains usable.
- [ ] Fixed/floating CTAs do not cover content or mobile keyboards.

## 6. SEO, AEO/GEO and analytics

- [ ] Unique metadata, canonical and robots policy for each public route.
- [ ] Favicon files exist and render on browser tabs.
- [ ] Open Graph/social previews and eligible structured data validate.
- [ ] Internal search works and excludes draft/private/admin content.
- [ ] sitemap.xml contains canonical, public, indexable URLs only.
- [ ] robots.txt policy is intentional and references the sitemap.
- [ ] Optional llms.txt contains only approved public routes and is not described as a ranking factor.
- [ ] Search Console property/access and sitemap submission status are reported.
- [ ] GA4 property, web stream, Measurement ID and consent status are reported.
- [ ] Analytics does not receive WhatsApp message text or sensitive/personal data.
- [ ] WhatsApp click event is not described as a confirmed send.

## 7. Visual, technical and performance checks

- [ ] Exact approved colour tokens and fonts are used.
- [ ] Original logo and separate favicon are approved.
- [ ] Images/documents are correctly sized and optimized; below-fold media is lazy loaded.
- [ ] No broken requests, unnecessary scripts or console errors.
- [ ] Production build and existing relevant regression tests run.
- [ ] No critical regression coverage was removed without evidence.
- [ ] Secrets and private source documents are not committed.

## 8. Final report

Include release revision/date/environment, routes and viewports checked, PASS, FAIL, NOT RUN, known limitations, approvals still required and READY/NOT READY recommendation. A screenshot is visual evidence, not proof of successful interaction.

Do not recommend release with wrong brand assets/contact links, invalid institution URLs, unapproved claims, missing document redactions, fake reviews, broken WhatsApp, unresolved 404/SEO/security problems or untested critical functionality.
