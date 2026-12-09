# Image and Asset Direction

## 1. Asset strategy

Use images to explain the service and build familiarity. Real business photography is usually more credible than generic stock images. Ask for client-approved photographs of the office, counsellors, team, sessions and relevant student activities. Obtain permission for identifiable people, particularly students.

Do not reuse the Radiance or Eclipse logo, photographs, illustrations, screenshots, flags, video stills or embedded assets in a new consultancy website. The references are for design analysis only. Do not copy a university logo or use a third-party brand asset without permission or a legitimate official use.

## 2. Ask for required brand assets separately

- **Logo:** original SVG or transparent PNG; vector preferred. Confirm light/dark/mono variants and permitted background use.
- **Favicon:** separate approved favicon artwork/file. Request SVG/PNG source or a clear instruction to generate a favicon from the supplied logo, followed by client approval. This is not automatically included when a logo is supplied.

Check files for transparency, aspect ratio, legibility at small size, correct colour and cropping. Do not stretch or recolour the logo. Avoid adding a generic circle or badge behind it unless that is part of the brand identity.

## 3. Recommended image roles and proportions

| Role | Recommended source ratio | Typical export target | Fit |
|---|---|---|---|
| Hero wide photo | 16:9 or 3:2 | 1800×1100 or similar | Cover only when subject remains visible |
| Portrait/team photo | 4:5 or 1:1 | 900×1100 | Cover with approved crop |
| Service image | 4:3 or 3:2 | 1200×900 | Cover/contain by content type |
| Destination card | 16:9 | 1200×675 | Cover, consistent focal point |
| University logo | Original aspect ratio | SVG/PNG | Contain; never crop |
| Certificate/document | Original aspect ratio | Optimized JPG/PNG/PDF | Contain; never crop text |
| Review/social preview | 1200×630 | 1200×630 | Crop with safe text margins |
| Gallery preview | 4:3 or source ratio | Responsive | Fit by category; preserve text artwork |

The numbers are practical targets, not strict source requirements. Preserve the source ratio whenever cropping would remove important information.

## 4. Image selection standards

For each image record:

- intended page and section;
- subject and composition;
- source/creator;
- licence or usage permission;
- original file path;
- target format and export size;
- alt text;
- focal point / `object-position` when needed;
- approval status.

Use an intentional set rather than unrelated photos from different visual styles. Keep people, lighting, contrast and crop quality consistent. Avoid generic airport handshakes, fake graduation scenes, random globe backgrounds or staged laptop photos unless they genuinely support the business story.

## 5. Generated imagery

Generated images may be used for abstract illustrations, non-documentary visual concepts, simple background art or generic educational scenes. They must not be presented as real staff, real students, real university campuses, official certificates, government documents, partner logos or genuine success stories. Use real approved photography for identity and trust.

Do not generate fake logos or text-heavy infographics. Text and logos should be rendered as real design elements, not baked into generated imagery.

## 6. Technical preparation

- Use AVIF or WebP for photographic content where supported, with a suitable fallback strategy.
- Use SVG for simple vector marks/icons where safe and sanitised.
- Use responsive `srcset`/`sizes` for major photos where the stack supports it.
- Lazy-load below-the-fold images; do not lazy-load the primary hero asset when it is the LCP image.
- Add image width and height or an aspect-ratio box to reduce layout shift.
- Compress images without visible degradation.
- Use a CDN only if it fits the hosting and privacy requirements.
- Do not inline multi-megabyte base64 photographs in HTML.
- Avoid loading hidden slides or images that are not immediately needed.

## 7. Asset folder conventions

A recommended structure:

```text
public/
  assets/
    brand/
      logo.svg
      logo-light.svg
      favicon.svg
      favicon.ico
      apple-touch-icon.png
    hero/
    team/
    services/
    destinations/
    universities/
    stories/
    gallery/
```

Use stable, descriptive, lowercase filenames, for example `team-director-name.webp`, `destination-australia-card.webp` or `office-reception.webp`. Avoid spaces, vague names and duplicated `final-final-v2` files.

## 8. Alt text

Alt text should state the image's useful content and context, not begin with "image of". Examples:

- `Counsellor meeting with students in the consultancy office.`
- `The consultancy reception area in Putalisadak.`
- `Official university logo for [institution name].`

Use empty alt for decorative shapes and backgrounds. If text appears inside an image, provide the text elsewhere in HTML. Never use a file name as alt text.

## 9. No-image fallback

If no authentic image is available, use a clean typographic layout, a restrained neutral illustration or a branded geometric composition created with CSS. Keep the layout deliberate. Do not place broken image icons, generic avatar circles or stock portraits in production. Mark missing images in the asset manifest and keep the relevant section optional until assets are approved.
