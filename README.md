# M DOT SOFT Official Website

A responsive static website for M DOT SOFT. Includes:
- Home/hero section and company positioning
- Services: websites, Android apps, custom software, cloud integrations
- Software product showcase
- Academy/courses section
- Portfolio, about and contact inquiry form
- Mobile navigation and responsive layout

## Deploy to GitHub + Cloudflare Pages

1. Extract this ZIP.
2. Create a GitHub repository named `mdot-soft-website`.
3. Upload **all files and folders inside** this extracted folder to the repository root (not the ZIP itself).
4. In Cloudflare, open **Workers & Pages → Create → Pages → Connect to Git**.
5. Select `mdot-soft-website`.
6. Framework preset: **None**.
7. Build command: leave blank.
8. Build output directory: `/` (or `.` if the dashboard requires it).
9. Save and deploy.

## Important configuration
- The contact form opens the visitor's email app and prepares an inquiry addressed to `mdothelp@gmail.com`. It does not send silently.
- Replace the email in `script.js` if your official inquiry email changes.
- Product cards are showcase pages/sections, not yet connected to subscriptions, checkout, course enrollment or customer accounts. Those require backend/payment integration in a later phase.
- Fonts are loaded from Google Fonts; system fallbacks are included.

## Local preview
Open `index.html` in a browser.
