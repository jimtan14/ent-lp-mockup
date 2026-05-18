# ent-lp-mockup

Static design mockup for the AirOps Enterprise landing page (`/lp/enterprise`).

Purpose: a single-file visual reference for the Brand / UXUI team and the Webflow builders. Not a production build — the production page lives in Webflow.

## View the mockup

The mockup loads brand fonts (Serrif VF, Saans, Saans Mono) via `@font-face` from the AirOps CDN. Browsers block cross-origin font loads from `file://` URLs, so serve over HTTP locally:

```bash
python3 -m http.server 8765
# then open http://localhost:8765/mockup.html
```

Opening `mockup.html` directly from disk will fall back to Georgia / Helvetica Neue and the type will look wrong.

## What's in the page

Nine sections, top to bottom, matching the brief:

1. **Nav** — sticky, transparent over hero → Off-White with backdrop blur on scroll. Logo + 3 links + `Book a Demo`. Mirrors `airops.com/lp/brand-general`.
2. **Hero** — Forest `#002910` background, restrained horizontal sweep texture, single corner wash. H1 set in Serrif VF with Interaction Green italic accent. Email-only form, single CTA. Page360 product preview card on the right at desktop.
3. **Logo bar** — Off-White, 8 enterprise customer names with framing line. Static, no click-throughs.
4. **Stat block** — Forest, Ramp-style oversized numbers (5×, 3×, 50%, 75K+) with per-stat company attribution.
5. **Feature cards (3)** — alternating text / visual layout. Each pairs a claim with a customer proof point in a Green-200 highlight block. Card 1 includes an inline Webflow customer quote on Forest.
6. **Trust grid** — Forest, 6 cards in 2×3 covering Security, Integrations, AI engine, Multi-brand, Review & compliance, Scale.
7. **Implementation** — Off-White, 3 numbered cards for Week 1 / Weeks 2–4 / Ongoing.
8. **FAQ** — Forest, native `<details>` accordion with the 6 Gong-sourced questions verbatim from the brief.
9. **Bottom CTA + Footer** — Forest, hero form mirrored, then footer with Product / Company columns + privacy / terms / contact.

## Brand system applied

Pulled from AirOps Brand Kit #26564.

**Colors** — only brand tokens are used:

| Token | Hex | Where |
|---|---|---|
| Forest (Green 600) | `#002910` | All large surfaces: hero, stat block, trust grid, FAQ, bottom CTA, footer, nav-on-dark |
| Off-White | `#F8FFFA` | Light sections: logo bar, features, implementation |
| White | `#ffffff` | Card fills |
| Near Black | `#000d05` | Primary text on light, button text |
| Green 500 | `#008c44` | Accents, bars, eyebrow text on light |
| Green 200 | `#CCFFE0` | Inline customer proof highlight blocks |
| Interaction Green | `#00ff64` | Primary button fill, eyebrow text on dark, hover accents |
| Accent Label | `#EEFF8C` | Pill / tag fills (always paired with Saans Mono text) |

**Type** — Serrif VF (Display/H1/H2/H3, weight 400, tracking `-0.02em`), Saans (UI/body, all running text), Saans Mono (labels, pills, eyebrows — all-caps, 11–12px, weight 500, tracking `0.08em`). Loaded via `@font-face` from the AirOps CDN. Georgia / Helvetica Neue / DM Mono are emergency fallbacks only.

**Spacing & radius** — 8px base grid. 1200px max content width. 64px / 24px horizontal padding. **`border-radius: 0` everywhere except buttons** (pill shape is the one exception, per brand rule).

## Known placeholders for the brand / UXUI team

- **Customer quote** in feature section — "Jamie Liu, VP Growth, Webflow" is a plausible placeholder. Jordan to pull the real quote from `/aeo` page + Gong.
- **Logo lockups in the customer logo bar** — currently rendered as text. Swap for real brand logos when legal clearance is in.
- **Feature card visuals** — CSS abstractions of Page360 / Grid bulk ops / Integrations. Replace with real product screenshots.
- **Hero product preview card** — stylized Page360 dashboard. Replace with a real screenshot or keep as an illustrative composite.

## Competitor research baked in

Patterns adopted from a review of Ramp, Clay, Rippling, Slack, Jasper, and ClickUp enterprise pages:

- Ramp's stat block treatment (oversized numbers + company-logo attribution)
- Rippling's email-only hero form + alternating dark / light section rhythm + inline customer quotes between feature sections (not in a separate testimonial silo)
- Ramp / Rippling's product-preview card next to hero copy
- Slack's anchor-pill sub-nav under hero

Explicitly avoided:

- Dual CTAs (Trial + Demo) — Jasper / ClickUp. Brief is explicit: single CTA.
- Per-logo "Read story" click-throughs — Clay. Brief forbids click-through to prevent leakage.
- On-page pricing tier comparisons — Slack. Brief is explicit: no pricing.
