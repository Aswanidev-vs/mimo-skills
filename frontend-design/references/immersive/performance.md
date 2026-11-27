# Frame budget and performance

Read [choosing.md](choosing.md) and [realtime-craft.md](realtime-craft.md) first. This file is
the numbers, and the numbers are verified, not assumed.

## Budget

Pick a target rate before writing scene code. Everything downstream depends on it.

| Target | Frame | Simulation step |
| --- | --- | --- |
| 120 fps | 8.3ms | fixed, typically 1/120 or 1/60 with render interpolation |
| 60 fps | 16.7ms | fixed 1/60 |
| 30 fps floor | 33.3ms | fixed 1/60, render at half rate |

A fixed simulation step with a variable render rate is the default shape. Rapier's guidance is
the same: keep `timestep` small and, more importantly, keep it *stable* — large variation in the
step causes instability in the simulation, which reads as jitter.

Then split the budget. A 16.7ms frame does not spend 16.7ms on your code:

- Simulation and input: a few ms, and it should be flat across scene complexity.
- Render submission: the part that grows with object count and draw calls.
- GPU: everything else, and the only part you cannot time from JavaScript.

Measure the first two, infer the third, and put the resulting numbers in the handover note.

## Draw calls

The highest-leverage number in a 3D scene. Each mesh is a draw call; the usual ceiling is a few
hundred, and a thousand is where it stops being comfortable.

Ways down, in the order to try them:

1. **Instance identical geometry.** `InstancedMesh.setMatrixAt(index, matrix)` for hundreds of
   thousands of copies in one draw call, then set `instanceMatrix.needsUpdate = true` once after
   the batch of writes — not per instance.
2. **Batch varying geometry.** `BatchedMesh` takes several geometries under one material and one
   draw call, which is the case `InstancedMesh` cannot cover.
3. **Merge static scenery.** Anything that never moves is one merged geometry, not a hundred.
4. **Atlas 2D sprites.** One texture, one draw call, for the whole tileset.
5. **Share materials and geometries** so the renderer can sort and reuse state.

Check the count with `renderer.info.render.drawCalls`, and the scene's cost with
`renderer.info.render.triangles` in the same object.

## Allocation

Per-frame allocation is the failure that does not show up in an average frame time. It shows up as
a periodic hitch when the collector runs, and it feels like stutter even at a good mean.

- **No `new Vector3()`, no object literals, no closures in the loop.** Module-level scratch
  objects, mutated in place.
- In R3F specifically: mutate inside `useFrame`, never `setState` in it. Routing an update through
  React's scheduler buys nothing and costs a render.
- Pair every mutation with delta. A per-frame constant is a speed that changes with the display.
- Cache lookups that do not change: `getObjectByName`, selector queries, DOM reads.

## Resolution and fill rate

- **Cap `devicePixelRatio`.** Two is the usual ceiling; a fill-rate-bound scene should go to 1.5
  or 1.
- **Cap total drawing-buffer pixels, not just the ratio.** The three.js manual's
  `resizeRendererToDisplaySize(renderer, maxPixelCount)` scales the buffer down when
  `width * height` exceeds a cap, which is the correct fix for a large high-DPI display: a 4K
  monitor at DPR 2 is 33 megapixels, and no scene needs that.
- **Render below display resolution and upscale when fill-bound.** A slight softness is invisible
  in motion and buys back a lot of frame time.
- **Post-processing is fill rate.** Each pass is a full-screen blit. Bloom and depth of field are
  the expensive ones; keep the chain to one or two, and have a tier that disables it entirely.

## Memory

WebGL does not free anything on its own.

- **Removing an object from the scene frees nothing.** Geometry and materials need an explicit
  `dispose()`, and shared resources must not be disposed twice.
- **Textures too.** `material.map.dispose()` and every other texture on the material.
- **A traversal is the safe teardown**: walk the scene, dispose geometries and materials, collect
  textures into a `Set` so a shared texture is disposed once.
- **WASM physics worlds need `free()`.** A Rapier world holds WASM linear memory; leaking one per
  level restarts is a real crash after a few restarts.
- **Verify with `renderer.info.memory`** — `geometries` and `textures` should return to their
  baseline after a teardown. If they climb across level loads, you have a leak, and this counter
  is how you prove it.
- **Set `renderer.info.autoReset = false` and call `reset()` once per frame** when you run your
  own loop, or the counters describe the wrong interval.

## Device tiers

Measure the first ~60 frames of the real loop, then choose: render scale, shadow map size,
particle counts, post chain, and physics solver iterations. Publish the choice as a visible
quality setting so the visitor can override it. State in the handover whether quality degrades
automatically or only on request — a silent automatic drop that the visitor cannot see is worse
than an honest toggle.

## What to measure

| Question | Tool |
| --- | --- |
| Is the frame rate stable? | `requestAnimationFrame` deltas, reported as p95 and worst, never as a mean |
| Which frames are long? | `PerformanceObserver` on `long-animation-frame` — frames over 50ms, with the script and its attribution |
| Does the interface respond? | INP, via `web-vitals`, or the Event Timing API for input, processing and presentation delay separately |
| Are we drawing too much? | `renderer.info.render.drawCalls` and `.triangles` |
| Are we leaking? | `renderer.info.memory.geometries` and `.textures` across a level transition |
| Is the scene playable on the weak device? | Run it on the weak device |

Report the numbers. "It runs at 60" without a device and a measurement is not a claim, it is a
hope — and section 8 of SKILL.md asks for an honest handover.

## What not to do

- Do not report a performance result you did not measure on the target device.
- Do not add a loading screen to hide a scene that is too heavy. Fix the scene.
- Do not chase a number the brief does not need. A 30fps puzzle game with stable input is better
  than a 60fps one that dropped its art direction to get there.
- Do not ship a scene with no fallback path for a machine without WebGL.
