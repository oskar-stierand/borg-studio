# KOS-40: Bootstrap BORG STUDIO — merge XS-20 + XR-09 into one file

**Status:** Done (v1.0)

## Description

Create the BORG STUDIO project by merging `borg-xs20` and `borg-xr09` into one `index.html` (single-file, no builds) and add the first integration layer:

- [x] CSS of both instruments scoped under `#xs20-app` / `#xr09-app` (only `:root`, `html` and the studio shell stay global) — no ID or class collisions (verified: the intersection is empty)
- [x] JS of both instruments wrapped in `XS20` and `XR09` IIFE modules with a public API; boot via `init()` instead of two `DOMContentLoaded` handlers
- [x] The `Studio` layer: a single shared `AudioContext` (both engines use it instead of their own contexts)
- [x] Studio bar (sticky header): RUN/STOP, BPM −/+ with hold-repeat, ARP SYNC toggle
- [x] Bidirectional tempo synchronization: studio BPM ↔ XR-09 tempo knob; transport LED/buttons in sync
- [x] ARP SYNC: `arpRate = bpm/30` (eighth notes), on by default
- [x] XS-20 presets localStorage key renamed to `borgstudio_xs20_v1` (separation from the standalone)

## Verified (Chrome, localhost)

- Loads without console errors, both instruments render correctly
- RUN/STOP from the studio bar starts/stops the sequencer, LED + buttons in sync
- `XR09.setTempo(140)` → studio display 140, arpRate 4.67 — the whole loop works
- AudioContext `running` after a user gesture, the sequencer plays, clicking a synth key throws no errors

## Notes / follow-up task candidates

- Shared mixer (synth channel / drums channel, master limiter) — the engines still go straight to destination
- Arp phase lock onto the master clock (currently they share only tempo, not phase)
- Studio presets (scene = patch + pattern + mixer) into localStorage + URL
- The RATE knob in XS-20 doesn't visually reflect the value forced by ARP SYNC
