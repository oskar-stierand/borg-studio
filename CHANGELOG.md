# Changelog — BORG STUDIO

All changes are listed newest first. The format follows [Keep a Changelog](https://keepachangelog.com/).

---

## [1.8] — 2026-07-16

### Added
- **README hero screenshot (KOS-48)** — a single image under the title showing all three units: the XS-20 synth (OXYGENE IV patch, both LFO cables plugged), the CX-4 mixing console, and the XR-09 drum machine (jungle / amen break pattern)

### Fixed
- **Czech UI label missed by the translation (KOS-47)** — the drum grid header `click a track name to trigger` (the diacritics were HTML-entity-encoded `&aacute;`, so the earlier raw-diacritic scan didn't catch it; same fix as XR-09 KOS-32)

---

## [1.7] — 2026-07-15

### Changed
- **Repository translated to English (KOS-47)** — README, CHANGELOG, CLAUDE.md, all task files, and all Czech code comments in `index.html` (73 comments); no behavior changes. New language policy: repo content in English, development conversation in Czech.

---

## [1.6] — 2026-07-09

### Added
- **Metering in the CX-4 console (KOS-46)** — SYNTH/DRUMS/MASTER VU meters with colored zones (green up to 80%, orange 80–90%, red 90%+), LED segmentation, slow peak fall; master measured pre-limiter; sidechain GR meter (duck attenuation from the top, envelope computed deterministically in JS — `duck.gain.value` lies in Chrome during automation); LIMIT LED lights up at real limiter reduction > 1 dB; everything in one rAF loop, `AnalyserNode` taps without touching the audio graph

---

## [1.5] — 2026-07-09

### Added
- **BORG CX-4 MIXING CONSOLE (KOS-45)** — the mix and sidechain moved from the bar into their own "hardware" unit between the instruments: MIXER with vertical SYNTH/DRUMS/MASTER faders + MUTE and empty meter wells (metering = KOS-46); SIDECHAIN with DEPTH/ATT/HOLD/REL knobs with numeric displays and a dark display live-drawing the duck envelope; the bar slimmed down to transport (RUN/STOP, BPM, ARP SYNC)

### Notes
- Current Chrome silently drops AudioParam automation events in the first ~1 s after the AudioContext is created, and `param.value` doesn't reflect running automation — the GR meter in KOS-46 must therefore read the signal (AnalyserNode), not `duck.gain.value`

---

## [1.4] — 2026-07-09

### Changed
- **Sync of XS-20 upstream v5.7 (KOS-44, PR #1)** — port of the single upstream change since the v5.6 merge base: patch cable physics (gravity 1600 → 3200 px/s², damping 0.955 → 0.98, constraint solver 3 → 4 iterations — the cable has inertia, swings once and settles)

### Fixed
- **Dragging a cable across the keyboard triggered notes** — `setupKey()` ignores the mouse via `window.isCableDrag()` while a cable is being held (part of upstream v5.7)

---

## [1.3] — 2026-07-09

### Added
- **Arp phase lock onto the master clock (KOS-43)** — with ARP SYNC on and the sequencer running, arpeggiator steps snap to the XR-09 eighth-note grid: new APIs `XR09.nextEighth(t)` (time of the nearest eighth-note grid beat; swing doesn't affect the grid) and `XS20.setArpQuantizer(fn)`; without the sequencer or with ARP SYNC off, the arp runs free as before; a tempo change while running → immediate snap to the new grid

---

## [1.2] — 2026-07-08

### Added
- **Sidechain — the kick pumps the synth bus (KOS-42)** — a `duck` GainNode in series after the synth bus, DEPTH + Attack/Hold/Release envelope scheduled sample-accurately at step time (`Studio.duckAt(time)` called from the XR-09 `scheduleStep` for steps with a kick); SIDECHAIN UI group in the studio bar (DEPTH / ATT / HOLD / REL, depth 0 = off)

### Fixed
- **Browser form-state restore** — the bar sliders (sidechain and mixer) are set from JS state at boot, so back-navigation doesn't scramble the values

---

## [1.1] — 2026-07-08

### Added
- **Shared mixer (KOS-41)** — audio graph `synth bus` + `drums bus` → `master` → brick-wall limiter → destination; SYNTH and DRUMS channels with a slider and MUTE, MASTER fader; gain changes with a short ramp against clicks

---

## [1.0] — 2026-07-08

### Added
- **Bootstrap BORG STUDIO (KOS-40)** — merge of the standalone projects `borg-xs20` (v5.6) and `borg-xr09` into one `index.html`:
  - CSS of both instruments scoped under `#xs20-app` / `#xr09-app`, JS in `XS20` and `XR09` IIFE modules with a public API
  - The `Studio` layer: a single shared `AudioContext` for both engines
  - Studio bar: RUN/STOP (the master clock is the XR-09 sequencer), BPM −/+ with hold-repeat, ARP SYNC toggle
  - Bidirectional tempo synchronization: studio BPM ↔ XR-09 tempo knob
  - ARP SYNC: the XS-20 arpeggiator runs in eighth notes of the studio tempo (`arpRate = bpm/30`)
  - XS-20 presets localStorage key renamed to `borgstudio_xs20_v1` (separation from the standalone)
