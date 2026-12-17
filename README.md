# Kevin's Auto Shop: demo site

Demo website concept for **Kevin's Auto Shop**, 40217 Industrial Park Cir, Georgetown, TX 78626, (512) 508-5141. Google: 4.9 from 93 reviews. No website, checked 2026-12-17 (Facebook page only).

## Pain points it answers
- Near-perfect rating only visible on Maps: rating up front, review wall, "three promises" built from what reviewers say (diagnoses it himself, price first, plain explanations).
- Reviews describe Kevin overturning other shops' diagnoses: a **"second opinion"** call-to-action and an appointment form with "second opinion" as an option.
- Industrial-park location is easy to miss: directions button and confirmation-text note.

## Look
Friendly and trust-first: Young Serif + Manrope, cool paper, navy, workshop orange. "A note from Kevin" card.

## Photos
All 3 from the public Google Maps listing (storefront, sign, street view). The sign says "Foreign & Domestic, VW Specialist", now on the site.

## To confirm (marked * on the site)
- The "note from Kevin" wording; 15+ years; brakes, suspension, A/C, electrical, pre-purchase inspections; a landmark for the unit.

## Built in
- **Live open/closed status** and today highlighted in the hours table, computed in Central Time. The owner edits one file: `data/hours.json` (holidays and a banner notice go there too).
- **Motion:** staggered scroll reveals and count-up numbers, all switched off under `prefers-reduced-motion`.
- **Accessibility:** semantic landmarks, skip link, keyboard menu (Escape closes), labelled form with inline errors, AA contrast. axe-core scan: 0 violations on desktop and mobile.
- **Security:** strict Content-Security-Policy (no inline script/style, no third-party hosts), self-hosted fonts (OFL licenses in `assets/fonts/`), headers in `_headers` (Netlify/Cloudflare) and `vercel.json`. The form has a honeypot and client-side checks; it is demo-only and sends nothing. Wire it to a real endpoint and validate on the server before launch.

Plain HTML, CSS and JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
