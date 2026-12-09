# Production Release Gate

## Routes and content
- [ ] All approved routes load directly and refresh correctly.
- [ ] No /contact page exists unless the user explicitly requested it.
- [ ] Branded 404 handles unknown routes and missing records with correct status where supported.
- [ ] No placeholder facts, fake reviews, invented credentials, partnerships, results or university links remain.
- [ ] About page shows only approved team cards/images; Team page/messages are approved.
- [ ] Stories/Reviews appear only when requested and consented.

## WhatsApp and universities
- [ ] WhatsApp number/account and message drafts are verified.
- [ ] Service CTAs name the selected service.
- [ ] University CTAs name the institution and country.
- [ ] Each university has a separate verified official website/admissions link.
- [ ] No forms, automated messages or fake success states exist.
- [ ] Public email/phone/social/map links are correct.

## Video and company documents
- [ ] Approved social videos use 9:16 layout and original allowed source/embed.
- [ ] Captions/transcript, poster, attribution and consent are documented.
- [ ] Company Documents page contains only client-approved authentic documents.
- [ ] Issuer, scope, validity, public permission and redactions are verified.
- [ ] No confidential personal/financial data or original private file is public.

## SEO, analytics and privacy
- [ ] Unique page title, description, canonical and robots policy.
- [ ] Favicon assets load from production URLs.
- [ ] Open Graph/social previews and structured data validated.
- [ ] sitemap.xml contains canonical indexable routes only.
- [ ] robots.txt is intentional and does not block essential assets.
- [ ] Optional llms.txt contains public material only and is not claimed as a ranking factor.
- [ ] Search Console and GA4 status is reported accurately.
- [ ] Analytics does not collect WhatsApp message text or personal/sensitive data.
- [ ] Internal search excludes drafts/private/admin content.

## Quality and release
- [ ] Responsive checks cover 280px to 1920px+ and varied heights/orientations.
- [ ] Keyboard, touch, focus, contrast, captions and reduced motion checked.
- [ ] Performance and asset optimization checked.
- [ ] Build and available regression tests run.
- [ ] QA report uses PASS/FAIL/NOT RUN honestly.
- [ ] Backup, rollback, deployment and client approval recorded.
