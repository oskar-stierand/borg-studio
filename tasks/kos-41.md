# KOS-41: Společný mixer — kanály SYNTH/DRUMS + master limiter

**Status:** Done (v1.1)

## Popis

Oba enginy zatím připojují výstup přímo na `ctx.destination`. Přidat do vrstvy `Studio` společný mixer:

- [x] Audio graf: `synth bus` a `drums bus` (GainNode) → `master` (GainNode) → brick-wall limiter → destination
- [x] XS-20 (`S.limiter`) a XR-09 (`A.dry`, `A.wet`) se připojují do svých sběrnic přes `Studio.bus('synth'|'drums')`
- [x] UI ve studio liště (vpravo): kanál SYNTH a DRUMS — slider + MUTE, kanál MASTER — slider
- [x] Změny gainu s krátkou rampou (bez lupanců), mute = gain 0 se zachováním pozice slideru

Ověřeno v Chromu: bez console errors, mute DRUMS → gain 0.000 a zpět, slider SYNTH 0.5 → gain 0.500, master 0.85.

## Mimo rozsah

- Sendy / sdílené efekty, panorama, metering
- Ukládání mixu do presetů (patří do studio presetů, budoucí task)
