# KOS-43: Fázový lock arpu na master clock

**Status:** Done (v1.3)

## Popis

ARP SYNC zatím sdílel s master clockem jen tempo (`arpRate = bpm/30`), ne fázi — arp startoval v okamžiku stisku klávesy, takže vůči bicím hrál s náhodným offsetem. Při zapnutém ARP SYNC a běžícím sequenceru se teď kroky arpu přichytávají na osminový grid XR-09.

- [x] XR-09: veřejné API `nextEighth(t)` — čas nejbližší osminové doby gridu ≥ t (sudé 16tiny; swing posouvá jen liché kroky, osminový grid je rovný), `null` když sequencer neběží
- [x] XS-20: veřejné API `setArpQuantizer(fn)` — arp smyčka s aktivním kvantizérem přichytává start i každý další krok na grid (dotaz od půlky kroku zpět → žádná doba se nepřeskočí ani nezdvojí); bez kvantizéru (nebo `null` z něj) běží free-running jako dosud
- [x] Studio: `applyArpSync()` zapíná kvantizér (`t => XR09.nextEighth(t)`) spolu s ARP SYNC, při vypnutí ho ruší
- [x] Chování na hranách: arp bez sequenceru startuje okamžitě; start sequenceru za běhu arpu → arp se přichytí od dalšího kroku; stop sequenceru → arp pokračuje free-running; změna tempa za běhu → přichycení na nový grid

## Ověřeno (Chrome, localhost, instrumentace přes obalený `nextEighth`)

- Načtení bez console errors, `XR09.nextEighth` při zastaveném sequenceru vrací `null`
- RUN + arp ON/HOLD + klávesa: 83 kvantizovaných kroků přesně po 0.25 s (osminy @ 120 BPM), odchylka od gridu 0
- `setTempo(150)` za běhu: kroky ihned po 0.2 s, `arpRate` 5 — lock drží po změně tempa
- Stop sequenceru: kvantizér vrací `null`, arp běží dál free-running bez chyb
- Restart sequenceru: arp se znovu přichytil, max odchylka od gridu ~7e-14 s
- Matematika `nextEighth` ověřena i simulací v node (hranice přesně na doběm, float epsilon, záporné k)

## Mimo rozsah

- Sample-accurate spouštění not arpu (noteOn zůstává JS-timed s jitterem pár ms — přepis voice enginu je jiný task)
- Vizuální reflexe RATE knobu při ARP SYNC (samostatný kandidát z kos-40)
