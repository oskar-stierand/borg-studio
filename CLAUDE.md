# CLAUDE.md — Instrukce pro Claude Code

Tento soubor popisuje jak pracovat s projektem BORG STUDIO. Přečti ho vždy před jakoukoliv změnou kódu.

---

## Projekt

**BORG STUDIO** je single-file webové studio v `index.html`, které spojuje dva nástroje do jednoho: syntezátor **BORG XS-20** a drum machine **BORG XR-09**. Žádný build, žádné závislosti, žádný Node.js — vše je v jednom souboru.

Studio vzniklo v1.0 mechanickým sloučením sesterských projektů `../borg-xs20` a `../borg-xr09` (v době merge, červenec 2026). **Od té doby žije vlastním životem** — změny se dělají přímo v tomto `index.html`, zpětná synchronizace s původními repozitáři se nedělá. Původní projekty neměň.

Tasky jsou vedeny ve složce **`tasks/`** — jeden soubor na task, pojmenovaný `kos-{číslo}.md`. Číslování začíná na **kos-40** (kos-1 až 18 patří XS-20, kos-20 až 39 je rezerva XR-09; formát je Linear-importovatelný a Oskar tasky později hromadně nahraje — strukturu neměnit).
Před každou prací načti soubory se statusem `Todo` z `tasks/`.

---

## Architektura — tři vrstvy v jednom souboru

```
<style>
  /* BORG STUDIO — shell */        ← lišta, layout, sekce
  /* BORG XS-20 (scoped #xs20-app) */  ← veškeré CSS synťáku prefixované #xs20-app
  /* BORG XR-09 (scoped #xr09-app) */  ← veškeré CSS bicích prefixované #xr09-app
<body>
  <header id="studio-bar">         ← transport: RUN/STOP, BPM, ARP SYNC
  <div id="xs20-app">…</div>       ← kompletní UI syntezátoru
  <div id="xr09-app">…</div>       ← kompletní UI drum machine
<script>
  const Studio = (() => {…})();    ← sdílený AudioContext + master transport
  const XS20   = (() => {…})();    ← celý engine XS-20 v IIFE (vlastní S, initAudio…)
  const XR09   = (() => {…})();    ← celý engine XR-09 v IIFE (vlastní S, A, SEQ…)
  // BOOT: DOMContentLoaded → XS20.init(); XR09.init(); Studio.init();
```

### Pravidla izolace modulů
- Každý modul má **vlastní jmenný prostor** (IIFE). `S` uvnitř XS20 a `S` uvnitř XR09 jsou různé objekty — nikdy je nespojuj.
- **ID elementů jsou globální** (jeden dokument) — nová ID nesmí kolidovat napříč moduly. Studio lišta používá prefix `studio-`/`bpm-`.
- **CSS každého nástroje je scopované** wrapperem `#xs20-app` / `#xr09-app`. Nové selektory piš vždy scopované; globální jsou jen `:root`, `html` a shell studio lišty.
- Moduly spolu komunikují **výhradně přes veřejná API** (viz níže), nikdy ne přímým sahákem do vnitřního stavu druhého modulu.

### Veřejná API

| API | Účel |
|-----|------|
| `Studio.getCtx()` | Jediný sdílený `AudioContext` (lazy, s resume) — oba enginy ho používají místo vlastního |
| `Studio.bus('synth'\|'drums'\|'master')` | Mixer sběrnice; enginy se připojují do své sběrnice místo `ctx.destination` (graf: synth bus → duck → master ← drums bus, master → limiter → destination) |
| `Studio.duckAt(time)` | Sidechain: naplánuje A/H/R duck obálku na synth bus v daném audio čase; volá `scheduleStep` XR-09 pro kroky s kickem |
| `Studio.notifyTransport(bool)` | XR-09 hlásí start/stop → aktualizace studio lišty |
| `Studio.notifyTempo(bpm)` | XR-09 hlásí změnu tempa → studio BPM displej + ARP SYNC |
| `XS20.init()` / `XR09.init()` | Boot modulu (nahrazuje původní DOMContentLoaded) |
| `XS20.setArpRate(v)` / `getArpRate()` | ARP SYNC: studio nastavuje rychlost arpeggiátoru |
| `XR09.start()/stop()/isPlaying()` | Master transport ovládá sequencer |
| `XR09.setTempo(t)/getTempo()` | Master BPM (40–240) ↔ tempo bicích |

### Transport a synchronizace
- **Master clock je XR-09 sequencer** (lookahead scheduler nad Web Audio clockem). Studio RUN/STOP = `XR09.start()/stop()`.
- Tempo je obousměrné: studio BPM tlačítka → `XR09.setTempo()`; tempo knob v XR-09 → `Studio.notifyTempo()`.
- **ARP SYNC** (default zapnuto): arpeggiátor XS-20 běží v osminách studiového tempa (`arpRate = bpm/30`). Vypnutí vrací arp pod manuální RATE knob.
- Arp XS-20 běží na vlastní `setTimeout` smyčce — s master clockem sdílí jen tempo, ne fázi (fázový lock je budoucí task).

### Ostatní integrační detaily
- localStorage klíč presetů XS-20 je `borgstudio_xs20_v1` (záměrně jiný než standalone `ms20web_v3` — studio a standalone si presety nesdílí).
- Výstupy enginů jdou přes společný mixer (KOS-41): `S.limiter` XS-20 → synth bus, `A.dry`+`A.wet` XR-09 → drums bus; master má brick-wall limiter proti clippingu součtu.

---

## Zásady práce s kódem

### ✅ Vždy
- **Chirurgické změny** — měň jen to co je v tasku. Jeden task = jedna izolovaná změna.
- **Syntax check** po každé změně: `node -e "new Function(js)"` na JS blok
- **Záloha před změnou** — zkopíruj aktuální `index.html` do `versions/index-vX.html`
- **Changelog** — před mergem PR přidej do `CHANGELOG.md` sekci `## [X.Y] — YYYY-MM-DD` (podsekce Přidáno/Změněno/Opraveno)
- **Task update** — po dokončení tasku přepiš v `tasks/kos-XX.md` status na `Done (vX.Y, PR #N)`
- **Vizuální změny nejdřív ukázat** — lokálně předvést, commit až po Oskarově schválení

### ❌ Nikdy
- Nespouštěj více vizuálních přepisů najednou
- Neměň audio engine a UI zároveň
- Nepřepisuj celé funkce pokud stačí opravit 2–3 řádky
- Nesahej do `../borg-xs20` ani `../borg-xr09` — jsou to samostatné projekty

---

## Testování

Žádné automatické testy. Manuální checklist po každé změně (Chrome, `python3 -m http.server` nad složkou):

- [ ] JS syntax check projde bez chyb
- [ ] Studio se načte bez console errors
- [ ] Studio RUN/STOP spouští a zastavuje sequencer, LED a tlačítka v sync
- [ ] Změna BPM (studio i tempo knob XR-09) se propíše na obě strany + do arp rate při ARP SYNC
- [ ] XS-20: klávesy hrají, presety se načítají, MIDI funguje
- [ ] XR-09: kroky jdou zapínat, patterny hrají v tempu bez driftu
- [ ] Oba nástroje hrají současně bez artefaktů (sdílený AudioContext)

---

## Git workflow

```bash
# Před každým taskem
git checkout -b kos-XX-kratky-popis

# Po dokončení
git add index.html
git commit -m "KOS-XX: stručný popis co bylo změněno"
git push origin kos-XX-kratky-popis
# → otevřít Pull Request na GitHubu (gh pr create)
```

Branch naming: `kos-{číslo}-{slug}` (stejný formát jako Linear `gitBranchName`).

---

## Komunikace

Projekt je vyvíjen česky. Commit messages jsou anglicky (konvence).
