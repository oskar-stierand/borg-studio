# KOS-41: Shared mixer — SYNTH/DRUMS channels + master limiter

**Status:** Done (v1.1)

## Description

Both engines still connect their output straight to `ctx.destination`. Add a shared mixer to the `Studio` layer:

- [x] Audio graph: `synth bus` and `drums bus` (GainNode) → `master` (GainNode) → brick-wall limiter → destination
- [x] XS-20 (`S.limiter`) and XR-09 (`A.dry`, `A.wet`) connect to their buses via `Studio.bus('synth'|'drums')`
- [x] UI in the studio bar (right side): SYNTH and DRUMS channels — slider + MUTE, MASTER channel — slider
- [x] Gain changes with a short ramp (no clicks), mute = gain 0 while keeping the slider position

Verified in Chrome: no console errors, mute DRUMS → gain 0.000 and back, SYNTH slider 0.5 → gain 0.500, master 0.85.

## Out of scope

- Sends / shared effects, panning, metering
- Storing the mix in presets (belongs to studio presets, a future task)
