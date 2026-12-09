# WhatsApp-First Contact and Contextual CTA Standard

## 1. Default: no Contact page and no forms

Do not create /contact or a Contact page unless the user explicitly requests it. Do not create enquiry, contact, application or lead forms. The default contact pattern is a WhatsApp CTA/section in the Home page, footer and relevant page sections. Public email and phone are alternatives.

A WhatsApp link only opens a chat draft. The visitor must review it and press Send inside WhatsApp. Never claim that the message was submitted, delivered or received because the link opened.

## 2. Details to collect

Confirm the official WhatsApp business number with country calling code, official click-to-chat URL (if available), approved greeting, public email, phone, monitoring hours and account ownership. Verify the destination. Never infer a number or profile.

## 3. URL pattern

Use the verified click-to-chat pattern:
https://wa.me/COUNTRYCODELOCALNUMBER

The path uses international digits only: no plus sign, spaces, brackets or hyphens. Optional draft text:
https://wa.me/COUNTRYCODELOCALNUMBER?text=URL_ENCODED_MESSAGE

Validate the digit string format, but remember validation does not prove the account belongs to the consultancy. Open the final link and confirm the correct business account.

## 4. Contextual message rule

Build the message from the visitor's selected public content, never from sensitive visitor details.

- Global/home CTA: ask to speak with the consultancy.
- Service card/detail: name the exact service.
- Country page: name the country/destination.
- University card/detail: name the institution and country.
- Company documents page: use a general question about the displayed credentials only when useful.

Example draft:
Hello [Approved Business Name], I would like to discuss [Selected Service / University] in [Country]. Could you please share the next steps? Thank you.

Keep message text short, client-approved and URL-encoded. Never include passport numbers, date of birth, home address, grades, financial details, medical details or other personal data.

## 5. Placement and labels

Use visible labels such as “Chat on WhatsApp”, “Ask about this service”, “Ask about this university” or “Discuss this country”. On the Home page, show a concise “Talk to our team” WhatsApp section. In the footer, show only approved public WhatsApp, email and phone details.

Use one canonical configuration object/source for the business number, message templates and contact details. Do not duplicate hard-coded numbers across components. A sticky mobile CTA is optional and must not cover content, safe areas or the virtual keyboard.

## 6. Accessible external link

Use a normal anchor with descriptive visible text, keyboard focus, an approved WhatsApp icon and safe new-tab attributes where applicable. Do not use icon-only links. Email and telephone must use valid mailto: and tel: links.

Add a helper note where helpful: “WhatsApp opens with a draft message. Review it and press Send to contact our team.”

## 7. No automated messaging

Do not use WhatsApp APIs, browser automation, auto-send, fake submission handlers, fake success modals or CRM/database storage for this default pattern. Do not describe a CTA click as a completed enquiry. Analytics may record a WhatsApp CTA click, but not message content or a claimed send.

## 8. QA

- WhatsApp account and international number were confirmed by the client.
- Each service/university CTA includes the correct selected item in its draft.
- Country and institution data are correct.
- Prefilled text is URL-encoded and contains no sensitive information.
- Link opens the correct business chat.
- Visitor is told to press Send.
- Email, phone, map and social alternatives are correct.
- Keyboard, touch, mobile safe area and new-tab behaviour work.
- No Contact page exists unless requested; no forms or fake success states exist.
