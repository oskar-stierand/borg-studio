# BORG STUDIO

![BORG STUDIO — XS-20 (OXYGENE IV patch) + CX-4 console + XR-09 (jungle pattern)](docs/screenshots/borg-studio.png)

A single-file web studio combining two instruments of the BORG family into one ultimate machine:

- **BORG XS-20** — semi-modular synthesizer (VCO → VCF → VCA, patchbay, arpeggiator, effects, MIDI)
- **BORG XR-09** — Rhythm Composer, a fully synthesized TR-909-style drum machine

All in a single `index.html` — no build, no dependencies, pure Web Audio API.

## Getting started

```bash
python3 -m http.server 8409
# → http://localhost:8409
```

(Or just open `index.html` in Chrome.)

## What the studio adds

- **Shared AudioContext** — both instruments play in one audio graph
- **Master transport** — a single RUN/STOP and BPM for the whole studio (the master clock is the XR-09 sequencer)
- **ARP SYNC with phase lock** — the XS-20 arpeggiator runs in eighth notes of the studio tempo and, while the sequencer is running, snaps to its eighth-note grid; tempo can be changed from the studio bar or the XR-09 tempo knob and always stays in sync
- **CX-4 mixing console** — a standalone unit between the instruments: vertical SYNTH / DRUMS / MASTER faders with MUTE, VU meters with colored zones (green → orange → red), brick-wall limiter with a LIMIT LED against sum clipping
- **Sidechain** — every XR-09 kick compresses the synth bus (classic ducking); DEPTH / ATT / HOLD / REL knobs, a display with the duck envelope and a GR meter; the envelope is scheduled sample-accurately from the sequencer clock

## History

Studio v1.0 was born by merging the standalone projects `borg-xs20` and `borg-xr09` (07/2026). Since v1.0 it evolves independently — see `CHANGELOG.md` for version history, `CLAUDE.md` for architecture and conventions, and `tasks/` for the work plan (kos-40+).
