# KOS-42: Sidechain — kick pumpuje synth bus, plná A/H/R obálka

**Status:** Done (v1.2)

## Popis

Klasický studiový ducking: každý úder BASS DRUM z XR-09 stlačí synth sběrnici. Web Audio nemá externí sidechain vstup kompresoru — místo envelope followeru se obálka plánuje sample-accurate v čase kroku (XR-09 scheduler zná audio čas každého kicku dopředu).

- [x] `duck` GainNode v sérii za synth bus (mixer volume a ducking si nelezou do parametrů)
- [x] `Studio.duckAt(time)`: obálka DEPTH + Attack/Hold/Release přes rampy (`cancelAndHoldAtTime` → linear ramp dolů → hold → linear ramp zpět)
- [x] Trigger: `scheduleStep` XR-09 volá `Studio.duckAt(time)` pro kroky s aktivním kickem (jediný zásah do enginu)
- [x] UI ve studio liště: skupina SIDECHAIN — slidery DEPTH / ATT / HOLD / REL (depth 0 = vypnuto)
- [x] Slidery lišty (SC i mixer) se při bootu nastavují z JS stavu — obrana proti form-state restore prohlížeče (ten při navigaci obnovuje hodnoty podle pořadí inputů v dokumentu a fires no events)

Ověřeno v Chromu: izolovaná obálka klid 1 → dno 0.5 (= 1−depth) → lineární návrat ~180 ms → 1; se sequencerem (House 4/4, 124 BPM) 4 kick triggery za 2 s; bez console errors.

## Mimo rozsah

- Jiné triggery než kick (celý drum bus, accent) — případný budoucí task
- Ukládání nastavení do presetů (patří do studio presetů)
