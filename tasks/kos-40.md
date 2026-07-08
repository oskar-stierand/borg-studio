# KOS-40: Bootstrap BORG STUDIO — merge XS-20 + XR-09 do jednoho souboru

**Status:** Done (v1.0)

## Popis

Založit projekt BORG STUDIO sloučením `borg-xs20` a `borg-xr09` do jednoho `index.html` (single-file, bez buildů) a přidat první integrační vrstvu:

- [x] CSS obou nástrojů scopované pod `#xs20-app` / `#xr09-app` (globální zůstává jen `:root`, `html` a studio shell) — žádné kolize ID ani tříd (ověřeno: průnik prázdný)
- [x] JS obou nástrojů zabalený do IIFE modulů `XS20` a `XR09` s veřejným API; boot přes `init()` místo dvou `DOMContentLoaded`
- [x] Vrstva `Studio`: jediný sdílený `AudioContext` (oba enginy místo vlastních contextů)
- [x] Studio lišta (sticky header): RUN/STOP, BPM −/+ s hold-repeat, ARP SYNC toggle
- [x] Obousměrná synchronizace tempa: studio BPM ↔ tempo knob XR-09; transport LED/tlačítka v sync
- [x] ARP SYNC: `arpRate = bpm/30` (osminy), default zapnuto
- [x] localStorage klíč XS-20 presetů přejmenován na `borgstudio_xs20_v1` (oddělení od standalone)

## Ověřeno (Chrome, localhost)

- Načtení bez console errors, oba nástroje se vykreslují korektně
- RUN/STOP ze studio lišty spouští/zastavuje sequencer, LED + tlačítka v sync
- `XR09.setTempo(140)` → studio displej 140, arpRate 4.67 — celá smyčka funguje
- AudioContext `running` po uživatelském gestu, sequencer hraje, klik na klávesu synťáku bez chyb

## Poznámky / navazující tasky (kandidáti)

- Společný mixer (kanál synth / kanál drums, master limiter) — enginy zatím jdou přímo na destination
- Fázový lock arpu na master clock (teď sdílí jen tempo, ne fázi)
- Studio presety (scéna = patch + pattern + mixer) do localStorage + URL
- Knob RATE v XS-20 nereflektuje vizuálně hodnotu vnucenou ARP SYNC
