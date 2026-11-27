# Realtime checklist and retrofit

Three lists. The build checklist is section 8's self-critique for a scene; the retrofit passes are
section 9's discipline applied to one; the audit table resolves every apparent conflict between the
flat-UI rules and the scene.

## Build checklist

Before handing over a realtime scene, all of these are true:

**Loop**
- [ ] Simulation is a fixed timestep, render is variable, leftover time is carried
- [ ] Frame delta is clamped, so a backgrounded tab does not fast-forward
- [ ] Nothing in the loop allocates, reads layout, or calls `getImageData`
- [ ] Simulation pauses on `visibilitychange` and on blur
- [ ] Motion is multiplied by delta, not by a per-frame constant

**Frame budget**
- [ ] A target rate was chosen before the scene code, and it is recorded
- [ ] Draw calls are counted and within budget (`renderer.info.render.drawCalls`)
- [ ] Repeated geometry is instanced, batched or merged
- [ ] `devicePixelRatio` is capped and total buffer pixels are capped
- [ ] Post chain is one or two passes, with a tier that disables it
- [ ] Frame times are reported as p95 and worst, measured on the target device

**Memory**
- [ ] Geometry, materials and textures are disposed on teardown
- [ ] WASM worlds are freed
- [ ] `renderer.info.memory` returns to baseline after a level transition

**Readability and feel**
- [ ] Silhouette test passes in greyscale
- [ ] No gameplay state is carried by colour alone
- [ ] Input to visible response is under 100ms
- [ ] Acceleration, anticipation and follow-through exist where the action needs them
- [ ] Screen shake and head bob are off by default and toggleable

**Interface**
- [ ] HUD text clears 4.5:1 against the brightest frame
- [ ] Every menu and panel follows the flat craft floor: 4px grid, three text roles, one accent,
      nested radii, tabular figures, one icon set
- [ ] Visible focus, semantic HTML, labels for every control
- [ ] Full keyboard path to every menu and action; controls are remappable

**Platform**
- [ ] Works on touch, with safe-area insets and 44px targets
- [ ] Gamepad works where it makes sense
- [ ] Audio unlocks on a gesture; music, SFX and voice have separate volumes
- [ ] Every audio cue has a visual equivalent; dialogue is captioned
- [ ] No flash above 3Hz
- [ ] `prefers-reduced-motion` removes shake and drift but not gameplay
- [ ] Loading shows real progress and the first interactive frame is fast
- [ ] A designed fallback exists for no WebGL and for context loss
- [ ] The measured numbers are in the handover note

## Retrofit passes

When the job is to fix a scene that already exists, do not run the nine flat passes on it — the
order is different, because a scene that misses its budget cannot be judged on taste. Run these, one
at a time, across the whole scene, in order.

1. **Measure first.** Frame p95 and worst, draw calls, `renderer.info.memory`, and a run on the
   weakest target device. Write the numbers down before changing anything; without a baseline, none
   of the later passes can be shown to have worked.
2. **Frame budget.** Establish the target and get the scene inside it. Nothing below matters if this
   fails.
3. **Draw calls and instancing.** Instance, batch, merge, atlas. Re-measure.
4. **Allocation and GC.** Move allocations out of the loop. Look for periodic hitches, not for the
   mean.
5. **Memory and disposal.** Fix leaks across transitions; verify the counters return to baseline.
6. **Input and loading.** Delta correctness, input latency, pause on blur, real progress, fallback
   states.
7. **Readability.** Greyscale silhouette, value contrast, VFX occluding gameplay, camera as the only
   wayfinding.
8. **Interface craft.** Now the flat rules apply in full: spacing, color, icons, copy, type, layout,
   details, visuals, motion — over every HUD, menu, pause screen and settings panel. This is the one
   pass where `references/unslop/process.md` applies unchanged.
9. **Accessibility.** The floor from [realtime-craft.md](realtime-craft.md), checked last because
   it is cheapest to verify against a scene that is already stable.

Report as in section 9: the direction, a few lines per pass, the before and after numbers, and
anything removed that needs the user's confirmation.

## Audit table

What still applies, and what is suspended. This is the single reference for every apparent
contradiction between the flat-UI rules and a rendered scene.

| Flat rule | Inside the rendered scene | On the HUD, menus, overlays |
| --- | --- | --- |
| No hue-to-hue gradients, no colored glow, no blobs behind content | **Suspended** when the glow is motivated light — an emitting object, a lit surface. Not as a haze over the frame. | Applies in full. |
| No ambient loops; motion must explain something | **Suspended.** Idle animation, drifting particles and ambient motion are the medium. | Applies. A looping pulse on a static menu is still a tell. |
| One easing curve across the screen | **Suspended.** Ease per object class; keep a small, named set. | Applies. |
| Transition named properties, never width/height/top/left | **Suspended** for anything driven by the render loop, which does not go through CSS. | Applies to every DOM element. |
| No parallax; static layout | **Suspended** for camera and depth, which are the scene. | Applies. |
| Everything on a 4px spacing grid | Applies to every DOM overlay. World units are their own scale — pick one and be consistent, do not force 4px. | Applies in full. |
| No 3D on a Medium-dial page | **Conditional.** Allowed when the product is visual or spatial, when the scene carries the value in the first screen, and when a budget and a fallback exist. See [choosing.md](choosing.md). | — |
| 4.5:1 contrast for text | Applies, measured against the brightest frame. | Applies in full. |
| `prefers-reduced-motion` respected | Applies: remove shake, head bob and drift. Do not remove gameplay. | Applies in full. |
| No emoji as icons | Applies everywhere, including in-world. | Applies in full. |
| No invented proof, no hype copy | Applies to every string in the experience. | Applies in full. |
| `effects.md` canvas guidance (8-12 steps per second, cap DPR at 2) | **Does not apply** to a game loop, which runs at the display rate. Its DPR cap and its "read pixels once" rule do apply. | — |

When a rule is suspended, it is suspended for a reason, and the replacement rule is in
[realtime-craft.md](realtime-craft.md). A suspension is not a licence: the scene still has to be
readable, responsive and finished.
