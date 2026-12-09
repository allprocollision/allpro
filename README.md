# All Pro Collision website

Static site, no build step. Live at https://allproatl.com, served by GitHub Pages from the `main`
branch of `allprocollision/allpro` (custom domain set in `CNAME`; DNS at GoDaddy: apex A records to
GitHub's 185.199.108-111.153, `www` CNAME to `allprocollision.github.io`, which redirects to the apex).

- `index.html` – public site (SEO meta, AutoBodyShop + FAQPage structured data)
- `styles.css`, `assets/` – shared styles, logos
- `robots.txt`, `sitemap.xml`, `llms.txt` – crawler and AI-search files

## Still to do
1. Phone, address and email come from the owner's email signature. Hours match the Google listing. Still to confirm (search `TODO-NAP`):
   the street address and city (the Google listing says "3588 Oakcliff Rd, Atlanta"; the site says
   "3588 Oakcliff Rd STE B, Doraville, GA 30340"). All details must match the Google Business Profile exactly.
2. Confirm the claims in the copy: free estimates, all insurers, the six services, hours.
3. Add before/after photos (instructions in the `PHOTOS` comment in `index.html`).
4. Set `FORM_ENDPOINT` at the bottom of `index.html` so estimate requests are delivered without
   opening the visitor's email app.

## Reviews
The reviews band on the homepage holds eight real Google reviews, copied word for word. The 4.8 rating and
56-review count were read from the Google listing on 2026-11-18 and are typed into `index.html` and `llms.txt`;
update them by hand when they change.
