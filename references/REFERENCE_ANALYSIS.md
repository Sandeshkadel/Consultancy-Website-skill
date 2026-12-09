# Reference Analysis — Radiance, Eclipse and the Supplied Walkthrough

## 1. Purpose and evidence boundary

This reference note records design and engineering patterns observed in the two GitHub repositories and the uploaded 3:07 walkthrough. It is not a reconstruction of either brand and is not permission to copy source, assets, wording, database records or proprietary visual identity.

**Repositories inspected:**

- `M-I-H-Group/Radiance` — private repository, default branch `main`, accessible for this analysis.
- `M-I-H-Group/Eclipse` — private repository, default branch `main`, accessible for this analysis.
- `Sandeshkadel/Consultancy-Website-skill` — public destination repository, observed empty at the start of this work.

**Walkthrough inspected:** `radiance and eclip webiste video.mp4`, H.264, 1900×970, 30 fps, approximately 187.1 seconds. Representative frames were sampled across the recording and arranged into contact sheets. This provides a visual sequence sample, not a frame-by-frame motion capture.

### Important repository limitations

Radiance's README says the repository is a recovered cPanel deployment snapshot and that the original React/Vite authoring source is absent; the public frontend is represented by an already-built bundle. The repo contains 256 tree entries, including source modules, styles, content data, admin files, deployment support, tests and many images. The review focused on its project instructions, public entry point, design token stylesheet, key public interaction modules, SEO metadata, server entry, schema and representative tests. It did not copy or reproduce every line of the compiled bundle, every admin implementation, every content record or every image file.

Eclipse's default branch contains a single large `index.html` file (approximately 3.18 MB) with embedded image data, inline HTML/CSS/JavaScript and external font, Tailwind and icon-library references. The file was inspected for page structure, content hierarchy, brand tokens, responsive breakpoints, animation rules and primary interactive patterns. It is not a separated source project with a README or reusable component modules.

No private database, user account, secret, production environment value, live form submission or production deployment was accessed. The skill pack is therefore a design and implementation standard, not a claim that the reference sites were fully end-to-end audited in a live production environment.

## 2. Radiance — technical and visual findings

### Repository shape

The inspected public entry point is `index.html`. It loads an application bundle, a destination/university module, content-management scripts, SEO helpers, floating controls, chat styles/scripts and multiple scoped stylesheets. The visible root mount is `#root`; a managed-content mount is also used for server-rendered/managed documents.

The backend entry point is `server.mjs`, with Node.js 22.13+ specified in `package.json` and the README. The README identifies a self-contained Node runtime and warns that cPanel deployment has special filesystem and symlink behaviour. The database schema is in `database/schema.sql`; the live private SQLite database and private runtime data are not in Git. The project contains tests for security, data integrity, SEO, navigation, galleries, university/destination behaviour, content and administration.

The repository is not a clean reusable frontend starter. Its root `AGENTS.md` explicitly protects the current application: preserve existing routes, content, shared shell, integrations and working behaviour; do not recreate the frontend or replace the built bundle for a cosmetic pass. This is a valuable change-management lesson for AI agents.

### Brand and design tokens

The public design tokens are centralized in `assets/public-content.css`. The observed typography uses Manrope for headings and DM Sans for body/UI. The documented palette includes:

- Navy: `#1E2263`
- Royal blue: `#283A91`
- Red brand accent: `#ED1C24`
- CTA red: `#E31E24`
- Darker action red: `#C91520`
- Main text: `#18213A`
- Secondary text: `#475569`
- White surface: `#FFFFFF`
- Muted surface: `#F7F9FC`
- Border: `#E2E8F0`

The documented desktop type scale is 52px hero, 44px H1, 36px H2, 23px H3 and 17px body copy, with mobile values of 36px hero, 34px H1, 28px H2, 21px H3 and 16px body. Other tokens cover content width (1200px), article width (720px), card radius (14px), control radius (10px), 48px control height, card padding, gutters, section spacing and motion values.

These measurements are useful as evidence of a coherent system, not universal rules. The new consultancy must use its own exact palette and real content.

### Public pages and capabilities

The SEO metadata module documents routes and service categories for pages such as Home, About, Apply, Contact, Destinations, Gallery, News, Offers, Reviews, Services and Test Preparation, plus individual service records. The public modules support managed content and several interactions, including:

- destination and university discovery;
- a WebGL destination globe with fallback artwork and destination selection;
- country and university listing/filtering;
- leadership profiles and profile pages;
- news and article rendering;
- gallery albums and responsive image layout;
- TikTok/review media cards;
- enquiry/contact functionality;
- a public offer wheel;
- floating contact/offer controls that reposition around content;
- server-rendered SEO documents for selected content routes.

The useful general pattern is the separation of concerns: destination data and rendering, leadership records, gallery logic, news formatting, SEO policy and floating controls have separate modules. A new website should use similar separation only when its scope justifies it.

### Motion and accessibility findings

The design rules require content-first motion: essential sections and timeline rows remain visible without IntersectionObserver success. They document reduced-motion behaviour, keyboard focus, bounded image sizes, real image aspect ratios, responsive card layouts and browser checks at multiple widths. They explicitly reject shrinking normal reading text, hidden content as a default animation state and fabricated filler to force card heights.

This leads to a high-value rule for the skill: design the static page first; motion must be an enhancement and never a gate to content.

### SEO, testing and operational lessons

The root HTML has multiple favicon declarations, font preconnects, a high-priority hero image preload, a page title, meta description and links to a shared SEO system. The SEO module defines per-route titles and descriptions. Browser audit tests are configured to inspect several routes and viewport widths. The server uses Node built-ins and SQLite and has deployment-specific configuration safeguards.

Reusable lessons:

1. Centralize tokens and page metadata.
2. Use real routes and server-friendly pages for content-rich destinations, articles and profiles.
3. Make images responsive and preserve original artwork where it contains text or document detail.
4. Test actual scroll and interaction states, not only full-page screenshots.
5. Keep admin/backend concerns outside a visual-only change.
6. Never overwrite deployment-owned configuration or private data based on assumptions.
7. Treat a passing unit test as different from visual sign-off or a production deployment.

## 3. Eclipse — technical and visual findings

### Repository shape

The observed default branch has one `index.html` file of approximately 3.18 MB. It includes inline styling and script, embedded base64 image data and external resources for Google Fonts, Tailwind CSS 3.4.17 and Lucide icons. It does not expose a separated React/Vite source tree or project README in the observed branch.

This is compact to preview but demonstrates why a production project benefits from modular assets, local build tooling, clear package/dependency management and a deliberate performance strategy. Large embedded base64 artwork makes source review, caching and maintenance harder.

### Brand and typography

The observed Eclipse brand variables include red `#CE2A2D`, blue `#1B4D9E`, grey `#A8AAAC` and black `#1A1A1A`. Supporting tokens include dark/light red and blue, ink, muted text and border. Typography uses Manrope for display/headings and DM Sans for body/UI.

The global header is a translucent white glass surface with a blur effect. The main hero uses a mostly white surface with restrained radial colour tints and a strong split layout. Navigation uses a short red underline to show hover/active state.

The useful design lesson is the clear red/blue role distinction and a focused, light hero. Glass treatment and gradients should remain optional and should be simplified when they add no value.

### Observed page structure

The one-file page has hash-based navigation and view containers for Home, About, Team, University and Contact. The Home page contains a hero, featured institutions, an approach/story section, consultation experiences, a team preview and CTA. About covers the consultancy approach, mission, transparency standards, destination focus, services, consultation experiences and team preview. The Team/University sections contain advisory-desk categories, university cards, a consultation readiness checklist and contact actions. Contact offers WhatsApp, Facebook, a structured enquiry builder and copy/send actions.

The observed interface uses a concise shared navigation with Home, About Us, Our Team, University and Contact; a WhatsApp action is prominent. The directory has country filter controls and institution detail dialogs. The team and video/review content use modal patterns.

### Motion and responsive patterns

The file includes page entrance, reveal, reveal-left/right and marquee animations, plus custom hero animation names. The CSS includes breakpoints around 1024px, 980px, 640px and 560px and a reduced-motion rule. The header uses a glass surface and the page view changes on route selection.

General lessons:

- Use a small, consistent navigation vocabulary.
- Provide visible, concise actions beside the main hero.
- Keep a university list discoverable through clear filter chips when there is real data.
- Detail dialogs are useful for compact institution/team previews, provided they are accessible.
- A self-checklist can prepare visitors for a consultation, but it must not pretend to be an assessment of eligibility.
- A browser-side enquiry composer may be useful when it clearly tells users to complete the send in WhatsApp; it is not equivalent to a secure backend form.
- Reduced-motion support must be built into the design from the beginning.

### What not to carry over automatically

Do not copy hard-coded contact details, Facebook/WhatsApp accounts, institution lists, ratings, embedded images, university claims or page wording. Do not default a new website to a single giant HTML file, remote Tailwind CDN or hash-only routing. Choose a maintainable implementation suitable for the real hosting environment.

## 4. Walkthrough — visible sequence and design cues

The supplied recording shows a desktop browser viewport around 1900×970. The sampled sequence includes both Radiance and Eclipse views.

### Radiance sequence

- A slim white header with logo, compact navigation, contact action and a strong red consultation CTA.
- A light, split hero: large navy headline, short paragraph, primary red CTA, secondary destination CTA and a layered student/travel visual.
- A trust strip beneath the hero with concise fact/statistic style proof points.
- A horizontal destination/country strip.
- A destination discovery section with an interactive earth/globe visual and a country selector/list.
- A student toolkit area with a budget-related control and official resource/document cards.
- A numbered, six-step style application/journey explanation.
- Student review/story cards.
- About/leadership views with a real-looking people photograph and profile information.
- Destination cards and a country detail visual.
- A test-preparation page with a strong page title and learning interface area.
- A gallery/events listing with a clear heading and image cards.

### Eclipse sequence

The recording transitions to a second consultancy design with an illustrated hero, red/blue branding, a small navigation set, destination navigation, featured university content, team and consultation sections. The code confirms the page has modal previews, filterable university cards and WhatsApp-oriented enquiry interactions.

### Design takeaways from the walkthrough

1. A clear heading and concise paragraph make the first screen useful without extra decorative text.
2. Pair a dominant action with a lower-commitment exploration link.
3. Put country/service discovery close to the hero when it is central to the business.
4. Explain the service with a numbered process so the visitor understands what happens next.
5. Use real people and real student experiences only with proper approval.
6. Make the team and contact path discoverable.
7. Keep repeated cards visually consistent but vary section composition so the page does not become a long wall of identical boxes.
8. The map/globe should have a simpler accessible list alternative.
9. A visible CTA and contact option should remain usable on smaller screens without covering the content.

## 5. Synthesis — patterns adopted by this skill

| Pattern | Adopted rule |
|---|---|
| Strong light hero | Use a focused H1, short intro, one primary and at most one secondary action. |
| Compact navigation | Limit first-level links and keep the main conversion action clear. |
| Central design tokens | Define palette, typography, spacing and radii once. |
| Destination exploration | Use a useful list/filter first; add a map/globe only with real data and fallback. |
| Process explanation | Show ordered, readable steps with all content visible on mobile. |
| Real stories/team | Require factual approval, attribution and image permission. |
| Searchable directory | Use clear filters, accessible details and useful empty states when data size warrants it. |
| Purposeful motion | Keep animation short, non-blocking and reduced-motion aware. |
| Separate SEO metadata | Give every public route accurate title/description/canonical/preview data. |
| Responsive evidence | Capture and inspect multiple widths and interaction states. |
| Scope protection | Preserve existing application behaviour and deployment safety. |

## 6. Patterns deliberately not copied

- Exact Radiance or Eclipse brand colours, logos, names, copy, contact details or imagery.
- Their specific university/country datasets, profile records, reviews or student content.
- The Radiance production server/database/admin implementation.
- The Eclipse single-file/base64 bundle structure.
- A particular framework, component library, CDN or hosting provider.
- A forced globe, carousel, marquee, offer wheel or floating widget on every consultancy site.

## 7. Final note

The purpose of this skill is not to create a clone of either reference. It is to let an AI produce a clean, credible consultancy website from a new client's exact brand and real content while preserving the strongest design and engineering lessons observed in both references.
