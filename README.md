# Bayou Tinting & Detailing — demo site

**Live:** https://wilsoninnovations.net/bayou-tinting-detailing/
**Business:** Bayou Tinting & Detailing — auto window tinting & detailing
**Address:** 8100 Park Blvd Ste 200, Pinellas Park, FL 33781 (Pinellas County)
**Phone (GBP, used everywhere):** (727) 544-2886 → tel:/sms:+17275442886
**Rating shown:** 4.9 ★ across 203 Google reviews (≥4.4, so displayed)
**Hours:** Mon–Sat 8:00 AM – 5:00 PM, Sun closed (normal — shown as-is)

## Design system
- **Tier 2 — Showpiece / Night Shift** (auto tint + detailing = image trade)
- **Fonts:** Holtwood One SC (display) + Public Sans (body) — per manifest; no tint sibling uses this pair
- **Palette:** "Bayou Smoke" — deep near-black/charcoal canvas (#060d0b) with a **muted teal-green** accent
  (#28bda2 → #42dcbb → #41c47f). Distinct from every tint sibling: thee-tint-shop amber-gold,
  nicks electric-blue, richie ice-blue, big-boys solar amber, imperial/mr-tint/gulf-coast, etc.
- Living teal-green aurora blobs + film grain, gradient headline fills, glass cards, animated
  shine-sweep CTAs, one-shot blur scroll reveals (all motion gated behind prefers-reduced-motion).

## Photos — 100% the business's OWN Google Business Profile photos (zero stock, zero collision risk)
Fetched via Places API (photo media), PIL re-encoded to ≤350KB. NO Unsplash used → no dedup IDs to record.
- `hero.jpg` ← GBP p09 (author *Silverson Steven*) — glossy black Chevy Silverado, freshly tinted
- `tint.jpg` ← GBP p03 (author *Taylor*) — matte black Mercedes GLC coupe, tinted windows
- `detail.jpg` ← GBP p05 (author *Ann Hardenbrook*) — tech detailing a white VW SUV in the shop bay
- `lobby.jpg` ← GBP p06 (Bayou Tinting & Detailing) — front desk / coffee bar, "Since 1987" window decal
- `shop.jpg` ← GBP p01 (Bayou Tinting & Detailing) — current storefront, 8100 Park Blvd
- `redtruck.jpg` ← GBP p02 (author *Domingo Gonzalo*) — red Silverado tinted (divider/CTA background)

Unused own photos: p00/p04 (legacy "Bayou Car Wash" storefront, dated/confusing branding — skipped),
p07 (white sedan tint, redundant), p08 (empty bay, low-res). No painted phone number conflicting with
the GBP number appears in any shipped photo (checked).

## Facts — sourced vs. left out
- **"Since 1987"** is VERIFIABLE from the business's own materials — it appears on their own window
  decals ("Since 1987", "Bayou Window Tinting FL") in GBP photos p06 & p08. Used in copy/badge/JSON-LD.
- **Owner Scott** (window tint) and **Peter** (detailing) referenced factually only, from the reviews
  (and photo author "scott brownhill"). No owner-personality section. No surnames asserted.
- **Lifetime warranty** — stated by a customer review verbatim (Adam K.: "backed by a lifetime warranty").
  Presented as such; footer carries a disclaimer to confirm coverage at time of service.
- **Reviews** are the 5 manifest reviews, verbatim (light normalization: "tiny"→"tint" typo fix on James;
  first name + last initial). No fabricated review cards; the divider pull-quote reuses Brenda A.'s real words.
- **Left OUT (could not verify):** email address, exact founding/ownership history beyond 1987,
  specific pricing, specific film brands or VLT percentages, license numbers. Services described
  generically (heat/UV/glare rejection, shades, interior/exterior detail).

## Shared hard rules
noindex + DEMO comment, absolute og: URLs at the live domain with og:image (hero), mobile header standard
(call CTA flush right, icon-only ≤600px), NO bottom call bar, "Website by Wilson Innovations" footer,
JSON-LD LocalBusiness w/ aggregateRating 4.9/203 + hours + address + tel.

## Verify
puppeteer-core + Edge at true 390 / 1366×768 / 1440×900. Zero horizontal overflow at every width.
Full hero stack (badge → headline → sub → CTA pair → 4.9★ trust note) fits with NO scroll at both
1440×900 and 1366×768 folds.
