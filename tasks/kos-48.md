# KOS-48 — README hero screenshot (+ fix missed Czech UI label)

**Status:** Done (v1.8, PR #5)

## Description

Add a single preview image to the README, right under the app title (no gallery). For the studio the shot shows all three units together. Same recipe as KOS-31 (borg-xs20) and KOS-32 (borg-xr09).

## Solution

- `docs/screenshots/borg-studio.png` — a full-height capture of the studio: XS-20 synth with the OXYGENE IV patch (both LFO cables plugged), the CX-4 mixing console with its sidechain envelope, and the XR-09 drum machine loaded with the jungle (amen break) pattern; transport bar synced at 165 BPM
- Embedded in README.md directly below the `# BORG STUDIO` title
- **Fixed:** the drum grid header was still Czech (`klik na název nástroje = trig` → `click a track name to trigger`). Inherited from the XR-09 merge; the diacritics were HTML-entity-encoded (`n&aacute;zev`), so the raw-diacritic scans in KOS-47 missed it. Same label fixed in borg-xr09 (KOS-32).
- Reproducible capture: headless Chrome loads a scratchpad copy of `index.html` (MIDI-API stub → neutral "NO MIDI"; boot script dispatches `change` on `#preset-select` = jungle) with the synth preset passed via the `?patch=` URL; window 1520×2060 to fit the tall studio; cropped with `sips`. The committed `index.html` is untouched by the capture harness.

## Notes for future screenshots

- The studio XS-20 module honors `?patch=<base64>` (same as standalone); the XR-09 module has no URL state, so dispatch a `change` on `#preset-select` from a boot script
- The whole studio is tall (~1800px at 1520 wide) — capture with a tall window, then crop to content
