# template-pet-grooming-3 — Pet Grooming Website Template

A **LIGHT GLOW** single-page pet grooming template by **Wilson Innovations** — built for dog grooming
salons, grooming studios and mobile groomers.

- **Slug:** `template-pet-grooming-3`
- **Converted:** 2026-08-28
- **Build:** a single static `index.html` (all CSS and JS inline) + `assets/` — no build tools, no
  frameworks, runs straight from `file://`.
- **Status:** ships with a `noindex` robots meta — remove it (and the `DEMO` comment above it) when a
  client site goes live.

## Placeholder brand — fictional

Every name, number and quote in this template is invented placeholder content. There is no real
business behind it.

| Field | Placeholder value |
|-------|-------------------|
| Business name | **Sable & Crown Pet Grooming** (fictional) |
| Phone | (727) 555-0142 — reserved 555 range, not a working number |
| Email | hello@example.com |
| Service area | "Serving the Tampa Bay Area" — no street address anywhere |
| Reviews | Six invented testimonials with invented first names |
| Rating | A `5.0` aesthetic stat only — no review counts or rating aggregates |

There is no `aggregateRating`, no `reviewCount`, no `streetAddress`, no licence or certification
number, no founding year and no social handles in this build. The JSON-LD is a trimmed `PetGroomer`
block carrying `areaServed` only.

## Sections

- Sticky glass header with click-to-call button
- Full-height hero: aurora background, blob, tilted photo card, floating badge, crown medallion, trust chip
- Scrolling service marquee
- Six-card services grid with inline SVG icons
- "Why us" split band — lead copy, three stat tiles, four check-list feature cards
- Six-photo gallery grid with hover zoom and caption pills
- Six-card review wall with a 5.0 rating badge
- Visit band — service-area copy, call/email CTAs, hours card (today's row auto-highlights), two photos
- Gradient contact card with large click-to-call phone
- Three-column footer with a single "Website by Wilson Innovations" credit

## Design — LIGHT GLOW

- **Palette:** warm cream (`#f7f3e8`) + ivory card tints, regal **emerald** primary (`#0f7a4f`),
  royal **gold** accent (`#c69a1e`).
- **Fonts:** Baloo 2 (rounded display) + Albert Sans (body/UI).
- **Signatures:** fixed three-blob **aurora** wash with slow drift animations, an SVG **grain**
  overlay on multiply, **glass** header (`backdrop-filter: blur + saturate`), gradient text
  (`.grad`), gradient buttons with a sweeping shine, layered soft shadows, and 18/26px radii.
- IntersectionObserver one-shot reveals with a blur-up, all motion gated behind
  `prefers-reduced-motion`. Lazy-loaded below-fold images, AA contrast, visible focus rings.

## Photos

All ten images are **Unsplash stock**, downloaded and cropped to their final aspect ratios. Each was
checked against the rest of the portfolio before use, so no image here is reused by another Wilson
Innovations site or template. Alt text was rewritten to match what each photo actually shows.

| File | Aspect | Subject |
|------|--------|---------|
| `hero.jpg` | 3:4 | Groomed white/grey terrier mix in a bow collar on a blue studio backdrop |
| `og-image.jpg` | 1200×630 | Long-coated tan dog stretched out on white |
| `g1.jpg` | 1:1 | White dog smiling on a bright pink backdrop |
| `g2.jpg` | 1:1 | Fluffy white spitz-type dog on a dark backdrop |
| `g3.jpg` | 1:1 | Long-haired cream chihuahua |
| `g4.jpg` | 1:1 | Black curly-coated pup wrapped in a towel |
| `g5.jpg` | 1:1 | Small terrier on fresh white towels |
| `g6.jpg` | 1:1 | Schnauzer on a clean white background |
| `v1.jpg` | 16:10 | Dog in a grooming tub beside shampoo and a wash mitt |
| `v2.jpg` | 16:10 | Small bathed dog bundled in a warm towel |

## Customising for a client

1. Replace the brand name and the `tel:` / `sms:` links (9 phone references) and the email.
2. Swap the service area, or reintroduce a street address plus a `PostalAddress` in the JSON-LD.
3. Rewrite the six placeholder reviews with the client's real testimonials, and only then add a real
   rating or review count if one genuinely exists.
4. Swap the photos in `assets/` for the client's own, keeping the aspect ratios above.
5. Update the Open Graph / Twitter tags, the favicon data-URI, and the `og:image` URL.
6. Adjust hours in the hours card, the JSON-LD, and the footer.
7. Remove the `noindex` robots meta and its `DEMO` comment before launch.

Website by Wilson Innovations — https://wilsoninnovations.net
