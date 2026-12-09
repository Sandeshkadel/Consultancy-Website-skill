# Company Documents and Business Credentials Page

## 1. Purpose and route

Create a separate /company-documents page so visitors can inspect authentic company registration, licences, relevant approvals and other client-approved evidence. Do not merge confidential paperwork into the public About page.

Publish the route only when the client supplies genuine documents and explicitly approves each item for public display. The page must not be populated with placeholders that look like real credentials.

## 2. Appropriate document categories

Use only categories relevant to the business and jurisdiction:
- Company registration certificate or business licence.
- Relevant government or education-sector approval/recognition, if issued.
- Tax/business registration document when the client approves public display.
- Professional membership or association certificate.
- Relevant accreditation or quality certificate.
- Other verifiable company credential.

Do not present unrelated personal certificates as company accreditation. Do not infer government approval, legal authorisation or university representation from a general registration document.

## 3. Document record

For every item record:
- Stable document ID, title and category.
- Issuing authority and issuing jurisdiction.
- Legal entity named on the document.
- Issue date, expiry date and current status, where applicable.
- Public document number only when the client explicitly approves publication.
- Verification source/method and last-checked date.
- Original file path, public derivative path, MIME type and file checksum where useful.
- Publication permission and redaction approval.
- Alt text/summary, accessibility notes and publication state.
- Owner responsible for re-verification.

## 4. Privacy and redaction

Before publication inspect every page and redact information that is not needed to prove the business credential, including personal ID numbers, residential addresses, personal phone/email, bank/account information, signatures, QR/barcodes that expose private records and unrelated employee/owner data. Do not publish passports, personal citizenship/identity documents, bank statements, tax returns or employee records as website trust assets.

Never modify an official document in a way that changes its meaning. Clearly label a redacted copy as a public copy; preserve the unmodified original securely outside the public web directory. Obtain client approval of every redaction before deployment.

## 5. Page layout

Recommended sections:
1. Short explanation of why these documents are shown.
2. Company registration/licence.
3. Government or sector approvals, if applicable.
4. Professional memberships/accreditations, if applicable.
5. Other approved credentials.
6. A verification note stating issuer, validity and last-checked details where known.
7. WhatsApp CTA for questions; email/phone alternatives in the footer.

Each card should show document title, issuer, jurisdiction, issue/expiry date where relevant, a short factual purpose statement and a View/Download action. Use PDF preview or accessible download only after checking the exported public copy. Provide a text summary so users are not forced to inspect a PDF.

## 6. Factuality and trust

- Verify issuer and document details against the original and, where possible, an official verification source.
- Do not claim that a licence permits services outside its actual scope.
- Do not call the company “government approved”, “accredited” or “official partner” without explicit evidence supporting that exact wording.
- Show expired/suspended credentials only when the client specifically wants historical disclosure and the status is obvious; otherwise do not present them as current.
- Record the review date and owner.
- Obtain local legal advice for claims about what a licence legally permits.

## 7. Security and delivery

Keep source documents in a private storage location. Publish only sanitized derivatives with safe filenames, correct content types, HTTPS and appropriate cache settings. Do not place private originals in public assets, source control, sitemap or analytics. Consider PDF accessibility, text extraction and screen-reader usability. If access should be restricted, do not publish it on a public page.

## 8. Content operations

When adding/updating/removing a document, verify identity, issuer, date, scope, permission and redaction; create and inspect the public derivative; update the canonical document record, page card, alt/text summary, project documentation and changelog; test preview/download and responsive layout; and confirm the document is actually deployed before reporting completion.

## 9. QA

Check authenticity, client permission, redaction, file content, no metadata leakage, accurate status/date/issuer, PDF access/download, accessible text summary, mobile usability, no public original, no unsupported marketing claim and documentation status.
