# Website Quality Assurance and Release Checklist

## 1. QA principles

A build that compiles is not necessarily a working website. A screenshot is not proof that a form, menu, route, filter or dialog works. Report only tests that were actually executed. Use `PASS`, `FAIL` and `NOT RUN` for each area.

## 2. Route and content tests

- [ ] Every approved route loads directly.
- [ ] Refreshing a detail route works.
- [ ] No unexpected route redirects or hash-only navigation issues.
- [ ] Every page has a unique H1, title and description.
- [ ] Every page has approved content and no internal planning placeholders.
- [ ] No fake reviews, statistics, qualifications, partnerships or student outcomes.
- [ ] All contact information matches the client-approved brief.
- [ ] Every page has a useful next action and relevant internal links.
- [ ] Missing pages return a real 404, not a blank page or false success.

## 3. Responsive matrix

Capture and inspect each page type at each viewport (at minimum the shared shell, Home, a listing/detail, Contact and form pages):

| Viewport | Header / menu | Main content | Forms | Footer | Overflow |
|---|---|---|---|---|---|
| 360 × 800 | □ | □ | □ | □ | □ |
| 390 × 844 | □ | □ | □ | □ | □ |
| 430 × 900 | □ | □ | □ | □ | □ |
| 768 × 1024 | □ | □ | □ | □ | □ |
| 1024 × 768 | □ | □ | □ | □ | □ |
| 1280 × 800 | □ | □ | □ | □ | □ |
| 1440 × 900 | □ | □ | □ | □ | □ |

Also inspect short-height viewports, 200% zoom, long labels and any supported language with longer text.

## 4. Interaction tests

- [ ] Logo link routes home.
- [ ] Active navigation state is correct on each route.
- [ ] Mobile drawer opens, closes, closes on Escape and closes after route selection.
- [ ] All CTA links go to the correct destination.
- [ ] Filters and search update results correctly.
- [ ] Empty, loading and failed data states are useful.
- [ ] Dialogs open, close, return focus and allow internal scrolling.
- [ ] Accordions expose correct expanded/collapsed state.
- [ ] Maps open the correct client-approved location.
- [ ] Email, telephone and WhatsApp links use valid formats.
- [ ] Social links resolve to the correct official accounts.
- [ ] Fixed/floating controls do not cover critical content or browser keyboard areas.
- [ ] No essential content requires hover, animation or WebGL.

## 5. Form tests

Test each form with:

- [ ] Empty submission.
- [ ] Malformed email.
- [ ] Invalid or incomplete phone number.
- [ ] Too-short and maximum-length messages.
- [ ] Special characters and non-Latin text where supported.
- [ ] Repeated submission / double click.
- [ ] Network/API failure.
- [ ] Successful delivery to the real configured destination using a safe test record.
- [ ] Clear and accurate success message.
- [ ] Privacy notice and consent handling.

Do not claim a form is functional until the receiving endpoint or message-delivery flow has been tested. A local browser message builder is not the same as a backend submission.

## 6. Visual system tests

- [ ] Supplied colour values are applied through central semantic tokens.
- [ ] Logo artwork is not stretched, cropped or recoloured.
- [ ] Logo and favicon were supplied/approved separately.
- [ ] Heading/body fonts and fallbacks are consistent.
- [ ] All pages use consistent gutters, widths and spacing.
- [ ] Buttons, links, cards, labels and form controls share a system.
- [ ] No arbitrary dots, decorative noise, unnecessary gradients or random icon styles.
- [ ] Text remains readable and cards are not clipped to equalize height.
- [ ] Images use correct aspect ratio and fit behaviour.
- [ ] No broken images, empty spaces or layout jumps from missing assets.

## 7. Accessibility tests

- [ ] Keyboard-only navigation works.
- [ ] Focus indicator is visible.
- [ ] Landmarks and heading hierarchy are correct.
- [ ] All controls have accessible names.
- [ ] Images have appropriate alt text or empty alt if decorative.
- [ ] Form labels, instructions and errors are associated.
- [ ] Error/success messages are announced where appropriate.
- [ ] Contrast meets WCAG AA expectations.
- [ ] Reduced-motion mode remains fully usable.
- [ ] No keyboard trap, focus loss or unintended scroll lock.
- [ ] 200% zoom and reflow do not hide content or controls.

## 8. SEO and asset tests

- [ ] Page title, description and canonical are unique/correct.
- [ ] Open Graph and Twitter/X metadata are correct.
- [ ] Social image is reachable and appropriate.
- [ ] Favicon files exist at all linked paths and return success.
- [ ] Favicon appears in browser tab and at small sizes.
- [ ] Sitemap includes indexable public pages only.
- [ ] Robots file is correct.
- [ ] Structured data parses and matches visible content.
- [ ] No placeholder domain, title, logo or image remains.
- [ ] External links use safe attributes and verified destinations.

## 9. Performance and technical checks

- [ ] Production build succeeds.
- [ ] Existing unit/integration tests pass.
- [ ] No new browser console errors or critical warnings.
- [ ] No missing local assets or failed requests.
- [ ] Images are correctly sized/compressed and below-the-fold imagery is lazy loaded.
- [ ] Hero image does not wait behind lazy loading if it is the LCP asset.
- [ ] Fonts are limited to needed families/weights and use fallback fonts.
- [ ] No unnecessary animation, third-party script or huge base64 image.
- [ ] No exposed secrets, tokens or private customer data.
- [ ] Security headers/form validation are appropriate to the project's stack.

## 10. Final report format

```text
Release candidate: [name / commit]
Date:
Environment:
Routes checked:
Viewports checked:

PASS
- ...

FAIL
- ...

NOT RUN
- ...

Known limitations:
- ...

Client approvals still required:
- ...

Release recommendation: READY / NOT READY
```

## 11. Release blockers

Do not recommend production release when any of the following remains unresolved: wrong brand palette; unapproved logo/favicon; wrong phone/email/social links; broken primary navigation; form that silently discards enquiries; false success or accreditation claim; fake review/story; broken mobile layout; inaccessible primary menu/form; missing legal/privacy notice where required; broken favicon; unresolved security issue; missing direct-route support; or unverified critical destination/university claims.
