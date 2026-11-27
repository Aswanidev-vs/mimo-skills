# Choosing a realtime stack

Read this first when the brief is a game, a 3D scene, or an interactive canvas. It answers what
the thing is and what it should be built with, before any aesthetic choice. Craft rules are in
[realtime-craft.md](realtime-craft.md), budgets in [performance.md](performance.md).

## What is this

Name the surface first, because the rest of the skill routes off it.

| Surface | You are here if |
| --- | --- |
| 2D canvas game | Sprites, a tilemap, a camera that follows, a game loop. No perspective. |
| 3D scene | A camera in space, meshes, lights, materials, orbit or free movement. |
| Hybrid | DOM chrome and text over a canvas that draws the visual. The most common shape for a 3D marketing page, and the easiest to get right: the interface keeps every flat-UI rule, the scene gets the realtime rules. |
| Simulation or data viz | Many live elements, the point is the pattern, not the fiction. Instancing matters more than art. |
| Audio-reactive or generative | The output is the piece. No goal, no fail state, no HUD. |
| WebXR | A headset is the target. Out of scope for the rest of this file; treat it as 3D plus a session lifecycle. |

If the answer is "a bit of everything", pick the one that carries the value and set the rest to
serve it. A scene that does three things badly is worse than one thing well.

## Stack

Pick the smallest thing that can do it. Most of the failures here are over-stacking: a 3D
library for a page that needed two CSS transforms, or a physics engine for a jump arc that a
curve would have drawn.

| Need | Use | Do not reach further when |
| --- | --- | --- |
| 2D game, sprites, tilemap, arcade physics | **Phaser 3** | the scene is a handful of sprites and a loop, plain canvas 2D is 40 lines |
| 2D renderer, custom shaders, many particles | **PixiJS** | Phaser's scene and physics model already fits |
| 3D, imperative control, a render loop you own | **three.js** | the app is already React and the scene is declarative, see the next row |
| 3D inside React | **React Three Fiber** + drei | the scene is small enough that one `useEffect` with three.js is clearer |
| A few hundred moving things, no framework | **canvas 2D** | you are about to write your own scene graph, which is a 3D engine |
| WebGL is genuinely the bottleneck | **WebGPU** | you have not measured WebGL first; WebGPU support is not universal |
| Timeline, scroll, UI motion | **GSAP** or **Motion** | the motion is a CSS transition |
| Rigid bodies, joints, CCD | **Rapier** | the collision is a rectangle overlap or a tilemap check |
| Engine's own physics is enough | **Arcade** or **Matter** | you need determinism, stacking or fast bodies |
| Audio playback with sprites | **Howler.js** | a few one-shot samples, `Audio` is enough |
| Procedural music, scheduling | **Tone.js** | you only play back files |

Rules that hold across the table:

- One renderer. Do not put three.js in a page that also runs a canvas 2D effect loop for the
  same visual.
- One animation owner. GSAP or Motion drives the interface; the engine drives the scene. If both
  write to the same value, the result flickers.
- Framework churn is a design cost. A custom renderer written in a weekend is a bug list you
  will be reading for a month.

## Rendering branch

- **WebGL2** is the default target. If a scene works there, it works almost everywhere.
- **WebGPU** goes behind a capability check with a WebGL2 path next to it. Never gate the whole
  experience on it.
- **Canvas 2D** for 2D scenes up to a few thousand sprites, with an atlas and `drawImage` only.
  Above that, the per-object overhead is what kills it, and that is a WebGL job.

Whichever branch, the failure state is a designed screen, not a console error. A visitor on a
machine without WebGL gets a static frame from the same world, the headline, and the primary
action — not a blank rectangle.

## Device tiers

Decide quality from measurement, not from a user-agent string.

| Signal | What it tells you |
| --- | --- |
| `navigator.deviceMemory` | Roughly how much to load; absent in Firefox, so treat it as a hint |
| `navigator.hardwareConcurrency` | Whether simulation threads and post-processing are affordable |
| `navigator.connection.saveData` | An explicit request to be cheap; honour it |
| `matchMedia('(prefers-reduced-motion: reduce)')` | Remove shake and drift, keep the gameplay |
| `matchMedia('(pointer: coarse)')` | Touch controls, larger targets, a cheaper fill rate |
| A measured probe | The only trustworthy signal |

Define three tiers — low, mid, high — and pick one at runtime from a short probe: run the real
loop for about 60 frames and read the median. Then expose the tier as a visible quality setting
so a visitor on a fast machine that is also on battery can go down a step. A quality toggle that
is honest about what it changes beats an automatic choice the visitor cannot see.

## The realtime dial

Section 2 of SKILL.md sets how much invention a project can afford. Realtime work needs a
second axis, because a scene is not the same kind of surface as a form.

**Axis one: how much of the experience is the scene.**

| Answer | Reading |
| --- | --- |
| The scene is the product | Dial high. Invent structure, camera, interaction, and motion. Unusual navigation is fine if it is discoverable. |
| The scene carries one argument on a marketing page | Dial medium for the page, high for that one moment. Conventional navigation, one memorable scene, and a static or simplified fallback below it. |
| The scene is a preview or a decoration | Dial low. If it is not carrying meaning, a well-chosen image or a diagram is cheaper and reads better. |

**Axis two: what the visitor must do.** A first-time visitor who cannot work out how to move in
five seconds has been overspent. The overspend test from section 2 still applies, unchanged, and
it applies hardest here.

**Where 3D is allowed.** The Medium-dial exclusion of 3D and scroll-jacking is withdrawn for
these cases, and only these:

1. The product is itself visual or spatial — a game, a design tool, an architectural or product
   viewer, a map, anything whose value is "you can look around at this".
2. The scene carries the value proposition in the first screen, rather than sitting below it as
   an ornament.
3. A frame budget was stated before the first line of scene code, and a fallback exists for
   machines that cannot meet it.

Outside those three, keep 3D off a Medium page. A rotating model nobody asked for is the same
tell as a gradient nobody chose.

**Scroll-jacking is a separate decision.** Binding scroll position to camera position is
legitimate for a short, authored sequence, and hostile when it is the only way to read the page.
The test: can a visitor reach every piece of content by scrolling normally, with the animation
as an enhancement? If the content is *inside* the animation timeline, the page has been
hijacked, whatever it looks like.
