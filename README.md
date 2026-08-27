# JT Halo Healthcare — Website

Marketing site for JT Halo Healthcare, a behavioral / mental health practice.
Static HTML/CSS/JS, deployed on Vercel.

- **Live:** https://jthalohomecare.vercel.app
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

## Deploy

Pushes to `main` auto-deploy to production once the Vercel project is
connected to this repo (Vercel dashboard → Project → Settings → Git).
Manual deploy: `npx vercel --prod` from the repo root.

## Pending client content

- Provider name, credentials, bio, real headshot (current portrait is a
  labeled stock placeholder — must be replaced before launch)
- Booking URL (all "Book appointment" buttons currently go to /contact)
- Phone, email, Instagram, licensed states
- Confirmed insurance list
