# KOS-44: Sync XS-20 v5.7 (KOS-19) — cable physics + keyboard guard

**Status:** Done (v1.4, PR #1)

## Verified (Chrome, localhost)

- JS syntax check OK; all 5 upstream values ported, old values gone (0.955/1600/3 iterations)
- The studio loads without console errors, `window.isCableDrag()` exists and returns `false` when idle
- Patch cables render and settle correctly (FUGA 1497, FILTER + PITCH cables)

## Description

The studio was born from a merge at XS-20 v5.6 (2026-07-02). Upstream `../borg-xs20` has since received v5.7 (KOS-19, 2026-07-09) — the only change since the merge. Port 1:1 into the studio (upstream diff `0819076..812f0c2`):

- [ ] Patch cable physics: damping 0.955 → 0.98, gravity 1600 → 3200 px/s², constraint solver 3 → 4 iterations (the cable has inertia, swings once and doesn't stretch like a rubber band)
- [ ] `window.isCableDrag()` in `initPatchbay` + a guard in `setupKey` — dragging a cable across the keyboard no longer triggers notes (the global is consistent with the existing `window.syncPatchCables`; both are used only inside the XS20 IIFE)

## Out of scope

- Anything else from the upstream history — v5.6 and older is already in the studio (verified: changelog + merge git data)
- Back-synchronization studio → borg-xs20 (not done, per CLAUDE.md)
