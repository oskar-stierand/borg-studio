# KOS-46: Metering — VU kanálů, GR metr sidechainu, LIMIT LED

**Status:** Done (v1.6, PR #3)

## Popis

Naplnit meter wells z KOS-45 živými daty:

- [x] `AnalyserNode` odbočky na sběrnicích `synth`, `drums` (post-fader) a `master` (post-fader, **pre-limiter** — za brick-wallem by červená nikdy nenastala)
- [x] VU sloupce s barevnými zónami: zelená do 80 %, oranžová 80–90, červená 90 %+ (gradient odkrývaný shutterem, LED segmentace, peak s pozvolným dopadem ×0.86/frame)
- [x] GR metr sidechainu: oranžový sloupec odshora = aktuální útlum ducku. **Ne z `duck.gain.value`** (Chrome quirk, viz kos-45) — obálka se počítá deterministicky v JS z času posledního `duckAt` + sc parametrů
- [x] LIMIT LED u masteru: svítí, když `limiter.reduction` < −1 dB
- [x] Jedna `requestAnimationFrame` smyčka, startuje s prvním `ensureBuses()`

## Ověřeno (Chrome, localhost)

- JS syntax check OK, studio se načte bez console errors
- Datová vrstva měřená přímo při House patternu: drums peak 1.14 (červená zóna), master 0.97 pre-limiter, `limiter.reduction` −1.46 dB (LED podmínka splněna), synth 0 při tichu
- GR obálka ověřena v node: 1 → 0.75 (půlka attacku) → 0.5 (hold) → 0.75 (půlka release) → 1
- Pozn.: rAF smyčka jde ověřit jen ve viditelném tabu (Chrome ji na pozadí zastavuje) — animaci vizuálně schválil Oskar na localhost

## Mimo rozsah

- Peak-hold markery, číselné dB stupnice
- Změny audio chování (analysery jsou jen odbočky pro čtení)
