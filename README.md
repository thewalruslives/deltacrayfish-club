# deltacrayfish.club

Single page site for Delta Crayfish Club. The Nordic kräftskiva, sold as a cold
drop off box or a private party, Bay Area, August season.

## Hosting

GitHub Pages, served from the `main` branch root. No build step, no framework.
The `CNAME` file holds the custom domain. Do not delete it. Pages rewrites that
file whenever the domain setting changes, and losing it drops the domain.

## Files

- `index.html` is the whole site. Markup, styles and content in one file.
- `assets/hero.jpg` is the photo band under the header. Landscape, about 2048px wide.
- `CNAME`, `robots.txt`, `sitemap.xml` are infrastructure.

## DNS at Porkbun

Apex, four A records:

    185.199.108.153
    185.199.109.153
    185.199.110.153
    185.199.111.153

www, one CNAME pointing at `thewalruslives.github.io`.

## Open items

1. Replace `assets/hero.jpg` with a kräftskiva table shot. Cold crayfish on paper
   with dill. The current photo is a live rinse and reads as a hot boil, which
   argues against the copy.
2. Paste the Markit order link in the two places marked PASTE MARKIT LINK HERE.
3. Add the Instagram handle once it exists.
4. Decide the contact address. The page currently lists a mailbox on another
   domain.
