# Scene tells

The same shape as `references/unslop/signs.md`: each line is a sign and its fix. Use it to audit a
draft, never to generate one. The flat-UI tells in `references/unslop/signs.md` still apply to
every HUD, menu, pause screen and settings panel — read both.

## Subject and composition

- An untextured sphere, torus or plane on a gradient background as the hero → one real object from
  the subject's world, with a lit material.
- A camera drifting through an empty starfield or particle field → a place with a scale reference
  and something to look at.
- Floating low-poly islands, a purple nebula, chrome blobs or a wireframe terrain → derive the
  forms and palette from the subject; these are the default scene.
- A rotating model nobody asked for, with no interaction and no information → either make it
  interactive and meaningful, or use a still image.
- Three art directions in one frame — baked painted sky, realtime PBR props, bloom over everything
  → one direction, held for the whole scene.
- No scale reference, so the scene could be a thimble or a stadium → something whose size is known.

## Light and colour

- Bloom on everything, so the whole frame is hazy → emissive on the few things that emit, one
  motivated source.
- Every post effect enabled at once — bloom, depth of field, chromatic aberration, grain, vignette
  → one or two that serve the direction.
- A scene lit from everywhere, with no shadow direction → one key, one fill, one rim.
- A palette that could belong to any scene → take it from the subject's world, as in section 3.
- Exposure or tone mapping that changes per effect, so the sky does not match the ground → set it
  once.

## Play and readability

- A gameplay state carried by colour alone → shape, motion, or text as well.
- VFX that hide the hitbox, the pickup or the player → effects around the object, never over it.
- A silhouette that fails in greyscale → fix value contrast before touching hue.
- The camera as the only wayfinding device → the level itself has to say where to go.
- A camera the visitor did not move, shaking on a loop → shake is an event with a decay, off by
  default and toggleable.
- Head bob, forced rotation or drift with no way to turn it off → all off by default, all
  toggleable, and reduced motion removes them.

## Interface over a scene

- Thin type over a busy frame with no backing → a scrim, a panel, or a calmer placement; 4.5:1
  against the *brightest* frame.
- A glowing health bar or a glowing ammo counter → quiet chrome; the world is the expressive part.
- HUD type below 12px at the intended viewing distance → raise it, or move the element to DOM.
- Emoji as ability or status icons → one icon set, one size, one stroke.
- Numbers in mixed formats across a HUD → one format, `tabular-nums`.

## Loop and loading

- A spinner with no progress, then assets popping in unready → real decode progress, staged first
  frame.
- A blank canvas or a console error when WebGL is missing → a designed static fallback frame from
  the same world, with the primary action.
- A loading screen used to hide a scene that is too heavy → fix the scene.
- Per-frame allocation, showing up as a periodic hitch → scratch objects outside the loop.
- A simulation that fast-forwards after the tab was backgrounded → clamp the delta, pause on
  `visibilitychange`.
- A physics step that varies with the frame rate → fixed timestep, stable step, accumulator.
- A memory counter that climbs across level loads → dispose on teardown, verify with
  `renderer.info.memory`.

## Scroll and input

- Hijacked wheel events, or a 400%-height track for a ten-second animation → scroll-linked motion
  as an enhancement, with every piece of content reachable by scrolling normally.
- Content that lives *inside* the animation timeline, unreadable without scrolling through the film
  → the content is a page, the animation is a layer on it.
- Mouse-parallax on a hero the visitor cannot actually control → real interaction, or none.
- Pointer captured on load with no visible exit → capture only after an explicit click, with a
  reachable escape.
- Keyboard-only assumptions, or a game that cannot be remapped → one input abstraction across
  keyboard, pointer, gamepad and touch; rebinding is the accessibility floor.
- Touch controls under the notch, or under a browser gesture region → safe-area insets, 44px
  minimum.

## Sound

- Audio that starts before a gesture → unlock on the first interaction; browsers block it anyway.
- A cue with no visual equivalent → every audio cue has one, so the piece reads muted.
- A fully positional mix on a stereo laptop → positional only when position carries information.
