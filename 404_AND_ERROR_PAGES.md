# 404 and Error Pages

Unknown routes and missing detail records must show a branded Not Found page, not a blank screen, the Home page with a false 200 status or a technical stack trace. Return HTTP 404 when the server/router supports it. Do not redirect every unknown route to Home. Removed routes may redirect only to a relevant replacement; otherwise return 404/410. Exclude error routes from the sitemap.

A useful 404 page contains:
- A small 404 label and one clear H1.
- A short explanation in plain language.
- A primary Home recovery link.
- A secondary Services, Destinations or Universities link.
- A verified WhatsApp action with a neutral draft, plus public email/phone alternatives when supplied.

Do not link to a /contact route unless the user explicitly requested and the route exists. Do not add a form or oversized illustration.

Keep the experience responsive, keyboard accessible and readable with zoom/reduced motion. Distinguish 404 from network errors, unpublished/private content, empty search results, expired records and failed media. Never expose internal paths, secrets or document-storage locations.

Test unknown URLs, missing service/country/university/story/article IDs, correct HTTP status, recovery links, WhatsApp draft, non-indexable metadata and responsive layouts.
