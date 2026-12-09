# SEO, AEO and GEO Implementation Standard

## 1. Scope and honest expectations

Use Search Engine Optimization (SEO) for crawlability, relevance and useful search snippets; Answer Engine Optimization (AEO) for clear, attributable answers to real questions; and Generative Engine Optimization (GEO) for content that can be accurately understood and cited by AI-powered discovery experiences.

AEO/GEO are working labels, not a promise of special ranking treatment. There is no guaranteed schema, llms.txt file, keyword pattern or technical trick that forces a search engine or AI system to cite a site. Prioritize useful people-first content, clear technical structure and verifiable facts. Google's current AI-search guidance continues to recommend foundational SEO and original, helpful content:
https://developers.google.com/search/docs/fundamentals/ai-optimization-guide

## 2. Technical SEO baseline

For every public, indexable route:
- Return a successful HTTP status and crawlable main content.
- Use a unique, descriptive title, meta description and canonical URL.
- Use one descriptive H1 and a logical H2/H3 hierarchy.
- Link to the route from relevant pages and provide breadcrumbs where useful.
- Use descriptive internal anchor text and valid official external links.
- Provide responsive mobile-first content, accessible media, secure HTTPS and fast page delivery.
- Set intentional index/follow or noindex rules; noindex drafts, admin/private/duplicate/preview routes as appropriate.
- Add redirects for changed public URLs and return a real 404 for unknown routes.
- Use accurate Open Graph/Twitter metadata and a suitable share image.

Do not keyword-stuff headings, repeat city names unnaturally, create doorway pages for every minor variation or publish near-duplicate country/university pages.

## 3. Internal search and internal linking

Add a search icon in the header when the site has enough pages/data (for example, multiple countries, universities, service details or resources) to make search useful. The icon must open a functional accessible search panel/page. Search public, published content only. Support keyboard, touch, clear/no-result states and descriptive result snippets. Never expose draft, admin or private company data in results.

Build internal topical paths:
- Home → service and country overview.
- Service → related destinations, relevant institution options and process.
- Country → country-wise universities, official sources and supported services.
- University → country page, relevant service and contextual WhatsApp CTA.
- Articles/FAQs → the relevant service/country/university page.
- Company Documents → relevant About/footer context, without using document content as keyword filler.

Keep navigation crawlable with real links. A client-side search feature does not replace normal HTML links or sitemap entries.

## 4. AEO-ready answer content

Write sections that answer a specific visitor question directly:
- What does the service include?
- Which countries does the consultancy support?
- How can a student compare universities?
- Which official source confirms an entry requirement?
- What documents are needed and what must be verified?
- What is the next step to talk to the counsellor?

Start with a concise direct answer, then add necessary context, limitations, steps and source links. Use meaningful headings, short paragraphs, lists/tables only when they improve understanding, and FAQs based on real questions. Add source links and last-verified dates for time-sensitive information.

Use accurate business identity, service scope, team expertise, genuine first-hand experience and approved stories where available. Do not invent authors, reviewers, qualifications, testimonials, awards or statistics.

## 5. GEO and AI discovery readiness

Make important content easy to interpret and attribute:
- Clearly identify the business, location, services, audience and real contact routes.
- Use stable canonical URLs, descriptive page titles and clear section headings.
- Identify a real author/reviewer for editorial guidance where the client provides one.
- Cite official university/government sources and state when information was last checked.
- Add original insights and actual client experience instead of bulk rewriting general web content.
- Provide text transcripts/captions for approved videos so key information is not trapped only in media.
- Keep factual company documents and credential descriptions explicit about issuer, status and scope.
- Maintain consistent business name, public address and phone across approved public pages and business listings.

Do not write text only for an AI crawler, create hidden keyword blocks, add fake FAQs, or mass-generate thin country/university pages. Google warns that scaled generative content without added value may fall under scaled content abuse; AI-assisted copy still needs fact-checking:
https://developers.google.com/search/docs/fundamentals/using-gen-ai-content/

## 6. Structured data

Use JSON-LD only when it accurately describes visible page content and matches current search-engine documentation. Possible types, only where valid, include Organization, EducationalOrganization, LocalBusiness (only when the actual business category qualifies), Person, Article, BreadcrumbList and VideoObject.

- Do not add fake reviews, aggregate ratings or endorsements.
- Do not add FAQPage schema merely to chase rich results; confirm current eligibility and policy first.
- Do not mark an institution as a partner unless this is substantiated.
- Validate markup with appropriate current validators.
- Structured data does not guarantee a rich result, ranking or AI citation.

## 7. Required technical files

### sitemap.xml
Generate a UTF-8 sitemap using absolute canonical URLs for public, indexable routes only. Exclude drafts, duplicates, admin, preview, query-only and error routes. Use accurate lastmod only when the content was materially updated. Split oversized sitemaps as required. A sitemap submission is a discovery hint, not a guarantee of indexing.

Google guidance:
https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap

### robots.txt
Place robots.txt at the public root. Use it for intentional crawler access rules and add the absolute sitemap URL. Never use robots.txt as security or as a reliable deindexing mechanism; use authentication or noindex for content that must not be publicly indexed. Make sure important CSS/JS/resources are not accidentally blocked.

### llms.txt
Optionally publish a concise root-level llms.txt with public site description and links to the most useful canonical pages. Treat this as an emerging, non-guaranteed convention, not an official Google requirement or ranking factor. Do not put private documents, draft links, user information or secrets in it. It does not replace sitemap.xml, robots.txt, semantic HTML or ordinary SEO.

### Favicon and web manifest
Use the separately approved favicon artwork to create the appropriate sizes and formats. Check every referenced file in the production build. Use site.webmanifest only when intended PWA metadata is implemented. See SEO_METADATA_AND_FAVICON.md.

## 8. Google Search Console intake and setup

Ask the client:
- Does a Search Console property already exist?
- What is the exact property (Domain or URL-prefix)?
- Is it verified, and who currently has owner/full/read access?
- Is DNS/domain access available if verification is pending?
- Has sitemap.xml already been submitted? Are there indexing or manual-action issues?

Never ask for the Google password or verification secret in chat. Request an authorized account invitation or a client-assisted DNS/file/meta verification. Domain properties generally use DNS verification; URL-prefix properties support additional methods. Follow the current Google workflow:
https://support.google.com/webmasters/answer/9008080

After permission is granted:
1. Confirm the right production property and canonical host.
2. Verify ownership/access.
3. Inspect robots.txt and sitemap.xml.
4. Submit the sitemap through the Sitemaps report or ensure it is referenced from robots.txt.
5. Inspect priority URLs and review indexing, enhancement and security reports.
6. Record the property, access owner, verification method and last-checked date in private project documentation, not public pages.

Sitemap submission does not guarantee crawling or indexing:
https://support.google.com/webmasters/answer/7451001

## 9. Google Analytics 4 intake and setup

Ask for:
- Existing GA4 property and website web data stream.
- Measurement ID (normally starts with G-).
- Whether Google tag or Google Tag Manager is already installed.
- Who can grant the required property access.
- Whether a privacy/cookie consent mechanism is required and already configured.

Do not ask for passwords, API secrets or export private account data. Do not duplicate an existing tag. Install the official Google tag or GTM setup only after approval and appropriate consent configuration. Google Analytics setup guidance:
https://support.google.com/analytics/answer/14183469

Useful event names can include:
- whatsapp_cta_click (click only, not proof of sent message)
- service_whatsapp_click
- university_whatsapp_click
- official_university_link_click
- site_search
- story_video_play
- company_document_download

Do not send names, phone numbers, WhatsApp message content, passport details, grades, financial information or other personally identifiable/sensitive data as analytics parameters. Do not treat an outbound click as a completed enquiry or conversion unless the business has a separate verified conversion signal.

## 10. Local SEO

Use a consistent, client-approved business name, address, phone, hours and public service area. Link to the real Google Maps place. Ask whether the client has a verified Google Business Profile and whether the profile name/address/categories/hours are current. Never create fake branches, locations or reviews. Do not claim to have changed Google Business Profile unless the change was actually made and verified.

## 11. Validation and reporting

Test:
- Unique title/description/canonical for each indexable route.
- Robots/noindex and direct URL behaviour.
- sitemap.xml syntax, absolute URLs and included/excluded routes.
- robots.txt reachability and sitemap reference.
- Optional llms.txt contains only approved public content.
- Structured data matches visible copy and parses.
- Favicon files exist in production and work in browser tabs.
- Internal search excludes unpublished/private material.
- Search Console property and GA4 status are reported as CONNECTED, NOT CONNECTED, ACCESS NOT PROVIDED or NOT TESTED.
- Consent and privacy requirements are respected.

Never promise first-page rankings, immediate indexing, rich results or AI citations.
