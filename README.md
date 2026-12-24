# RMBS Property Care Website

Responsive static website for RMBS Property Care with black-and-white styling.

## Included
- `index.html` — home, services, about, why-us, contact and quote form
- `styles.css` — responsive design for desktop and mobile
- `script.js` — mobile menu and email-based quote enquiry form
- `favicon.svg` — RMBS browser icon

## Deploy using Cloudflare Pages
1. Cloudflare dashboard → Workers & Pages → Create application → Pages.
2. Choose **Connect to Git** and select `rudihattingh/rmbs-property-care-website`.
3. Framework preset: **None** / static HTML.
4. Build command: leave blank.
5. Build output directory: `/` (repository root).
6. Deploy.
7. In the Pages project, add custom domains `rmbspropertycare.co.za` and `www.rmbspropertycare.co.za`.

The quote form opens the visitor's email app and pre-fills an enquiry to `info@rmbspropertycare.co.za`; it does not send to a server itself. Confirm the exact service list and service area before launch. The hero artwork is a CSS illustration and can later be replaced with the official logo and real project photos.
