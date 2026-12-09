# Motion and Interaction Specification

## 1. Interaction philosophy

Motion should clarify hierarchy, state change or spatial relationships. It must not become the main content. Keep a site calm and quick. Use animation to support a user action, not to make every section move.

**Core rule:** all important content must be visible and readable even if JavaScript, an animation library, an observer or an external asset fails.

## 2. Motion tokens

Starting values:

| Motion role | Duration | Easing |
|---|---:|---|
| Hover/focus | 140–200ms | `ease-out` |
| Button press | 100–160ms | `ease-out` |
| Menu / popover | 180–240ms | `cubic-bezier(.2,.8,.2,1)` |
| Modal | 200–280ms | `cubic-bezier(.2,.8,.2,1)` |
| Section reveal | 350–600ms | `cubic-bezier(.16,1,.3,1)` |
| Image treatment | 300–500ms | `ease-out` |
| Large hero illustration | 500–900ms | one-shot, restrained |

Avoid long 1.5–3 second entrances, repeated bounce, infinite motion and delays that block interaction. Stagger only a small group and keep the total reveal time short.

## 3. Motion patterns that are usually appropriate

### Navigation

- Active route indicator: subtle colour/underline change.
- Mobile drawer: short slide/fade; content available once open; focus and Escape handling required.
- Sticky header: optional, compact and stable; avoid layout jump when changing position.

### Buttons and cards

- Button: subtle background/border change; optional 1–2px lift.
- Card: slight shadow or border change; avoid 3D tilting on every card.
- Link: visible hover/focus underline or colour change.
- Do not animate icons independently unless it clarifies the action.

### Section reveal

- Optional small opacity/translate reveal on larger, non-essential visual elements.
- Never set essential copy to `opacity: 0` as the initial state.
- The page must remain complete if IntersectionObserver is unavailable or no callback fires.
- Do not make sections dependent on scroll position, scroll hijacking or a sticky scroll reserve except for a specific, approved storytelling feature that is tested at real viewport sizes.

### Modals and accordions

- Modal backdrop fades in; panel translates a small distance.
- Focus moves into the modal and returns to the invoking control when closed.
- Body scroll is locked only while modal is open.
- Accordion height transitions are optional; native disclosure or a simple state toggle is preferred over a complex animation.

### Data visualizations

- Animate a meaningful progress or selection state only when it improves understanding.
- Do not animate numbers to imply a larger statistic.
- Do not create charts for a handful of static facts that would be clearer as text.

## 4. Interactive components and acceptance behaviour

| Component | User action | Expected behaviour |
|---|---|---|
| Mobile menu | Open/close | Toggles drawer, traps/returns focus correctly, closes on Escape and route selection |
| Destination filters | Select country/category | Updates results and active filter; selected state is announced accessibly |
| Searchable university list | Type query / select filter | Results update; empty state explains no matches; clear action exists |
| Detail dialog | Open/close | Displays details, supports keyboard close and focus restoration |
| FAQ accordion | Activate question | Opens/closes answer; `aria-expanded` stays in sync |
| Enquiry form | Submit invalid values | Field-level errors are visible and associated with controls |
| Enquiry form | Submit valid values | Real configured endpoint receives it, or browser prepares an explicit message and asks the user to complete send |
| WhatsApp CTA | Activate | Opens the client-provided official number/link with an appropriate prefilled message if approved |
| Map link | Activate | Opens the client-provided location in Maps; embed is optional |
| Gallery | Select image | Opens an accessible dialog/lightbox with next/previous/close where implemented |

All actions need pointer, touch and keyboard support. Do not make content available only on hover.

## 5. Hero motion

A hero may use a single carefully composed visual: subtle image reveal, decorative plane/path illustration, layered image collage or lightweight illustration. Keep the H1 and CTA stable and readable. Never make the visitor wait for a video or animation to see the main message.

Autoplay background video is not a default. When approved, provide pause controls, captions where required, poster fallback, reduced-motion/static mode and compressed assets.

## 6. Carousels and marquees

Use a carousel only if users genuinely need to browse a set of related items that cannot be displayed better in a grid or list. Provide previous/next controls, keyboard support, clear slide position and a pause mechanism for automatic movement. Prefer no autoplay. Do not hide testimonials before visitors can read them.

Marquees should not be used for critical content. If one is approved, pause on hover/focus and disable animation under reduced motion. Do not duplicate content in a way that confuses screen readers.

## 7. Reduced motion

Implement a global preference rule:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

Apply exceptions carefully; this broad rule is a safety baseline, not a substitute for designing a static layout. Do not remove essential visual information when motion is disabled. Provide a static hero image instead of an animated canvas/video when needed.

## 8. Performance and failure behaviour

- Do not load a large animation library for simple CSS transitions.
- Use `requestAnimationFrame` for visual updates that need it.
- Disconnect observers and event listeners when components unmount.
- Avoid continuous animation when the element is off-screen.
- Pause media when a modal closes or a route changes.
- Handle WebGL/context failure and use a static image or plain list fallback.
- Never leave a blank space because a script is still waiting for an observer.

## 9. Motion review checklist

Check: first content paint; no hidden headings; no layout shift; no scroll lock leak; Escape works; focus is visible; touch controls are large enough; reduced-motion mode is calm; page remains useful with scripts disabled/failing; all animation is short and purposeful; no motion distracts from reading or the primary CTA.
