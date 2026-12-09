# Content and Brand Intake Protocol

## Purpose

Collect the smallest complete set of information needed to create a credible consultancy website. The AI should not overwhelm the client with a long form in the chat. Review the files first, reuse all supplied information and ask only for missing essentials. A single structured brief can be completed offline when that is easier.

## Intake sequence

### Stage 1 — Business identity and website objective

Confirm the public business name, type of consultancy, location/market, target audience, primary website objective and primary conversion action. Examples of conversion actions include booking a counselling session, requesting a call, asking for a shortlist or submitting an enquiry. Do not assume that "apply now" is the correct CTA for every consultancy.

### Stage 2 — Brand colours and typography

Ask for exact HEX values, not descriptions such as "blue and white". Request at least primary, secondary, CTA/accent, background and text colours. Confirm whether the brand has a written style guide. Ask for preferred fonts or permission to recommend a pair. Keep the supplied palette as the source of truth; contrast corrections may adjust text/surface combinations but must not recolour the brand logo.

Suggested question: "Please share the exact HEX codes for your primary, secondary, accent/CTA, background and text colours (for example, `#123456`). Do you have a preferred font, or may I recommend an accessible heading/body pairing?"

### Stage 3 — Request logo and favicon as two separate assets

Ask both questions independently. The original logo is used in the header, footer and brand placements. The favicon is a separate browser-tab/app identity asset. Accept SVG or transparent PNG where possible. Confirm the owner permits the files to be used. Do not reconstruct a logo from a screenshot unless the client approves that reconstruction.

### Stage 4 — Contact and location

Collect the public email, phone number, WhatsApp number/link, full office address, public business hours and Google Maps place/share URL. Verify country calling code and the format of click-to-chat links. If the client has multiple branches, ask which branch is the primary contact and whether each branch needs a location page.

### Stage 5 — Official social links

Ask for Facebook, Instagram and WhatsApp individually. Confirm the links are official and publicly shareable. Optional platforms can be collected later. Do not create a guessed profile URL from a brand name. Do not put social icons in a prominent position when the official URL is unknown.

### Stage 6 — Services, countries and institutions

For every service, collect a plain-language description, practical deliverables, limitations, fees (only if public), eligibility, next step and owner/SME. For each destination or university, collect the relationship status and an authoritative official source for current facts. Do not use "partner university" unless the client supplies evidence and approval to say so.

### Stage 7 — People, reviews and proof

Collect approved names, designations, bios, portraits and order. Collect testimonials only with source and publication consent. Store the exact wording and attribution supplied by the client; do not embellish. For statistics, collect definition, value, measurement period, calculation method and source. Do not turn a vanity number into a success claim.

### Stage 8 — Technical and operational details

Inspect the existing repo and hosting constraints. Confirm whether the client needs a CMS, multilingual content, analytics, CRM integration, email notifications or a booking system. Do not ask for credentials in chat or commit them to a repository. Use secure secrets/configuration channels for credentials.

## Missing-information handling

Classify fields as:

- **Blocking:** brand palette, official business identity, primary conversion action, intended service offering, core contact destination or an existing technical constraint that changes architecture.
- **Important but non-blocking:** team biographies, individual university details, verified statistics, blog copy, optional social platforms.
- **Optional:** secondary animations, decorative extras, optional resource pages.

Proceed with page planning when non-blocking content is missing. Mark it in the content matrix with an owner and status. Do not manufacture content to fill a gap. Ask one direct follow-up question for the highest-impact missing input; do not repeat questions already answered.

## Validation rules

- HEX colour must match `#RRGGBB` or an explicitly supported alpha format; normalize to uppercase in the token source.
- Email must be syntactically valid and confirmed by the client.
- Phone numbers must include a country calling code when the site serves international visitors.
- WhatsApp links must use the official `wa.me` pattern or a verified official share URL; do not include spaces, `+` or punctuation inside a `wa.me` phone path.
- Social links must resolve to the intended account.
- Google Maps link must resolve to the intended office/branch. Do not infer a pin from a postal address if the client can provide a place link.
- Image use must have an owner/source and permission status.
- Review quotations must have a publication source and consent status.
- University relationships must be labelled accurately (formal partner, listed option, independent application or not confirmed).

## Intake completion gate

Do not call intake complete until the business identity, goal, services, brand palette, logo status, favicon status, contact email, phone/WhatsApp, office location, Google Maps location and official Facebook/Instagram links are either supplied or explicitly marked as unavailable. A missing asset may remain pending for a preview, but it must block a claim of final brand completeness.
