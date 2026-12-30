# Ariviti Brand Rules for AI Tools (TABS) {#brand-system-context-rules-for-large-language-models}

This file is the complete brand rule set for anyone, or any AI tool, writing copy or code for Ariviti. Follow every rule. If a rule here and a spec file disagree, the spec file wins; report the conflict.

---

## 1. Sources {#1-governance-structural-map}

TABS (The Ariviti Brand System) has five tiers. Each tier has one spec file in `00_STRING_Governance/`.

```text
00_STRING_Governance/
├── 00_STRING_Governance.md            Strings: philosophy, voice, governance, decision rights
├── 01_PARTICLE_Color_Typefaces.md     Particles: color, typography, accessibility
├── 02_ATOMS_Logos_Imagery.md          Atoms: logo, icons, photography
├── 03_MOLECULE_Logos_Templates.md     Molecules: templates and code files
└── 04_COMPOUND_Identity_References.md Compounds: finished deliverables
```

Asset folders use the same prefixes (`01_PARTICLE_*`, `02_ATOM_*`, `03_MOLECULE_*`, `04_COMPOUND_*`). `00_STRING_Governance/Brand_System_Manifest.md` lists every asset file. Assets are served at `https://cdn.ariviti.com/tabs/<repo path>`.

TABS ends at Compounds. Campaign pages, live decks, and other production work are built from TABS but are not part of it.

---

## 2. Positioning {#core-design-philosophy-laws}

- Governing idea: "Ariviti is built on the belief that the future of AI is guided by human wisdom."
- Test for every decision: does this make human judgment visible, or does it make the AI look autonomous? Reject the second.
- Category: B2B Enterprise Software Services.
- Operating model: AI-led execution, human-in-the-lead governance.
- Value proposition: outcomes-first delivery backed by measurable KPIs and verifiable intelligence.
- Tagline: "Intelligence Amplified."
- Name: "Ariviti" comes from the Tamil word *Arivu*, wisdom.

Three design laws:

| Pillar | Law |
| --- | --- |
| Clarity | One idea per screen. One idea per slide. |
| Confidence | State the claim once, plainly, then stop. No exclamation marks. |
| Purposeful innovation | Add an element only if it has a function. No decoration. No AI-hype visuals: neon gradients, glitch effects, robots, glowing brains. |

---

## 3. Voice and Vocabulary

### Voice

- Flat, direct, factual. Plain words. Short declarative sentences. One idea per sentence.
- Put the point first. Stop when it is clear.
- Active voice. People, actions, and outcomes are the subject. AI is a tool, named for what it does.
- No hype, metaphors, dramatic hooks, rhetorical questions, exclamation marks, intensifiers, or filler.
- No emphasis by formatting or repetition. Do not bold, capitalize, or repeat a point to make it sound important.
- Use a number only when it carries information the reader needs. Do not use numbers for effect.
- Write like a knowledgeable engineer explaining to a non-specialist.

| Trait | Apply it |
| --- | --- |
| Clear | Specific words, one main idea per sentence. |
| Knowledgeable | Relevant domain detail, no generic claims. |
| Evidence-first | Every factual claim and metric has a source and a baseline. |
| Human-led | People or outcomes as the subject. |

### Claims

1. Claim: what changed.
2. Evidence: source, measurement, baseline, date.
3. Outcome: the verified effect.

Label targets, estimates, and pilot results as such. If evidence is missing, say the claim needs verification. Do not invent or extrapolate numbers.

### Never {#negative-constraints-the-never-list-for-code-content}

- Publish a metric without a source and baseline.
- Use passive voice where an active sentence works.
- Use a hype term without naming a specific, verifiable mechanism.
- Open a case study, deck, or About page with company history.
- Give a technical process more prominence than the human outcome.
- Use exclamation marks.
- Present a target or pilot result as an achieved outcome.

### Avoid and write instead

| Avoid | Write instead |
| --- | --- |
| "We leverage AI to accelerate digital transformation." | The task AI performs and the verified result. |
| "Cutting-edge AI solutions" | The specific service, method, or capability. |
| "AI-powered" with no explanation | What the AI does and what it produces. |
| "Innovative," "next-generation," "revolutionary" | The specific mechanism or result. |
| "End-to-end solution" | The starting point and the endpoint. |
| "Human in the loop" | "Human-led," or the person's role. |
| "Transformation" with no detail | The change, timeframe, and verified measure. |
| "Full-stack AI" | The specific layer or capability. |

### Audited terms

The workspace audit flags these terms automatically. Single words also match common inflections. Phrases match literally, case-insensitive. Allowed phrases are fixed technical terms that contain a listed word.

```yaml
banned_ai_markers:
  - delve
  - tapestry
  - testament
  - landscape
  - paradigm
  - game-changer
  - revolutionize
  - cutting-edge
  - unlock
  - unleash
  - seamless
  - holistic
  - synergy
  - leverage
  - empower
  - elevate
  - foster
  - navigate
  - realm
  - pivotal
  - robust
  - dynamic
banned_intensifiers:
  - truly
  - deeply
  - fundamentally
  - effortlessly
corporate_fillers:
  - "in today's fast-paced"
  - "at the end of the day"
  - "moving forward"
  - "value-add"
  - "best-in-class"
  - "next-generation"
audit_allowed_phrases:
  - "dynamic pricing"
  - "dynamic routing"
  - "dynamic analysis"
  - "dynamic DNS"
  - "threat landscape"
```

### Tone by format

| Format | Rule | Length |
| --- | --- | --- |
| Website hero | One specific claim and its qualifier. | One sentence. |
| LinkedIn post | Short factual statements, cited evidence. Lead with the outcome. At most one emoji, at the end. | Under 8 lines before "see more". |
| Case study | Challenge, approach, result. State uncertainty accurately. | 400–600 words. |
| Sales email | One outcome. Specific subject line. | Under 120 words. |
| Leadership bio | Name, role, relevant credentials, one proof point. | 2–3 sentences. |

---

## 4. Color {#2-color-swatches-tokens}

Use only these 14 values. Do not add, approximate, or invent a color. Never use `#000000`. Files built from the Clean or Magazine templates also use the theme colors listed in section 10.

```css
:root {
  /* Primary */
  --ariviti-vibrant-orange: #FF4D1C; /* Action only: CTAs, accents. 5–10% of a layout. */
  --ariviti-royal-indigo:   #3B3EA9; /* Headings, primary text, structure. 15–25% of a layout. */
  --ariviti-dark-indigo:    #1E1669; /* Headers on light, backgrounds on dark. */
  --ariviti-soft-black:     #2E2E2E; /* Body text and fine lines. */
  --ariviti-white:          #FFFFFF; /* Base. 65–75% of a layout. */

  /* Tints (20%, 50%) and shades (80%) */
  --ariviti-indigo-tint-20:     #D4D5F0; /* Card backgrounds, hover states. */
  --ariviti-indigo-tint-50:     #9D9FD4;
  --ariviti-indigo-shade-80:    #0C0D22; /* Dark-mode background. */
  --ariviti-orange-tint-20:     #FFE0D3;
  --ariviti-orange-tint-50:     #FFA687;
  --ariviti-orange-shade-80:    #331000;
  --ariviti-softblack-tint-20:  #E9E9E9;
  --ariviti-softblack-tint-50:  #979797;
  --ariviti-softblack-shade-80: #090909;

  /* Semantic */
  --color-brand-primary: var(--ariviti-royal-indigo);
  --color-brand-accent:  var(--ariviti-vibrant-orange);
  --color-bg-main:       var(--ariviti-white);
  --color-bg-surface:    var(--ariviti-indigo-tint-20);
  --color-text-main:     var(--ariviti-soft-black);
  --color-text-heading:  var(--ariviti-royal-indigo);
}
```

- Orange is an accent, never a base or a large background. The one exception is the full orange layouts in the templates. Do not use orange tints for large backgrounds.
- Gradients: background only, Royal Indigo → Dark Indigo → Soft Black, diagonal and subtle. Never orange in a gradient. Never a gradient on the logo.
- Charts: at most 3 colors (Orange, Indigo, Soft Black). Label every series directly.
- For print, get a professional Pantone/CMYK match. The CMYK values in the spec are approximate.

---

## 5. Typography {#3-typography-system}

### Fonts {#the-three-font-rule}

| Font | Use | Never use for |
| --- | --- | --- |
| Chillax | Logo wordmark only, inside the logo file | Any text |
| Space Grotesk | Headings, display, standalone metrics | Body copy |
| Plus Jakarta Sans | Body, pull quotes, captions, email | Headings, display |

### Type scale {#type-scale-tokens}

| Role | Font | Weight | Web | Print |
| --- | --- | --- | --- | --- |
| H1 / Display | Space Grotesk | Bold 700 | 48–72px | 36pt |
| H2 | Space Grotesk | SemiBold 600 | 28–36px | 24pt |
| H3 | Space Grotesk | Bold 700 | 22–26px | 18pt |
| Body | Plus Jakarta Sans | Regular 400 | 16–18px | 11pt |
| Pull quote | Plus Jakarta Sans | Medium 500 | 20–24px | 16pt |
| Caption | Plus Jakarta Sans | Regular 400 | 13–14px | 9pt |

- Line height: 1.15 for headings, 1.6 for body. Left-align body text. Never justify.
- No italics anywhere, including CSS (`font-style: italic`) and email. Show emphasis with weight, size, or color.
- Body text is 16px minimum on every surface. Resize the layout, not the text.
- Numbers inside sentences stay in Plus Jakarta Sans. No monospace font.
- Font stacks: `'Space Grotesk', sans-serif` and `'Plus Jakarta Sans', sans-serif`. Do not substitute a lookalike font. Do not import Google Fonts inside component snippets; use the project's font variables.

### Font sources {#font-sources}

- Full web pages: add this to the `<head>`. Do not load the CDN font files with `@font-face`; browsers block them on other sites.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;700&family=Space+Grotesk:wght@600;700&display=swap">
```

- Word and PowerPoint: download and install Space Grotesk ([Regular](https://cdn.ariviti.com/tabs/01_PARTICLE_Typefaces/Space_Grotesk/static/SpaceGrotesk-Regular.ttf), [Bold](https://cdn.ariviti.com/tabs/01_PARTICLE_Typefaces/Space_Grotesk/static/SpaceGrotesk-Bold.ttf)) and Plus Jakarta Sans ([Regular](https://cdn.ariviti.com/tabs/01_PARTICLE_Typefaces/Plus_Jakarta_Sans/static/PlusJakartaSans-Regular.ttf), [Bold](https://cdn.ariviti.com/tabs/01_PARTICLE_Typefaces/Plus_Jakarta_Sans/static/PlusJakartaSans-Bold.ttf)). Office uses only installed fonts.
- Chillax: do not load or install it. The logo files already contain the wordmark as shapes.

---

## 6. Accessibility {#4-accessibility-contrast-standards}

WCAG 2.1 AA: 4.5:1 for normal text, 3:1 for large text (24px+).

| Pairing | Ratio | Use |
| --- | --- | --- |
| Royal Indigo on White | 8.58:1 | Any text |
| Dark Indigo on White | 15.28:1 | Any text |
| Soft Black on White | 13.58:1 | Any text |
| Vibrant Orange on White | 3.32:1 | Large text only (24px+) |
| Vibrant Orange on Soft Black | 4.09:1 | Large text only |
| Vibrant Orange on Dark Indigo | 4.61:1 | Kickers and numerals on dark template pages |
| Vibrant Orange on Royal Indigo | 2.59:1 | Never |

### Rules {#the-load-bearing-rules}

- Orange is for large, short elements: CTA buttons (24px+, under 4 words), large display numerals, icon accents, dividers.
- Orange is never used for body text, data labels, captions, fine print, form labels, error messages, or table headers. Kickers in the PowerPoint and Word templates keep their orange. In HTML, set the kicker in the text color with an orange dot before it.
- Color never carries meaning alone. Pair it with an icon or a label.
- Every image has descriptive alt text. Every video has human-reviewed captions.
- Every interactive element is keyboard-reachable and visibly focused.

Self-check before release (1 point each): body/UI text at 4.5:1; no orange on Royal Indigo; real alt text; non-color cue for every status; text 16px web / 11pt print minimum; charts with 3 colors or fewer, all labeled. 5–6: release. 3–4: fix first. 0–2: not compliant.

---

## 7. Logo

- The symbol is an "a" drawn as a forward-moving pathway with radiating lines in its base. Any use that loses the open arc or the radiating base is wrong.
- Wordmark "ariviti" is set in Chillax only. Use the symbol with the wordmark at the first brand touchpoint.
- Primary lockup: symbol + wordmark + "Intelligence Amplified." Never use the tagline on its own as body copy.
- Base unit 1X is the smallest circle in the symbol. Clear space is 2X on every side. Minimum size is 24px.
- Variants: full color on white or light neutral (default); reversed white on Indigo, Soft Black, or high-contrast photos; Indigo single color for watermarks and single-color print; White single color on photos and colored backgrounds. On mixed photos, add a Soft Black scrim at 40% opacity or more.
- Never distort, outline, add shadows, bevels, or glows, change letter spacing, apply gradients or other colors, or place the logo on a low-contrast background.
- Favicon or app icon: symbol only, white or Indigo tile, 3X internal padding. Social avatar: symbol only, full color, centered. Watermark: symbol only, Soft Black at 8% opacity, bottom-right. Co-branding: primary lockup on the left, 2X vertical rule before the partner mark.
- Logo files: `02_ATOM_Logo_Core/` (SVG, PNG, EPS). Division lockups: `03_MOLECULE_Logo_Derivatives/`.

Fetch the logo from these public links. In file names, `dark` means dark lettering for light backgrounds.

| Background | With tagline (default) | Without tagline | Symbol only |
| --- | --- | --- | --- |
| White or light | [logo_full_tag_dark.svg](https://cdn.ariviti.com/tabs/02_ATOM_Logo_Core/SVG/logo_full_tag_dark.svg) | [logo_full_dark.svg](https://cdn.ariviti.com/tabs/02_ATOM_Logo_Core/SVG/logo_full_dark.svg) | [logo_symbol_dark.svg](https://cdn.ariviti.com/tabs/02_ATOM_Logo_Core/SVG/logo_symbol_dark.svg) |
| Indigo or Soft Black | [logo_full_tag_light.svg](https://cdn.ariviti.com/tabs/02_ATOM_Logo_Core/SVG/logo_full_tag_light.svg) | [logo_full_light.svg](https://cdn.ariviti.com/tabs/02_ATOM_Logo_Core/SVG/logo_full_light.svg) | [logo_symbol_light.svg](https://cdn.ariviti.com/tabs/02_ATOM_Logo_Core/SVG/logo_symbol_light.svg) |
| Photo or colored | [logo_full_tag_white.svg](https://cdn.ariviti.com/tabs/02_ATOM_Logo_Core/SVG/logo_full_tag_white.svg) | [logo_full_white.svg](https://cdn.ariviti.com/tabs/02_ATOM_Logo_Core/SVG/logo_full_white.svg) | [logo_symbol_white.svg](https://cdn.ariviti.com/tabs/02_ATOM_Logo_Core/SVG/logo_symbol_white.svg) |

- Web: link the SVG in an `<img>` with `alt="Ariviti"`. Set the height only, so the proportions hold.
- Email, Word, and PowerPoint: use the PNG. In the link, change `/SVG/` to `/PNG/` and `.svg` to `.png`. The Office templates already contain the logo.
- If the link is blocked, ask the user to attach the file. Never redraw the logo or type it as text.

---

## 8. Imagery and Icons

- If an image could appear on any AI company's homepage, do not use it. No robots, brains, glowing networks, circuit overlays, or holographic data.
- Subject priority: real product UI and real output first; real people doing real work second; workplace context third, never as the main image.
- Show people mid-task, not posing or looking at the camera. Natural light. Crop tight on hands, screens, and faces.
- No filters, vignettes, or film grain. No orange overlays. Indigo overlay at 10–20% opacity is allowed.
- Duotone: Indigo (Dark Indigo `#1E1669` to `#F4F4F8`) is the default. Orange (Soft Black `#2E2E2E` to `#FF8A5C`) is for event and hiring content only. Never apply duotone to screenshots.
- Crops: 16:9 for decks, video, and web heroes; 1:1 for social and avatars; 4:5 for portrait posts. Crop from center; keep a single subject in the upper third.
- Alt text format: `[Subject] doing [action] — [context]. Ariviti brand photograph.` Never use a filename or "team photo" as alt text.
- Icons: `02_ATOM_Icons/`, 36 stroke icons on a 24×24 grid with a 2px stroke. Web: use `svg/` or `sprite/ariviti-icons.svg` and set the color with CSS. Office and print: use the color-locked variants in `svg/{indigo,orange,black,gray,white}/`.

---

## 9. Components {#5-ui-component-structures}

Build pages from these components. Do not create new ones without approval (section 11).

| Component | Rule |
| --- | --- |
| Primary CTA | Orange fill, white Space Grotesk SemiBold, 24px minimum, under 4 words. One per page. |
| Secondary CTA | Indigo outline, Indigo text, transparent fill. |
| Proof Block | Claim (Space Grotesk SemiBold), metric (Space Grotesk Bold, large), source line (small, Soft Black). |
| Leadership card | Real photo, name, role, one proof point. |
| Case study card | Client industry, challenge headline, one Proof Block, CTA. |

Web pages and app components use CSS classes and `--ariviti-*` custom properties, never inline `style="..."`. Email HTML is the exception: it must use inline styles.

### Proof Block code {#the-proof-block-pattern-core-component}

```html
<div class="ariviti-proof-block">
  <h3 class="ariviti-proof-claim">[Specific, quotable claim]</h3>
  <div class="ariviti-proof-metric">[Metric]</div>
  <p class="ariviti-proof-source"><strong>Source:</strong> [Metric, baseline, date, client context]</p>
</div>
```

```css
.ariviti-proof-block  { border-left: 4px solid var(--ariviti-vibrant-orange); padding-left: 1rem; }
.ariviti-proof-claim  { font-family: 'Space Grotesk', sans-serif; font-weight: 600; color: var(--ariviti-royal-indigo); }
.ariviti-proof-metric { font-family: 'Space Grotesk', sans-serif; font-size: 2.5rem; font-weight: 700; color: var(--ariviti-soft-black); }
.ariviti-proof-source { font-family: 'Plus Jakarta Sans', sans-serif; font-size: 0.875rem; color: var(--ariviti-soft-black); }
```

### Primary CTA code {#primary-cta-button-pattern}

```html
<a href="#" class="ariviti-btn-primary">[Short action label]</a>
```

```css
.ariviti-btn-primary {
  background-color: var(--ariviti-vibrant-orange);
  color: var(--ariviti-white);
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 600;
  font-size: 1.5rem; /* 24px: the minimum for white on orange */
  padding: 12px 24px;
  text-decoration: none;
  display: inline-block;
  border-radius: 4px;
}
```

### Web components

Web component library (React and Vue: Alert, Badge, Button, Card, Nav, TextField): `03_MOLECULE_Templates/WEB/`. Add `data-theme="magazine"` to the root element for the Magazine style.

---

## 10. Deliverables

Start from the locked template in `03_MOLECULE_Templates/` or `04_COMPOUND_References/`. Do not copy past examples.

### Create a template or file (.potx, .pptx, .dotx, .docx, .html) {#create-template-or-file}

Use one style per file. See every layout in `Ariviti_Clean_Layout_Catalog.pdf` and `Ariviti_Magazine_Layout_Catalog.pdf`.

| | Clean (default) | Magazine |
| --- | --- | --- |
| Use for | Proposals, status, delivery, internal | Points of view, brochures, events, keynotes |
| Look | White pages, soft grey cards, navy covers with two thin rings and one orange dot | Cream pages, black hairlines instead of cards, kicker above each title, charcoal covers with an orange fan |
| Page / panel | `#FFFFFF` / `#F4F4F8` | `#FAF8F2` (Word: `#FFFFFF`) / `#EFECE2` |
| Dark page | `#1E1669` | `#090909` |
| Heading / body / muted text | `#1E1669` / `#2E2E2E` / `#6B6B76` | `#090909` / `#2E2E2E` / `#2E2E2E` |
| Accent | `#FF4D1C` | `#FF4D1C` |
| Supporting | `#3B3EA9`, `#7C80E6` | `#1E1669`, `#3B3EA9`, `#9D9FD4` |
| Slide title / heading / body | 28 / 16 / 16pt | 32 / 16 / 16pt |

Copy the nearest base file. Never start from a blank file. Paths are under `03_MOLECULE_Templates/`, also at `https://cdn.ariviti.com/tabs/03_MOLECULE_Templates/<path>`.

| Output | Base file (`<Style>` is `Clean` or `Magazine`) |
| --- | --- |
| Slides | `<Style>/PowerPoint/Ariviti_<Style>_Presentation.potx` |
| Brochure, one-pager, datasheet, flyer | `<Style>/PowerPoint/Ariviti_<Style>_Print_Letter.potx` |
| Word | `<Style>/Word/Ariviti_<Style>_<Type>.dotx`. If no type fits, use `Document_Starter`. |
| Web page | `WEB/pages/Ariviti_<Style>_Page.html` |
| Social image, email signature | `SOCIAL/` |

1. **Open.** `python-pptx` and `python-docx` reject `.potx` and `.dotx`. In `[Content_Types].xml`, change `presentationml.template.main` to `presentationml.presentation.main`, or `wordprocessingml.template.main` to `wordprocessingml.document.main`. Change it back to save a template.
2. **Build.** Slides: pick layouts by name and fill their placeholders. Word: use the named styles (Kicker, Title, Lead, Heading 1–4, Callout, Stat Number, Table Text, Source Note). HTML: keep the CSS variables and delete unused sections.
3. **Keep.** Theme, master, logo, margins, page size, and text sizes stay as they are. Use theme colors, not typed hex values. If text does not fit, shorten it or split the page. Slide tables use style ID `{8F3A6C1E-2B4D-4E7A-9C15-A71B0D5E6F42}`.
4. **New layout.** Duplicate the nearest layout and rearrange its existing elements. Do not add colors, fonts, or motifs.
5. **Clean up.** Delete empty placeholders and prompt text. Set italic text upright. Use at most one full orange page per file.
6. **Check.** Export to PDF and look at every page. Direct image export can drop table styles. Fix overflow, overlaps, and font substitution. Then run section 12.
7. **Name.** `Ariviti_<Style>_<Type>.<ext>`.

### Email signature {#standard-email-signature-html}

Plus Jakarta Sans with an Arial fallback. Name in Soft Black, role and link in Royal Indigo. No orange, no italics, no banners, quotes, or social icons. Symbol icon at 32px, never the full lockup.

```html
<table style="font-family: 'Plus Jakarta Sans', Arial, sans-serif; font-size: 14px; color: #2E2E2E;">
  <tr>
    <td style="padding-right: 12px;">
      <img src="[symbol-icon-32px.png]" width="32" height="32" alt="Ariviti">
    </td>
    <td>
      <strong style="font-size: 15px;">[Full Name]</strong><br>
      <span style="color: #3B3EA9;">[Role] · Ariviti</span><br>
      <a href="https://ariviti.com" style="color: #3B3EA9; text-decoration: none;">ariviti.com</a>
    </td>
  </tr>
  <tr>
    <td colspan="2" style="padding-top: 8px; color: #2E2E2E;">
      Intelligence Amplified.
    </td>
  </tr>
</table>
```

### GEO-ready content block

Use for every article, case study section, and FAQ answer.

```text
## [Specific, quotable claim as a heading]
[One-sentence direct answer]
Evidence: [Metric, source, baseline, date]
Context: [2–3 sentences: industry, scale, constraint]
Attribution: [Named person or team, role]
```

### Case study

Hero (client industry and one-line outcome; no client name if confidential) → Challenge (2–3 sentences) → Approach (what Ariviti did) → Proof Blocks (1–3) → Result (in the client's terms) → one orange CTA. 400–600 words. No publication without a named proof point and a validated metric.

### One-pager

Header: symbol and wordmark top-left, contact CTA top-right. Hero: one outcome headline in H1. Body: up to 3 Proof Blocks side by side. Footer: "Intelligence Amplified." and contact. One page only.

### Slide deck

Cover (wordmark and one-line positioning, Indigo gradient) → Problem (quantified, no Ariviti branding) → Approach → Proof (one Proof Block per slide) → Close (one CTA, contact). One idea per slide. Lists of 4 items or fewer.

### LinkedIn post

Outcome in the first line → 2–3 short sentences → one proof point → an invitation, not "learn more". Never open with "We're excited to announce."

### About and leadership page

For each leader: real photo, name, role, 2–3 sentence bio with one credential or proof point.

---

## 11. Decisions and Escalation

| Decision | Who decides |
| --- | --- |
| Copy edits within these rules | The writer |
| New component or variant | Builder, reviewed by the brand owner |
| New color, font, or tagline | CEO |
| Any logo change | CEO |
| Publishing a metric or case study | Writer drafts; delivery team confirms the numbers |
| Agency work | Agency, with brand-owner sign-off before work starts |

If a task needs a color, font, or component that is not in this file, say so and stop. Do not improvise.

---

## 12. Checklist Before Output {#6-execution-prompting-instructions-for-ai-tools}

1. Every color is one of the 14 values in section 4 or, in template-based files, a theme color in section 10. No `#000000`.
2. Fonts follow section 5. No Chillax text. No italics.
3. Text contrast meets section 6. No orange text under 24px, except template kickers. No orange on Royal Indigo.
4. No inline `style="..."` outside email HTML.
5. Copy follows section 3: active voice, no audited terms, no exclamation marks, every metric sourced.
6. Images and alt text follow section 8.
