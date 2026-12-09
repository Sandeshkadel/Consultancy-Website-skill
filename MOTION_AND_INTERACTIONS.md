# Motion and Interaction Specification

## 1. Philosophy

Motion should clarify hierarchy, state changes or spatial relationships. It must not become the main content. Keep the site calm and quick. Important information remains visible when JavaScript, animation libraries, observers or external media fail.

## 2. Motion tokens

| Motion role | Duration | Easing |
|---|---:|---|
| Hover/focus | 140–200ms | ease-out |
| Button press | 100–160ms | ease-out |
| Menu/popover | 180–240ms | cubic-bezier(.2,.8,.2,1) |
| Modal | 200–280ms | cubic-bezier(.2,.8,.2,1) |
| Section reveal | 350–600ms | cubic-bezier(.16,1,.3,1) |

Avoid long entrances, repeated bounce, infinite motion and delays that block interaction. Use reduced-motion support.

## 3. Useful patterns

- Navigation: subtle active state; mobile drawer supports Escape and focus return.
- Buttons/cards: restrained colour, border or shadow changes; no constant 3D tilting.
- Section reveals: optional and non-essential; never hide essential copy until scroll/observer events.
- Dialogs: manage focus, Escape and scroll locking correctly.
- Accordions: use simple accessible state changes; complex height animation is unnecessary.
- Search/filter: announce updated results and expose selected/clear states.
- University cards: keep the official website link and contextual WhatsApp action visibly distinct.
- WhatsApp CTA: open the client-approved chat draft naming the selected service/university/country. Do not auto-send; the visitor presses Send.
- Social-video story/review: portrait 9:16 frame, user-initiated play, poster and captions/transcript; no autoplay or automatic testimonial rotation.
- Company documents: link/preview controls should not animate in ways that hide issuer, document status or download label.

## 4. Interactive component acceptance

| Component | User action | Expected behaviour |
|---|---|---|
| Mobile menu | Open/close | Toggles drawer, closes on Escape and route selection, returns focus correctly |
| Destination filter | Select country | Updates relevant country content and accessible selected state |
| University search/filter | Type/select | Shows matching published institutions, empty state and clear action |
| University card | Open official link | Opens the verified official institution website |
| WhatsApp CTA | Activate | Opens official account with item-specific draft; visitor presses Send |
| Search control | Type query | Returns published public results with empty/error states |
| Team profile | Open/read | Shows approved member information and message |
| Story/review video | Play/pause | User-controlled playback with poster, captions and source attribution |
| Company document | View/download | Opens only approved redacted public copy with clear file description |
| Map link | Activate | Opens client-approved location; embed is optional |
| Gallery | Select image | Accessible dialog/lightbox with close and focus restoration |

All actions need pointer, touch and keyboard support. Do not make content available only on hover.

## 5. Hero and media

Keep H1 and primary CTA stable. Do not make the visitor wait for animation or video to understand the service. Autoplay video is not a default; for approved media provide controls, captions, poster fallback and reduced-motion behaviour.

## 6. Carousels

Use carousels only when users need to browse related items and a list/grid is not better. Provide previous/next controls, keyboard support, slide position and pause support if automatic movement is approved. Prefer no autoplay. Do not hide important reviews or stories in rapid rotation.

## 7. Reduced motion

Implement a prefers-reduced-motion: reduce rule. Ensure essential information and interaction states remain visible when motion is disabled. Use static image alternatives for animated canvases where needed.

## 8. Performance and failure behaviour

Avoid large animation libraries for simple transitions. Clean up observers and event listeners. Pause media when a modal closes or route changes. Provide static fallbacks for failed WebGL or external media. Never leave blank space while waiting for an observer.

## 9. Review checklist

Check first content paint, no hidden headings, no layout shift, no scroll-lock leak, Escape/focus behaviour, touch target size, reduced-motion behaviour, external video failures and all CTA destinations. No decorative motion should distract from reading or the primary WhatsApp action.
