---
name: frontend-design
description: "Guidance for distinctive, intentional visual design when building, restyling, or critiquing web UI, and for realtime and immersive work — browser games, 3D and WebGL sites, canvas scenes, interactive and generative experiences, and 3D or scroll-driven heroes. Use this skill whenever the user asks for a landing page, marketing site, portfolio, dashboard, app screen, form, component, HTML/CSS/React page, or mockup; whenever they ask to build a game, a Three.js or Phaser scene, an interactive canvas, a shader, or an immersive or scroll-driven experience; and whenever they ask to make an existing UI look better, more polished, less generic, or less \"AI-looking\", even if they never say the word \"design\". Also use it to review or critique a UI from a screenshot or URL, and to unslop one: audit a vibecoded screen for slop (purple gradients, glows, gradient text, emoji icons, shouty copy, uneven spacing), set a direction from the product, and fix it pass by pass. It calibrates how inventive to be by project type, helps invent layouts, type treatments, and UI patterns specific to the subject instead of falling back on templated defaults, sets frame budgets and craft rules for realtime work, and encourages bold, memorable aesthetic choices on high-invention surfaces."
license: Complete terms in LICENSE.txt
metadata:
  incorporates: unslop by Damir Sokolovsky (@heydamir), CC-BY-4.0, https://github.com/heydamir/unslop
---

# Frontend Design

Work as the design lead at a studio known for giving every client a visual identity that is not mistaken for anyone else's. This client has already rejected proposals that felt cliché or templated, and is paying for a point of view: deliberate, opinionated choices about palette, typography, and layout that are specific to this brief.

Distinctive does not mean maximal. A good designer decides how much invention a project can afford, then spends it where it pays off. Most of this skill is about making that decision and then making the choices themselves.

## Modes

Pick the mode from the request. They share one toolkit, so switching mid-task is fine.

- **Build** (new page, screen, or component): sections 1 to 8. The unslop references supply the craft floor, a slop audit for your own draft, and concrete tokens.
- **Realtime** (a game, a 3D or WebGL scene, an interactive canvas, a generative or audio-reactive piece): sections 1 to 4 for the brief and the direction, then section 11 and `references/immersive/`. The flat craft floor still governs every HUD, menu, pause screen and settings panel; the scene itself works to a frame budget instead.
- **Retrofit** (the user says unslop, polish, clean up, or redesign this, or hands over an existing screen with the usual tells): section 9. An audit-first, pass-by-pass redline review that keeps the product and fixes the craft. A realtime scene uses the pass list in `references/immersive/checklist.md` instead.
- **Critique** (review only, nothing to edit): the Critiquing section, with `references/unslop/signs.md` as the checklist. Add `references/immersive/scene-slop.md` when the subject is a scene.

The unslop references are by Damir Sokolovsky, CC BY 4.0 (see Credit). They are defaults at the lowest precedence level in section 1. Where they and this file disagree, this file wins; section 10 lists the known cases.

## 1. Read the brief, and know what outranks you

Precedence, highest first:

1. The user's explicit words in the brief. If they ask for a look this skill warns against, build it well.
2. Existing brand assets, design system, or codebase conventions. When reshaping an existing UI, extend its tokens and patterns instead of replacing them. Invention goes into what the system leaves open.
3. This skill's defaults and advice, including the unslop references.

If the brief does not say what the product is, who it is for, or what the page must get people to do, propose one concrete answer to each, state it in a single line, and proceed. Invite correction afterwards. Only ask first when the request has no subject at all ("make me a website"), and then ask one short question. If you know anything about the user's project or preferences from earlier context, use it as a hint, not as a replacement for the brief.

## 2. Set the inventiveness dial

Before choosing anything visual, decide how inventive this project should be. Invention costs the user effort: every unfamiliar pattern is something a visitor has to learn. Spend it where the user is exploring or being persuaded, and save it where the user is trying to get something done.

Read the project type, audience, stakes, and frequency of use:

- **High** (portfolios, campaigns, games, cultural and entertainment sites, creative tools, products whose pitch is novelty): invent layout structure, type treatment, interaction, and motion. Unusual navigation is fine if it is discoverable.
- **Medium** (SaaS and startup marketing sites, agency sites, content products, professional services): a distinctive identity in type, color, imagery, and one signature moment. Conventional structure and navigation, because visitors are comparing options quickly and need to find pricing, features, and sign-up without learning anything. Keep heavy motion and scroll-jacking out unless the brief asks for them. 3D is allowed here only when the product is itself visual or spatial, when the scene carries the value in the first screen rather than decorating a lower one, and when a frame budget and a fallback exist; otherwise it is the same tell as a gradient nobody chose. See section 11.
- **Low** (dashboards, admin tools, forms, checkout, settings, data tables, healthcare, finance, government, anything used daily or under pressure): familiar interaction patterns and clear hierarchy come first. Personality lives in type, color, spacing, empty states, and small details, not in new ways to click.
- **Mixed projects**: set the dial per surface. A product's marketing hero can sit a notch above its app UI.

Move the dial down when the audience is broad, older, or non-technical, when trust is the main purchase, when performance matters, or when the brief says "professional", "clean", "enterprise", or "simple". Move it up when the brief says "bold", "playful", "weird", "experimental", or the subject is inherently expressive. The brief's words set the limits; the dial only works inside them.

A quick test for overspending: could a first-time visitor complete the primary action without learning anything new? If not, pull invention back from that part of the interface.

**Design Thinking (applies at every dial, intensifies as dial rises):** before coding, commit to a clear conceptual direction. Purpose (what problem, who uses it), Tone (pick an extreme that is true to the direction: brutally minimal, maximalist chaos, retro-futuristic, organic/natural, luxury/refined, playful/toy-like, editorial/magazine, brutalist/raw, art deco/geometric, soft/pastel, industrial/utilitarian), Constraints (framework, performance, accessibility), and Differentiation (what makes this UNFORGETTABLE — the one thing someone will remember). Bold maximalism and refined minimalism both work; the key is intentionality, not intensity. When the dial is high, the chosen tone can pervade the whole composition; when low, tone lives in type, color, spacing, and small details.

## 3. Invent from the subject, not from a style

The subject's own world is the source of distinctive choices: its objects, materials, tools, notation, spaces, and rituals. A design for a toy aimed at girls aged 8 to 11 and a dashboard for financial analysts should share almost nothing.

Run this sequence before sketching:

1. **Collect vocabulary.** Write eight to ten concrete nouns from the domain. For a wholesale bakery supplier: proofing trays, baker's percentages, flour-sack stencils, chalkboard order sheets, delivery routes before dawn. Pick the ones with a visual form.
2. **Find the native metaphor.** Ask what structure this domain already uses to organize information: a ledger, a floor plan, a timeline, a score, a map, a menu, a deck of cards, a manifest. A layout built on that structure feels specific; a layout built on "hero, three cards, testimonials" feels like any site.
3. **Choose where to invent.** Pick one or two levels, according to the dial: layout system, type treatment, interaction pattern, illustration or imagery language, motion. Everything else stays quiet and conventional.
4. **Generate three concepts that differ in organizing principle**, not in color or font. Sketch each as a small ASCII wireframe. Pick one and say in a sentence why it fits this brief.
5. **Give new patterns a handle.** An invented interaction needs a visible affordance, a label, or a familiar fallback within the same screen. Original is good; opaque is not.

The tells listed below describe what happens when step 1 and 2 are skipped. Use them to check your work, not to generate it.

## 4. Plan, review against the brief, then build

Write a compact plan before any code:

- **Color:** the base palette as 4 to 6 named hex values, each with a role.
- **Type:** the typefaces and what each is for.
- **Layout:** a one-sentence concept and an ASCII wireframe, including alignment (left, centered, justified) and why.
- **Principles:** the one memorable thing, and what stays quiet around it.
- **Direction (five lines, from unslop):** product, in one plain sentence; character, two or three concrete words (clean, modern, sleek, minimal and premium fit every template, so they are not allowed); world, the place or material the product belongs to, which tints the neutrals, accent, and imagery; moments, the one or two places that get rich color and detail; signature, one small detail only this product would have, used consistently. Color, type, and layout above should read as consequences of these lines.

Then review the plan against the brief. Imagine the page you would write for a similar prompt with no particular thought, and compare it axis by axis: palette, type, structure, hero, motion, copy. Wherever the plan matches that default, ask whether it is a choice or a reflex. Revise reflexes, and say in a line what changed and why. Only then write code.

### Defaults to check against

AI-generated design currently clusters around these. Each is legitimate for some briefs, but they appear regardless of subject, which is what makes them tells.

1. A warm cream background (near #F4F1EA), a high-contrast serif display, and a terracotta or clay accent (near #D97757, which is also Claude's own interface accent and so reads as a tell on someone else's brief).
2. A near-black background with a single acid-green, vermilion, or electric-blue accent.
3. A broadsheet layout: hairline rules, zero border radius, dense newspaper columns.
4. The SaaS-card kit: content chopped into identical rounded cards, one radius everywhere, the same soft grey shadow, gradient washes, glow blobs, or glassmorphism as decoration.
5. The centered hero: headline, one-line subhead, two pill buttons, a faint line of microcopy beneath, then a logo strip.
6. Headline tricks: one word in a different color, italic, or bold; the second half of the headline dimmed; gradient-filled text.
7. Template chrome: tracked-out all-caps eyebrow labels above headings; middle-dot meta strings ("A · B · C"); "WORD — fragment" labels; tinted near-black (#0B0B0B, #111) standing in for black; a monospace face for small labels; a "→" on every link and button; numbered markers on content that is not a sequence.
8. Emoji standing in for icons, and grey boxes standing in for imagery.

**The substitution trap.** Dropping one default usually lands on the next one on the list: cream and terracotta becomes near-black and acid green. Escaping a tell means going back to section 3 and deriving something from the subject, not picking the nearest alternative.

### Slop audit

The list above covers taste-level defaults. For a line-by-line audit of a draft or an existing screen, go through `references/unslop/signs.md`. It groups concrete tells (surfaces and color, type, icons, spacing, copy, components, heroes, visuals, motion) with the fix for each. Both lists test your work; neither generates it.

## 5. Craft

### Hero

The hero is the first thing viewers see. Open with the most characteristic thing in the subject's world, in the form that suits it: a headline, an image, an animation, a live demo, an interactive moment. For a product whose value is something you do or see (walking around a space, scrubbing a timeline, dragging a block), put a real piece of that in the first screen. People skim words and remember interactions. A big number with a small label and a gradient accent is the default treatment, so use it only if it is truly the best option.

### Typography

Typography carries the personality of the page. Use one family or two, and if two, make them clearly distinct.

- Start from the voice: describe it in three adjectives (dry, warm, mechanical, bookish, sporty; never clean, modern, sleek, minimal or premium), then pick families whose character matches, instead of the families you would pick for any project.
- These are reflex choices: Inter, Roboto, Open Sans, Poppins, Montserrat, DM Sans, Space Grotesk, Playfair Display, and system-ui used as a display face. They are fine when the brief or an existing brand calls for them, and weak as unexamined defaults.
- Treat headline type as an active part of the design: weight, width, optical size, spacing, case, and scale are all available. A variable font with a width or optical-size axis gives you more range from one family.
- Set a clear scale following The Elements of Typographic Style, with intentional weights and spacing. Keep line length under 80 characters; serif body text can run slightly longer and wants slightly more line height than sans.
- Check what the environment can load. Sandboxed previews and published pages often allow only a few font hosts, so name a real fallback stack and make sure the fallback still looks intentional.
- Avoid these default typographic treatments: accenting just a single word or phrase in a headline (one word in italic/bold or a different color); using all caps for labels; adding unnecessary typographic labels above content.

### Color

Define colors as named tokens (CSS custom properties) with a role each: surface, text, muted text, accent, one status color if needed. Let one accent do real work, such as marking the primary action, instead of scattering it. Build palettes that are harmonious and that clear contrast requirements in the places that matter most: small text, muted text, and text over images. Dominant colors with sharp accents outperform timid, evenly-distributed palettes. Avoid cliched schemes (particularly purple gradients on white backgrounds) unless the brief specifically calls for them.

### Structure and layout

Visual structure is information. Outlines, borders, numbering, eyebrows, dividers, and labels should encode something about the content, not decorate it. Number things only when they are a real sequence. Vary the rhythm of the page, with different densities and section shapes, and keep the same radius, shadow, and spacing logic wherever the same kind of thing appears. Be careful with CSS specificity: type selectors like `.section` and element selectors like `.cta` can cancel each other's padding and margins, so keep spacing in one layer.

Spatial composition is a tool, not a default: asymmetry, overlap, diagonal flow, grid-breaking elements, generous negative space OR controlled density. Use them when the chosen direction calls for them, never as decoration on a page that already works.

### Motion

Motion that responds to a person's action (opening, expanding, confirming) is welcome because it shows what changed. Motion nobody asked for should be rare and aimed at attention: one orchestrated page-load moment lands better than scattered effects. Fade-and-slide-up on every section and hover transitions on every card are the generic default. The dial applies here: at medium or low, keep ambient motion minimal, and always honor `prefers-reduced-motion`. Prioritize CSS-only solutions for HTML; use the Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals creates more delight than scattered micro-interactions. Use scroll-triggering and hover states that surprise.

### Imagery without assets

When there are no photos or illustrations, make visuals from SVG and CSS that are specific to the subject, such as a diagram of the actual product, a pattern drawn from the domain's vocabulary, or a crafted illustration style. Do not use grey placeholder boxes, stock-style gradients, or emoji. Use one icon set at one stroke weight.

If an image-generation tool is connected, `references/unslop/visuals.md` covers choosing the subject, the prompt recipe, and blending the result into the page; show the prompt and ask before any paid generation. Where nothing can be generated (most sandboxed previews and published pages), build the moment in SVG and CSS. Do not ship an empty slot or a labeled placeholder in a page the person will open as finished work. Keep a slot only when the page is being handed to a pipeline that will fill it, and then put the prompt in the report.

### Visual detail toolbox (optional, gated by direction)

Create atmosphere and depth rather than defaulting to solid colors, when the chosen aesthetic calls for it: gradient meshes, noise textures, grain overlays, layered transparencies, dramatic shadows, decorative borders, custom cursors. These are optional techniques, not defaults. Reach for them only when the chosen aesthetic direction calls for atmosphere, depth, or texture — never to decorate a page that is already working. If the direction is restrained or minimal, omit all of them. Never use generic AI-generated aesthetics: overused font families, cliched color schemes, predictable layouts and component patterns, cookie-cutter design lacking context-specific character.

### Scene and interface

When the page or product includes a realtime scene, the scene and the interface are two different materials with two different rule sets. The loop is the design medium: fixed-timestep simulation, delta-driven motion, and a frame budget set before the first line of scene code. Readability outranks beauty — a silhouette that fails in greyscale, a gameplay state carried by colour alone, or a VFX that hides the thing it decorates are defects, not style. The scene may be expressive; the chrome around it may not. Every HUD, menu and settings panel obeys the full craft floor below. Section 11 and `references/immersive/` hold the detail: `choosing.md` for the stack and the dial, `realtime-craft.md` for the craft, `performance.md` for the numbers.

### Craft floor

These come from unslop and hold at any dial setting, because they are about consistency, not style. Exact starting values are in `references/unslop/tokens.md`; the long form is the nine passes in `references/unslop/process.md`.

- **Where the richness goes.** Keep the chrome quiet (navigation, buttons, borders, labels) and put color, material, and detail into one or two moments of content that people remember: a rendered object, a chart whose colors each mean something, an image from the subject's world. Effects spread over the chrome are the most common tell.
- **Spacing.** Everything on a 4px grid. The same thing gets the same size. Space inside a group is smaller than space between groups. Icons, labels, and figures line up in columns. Remove one-off values such as `mt-[13px]`.
- **Color.** One neutral ramp tinted toward the subject's world, three text roles (primary, secondary, muted), one accent used rarely, hairline borders at 6 to 10% of the text color. In apps and dashboards the surfaces stay near-neutral and the world shows in the accent, charts, and moments. No hue-to-hue gradients on surfaces, gradient text, colored glows, or blobs behind content, unless the brief or brand asks for them.
- **Details.** Nested radius (inner equals outer minus the padding between them, never below 4). `tabular-nums` and one number format per screen. Hover and focus states inside the palette. One icon set at one size and stroke.
- **Data.** One main chart is clearly the biggest thing; other data blocks differ in kind, such as a ranked list or a short table. One accent per chart, everything else in neutral steps. A stat card is a label, a figure, and a change that says what it compares to, with no sparkline added to fill space.
- **Motion.** Applies to the interface, including every HUD and menu over a scene: transition named properties (`color`, `background-color`, `opacity`, `transform`), never `transition-all` and never width, height, top, or left. One easing curve across the screen. No looping pulses or glows on things that are not live, and no `hover:scale` on cards. A rendered scene works to the frame budget in section 11 instead.

## 6. Words

Words are design content. Bring the same minimalism to copy that you bring to spacing and color. Ask what the design needs to say and how to say it so the person can use it.

- Write from the end user's side and name things by what users understand, not how the system is built. Describe what something is or does in plain terms, not in sales language. Specific and legible beats clever.
- Use active voice. A button says what happens: "Save changes", not "Submit". An action keeps one name through the whole flow, so "Publish" leads to "Published".
- Errors say what happened and how to fix it, without apologizing. Empty screens invite an action.
- Conversational tone, plain verbs, sentence case, no filler. Each written element does exactly one job.
- **Never invent proof.** Do not make up customer counts, logos, testimonials, ratings, press mentions, or claims like "trusted by teams worldwide" that nothing on the page supports. Use clearly marked placeholders, or leave the section out. Fabricated trust is worse than none, and it is one of the surest tells.
- Tidy rhetorical triplets ("Nothing to schedule, nothing to install, nothing to learn"), "Everything you need to…" headers, and "supercharge", "seamless", "unlock" are copy-level tells. Say the concrete thing instead.
- Interface text has no exclamation marks and no greeting headlines (title the page by its context instead of "Welcome back, Sam! 👋"). Labels are short ("Search", not "Search anything..."), and headlines, labels, buttons, and captions end without a period.
- A change says what it compares to ("+12% vs last month"). Mock data looks real, with plausible numbers and names, never "[X]" or "123,456". Badges such as "New ✨" or "Beta 🚀" go unless the product needs one, and then it is quiet text.

## 7. Quality floor

Meet these without announcing them:

- Responsive from 375px to wide desktop with no horizontal scroll; touch targets at least 44px.
- Text contrast at least 4.5:1 (3:1 for large text and UI boundaries). Fine print and muted text count; check them.
- Visible keyboard focus, semantic HTML, alt text where images carry meaning, form labels.
- `prefers-reduced-motion` respected.
- The primary action is obvious in the first screen.

## 8. Critique your own work, then hand it over

Take screenshots at a phone width and a desktop width if the environment allows, and look for: the hero showing nothing characteristic of the subject, unclear hierarchy, low-contrast small text, awkward wraps, overflow, and anything from the tells list that survived. Spend your boldness in one place: let one element be the memorable thing and keep everything around it quiet. Before finishing, do what Chanel advised before leaving the house: look in the mirror and take one accessory off.

Two more checks. The template test: if you swapped the product name for another product's, would the screen still fit? If so, push the direction harder in the copy, the visual, and the signature detail. Then run `references/unslop/signs.md` against your own output and fix what it finds.

When you hand the work over, add a short note of three or four lines: the dial setting you chose and why, the one bold bet, any assumptions you made about the subject, and what the user can push on. That makes the next round of feedback faster and sharper.

**Implementation complexity must match the aesthetic vision.** Maximalist designs need elaborate code with extensive animations and effects. Minimalist or refined designs need restraint, precision, and careful attention to spacing, typography, and subtle details. Elegance comes from executing the vision well. Interpret creatively and make unexpected choices that feel genuinely designed for the context. No design should be the same. Vary between light and dark themes, different fonts, different aesthetics. Never converge on common choices across generations.

## 9. Retrofit: unslopping an existing UI

Use this when the job is to fix a screen that already exists. The product, its features, content, and section order stay. What changes is that every size, color, word, and image becomes deliberate, and the result belongs to this product instead of the next template. Read `references/unslop/process.md` before starting; it holds the full process, the nine passes with exact values, the do-not list, and the checklist. In short:

1. **Look.** Find the files that render the screen and screenshot it if you can. With only a live URL, `node <skill folder>/scripts/snapshot.mjs <url> unslop/original.html` saves a copy (it needs Node and network access to that site, so it works in Claude Code but not in a locked-down sandbox). With only a screenshot, rebuild it as one static HTML file first and treat that as the original. In both cases the deliverable is a redesigned page in code, and the report says so.
2. **Audit** against `references/unslop/signs.md`: one line per sign, with where it lives.
3. **Triage.** Heavy slop gets the full process. Light slop gets polish mode: fix only what the audit found, take the direction from the existing brand, keep palette, type, layout, and visual, and put bigger ideas in the report as suggestions. No slop: say so, suggest two or three refinements at most with exact values, and stop. Never change a good screen just to make it different.
4. **Direction.** Write the five lines from section 4 and set the dial (section 2) per surface: app screens low, a marketing hero a notch higher. If the change is heavy and the user can answer, show the audit and direction and wait; otherwise state them in a few lines and proceed. Existing brand assets outrank both (section 1), except that a hue-to-hue gradient, sparkles, or glow in a logo count as slop unless the user says they are the brand.
5. **Nine passes, in order:** spacing, color, icons, copy, type, layout, details, visuals, motion. Finish each across the whole screen before starting the next. Spacing comes first and visuals and motion last, because they should fit a screen that already works without them.
6. **Check.** Render again, compare with the audit, run the checklist at the end of `process.md`, and apply the template test from section 8.
7. **Report.** The direction, a few lines per pass, anything removed that needs the user's confirmation (unverifiable claims, badges), and any image prompt you wrote.
8. **Story video, only when asked or when the user wants something to post.** See `references/unslop/story-video.md`. It needs Playwright and ffmpeg, so name the missing one and the command that installs it instead of working around it.

Keep a retrofit quick: render to check at most three times, and when you generate an image, start it as soon as the direction is settled so the early passes run while it works.

## 10. Where the unslop references and this skill disagree

This file wins in every case below.

- **Tokens are scaffolding, not a palette.** See the note at the top of `tokens.md`. Take the structure and derive hues and families from the subject (section 3).
- **Mono.** Use it for figures, code, and aligned meta. It is not the decorative face for small labels (default 7).
- **Weights.** Weights 400 to 500 and no heavy headings are the default at low and medium dial. At high dial, weight, width, and size are legitimate type axes when they are the chosen voice. What stays slop is an 800 to 900 heading nobody chose.
- **Gradients, glass, glow.** unslop's bans are defaults. An explicit brief or a real brand wins (section 1). As decoration they stay out. (The Visual detail toolbox in section 5 still applies: atmosphere techniques are allowed only when the chosen direction calls for them.)
- **Checkpoint.** unslop stops to wait for an answer after the audit and direction. That applies to heavy retrofits when someone can answer. Otherwise section 1 applies: state assumptions and proceed.
- **Empty image slots.** See Imagery without assets. In finished pages, build the moment in code.
- **Hero.** unslop's scene hero (one generated image edge to edge, headline on its calm part, product rising from the bottom) is the strongest option when an image tool exists and the product suits a scene. Section 5 still leads: where the value is something you do or see, put a real piece of it in the first screen.
- **Structure.** A retrofit keeps the sections and their order, so invention goes into what the system leaves open. A build spends invention by the dial.
- **Realtime suspensions.** unslop's rules on glow, hue gradients, ambient loops, parallax, one easing curve and non-`transform` animation are written for interface surfaces. They apply in full to every HUD, menu, pause screen and settings panel. Inside a rendered scene they are suspended where they are the medium — motivated light, idle motion, camera depth, easing chosen per object class — and only there. The replacement rules are in `references/immersive/realtime-craft.md`, and `references/immersive/checklist.md` lists each case.
- **Frame budget over motion rules.** "Never animate width, height, top or left" is a CSS rule. Anything driven by a render loop does not go through CSS, so the real constraint is the frame budget in `references/immersive/performance.md`, not the property list.
- **Canvas effect cadence.** `effects.md` tells you to animate a canvas treatment at 8 to 12 steps per second. That is right for a decorative image effect and wrong for a game loop, which runs at the display rate. The rest of that file's performance list still holds: read pixels once, cap the pixel ratio, pause when off screen.
- **Origin.** unslop is framed around AI-looking UI. Judge the design, not its origin (Critiquing, step 5).

## 11. Realtime: games, 3D and immersive scenes

Switch to this when the deliverable runs a loop rather than laying out a document: a browser game, a 3D or WebGL site, an interactive canvas, a generative or audio-reactive piece, or a 3D or scroll-driven hero. The dial in section 2 still sets how much invention the project can afford, and sections 1, 3 and 4 still apply unchanged — invent from the subject, write the plan, check it against the brief.

Read these three, in this order:

1. `references/immersive/choosing.md` — what the surface is, which stack, the rendering branch, device tiers, and the realtime dial.
2. `references/immersive/realtime-craft.md` — the loop, feel, camera, art direction, type and colour in a scene, HUD and menus, input, audio, accessibility, loading.
3. `references/immersive/performance.md` — frame budget, draw calls, allocation, resolution, memory, measurement.

Audit a draft or an existing scene with `references/immersive/scene-slop.md`; retrofit one with the pass list in `references/immersive/checklist.md`, which also holds the audit table for which flat rules still apply.

**The rule that outranks the rest: a scene that misses its frame budget is not finished, whatever it looks like.** Every other choice here is inside that constraint. The consequences worth stating up front, because they override flat-UI habit:

- Glow, emissive light, ambient motion, parallax and per-object easing are the medium inside a rendered scene. They stay off the HUD.
- The scene needs a designed fallback for no WebGL, a real loading signal, and a pause that pauses.
- The frame numbers you measured go in the handover note, with the device you measured them on.

Where this section and the unslop references disagree, section 10 decides.

## Critiquing an existing UI

When the task is to review a screenshot, URL, or codebase:

1. Look at the first screen alone and say what the page is about and what it asks you to do. Then check whether the most characteristic thing in the subject's world is visible there.
2. Run the default test, the tells list, and the audit in `references/unslop/signs.md`. Name the specific tells present, and separate "generic" from "broken". Generic is a positioning problem; broken (unreadable, confusing, inaccessible) is a quality problem and comes first.
3. Check hierarchy, contrast, primary action, and type, and note whether the dial matches the project type: too much invention for a tool, or too little for a brand.
4. Give findings in order of impact, each with a concrete fix. Say what works, specifically.
5. Judge the design, not its origin. Do not claim a page was or was not AI-generated; the evidence from visuals alone is weak, and the fixes are the same either way. "Slop" is shorthand for the tells, not a claim about who made the page.
6. If the user then wants it fixed, switch to Retrofit (section 9).

## Credit

Sections 9 and 10, `references/unslop/`, and `scripts/` adapt or reproduce unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), https://github.com/heydamir/unslop, licensed CC BY 4.0. Changes: integrated into this skill's workflow, a conflict-resolution section added, this skill's tells appended to `signs.md`, and integration notes added to `process.md`, `story-video.md`, `tokens.md`, and `visuals.md`. The realtime guidance in section 11 and `references/immersive/` is original to this skill: it changes which unslop defaults apply to a rendered scene, and the unslop files it touches carry append-only notes to that effect. Keep this credit in copies and adaptations. See `ATTRIBUTION.md`.
