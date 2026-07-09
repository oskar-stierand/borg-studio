# KOS-45: Konzole — mixer + sidechain z lišty do pultu mezi nástroji

**Status:** Done (v1.5, PR #2)

## Popis

Mix a sidechain jsou dnes titěrné horizontální slidery ve sticky liště. Přesunout je do nové „hardware" sekce **BORG CX-4 CONSOLE** mezi XS-20 a XR-09 (třetí jednotka studia, BORG paleta — tmavá + oranžová, žádný Ableton skin). Funkčně 1:1 s dneškem, mění se jen UI. Vizuální předloha rozložení: Ableton Compressor (knoby s hodnotami, tmavý displej s křivkou).

- [ ] Lišta zeštíhlí na transport: RUN/STOP, BPM, ARP SYNC
- [ ] Nová sekce `#console` mezi nástroji: vlevo MIXER, vpravo SIDECHAIN
- [ ] MIXER: vertikální fadery SYNTH / DRUMS / MASTER (stejná ID `mix-*`, `mute-*` → JS beze změny), MUTE tlačítka, prázdné meter wells (naplní KOS-46)
- [ ] SIDECHAIN: knoby DEPTH / ATT / HOLD / REL s číselnými hodnotami (% / ms) místo sliderů, tmavý displej s živě překreslovanou duck obálkou (attack → hold → release lichoběžník), slot pro GR metr (naplní KOS-46)
- [ ] Knoby jsou nové ve vrstvě Studio (izolace modulů — knoby XS-20/XR-09 jsou uvnitř jejich IIFE), drag vertikálně, hodnoty z JS stavu při bootu
- [ ] CSS scopované pod `#console` ve studio shell bloku

## Ověřeno (Chrome, localhost)

- JS syntax check OK; stará ID (`sc-*` slidery, `#studio-sc`, `#studio-mixer`) odstraněna, všechna nová ID přítomna
- Studio se načte bez console errors, pult se vykresluje mezi nástroji, lišta jen transport
- Knoby: drag mění hodnotu a živě překresluje obálku (DEPTH 50→80→50 % ověřeno pointer eventy)
- MUTE: gain rampou na 0 a zpět; fadery jedou přes nezměněný `applyMix`
- Sidechain s novými knoby duckuje (AnalyserNode na duck výstupu: dip přesně 1−depth)

## Poznatek z testování (pro KOS-46)

Aktuální Chrome tiše zahazuje AudioParam automation eventy naplánované v první ~1 s po vzniku AudioContextu a `param.value` spolehlivě nereflektuje běžící automation. Reálný dopad na sidechain: nanejvýš první kick první session (context vzniká až user gestem). Důsledek pro KOS-46: **GR metr číst z AnalyserNode (signál), ne z `duck.gain.value`.**

## Mimo rozsah

- Metering (VU, GR, LIMIT LED) — KOS-46
- Jakékoli změny audio grafu či chování (`Studio.duckAt`, `applyMix` beze změny)
