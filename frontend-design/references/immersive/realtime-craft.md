# Realtime craft

The rules that make a scene feel made rather than generated. Read
[choosing.md](choosing.md) first; budgets and the numbers to verify are in
[performance.md](performance.md).

One rule outranks everything here: **a scene that misses its frame budget is not finished,
whatever it looks like.** Everything below is inside that constraint.

## The loop

The loop is the design medium. It is the thing a flat page does not have, so treat it as
material, not plumbing.

- **Separate simulation from render.** Step the world at a fixed timestep, draw at whatever rate
  the display allows. An accumulator carries the leftover time between frames.
- **Clamp the frame delta.** A tab that was backgrounded for a minute must not fast-forward the
  world when it returns. Clamp to a few frames' worth of time, then carry on.
- **Multiply by delta, always.** `position.x += 0.1` runs at a different speed on a different
  machine. `position.x += speed * delta` does not. This is the single most common bug in
  hand-written loops, and it looks fine on the author's machine.
- **Use the engine's clock.** Phaser exposes `game.loop.delta`, already clamped and smoothed.
  R3F hands you `delta` in `useFrame`. Do not build a second clock beside them.
- **Pause the simulation on `visibilitychange` and on blur**, and stop rendering when nothing
  visible has changed. An idle scene burning a GPU on a laptop is a battery bug the visitor will
  notice even if they cannot name it.
- **Never `getImageData`, allocate, or measure layout inside the loop.** All three stall
  unpredictably.

## Feel

Feel is the part a scene is judged on and the part a flat-UI checklist cannot describe. A
correct simulation with no feel reads as broken.

- **Input to visible response under 100ms, ideally under 50ms.** This includes the animation
  start, not just the state change. A 200ms animation that begins immediately feels faster than a
  60ms animation that begins after a state poll.
- **Acceleration and friction, not instant velocity.** An object that reaches full speed in one
  frame reads as sliding on ice or as a cursor, not as a character.
- **Coyote time and input buffering.** A jump pressed a few frames before landing still fires; a
  jump pressed a few frames before the button was available still fires. These are the two
  cheapest improvements to perceived responsiveness in a platformer, and both are invisible in a
  screenshot.
- **Anticipation and follow-through.** Wind up before the action, overshoot and settle after it.
  This is the whole of animation principle, and it is why a tween library alone does not produce
  game feel.
- **Squash, stretch and scale punches** on impact, decaying quickly. One or two per interaction,
  not on everything.
- **Hit-stop.** Freeze the simulation for two to five frames on a heavy hit. Cheap, and it is
  what makes an impact land.
- **Screen shake is a budget, not a default.** Decay it, cap it, scale it to the event, and give
  the visitor a switch. Shake on every footstep is a bug.
- **Ease per object class, not one global curve.** A menu panel and a thrown object do not share
  an easing curve. What should be consistent is the *set* of curves and the rule for which class
  uses which — three curves, chosen deliberately, applied consistently.
- **Every action has a sound, and every sound has a visual equivalent.** A silent action feels
  unconfirmed; a sound-only cue is inaccessible to a muted visitor.

## Camera

- **Orthographic or perspective is a design decision**, not a default. Orthographic suits
  tactics, puzzles, and readable 2.5D. Perspective suits place and scale. Pick one for the reason
  it gives the scene, and say which in the direction.
- **Follow with damping, a deadzone and look-ahead.** A camera welded to the player reads as
  jitter; one that lags too far reads as lag. Look-ahead in the direction of travel is what makes
  a fast scene legible.
- **Clamp to level bounds** so the camera never shows the void past the edge of the world.
- **The camera is not the only wayfinding device.** If the player can only tell where to go by
  which way the camera points, the level is not readable.
- **Motion sickness is a design constraint.** No forced rotation, no head bob by default, no
  camera motion the visitor did not cause, and a visible option to reduce or disable shake and
  drift. `prefers-reduced-motion` turns these off rather than turning off the game.

## Art direction

Everything that was a static image on a flat page is now a material, a light rig and a post
chain, which is why scenes drift toward the same look so easily.

- **Pick one direction and commit.** Flat or limited palette, painterly, low poly with strong
  silhouette, pixel art at integer zoom, cel-shaded with a stepped ramp, high-fidelity PBR, or
  graphic vector. Then hold it for the whole scene.
- **One light direction, one shadow policy, one fog colour, one post stack.** A baked painted
  skybox behind realtime PBR props behind a bloom pass is three art directions in one frame.
- **Silhouette test.** In greyscale, at a glance, can you tell the player from the interactable
  from the threat? If not, fix value contrast before touching the palette. Value does the
  structural work; hue does the mood.
- **Never encode a gameplay state in hue alone.** Shape, motion, or text carries it too. This is
  an accessibility requirement and also just readable design.
- **VFX must not hide the thing they are decorating.** A particle burst over a hitbox, or a glow
  over a pickup, makes the game harder to play in the name of making it look better.
- **Derive palette and forms from the subject**, as in section 3 of SKILL.md. The realtime
  version of the substitution trap is a random pastel gradient sky with floating low-poly islands
  and a purple nebula — that is the default scene, and it fits no subject.

## Light and colour

- **Emissive, bloom and HDR are legitimate here** where they are motivated: a lamp emits, a
  spell glows, the sun is bright. What is not legitimate is a uniform glow over the whole frame,
  or bloom used to make an unlit scene look finished.
- **One key light, one fill, one rim.** A scene lit from everywhere is lit from nowhere.
- **Choose tone mapping and exposure once.** Changing them per effect is how a scene ends up with
  a sky that does not match its ground.
- **The HUD needs a backing.** Text sits over an arbitrary frame, so it needs a scrim, a panel or
  a contrast-safe placement to clear 4.5:1. Check it against the brightest frame, not the calm
  one.

## Type in a scene

- **Prefer DOM for interface text.** HUD, dialogue, menus and settings are HTML over the canvas:
  selectable, accessible, cheap to lay out, and they inherit every flat-UI rule.
- **In-world text needs SDF or `troika-text`.** Plain canvas text at a distance is blurry and
  expensive to reflow.
- **12px is a floor at the intended viewing distance**, and the distance is not the one on your
  monitor. `tabular-nums` still applies to every number in a HUD.
- **Spend the type personality on the title and the menus.** That is where the identity lives. A
  HUD that tries to be expressive is a HUD that cannot be read.

## HUD and menus

The craft-floor rule holds: keep the chrome quiet, put the richness in the world.

- **Prefer diegetic placement when it reads** — health as a change on the character or weapon,
  ammo on the object, progress in the environment. When it does not read, use a quiet HUD.
- **Every menu, pause screen, inventory grid and settings panel is flat UI**, and gets the full
  craft floor: 4px spacing grid, three text roles, one accent, nested radii, tabular figures, one
  icon set. The scene being expressive is exactly why the menus must not be.
- **The HUD is not the place for glow.** A glowing health bar is the realtime version of a
  glowing pill.

## Input

- **One input abstraction over keyboard, mouse, gamepad and touch.** Never assume a keyboard, and
  never assume a mouse: both are absent on a phone and on a console browser.
- **Pointer lock only after an explicit click**, with a visible and reachable exit. Capturing the
  pointer on load traps the visitor.
- **Touch controls respect safe-area insets**, hit 44px minimum, and stay out of the browser's own
  gesture regions.
- **Rebinding is part of the accessibility floor.** If the interaction cannot be remapped, some
  visitors cannot play it at all.

## Audio

- **Unlock on the first user gesture.** Browsers block audio before one, so autoplay is a
  `playerror` waiting to happen. Retry after the unlock event, or start muted and say why.
- **Separate music, SFX and voice buses**, each with its own volume, all persisted.
- **Positional audio only when position carries information.** A fully positional mix on a
  stereo laptop speaker is worse than a centred one.
- **Every cue has a visual equivalent.** Captions for dialogue, a visual tell for an off-screen
  event. This is the accessibility floor and also how the game reads when muted.

## Accessibility floor

- Full keyboard path to every menu and every gameplay action.
- No information carried by colour alone.
- No flash above 3Hz, and nothing that strobes on a loop.
- Reduced motion removes shake, head bob and ambient camera drift; it does not remove gameplay.
- Captions for all dialogue and narrative audio.
- A pause that actually pauses, including the simulation.
- A text route to the essential information for a canvas-only game: the objective, the state, the
  controls. Not a full mirror — a route.

## Loading and first run

- **Real progress from asset decode**, not a spinner. A spinner with no progress is a tell
  everywhere, and a lie here.
- **The first interactive frame is the metric.** Not "loaded", not "first paint" —
  interactive. Stream the smallest playable slice and defer the rest.
- **Design the failure state**: no WebGL, context lost, asset failed. A static frame from the
  same world plus the primary action beats a blank rectangle, and it is not much work.

## Where the flat rules still apply

The scene is not a licence to abandon craft. The interface is still interface:

- Spacing, type scale, three text roles, one accent, nested radii, tabular figures.
- 4.5:1 contrast for text, over the live frame.
- Visible focus, semantic HTML, labels.
- No emoji as icons, no invented proof, no hype copy.

The suspension is narrow: glow, emissive, ambient loops, per-object easing and non-`transform`
animation are allowed *inside the rendered scene*, where they are the medium. They are not
allowed on the HUD, and they are not allowed in a scene that has no reason for them.
