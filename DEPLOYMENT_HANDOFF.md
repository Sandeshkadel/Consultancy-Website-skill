# Deployment, Security and Handover

## 1. Deployment philosophy

Choose a deployment method that matches the existing application and the client's actual hosting. Do not force a serverless platform, Docker, a CMS, a database or a new framework when the brief does not require it. Verify the hosting provider's supported runtime, build process, filesystem behaviour and form delivery options.

## 2. Environment configuration

Keep environment-specific configuration outside source code. Document variable names and purpose, never their secret values. Use the platform's secure environment settings for API keys, database credentials, SMTP credentials, OAuth secrets and webhook tokens. Never commit `.env`, production databases, private backups, session stores or uploaded private documents.

## 3. Forms and outbound services

Identify the actual email/form destination. Verify sender domain, DNS authentication and delivery provider when email is part of the flow. Use server-side validation, rate limiting and spam protection appropriate to the form. Do not put private SMTP/API credentials in frontend bundles. Do not show "sent" until the server/provider confirms receipt.

If a frontend-only enquiry generator creates a WhatsApp message, label the action accurately, such as "Open WhatsApp to send". The user must still complete the send in WhatsApp.

## 4. Data and privacy

Collect only the personal information needed to respond. Do not request passport scans or financial documents through an unprotected general enquiry form. Define who can access submissions, how they are retained and when they are deleted. Use TLS. Apply appropriate access controls and protect logs from recording private form contents unnecessarily.

## 5. Production preparation

- Confirm domain and DNS ownership/access process.
- Configure HTTPS and canonical production origin.
- Set environment variables securely.
- Configure form/email provider and verify sending/receiving.
- Add analytics only with appropriate privacy/consent treatment.
- Configure error logging and uptime monitoring where available.
- Generate production assets and verify cache strategy.
- Confirm redirect rules, 404 handling and sitemap.
- Back up current production site/configuration before any migration or replacement.
- Confirm rollback procedure.

## 6. Post-deployment checks

Check the real production domain, not only a preview URL. Test direct routes, assets, forms, map, email/phone/WhatsApp, social accounts, favicon, metadata, mobile layout, redirects and 404. Use a test submission agreed with the client. Do not send marketing emails or contact third parties as a deployment check.

## 7. Handover checklist

- [ ] Repository URL and active branch documented.
- [ ] Framework, runtime and package manager documented.
- [ ] Local setup/build/test commands documented.
- [ ] Hosting, domain and DNS responsibilities documented.
- [ ] Environment variable names documented (no secrets).
- [ ] Form and email delivery path documented.
- [ ] Content editing process documented.
- [ ] Asset replacement and favicon update process documented.
- [ ] Sitemap/SEO maintenance responsibility documented.
- [ ] Backup/restore and rollback notes documented.
- [ ] Known limitations and future work recorded.
- [ ] Client owns or has access to the required accounts and source files.

## 8. Change management

Use a staging preview for content/layout review where practical. Use branches and understandable commits. Keep production data and code changes separate. Never replace private hosting files such as generated rewrite configuration, environment settings or persistent database paths without a verified deployment plan and explicit approval.
