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
| Torque | Auto repair shops | Priced service menu, service booking, reviews |
| Counsel | Law firms | Practice areas, attorney profiles, legal guides, free consultation booking |
| Paws | Pet groomers and vets | Services, pet gallery, team, booking by pet type |
| Stay | B&Bs and inns | Rooms with nightly rates, gallery, local guide, direct booking |
| Mentor | Coaches and consultants | Coaching packages, testimonials, blog, free call booking |

The demos also include Harbor (restaurants), Bloom (salons), Ledger (accountants), Frame (photographers), Stride (gyms) and Hearth (bakeries). Add them to `sites.json` to list them.

## Each site's own spot

Every site in the shop also lives in its own folder under `sites/` as a complete, standalone website with its own address:

- All sites: https://harleyloft47-king.github.io/turnkey-sites/sites/
- Example: https://harleyloft47-king.github.io/turnkey-sites/sites/smile/

Each `sites/<name>/index.html` holds that site's settings (colours, font, headline, menu) and all of its content (services, prices, team, FAQs and so on), so changing one site never touches the others. The shared `sites/engine.js` and `sites/site.css` draw the pages, pictures and features (booking, cart, gallery, calculators). Every page has its own link, such as `sites/trade/#service-areas`.

## Files

- `index.html`: the whole site (shop, listings, live demos, custom-website page, admin) in one file. All illustrations are drawn in code as SVG.
- `sites.json`: the catalog. Edit names, prices, colors, pages and descriptions here.
- `team.json`: the people on the **Our team** page. Each person gets an illustrated portrait, a bio, skills and a Contact button that emails them directly.
- `theme.json`: the site's colours and corner style. Use `"preset": "default"` (follows each visitor's light or dark mode), or set your own, for example:
  `{"preset": "custom", "bg": "#120C22", "card": "#1E1636", "ink": "#F1ECFF", "acc": "#7CF5C4", "corners": "soft"}`.
  `corners` is `round`, `soft` or `sharp`. The admin page on the Claude version lets you try themes visually and copy the colours.
- `custom.json`: your own photos for each site. Put the photos in `photos/<site>/` (for example `photos/torque/hero.jpg`) and list them here: `{"torque": {"photos": {"hero": "photos/torque/hero.jpg", "o00": "photos/torque/oil.jpg"}}}`. Picture names match the labels on the admin Customize page (hero = homepage main picture, story = About us picture, o00 = first service, t0 = first team member).
- `addons.json`: the add-ons customers can pick on every site's page (name, description, price, and `per`: `once` or `month`).
- `hero.jpg`: the homepage background image.

## Adding someone to the team

Open `team.json` on GitHub, click the pencil icon, and copy an existing entry:

```json
{
  "id": "maya-lopez",
  "name": "Maya Lopez",
  "role": "Web designer",
  "email": "maya@example.com",
  "bio": "A sentence or two about them.",
  "skills": ["Branding", "Photos"],
  "skin": "tan",
  "hair": "black",
  "style": "long",
  "color": "#B76E79",
  "order": 2
}
```

- `id`: lowercase letters, numbers and dashes only, different for each person.
- `skin`: light, fair, medium, tan, brown or deep. `hair`: black, brown, auburn, blonde, red or grey. `style`: short, long, bun or curly. `color`: their shirt colour.
- `order`: lower numbers show first.
- `photoPath` (optional): a photo to show instead of the illustrated portrait. Upload the image into a `photos` folder in this repository (Add file → Upload files), then set `"photoPath": "photos/maya.jpg"`. JPG, PNG or WebP; a head-and-shoulders shot works best.

Commit the change and the page updates within a couple of minutes. Messages to a team member are prepared as an email to them, with a copy to the owner.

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
- Custom website requests are prepared as an email for the visitor to send: to the builder they picked (with a copy to harleyloft47@gmail.com), or to harleyloft47@gmail.com if they leave it to whoever's available.

Illustrations are original artwork made for this project.
