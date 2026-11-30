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
- `favicon.ico`, `assets/favicon-32.png` and `assets/apple-touch-icon.png` are the
  site icon, cropped from the Delta Crayfish Club logo to the crayfish and dill.
- `CNAME`, `robots.txt`, `sitemap.xml` are infrastructure.

## DNS at Porkbun

Apex, four A records:

    185.199.108.153
    185.199.109.153
    185.199.110.153
    185.199.111.153

www, one CNAME pointing at `thewalruslives.github.io`.

## Ordering

Both "Place a deposit" buttons (hero and contact section) link to the Markit
product at https://markitai.com/e/i6pgqn8R75, which takes the $500 private
party deposit and the $100 box deposit.

## Dates calendar

The "Available dates" section is drawn by a short script in `index.html`. To
change dates, edit the `months` list under KRÄFTSKIVA CALENDAR: `partyDays` are
open party dates, `pickupDays` are box pickup / drop off days. Picking a date
opens an email to aaron@deltacrayfish.club with the date filled in.

## Open items

1. Add the Instagram handle once it exists.
