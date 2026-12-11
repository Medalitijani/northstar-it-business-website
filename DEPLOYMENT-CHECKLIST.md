# Deployment, security, and privacy checklist

This checklist is for the Northstar IT demonstration website. It does not claim that the site is a registered business or that legal compliance has been established.

## Before a public launch

- [ ] Confirm the legal identity and contact details of the actual website operator.
- [ ] Replace the demonstration brand details only if the real operator authorizes it.
- [ ] Configure the production domain and update canonical URLs, sitemap, and robots directives.
- [ ] Review all French, English, and Arabic content, including right-to-left layout.
- [ ] Test navigation and forms at mobile, tablet, and desktop widths.
- [ ] Verify keyboard navigation, visible focus, labels, contrast, and meaningful alternative text.
- [ ] Verify response headers include X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy, and Strict-Transport-Security.
- [ ] Confirm external assets and fonts are permitted and loaded reliably.

## Contact form and email delivery

- [ ] Keep `RESEND_API_KEY` in the Netlify environment only; never commit it or expose it in browser code.
- [ ] Set `CONTACT_TO_EMAIL` to an inbox controlled by the real operator.
- [ ] Set `CONTACT_FROM_EMAIL` to an address on a domain verified with the email provider.
- [ ] Set `ALLOWED_ORIGINS` to exact production origins; do not use a wildcard.
- [ ] Test a valid submission and verify delivery at the destination inbox.
- [ ] Test malformed input, missing fields, overlong fields, honeypot submissions, and disallowed origins.
- [ ] Confirm the code-based Netlify rate-limit rule is recognized in the deploy's post-processing log (5 requests per 60 seconds per client IP and domain). The rule is configured on the function export, not in netlify.toml.
- [ ] Review Netlify function logs for rejected requests and monitor legitimate submission failures after release.
- [ ] Define how enquiries are accessed, retained, exported, and deleted.

Do not change the existing Netlify Function or its environment-variable contract as part of visual or documentation work without a separate review and regression test.

## Privacy notice

Complete the privacy page only after confirming:
- The controller/operator identity and contact details.
- Every field collected by the form and the purpose for each field.
- The applicable legal basis and user rights, following qualified local review.
- The actual hosting, email, analytics, and other service providers.
- International transfers, if any, and applicable safeguards.
- Retention periods and the process for deletion or access requests.
- Whether cookies or analytics are introduced and what consent controls are required.

Do not claim that data is encrypted, automatically deleted, or retained for a particular period unless the implementation and provider settings establish that fact.

## Terms and site information

- [ ] Confirm the publisher identity and legal information required for the real operator.
- [ ] Define the actual scope and limitations of any services offered.
- [ ] Review intellectual-property ownership and third-party asset licences.
- [ ] Confirm the applicable governing law and dispute process with qualified counsel.
- [ ] Keep the terms consistent with the actual service and contact-form behavior.

## Release verification

Record the date, deployment URL, commit, browser/device coverage, form test result, and any outstanding issues. A checklist item should be marked complete only when evidence is available.
