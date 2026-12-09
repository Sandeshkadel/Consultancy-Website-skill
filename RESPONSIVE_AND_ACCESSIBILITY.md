# Responsive Design and Accessibility Standard

## 1. Responsive targets

Test at these CSS viewport widths:

| Category | Width |
|---|---:|
| Small phone | 360px |
| Common phone | 390px |
| Large phone | 430px |
| Tablet portrait | 768px |
| Tablet / small laptop | 1024px |
| Desktop | 1280px |
| Wide desktop | 1440px |

Also check a short-height viewport, browser zoom at 200%, long translated text and at least one narrow device where appropriate. Do not assume a design is responsive because it has one media query.

## 2. Layout behaviour

### Desktop

- Use a clear max-width content container.
- Two-column hero: text and action on one side, relevant visual on the other.
- Use 2–4 columns for service/institution grids only when the content and card width justify them.
- Keep reading width bounded.
- Ensure the header does not collide with long brand names or navigation.

### Tablet

- Reduce gutters and grid columns.
- Two-column cards may become two columns or a single wider row depending on available width.
- Keep the H1 and hero image from becoming cramped.
- Avoid tiny desktop navigation; transition to a simpler menu before crowding begins.

### Mobile

- Single-column content flow.
- Hero CTA stack or wrap with full-width primary action only when useful.
- Keep the heading readable and avoid awkward word wrapping.
- Cards use full width with consistent vertical spacing.
- Tables become responsive cards or controlled horizontal scrollers with clear cues.
- Footer reorganizes into a readable single column.
- Mobile navigation is a functional drawer or menu.
- Keep phone, WhatsApp and contact actions tappable without covering content.

## 3. Overflow and geometry

- Use `min-width: 0` for grid/flex children that contain long text.
- Set images to `max-width: 100%` and preserve their source aspect ratio.
- Use `overflow-wrap: anywhere` selectively for email and long URLs.
- Avoid fixed heights on copy-heavy cards and pages.
- Use `100svh`/dynamic viewport units thoughtfully where supported; do not assume `100vh` equals the visible mobile viewport.
- Avoid absolute positioning for core text.
- Do not put a fixed CTA over form fields, cookie notices or browser keyboard areas.
- Check sticky header and anchor offsets so headings are not obscured.

## 4. WCAG-oriented requirements

Target WCAG 2.2 AA for the public-facing experience. At minimum:

- Semantic landmarks (`header`, `nav`, `main`, `footer`).
- One meaningful H1 per page and correctly nested headings.
- Descriptive link text and button names.
- All functionality available by keyboard.
- Visible focus indicator with sufficient contrast.
- Text contrast at least 4.5:1, or 3:1 for qualifying large text.
- Form labels, instructions, required states and errors programmatically associated with inputs.
- Useful alt text for informative images; empty alt for decorative images.
- Captions/transcripts for meaningful video/audio.
- No information communicated by colour alone.
- No keyboard traps except correctly managed modal focus containment.
- Respect reduced motion.
- Touch targets preferably at least 44 by 44 CSS pixels.

## 5. Navigation accessibility

Use real links for navigation and buttons for in-page actions. Mobile drawer should have an accessible name, expanded state, Escape-key support and predictable focus behaviour. Current page state should be indicated using both a visible treatment and semantic state such as `aria-current="page"`.

## 6. Form accessibility

- Visible label for each field; placeholder is not a label.
- Clear description of required/optional fields.
- Appropriate autocomplete attributes.
- Input type and validation suited to the data.
- Error summary when helpful plus inline messages.
- Focus invalid fields or the error summary after a failed submit.
- Do not clear user input after an error.
- Announce submission status through a suitable live region.
- Privacy/consent text should be available before submit.

## 7. Images and media

Give informative images concise alt text describing their purpose, not every visual detail. Use empty alt for purely decorative images. Do not repeat the same alt text for a row of different destination images. Do not create an image-only button without an accessible name.

For diagrams, include a text equivalent. For maps, include the written address and a link. Do not make a 3D globe the only way to browse destinations.

## 8. Responsive component rules

### Navigation

Desktop inline menu -> mobile drawer at the breakpoint where it no longer fits. Keep CTA visible or easily accessible. Avoid a two-row cramped desktop header.

### Cards

3/2/1 columns may be a starting point, but let the minimum content width determine the breakpoint. Do not create a 3-column layout at 768px when copy becomes unreadable.

### Forms

Multi-column forms may become one column on mobile. Do not shrink inputs below a comfortable tap size. Make labels and validation clear.

### Dialogs

Bound height to the viewport and allow internal scrolling. On mobile use an inset panel or bottom sheet only if it remains keyboard accessible and does not cover the close control.

### Tables

Use actual table semantics. If horizontally scrollable, make the container focusable with a visible label and avoid clipping the first/last column. For comparison content, consider responsive grouped cards when that remains semantically clear.

## 9. Manual test sequence

1. Use only keyboard: Tab, Shift+Tab, Enter, Space, Escape and arrow keys where appropriate.
2. Use a screen reader or accessibility tree if available.
3. Zoom the page to 200% and inspect reflow.
4. Check the mobile nav open/closed states.
5. Submit the form with missing and invalid values.
6. Check reduced-motion mode.
7. Check contrast and image alternatives.
8. Inspect all pages for horizontal scrolling and overlapping fixed controls.
