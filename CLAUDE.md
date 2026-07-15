# CLAUDE.md — Instructions for Claude Code

This file describes how to work on the BORG STUDIO project. Always read it before making any code change.

---

## Project

**BORG STUDIO** is a single-file web studio in `index.html` that combines two instruments into one: the **BORG XS-20** synthesizer and the **BORG XR-09** drum machine. No build, no dependencies, no Node.js — everything lives in one file.

The studio was born in v1.0 as a mechanical merge of the sister projects `../borg-xs20` and `../borg-xr09` (as of the merge, July 2026). **It has lived its own life since then** — changes are made directly in this `index.html`, with no back-synchronization to the original repositories. Do not modify the original projects.

Tasks are tracked in the **`tasks/`** folder — one file per task, named `kos-{number}.md`. Numbering starts at **kos-40** (kos-1 through 18 belong to XS-20, kos-20 through 39 are reserved for XR-09; the format is Linear-importable and Oskar will bulk-upload the tasks later — do not change the structure).
Before starting any work, read the files with status `Todo` in `tasks/`.

---

## Architecture — three layers in one file

```
<style>
  /* BORG STUDIO — shell */        ← bar, layout, sections
  /* BORG XS-20 (scoped #xs20-app) */  ← all synth CSS prefixed with #xs20-app
  /* BORG XR-09 (scoped #xr09-app) */  ← all drum CSS prefixed with #xr09-app
<body>
  <header id="studio-bar">         ← transport: RUN/STOP, BPM, ARP SYNC
  <div id="xs20-app">…</div>       ← complete synthesizer UI
  <div id="xr09-app">…</div>       ← complete drum machine UI
<script>
  const Studio = (() => {…})();    ← shared AudioContext + master transport
  const XS20   = (() => {…})();    ← the whole XS-20 engine in an IIFE (own S, initAudio…)
  const XR09   = (() => {…})();    ← the whole XR-09 engine in an IIFE (own S, A, SEQ…)
  // BOOT: DOMContentLoaded → XS20.init(); XR09.init(); Studio.init();
```

### Module isolation rules
- Each module has **its own namespace** (IIFE). `S` inside XS20 and `S` inside XR09 are different objects — never merge them.
- **Element IDs are global** (one document) — new IDs must not collide across modules. The studio bar uses the `studio-`/`bpm-` prefix.
- **Each instrument's CSS is scoped** by the `#xs20-app` / `#xr09-app` wrapper. Always write new selectors scoped; only `:root`, `html`, and the studio bar shell are global.
- Modules communicate **exclusively through public APIs** (see below), never by reaching directly into the other module's internal state.

### Public APIs

| API | Purpose |
|-----|---------|
| `Studio.getCtx()` | The single shared `AudioContext` (lazy, with resume) — both engines use it instead of their own |
| `Studio.bus('synth'\|'drums'\|'master')` | Mixer buses; the engines connect to their bus instead of `ctx.destination` (graph: synth bus → duck → master ← drums bus, master → limiter → destination) |
| `Studio.duckAt(time)` | Sidechain: schedules an A/H/R duck envelope on the synth bus at the given audio time; called by the XR-09 `scheduleStep` for steps with a kick |
| `Studio.notifyTransport(bool)` | XR-09 reports start/stop → studio bar update |
| `Studio.notifyTempo(bpm)` | XR-09 reports a tempo change → studio BPM display + ARP SYNC |
| `XS20.init()` / `XR09.init()` | Module boot (replaces the original DOMContentLoaded) |
| `XS20.setArpRate(v)` / `getArpRate()` | ARP SYNC: the studio sets the arpeggiator rate |
| `XR09.start()/stop()/isPlaying()` | The master transport drives the sequencer |
| `XR09.setTempo(t)/getTempo()` | Master BPM (40–240) ↔ drum tempo |

### Transport and synchronization
- **The master clock is the XR-09 sequencer** (lookahead scheduler on top of the Web Audio clock). Studio RUN/STOP = `XR09.start()/stop()`.
- Tempo is bidirectional: studio BPM buttons → `XR09.setTempo()`; the XR-09 tempo knob → `Studio.notifyTempo()`.
- **ARP SYNC** (on by default): the XS-20 arpeggiator runs in eighth notes of the studio tempo (`arpRate = bpm/30`). Turning it off returns the arp to the manual RATE knob.
- The XS-20 arp runs on its own `setTimeout` loop — it shares only the tempo with the master clock, not the phase (phase lock is KOS-43).

### Other integration details
- The XS-20 presets localStorage key is `borgstudio_xs20_v1` (deliberately different from the standalone `ms20web_v3` — the studio and the standalone don't share presets).
- Engine outputs go through the shared mixer (KOS-41): XS-20 `S.limiter` → synth bus, XR-09 `A.dry`+`A.wet` → drums bus; the master has a brick-wall limiter against sum clipping.

---

## Working rules

### ✅ Always
- **Surgical changes** — only change what the task asks for. One task = one isolated change.
- **Syntax check** after every change: `node -e "new Function(js)"` on the JS block
- **Backup before changing** — copy the current `index.html` to `versions/index-vX.html`
- **Changelog** — before merging a PR, add a `## [X.Y] — YYYY-MM-DD` section to `CHANGELOG.md` (Added/Changed/Fixed subsections)
- **Task update** — after finishing a task, set the status in `tasks/kos-XX.md` to `Done (vX.Y, PR #N)`
- **Show visual changes first** — demo locally, commit only after Oskar approves

### ❌ Never
- Don't run multiple visual rewrites at once
- Don't change the audio engine and the UI at the same time
- Don't rewrite whole functions when fixing 2–3 lines is enough
- Don't touch `../borg-xs20` or `../borg-xr09` — they are separate projects

---

## Testing

No automated tests. Manual checklist after every change (Chrome, `python3 -m http.server` over the folder):

- [ ] JS syntax check passes without errors
- [ ] The studio loads without console errors
- [ ] Studio RUN/STOP starts and stops the sequencer, LED and buttons in sync
- [ ] A BPM change (studio bar and the XR-09 tempo knob) propagates both ways + into the arp rate when ARP SYNC is on
- [ ] XS-20: keys play, presets load, MIDI works
- [ ] XR-09: steps can be toggled, patterns play in tempo without drift
- [ ] Both instruments play simultaneously without artifacts (shared AudioContext)

---

## Git workflow

```bash
# Before each task
git checkout -b kos-XX-short-slug

# After finishing
git add index.html
git commit -m "KOS-XX: brief description of what changed"
git push origin kos-XX-short-slug
# → open a Pull Request on GitHub (gh pr create)
```

Branch naming: `kos-{number}-{slug}` (same format as Linear `gitBranchName`).

---

## Language policy

Development communication with Oskar is in **Czech**. Everything in the public repo is in **English**: README, CHANGELOG, CLAUDE.md, task files in `tasks/`, code comments, and commit messages.
