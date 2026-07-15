# KOS-43: Arp phase lock onto the master clock

**Status:** Done (v1.3)

## Description

ARP SYNC so far shared only the tempo with the master clock (`arpRate = bpm/30`), not the phase — the arp started at the moment a key was pressed, so it played with a random offset against the drums. With ARP SYNC on and the sequencer running, arp steps now snap to the XR-09 eighth-note grid.

- [x] XR-09: public API `nextEighth(t)` — time of the nearest eighth-note grid beat ≥ t (even 16ths; swing only shifts the odd steps, the eighth-note grid is straight), `null` when the sequencer is not running
- [x] XS-20: public API `setArpQuantizer(fn)` — with an active quantizer the arp loop snaps the start and every following step to the grid (querying from half a step back → no beat is skipped or doubled); without a quantizer (or `null` from it) it runs free as before
- [x] Studio: `applyArpSync()` enables the quantizer (`t => XR09.nextEighth(t)`) together with ARP SYNC and clears it when turned off
- [x] Edge behavior: the arp without the sequencer starts immediately; starting the sequencer while the arp runs → the arp snaps from the next step; stopping the sequencer → the arp continues free-running; a tempo change while running → snap to the new grid

## Verified (Chrome, localhost, instrumentation via a wrapped `nextEighth`)

- Loads without console errors, `XR09.nextEighth` returns `null` with the sequencer stopped
- RUN + arp ON/HOLD + key: 83 quantized steps exactly 0.25 s apart (eighths @ 120 BPM), grid deviation 0
- `setTempo(150)` while running: steps immediately 0.2 s apart, `arpRate` 5 — the lock holds across the tempo change
- Sequencer stop: the quantizer returns `null`, the arp keeps running free without errors
- Sequencer restart: the arp snapped again, max grid deviation ~7e-14 s
- The `nextEighth` math also verified by a node simulation (boundaries exactly on the beat, float epsilon, negative k)

## Out of scope

- Sample-accurate arp note triggering (noteOn stays JS-timed with a few ms of jitter — rewriting the voice engine is a different task)
- Visual reflection of the RATE knob under ARP SYNC (a separate candidate from kos-40)
