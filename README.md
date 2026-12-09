# Dexta website: colour palette update

Colour update for https://dextaint.com/ (WordPress, Blocksy theme + Stackable blocks). The palette comes from the reference site https://detechcoffee.vn/vi. Text, images and layout are unchanged.

The palette was applied to the live site on 2026-12-09 as one block of Additional CSS.

## Palette

| Role | Colour |
| --- | --- |
| Text, headings, links, dark sections | `#473729` (coffee brown) |
| Accent: buttons, hovers, small highlights | `#FF6A14` (orange) |
| Soft backgrounds | `#F4F4F4`, `#EDEDED` |
| Borders | `#EDEDED`, `#DBDBDB` |
| Page and card background | `#FFFFFF` |

Replaced: gold `#C89211` / `#D89F3C` / `#FCB900` / `#D4AF37`, cream `#FDFAF6` / `#F2EFE7`, and the near-black browns `#22140D` / `#4A3326` / `#3E2723`.

Derived shades (not on the reference site): `#5A4A3C`, `#3A2E23`, `#6E5B49` for the dark cards, and `#FFB78A`, `#B9561F`, `#7A4A2C` for the homepage step gradient.

## What's here

| Path | What it is |
| --- | --- |
| `wordpress/ref-palette.css` | The CSS that is live on the site. Keep it identical to what is published |
| `assets/` | Product photo folders and `hero.webp` supplied by the client |

## How it is applied

WordPress admin → Appearance → Customize → Additional CSS. The file replaces the field's content (it was empty before).

It has to override colours in several places, so it is split into sections:

1. Blocksy palette variables (`--theme-palette-color-*`).
2. Variables defined in the page's embedded section styles (`--hero-*`, `--sol-*`, `--dexta-*`, `--step-*`, `--cta-*`, `--pl-*`, `--prod-*`). `html:root` is used so they beat the later embedded `:root` blocks.
3. Tailwind classes with hex values in the markup, such as `.text-\[\#d89f3c\]`.
4. Hard-coded gold in section styles (shadows, borders, hovers) on the homepage, About, Products and product pages.
5. Header button, WordPress amber preset, form fields, the mobile menu icon, and two block-specific Stackable rules on `/services/`.

## Rolling back

Delete the block from Additional CSS and publish. Nothing else was changed.

## Editing

- Change colours in `wordpress/ref-palette.css`, then paste the whole file into Additional CSS and publish.
- The Blocksy colour pickers no longer have any effect, because the CSS overrides the palette.
- Don't put `<style>` or other tags in the CSS, even in comments: WordPress rejects markup in custom CSS.
- If a section is rebuilt in the editor and shows the old gold again, check section 4 or 5 of the CSS.

## Known issues

- White text on `#FF6A14` is about 2.9:1, below WCAG AA. The reference site does the same. The buttons currently use brown text (about 4:1).
- Two rules on `/services/` use hashed Stackable class names (`.stk-ca837e8`, `.stk-06e678c`). They stop working if those blocks are rebuilt.
- FAQ answer text was not checked after publishing.
- Some source image and caption pairs don't match (for example, "Custom Private Label Packaging" shows a container). They were left as they are.
- Two source images (`hero.webp`, `your-brand-private-lable.jpg`) look AI-generated.
