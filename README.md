# Turnkey Sites

**Launch faster. Sell smarter.** Premium pre-built websites for ambitious entrepreneurs & agencies.

Turnkey is a storefront for ready-made small-business websites. Visitors browse the catalog, open a fully clickable live demo of each site, compare the two packages (Template only or Done for you), and can request a custom-built website.

## What's in the shop

| Site | Built for | Highlights in the demo |
|---|---|---|
| Smile | Dentists and dental clinics | Services, insurance checker, new patient forms, online booking |
| Trade | Plumbers, electricians, HVAC | 24/7 emergency bar, service area checker, reviews, quote form with photo |
| Keystone | Real estate agents | Listings with filters, mortgage calculator, neighbourhood guides, home value form |
| Vow | Wedding planners and venues | Filterable gallery, packages, date checker, inquiry form |
| Haven | Therapists and counselors | Specialties, fees and insurance checker, free consult booking |
| Tidy | Landscapers and cleaners | Before/after slider, service area checker, quote form |
| Roam | Food trucks and coffee carts | This-week locations, order-ahead cart, catering form |
| Gather | Churches and nonprofits | Events with RSVP, online giving, volunteer sign-up |

The demos also include Harbor (restaurants), Bloom (salons), Ledger (accountants), Frame (photographers), Stride (gyms) and Hearth (bakeries). Add them to `sites.json` to list them.

## Files

- `index.html`: the whole site (shop, listings, live demos, custom-website page, admin) in one file. All illustrations are drawn in code as SVG.
- `sites.json`: the catalog. Edit names, prices, colors, pages and descriptions here.
- `hero.jpg`: the homepage background image.

## Running it

It's a static site with no build step. Open it through any web server, for example:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

To put it online, enable **GitHub Pages** in this repository's settings (Deploy from branch → `main` → `/ (root)`).

## Notes

- Outside Claude, the catalog loads from `sites.json`. The built-in admin page (add, edit and delete sites) only works in the Claude-hosted version, which saves the catalog online. Here, edit `sites.json` instead.
- Checkout and the forms inside the demos are for show. Connect a payment provider (Stripe, Lemon Squeezy) before selling.
- Custom website requests are prepared as an email to harleyloft47@gmail.com for the visitor to send.

Illustrations are original artwork made for this project.
