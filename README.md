# BORG STUDIO

Single-file webové studio spojující dva nástroje řady BORG do jednoho ultimátního nástroje:

- **BORG XS-20** — semi-modulární syntezátor (VCO → VCF → VCA, patchbay, arpeggiátor, efekty, MIDI)
- **BORG XR-09** — Rhythm Composer, plně syntetizovaná drum machine ve stylu TR-909

Vše v jediném `index.html` — žádný build, žádné závislosti, čisté Web Audio API.

## Spuštění

```bash
python3 -m http.server 8409
# → http://localhost:8409
```

(Nebo prostě otevři `index.html` v Chromu.)

## Co studio přidává

- **Sdílený AudioContext** — oba nástroje hrají v jednom audio grafu
- **Master transport** — jeden RUN/STOP a BPM pro celé studio (master clock je sequencer XR-09)
- **ARP SYNC s fázovým lockem** — arpeggiátor XS-20 běží v osminách studiového tempa a při běžícím sequenceru se přichytává na jeho osminový grid; tempo lze měnit ze studio lišty i z tempo knobu XR-09, vždy zůstává v sync
- **CX-4 mixážní pult** — samostatná jednotka mezi nástroji: vertikální fadery SYNTH / DRUMS / MASTER s MUTE, VU metry s barevnými zónami (zelená → oranžová → červená), brick-wall limiter s LIMIT LED proti clippingu součtu
- **Sidechain** — každý kick XR-09 stlačí synth sběrnici (klasický ducking); knoby DEPTH / ATT / HOLD / REL, displej s duck obálkou a GR metr; obálka plánovaná sample-accurate z clocku sequenceru

## Historie

Studio v1.0 vzniklo sloučením samostatných projektů `borg-xs20` a `borg-xr09` (07/2026). Od v1.0 se vyvíjí nezávisle — viz `CHANGELOG.md` pro historii verzí, `CLAUDE.md` pro architekturu a konvence, `tasks/` pro plán práce (kos-40+).
