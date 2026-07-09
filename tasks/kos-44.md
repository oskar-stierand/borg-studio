# KOS-44: Sync XS-20 v5.7 (KOS-19) — fyzika kabelů + guard klaviatury

**Status:** Done (v1.4, PR #1)

## Ověřeno (Chrome, localhost)

- JS syntax check OK; všech 5 upstream hodnot portováno, staré hodnoty pryč (0.955/1600/3 iterace)
- Studio se načte bez console errors, `window.isCableDrag()` existuje a v klidu vrací `false`
- Patch kabely se vykreslují a usazují korektně (FUGA 1497, kabely FILTER + PITCH)

## Popis

Studio vzniklo merge na stavu XS-20 v5.6 (2026-07-02). Upstream `../borg-xs20` mezitím dostal v5.7 (KOS-19, 2026-07-09) — jediná změna od merge. Port 1:1 do studia (upstream diff `0819076..812f0c2`):

- [ ] Fyzika patch kabelů: tlumení 0.955 → 0.98, gravitace 1600 → 3200 px/s², constraint solver 3 → 4 iterace (kabel má setrvačnost, zhoupne se a neprotahuje se jako guma)
- [ ] `window.isCableDrag()` v `initPatchbay` + guard v `setupKey` — tažení kabelu přes klaviaturu už nespouští noty (globál konzistentní se stávajícím `window.syncPatchCables`; oba se používají jen uvnitř XS20 IIFE)

## Mimo rozsah

- Cokoli dalšího z upstream historie — v5.6 a starší už ve studiu je (ověřeno: changelog + git data merge)
- Zpětná synchronizace studio → borg-xs20 (dle CLAUDE.md se nedělá)
