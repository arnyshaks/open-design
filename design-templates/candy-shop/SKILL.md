---
name: candy-shop
description: |
  Modern candy shop / confectionery e-commerce landing page in crimson and black.
  Dark, bold aesthetic with product grid, features, testimonial, and CTA.
  Trigger keywords: "candy shop", "candy store", "sweet shop", "confectionery", "цукерки", "магазин цукерок".
triggers:
  - "candy shop"
  - "candy store"
  - "sweet shop"
  - "confectionery landing"
  - "цукерки"
  - "магазин цукерок"
od:
  mode: prototype
  platform: desktop
  scenario: marketing
  preview:
    type: html
    entry: index.html
    reload: debounce-100
  design_system:
    requires: false
  craft:
    requires: [typography, color, anti-ai-slop, laws-of-ux]
  inputs:
    - name: shop_name
      type: string
      required: true
      default: "Crimson Sweets"
    - name: tagline
      type: string
      required: false
      default: "Artisan chocolates & handcrafted candies"
    - name: has_products
      type: boolean
      default: true
  outputs:
    primary: index.html
  capabilities_required:
    - file_write
---

# Candy Shop Skill

Produce a single-page candy shop landing. The palette is fixed: deep black background, crimson accent, off-white text. Do not deviate from this palette.

## Palette (fixed — do not change these)

- `--bg`: `#0c0a0b` — near-black page background
- `--surface`: `#1a1416` — dark card/section surface
- `--surface-2`: `#251d20` — elevated surface
- `--fg`: `#f2ede8` — primary text
- `--muted`: `#9a8a8e` — secondary text
- `--border`: `#2e2428` — hairlines
- `--accent`: `#c41e3a` — crimson primary accent
- `--accent-light`: `#e63950` — lighter crimson for hover states
- `--gold`: `#d4a843` — warm gold for price tags and badges

## Sections (in order)

1. **Nav** — logo, links (Магазин, Про нас, Доставка, Контакти), two CTAs
2. **Hero** — large display headline, tagline, two CTAs, floating product badge
3. **Products** — 6-card grid of candy products with name, description, price
4. **Features** — 3 USPs (artisan quality, fast delivery, gift wrapping)
5. **Quote** — one customer testimonial
6. **CTA strip** — closing section
7. **Footer** — minimal

## Output

Write one self-contained `index.html`. All CSS in `<style>`. No external JS. Semantic HTML with `data-od-id` on every section.
