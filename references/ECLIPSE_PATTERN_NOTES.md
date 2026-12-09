# Eclipse — Pattern Notes

## Source structure

The inspected default branch contains a single `index.html` of approximately 3.18 MB. It includes embedded base64 artwork, inline styles and JavaScript, Google Fonts, Tailwind CSS CDN and Lucide icon script. It exposes a hash-based app with view containers for Home, About, Team, University and Contact.

This is a useful visual reference but not a modular starter project. A new build should choose a maintainable architecture that suits the real content and hosting.

## Observed brand and presentation

- Brand red: `#CE2A2D`.
- Brand blue: `#1B4D9E`.
- Grey: `#A8AAAC`.
- Black: `#1A1A1A`.
- Display/headings: Manrope.
- Body/UI: DM Sans.
- White glass header with subtle backdrop blur.
- Light hero surface with restrained blue/red radial tints.
- Active navigation uses a small red underline and blue text.
- Primary actions use red; supporting navigation/highlights use blue.

These are Eclipse-specific values, not a default palette for any new client.

## Observed page content pattern

**Home:** illustrated hero, featured universities, approach/story section, consultation experiences, team preview and strong CTA.

**About:** student-first consultancy positioning, mission, transparent standards, global destination focus, services, consultation experiences, team preview and CTA.

**Team:** team/advisory desk listing, role details, contact, university preview and consultation readiness checklist.

**University:** featured university directory, country filters, institution detail dialog and links to official university websites and counselling enquiry.

**Contact:** WhatsApp, Facebook, structured enquiry builder, copy message and send/open WhatsApp action.

## Interaction patterns

- Hash navigation across page views.
- Mobile navigation drawer.
- Search/filterable university list with country chips.
- University detail modal.
- Team detail modal.
- Video/review modal.
- Readiness checklist with a visible progress count.
- Browser-side enquiry message builder with WhatsApp/copy actions.
- Back-to-top button and toast feedback.

Each interaction needs an actual purpose and accessible keyboard/focus behaviour. A local message builder should be described honestly and not misrepresented as server-side message delivery.

## Responsive and motion observations

The CSS includes breakpoints around 1024px, 980px, 640px and 560px, page entrance animation, content reveal variants, a marquee and custom hero animation. It includes a reduced-motion preference rule. The generic skill uses the responsive and motion principles but does not mandate this precise animation set or breakpoints.

## Cautions

Do not reuse hard-coded address, phone number, WhatsApp number, social links, university dataset, images, ratings or wording. Do not embed multi-megabyte images as base64 in the final app. Avoid hash-only routes for content-heavy pages unless rendering/indexing is intentionally handled. Use one trusted source for contact data and verify every public URL with the client.
