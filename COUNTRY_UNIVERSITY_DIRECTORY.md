# Country-Wise University Directory Standard

## 1. Purpose

Make it easy to explore institutions by country while directing students to the correct official university information and a relevant WhatsApp discussion with the consultancy.

## 2. Required experience

- Universities overview with country filters or country groups.
- A country-specific university listing for every country in the approved destination list.
- Each university item links to its official website and, where implemented, its own detail page.
- Each item has a contextual “Ask about this university” WhatsApp CTA.
- Country and institution names remain consistent across Home, Destinations and Universities.

Suggested routes: /universities, /universities/country/[country-slug], /universities/[university-slug]. A country detail route may also include its matching university list.

## 3. University record

Store at least:
- Stable ID and URL slug.
- Official institution name and country; city only when confirmed.
- Official website URL.
- Official admissions, programme or international-student source URLs where relevant.
- Approved logo/image source and usage permission, if displayed.
- Relationship label: formal partner (only with evidence), listed institution, independent application support, or not confirmed.
- Supported study areas/levels/intakes only when sourced and maintained.
- Last-verified date, source owner and publication state.
- Contextual WhatsApp message key or template.

Never infer a relationship. A logo or official link does not prove a partnership or agency status.

## 4. Country record

Store country slug, approved display name, supported service scope, official government/study sources, university IDs, useful FAQs, source URLs, last-reviewed date and publication state.

Only list countries the consultancy has approved to serve. Do not create empty country pages.

## 5. Link and data verification

- Verify the official institution domain from an authoritative source, not a guessed search result.
- Prefer official admissions/international-student pages over third-party listing sites.
- Check redirects, HTTPS, typos and destination.
- Keep the official external link separate from consultancy detail route and WhatsApp CTA.
- Record source URL and checked date for requirements, deadlines, fees and scholarships.
- Recheck time-sensitive claims before publication and on the agreed review cycle.
- If a destination URL cannot be verified, mark it pending; do not publish a guessed link.

## 6. WhatsApp behaviour

A university CTA opens the verified business WhatsApp account with a short message naming the exact institution and country. For example: “Hello [Business Name], I would like to discuss [Official University Name] in [Country]. Could you please share the available guidance and next steps?”

The visitor must review and press Send. Do not send automatically or collect sensitive student data in URL parameters.

## 7. Search, filtering and accessibility

Support country selection, text search and useful filters only when dataset size justifies them. Search names and approved synonyms; do not match hidden/unpublished records. Make controls keyboard accessible, labelled and usable on mobile. Provide clear empty, loading and error states. Keep country headings visible if JavaScript filtering fails.

## 8. Content operations

When an institution is added/edited/archived, update the canonical data record, country directory, relevant country page, Home preview if used, links, metadata, sitemap and documentation. Validate the official link and WhatsApp prefill. Log source, last verification and changes.

## 9. QA

Test country filters, direct route loading, university official links, contextual WhatsApp drafts, mobile layout, no-results states, unpublished record handling, canonical metadata and sitemap inclusion/exclusion.
