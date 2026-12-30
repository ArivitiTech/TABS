# 01 · Particles
*Contains: Color Swatches · Typography System · Accessibility Standards*

- [Download Color Swatches](/01_PARTICLE_Color)

- [Download Typefaces](/01_PARTICLE_Typefaces)

Particles are the base values: hex codes, type scales, contrast ratios. Every component is built from them (see Strings → Atomic Design Methodology). An error here spreads to every asset.
 
---

## Part 1 — Color Swatches
*Reference: Core BG pages 14–15*

### Full Specification

| Swatch             | Hex       | RGB           | Approx. CMYK*    | Role                                                  |
| ------------------ | --------- | ------------- | ---------------- | ----------------------------------------------------- |
| **Vibrant Orange** | `#FF4D1C` | 255, 77, 28   | 0 / 82 / 100 / 0 | Primary — energy, action                              |
| **Royal Indigo**   | `#3B3EA9` | 59, 62, 169   | 78 / 76 / 0 / 0  | Primary — trust, precision, technology                |
| **Dark Indigo**    | `#1E1669` | 30, 22, 105   | 90 / 96 / 0 / 30 | Depth variant — headers on light, backgrounds on dark |
| **Soft Black**     | `#2E2E2E` | 46, 46, 46    | 0 / 0 / 0 / 88   | Anchor — never pure `#000000`                         |
| **White**          | `#FFFFFF` | 255, 255, 255 | 0 / 0 / 0 / 0    | Secondary — clarity, space, focus                     |

*CMYK values are approximate sRGB conversions for internal use. **Before any offset print run, get a professional Pantone/CMYK match from your printer.** This table does not replace a physical proof.

### Usage Ratio (default page composition)

- **White / near-white:** ~65–75% of any layout
- **Royal Indigo:** ~15–25% — headers, primary text, structural elements
- **Vibrant Orange:** ~5–10% — CTAs and accents only. Never the main field color.
- **Soft Black:** body text and fine structural lines

**Do:** use Orange as an accent, not a base. A layout that is more than 10% orange reads as a warning.

### Tints & Shades

Use for UI states (hover, disabled, background fields). Generate in code, not by eye.

| Color          | 20% tint (on white) | 50% tint  | 80% shade (toward black) |
| -------------- | ------------------- | --------- | ------------------------ |
| Royal Indigo   | `#D4D5F0`           | `#9D9FD4` | `#0C0D22`                |
| Vibrant Orange | `#FFE0D3`           | `#FFA687` | `#331000`                |
| Soft Black     | `#E9E9E9`           | `#979797` | `#090909`                |

**Use case:** Indigo 20% tint is for card backgrounds and hover states. Do not use Orange tints for large backgrounds. Even at 20%, they reduce Indigo text legibility.

### Template Theme Colors

The Clean and Magazine templates carry these extra values. Use them only in those templates and in files built from them. Magazine uses approved palette values except its two creams, `#FAF8F2` and `#EFECE2`.

| Role | Clean | Magazine |
| --- | --- | --- |
| Page / panel | `#FFFFFF` / `#F4F4F8` | `#FAF8F2` / `#EFECE2` |
| Dark page | `#1E1669` | `#090909` |
| Body / muted text | `#2E2E2E` / `#6B6B76` | `#2E2E2E` / `#2E2E2E` |
| Accent | `#FF4D1C` | `#FF4D1C` |
| Supporting | `#3B3EA9`, `#7C80E6`, `#FF9A7D` | `#1E1669`, `#3B3EA9`, `#9D9FD4`, `#979797` |

Green, amber, and red appear only as status colors in status reports, with a text label. A file has at most one full orange page.

### Pairing Matrix
*Cross-referenced with the verified contrast data in Part 3 of this document*

| Combination                           | Verdict               | Use Case                                 |
| ------------------------------------- | --------------------- | ---------------------------------------- |
| Indigo text on White                  | ✓ Excellent (8.58:1)  | Default body/heading pairing             |
| Soft Black text on White              | ✓ Excellent (13.58:1) | Long-form body copy                      |
| White text on Indigo                  | ✓ Excellent (8.58:1)  | Dark section headers, dividers           |
| White text on Soft Black              | ✓ Excellent (13.58:1) | Footers, dark UI                         |
| Orange CTA (white text) on White page | ✓ Pass at 24px+ only  | Primary buttons — large label required   |
| Orange on Dark Indigo                 | ✓ Pass (4.61:1)       | Kickers and numerals on template covers  |
| **Orange on Royal Indigo**            | ✗ **Never** (2.59:1)  | Not allowed in any context               |
| Orange as small text/icon anywhere    | ✗ Avoid               | Use orange only for large, short elements |

### Gradients

Core BG's "Don'ts" page bans gradients **on the logo mark**. That does not permit gradients elsewhere. The Indigo-to-black diagonal gradients on the core deck covers are agency backgrounds, not a general license.

**Do:** for a gradient background (event backdrop, deck cover), use only Royal Indigo → Dark Indigo → Soft Black, diagonal and subtle, as on the agency cover.
**Don't:** add Orange to any gradient. Only the brand owner can approve a new gradient direction.

### File Formats to Maintain

Keep this minimum asset kit:

- `.ase` (Adobe swatch) for Illustrator/Photoshop/InDesign
- CSS custom properties (`--ariviti-orange: #FF4D1C;` etc.) for all web/product work — see the Molecules manifest
- Figma shared color styles, published from one source library. Do not recreate them per file.



---

## Part 2 — Typography System
*Reference: Core BG pages 11–13*

### The Three-Font Rule

Core BG defines three fonts, each with one separate job. The most common compliance failure is a font used for the wrong job.

| Font                  | Job                | Never Used For                                                         |
| --------------------- | ------------------ | ---------------------------------------------------------------------- |
| **Chillax**           | Logo wordmark only | Headings, body, decks, anywhere outside the locked logo file           |
| **Space Grotesk**     | Headings / display | Body copy, long-form text (its geometric shapes tire the eye in paragraphs) |
| **Plus Jakarta Sans** | Body copy          | Headlines, display type (too neutral at large sizes)                   |

**Do:** keep Chillax locked inside the logo file. Do not install it as a working typeface for content teams.
**Don't:** use a lookalike geometric sans (e.g., Poppins, Sora) when Space Grotesk is not available in a tool. Install the real font.

### Type Scale

| Role                       | Font              | Weight        | Web Size    | Print Size |
| -------------------------- | ----------------- | ------------- | ----------- | ---------- |
| H1 / Display               | Space Grotesk     | Bold 700      | 48–72px     | 36pt       |
| H2                         | Space Grotesk     | SemiBold 600  | 28–36px     | 24pt       |
| H3                         | Space Grotesk     | Bold 700      | 22–26px     | 18pt       |
| Body                       | Plus Jakarta Sans | Regular 400   | 16–18px min | 11pt min   |
| Pull quotes / testimonials | Plus Jakarta Sans | Medium 500    | 20–24px     | 16pt       |
| Captions / metadata        | Plus Jakarta Sans | Regular 400   | 13–14px     | 9pt        |

**Line height:** 1.6 for body, 1.15 for headings. Tight headings read as confident (Strings → Design Philosophy pillar); loose body reads as clear.

**Note on emphasis:** the system does not use italics. Show emphasis with weight (bold), color (Orange for kickers), or size. This applies everywhere, including HTML/email templates in the Compounds manifest.

### Numerals & Metrics

Metric typography supports the Evidence-first voice (Strings → Voice, Tone & Vocabulary).

- Use **Space Grotesk Bold** for standalone large metrics (proof blocks, stat callouts). It sets numbers apart from body copy.
- Use **Plus Jakarta Sans** for numbers inside body sentences. Do not switch fonts mid-sentence for a number.
- Do not use a monospace font for data. The system has no mono font unless a future brand decision adds one.

### Do / Don't

| Do                                                                                                                       | Don't                                                                                |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Load both fonts as web fonts with proper fallback stacks (`Space Grotesk, sans-serif` / `Plus Jakarta Sans, sans-serif`) | Fall back silently to system fonts. Arial/Calibri substitution is a brand violation. |
| Keep body text at 16px minimum on every surface, no exceptions                                                           | Shrink body copy to fit a layout. Resize the layout instead.                         |
| Use weight and size to create hierarchy                                                                                  | Use color alone to create hierarchy (fails accessibility, see Part 3 below)          |
| Left-align body text                                                                                                     | Justify body text (it creates uneven word spacing)                                   |

---

## Part 3 — Accessibility Standards

### Why This Section Is Non-Optional

Accessibility is part of the brand, not a legal add-on. A pairing that fails contrast fails the "Clarity" pillar (Strings → Design Philosophy) for many readers.

### Verified Contrast Ratios (WCAG 2.1)

Calculated from the core BG hex values in Part 1 above. These are not estimates.

| Pairing                               | Ratio       | Normal Text (needs 4.5:1) | Large Text 24px+ (needs 3:1) |
| ------------------------------------- | ----------- | ------------------------- | ---------------------------- |
| Royal Indigo `#3B3EA9` on White       | **8.58:1**  | ✓ Pass                    | ✓ Pass                       |
| Dark Indigo `#1E1669` on White        | **15.28:1** | ✓ Pass                    | ✓ Pass                       |
| Soft Black `#2E2E2E` on White         | **13.58:1** | ✓ Pass                    | ✓ Pass                       |
| **Vibrant Orange `#FF4D1C` on White** | **3.32:1**  | ✗ **Fail**                | ✓ Pass (large only)          |
| Vibrant Orange on Soft Black          | **4.09:1**  | ✗ Fail (marginal)         | ✓ Pass                       |
| Vibrant Orange on Royal Indigo        | **2.59:1**  | ✗ **Fail**                | ✗ **Fail — never use**       |

### The Load-Bearing Rule

**Use Vibrant Orange only for large, short text.** It is the brand's most energetic and least accessible color. Do not use it for anything read at length.

| Use Orange For                               | Never Use Orange For                                       |
| -------------------------------------------- | ---------------------------------------------------------- |
| CTA buttons (short label, large type, 24px+) | Body copy, at any size                                     |
| Large display numerals in proof blocks       | Data labels, captions, legal/fine print                    |
| Icon accents, dividers, underlines           | Text on Royal Indigo background — 2.59:1 fails at any size |
| Logo, brand marks                            | Small UI text — form labels, error messages, table headers |

**Do:** put Orange CTAs on white or near-white backgrounds. Keep the label under 4 words at 24px+.
**Don't:** place Orange text on Royal Indigo. It fails at every text size. Flag it automatically in any design-review checklist.

### Standards Checklist

| Standard            | Requirement                                            | Ariviti Application                                                                                                              |
| ------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| WCAG 2.1 AA         | 4.5:1 normal text, 3:1 large text                      | Use Indigo, Dark Indigo, or Soft Black for all body/UI text. Limit Orange per the table above.                                   |
| Minimum font size   | 16px web body / 11pt print                             | Enforced in the Type Scale token set (Part 2). No manual overrides.                                                              |
| Alt text            | Every image, descriptive                               | Format: `[Subject] doing [action] — [context]. Ariviti brand photograph.` (see Atoms doc, Photography)                           |
| Keyboard navigation | All interactive elements reachable and visibly focused | Check before every page launch. Add it to the launch checklist, not a post-launch audit.                                         |
| Video captions      | All video content captioned                            | A person reviews captions before publishing. Auto-captions alone are not enough.                                                 |
| Color-blind safety  | Never color alone conveys meaning                      | Pair every status color with an icon or label. Example: a "validated" badge carries a ✓ or the word "Verified," not just a green fill. |
| Data visualization  | Max 3 colors per chart, always labeled                 | Default chart palette: Orange + Indigo + Soft Black. Label every series directly. Do not rely on a legend alone.                  |

### The Fragility Score

Self-audit any new asset. Score 0 (fail) or 1 (pass) per item, out of 6:

1. Body/UI text meets 4.5:1 contrast
2. No Orange-on-Indigo anywhere
3. Every image has real (non-generic) alt text
4. Every status/meaning indicator has a non-color cue
5. Font size ≥16px web / 11pt print, no exceptions
6. Chart/visualization uses ≤3 colors, all labeled

**5–6/6:** ship it. **3–4/6:** fix before external distribution. **0–2/6:** the asset is not brand-compliant. Send it back.

The Brand Health Scorecard (Strings → Implementation & Governance) uses this score for the quarterly audit.
