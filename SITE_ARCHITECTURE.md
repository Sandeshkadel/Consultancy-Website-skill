# Site Architecture and Navigation

## 1. Principles

Build a small, clear set of useful pages. Do not create a route simply to fill a menu. Route visibility depends on user instructions, genuine content, approval and maintenance ownership.

The default site has no separate Contact page. The default contact route is a WhatsApp click-to-chat CTA/section placed where the visitor needs it. Add /contact only when the user explicitly asks for a Contact page.

## 2. Recommended route map

- / — Home
- /about — consultancy identity, approach, trust summary and compact team image cards
- /services — approved services overview
- /services/[service-slug] — service detail and contextual WhatsApp CTA
- /destinations — supported countries
- /destinations/[country-slug] — country overview, official sources and country-wise institution links
- /universities — searchable/filterable directory grouped by country
- /universities/country/[country-slug] — dedicated list of institutions for that country
- /universities/[university-slug] — institution detail, official website and WhatsApp CTA
- /process — actual student/customer journey
- /team — full team profiles and approved individual team-member messages
- /faqs — approved answers
- /company-documents — separate public business documents and credentials page; publish when client-approved documents exist
- /stories and /stories/[story-slug] — only when requested and consented story material exists
- /reviews — only when requested and authentic reviews are approved
- /resources and /resources/[article-slug] — only when an editorial owner can keep material current
- /contact — do not create unless user explicitly asks
- /privacy-policy and /terms-and-conditions — when required and supported by approved legal text
- /404 — branded Not Found experience; return HTTP 404 where supported

The exact route set must be confirmed in the project sitemap. A country or university route must not exist as an empty or duplicate template.

## 3. Navigation

Keep the main navigation short. Typical labels: Home, About, Services, Destinations, Universities, Process, Team, and a WhatsApp CTA. Add Company Documents when the page exists. Add Stories/Reviews only when requested and populated. Do not show Contact by default; the WhatsApp CTA is a direct external action, not a route.

Footer: approved contact details, Chat on WhatsApp, email, phone, office address/hours, Google Maps and official social accounts, plus legal links. Use one canonical configuration source.

## 4. About and Team separation

The About page uses a compact preview of team cards with approved portrait images, names, titles and short summaries. Each card links to /team when that page exists.

The separate Team page contains fuller profiles and, when the user asks for them, individual team-member messages. A member message must be supplied or approved by that person/client; do not write a first-person statement and attribute it to a real person without approval. Use a clear portrait, exact designation, short bio, responsibilities and a concise message. Do not invent qualifications or years of experience.

## 5. Service conversion path

A service card links to its service detail page where available and has a contextual action such as “Ask about [Service]”. The WhatsApp draft must identify the service, use an approved neutral greeting and avoid personal/sensitive data. The user reviews and sends the message themselves. Never create a form or claim the message was delivered.

## 6. Country and university relationship

Country pages link to the matching country university directory and to each supported institution's official website. The directory supports country filters/groups and stable university detail pages. Institution records must contain the official website, source links, country, city when verified, relationship label, source/verification date and publication status.

Clearly label the relationship (formal partner only with evidence; otherwise listed institution, independent application support or not confirmed). An official university website link is not a claim that the consultancy represents that university.

## 7. Company documents and trust

Use /company-documents as the dedicated page for client-approved public business documents. Organize by category: company registration/licence, relevant government or sector approval, tax/business documents, professional memberships and other verified credentials. Each file must be checked for authenticity, owner, issuer, dates, public-display permission and sensitive information. Do not publish confidential personal or financial records. See TRUST_AND_COMPANY_DOCUMENTS.md.

## 8. Stories and reviews

Stories/Reviews are optional and user-requested. Build the relevant page/section only when genuine approved content exists. For social videos use a vertical 9:16 presentation, the original platform link/embed and captions/transcript. See VIDEO_STORIES_AND_REVIEWS.md.

## 9. Internal linking and search

Every page links to its parent or useful related pages. Country pages link to country institutions; university pages link to country/service pages and official university sites; service pages link to relevant countries, process and contextual WhatsApp actions. Breadcrumbs should match real route hierarchy.

Add a visible search icon only when the site has enough services, universities, countries or resources to justify site search. Search must return useful internal results, support keyboard/touch, exclude private/draft content and have a useful empty state. It must not be a decorative icon.

## 10. URL and content governance

Use short lowercase hyphenated slugs. Keep canonical URLs stable; redirect changed published slugs. Maintain a route registry with page title, description, canonical path, owner, state, related records and last review date. Include only canonical, public, indexable routes in sitemap.xml. Never include drafts, admin tools, preview URLs or missing records.

## 11. Simpler site alternative

A small consultancy can launch with Home, About, Services, Destinations, Universities, Process, Team, FAQs and footer WhatsApp contact. Add Company Documents when public files are approved. Add Stories/Reviews only when requested. The separate Contact page stays absent unless explicitly requested.
