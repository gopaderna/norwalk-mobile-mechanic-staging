# Norwalk Mobile Mechanic: Rank & Rent Site

A static, SEO-ready site with 22 pages. It builds into `docs/`, and GitHub Pages serves that folder.

## Pages
- Homepage targets **"mobile mechanic Norwalk CA"**
- About, Contact (quote form)
- Services hub + 8 service pages: brakes, battery, check engine light, oil change, starter/alternator, pre-purchase inspection, AC, cooling system
- Service areas hub + 9 city pages: Cerritos, Downey, Santa Fe Springs, Bellflower, La Mirada, Artesia, Whittier, Lakewood, Hawaiian Gardens
- `sitemap.xml`, `robots.txt`, `404.html`

## SEO built in
Unique title, meta description and H1 on every page, canonical tags, Open Graph tags, AutoRepair/LocalBusiness + Service + FAQPage + BreadcrumbList schema, visible breadcrumbs, heavy internal linking (service ⇄ city), responsive lazy-loaded Pexels images with alt text, a click-to-call button on every page, and a sticky mobile call bar.

## Staging vs. production
`python3 build.py` makes a **staging** build: every page has `noindex, nofollow`, robots.txt blocks all crawlers, and a yellow staging bar shows at the top.

To go live:
1. In `build.py`, set `PROD_URL` to your real domain.
2. In `content.py`, set `PHONE`/`PHONE_TEL` to the tracking number (the current `555-555-555` is a placeholder) and `EMAIL`.
3. Run `python3 build.py --prod`, then commit and push.
4. Add a `CNAME` file in `docs/` with your domain, then point DNS at GitHub Pages.
5. Submit `sitemap.xml` in Google Search Console and create a Google Business Profile.

## Hosting on GitHub Pages
In the repo, go to **Settings → Pages → Source: Deploy from a branch → `main` / `/docs`**.
Staging URL: https://gopaderna.github.io/norwalk-mobile-mechanic-staging/

## Contact form
GitHub Pages can't process forms. Create a free form at formspree.io, then replace `YOUR_FORM_ID` in `build.py` and rebuild.

## Before renting
Copy is kept generic on purpose: no fake reviews, licenses or years in business. Add real details (license, warranty, reviews, owner bio) from the business that rents the site.
