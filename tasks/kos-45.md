# KOS-45: Console — mixer + sidechain from the bar into a desk between the instruments

**Status:** Done (v1.5, PR #2)

## Description

The mix and sidechain are currently tiny horizontal sliders in the sticky bar. Move them into a new "hardware" section, **BORG CX-4 CONSOLE**, between XS-20 and XR-09 (the studio's third unit, BORG palette — dark + orange, no Ableton skin). Functionally 1:1 with today, only the UI changes. Visual layout reference: Ableton Compressor (knobs with values, dark display with a curve).

- [ ] The bar slims down to transport: RUN/STOP, BPM, ARP SYNC
- [ ] New `#console` section between the instruments: MIXER on the left, SIDECHAIN on the right
- [ ] MIXER: vertical SYNTH / DRUMS / MASTER faders (same `mix-*`, `mute-*` IDs → JS unchanged), MUTE buttons, empty meter wells (filled by KOS-46)
- [ ] SIDECHAIN: DEPTH / ATT / HOLD / REL knobs with numeric values (% / ms) instead of sliders, a dark display live-drawing the duck envelope (attack → hold → release trapezoid), a slot for the GR meter (filled by KOS-46)
- [ ] The knobs are new in the Studio layer (module isolation — the XS-20/XR-09 knobs live inside their IIFEs), vertical drag, values from JS state at boot
- [ ] CSS scoped under `#console` in the studio shell block

## Verified (Chrome, localhost)

- JS syntax check OK; old IDs (`sc-*` sliders, `#studio-sc`, `#studio-mixer`) removed, all new IDs present
- The studio loads without console errors, the desk renders between the instruments, the bar is transport-only
- Knobs: dragging changes the value and live-redraws the envelope (DEPTH 50→80→50% verified with pointer events)
- MUTE: gain ramps to 0 and back; the faders drive the unchanged `applyMix`
- The sidechain ducks with the new knobs (AnalyserNode on the duck output: dip exactly 1−depth)

## Testing insight (for KOS-46)

Current Chrome silently drops AudioParam automation events scheduled in the first ~1 s after the AudioContext is created, and `param.value` doesn't reliably reflect running automation. Real impact on the sidechain: at most the first kick of the first session (the context is created on a user gesture). Consequence for KOS-46: **read the GR meter from an AnalyserNode (the signal), not from `duck.gain.value`.**

## Out of scope

- Metering (VU, GR, LIMIT LED) — KOS-46
- Any changes to the audio graph or behavior (`Studio.duckAt`, `applyMix` unchanged)
