# JT Halo Healthcare — Website

Marketing site for JT Halo Healthcare, a behavioral / mental health practice.
Static HTML/CSS/JS, deployed on Vercel.

- **Production:** <https://jthalohealthcare.com> (+ www) — Cloudflare Worker `jthalohealth`
- **Staging:** <https://staging.jthalohealthcare.com> — Worker `jthalohealth-staging`
- **Legacy preview:** <https://jthalohomecare.vercel.app>
- **Design:** brand navy + gold, from the client logo (assets/jthaloh.png). Fraunces / Karla / IBM Plex Mono via Google Fonts.

## Structure

```
index.html            Homepage
about.html            Practice + provider
services.html         Services detail
conditions.html       Conditions treated
contact.html          Contact / booking
privacy.html          Privacy policy
terms.html            Terms of use
accessibility.html    Accessibility statement
disclaimer.html       Medical disclaimer (incl. photography clause)
css/styles.css        Shared stylesheet
js/site.js            Nav, FAQ accordion, stats counter
vercel.json           Clean URLs (/about instead of /about.html)
```

## Deploy (CI pipeline)

Push to `main` → GitHub Actions deploys **staging** automatically, then
pauses on the protected `production` environment. Approve the run in the
Actions tab to deploy **production** (jthalohealthcare.com + www).

Secrets required in the repo: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
Config lives in `wrangler.jsonc`; `.assetsignore` keeps repo files out of
the served assets. Vercel also still auto-deploys `main` as a legacy preview.

## Pending client content

- Provider name, credentials, bio, real headshot (current portrait is a
  labeled stock placeholder — must be replaced before launch)
- Booking URL (all "Book appointment" buttons currently go to /contact)
- Phone, email, Instagram, licensed states
- Confirmed insurance list
