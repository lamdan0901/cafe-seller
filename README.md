# Dexta homepage redesign: mockups

Five standalone design directions for the homepage of https://dextaint.com/ (WordPress, Blocksy theme + Stackable blocks). Nothing has been applied to the live site yet. These mockups exist so one direction can be chosen first.

## Context

- **Goal:** modernise the UI only. The original text and images stay.
- **Visual reference:** https://detechcoffee.vn/vi (confirmed with the client). Its wave-cut photo hero, scrolling top strip, alternating image/text bands, centred titles and captioned product grid are reinterpreted in a modern way.
- **Constraint:** the result must not look AI-generated. That means no cream + serif + terracotta, no near-black + neon accent, no identical rounded-card grids, no gradient washes.
- **Colour feedback:** the first orange (`#FF6A14`) was too high-contrast and was replaced with calmer accents.
- **Target stack:** Blocksy + Stackable (Gutenberg), so effects are CSS-only. The only JavaScript is a small mobile menu toggle in A and the preview scaler in `index.html`.

## What's here

| Path | What it is |
| --- | --- |
| `index.html` | Gallery page: live scaled previews of all five mockups, with palette, fonts and an "Open full page" link for each |
| `mockups/a-wave.html` | **A. Wave.** Condensed uppercase type, roast brown + amber, full-bleed drying-bed hero with a wave swell, a wave-path process diagram |
| `mockups/b-bands.html` | **B. Bands.** Closest to Detech: alternating 50/50 bands, serif headlines, sage and white bands, cherry accent |
| `mockups/c-ledger.html` | **C. Ledger.** Sage hero field with a wave-masked farmer photo, ruled product table, centred wide titles |
| `mockups/d-canopy.html` | **D. Canopy.** Deep green, arch and dome photo masks, overlapping collages, peach accent |
| `mockups/e-dieline.html` | **E. Dieline.** Teal, pouch-shaped hero photo with a cut line, crop marks and fold lines, proof-sheet gallery |
| `mockups/img/` | Local copies of the Dexta homepage images |
| `assets/` | Product photo folders and `hero.webp` supplied by the client |
| `mockups/urls.txt` | Leftover image URL list from the download step (safe to delete) |

## Viewing

Open `index.html` in a browser. No build step. Fonts load from Google Fonts, so an internet connection is needed. All fonts cover Vietnamese.

## Design notes

- Each mockup defines its palette and fonts as CSS custom properties in `:root`, so swapping colours is a small edit.
- Responsive down to 390px. Focus rings are visible. `prefers-reduced-motion` stops the scrolling strip and the one-off animation.
- FAQ uses native `<details>`.
- Original copy is kept verbatim, except that leaked page-builder labels ("Hero Section – Dexta Coffee", "for logical grouping…", "Our Facility & Quality Section") were removed and the nav typo "PRIVATE LABLE" became "Private Label".

## Known issues

- Some source image and caption pairs don't match. For example, "Custom Private Label Packaging" shows a container. They were kept as-is.
- Two source images (`hero.webp`, `your-brand-private-lable.jpg`) look AI-generated, so they only appear at small product size.
- D and E use nearly the same accent (`#F0B6A2` and `#F2B3A6`).
- D's Facility heading column is sparse next to the tall photo grid. E's process band is sparse on desktop.
- The source copy is templated. It wasn't rewritten, because the brief says to keep it.
- Mobile layouts were not re-checked after the accent swap in A, B and C.

## Next steps

1. Pick a direction, or a blend of two.
2. Fix the issues above in the chosen mockup.
3. Rebuild it on the WordPress site (Blocksy + Stackable) after a backup. The theme CSS and block patterns would be edited through wp-admin.
