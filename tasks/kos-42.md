# KOS-42: Sidechain — the kick pumps the synth bus, full A/H/R envelope

**Status:** Done (v1.2)

## Description

Classic studio ducking: every BASS DRUM hit from XR-09 compresses the synth bus. Web Audio has no external compressor sidechain input — instead of an envelope follower, the envelope is scheduled sample-accurately at step time (the XR-09 scheduler knows the audio time of every kick in advance).

- [x] `duck` GainNode in series after the synth bus (mixer volume and ducking don't step on each other's parameters)
- [x] `Studio.duckAt(time)`: DEPTH + Attack/Hold/Release envelope via ramps (`cancelAndHoldAtTime` → linear ramp down → hold → linear ramp back)
- [x] Trigger: the XR-09 `scheduleStep` calls `Studio.duckAt(time)` for steps with an active kick (the only touch inside the engine)
- [x] UI in the studio bar: SIDECHAIN group — DEPTH / ATT / HOLD / REL sliders (depth 0 = off)
- [x] The bar sliders (SC and mixer) are set from JS state at boot — a defense against browser form-state restore (on navigation it restores values by input order in the document and fires no events)

Verified in Chrome: isolated envelope idle 1 → floor 0.5 (= 1−depth) → linear return ~180 ms → 1; with the sequencer (House 4/4, 124 BPM) 4 kick triggers in 2 s; no console errors.

## Out of scope

- Triggers other than the kick (whole drum bus, accent) — a possible future task
- Storing the settings in presets (belongs to studio presets)
