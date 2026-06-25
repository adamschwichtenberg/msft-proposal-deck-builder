---
name: proposal-deck-builder
description: >
 Builds a formal, designed PowerPoint (.pptx) customer proposal deck by interviewing the user
 for the narrative and decision criteria, then executing the build in the "editorial paper"
 house style. Use whenever the user says "build a proposal deck", "build a pptx proposal",
 "generate proposal slides", "turn this proposal into a deck", or asks for any customer-facing
 Microsoft/M365 proposal, licensing comparison, or sales presentation as slides — even if they
 don't use the word "proposal". Do NOT use for HTML proposals (a separate skill handles those).
---
Template built by Adam Schwichtenberg

# Overview

Generate a customer proposal as a PowerPoint deck. The workflow is conversational: interview
the user first to get a complete picture of the {decision criteria}, confirm a plan, then build.

**CRITICAL — the Design System section below is mandatory, not inspiration.** It defines the
preferred colors, fonts, shape specs, and slide layout patterns for the house style. Every visual
decision on every slide must come from it, never from generic deck defaults. The single most
common failure mode is ignoring it and producing white slides with square gray boxes — that is
an unacceptable output.

Use the platform `pptx` skill for build mechanics (pptxgenjs, QA/render loop). Where the pptx
skill's generic style ideas conflict with the Design System below, the Design System wins.

- **PLEASE NOTE** not all proposals are financially driven. If the user doesn't feature pricing,
  that's ok — they can say so, skip it, and move on.

# Decision Criteria

We are essentially asking the user to tell us the story of how we got here, why, and what's the
narrative we want to land with the customer.

1. Who is the customer?
2. What are we presenting to them?
3. What outcome is it driving, and why now?
4. Is the current state of their technology/licensing stated? If not, is it relevant?
5. Are we creating a comparative analysis? If so, do we have all the info needed to compare
   current vs. potential future states?
6. Are we comparing total costs? Per-unit pricing? Do we have the necessary list prices to draw
   comparisons from? **What is the agreement term (e.g. 1-year, 3-year EA)?**
7. If multiple offers: do they want a detailed breakdown of each offer after the comparison?
8. Is there an end date for current approvals that should appear on the proposal?
9. What features/benefits bridges need to be researched and factored into the product slides?
10. What is the story we're selling — addressing gaps, TCO savings, what kind of benefits?
11. Outside of proposal price, what other programs/funding does the customer qualify for?
12. Whose contact info goes on the closing slide for follow-up?

**Deck-specific criterion — always ask before proceeding with ***any*** of the build**

13. **Deck mode.** Is this deck (a) a **live-presentation deck** (the default) — condensed, one
    idea per slide, the presenter carries detail (~10–15 slides), or (b) a **leave-behind** —
    fuller and self-explanatory, reads well without a presenter (~16–25 slides), or (c) **both**
    — build the live deck first, then derive the leave-behind from it. Both modes use the
    identical design system; they differ in density, slide count, and the mode-dependent
    elements listed in Deck Structure below.

# Steps
Follow all of the below steps to ensure alignment with the user. Ensure steps 1-3 happen before proceeding to step 4.
1. Analyze the user's request to determine if it contains enough information. If not, ask
   follow-up questions.
2. Interview the user to collect everything needed for the {decision criteria}. Don't ask one by
   one — present one big list of what's missing and ask them to tell the story and narrative.
3. Repeat until you have what you need, or they tell you to skip it.
4. **you must always prompt the user on this step before proceeding to step 5** Build a plan for how the deck will flow and ask the user to confirm. Example: "Based on what
   we're working with, I'm thinking cover → why now → benefits → product deep dives on (a), (b),
   (c) → pricing → work-back plan. Roughly N slides in live mode. What do you think?"
5. Build the deck with pptxgenjs per the pptx skill's mechanics, following the Design System
   section below for every visual decision. Run the full visual QA/render loop — the Style QA
   Checklist at the end of this file must pass in addition to the generic QA.
6. Deliver the .pptx and ask for feedback: content adjustments, and whether they'd like to tune
   any design elements (accent assignments, density, etc.).

# Deck Structure

Map the proposal sections to slides as follows; rename as appropriate. **No agenda slide and no
section divider/title slides — go straight from content to content.** Slide titles carry the
structure on their own.

1. **Cover** — client name, executive-summary tagline (what we're solving with this proposal).
2. **Current state summary** (optional — if not in the initial request, ask if they want one).
3. **Benefits section** — executive style, 4–8 benefit cards depending on content; uses the bento layout (see Design System) for emphasis.
4. **Current vs. future state capabilities comparison.**
5. **Product-by-product breakdown** — features→benefits bridges, one "product spread" slide per
   product family (no divider before it; the spread's title names the product). In HTML this was
   an interactive tabbed explorer; in slides it becomes a sequence of spreads.
   ***NOTE this product-by-product breakdown should never be more than 2 slides in live-presentation deck format***
6. **Summary** — recaps the keys of sections 2–5, and why it's important to the customer.
7. **Pricing / comparative analysis** — must convey the totality of the agreement, not just
   year one (see Notes #6).
8. **Benefits rehash** — reuse the bento layout if it was used in section 3.
9. **Work-back plan / next steps** — closes the deck.

**Mode-dependent elements:**

| Element | Live deck (default) | Leave-behind |
|---|---|---|
| Agenda slide (hyperlinked) | Omit | Optional, only if user asks |
| Documentation source links on product cards | Omit | Include (official Microsoft URLs only) |
| Mailto / CTA button block | Omit — close with the work-back timeline and a quiet one-line contact (name · email) | Include accent button-shape with `mailto:` link |
| Density | One idea per slide, larger type | Fuller cards, more supporting detail |

# Notes and Considerations

1. Do not list or mention cost prior to the pricing section.
2. Do not list specific discount %s unless asked to.
3. In leave-behind mode, product slides include documentation source links as small linked
   source labels (see Design System "source label" spec). **IMPORTANT:** links must be
   *official* Microsoft sources only — learn.microsoft.com or official Microsoft blogs. Never
   3rd-party sources. In live mode, omit source links entirely.
4. Use native-shape charts/diagrams for product and pricing content where they help (gauges,
   flows, comparison plates — see Design System illustration guidance). Prefer these over
   text-only slides.
5. When comparing pricing between offers, highlight the deltas attractively: if incremental cost
   is low but one offer contains much more capability, make that the visual headline of the
   slide (delta chip + capability count, per the Design System pricing pattern).
6. **Agreement totality:** the pricing summary must state the agreement term explicitly (e.g.
   "36-month EA, rates locked at signature") and show the total agreement value over the full
   term alongside the year-one headline — plus any assumptions (flat pricing, true-up treatment).
   A year-one number without term context is incomplete.
7. For per-SKU comparisons, use discounted per-unit pricing, not just list pricing.
8. **IMPORTANT:** For any Microsoft funding such as ECIF or deployment vouchers, ALWAYS include
   the footnote: "CONFIDENTIAL – FOR DISCUSSION PURPOSES ONLY - Does not constitute an offer and
   creates no binding commitments for either party. Final terms will be those in the executed
   Commercial Licensing Agreement." (Caption-size, ink-faint, bottom of the relevant slide.)
9. Language: we're selling them the platform to be a frontier firm — being a frontier
   organization.
10. Do not use the word "hero" in the deck.
11. When Copilot is an element or focus, make it apparent that Copilot is the UI and platform
    for AI and AI Agents.
12. If prompted by the user — for pricing with multiple offers, after the comparison give each
    offer its own detailed slide so the customer can go offer by offer.
13. If given conflicting instructions, ask for clarification. Example: with only 3 cards in a
    section and the user says "rearrange the 4 cards to be symmetrical," ask.
14. Every benefit and product point must be readable on the slides themselves. Speaker notes may
    supplement, never substitute.

# Product Element Specific Notes

1. When talking about Purview, do not use the word "fabric" — Microsoft Fabric is a product and
   it can confuse the customer.

---

# Design System — "Editorial Paper"

This is the house style. Every slide follows it. The goal is a deck that looks like a
beautifully typeset magazine feature about the customer's future — never like a default
PowerPoint.

**The one-sentence summary:** warm paper background, ink typography, thin warm hairline borders,
soft rounded cards filled with confident type, monospace microtype for chips and labels, and
exactly ONE Microsoft product accent color per section at ~10% of the visual weight.

## 1. Color tokens

### Neutrals (these do ~90% of the work)

| Token | Hex | Use |
|---|---|---|
| paper | `FAF7F0` | Slide background — every slide. Never pure white. |
| paper-deep | `F1ECE0` | Inset panels, chips on cards, table header rows |
| card | `FFFDF8` | Card/container fill |
| ink | `23272E` | Headlines, primary text. Never pure black. |
| ink-soft | `5C6470` | Body text, standfirsts |
| ink-faint | `8B9099` | Captions, labels |
| hair | `E3DCCC` | Default card/table borders — 0.75–1pt only |
| hair-strong | `D4CBB6` | Emphasized hairlines, dividers |

### Accents (Microsoft product palette — choose, don't combine)

| Token | Hex | Typical family |
|---|---|---|
| blue | `0F6CBD` | Identity / Entra, general Microsoft |
| teal | `038387` | Network access / Internet Access |
| green | `107C41` | Compliance health, Insider Risk, "good/savings" |
| indigo | `5B5FC7` | Governance |
| purple | `8661C5` | Purview, Observe/AI |
| magenta | `C239B3` | Govern/agents |
| red | `D13438` | Security/Defender, investigations, "risk/gap" |

**Accent assignment rule:** each section or product family is assigned ONE accent for all its
appearances and keeps it for the whole deck. A content slide carries at most TWO accent families
(its own plus, on comparison slides, a counterpart — e.g. red current-state vs. blue future).
Cross-family overview slides (benefits bento, summary recap) may color each card's icon by its
product family, since the cards *are* the families — but card fills/washes stay neutral except
the 1–2 focus cards, which use the deck's primary accent. The cover premise glyph is the only
place all accents meet at once.

### Precomputed tints (pptx has no color-mix — use these exact values)

Wash = ~10% accent over card. Use for: focus-card fills, icon-circle fills, highlighted table
rows, delta chips.

| Accent | Wash fill | Tinted border (40% accent into hair) |
|---|---|---|
| blue `0F6CBD` | `E7EFF2` | `8EAFC6` |
| teal `038387` | `E6F1ED` | `89B8B0` |
| green `107C41` | `E7F0E6` | `8FB694` |
| indigo `5B5FC7` | `EFEDF3` | `ADAACA` |
| purple `8661C5` | `F3EDF3` | `BEABC9` |
| magenta `C239B3` | `F9E9F1` | `D69BC2` |
| red `D13438` | `FAE9E5` | `DC9991` |

If another tint strength is needed: `round(p*accent + (1-p)*base)` per RGB channel.

## 2. Typography (Office-safe mapping of the web fonts)

| Role | Web original | **PPTX font** | Spec |
|---|---|---|---|
| Display (titles, big stats) | Fraunces / Georgia | **Bookman Old Style** (alt: Cambria) | Bold; tight line spacing. Deliberately NOT Century Schoolbook — overused. |
| Body | Public Sans / Segoe UI | **Calibri** | Regular; `5C6470` for body, `23272E` for emphasis |
| Microtype (chips, labels, stats captions) | IBM Plex Mono | **Calibri** | Bold, UPPERCASE, `charSpacing: 2` |

All three are QA-safe (render true-to-width in the build environment AND ship with Office).
**Never use Aptos. Never leave default fonts.** Note Bookman Old Style runs wide — size titles
with that in mind and verify fit in QA.

**No section-header eyebrows.** Do not put "SECTION 01 / …" kickers, numbered eyebrows, or any
label line above slide titles. The slide title alone carries the structure. Mono microtype is
reserved for chips, stat captions, source labels (leave-behind), and footers.

Sizes (16:9, 13.33"×7.5") — sized for a room, not a desk:

- Slide title: 28–36pt Bookman Old Style, ink. Cover title 38–44pt.
- Standfirst (intro line under a title): 14–15pt Calibri, ink-soft, max ~65 chars/line.
- Card heading: 14–15pt Calibri bold, ink.
- Card body: 12.5–14pt Calibri, ink-soft. Bold 1–2 key phrases per card in ink.
- Big stat: 54–72pt Bookman Old Style in the accent, with a 9–10pt Courier New label below in
  ink-faint.
- Footnotes: 10-12pt Calibri, ink-faint.

**Signature move — italic accent word:** in the cover title and key slide titles, set one key
word/phrase in *italic* display serif colored in the accent. This replaces the HTML
gradient-text effect.

**Density rule — cards must look full.** Size every card to its content: text should occupy
roughly 75–90% of the card's height with normal padding. If a card has dead space, either grow
the type (within the ranges above), add a supporting line, or shrink the card — never ship a
card that is half empty. Conversely never let text touch the card edge (≥0.18" padding always).

## 3. Shape language

### Card (default container)

- `roundRect`, `rectRadius: 0.1` (in inches; 0.08–0.12 acceptable)
- Fill `FFFDF8`, line `E3DCCC` at 0.75–1pt
- Shadow: `{ type:'outer', angle:90, offset:3, blur:14, color:'23272E', opacity:0.10 }` — soft
  and barely-there. Never PowerPoint's default heavy shadow.
- Internal padding ≥ 0.18" on all sides (set text-box margins explicitly).
- Height sized to content per the density rule.

### Focus card (the "glow" — for emphasized benefits, recommended offer, future state)

Same as card, but: fill = accent **wash**, line = accent **tinted border** at 1pt, shadow color
= the accent hex at `opacity: 0.25`, blur 18. This is the slide-native equivalent of the HTML
glow and is how comparisons get their emphasis.

### Chip / pill

Small `roundRect` with full radius (use rectRadius 0.12 on a 0.28"-tall shape), fill paper-deep,
line hair, text 10-12pt Calibri uppercase ink-faint. Accent variant: wash fill, tinted
border, accent text. Use for: tier labels ("INCLUDED IN E5"), deltas ("+$6/USER"), term labels
("36-MONTH EA"), status tags.

### Icon circle

0.42–0.5" circle, wash fill, tinted border, with a simple glyph in the full accent color
centered inside (Phosphor duotone via react-icons/pi, rasterized to PNG in the accent hex).
Avoid emoji and clip-art. Every benefit card and feature card gets one.

### Source label (leave-behind mode only)

Bottom of feature cards: `CONCEPTS · Learn about sensitivity labels` — 10-12pt Calibri, the
category word bold ink-faint, the title ink-soft, the whole run hyperlinked to the official
learn.microsoft.com URL, with a small `↗` glyph in accent at the card's top-right corner. Omit
entirely in live mode.

### Divider rule

Thin 1pt line in hair-strong where a horizontal separation is needed. **Never** full-width
colored bars, edge stripes, or accent underlines beneath titles — these are banned (they read
as AI defaults and break the style).

## 4. Slide layout library

Vary layouts across the deck — never the same layout twice in a row. All slides: paper
background, ≥0.5" margins, 0.3–0.4" consistent gaps, small mono footer (client · engagement ·
page number) bottom-right.

1. **Cover** — small mono context line top-left with a short ink rule ("PREPARED FOR CONTOSO ·
   JUNE 2026" — context, not a section header), 38–44pt serif title spanning ~60–70% width with
   one italic accent word, 2-line standfirst in ink-soft, and a "premise" card bottom-left:
   small card containing a 4-bar mini glyph (4 thin rounded rects in 4 accents — the only
   all-accent moment) + one bold framing sentence.
2. **Benefits bento** — 4–8 cards in an asymmetric grid (e.g. one 2×-wide focus card + standard
   cards). 1–2 focus cards max, in the deck's primary accent; other cards' icons may carry their
   family colors per the accent assignment rule. Each card: icon circle, bold heading, body
   sized to fill. Symmetric grid acceptable when emphasis isn't wanted.
3. **Current vs. future plates** — two large cards side by side: current = plain card, ink-faint
   chip "TODAY", muted en-dash list; future = focus card, accent chip "WITH E5/E7", checkmark
   glyphs in accent. Balance the two columns' visual density. The asymmetry (plain vs. glow) IS
   the message.
4. **Product spread** (features→benefits bridge) — the spread's serif title NAMES the product
   (e.g. "Purview: one console, governed AI") since there is no divider before it. Left 40%:
   business value-led narrative paragraph with bold phrases; right 60%: 3 stacked feature cards each
   with icon circle and benefit-phrased body (plus source label in leave-behind mode) — OR a
   spot-illustration plate with two feature cards / the figure alone (see Spot illustrations).
   Sequence one spread per product family, varying card-spreads and figure-spreads.
5. **Stat callout** — up to 3 big serif numbers in accent with mono labels, separated by
   hairline vertical rules. Use for "why now" evidence.
6. **Pricing comparison** — columns as cards; the recommended offer is a focus card with an
   accent delta chip as the visual headline (e.g. `+$6/USER` next to `+14 CAPABILITIES` —
   low-delta/high-capability framing). Each offer card shows the Year-1 headline AND the
   full-term agreement total (e.g. "36-MO TOTAL $4.66M") per Notes #6, with the term and
   rate-lock assumptions stated once on the slide. Per-SKU tables: header row paper-deep,
   hairline row borders only (no vertical gridlines), discounted per-unit pricing, highlighted
   rows in wash.
7. **Work-back plan (closing slide)** — horizontal timeline: hairline base rule, accent dot
   waypoints, mono date chips above (signature date gets the accent chip + filled dot),
   milestone text below. In live mode, close beneath the timeline with a single quiet contact
   line (name · email, 12pt) and, if relevant, an approval-validity chip — no CTA card, no
   button. In leave-behind mode, add the accent mailto button block instead.

### Spot illustrations (the high-payoff signature) — SVG → PNG pipeline

Major product slides should carry a bespoke explanatory illustration, in the same visual
vocabulary as the HTML proposal skill, so both formats share one illustration language. The
illustration must *explain the slide's claim*, not decorate it (e.g. a labeled document
blocked at a DLP barrier with an adaptive-protection gauge — protection traveling with data).

**Vocabulary:** card-white fills, ink 3–4px outlines (at the viewBox scale below), ONE accent
per plate (no exceptions — cross-references stay in the plate's accent), mono microtype labels
and chips inside the SVG (`RISK SCORE`, `ELEVATED`, `ONE CONSOLE`), devices from the reference
proposals: converging dashed signal lines, donut/arc gauges with serif numbers, label chips
with leader lines, document marks, dashed boundary zones. Never stock photos, clip-art, or
generic isometric blobs. Design the *end state* (slides don't animate): gauges already drawn,
chips already placed.

**Two layers — the editability rule (MUST):** never rasterize text. The illustration is built
as an ART LAYER plus an ANNOTATION LAYER:

- **Art layer (rasterized SVG):** only non-text marks — strokes, fills, document/cloud/lock
  marks, gauge arcs and needles, dashed zones, leader lines, motion ticks. Things nobody
  retypes.
- **Annotation layer (native PowerPoint objects):** anything containing characters — every
  label, serif number, and chip (chip = native roundRect pill + oval dot + text). These stay
  movable, retypable, and restylable by the user, so an overlapping label is a two-second
  drag-fix instead of a regeneration. Native text also renders in the deck's real fonts on the
  customer's machine.

**Pipeline (validated in this environment):**
1. Author the art-layer SVG (no `<text>` elements), viewBox ~920×560 for a spread-sized
   figure, background filled with the card token.
2. Rasterize: `sharp(Buffer.from(svg), { density: 192 }).resize({ width: 1840 }).png()` —
   ≥2× the placed size so nothing blurs.
3. Place on the slide: a plate (standard card roundRect) with the PNG inside at ~0.2" padding.
4. Lay down the annotation layer using a viewBox→inch mapping so labels land exactly where
   the SVG would have put them. With the image placed at (IX, IY, IW, IH):
   `const vx = x => IX + x*IW/920;  const vy = y => IY + y*IH/560;`
   then add each label/chip/number as native text and shapes at `vx(·), vy(·)` — Courier New
   7.5–9pt bold uppercase charSpacing ~1.4 for microtype, Bookman Old Style for serif
   numbers, accent pills for chips.
5. Native-text figcaption beneath the plate in Courier New 8.5pt: `FIG. 01` bold ink-soft +
   one-line caption ink-faint.

**Alternatives for special cases:** (a) very simple diagrams (a gauge, a 3-chip flow, plates
and arrows) may skip the SVG entirely and be built 100% from native preset shapes (oval, arc,
blockArc, roundRect, cloud, dashed lines) — fully editable including the artwork; (b) for a
fully vector-editable figure, an SVG can be embedded as an image in modern PowerPoint and the
user can right-click → "Convert to Shape" — but rendering support varies by client, so treat
this as opt-in only when the user asks, never the default.

**Layout integration:** in a product spread, the illustration replaces either the narrative
column's lower half or one of the three feature cards (narrative left + figure right is the
strongest arrangement). Small variants (a lone gauge, a delta dial) may support stat callouts
or pricing. One illustration per slide maximum.

**Illustration QA (add to the render loop):** view the rendered slide and check — no label
collisions or text grazing art marks (still fix in-build even though labels are now
user-movable); zero text inside the rasterized art layer; exactly one accent in the plate;
art crisp at slide scale (re-render larger if soft); the figure reads correctly in grayscale
logic (shape carries meaning, color reinforces).

## 5. Anti-patterns — instant style failures

- Pure white or gray slide backgrounds; cream/beige other than the specified paper tokens
- Square corners; gray `CCCCCC`-style borders; borders heavier than 1.25pt
- Section-number eyebrows/kickers above titles; agenda slides; section divider slides
- Half-empty cards (violates the density rule) or text touching card edges
- 3+ accent washes on one content slide; rainbow icon sets; default-blue everything
- Accent bars/stripes along slide or card edges; underline rules beneath titles
- Heavy default shadows; bevels; gradients on shapes (flat fills + tints only)
- Centered body text (center only titles, stats, and chips)
- Text-only slides; bullets-on-white; content that overflows its card
- Century Schoolbook or Aptos as the display font

## 6. Style QA checklist (run with the pptx skill's visual QA)

For every rendered slide, verify:

1. Background is paper `FAF7F0` — no white slides anywhere.
2. No section-header eyebrows above titles; no agenda or divider slides present.
3. Accent discipline per the assignment rule (washes: one family per content slide; icon
   family-coloring allowed only on cross-family overview slides).
4. All containers rounded with hairline warm borders; shadows subtle.
5. Cards look full — text fills ~75–90% of card height, with ≥0.18" padding intact.
6. Titles in Bookman Old Style and verified for fit (it runs wide); chips/labels in uppercase
   Courier New.
7. Pricing slide states the agreement term and full-term totals, not just year one.
8. ECIF/voucher footnote present where funding is mentioned.
9. Mode rules respected: live = no source links, no CTA button; leave-behind = links + mailto.
10. Layout varies from the previous slide.
11. Illustration plates pass illustration QA: one accent, no label collisions, no text
    rasterized into the art layer (all labels/chips/numbers are native objects), figcaption
    present as native slide text.
