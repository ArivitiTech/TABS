**Download Iconography {#iconography-downloads-anchor}**
<div class="ariviti-file-list" data-r2-prefix="tabs/02_ATOM_Icons/"></div>

# Ariviti Icon Library

36 stroke icons: Feather-derived, 2px stroke, 24×24 viewBox, no fill. They match the brand's "guided pathway" symbol.

## Formats

- **`svg/*.svg`**: `currentColor` stroke. Set color with CSS `color` on the parent.
- **`svg/{indigo,orange,black,gray,white}/*.svg`**: fixed-color versions where CSS is not available (PowerPoint/Word embeds, print, raw `<img>` tags).
- **`sprite/ariviti-icons.svg`**: one-file sprite. Reference an icon with `<svg><use href="ariviti-icons.svg#icon-target"/></svg>`. The whole set loads in one HTTP request.

## Usage

**Web (currentColor, recolorable):**
```html
<img src="svg/target.svg" style="color: var(--ariviti-indigo)">
<!-- or inline the SVG directly so `color` actually applies (img tags don't inherit currentColor) -->
```

**Sprite (preferred for web: one request, recolor with CSS):**
```html
<svg width="24" height="24" style="color: var(--ariviti-orange)">
  <use href="sprite/ariviti-icons.svg#icon-check"/>
</svg>
```

**PowerPoint / Word / print (fixed-color versions):**
Use `svg/indigo/*.svg` and the other color folders. Office's SVG-to-shape conversion does not reliably keep `currentColor`, so these have the color built in.

## Accessibility note

Icons use the **original** brand hex values (`3B3EA9` indigo, `FF4D1C` orange), not the WCAG-corrected text variants from the contrast audit. Icons are non-text graphics (WCAG 1.4.11, 3:1 threshold), and all pass. Next to small text of the same color, use the corrected `orange-on-light` (`#C23509`) variant so icon and label match.

## Set (36)

target · trend · trend-down · users · shield · zap · layers · check · chart ·
pie-chart · clock · globe · cpu · award · arrow · grid · compass · database ·
mail · phone · map-pin · link · download · upload · settings · search ·
calendar · document · alert · info · star · lock · unlock · eye · filter · refresh
