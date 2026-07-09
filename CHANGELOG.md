# Changelog — BORG STUDIO

Všechny změny jsou řazeny od nejnovějších. Formát vychází z [Keep a Changelog](https://keepachangelog.com/).

---

## [1.6] — 2026-07-09

### Přidáno
- **Metering v CX-4 konzoli (KOS-46)** — VU metry SYNTH/DRUMS/MASTER s barevnými zónami (zelená do 80 %, oranžová 80–90 %, červená 90 %+), LED segmentace, pozvolný dopad peaku; master měřený pre-limiter; GR metr sidechainu (útlum ducku odshora, obálka počítaná deterministicky v JS — `duck.gain.value` v Chromu při automation lže); LIMIT LED svítí při reálné redukci limiteru > 1 dB; vše v jedné rAF smyčce, `AnalyserNode` odbočky bez zásahu do audio grafu

---

## [1.5] — 2026-07-09

### Přidáno
- **BORG CX-4 MIXING CONSOLE (KOS-45)** — mix a sidechain se přestěhovaly z lišty do vlastní „hardware" jednotky mezi nástroji: MIXER s vertikálními fadery SYNTH/DRUMS/MASTER + MUTE a prázdnými meter wells (metering = KOS-46); SIDECHAIN s knoby DEPTH/ATT/HOLD/REL s číselnými displeji a tmavým displejem živě kreslícím duck obálku; lišta zeštíhlela na transport (RUN/STOP, BPM, ARP SYNC)

### Poznámky
- Aktuální Chrome tiše zahazuje AudioParam automation eventy v první ~1 s po vzniku AudioContextu a `param.value` nereflektuje běžící automation — GR metr v KOS-46 proto musí číst signál (AnalyserNode), ne `duck.gain.value`

---

## [1.4] — 2026-07-09

### Změněno
- **Sync XS-20 upstream v5.7 (KOS-44, PR #1)** — port jediné upstream změny od merge base v5.6: fyzika patch kabelů (gravitace 1600 → 3200 px/s², tlumení 0.955 → 0.98, constraint solver 3 → 4 iterace — kabel má setrvačnost, zhoupne se a usadí)

### Opraveno
- **Tažení kabelu přes klaviaturu spouštělo noty** — `setupKey()` přes `window.isCableDrag()` ignoruje myš, dokud je propojka držená (součást upstream v5.7)

---

## [1.3] — 2026-07-09

### Přidáno
- **Fázový lock arpu na master clock (KOS-43)** — při zapnutém ARP SYNC a běžícím sequenceru se kroky arpeggiátoru přichytávají na osminový grid XR-09: nové API `XR09.nextEighth(t)` (čas nejbližší osminové doby gridu, swing grid neovlivňuje) a `XS20.setArpQuantizer(fn)`; bez sequenceru nebo s vypnutým ARP SYNC běží arp free-running jako dřív; změna tempa za běhu → okamžité přichycení na nový grid

---

## [1.2] — 2026-07-08

### Přidáno
- **Sidechain — kick pumpuje synth bus (KOS-42)** — `duck` GainNode v sérii za synth sběrnicí, obálka DEPTH + Attack/Hold/Release plánovaná sample-accurate v čase kroku (`Studio.duckAt(time)` volaný ze `scheduleStep` XR-09 pro kroky s kickem); UI skupina SIDECHAIN ve studio liště (DEPTH / ATT / HOLD / REL, depth 0 = vypnuto)

### Opraveno
- **Form-state restore prohlížeče** — slidery lišty (sidechain i mixer) se při bootu nastavují z JS stavu, takže navigace zpět nerozhodí hodnoty

---

## [1.1] — 2026-07-08

### Přidáno
- **Společný mixer (KOS-41)** — audio graf `synth bus` + `drums bus` → `master` → brick-wall limiter → destination; kanály SYNTH a DRUMS se sliderem a MUTE, MASTER fader; změny gainu s krátkou rampou proti lupancům

---

## [1.0] — 2026-07-08

### Přidáno
- **Bootstrap BORG STUDIO (KOS-40)** — merge samostatných projektů `borg-xs20` (v5.6) a `borg-xr09` do jednoho `index.html`:
  - CSS obou nástrojů scopované pod `#xs20-app` / `#xr09-app`, JS v IIFE modulech `XS20` a `XR09` s veřejným API
  - Vrstva `Studio`: jediný sdílený `AudioContext` pro oba enginy
  - Studio lišta: RUN/STOP (master clock je sequencer XR-09), BPM −/+ s hold-repeat, ARP SYNC toggle
  - Obousměrná synchronizace tempa: studio BPM ↔ tempo knob XR-09
  - ARP SYNC: arpeggiátor XS-20 běží v osminách studiového tempa (`arpRate = bpm/30`)
  - localStorage klíč presetů XS-20 přejmenován na `borgstudio_xs20_v1` (oddělení od standalone)
