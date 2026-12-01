# Advisory Note — Responsive HTML Email

## Deliverables
- `newsletter.html` — responsive, table-based email markup.
- `assets/` — supplied logo, hero and three resource images; favicon.
- `favicon.ico` — root favicon copy for local browser previews.
- `preview/` — local destinations for CTA and footer links.
- `HTML_QA_Matrix.csv` — source inspection and visual QA checklist/results.
- `Compatibility_Report.csv` — browser visual checks and email-client test status.
- `evidence/` — supplied browser screenshots at 375px, 480px, 600px and 1200px.
- `RELEASE_CHECKLIST.md` — remaining steps before production sending.

## Implementation
The email uses nested presentation tables, inline base styles, a 600px maximum container, and responsive media queries at 600px and 480px. No external stylesheet, JavaScript, CSS Grid or Flexbox is used. The copy and markup are project-authored for this deliverable; no third-party email template was copied. Supplied image assets and existing newsletter copy have been retained.

## Local preview
Open `newsletter.html` in a browser from this folder. Relative image paths resolve from `assets/`. CTA and footer links intentionally point to local preview documents so reviewers can test them offline.

## QA and evidence
The evidence files are viewport screenshots supplied for review: 375px and 480px in Chrome, 600px in Chrome, and 1200px in Edge. They represent visual browser checks only. No automated overflow measurement, pixel-perfect comparison to source designs, or actual email-client rendering was performed.

## Before live distribution
Replace local preview links with client-approved public HTTPS destinations, host images on an authorized HTTPS server, and update image URLs. Test the resulting message in Gmail, Outlook and Apple Mail before sending. The current package is a local preview/review deliverable, not a production-ready campaign.
