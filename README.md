# Active4Web — Google Ads Landing Page

Arabic (RTL) landing page for the Active4Web web-design offer, built to be the destination of the Google Ads campaigns.

## What's inside

| File | Purpose |
| --- | --- |
| `index.html` | The landing page (Arabic, RTL, mobile-first, no external libraries) |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms and conditions |
| `work-*.webp` | Real screenshots of three client sites used in the portfolio cards |

Everything is plain HTML/CSS with a small inline script for the WhatsApp form. There is no build step and no dependencies.

## Deploying

Serve the folder as a static site. The entry point is `index.html` at the root, so the site must be served with `/` mapping to `index.html`.

- No build command, no output directory, no environment variables.
- The pages must be served over HTTPS.
- No server-side code: the contact form opens WhatsApp with a prefilled message; nothing is stored.

## Notes

- Phone number used across the page: 01062371124.
- Prices and portfolio items are real; the page makes no ranking or delivery-time promises.
