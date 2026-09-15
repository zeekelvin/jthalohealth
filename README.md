# JT Halo Healthcare: Website

Marketing site for JT Halo Healthcare, a behavioral / mental health practice.
Static HTML/CSS/JS, served from Cloudflare Workers static assets.

- **Production:** <https://jthalohealthcare.com> (+ www), Cloudflare Worker `jthalohealth`
- **Staging:** <https://staging.jthalohealthcare.com>, Worker `jthalohealth-staging` (sent `X-Robots-Tag: noindex` via `_headers`)
- **Legacy preview:** <https://jthalohomecare.vercel.app>
- **Design:** brand navy + gold, from the client logo (assets/jthaloh.png). Fraunces / Karla / IBM Plex Mono via Google Fonts.

## Structure

```text
index.html            Homepage (includes MedicalBusiness JSON-LD)
about.html            Practice + provider
services.html         Services detail
conditions.html       Conditions treated
contact.html          Contact / booking
privacy.html          Privacy policy
terms.html            Terms of use
accessibility.html    Accessibility statement
disclaimer.html       Medical disclaimer (incl. photography clause)
404.html              Not-found page (served with a 404 status)
css/styles.css        Shared stylesheet
js/site.js            Nav, reveal animations, stats counter, contact-form mailto handoff
assets/               Logos, favicons, og image, self-hosted stock photos
_headers              Security headers (CSP etc.) + staging noindex
robots.txt            Allows crawling; points at sitemap.xml
sitemap.xml           Nine indexable pages
wrangler.jsonc        Worker config (clean URLs, 404 page, staging/production envs)
.assetsignore         Keeps repo files out of the served assets
vercel.json           Clean URLs for the legacy Vercel preview
```

## Deploy (CI pipeline)

Push to `main` and GitHub Actions deploys **staging** automatically, then
pauses on the protected `production` environment. Approve the run in the
Actions tab to deploy **production** (jthalohealthcare.com + www).

Secrets required in the repo: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
Config lives in `wrangler.jsonc`. Vercel also still auto-deploys `main` as a legacy preview.

Local preview: `npx wrangler@4.127.0 dev` (serves clean URLs, the 404 page and `_headers` exactly as production does).

## Notes for content changes

- **Content Security Policy** (`_headers`) only allows images from this origin.
  Add new photos under `assets/` rather than hotlinking; if a third-party embed
  (scheduling widget, analytics) is added, extend the CSP in the same file.
- **Provider photo:** the "Meet the provider" sections on `index.html` and
  `about.html` show a branded emblem panel (`<div class="visual brand-panel">`).
  When the headshot arrives, replace that block with
  `<div class="visual"><img src="/assets/provider.jpg" alt="Josephine Osemwegie, PMHNP-BC" loading="lazy"></div>`.
- **Booking link:** every "Book appointment" button goes to `/contact`; the
  "Schedule an appointment" button on the contact page dials the office. Swap the
  hrefs to the scheduling URL once it exists.
- **Contact form:** there is no form backend yet. Submitting opens the visitor's
  email app with the message pre-filled (via `js/site.js`; plain `mailto:`
  without JS). Replace with a real endpoint (Cloudflare Email Service Worker or a
  HIPAA-conscious form provider) before relying on it.

## Pending client sign-off before launch

- Attorney review of privacy, terms, accessibility and disclaimer pages
  (effective date currently set to September 15, 2026; governing law and record
  retention reference Massachusetts).
- Confirm the accepted-insurance list on the homepage and services page.
- Confirm the homepage stats (500+ lives supported, 98% satisfaction, 24h
  response, 10+ years) and the three testimonials are real and consented, or
  remove them.
- States where the provider is licensed for telehealth (copy currently says
  "a state where your provider is licensed").
- Self-pay rates, cancellation / no-show policy, office hours (all currently
  described as "available on request" / "provided at intake").
- Provider headshot, booking URL, form backend (see above).
