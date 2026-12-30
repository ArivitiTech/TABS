# TABS — The Ariviti Brand System

*This page is the index and asset map. It does not restate rules. Each rule lives in one of the five spec files below. This page answers two questions: which file governs this, and where does the asset file live?*

---

## 🏷️ TABS Architecture Overview

TABS follows a physics model. **Strings** are the rules. Rules set the **Particles**: raw values such as colors and fonts. Particles form **Atoms**: logos, icons, and images. Atoms combine into **Molecules**: reusable templates. Molecules combine into **Compounds**: finished reference deliverables. TABS ends at Compounds.

```text
TABS (The Ariviti Brand System)
├── 00_STRING_Governance/  --> Rules              → 00_STRING_Governance.md
├── 01_PARTICLE_*/         --> Raw values         → 01_PARTICLE_Color_Typefaces.md
├── 02_ATOM_*/             --> Identity assets    → 02_ATOMS_Logos_Imagery.md
├── 03_MOLECULE_*/         --> Reusable templates → 03_MOLECULE_Logos_Templates.md
└── 04_COMPOUND_*/         --> Finished references → 04_COMPOUND_Identity_References.md
```

**Spec files and asset folders:** the five spec files in `00_STRING_Governance/` hold the rules, values, and content specs. A person or an LLM reads them before making anything. The asset folders hold the files built from those specs. The spec files govern the folders.

---

## 🗂️ TABS Master Folder & File Structure

### `00_STRING_Governance/` {#01_strings}

> **Rules.** **`00_STRING_Governance.md`** defines positioning, voice, tone, the atomic-design method, and governance.

Strings are non-visual. They cover positioning, voice, method, and decision rights. Color and typography rules are in `01_PARTICLE_Color_Typefaces.md`. Logo construction and clearzone rules are in `02_ATOMS_Logos_Imagery.md`.

* The five spec files: `00_STRING_Governance.md`, `01_PARTICLE_Color_Typefaces.md`, `02_ATOMS_Logos_Imagery.md`, `03_MOLECULE_Logos_Templates.md`, `04_COMPOUND_Identity_References.md`
* `00_ATOMIC_TABS_Intro.md` — this map
* `Brand_System_Manifest.md` — every asset file, listed by tier
* `living-style-guide.html` — the visual style guide

---

### `01_PARTICLE_Color/` · `01_PARTICLE_Typefaces/` {#02_particles}

> **Raw values.** Code values and fonts. **`01_PARTICLE_Color_Typefaces.md`** holds the full color and typography specification: hex/RGB values, contrast ratios, and the type scale. These folders hold the matching files.

* **`01_PARTICLE_Color/`**
  * `Palette_Primary.ase` / `Palette_Secondary.ase` / `Palette_Print_CMYK.ase` — values per `01_PARTICLE_Color_Typefaces.md` → Full Specification
  * `tokens_color.json` / `ariviti.figma.tokens.json` — design tokens for pipelines and Figma
  * `colors.css` / `colors.scss` / `colors_accessible_addendum.css` — CSS custom properties
  * `compute_colors.py` / `gen_ase.py` / `gen_dev_tokens.py` / `Generate_Palette_Apple_clr.applescript` — generators for the files above

* **`01_PARTICLE_Typefaces/`**
  * `Space_Grotesk/` and `Plus_Jakarta_Sans/` (`.ttf`, variable and static) — per `01_PARTICLE_Color_Typefaces.md` → Three-Font Rule
  * `Chillax_Complete/` (`.otf`, `.ttf`, web fonts) — logo wordmark only. Never set headings, body, or UI text in Chillax.
  * `tokens_typography.json` / `ariviti.figma.tokens.json` / `typography.css` / `typography.scss` — type tokens. System fallbacks (Arial, sans-serif) are in `01_PARTICLE_Color_Typefaces.md` → Do/Don't.

---

### `02_ATOM_Logo_Core/` · `02_ATOM_Icons/` · `02_ATOM_Photography/` {#03_atoms}

> **Identity assets.** **`02_ATOMS_Logos_Imagery.md`** defines logo construction, clearzone math, color-variant rules, and photography direction. These folders hold the master files.

* **`02_ATOM_Logo_Core/`** *(master brand logos from the agency; do not change)*
  * `SVG/`, `PNG/`, `EPS open file/` — full logo, full logo with tagline, and symbol, each in dark, light, and white
  * Construction math (1X base unit, 2X clearspace, 24px minimum) and all Don'ts for these files: `02_ATOMS_Logos_Imagery.md` → Logo System

* **`02_ATOM_Icons/`**
  * `svg/` — 36 stroke icons that take the CSS text color
  * `svg/{indigo,orange,black,gray,white}/` — color-locked variants for Office and print
  * `sprite/ariviti-icons.svg` — the full set in one file

* **`02_ATOM_Photography/Imagery_Guide/`**
  * `Imagery_Treatment_Guide.md` — crop ratios and duotone treatment spec
  * `crop_16x9.jpg` / `crop_4x5.jpg` / `crop_1x1.jpg` / `treatment_duotone_indigo.jpg` / `treatment_duotone_orange.jpg` / `sample_source.jpg` — worked examples
  * Subject priority, color treatment, alt-text format, and Do/Don't for all photos: `02_ATOMS_Logos_Imagery.md` → Photography Direction

---

### `03_MOLECULE_Logo_Derivatives/` · `03_MOLECULE_Templates/` {#04_molecules}

> **Reusable templates.** Logo variants and editable template masters. **`03_MOLECULE_Logos_Templates.md`** lists each template, its governing spec, and its owner.

* **`03_MOLECULE_Logo_Derivatives/`**
  * `Atmos/`, `DCC/`, `HR/`, `IT/`, `OCS/`, `Open/`, `Pulse/`, `Scoop/`, `Tabs/` — division and product lockups
  * `00 Core Logo Variants/` — compressed core logos for web and email
  * Usage context: `02_ATOMS_Logos_Imagery.md` → Symbol-Only Usage

* **`03_MOLECULE_Templates/`**
  * `00_Start_Here.md` — how to choose and use a template
  * `Ariviti_Clean_Layout_Catalog.pdf` / `Ariviti_Magazine_Layout_Catalog.pdf` — every PowerPoint layout, with its name
  * `Clean/` and `Magazine/` — `PowerPoint/` (presentation and US Letter print) and `Word/` (eight document types)
  * `SOCIAL/` — LinkedIn post, LinkedIn banner, Open Graph image, email signature

* **`03_MOLECULE_Templates/POTX, PPTX [DEPRECATED]/`** (reference only; use `Clean/` or `Magazine/` for new work)
  * `Ariviti_Brand_Template.potx`, `Ariviti_Presentation.potx`, `Ariviti_Proposal.potx`, `Ariviti_Report_POV.potx`, `Ariviti_Internal.potx`, `Ariviti_OnePager.potx`, `Ariviti_Brochure.potx`
  * `Corporate_16x9_Master.potx`, `Corporate_16x10_Master.potx`, `Printable_4x3_Master.potx` — slide masters by aspect ratio
  * `Chart_Style_Gallery.pptx` — native, editable chart styles

* **`03_MOLECULE_Templates/WEB/`**
  * `react/` and `vue/` — Alert, Badge, Button, Card, Nav, TextField
  * `tokens/tokens.css` / `tokens/components.css` — component tokens and styles
  * `pages/` — Clean and Magazine web page starters
  * `demo/index.html` — all components on one page

**Rule:** do not build anything in these folders from memory. Each molecule traces to `03_MOLECULE_Logos_Templates.md`, which traces to Strings, Particles, and Atoms. See `03_MOLECULE_Logos_Templates.md` → Build Principles.

---

### `04_COMPOUND_References/` {#05_compounds}

> **Finished references.** Complete deliverables that show correct use of the system. **`04_COMPOUND_Identity_References.md`** holds the content specs for Email Signature, Case Study, One-Pager, Slide Deck, LinkedIn, About Page, and the GEO-Ready Content Block.

* **`04_COMPOUND_References/HTML/`**
  * `Demo_Landing_Page.html`
  * `Demo_Monthly_Newsletter_Live.html` / `.mjml`
  * `Demo_Product_Announcement_Email.html` / `.mjml`
  * `Email_Header_Footer_Wrapper.html` / `.mjml`

* **`04_COMPOUND_References/PPTX/`**
  * `Ariviti_Master_Proposal_Template.pptx` — see `04_COMPOUND_Identity_References.md` → Slide Deck Template
  * `2607302150 Ariviti Proposal Template.pptx` / `2608112150 Ariviti Presentation Template.pptx`

**Rule:** the first version of any identity item (email signature, ID card, business card, avatar overlay, virtual background, print file) sets precedent. Escalate it per the Decision Rights Table (`00_STRING_Governance.md` → Implementation & Governance) before release.

---

## ⚡ The TABS Handoff Rule

**TABS** ends at `04_COMPOUND`. The **Content Engine** builds the next three levels from TABS:

```mermaid
graph LR
    A["TABS (Static System)"] -->|"Handoff Boundary"| B["Content Engine (Dynamic Production)"]
    B --> C["Organisms"] --> D["Societies"] --> E["Civilizations"]
```

* **Organisms:** custom slide decks, live web pages, active sales documents.
* **Societies:** multi-channel campaigns, event rollouts, email sequences.
* **Civilizations:** published whitepapers, public websites, active marketing ecosystems.

The five spec files govern everything on the TABS side. It is versioned per `00_STRING_Governance.md` → Version Control. Content Engine work is built *from* TABS but is not part of TABS. A live sales deck can go stale, be deleted, or be customized once without changing the brand system. When a Content Engine pattern repeats often enough to lock, promote it into `04_COMPOUND_References/` as a new template.
