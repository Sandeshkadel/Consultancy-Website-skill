# Design System Specification

## 1. Design intent

The visual experience should feel organised, trustworthy, current and human. A student or family should be able to answer three questions within seconds: What does this consultancy help with? Is the information credible? How do I speak to the team?

Use visual restraint. White or brand-approved neutral space is the default canvas. Use the exact client colours as a semantic system, not as decoration on every object. A single strong focal point is better than a page filled with gradients, dots, floating shapes, pills and cards.

## 2. Brand token contract

Create one token file (`tokens.css`, `theme.css` or the equivalent for the chosen stack). This is the only routine home for palette, typography, spacing, radii, content widths and motion durations. Components should consume semantic aliases.

Required semantic colour roles:

| Token | Role | Source |
|---|---|---|
| `--color-brand-primary` | Primary brand surfaces, active nav, key headings where appropriate | Client exact HEX |
| `--color-brand-secondary` | Secondary brand surfaces, supporting UI | Client exact HEX |
| `--color-brand-accent` | Primary action and high-priority highlights | Client exact HEX |
| `--color-page` | Main page background | Client exact HEX |
| `--color-surface` | Cards, dialogs and elevated surfaces | Client exact HEX |
| `--color-text` | Main body/headline text | Client exact HEX |
| `--color-muted` | Secondary text; validate contrast | Client HEX or approved derived tint |
| `--color-border` | Borders and separators | Client HEX or approved derived tint |
| `--color-on-primary` | Text/icons on primary brand surfaces | Derived for contrast; record decision |
| `--color-on-accent` | Text/icons on CTA surface | Derived for contrast; record decision |
| `--color-success`, `--color-warning`, `--color-danger` | Functional status only | Accessible semantic colours |

Do not invent the palette. If a value is absent, leave a named token unresolved in the planning theme or use a neutral grey prototype clearly marked as temporary. Ask the client. Do not release a site with unresolved brand tokens.

### Example token skeleton

```css
:root {
  /* Replace every placeholder with client-approved values. */
  --color-brand-primary: /* CLIENT_PRIMARY */;
  --color-brand-secondary: /* CLIENT_SECONDARY */;
  --color-brand-accent: /* CLIENT_ACCENT */;
  --color-page: /* CLIENT_PAGE_BACKGROUND */;
  --color-surface: /* CLIENT_SURFACE */;
  --color-text: /* CLIENT_TEXT */;
  --color-muted: /* CLIENT_MUTED_TEXT */;
  --color-border: /* CLIENT_BORDER */;

  --font-heading: "Manrope", system-ui, sans-serif;
  --font-body: "DM Sans", system-ui, sans-serif;
  --content-wide: 1200px;
  --content-reading: 720px;
  --radius-card: 14px;
  --radius-control: 10px;
  --control-height: 48px;
}
```

The font pair is an example, not a client fact. Check font licensing, character coverage and loading behaviour. Use system fallbacks.

## 3. Typography system

Establish a clear type scale and reuse it across every page. The following values are a starting point for a desktop-first editorial consultancy site; adjust modestly after testing the real content and chosen font.

| Role | Desktop | Mobile | Weight / line height |
|---|---:|---:|---|
| Hero title | 48–56 px | 34–38 px | 700–800 / 1.05–1.15 |
| Page H1 | 40–46 px | 32–36 px | 700–800 / 1.12–1.2 |
| Section H2 | 32–38 px | 26–30 px | 700–750 / 1.15–1.25 |
| Card H3 | 21–24 px | 19–21 px | 650–750 / 1.25–1.35 |
| Lead paragraph | 18–20 px | 16–18 px | 400–500 / 1.55–1.7 |
| Body copy | 16–17 px | 16 px | 400–500 / 1.6–1.75 |
| Navigation / buttons | 14–16 px | 15–16 px | 600–700 / 1.2 |
| Metadata / captions | 13–14 px | 13–14 px | 500–600 / 1.4–1.5 |

Rules:

- Use a maximum of two type families for ordinary UI.
- Use responsive `clamp()` values when they preserve readable endpoints.
- Keep headings concise and wrap naturally; do not force a line break after every word.
- Use `text-wrap: balance` selectively for headings if supported.
- Keep body line length near 60–75 characters for long-form copy.
- Do not use all-caps for paragraphs. Reserve small uppercase labels for short eyebrows and metadata.
- Do not make low-priority metadata so small that it becomes unreadable.
- Never reduce body font size simply to force a card to match another card's height.

## 4. Content widths and grid

Recommended starting geometry:

- Wide content maximum: 1160–1280px; choose one value and be consistent.
- Reading/article maximum: 680–760px.
- Desktop outer gutter: 32–40px.
- Tablet gutter: 24px.
- Mobile gutter: 18–20px, reducing to 16px only for very narrow devices.
- Typical section vertical spacing: 80–96px desktop, 56–68px tablet, 44–56px mobile.
- Typical card gap: 20–24px desktop, 16–20px mobile.
- Main page should not stretch paragraphs across an ultra-wide monitor.

Use CSS Grid for two-dimensional layouts, Flexbox for linear groups and intrinsic sizing (`minmax(0, 1fr)`) to avoid overflow. Let cards grow to fit content. Align actions to the bottom only where the row structure justifies it; never add filler text or clip content to create equal-height cards.

## 5. Surface, borders and components

| Component | Starting rule |
|---|---|
| Card | One subtle border or shadow, 12–16px radius, 20–28px padding |
| Input/select/textarea | Minimum 48px target height, visible label, clear focus and error state |
| Primary button | 48–52px minimum height, strong contrast, concise verb-led label |
| Secondary button | Outline or quiet surface, clearly secondary to primary CTA |
| Dialog | Clear title, close button, bounded viewport height, independently scrollable body |
| Navigation | Compact, clear current state, no tiny target links |
| Section label | Small consistent eyebrow; do not add one to every heading |
| Divider | Only where it separates distinct content; avoid repeated decorative lines |

Prefer a subtle border and a restrained shadow, not both a heavy border and a heavy shadow. Use iconography from one consistent icon family. Icons should communicate a function or category; do not use decorative dots as a substitute for hierarchy.

## 6. Colour usage and contrast

Use an explicit role for every colour. Primary brand should not appear on every paragraph or card edge. Accent colour is scarce and should identify the most important action, a small highlight or an active state.

Minimum acceptance targets:

- Normal text contrast: 4.5:1 against its actual background.
- Large text contrast: 3:1.
- UI controls, focus indicators and meaningful graphical boundaries: 3:1 where WCAG requires it.
- Do not encode a status solely with colour; include text or an icon with an accessible name.

When contrast fails, use a more legible text colour or an approved tint/surface. Keep the actual logo artwork untouched. Record any derived contrast token in the theme notes.

## 7. Navigation and footer system

Desktop navigation should contain only the main user journeys. Keep the primary contact or consultation action visually distinct. Use a clear active/hover/focus state; the state must not depend on colour alone. Avoid more than 6–7 first-level items; group the rest in a concise dropdown only when useful.

Mobile navigation becomes an accessible drawer or compact menu. It must have an obvious close action, sensible focus order, Escape-key close behaviour and a tap target of at least 44px. Do not hide the consultation CTA in a deeply nested menu.

The footer should have a consistent, deliberate order: brand and short description; key pages/services; destination/resource links where applicable; public address/hours; email and phone; official social links; legal links and copyright. Avoid a wall of tiny columns.

## 8. Design consistency rules

- Components must look related without every page being composed of identical cards.
- Use one consistent button system, one form system, one modal system and one icon family.
- Reuse image aspect-ratio rules by content role.
- Keep heading hierarchy and section spacing consistent.
- Use active, hover, focus, disabled, loading, success, error and empty states consistently.
- Never add decoration to fill a blank area. Reconsider the layout or image choice instead.
- Use subtle brand tints only when they improve grouping and do not compete with the content.
- Avoid full-screen animation sequences, aggressive parallax, cursor-following effects and auto-rotating content.

## 9. Design system handoff

Before page implementation, produce a one-page token sheet containing the exact client colours, font family and weights, H1/H2/body scale, content width, gutter, card radius, button height and motion duration. Include one example of each: primary button, secondary button, service card, destination card, review quote, text input, error message and mobile navigation. Obtain visual approval before duplicating these patterns across the site.
