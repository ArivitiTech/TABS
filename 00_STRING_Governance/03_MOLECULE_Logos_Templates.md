# 03 · Molecules
*Tracks: .potx · .dotx · .css · .jsx · .mjml · .json*

- [Download Derived Logos](/03_MOLECULE_Logo_Derivatives)

- [Download Core Templates](/03_MOLECULE_Templates)

## What This File Is (and Isn't)

Molecules are reusable template and code files. This page does not repeat brand rules. It links each file to the document that governs it. Build every molecule from the Strings, Particles, and Atoms documents, not from memory.

Check the "Governed By" column first. That document is the specification for the file.

## Template Library

Two styles cover PowerPoint, Word, web, and social. **Clean** is white, navy, and orange. **Magazine** is cream, charcoal, and orange. Use one style per file.

| Files in `03_MOLECULE_Templates/` | Use |
| --- | --- |
| `00_Start_Here.md` | How to choose and use a template |
| `Ariviti_Clean_Layout_Catalog.pdf`, `Ariviti_Magazine_Layout_Catalog.pdf` | Every PowerPoint layout, with its name |
| `Clean/PowerPoint/`, `Magazine/PowerPoint/` | 16:9 presentation and US Letter print templates (`.potx`) |
| `Clean/Word/`, `Magazine/Word/` | Eight document templates in each style (`.dotx`) |
| `WEB/` | Page starters, design tokens, React and Vue components |
| `SOCIAL/` | LinkedIn post, LinkedIn banner, Open Graph image, email signature |

To create a file that the library does not cover, follow `LLMs.md` → Create a template or file.

## Template Manifest

Each name in the File column is a role name. The physical files that fill each role are listed in `00_ATOMIC_TABS_Intro.md` and `Brand_System_Manifest.md`.

| File                         | Purpose                                                                     | Governed By                                                                   | Owner                   |
| ---------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------- |
| **`ariviti-brand.potx`**     | Locked PowerPoint master — theme colors, slide masters, layouts             | Particles (Color, Type Scale) + Compounds → Slide Deck Template               | Brand owner             |
| **`ariviti-brand.dotx`**     | Locked Word master — heading and body styles, case study/one-pager structure | Particles (Typography) + Compounds → Case Study & One-Pager Templates         | Brand owner             |
| **`ariviti-tokens.css`**     | CSS custom properties for every color and type value                        | Particles → Color Swatches "File Formats to Maintain"; Particles → Typography | Web/product engineering |
| **`ariviti-components.jsx`** | React components for the Component Library                                  | Strings → Atomic Design Methodology, "Component Library — Minimum Viable Set" | Web/product engineering |
| **`ariviti-signature.mjml`** | Responsive email-signature markup; compiles to cross-client HTML             | Compounds → Email Signatures                                                  | IT / Marketing ops      |
| **`ariviti-tokens.json`**    | Design-token export (colors, type scale) for Figma and pipelines            | Particles doc, in full                                                        | Brand owner             |

## Build Principles (apply to every molecule above)

1. **No molecule adds a new value.** The template theme colors are listed in Particles → Template Theme Colors. If a `.jsx` button needs a color not in Particles → Color Swatches, that is a token-level decision. Escalate it per the Decision Rights Table (Strings → Implementation & Governance). Do not add it in code.
2. **Every molecule meets accessibility rules.** Every component in `ariviti-components.jsx` must pass the Fragility Score (Particles → Accessibility) before merge. This covers contrast, alt text props, and keyboard focus states.
3. **Molecules are versioned with the system, not on their own.** A `.css` token file that differs from the Particles doc is a bug. See Version Control (Strings → Implementation & Governance).
4. **Use MJML, not raw HTML, for email.** The signature spec (Compounds doc) is a plain HTML table for readability. The production file should be MJML, which compiles to more reliable cross-client HTML than hand-written tables.

