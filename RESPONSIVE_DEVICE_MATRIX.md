# Responsive Device Matrix: 280px to Ultra-Wide

## 1. Goal
Build fluid layouts that adapt to actual width and height. Do not design only for a 390px phone or assume a device is always portrait. A finite matrix cannot prove every device, so combine content-aware CSS with representative tests.

## 2. Width coverage
| Class | Width |
|---|---:|
| Very narrow edge case | 280px |
| Small legacy phone | 320px |
| Small phone | 360px |
| Common phone | 390px |
| Large phone | 430px |
| Intermediate phone/tablet | 600px |
| Tablet portrait | 768px |
| Tablet/laptop transition | 900px |
| Small laptop | 1024px |
| Desktop | 1280px |
| Large desktop | 1440px |
| Ultra-wide | 1920px+ |

Also test short heights around 568px/667px, laptop heights around 768px, tall mobile/tablet heights, landscape orientation and split-screen.

## 3. Content-driven breakpoints
Choose breakpoints where the actual header, grid or copy stops fitting. Typical starting points may be 360, 600, 768, 1024 and 1280px, but change them based on the real design. Prefer intrinsic grid/flex sizing, minmax(), min(), max() and clamp() over dozens of device-specific breakpoints and fixed heights.

## 4. Fluid layout example
    .page-container {
      width: min(100% - 2rem, 1200px);
      margin-inline: auto;
    }
    .hero-title {
      font-size: clamp(2rem, 4.4vw, 3.5rem);
      line-height: 1.08;
    }
    .section {
      padding-block: clamp(3rem, 7vw, 6rem);
    }
Treat these as examples. Do not use viewport width alone for text sizes.

## 5. Rules for 280–360px
- Collapse to one column.
- Replace desktop navigation before links collide.
- Keep the logo recognisable and allow the brand name to wrap.
- Stack CTA buttons when two no longer fit.
- Keep body text readable; do not shrink it to preserve desktop layout.
- Use min-width: 0 for grid/flex children and wrap long emails/URLs.
- Prevent unintended page-level horizontal overflow.
- Keep direct WhatsApp contact available without several nested menus.
- Avoid fixed controls that obscure content.
- No important content should require hover.

## 6. Height, safe area and virtual keyboard
Do not lock pages to permanent 100vh. Use dynamic viewport units thoughtfully. Fixed mobile contact actions must respect safe-area insets, browser toolbars and the virtual keyboard. Test with the keyboard open. Keep focused content and menu close controls visible.

## 7. Input types
Support touch, mouse, keyboard and hybrid input. Hover is an enhancement only. Use visible focus-visible states and preferably at least 44×44px touch targets. Ensure menu, dialogs, filters, accordions and links work without a mouse.

## 8. Media and heavy visuals
Preserve intrinsic aspect ratios. Use cover only for safe photo crops; contain logos, flags, documents and text artwork. Provide a static fallback for globe/map/WebGL and an accessible plain list alternative. Defer heavy media until needed.

## 9. Contact layout
This site uses WhatsApp click-to-chat, not a contact form. On narrow widths ensure WhatsApp, email, phone, address and map links wrap safely and remain tappable. A fixed WhatsApp button must never cover content or the keyboard.

## 10. Responsive acceptance
For each representative page template inspect desktop, tablet, 390px, 320/280px, mobile menu open, longest heading/copy, 404 page, reduced-motion, landscape where relevant and 200% zoom. Acceptance means no unintended horizontal scroll from 280px upward, no clipped text or overlapping controls and no hidden primary contact action.
