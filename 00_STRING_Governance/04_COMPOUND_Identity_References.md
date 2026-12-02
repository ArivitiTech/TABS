# 04 · Compounds
*Specifies: .pptx · .docx · .html templates · Email Signatures*

- [Download Reference Templates](/04_COMPOUND_References)

## What This File Is

Compounds are complete, sendable files built from Molecules (code/template files), which use Atoms, Particles, and Strings. Each entry below defines a deliverable and its specification.

## Deliverable Reference

| Compound                              | Notes                                                                                 |
| ------------------------------------- | ------------------------------------------------------------------------------------- |
| **This Annexure (`.pptx`)**           | Use as the visual model for future `.pptx` deliverables.                              |
| **Email Signature**                   | See the specification below. For setup, see the Molecules manifest and IT/Workspace policy. |
| **Case Study (`.docx` / web)**        | See the structure below. Use a `.dotx` master or locked web template.                 |
| **One-Pager (`.docx` / `.pdf`)**      | See the full structure below.                                                         |
| **Slide Deck (`.pptx`)**              | See the minimum structure below. Use a dedicated `.potx` master.                      |
| **LinkedIn Post**                     | Text-only. Follows the template below and the Never List (Strings doc).               |
| **About / Leadership Page (`.html`)** | See the template below.                                                               |

---

## Email Signature — Full Specification

### Principle

Signatures are among the most-seen brand assets and drift easily because everyone edits their own. **Lock the template.**

### Standard Template

```
[Full Name]
[Role] · Ariviti

[Symbol icon, 32px]  ariviti.com
[Phone — optional, only if role-appropriate]

Intelligence Amplified.
```

**Typography:** Plus Jakarta Sans only. Space Grotesk and Chillax do not render reliably in email clients.
**Colors:** Name in Soft Black `#2E2E2E`. Role and links in Royal Indigo `#3B3EA9`. No Orange in signatures: small orange text fails contrast (Particles → Accessibility) and renders inconsistently.
**No italics.** This follows the system-wide rule in Particles → Typography.

### HTML Reference Block
*Reference only. The production version should be MJML; see Molecules manifest.*

```html
<table style="font-family: 'Plus Jakarta Sans', Arial, sans-serif; font-size: 14px; color: #2E2E2E;">
  <tr>
    <td style="padding-right:12px;">
      <img src="[symbol-icon-32px.png]" width="32" height="32" alt="Ariviti">
    </td>
    <td>
      <strong style="font-size:15px;">[Full Name]</strong><br>
      <span style="color:#3B3EA9;">[Role] · Ariviti</span><br>
      <a href="https://ariviti.com" style="color:#3B3EA9; text-decoration:none;">ariviti.com</a>
    </td>
  </tr>
  <tr>
    <td colspan="2" style="padding-top:8px; color:#2E2E2E;">
      Intelligence Amplified.
    </td>
  </tr>
</table>
```

### Do / Don't

| Do                                                                                                                    | Don't                                                                                                        |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Use the symbol icon only (32px), never the full lockup. At signature scale the lockup falls below the 24px minimum and blurs | Embed the full-color primary lockup as a large banner image                                                  |
| Use web-safe fallback fonts (`Arial, sans-serif`). Plus Jakarta Sans may not render in Outlook                        | Rely on custom fonts rendering correctly in all mail clients                                                 |
| Keep it to 4 lines maximum                                                                                            | Add quotes, social icons, calendar-booking banners, or promotional graphics. Each one adds upkeep and off-brand risk |
| Update centrally and redistribute (via IT/Google Workspace signature policy if available)                             | Let each employee hand-edit their own signature file                                                         |

**No campaign banners.** Signatures are infrastructure, not marketing space. "Temporary" banners outlast campaigns by months and become compliance debt. Promote campaigns in the newsletter or on LinkedIn.

**Governance:** one person owns the signature template (Decision Rights Table, Strings doc). Ship updates as a single distributed file or workspace policy push, not as an email asking people to update.

---

## The GEO-Ready Content Block
*The base content pattern for every compound below*

LLM/AI search citation works like a second SEO channel. It rewards what the Voice system requires (Strings doc): named claims, sourced evidence, specific outcomes.

```
## [Specific, quotable claim as a heading]

[One-sentence direct answer — the sentence an LLM would lift verbatim]

**Evidence:** [Metric, source, baseline, date]
**Context:** [2–3 sentences of specifics — industry, scale, constraint]
**Attribution:** [Named person or team, role]
```

**Do:** structure every Insights/blog piece, case study section, and FAQ answer this way: a direct-answer sentence, then sourced specifics.
**Don't:** hide the answer in a narrative paragraph. LLM crawlers and skimming readers both favor the answer in the first sentence.

<!-- PRIVATE:START reason="present-tense claim about current site state" -->
**Why this matters now:** an empty Insights section gives LLMs almost nothing structured to find and quote. Each piece published from this template adds to that surface.
<!-- PRIVATE:END -->
<!-- PUBLIC:START -->
**Why this matters:** an empty content section gives LLMs almost nothing structured to find and quote. Each piece published from this template adds to that surface.
<!-- PUBLIC:END -->

---

## Case Study Template

```
1. HERO — Client industry + one-line outcome headline (no company name if confidential)
2. CHALLENGE — 2–3 sentences, specific and quantified where possible
3. APPROACH — what Ariviti actually did, named clearly, no vague "we partnered to..."
4. PROOF BLOCK(S) — see Strings → Atomic Design, minimum 1, ideally 2–3
5. RESULT — outcome in the client's terms, not Ariviti's
6. CTA — single next step, Orange button
```

**Do:** publish short case studies (400–600 words) often rather than long ones rarely. Cadence matters more than length for brand-health metrics and GEO citation.
**Don't:** publish a case study without a named proof point and a validated metric. An unsourced case study breaks the Never List.

---

## One-Pager / Sales Sheet Template

```
Header: Symbol + wordmark, top-left | Contact CTA, top-right
Hero: One outcome-focused headline (Space Grotesk H1)
Body: 3 proof blocks max, laid out horizontally
Footer: "Intelligence Amplified." + contact
```

**Rule:** a one-pager that needs a second page fails the "Clarity" pillar (Strings doc). Cut content; do not add a page.

---

## Slide Deck Template — Minimum Structure

| Slide    | Purpose                                    | Typography                                     |
| -------- | ------------------------------------------ | ---------------------------------------------- |
| Cover    | Wordmark + one-line positioning            | Space Grotesk Bold, Indigo gradient background |
| Problem  | Named, quantified, no Ariviti branding yet | Plus Jakarta Sans                              |
| Approach | What Ariviti does, specifically            | Space Grotesk H2 + body                        |
| Proof    | 1 proof block per slide, never more        | Bold metric, sourced                           |
| Close    | Single CTA, contact                        | Orange CTA button                              |

**Do:** one idea per slide. This applies the Design Philosophy "Clarity" law.
**Don't:** use a bullet list longer than 4 items. Split it into two slides.

---

## LinkedIn Post Template

```
[Hook — evidence-first, one line, no preamble]

[2–3 short declarative sentences — the story, not the pitch]

[One proof point, if applicable]

[Soft CTA — question or invitation, not "learn more"]
```

**Do:** lead with the number or outcome, never "We're excited to announce."
**Don't:** use more than one emoji, and only at the end if at all (Never List, Strings doc).

---

## About / Leadership Page Template

```
For each leader:
[Photo — real, not illustrated] [Name] [Role]
[2–3 sentence bio — one specific credential or proof point, not a title list]
```

**Content guidance:** name leaders and list relevant credentials. This supports "Human-led" and answers "who runs Ariviti" queries.

---

## Template Governance

Each compound above becomes a locked file once built (Figma, Google Slides master, Notion database, `.potx`/`.dotx`). Do not copy from past examples. Team members and agencies start from the locked file. Until it exists, this document **is** the binding standard.