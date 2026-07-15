# KOS-46: Metering — channel VUs, sidechain GR meter, LIMIT LED

**Status:** Done (v1.6, PR #3)

## Description

Fill the meter wells from KOS-45 with live data:

- [x] `AnalyserNode` taps on the `synth`, `drums` (post-fader) and `master` (post-fader, **pre-limiter** — past the brick wall the red zone would never light up) buses
- [x] VU columns with colored zones: green up to 80%, orange 80–90, red 90%+ (gradient revealed by a shutter, LED segmentation, peak with a slow fall ×0.86/frame)
- [x] Sidechain GR meter: orange column from the top = current duck attenuation. **Not from `duck.gain.value`** (Chrome quirk, see kos-45) — the envelope is computed deterministically in JS from the time of the last `duckAt` + the sc parameters
- [x] LIMIT LED on the master: lights up when `limiter.reduction` < −1 dB
- [x] A single `requestAnimationFrame` loop, starts with the first `ensureBuses()`

## Verified (Chrome, localhost)

- JS syntax check OK, the studio loads without console errors
- The data layer measured directly with the House pattern: drums peak 1.14 (red zone), master 0.97 pre-limiter, `limiter.reduction` −1.46 dB (LED condition met), synth 0 in silence
- The GR envelope verified in node: 1 → 0.75 (half attack) → 0.5 (hold) → 0.75 (half release) → 1
- Note: the rAF loop can only be verified in a visible tab (Chrome suspends it in the background) — the animation was visually approved by Oskar on localhost

## Out of scope

- Peak-hold markers, numeric dB scales
- Audio behavior changes (the analysers are read-only taps)
