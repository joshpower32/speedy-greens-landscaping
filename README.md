# Speedy Greens Landscaping — outreach demo

A free outreach demo for **Speedy Greens Landscaping** ("Speedy Greens Commercial &
Residential Landscaping" — 212 Alderlea Ave, Hamilton/Mount Hope, ON L0R 1W0 —
(905) 977-0370, 4.1★/36 reviews on Google). Built as a static site — pure HTML, CSS,
and JavaScript, zero build step.

**Live demo:** https://joshpower32.github.io/speedy-greens-landscaping/

---

## Important: verify "no website" before pitching this one

`speedygreenslandscaping.com` shows up as their "website" in some directory listings,
**but it's a parked/expired domain** running a generic lawn-care lead-gen template with
a different phone number ((877) 785-0302, not their real (905) 977-0370) and the text
"Domain for sale" in the page footer — it is NOT their real site. Confirmed by visiting
the URL directly on 2026-07-09. Their only real web presence is Instagram
(@speedygreenslandscaping) and Facebook. **Still, double-check this yourself before
sending the pitch** — this exact kind of mix-up (assuming no website when one exists)
already caused a real embarrassing pitch to go out once this session (Edge's Roofing).

## What's real vs. placeholder

**Real (confirmed via Google Maps, Yelp/MapQuest/YellowPages directory listings, and their own Instagram bio):**
- Business name, address, phone, hours (Mon–Sat 9am–5pm)
- 4.1★ / 36 reviews on Google
- Services, verbatim from their Instagram bio: "Weekly Grass Cuts - Starting @
  $139/Month," "Landscaping, Snow Removal, Cleanups, Fences & Decks" — the SERVICES
  array only lists these, deliberately
- Instagram: @speedygreenslandscaping, 244+ followers, 44 posts (very active, good
  social proof — linked from the hero, reviews, and footer)

**Photos are Pexels stock, NOT real** — unlike the two Beecroft & Sons sites, this one
couldn't get real photos wired in. Speedy Greens has an excellent, very active
Instagram with real job photos (striped lawns, garden beds, a snow plow truck, a fence
install), but Instagram serves images via signed CDN URLs (`scontent.cdninstagram.com`)
that 403 without the full signed query string — neither WebFetch nor the browser tool
could extract a working direct URL. If you want real photos on this one, the fastest
path is manually saving a few images from Instagram yourself and dropping them in an
`assets/` folder, then wiring them in via each item's `image:` field in `app.js`.

**No real email found** — `CONFIG.contactEmail` is a placeholder
(`hello@speedygreenslandscaping.example`, `.example` TLD so it's not a real address).
The quote form falls back to opening the visitor's email app either way.

## What's on the site

- **Hero** with real tagline (borrowed from their own IG captions), click-to-call, Instagram link
- **Trust strip** — 4.1★ Google (36 reviews), weekly cuts from $139/mo, 244+ IG followers, any size property
- **Services** — Weekly Lawn Care, Landscaping & Cleanups, Snow Removal, Fences & Decks (each opens a detail card)
- **Recent projects** gallery — filterable by category, click any photo to enlarge
- **Full-bleed parallax banner**
- **How it works** — 4-step process
- **Reviews** — honest 4.1★/36-reviews framing, no fabricated quote, links to Instagram
- **Free-estimate request form** — emails the lead once a Web3Forms key + real email are set
- SEO: `LocalBusiness` structured data, Open Graph tags, semantic HTML

## Tech

| File | Purpose |
|------|---------|
| `index.html` | Page structure and content |
| `styles.css` | All styling (CSS custom properties in `:root` for easy theming) |
| `app.js` | Data arrays (services, projects, photos) + all interactivity |
| `fx.js` | Reusable scroll-reveal / tilt / parallax effects |
| `three-scene.js` | three.js hero particle effect |
| `favicon.svg` | Site icon |

## Run locally

```bash
python3 -m http.server 5720
# then open http://localhost:5720
```

## Going live — before pitching further or signing them

1. **Confirm no real website** yourself (see warning above) before sending any pitch.
2. **Get a real email** and real job photos from them directly.
3. **Lead delivery:** create a free key at [web3forms.com](https://web3forms.com) with their email, then paste it into `CONFIG.web3formsKey` in `app.js`.
4. **Custom domain** (optional).

## Deploy (GitHub Pages)

Settings → Pages → Source: `main` branch, root folder.

---

_Site by [Power Studio](https://joshpower32.github.io/Power-Studio-Storefront/) — clean, mobile-friendly websites for local Hamilton businesses._
