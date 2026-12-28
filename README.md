# Brand Like A Girl — book site (brandlikeagirl.com)

Production files for the standalone book site for *Brand Like A Girl: Setting the Stage for Success* by Julie M. Adams (Big Hook Media, December 2024). Approved by Julie Dec 28, 2026 from the preview draft (Space: `brand-like-a-girl-book-site-draft`), with the line "because modern branding starts with thinking (and branding) like a girl." italicized.

## Contents

- `index.html` — the complete one-page site (self-contained; styles inline).
- `images/brand-like-a-girl-cover-yellow.jpg` — the book cover, referenced locally by `index.html` and by the Open Graph tags.

## Deployment

- Deploys as a **static site to its own Netlify project** (not the julie-adams.com project).
- At launch, **brandlikeagirl.com must be detached from the julie-adams.com Netlify project (`julieadamsmsdm`) and attached to the new project**. Until that move, the domain serves the julie-adams.com site as an alias.
- Tracking: `index.html` carries Google Tag Manager container **GTM-5KM7HHWK**, which holds Julie's **single HappierLeads pixel** (her AppSumo plan allows one pixel — do not add a second tracker or a second HappierLeads install anywhere).

## Launch checklist

1. Create a GitHub repo for the site and push these files. Note: the cover image is binary — the GitHub connector cannot push binaries, so `images/brand-like-a-girl-cover-yellow.jpg` must go through the GitHub web UI.
2. Create the new Netlify project from the repo (static, no build command; publish directory = repo root).
3. Detach brandlikeagirl.com from the julie-adams.com Netlify project and attach it to the new project; confirm DNS/SSL resolves.
4. Verify live:
   - Page renders at https://brandlikeagirl.com/ with the italic line in the About section.
   - Cover serves as `image/jpeg` at /images/brand-like-a-girl-cover-yellow.jpg.
   - Kit reader-list form loads (Kit Form A, julie-adams.kit.com/d752bfd3d3).
   - Both buy buttons point to https://www.amazon.com/dp/B0DR9J4MKT.
   - GTM-5KM7HHWK fires (HappierLeads pixel active under the julie-adams.com property).

Nothing here has been pushed, deployed, or DNS-changed yet — this folder is staging only.
