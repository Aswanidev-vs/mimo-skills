# Frontend audit: UI/UX that does not look generated

Read this when any user-visible UI was created or changed. Work through it top to bottom and fix blockers and should-fix items within the pass limits in SKILL.md.

## 0. Whose rules win

1. The user's brief and words always win, even if they ask for a look listed as a "tell" below.
2. An existing design system, component library, or tokens in the repo win next. Use them. Do not invent a parallel look.
3. The anti-slop rules below apply only to choices left open.

## 1. Ground it in the subject

Before judging the visuals, state in one line: what this product is, who uses it, and the one job this screen does. Design choices should come from that subject (its materials, vocabulary, and audience), not from a generic template. A dashboard for analysts and a landing page for a kids' toy should not share a visual language. If the screen could belong to any product after swapping the logo, it is generic.

## 2. Slop tells to remove (when not requested)

Check the output against this list. Each item is fine when chosen on purpose and a tell when it is just the default.

- Warm cream background with a high-contrast serif and a terracotta/clay accent.
- Near-black background with one acid-green or vermilion accent.
- Broadsheet layout: hairline rules, zero radius, dense newspaper columns, applied to a non-editorial subject.
- The SaaS card kit: content chopped into identical rounded cards, one radius on everything, the same soft grey shadow under each, gradient washes as decoration.
- Template chrome: a tracked-out ALL-CAPS eyebrow label above every heading, labels joined with middle dots, "WORD - fragment" labels, a monospace face for small labels, "->" appended to every link and button.
- One word of a headline in italic, bold, or an accent color.
- Numbered markers (01 / 02 / 03) on content that is not a real sequence.
- Gradient hero with a big number, small label, and supporting stats when nothing about the content calls for it.
- Fade-and-slide-up entrance on every section, hover lift on every card.
- Tinted near-black (#0B0B0B, #111) used instead of a deliberate dark color.

Fix by making a specific choice for this subject, not by swapping one default for another.

## 3. Layout and spacing

- One spacing scale (for example 4/8/12/16/24/32/48), used consistently. No arbitrary one-off pixel values.
- One clear focal point per screen. If three things compete, demote two.
- Consistent alignment: pick left, center, or justified per context and hold it. Do not mix without a reason.
- Border radius and shadows follow hierarchy (primary surfaces, inputs, chips differ), not one value everywhere.
- Body text line length under about 80 characters.
- Check that the same component looks identical on every screen it appears.

## 4. Typography

- One or two typeface families. If two, make them clearly distinct in role.
- A defined type scale with intentional weights; headings are not just "bigger body".
- Serif body gets slightly more line-height than sans.
- Do not reach for the same default fonts every time. Choose for the subject.
- Headlines are content, not decoration. Avoid extra labels above content that add nothing.

## 5. Color and contrast

- A compact palette of 4-6 named tokens (CSS variables), not scattered hex values.
- Text contrast meets WCAG AA (4.5:1 body, 3:1 large text and UI components).
- Do not rely on color alone to carry meaning (errors, status).
- If the app supports dark mode, check both modes, not just the one you built in.

## 6. Every state, not just the happy one

For each interactive or data-driven element, confirm these exist and look intentional:

- default, hover, `:focus-visible`, active, disabled
- loading (skeleton or spinner placed where content will appear)
- empty (explains what belongs here and offers the next action)
- error (says what went wrong and how to fix it)
- success (confirms what changed)

Test with realistic and hostile data: very long names, no image, zero items, hundreds of items, missing optional fields, RTL or non-Latin text if relevant.

## 7. Responsive and touch

- Check at roughly 360px, 768px, and 1280px widths. No horizontal page scroll.
- Touch targets at least 44x44px on mobile.
- Wide content (tables, code) scrolls inside its own container.
- Text and images do not overflow or collide at any size.

## 8. Accessibility floor

- Semantic HTML first (button, nav, main, label), ARIA only to fill real gaps.
- Every input has a label; every meaningful image has alt text (decorative ones have empty alt).
- Full keyboard path works, in a logical order, with visible focus.
- `prefers-reduced-motion` is respected.
- Headings form a sensible outline.

## 9. Motion

- Motion has a job: draw attention once, or show what changed after a user action.
- Prefer one orchestrated moment (a single load sequence or reveal) over effects scattered on every element.
- No motion that delays the user from doing the task.

## 10. Copy

Words are interface. Check every string:

- Names things by what users understand, not by how the system is built.
- Active voice, sentence case, plain verbs, no filler.
- Buttons say what happens ("Save changes", not "Submit"). The same action keeps the same name across button, toast, and confirmation.
- Errors state what happened and the fix, without apologizing or blaming the user.
- Empty states invite an action instead of setting a mood.
- No lorem ipsum, no "Welcome to the future of...", no vague "Seamlessly empower your workflow" language. Use specific, believable content.

## 11. Look at it, then remove one thing

- If a browser or screenshot tool is available, render the page and look at it at desktop and mobile widths. Do not judge UI from code alone.
- If not, say that the UI was not visually verified.
- Last step: find the one decoration that serves nothing and remove it. Spend boldness in one place, keep everything else quiet.

## Report line

Add to the Verified block: which widths and states were checked, whether it was viewed visually, and any tells knowingly kept because the brief or design system required them.

## 12. Hand off to specialist skills (when needed)

When the audit surfaces design changes beyond a small fix, do not improvise the redesign inside this pass. Instead, hand off with the findings above:

- For flow, IA, affordances, and interaction design questions, invoke the `product-design` skill with the issue list + acceptance criteria.
- For visual execution (typography, layout, color, motion polish), invoke the `frontend-design` skill with the same issue list, plus the subject line from section 1 and the tells knowingly kept.

Pass both skills the OCD report and instruct them to implement the "should-fix" items; "note" items are optional and should be left alone unless the brief changes. Do not re-run the full OCD pass afterward unless new code landed.
