# Metropolis Salon — Redesign Concept (MoinWeb)

**Status:** Local demo files only. No GitHub repo created, nothing pushed, nothing deployed to Netlify.

**Business:** Metropolis Salon — hair salon, 95 S. Church Ave., Fayetteville, AR 72701, USA.
**Official site:** http://www.metrosalon.com/ (http only, no SSL; footer "© 2014 Metropolis Salon").

## What this is

An **unsolicited redesign concept by MoinWeb** — not the official website of Metropolis Salon, and not affiliated with or endorsed by the salon. Every page carries that label in the top banner and the footer, with a link to https://moinweb.info.

## Pages

- `index.html` — Hero, services list, why-us, real public reviews, FAQ, visit/hours.
- `about.html` — Salon story, owner profile (Julie Keeran), team, how the salon works.
- `contact.html` — Phone-first booking, address/hours/directions, demo request form (does not send).

## Visual direction

Warm editorial salon look, deliberately different from the other redesign demos:

- **Palette:** warm cream `#F7F1E6`, deep ink `#221C17`, wine/oxblood accent `#7E2A33`, blush `#EAD9C8`, muted gold `#B98A2F` (ratings only). No purple/blue gradients, no glassmorphism.
- **Type:** Fraunces (display serif, with italics) + Manrope (body) + JetBrains Mono (eyebrow labels like `01 // SERVICES`).
- **Layout:** asymmetric hero with an arched SVG scissors-and-comb illustration, a tilted services marquee strip, numbered service rows (not card grids), a dark "why us" panel, oversized review quotes.
- **Motion:** IntersectionObserver staggered reveals, hover lift/underline micro-interactions, FAQ accordion, scrolling marquee. `prefers-reduced-motion` respected.
- **Icons:** custom SVG line icons only. Zero emoji.

## Facts used — and their sources

| Fact | Source |
|---|---|
| Address 95 S. Church Ave., Fayetteville, AR 72701; phone (479) 251-7500 | Salon site itself (browser.open, 30 Nov 2026) |
| No SSL (http only); footer © 2014; appointments page still shows COVID-era "not taking online appointment requests" message | Salon site itself (verified 30 Nov 2026) |
| Julie Keeran, owner; specialties: blondes, men's cuts, razor cutting, women's cuts; "boss lady supreme" / "razor cutting queen" | Salon site, Julie's profile page |
| Services: haircut, chemical services, brow & lip waxing, colouring, extensions, bridal party makeup, bridal portrait updo, special events | TopRatedExperts business listing (Metropolis-specific passage) |
| On-site stylists for weddings/events; men's & women's cuts, colour, makeup | SalonDiscover review by Jason Hudson |
| Hours Tue–Fri 9 AM–6 PM, Sat 9 AM–3 PM, Sun/Mon closed | SalonDiscover listing (directory, not the salon's own site — flagged on-page as "confirm by phone") |
| Rating 4.7/5 | TrustReviewers 4.7/68, SalonDiscover 4.7/84, Facebook 4.7/73 — stated as an average across listings, never as a single invented figure |
| Reviews quoted (Jon Tomandao, Andy Mac, Jennifer Miller, Jason Hudson) | TrustReviewers / SalonDiscover / ManeReviews — quoted with attribution and source; shortened with ellipses where noted |
| Early days near the Walton Arts Center; moved to Church Ave. by 2010 | Public reviews (Jason Hudson; MerchantCircle review, Aug 2010) |
| Street parking + private lot; wheelchair accessible | BestProsInTown listing tips |
| Beer/wine/coffee/soda while waiting; calm atmosphere | Public reviews (Jennifer Miller, Andy Mac, Corey DeAngelis) |

## Deliberately left out / unverified

- **Prices:** no prices are published anywhere for this salon — none are shown. The site says so openly and tells visitors to call for a quote.
- **Email address:** none is published on the salon's site or in any verifiable directory. A people-search aggregator shows julie@metrosalon.com, but that is not a verifiable business source — it is NOT used. The contact form is therefore demo-only and clearly says it does not send.
- **Owner surname spelling:** the salon's site says **Keeran**; the BBB listing says **Keeren**. The site's spelling is used, and the discrepancy is noted on the About page.
- **Team roster:** only Julie is on the salon's own site. Scarlett Howell, Edith Romero, Jess Brodnax, Jordan Johnson and Clair Reyenga come from directories/reviews; the About page says the roster may have changed and to confirm by phone.
- **"Featured in Elle Magazine" / "top 100 salons in America, 6th year":** appears only in a secondary directory (TopRatedExperts) and could not be verified — NOT used on the site.
- **Photos:** the salon's own photos ARE used — 4 interior/exterior shots + Julie's portrait, downloaded from metrosalon.com/images/ into `assets/images/` (never hotlinked, no stock photos, no other business's photos). Sizes: 900px wide, ~42–85 KB each; Julie's portrait is the site's own 100×140 PNG (7 KB). The old blue-gradient background (`bg-02.jpg`) and logo GIFs were NOT used — not real photos. See "Photo credits" below.
- **Critical reviews exist** (e.g. a cancelled-appointment complaint, a colour complaint) — the homepage notes honestly that not every public review is glowing.

## Self-review (pro-website-design-standards checklist)

- [x] No generic AI-template section; distinct palette/type/layout per this business
- [x] Zero emoji; all icons are SVG
- [x] Copy is specific and sourced; no invented numbers, reviews or prices
- [x] Staggered reveals, hover states, reduced-motion respected
- [x] Display/body type pairing with visible scale
- [x] Mobile-first CSS (360px / 768px / 1280px breakpoints, no horizontal scroll)
- [x] One h1 per page, semantic HTML5, focus states, aria on accordion/menu
- [x] Unique title/meta/OG + JSON-LD (HairSalon) per page; internal links valid
- [x] Disclaimer banner + footer on every page, linking to moinweb.info
- [x] No copied text blocks; photos are the salon's own, downloaded locally — no hotlinked images, no stock photos
- [ ] Live check still to do after Netlify publish: every page loads 200, no console errors, mobile check, all links work (parent agent to verify)

## Photo credits (all from the salon's own site, http://www.metrosalon.com/)

| File | Source URL | Shows | Used on |
|---|---|---|---|
| `assets/images/salon-floor.jpg` | http://www.metrosalon.com/images/int-art-01.jpg | Styling floor — chairs, mirrors, product shelves | index.html, Visit section |
| `assets/images/salon-stations.jpg` | http://www.metrosalon.com/images/int-art-04.jpg | Styling stations — tall mirrors, tool cabinets | index.html, Visit section |
| `assets/images/salon-dryers.jpg` | http://www.metrosalon.com/images/int-art-03.jpg | Drying area — black leather chairs, hood dryers | about.html, Story section |
| `assets/images/julie-keeran.png` | http://www.metrosalon.com/images/julie.2018.png | Julie Keeran, owner (100×140 portrait) | about.html, owner card |
| `assets/images/salon-exterior.jpg` | http://www.metrosalon.com/images/int-art-02.jpg | Red-brick building exterior, "METROPOLIS hair salon" sign, door 95 | contact.html, Find the salon |

Not used: `images/bg-02.jpg` (plain blue gradient, not a photo), `metro-logo.gif`, `blue-arrow.gif`, `rule.gif` (decorative). The salon's site has no hair-work/result photos or other stylist portraits.
