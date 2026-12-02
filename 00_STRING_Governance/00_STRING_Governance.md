# 00 · Strings
*Contains: Design Philosophy · Atomic Design Methodology · Voice, Tone & Vocabulary · Implementation & Governance*

Strings are the system's rules. Every particle, atom, molecule, and compound must trace back to them. Anything that cannot be justified against this file is off-system.

- [Download Brand Guidelines](/00_STRING_Governance)

---

## Part 1 — Design Philosophy
*Reference: Core BG page 3 ("Meaning")*

### The Governing Idea

Core BG states: *"Ariviti is built on the belief that the future of AI is guided by human wisdom."*

Every design decision must pass one test:

> **Does this make the human judgment visible, or does it make the AI look autonomous?**

A layout, animation, or copy block that makes AI look like it works alone contradicts the brand, however polished it is.

### Three Pillars → Three Design Laws

Core BG names three qualities: **clarity, confidence, purposeful innovation.** Each becomes an enforceable design law.

| Pillar                    | Design Law                                            | In Practice                                                                       |
| ------------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Clarity**               | One idea per screen / one idea per slide              | No dashboard-style pages with five messages above the fold                        |
| **Confidence**            | State the claim once, plainly, and stop               | Avoid unnecessary qualifiers; state uncertainty accurately; use no exclamation marks |
| **Purposeful Innovation** | Every "new" element must trace to a functional reason | Add an element only because it does something, not because it looks modern       |

### Derivation Chain — How a Decision Traces Back

Example: why is the CTA button Vibrant Orange, not Royal Indigo?

```
Governing Idea: human wisdom guides AI, not the reverse
      ↓
Pillar: Purposeful Innovation — orange = "energy, creativity, forward momentum"
      ↓
Token: Vibrant Orange (#FF4D1C) reserved for action, never for information
      ↓
Component: Primary CTA button — orange fill, white text, Space Grotesk SemiBold
      ↓
Rule: Orange never carries body text (fails AA contrast — see Particles doc, Accessibility),
      so it is confined to short, large, high-confidence calls to action
      ↓
Page: Every page has exactly one orange CTA — never two competing actions
```

Anyone should be able to trace any finished asset back to the governing idea through this chain. If they cannot, the asset is off-system.

### What Ariviti Is Not (the design version of the Never List)

| Not This                                                                               | Because                                                                   |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| A "cutting-edge AI lab" aesthetic (dark mode, neon gradients, glitch effects)          | Signals hype, not evidence. Contradicts Evidence-first.                   |
| A generic enterprise-SaaS template (rounded cards, pastel illustrations, flat mascots) | Looks like every B2B SaaS landing page. No differentiation.               |
| A consultancy-generic deck (stock handshake photos, bullet-wall slides)                | Contradicts Clarity. Bullet walls break one idea per slide.               |

<!-- PRIVATE:START reason="discloses revenue mix / go-to-market strategy" -->
### The Real-World Tension to Design Around

Most of Ariviti's revenue comes from services and outsourcing. Platform work (TurfAI) is a strategic wedge, not the whole business. This creates a design risk: **a site that looks fully platform-focused misrepresents the company to enterprise buyers doing due diligence.** Experienced buyers notice the mismatch.

**Design response:**
- Platform pages (TurfAI, CoE) get full design-system investment. They carry the differentiation story.
- Services pages get the same typographic and photographic care. Do not style them with leftover templates.
- Site navigation must not imply platform-only revenue (for example, five platform items and one buried "Services" link). Navigation structure is a design-philosophy decision, not only an IA decision.
<!-- PRIVATE:END -->

### One-Sentence Test for Any New Asset

Before release, ask: **"Would a technical evaluator trust this, and would a human buyer feel understood by this — at the same time?"** An asset that meets only one of the two is not finished.

---

## Part 2 — Atomic Design Methodology
*The missing layer between "guidelines" and "shipped pages"*

### Why This Section Exists

Brand guidelines define particles (hex codes, fonts) but rarely how they combine into a page. Designers then re-derive the logic each time, which costs small teams the most hours. This section fills the gap.

### The Hierarchy

| Level          | Contains                                       | Ariviti Example                                                                                         |
| -------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Tokens**     | Raw values — colors, type sizes, spacing units | `#FF4D1C`, Space Grotesk Bold 48px, 8px spacing unit                                                    |
| **Components** | A single-function combination of tokens        | Primary CTA button: Orange fill + white Space Grotesk SemiBold + 24px min                               |
| **Patterns**   | Reusable multi-component blocks                | The **Proof Block**: claim (Space Grotesk) + metric (bold, large) + source line (small, Soft Black 60%) |
| **Sections**   | Complete functional page zones                 | Homepage hero, case study "Results" section, About page leadership grid                                 |
| **Templates**  | Full page types, pre-populated, ready to fill  | Case study template, one-pager template, LinkedIn carousel template                                     |
| **System**     | The live, governed asset library in production | ariviti.com, sales kit, deck library, case study library                                                |

**Rule:** nobody designs a Section or Template from scratch. Assemble them from governed Components and Patterns. This keeps a two-person team's output as consistent as a twenty-person team's. Consistency comes from construction, not review.

### The Proof Block

The most reused pattern: web, decks, case studies, and LinkedIn. It is also the basic unit for GEO/LLM citation (see the Compounds manifest, Templates entry).

```
[CLAIM — one line, Space Grotesk SemiBold]
[METRIC — large, bold, the number does the work]
[SOURCE — "Production data, Q[X] 20XX, [Client industry, not name if confidential]"]
```

**Do:** build every case study, LinkedIn metric post, and deck slide with a proof point from this exact pattern.
**Don't:** let copywriters format metric callouts freely. Inconsistent formatting causes brand-compliance audits to fail.

### Component Library — Minimum Viable Set

A two-person team needs these components, tightly governed. It does not need forty.

| Component       | Token Rules                                                            |
| --------------- | ---------------------------------------------------------------------- |
| Primary CTA     | Orange fill, white text, Space Grotesk SemiBold, 24px min              |
| Secondary CTA   | Indigo outline, Indigo text, transparent fill                          |
| H1              | Space Grotesk Bold, 48–72px                                            |
| H2              | Space Grotesk SemiBold, 28–36px                                        |
| Body            | Plus Jakarta Sans Regular, 16–18px min                                 |
| Proof Block     | See above                                                              |
| Leadership card | Photo + name + role + one proof point (never a group photo substitute) |
| Case study card | Client industry + challenge headline + one Proof Block + CTA           |

### Derivation Discipline

Anyone proposing a new component, internal or agency, must answer three questions before it enters the library:

1. **Which token does it use, and is that token already governed?**
2. **Which existing component does it replace or extend — why wasn't the existing one sufficient?**
3. **Can it be described in one sentence to someone who's never seen it?**

If #3 needs more than one sentence, it is two components. Split it.

### Subsidiarity in Practice

The page builder makes component-level decisions (for example, a new button state). Token-level decisions (new color, new font) go to the brand owner. The full decision-rights table is in Part 4.

---

## Part 3 — Voice, Tone & Vocabulary
*Reference: Core BG pages 16–17*

### Voice Rules

Use a flat, direct, factual tone. Write in plain language and short declarative sentences. State the point first and stop when it is clear. Remove hype, AI clichés, corporate filler, dramatic hooks, metaphors, inflated promises, rhetorical questions, exclamation marks, repetition, and decorative language.

| Rule | Apply it |
| --- | --- |
| **Clear** | Use specific words and one main idea per sentence. |
| **Knowledgeable** | Include relevant domain details. Avoid generic claims. |
| **Evidence-first** | Cite factual claims and provide each metric's source and baseline. |
| **Human-led** | Make people, actions, or outcomes the subject. Describe AI as a tool where relevant. |

### Claims and Evidence

Support external claims with evidence. Explain why the result matters.

1. **Claim** — state what changed.
2. **Evidence** — provide the source, measurement, and baseline.
3. **Outcome** — explain the verified effect.

Do not present unsupported claims as established results. If evidence is unavailable, state that the claim needs verification.

### Vocabulary — Use This, Never This

| Avoid | Write instead |
| --- | --- |
| "We leverage AI to accelerate digital transformation." | Name the task AI performs and the verified result. |
| "Our platform delivers cutting-edge AI solutions." | Name the specific service, method, or capability. |
| "AI-powered" without an explanation | State what the AI does and what it produces. |
| "Innovative," "next-generation," or "revolutionary" | Describe the specific mechanism or result. |
| "End-to-end solution" | Name the starting point and endpoint. |
| "Human in the loop" | Say "human-led" or name the person's role. |
| "Transformation" without detail | State the change, timeframe, and verified measure. |
| "Full-stack AI" | Name the specific layer or capability. |

### The Never List

These rules apply to all external copy.

- **Never** publish a metric without a source and baseline.
- **Never** use passive voice when an active sentence is clear.
- **Never** use hype terms without naming a specific, verifiable mechanism.
- **Never** open a case study, deck, or About page with company history.
- **Never** give a technical process more prominence than the relevant human outcome.
- **Never** use exclamation marks.
- **Never** present a target or pilot result as an achieved outcome.

### Writing Style

Write like a knowledgeable engineer explaining the subject to a non-specialist. Be precise, direct, and respectful.

### Tone by Format

| Format | Guidance | Length |
| --- | --- | --- |
| Website hero copy | State one specific claim and its relevant qualifier. | One sentence. |
| LinkedIn post | Use short, factual statements and cite evidence. | Under 8 lines before "see more." |
| Case study | Organize around challenge, approach, and result. State uncertainty accurately. | Only the detail needed to explain the evidence. |
| Sales email | Focus on one outcome. Make the subject line specific. | Under 120 words. |
| Leadership bio | Name the person, role, and relevant credentials. | 2–3 sentences; one proof point per person. |

**Evergreen version:** name leaders and describe their roles and relevant experience.

---

## Part 4 — Implementation & Governance
*The capstone — how the system stays alive with a small team*

### Principle: Subsidiarity

**Decide at the lowest level able to decide. Escalate only what is irreversible or system-wide.** Clear decision rights let a small team ship fast and stay governed.

### Decision Rights Table

| Decision                                   | Who Decides            | Escalates To                           | Why                                                               |
| ------------------------------------------ | ---------------------- | -------------------------------------- | ----------------------------------------------------------------- |
| Copy edits within voice/vocabulary rules   | Content creator        | No escalation                          | Reversible, low-risk, template-governed                           |
| New component (button state, card variant) | Designer/builder       | Brand owner (async review)             | Affects the system but is reversible                              |
| New color, new font, tagline change        | —                      | **CEO**                                | Irreversible at scale; defines the whole system                   |
| Logo modification of any kind              | —                      | **CEO**                                | The least reversible asset in the system                          |
| Case study / metric publication            | Content creator drafts | Delivery team confirms metric accuracy | Evidence-first requires non-marketing sign-off on numbers         |
| External agency brand compliance           | Agency                 | Brand owner, pre-work                  | Contract condition, set before work starts, not reviewed after    |

**Do:** publish this table where the team can see it. Most bottlenecks come from people escalating decisions that were theirs to make.
**Don't:** use "brand safety" as a reason to centralize every decision. Brand systems fail from neglect more than misuse.

### Approval Pipeline (async by default)

```
Draft → Self-check against Never List + Fragility Score → Async review (24hr SLA) → Publish
```

**Do:** run every review as an asynchronous comment thread, not a meeting. A 24-hour SLA on brand review is achievable without anyone's calendar.
**Don't:** make brand review a synchronous bottleneck. If reviews keep needing live meetings, the guidelines are unclear. Revise them.

<!-- PRIVATE:START reason="live audit numbers and current-state admissions" -->
### Quantify Fragility: The Brand Health Scorecard

Measure brand health with defined indicators.

| Metric                              | Method                                                                                                    | Fragility If Ignored                                                                                                   |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **LLM/GEO citation rate**           | Each quarter, ask ChatGPT/Perplexity/Google AI "best AI implementation partners [category]" and count citations | **Currently near-zero** because the Insights section is empty. This is the most fragile metric in the system now. |
| **Named leadership presence**       | Count named leaders with bios on the About page                                                           | **Currently zero.** This undercuts the Human-led claim.                                                                |
| **Case study depth**                | Count published case studies with full Proof Block structure                                              | Currently thin. Each unpublished engagement is a lost GEO/trust asset.                                                 |
| **Contrast compliance**             | Run Fragility Score (Particles doc, Accessibility) on 5 random assets/quarter                             | Orange misuse is the most common failure. Catch it before external distribution.                                       |
| **Voice compliance**                | Brand owner reviews 10 random assets/quarter against Never List                                           | Unchecked drift builds up unnoticed.                                                                                   |
| **Visual recognition (blind test)** | Strip logo from 5 assets, show 5 ICP-profile testers, ask "which company?"                                | Tests whether the *system*, not only the logo, makes the brand recognizable                                            |

**Do:** score these quarterly and log the trend. One quarter is noise; three quarters is a trend.
**Don't:** stop measuring after a passing score. Brand health needs ongoing maintenance.

### The Three Structural Risks
*From the last site audit — resolved here as governance items, not one-off fixes*

| Risk                                                             | Root Cause                                                             | Governance Fix                                                                                                               |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Meta-keywords carrying irrelevant taxonomy site-wide             | No owner for technical SEO hygiene                                     | Assign an owner. Add to the quarterly audit checklist.                                                                       |
| Platform-forward site presentation vs. services-dominant revenue | No navigation/IA governance tying site structure to actual revenue mix | Review nav structure annually against the actual revenue split. Platform is the differentiation story, not the whole story. |
| Thin case studies, empty Insights, unnamed leadership            | No content cadence or template enforcement                             | Use Templates (Compounds manifest) and the GEO-Ready Content Block as the default. Track cadence in the scorecard above.     |
<!-- PRIVATE:END -->

### Version Control

| Element               | Rule                                                                                         |
| --------------------- | -------------------------------------------------------------------------------------------- |
| Guidelines versioning | This annexure set versions with the core BG. Cite the core BG version in every file header.  |
| Asset library         | One source of truth (Drive/Figma/Notion — pick one, not three)                               |
| Change log            | Log every material change (new component, new color use case) with date, author, and reason |

### Onboarding

Everyone producing external content, internal or agency, completes a **single-session walkthrough** of: Voice/Vocabulary Never List, Logo Don'ts (Atoms doc), Accessibility Fragility Score (Particles doc), and the Decision Rights Table above. Under 60 minutes. Longer means the guidelines are too complex.

### Final Principle

**A brand system that a two-person team cannot run without constant senior review is a bottleneck, not a system.** Every rule here is designed to enforce itself: templates make compliance the default, the scorecard shows fragility, and the decision-rights table makes escalation the exception.
