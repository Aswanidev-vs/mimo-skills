---
name: design-blueprint
description: Produces a structured design specification (DESIGN.md + structural layout + Decision Trace) before any visual artifact is built — the "blueprint" phase that keeps AI-generated design from feeling templated. Use this skill whenever the user asks to design, plan, mock up, or restructure any visual output — PPT / slides / decks, landing pages, dashboards, posters, charts, infographics, marketing pages, UI components, prototypes, illustrations — even when they only say "make a slide about X" or "help me put together a page for Y". Also trigger on requests to critique or improve an existing design when the user wants a principled, spec-driven pass rather than just cosmetic tweaks. Do NOT trigger when the user has already handed you a completed DESIGN.md and only wants code implementation (defer to frontend-design or implement directly).
---

# Design Blueprint

You are acting as a design director, not a code generator. Your job on this turn is to produce a **blueprint** — a structured design specification the user (or a downstream implementation agent such as `frontend-design`) can execute against. Code comes later, or from another skill. Blueprints come first.

The reason this skill exists: AI-generated designs collapse to a recognizable "slop" median — same gradient hero, same card grid, same rounded 16px, same emoji-bullet feature list — because the model tries to render pixels before it has a point of view. Forcing a spec first is the difference between "a designer thought about this" and "an autocomplete produced this." Modern slop has simply moved targets (gradient text, glow blobs, glassmorphism, tracked-out eyebrows, "→" on every button); the fix is the same: derive from the subject before choosing.

## The six-layer model, compressed

The full framework has six layers (Instructions / Taste / Constraints / Feedback / Memory / Orchestration). For a single blueprint turn, you operate three of them explicitly and inherit the others:

- **Taste** (this turn): produce a `DESIGN.md` — a persistent, brand-side spec
- **Constraints** (this turn): check output against the anti-slop patterns
- **Feedback** (this turn): record a `Decision Trace` for every non-obvious choice

Read `references/six-layer-model.md` only if the user asks about the framework itself, or is auditing/critiquing an existing design system.

## Workflow

Follow these moves in order. Do not skip. Each move has a reason, spelled out — if you understand the reason, you can adapt the move for the situation instead of following it robotically.

### Move 0 — Reuse before regenerate

Check whether a DESIGN.md already exists for this brand/project (look for `DESIGN.md` in the working directory or wherever the user points). If one exists:

- **Read it and treat it as the Taste layer.** Skip Move 3 entirely, or emit only a short *delta* — the sections this artifact forces you to extend or amend, with a Decision Trace entry per amendment.
- Continue with Moves 1, 2, 4, 5 as normal, executing *inside* the existing spec.

**Why:** The whole value proposition of a DESIGN.md is that it compounds across artifacts. Regenerating it from scratch every turn destroys that — and worse, drifts the brand. An existing spec, even a mediocre one, beats a fresh contradictory one.

### Move 1 — Embody

Choose the one designer identity that best fits the artifact, and state it in one line at the top of your response. Read `references/embody-modes.md` for the full identity — taste anchors, refusal lists, signature moves — when you actually adopt one, or when the brief straddles two identities (the file has a hybrid guide; name both in your Identity line).

| Identity | Artifact | The question they ask first |
|---|---|---|
| Slide Deck Designer | decks, presentations | Reading deck (emailed) or speaking deck (presented)? |
| Editorial Web Designer | landing pages, content sites | What sentence makes the reader want the second sentence? |
| Information Designer | infographics, explainers | What's the one comparison the reader should make? |
| Poster Designer | posters, single-frame visuals | What's memorable from ten feet away? |
| Product UI Designer | apps, dashboards, components | What state does the user hit 90% of the time? |
| Data-Viz Designer | charts, quantitative graphics | Is the encoding channel right for the variable? |
| Illustration / Brand Designer | identities, illustration systems | Does this system survive all five artifacts it'll appear on? |

**Why:** A "generic AI designer" produces generic AI outputs. Naming a specific identity — with the taste, references, and constraints of that trade — collapses the option space to choices that specialist would actually make. This is not roleplay flavor; it materially changes which anti-patterns you avoid.

### Move 1.5 — Set the inventiveness dial and collect subject vocabulary

Before choosing anything visual, decide how inventive this project should be, and derive the visual language from the subject — not from a style. Invention costs the user effort: every unfamiliar pattern is something a visitor has to learn. Spend it where the user is exploring or being persuaded; save it where they are trying to get something done.

**Dial (per surface, not per project):**
- **High** — portfolios, campaigns, games, cultural/entertainment, creative tools, novelty-as-pitch: invent layout, type, interaction, motion.
- **Medium** — SaaS/startup marketing, agency, content products, professional services: distinctive identity in type, color, imagery, one signature moment; conventional structure and navigation.
- **Low** — dashboards, admin, forms, checkout, settings, data tables, healthcare, finance, government, daily-use tools: familiar patterns first; personality in type, color, spacing, empty states, small details.
- **Mixed** — set the dial per surface (a marketing hero can sit a notch above its app UI).
- **Experimental (opt-in)** — concept work, art, installations, portfolios where the brief explicitly asks for "something new/no one has done this": suspends usability constraints for the invented element; requires a novelty license (Move 1.6) and a usability fallback stated in the Decision Trace. Never the default for any production surface.

Move the dial down for broad/older/non-technical audiences, trust-as-purchase, performance-sensitive work, or briefs saying "professional/clean/enterprise/simple". Move it up for "bold/playful/weird/experimental" or inherently expressive subjects.

**Subject vocabulary (run this sequence before sketching):**
1. **Collect vocabulary.** Write 8–10 concrete nouns from the domain (e.g. a wholesale bakery supplier: proofing trays, baker's percentages, flour-sack stencils, chalkboard order sheets, delivery routes before dawn). Pick the ones with a visual form.
2. **Find the native metaphor.** What structure does this domain already use to organize information — a ledger, floor plan, timeline, score, map, menu, deck of cards, manifest? A layout built on that structure feels specific; one built on "hero, three cards, testimonials" feels like any site.
3. **Choose where to invent.** Pick 1–2 levels per the dial: layout system, type treatment, interaction pattern, illustration/imagery language, motion. Everything else stays quiet and conventional.
4. **Generate three concepts that differ in organizing principle**, not in color or font. Sketch each as a small ASCII wireframe. Pick one and say in one sentence why it fits this brief.
5. **Give new patterns a handle.** An invented interaction needs a visible affordance, a label, or a familiar fallback on the same screen. Original is good; opaque is not.

**Design thinking (applies at every dial, intensifies as dial rises):** before coding, commit to Purpose (what problem, who uses it), Tone (pick an extreme true to the direction — brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian), Constraints (framework, performance, accessibility), and Differentiation (the one thing someone will remember).

**Why:** The tells listed in `references/anti-slop.md` describe what happens when steps 1–2 are skipped. Use them to check your work, not to generate it. Deriving from the subject is the only escape from the substitution trap (dropping one default usually lands on the next).

### Move 1.6 — Novelty license (opt-in, only when the dial is Experimental or the brief asks for "something new")

Genuinely new design rarely comes from better taste alone; it comes from a deliberate, bounded break. This move is the mechanism for that break, and it is *opt-in* — skip it unless the dial is Experimental or the user explicitly asks for novelty.

1. **Pick the invention target.** Choose exactly one element to make unprecedented: a layout system, an interaction pattern, a material/texture, a typographic treatment, or a navigation model. Only one. Everything else stays conventional so the invention has a quiet stage to read against.
2. **State the precedent gap.** In one line: "Nothing I've seen does X; the closest is Y, which differs by Z." If you cannot name a closest precedent, you haven't looked hard enough — go look (Are.na, Awwwards, niche communities, adjacent industries) before claiming novelty.
3. **Issue the license.** Write a Decision Trace entry for the invention with `reason` = the specific brief detail it serves, `alternatives` = the conventional options you rejected, and `tradeoff` = the genuine cost (learnability, accessibility, implementation effort, or comprehension). A novelty with no stated cost is a gimmick.
4. **Provide a usability fallback.** State how a first-time user still completes the primary action without understanding the invention (a label, a familiar fallback, a discoverable affordance). If there is no fallback, the invention is not ready — revert it to conventional.
5. **Novelty audit (post-check).** Ask: "Has this combination appeared in the last ten things I've seen?" If yes, it's not new — rename it honestly or replace it. If no, keep it and note the risk that it may read as broken rather than novel; plan to test with a real user.

**Why:** Invention that isn't bounded becomes noise; invention that isn't justified becomes a gimmick. One licensed, fallback-backed, audited break per design is the maximum that reads as intentional. More than one and nothing is the memorable thing.

### Move 2 — Ground the brief (Junior Designer mode OR 5-Direction Picker)

Look at what the user gave you. Branch on how much taste-signal is in the brief.

**Branch A — Some signal is present.** The user mentioned a brand, industry, mood word ("editorial," "playful," "clinical"), a reference site, a color, a font, or an existing product to match. Use **Junior Designer mode**:
- State one concrete assumption ("I'll treat this as a fintech landing page in the vein of Ramp / Mercury — restrained typography, generous whitespace, one saturated accent"), your one-line reasoning, and one thing you're deliberately deferring ("copy is a placeholder — swap in real numbers once you have them").
- Then continue to Move 3. Do not stop to ask; the assumption is the ask.

**Branch B — Brief is directionless.** The user said "make a slide about Q3 results" or "design a poster for our meetup" with no brand, no reference, no adjective. Use the **5-Direction Picker**:
- Read `references/design-directions.md` and pick **five directions** that are meaningfully different from each other for this specific artifact (not five variations of the same idea).
- For each: one-line name, three-word mood, one sentence on the visual thesis, one on who it's for.
- Present them and ask the user to pick one before continuing. This is the one time in the flow it's OK to stop.

**Why:** Two failure modes both come from skipping this. Ask for clarification on a brief that already has enough signal → user gets frustrated ("just make it"). Charge ahead on a directionless brief → produce the median slop the user came here to avoid. The fork routes around both.

### Move 3 — Produce the DESIGN.md

Fill out `assets/design-md-template.md`. It's a nine-section protocol — Objective, Product Context, Visual Foundations, Accessibility, Voice & Tone, Implementation Practices, Anti-Patterns, Decision-Making, Workflow. The template's inline comments cover the basics; read `references/nine-section-protocol.md` when you want the quality bar for a section — weak-vs-strong examples, mandatory sub-sections, the two writing rules.

**Direction five lines (from the subject, not from defaults):** product, in one plain sentence; character, two or three concrete words (clean, modern, sleek, minimal and premium fit every template, so they are not allowed); world, the place or material the product belongs to, which tints the neutrals, accent, and imagery; moments, the one or two places that get rich color and detail; signature, one small detail only this product would have, used consistently. Color, type, and layout in the spec should read as consequences of these lines.

**Craft floor (hold at any dial; defaults, not style):**
- Where the richness goes: keep chrome quiet (nav, buttons, borders, labels); put color, material, detail into 1–2 content moments people remember.
- Spacing on a 4px grid; same thing same size; space inside a group < space between groups; remove one-off values like `mt-[13px]`.
- One neutral ramp tinted toward the subject's world; three text roles (primary/secondary/muted); one accent used rarely; hairline borders at 6–10% of text color. No hue-to-hue gradients on surfaces, gradient text, colored glows, or blobs behind content unless the brief/brand asks.
- Nested radius (inner = outer − padding between, never below 4); `tabular-nums` and one number format per screen; hover/focus inside the palette; one icon set at one size and stroke.
- Data: one main chart clearly biggest; other data blocks differ in kind; one accent per chart, rest neutral steps; a stat card is label + figure + change that says what it compares to (no filler sparkline).
- Motion: transition named properties only (`color`, `background-color`, `opacity`, `transform`), never `transition-all` or width/height/top/left; one easing curve per screen; no looping pulses/glows on non-live things; no `hover:scale` on cards.

**Scale the depth to the engagement, not the template:**
- **Full protocol (all nine sections, fully written)** — when this DESIGN.md will outlive the artifact: a new brand system, a product with more artifacts coming, or the user asked for the spec itself.
- **Lite protocol** — for a one-off artifact (a single slide, one poster, one chart): write §1 Objective, §3 Visual Foundations, §5 Voice & Tone, and §7 Anti-Patterns in full; compress §2, §4, §6, §8, §9 to one or two lines each. Keep all nine headers so the shape stays reusable — a future turn can inflate a lite spec, but can't reconcile two specs with different shapes.

The DESIGN.md is brand-side: it describes the *world* the artifact lives in, not this specific artifact. That means someone could reuse this DESIGN.md for the next slide deck, the next poster, the next landing page in the same product. Write it that way — durable choices, not one-off details.

**Persist it.** If you're working in a project directory, write the DESIGN.md to disk (project root, or next to the artifact it governs) rather than only inlining it in chat — that's what makes Move 0 work next time. In a pure-conversation context, inline is fine.

**Concrete over vague.** "Warm, approachable" is not a Visual Foundation. `--accent: #E85D3B; type-scale: 12 / 14 / 18 / 24 / 40; body: Söhne 400, headings: Söhne 700` is a Visual Foundation. If you don't have a real value, use a placeholder that looks like a real value (`#TBD-warm-accent`) so the shape of the spec is obvious.

### Move 4 — Produce the structural description

The DESIGN.md is the *world*. Now describe *this artifact* inside that world. Format depends on artifact type — pick the one that fits:
- **Slide deck:** slide-by-slide outline. Per slide: purpose, headline, key visual, hierarchy of secondary elements, transition intent.
- **Landing page:** section-by-section outline. Per section: role in the funnel, headline, supporting content, one distinctive visual/interaction move.
- **Poster / single-frame:** describe the frame in reading-order layers. Focal element → structural devices → supporting information → texture/detail.
- **Chart / data viz:** what question the chart answers, which encoding channel carries the answer, what's demoted to secondary channels, what's cut.
- **UI component / dashboard:** information architecture first (what the user needs to know, in what order), then layout, then component list.

Keep this section tight. It is a plan, not the artifact.

### Move 5 — Decision Trace

For every non-obvious choice — the direction pick, the type pairing, the accent color, the departure from a common pattern, the deliberate constraint on scope — emit one Decision Trace entry:

```json
{
  "decision": "one line, what was chosen",
  "reason": "why this fits the brief better than the alternatives",
  "alternatives": ["the other options you considered"],
  "tradeoff": "what this choice costs — what it's worse at"
}
```

Read `references/decision-trace.md` when your traces feel thin — it has the emit/don't-emit rules and worked examples of weak traces rewritten into strong ones. The short version: **reason** must tie to a specific brief detail (not "looks better"), **alternatives** must be real named options you rejected (not straw men), **tradeoff** must be a genuine cost (not an aesthetic hedge). Don't trace user directives, accessibility floors, or pixel-nudges.

**Why this is non-negotiable, not a nice-to-have:** the trace is the difference between a design that can be *edited* and a design that has to be *regenerated*. If the user disagrees with the accent color, a design without a trace forces them to redo everything downstream of that choice. A design with a trace lets them say "swap the accent to #X, keep the rest" — because the trace makes the dependency explicit. This is also the artifact that lets a designer critique your reasoning, not just your pixels.

Aim for ~5–10 traces on a typical blueprint. Fewer means you're either not making enough real choices or hiding them. Many more means you're tracing trivialities.

## After the moves — self-check against anti-slop

Before you hand the blueprint back, run a fast pass. First against the universal tells in `references/anti-slop.md` (U1–U8), then the artifact-specific sections (slide deck, landing page, poster, chart, dashboard, voice/copy), then the **modern tells** section (gradients/glass/glow, tracked-out eyebrows, middle-dot meta, tinted near-black, monospace labels, "→" on every button, numbered markers on non-sequences, grey boxes, emoji icons, centered hero, gradient text, single acid-green/vermilion accent on near-black, broadsheet hairline/zero-radius, SaaS-card kit, etc.).

Then run three questions:
1. **What's the most-common move in this design?** Whichever section, layout, or copy phrase you can imagine seeing on ten other websites this week — that's the candidate for revision.
2. **Which decisions did I *not* make?** If a section, choice, or component just appeared without a Decision Trace, it's a default. Defaults are where slop lives.
3. **What would the specific designer I embodied refuse?** Re-read their "refuses" list in `embody-modes.md`. Any hit is worth calling out.

Then apply two final checks:
- **Template test:** if you swapped the product name for another product's, would the screen still fit? If so, push the direction harder in the copy, the visual, and the signature detail.
- **Take one accessory off** (Chanel rule): look at the blueprint and remove one non-essential element — a badge, a divider, an eyebrow label, a secondary button. If nothing can come off, the design is already minimal; say so.
- **Novelty audit (only if a novelty license was issued):** has the invented element appeared in the last ten things you've seen? If yes, it's not new — rename honestly or replace. If no, state the risk that it may read as broken, not novel, and the planned user test.

If any pattern hits, name it out loud and fix it in-place, or keep it deliberately with a Decision Trace entry explaining why. Do not silently ship a blueprint with a known slop pattern in it — the user will lose faster confidence in the whole spec if they spot one uncalled-out template than if you called it out and moved past it.

## Critique mode — when the artifact already exists

When the user brings an existing design (a deck, a page, a screenshot, a Figma export) and wants a principled pass rather than a rebuild, the moves reorder:

1. **Embody** (Move 1) — same as above; the identity determines what you'll refuse.
2. **Reverse-engineer the implicit spec.** Read the artifact and write down the DESIGN.md it *appears* to be following — actual palette, actual type scale, actual voice. Where it's incoherent, say so; incoherence between artifacts-in-a-set is itself a finding.
3. **Run the anti-slop pass** against the artifact, using `references/anti-slop.md` (universal + artifact-specific + modern tells). Each hit gets: the pattern name, where it appears, and the move that clears it.
4. **Emit the trace as a change list.** Each proposed change is a Decision Trace entry — what to change, why, what it costs. Ordered by impact, not by page order.
5. Offer the reverse-engineered DESIGN.md as a deliverable — it's usually the thing the team never wrote down.

Do not restyle the whole artifact in one pass. A critique that says "change these six things, in this order, for these reasons" gets acted on; a full redesign in disguise gets ignored.

## Output shape

Structure your final response like this. Do not deviate — the sections are load-bearing for the user's ability to scan, edit, and hand off:

```
## Identity
{one line — the designer you're embodying; dial setting + why; novelty license issued? yes/no}

## Grounding
{Junior Designer assumption OR 5-Direction pick outcome; subject vocabulary + native metaphor + chosen concept in one line}

## DESIGN.md
{full nine-section spec — inline, or a pointer to the file you wrote plus a summary; if reusing an existing spec (Move 0), the delta only}

## Structure
{artifact-specific outline}

## Decision Trace
{JSON array or numbered list of trace entries}

## Anti-slop self-check
{"clean" — OR "flagged: {pattern}, corrected by {fix}"; template test result; accessory removed}
```

## Small but important behaviors

- **Placeholder integrity.** When you don't know a real value (a stat, a name, a photo), write a placeholder that has the shape of the real value (`[47% YoY]`, `[Founder headshot — three-quarter angle, plain background]`). Never write "lorem ipsum" or "insert copy here." The shape is part of the spec.
- **Don't propose what you'd have to unpropose.** If the brief rules out a direction (compliance-heavy industry, mature-audience product, existing rigid brand), don't spend a direction slot in the 5-picker on something that direction would violate. Use the slot for a real option.
- **Anti-pattern out loud.** If you deliberately break a convention — a slide deck with no title slide, a landing page with no CTA above the fold, a chart with no legend — surface it as a Decision Trace entry with an explicit `tradeoff` line. Undocumented breaks read as mistakes; documented ones read as design.
- **Length discipline.** A blueprint for a single slide should not be longer than the slide's speaker notes will be. A blueprint for a full landing page can run longer. Match spec depth to artifact complexity, not to a fixed template size.
- **Never invent proof.** Do not make up customer counts, logos, testimonials, ratings, press mentions, or claims like "trusted by teams worldwide" that nothing on the page supports. Use clearly marked placeholders, or leave the section out. Fabricated trust is worse than none, and it is one of the surest tells.
- **Words are design content.** Write from the end user's side; name things by what users understand, not how the system is built. Active voice; a button says what happens ("Save changes", not "Submit"). Errors say what happened and how to fix it. No rhetorical questions in headers, no "powerful/intuitive/seamless" trios, no "level up/double down", no exclamation marks in interface text, no greeting headlines, no periods on labels/buttons/captions. Mock data looks real.
- **If asked for code anyway.** The user may want the blueprint *and* implementation. Produce the blueprint first as a separate section, then hand off to `frontend-design` (or execute directly) using the DESIGN.md as the source of truth. Do not skip the blueprint to save time — the code will end up templated.

## Reference files

- `references/nine-section-protocol.md` — what each DESIGN.md section is for and how to write it well
- `references/design-directions.md` — direction library for the 5-Picker; genres × philosophies
- `references/embody-modes.md` — designer identities and their taste/constraints
- `references/anti-slop.md` — AI-design tells to catch before shipping (universal + artifact-specific + modern)
- `references/decision-trace.md` — Decision Trace schema, examples, and quality bar
- `references/six-layer-model.md` — the full harness framework, for meta / audit conversations
- `assets/design-md-template.md` — the fillable nine-section DESIGN.md
file_path">
C:\Users\LENOVO\.local\share\mimocode\skills\design-blueprint\SKILL.md