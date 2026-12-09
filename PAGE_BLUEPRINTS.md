# Page-by-Page Content and Layout Blueprints

This document specifies the purpose, section order, content inputs, design composition and actions for each page. Use only the sections that fit the real business. A page is not complete because its headings exist; each section needs meaningful approved content.

## 1. Shared site shell

### Header / navigation

**Purpose:** Help visitors understand where they are and reach the main pages or the consultation action.

**Required content:** approved logo, public brand name if not legible in the logo, navigation labels, primary CTA and mobile menu label.

**Layout:** compact horizontal header; logo on the left; short primary navigation; primary CTA on the right. Keep sticky behaviour only if it improves navigation and does not consume too much mobile space. Use a subtle border or shadow after scroll, not a permanent heavy glass layer.

**Behaviour:** logo returns home; current route has an accessible active state; mobile drawer opens/closes; Escape closes it; focus stays inside while modal drawer is open; background scroll is locked only while needed.

### Footer

**Purpose:** Provide a consistent final contact point and secondary navigation.

**Required content:** logo/brand, one-sentence summary, useful page links, service/destination links, public email, phone/WhatsApp, address, hours, official social links and legal links.

**Layout:** two to four clear groups depending on screen width. On small screens use a single column or concise accordions only when useful. Keep the contact details visible, not buried behind a menu.

---

## 2. Home page (`/`)

**Purpose:** Explain the offer, establish credible trust and move a visitor to one useful next step.

### Recommended section order

1. **Hero:** clear benefit-led H1, supporting paragraph, primary CTA and one secondary link. Pair with one meaningful photo or composed visual. The image must support the story rather than obscure the message.
2. **Trust strip:** approved proof points, certifications, service coverage or concise reassurance. Every number and credential must have a source. If none exist, use a factual operating principle instead of fake metrics.
3. **What we help with:** three to six real service summaries, each with a short description and detail link. Do not turn every service into a complex card.
4. **Destinations / areas served:** a controlled list of countries/regions the company actually serves. Use flags only if accurate and consistent. Use image-led cards or a simple structured grid; don't force a 3D globe onto a site without useful data and performance budget.
5. **How it works:** three to six ordered steps, each with a verb-led title, one sentence and optional practical requirement. The visitor should understand the sequence.
6. **Featured institutions or opportunities:** only if names, logos and relationship labels are verified. Link to official institution sites where appropriate.
7. **Why choose the consultancy:** real differentiators, service standards or transparent commitments. Avoid generic claims such as "best consultancy" without evidence.
8. **Student stories / reviews:** approved real stories, clear attribution and optional source link. If no consented material exists, omit this section or show a neutral explanation of the process.
9. **Team preview:** real names, roles and approved portraits, with a Team page link.
10. **FAQs:** four to eight high-value questions; link to all FAQs.
11. **Final CTA:** direct invitation plus an accurate response expectation only if the business has approved a service timeframe.
12. **Footer.**

### Hero content checklist

- H1: describes the main result or service in plain language.
- Body: says who the consultancy helps, what it does and in which market.
- Primary CTA: one verb/action.
- Secondary CTA: lower commitment (explore services/destinations) when useful.
- Image: real approved photo or licensed/generated illustrative concept that does not impersonate a real student/client.
- Optional proof: only verified and current.

### Home page failure patterns

Do not use a generic heading such as "Your Future Starts Here" without explaining the actual service. Do not show rotating review cards that disappear before users can read them. Do not place five CTAs side by side. Do not make the first screen mostly animation. Do not use fake count-up statistics.

---

## 3. About page (`/about`)

**Purpose:** Explain the consultancy's identity, approach, values, people and local context.

**Recommended sections:**

1. Page hero: H1 plus concise story and approved team/office image.
2. Who we are: public identity, location, audience and scope.
3. Mission / approach: concrete commitments, not generic mission language.
4. How we work: transparency, communication, document handling and realistic planning.
5. What makes the process useful: real capabilities and differentiators.
6. Office / branch context: actual location, hours and map link.
7. Leadership/team preview.
8. CTA to speak with the team.

**Required content:** founding/background story (if approved), business registration or approval information (if published), service scope, office location, approved principles and relevant team details.

**Design:** editorial story layout, a small number of authentic photos, one optional pull-quote if approved, no generic stock-photo collage pretending to be the actual office.

---

## 4. Services overview (`/services`)

**Purpose:** Make the consultancy's deliverables and boundaries obvious.

**Recommended sections:**

1. Intro explaining the service scope.
2. Service categories with clear outcomes and who each service is for.
3. Detailed step or deliverables list.
4. What clients should prepare before the first consultation.
5. What is included / not included, where this prevents misunderstanding.
6. Links to individual service pages (if content justifies them).
7. FAQs related to services.
8. CTA.

**Service item content schema:** name, short description, audience, deliverables, requirements, limitations, optional fee/price and source, related process step, CTA.

Do not represent legal, immigration or regulated advice as a service unless the consultancy is authorised to offer it. Describe document guidance accurately and use appropriate disclaimers.

---

## 5. Individual service page (`/services/[slug]`)

**Purpose:** Answer exactly what a visitor gets from one service.

**Sections:** focused intro; who it is for; what the service includes; step-by-step method; documents/information needed; deliverables; exclusions or limitations; realistic next step; relevant FAQs; enquiry CTA.

**Required content:** approved service definition, responsible team/role, expected inputs, outputs and scope boundaries. Never promise an outcome controlled by an institution or government authority.

---

## 6. Destinations overview (`/destinations`)

**Purpose:** Help visitors compare supported countries or regions and discover relevant guidance.

**Sections:** intro explaining how the consultancy assists; country selector/list; short country summaries; important comparison dimensions; links to country detail pages; reminder to verify official rules; CTA.

**Country card fields:** country name, approved artwork/photo/flag, one short factual summary, relevant study level or service scope only when verified, last-reviewed date where facts are time-sensitive, detail link.

**Interaction:** simple filter or selector when there are many countries. A globe or map is an enhancement, not a requirement. Provide a keyboard/touch alternative and a plain list of countries. Do not rely on WebGL or drag gestures as the only route to content.

---

## 7. Country detail page (`/destinations/[country]`)

**Purpose:** Present a useful, maintainable overview of one destination.

**Sections:** country overview; institutions/courses the consultancy can genuinely support; entry and language requirements with official sources and a verification date; intakes and planning timeline; estimated costs only if a reliable source and date exist; documents checklist; application flow; links to official government/institution pages; FAQs; enquiry CTA.

Clearly separate official requirements from general guidance. Visa rules and immigration requirements are time-sensitive; cite authoritative government sources and display a last-verified date. Never provide guaranteed outcomes.

---

## 8. Universities / institutions directory (`/universities`)

**Purpose:** Help visitors find institutions relevant to their plans.

**Intro:** explain how the directory is curated and what the consultancy relationship is with the listed institutions.

**Directory:** searchable/filterable list only when the dataset is large enough. Filters may include country, study level, subject and intake if verified. Use clear empty, loading and error states.

**Institution card:** institution name, country/location, approved logo or image, one-sentence factual description, relationship label and detail link. Never imply formal partnership by using a partner badge without documentary approval.

**Data:** institution name, country, city, official website, logo licence/source, programmes/levels, official entry-source URLs, relationship status, last verified date.

---

## 9. Institution detail (`/universities/[slug]`)

**Purpose:** Summarize the approved information and help the visitor take the next step.

**Sections:** overview; location; official website link; study areas/programmes (official source); entry requirements (official source/date); application milestones; consultancy support available; related destination/service; CTA.

Do not scrape or duplicate the institution's entire website. Avoid unverified rankings, fees, scholarship details and claims of representation.

---

## 10. Process (`/process`)

**Purpose:** Reduce uncertainty by explaining the full customer journey.

**Recommended steps:** initial conversation; profile/goal review; destination/course comparison; document preparation; application coordination; offer/next-step review; pre-departure/orientation if offered. Change step names to match the client's real workflow.

Each step needs: action title, what the client does, what the consultancy does, any required document and the next milestone. Use a numbered timeline with meaningful progress. Preserve all steps on mobile; do not hide them behind scroll animation.

---

## 11. Student success stories / case studies (`/stories`)

**Purpose:** Show authentic experiences and context, not promise the same result to everyone.

**Story fields:** approved first/full name or pseudonym; consent status; country/institution; programme; publication date; starting challenge; support provided; outcome as approved; image permission; source/record; disclaimer that outcomes vary.

**Layout:** narrative article with a real portrait only if the student approved it. Keep the story readable and avoid dramatic marketing overlays. Do not publish passport, application number, financial or other sensitive personal information.

If no stories are approved, omit this page until content is available.

---

## 12. Reviews (`/reviews`)

**Purpose:** Present genuine customer feedback in an attributable and fair way.

**Required fields:** exact review text, person attribution level approved, date or source reference, platform link, permission status and any edits approved by the reviewer.

**Layout:** static quotations or a controlled list. Do not auto-rotate. Include a clear source link where possible. Ratings and review counts must match the public source and date. Do not fabricate names, stars, outcomes or aggregate scores.

---

## 13. Team (`/team`)

**Purpose:** Put real people and responsibilities behind the service.

**Sections:** team introduction; leadership; counsellors/advisers; language or admissions specialists; support staff only where relevant; CTA.

**Profile fields:** approved display name, exact designation, concise biography, responsibilities, relevant qualification/experience with evidence, approved portrait and optional professional links.

**Design:** consistent image framing and card hierarchy. Keep roles legible. Do not invent credentials, years of experience or team members. Use labelled generic illustration only when the client approves a placeholder.

---

## 14. Resources / News / Blog (`/resources`)

**Purpose:** Answer recurring questions and help visitors make informed decisions.

**Sections:** resource listing, category/tag filters if useful, date and author/source, concise summary, article detail, related links and updated/last-verified date for time-sensitive content.

Every article needs an editorial owner and source review. For official guidance, link to the primary source. Do not publish AI-generated legal/visa/admission claims without verification. Stale news should be updated, archived or clearly labelled.

---

## 15. FAQs (`/faqs`)

**Purpose:** Answer common practical questions and reduce repetitive enquiries.

**Categories:** counselling; services; destinations; institutions; documents; fees; appointments; communication; privacy.

Each answer must be approved, concise and specific. If a question depends on a student's circumstances, say what information is needed and route to a consultation. Accordion controls need keyboard support, proper buttons, `aria-expanded` and visible focus. The answer must remain readable at all screen sizes.

---

## 16. Contact (`/contact`)

**Purpose:** Give visitors multiple clear ways to reach the actual business.

**Sections:** direct contact summary; enquiry form; office location/map; business hours; official social links; response expectation if approved; privacy note.

**Required fields:** public email, phone, WhatsApp URL/number, office address, Google Maps link/place, hours, form delivery endpoint and social URLs. Confirm each one with the client.

**Map:** show a responsive embed only from the client-provided place/location. Also provide a normal accessible link to open the map in a new tab. Do not force users to interact with an embedded map to get the address.

**Form fields:** name; email or phone; preferred contact method; service/destination interest (if relevant); message; consent acknowledgement when legally required. Keep fields minimal. Include a privacy statement and clear success/error states.

---

## 17. Consultation / Enquiry (`/consultation` or `/apply`)

**Purpose:** Convert interest into a useful, structured conversation.

**Recommended fields:** name; phone or email; preferred destination/service; highest completed education or other context only when relevant; preferred contact method; message; consent.

Do not collect passport numbers, financial documents or other sensitive data in a general public form. Explain how submitted information will be used. Confirm the receiving system before launch. Test validation and successful delivery with a safe test record. If a frontend-only form only prepares a WhatsApp message, state this honestly and give the user a final confirmation action.

---

## 18. Privacy and terms pages

Use client-approved legal text or obtain qualified local legal review. Do not generate jurisdiction-specific legal assurances. At minimum, document data types collected, purposes, processors, retention, contact route, cookies/analytics and user rights where applicable. Do not promise compliance with a law without confirming the actual practices and jurisdictions.

---

## 19. Page sign-off checklist

Every page must have: unique title, one H1, clear intro, useful section order, approved copy, relevant media with alt text, one primary next step, working related links, responsive layout, accessible interaction states and accurate metadata. Any missing item must be recorded as an explicit exception before launch.
