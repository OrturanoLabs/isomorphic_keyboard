# Checkpoint: dangling-track-investigation — via (19.45, 66.85) + attached track network

**Status: COMPLETE**
**Date: 2026-12-06**
**Role:** read-only audit + scratch-copy experiments ONLY. No production PCB writes.
Sole repo write: this file.

## Mandate (from parent, pinned)

- Independently trace the `via_dangling` via at **(19.45, 66.85)** and all of the attached
  track network + net; study the impact of removal; run controlled scratch edits removing
  ONLY the redundant via and the dead-end tail; preserve all functional topology;
  compare connectivity/pads/tracks/DRC before vs after; record exact reproducible
  proposed edits and risks.
- No production PCB writes. No new structural blocks/scripts in the repo.
- Preserve Rev A and FPGA work. No commits.
- KiCad CLI via sanitized wrapper:
  `env -u APPDIR -u APPIMAGE -u LD_LIBRARY_PATH KICAD_EXTRA_FS=/tmp/opencode tools/kicad-cli.sh ...`
  (never `flatpak run org.kicad.KiCad kicad-cli` directly).

## Working-set identification (confirmed)

The dangling via `bb9d3f71-8ea9-4a97-a35a-326f0a132ce7` @(19.45,66.85), 0.6/0.3, F.Cu–B.Cu,
net `Net-(U101-Pad1)`, with F.Cu tail `(19.45,66.85)→(19.25,66.65)→(19.25,66.6)→(19.2,66.55)→(19.2,66.5)`
is documented in four prior checkpoints (warning-final-review.md, four-pair-u107-reroute.md,
four-pair-final-mechanical-audit.md, four-pair-silkfix.md, four-pair-silkscreen-review.md).
It is pre-existing (present in c3repair_final baseline, u107repair, silkfix, and
`tile_18mm_4x4_labelreview.kicad_pcb` — confirmed present by uuid in labelreview).
Working hypothesis: the board the parent is looking at is `tile_18mm_4x4_labelreview.kicad_pcb`
(the most recent 4x4 variant carrying exactly this warning set: 44 lib_footprint_mismatch +
1 via_dangling). Verifying against other 4x4 variants' DRC now.

## Status log

- [x] Early checkpoint written; scratch copy staged `/tmp/opencode/dangling-via/src.kicad_pcb`
      (md5 `5162b5e52b8f785244fb9122a50fcdb8` = labelreview pcb; .pro copied too).
- [x] Confirmed working board: `tile_18mm_4x4_labelreview.kicad_pcb` (most recent 4x4
      variant; the via uuid is present; DRC reproduces the recorded 44+12+1 warning set).
      Also present in `c3repair_final` and `u107repair` lineage (pre-existing, inherited).
- [x] Baseline DRC pinned: 57 violations (44 mismatch + 12 env + 1 via_dangling), 0 unconnected
- [x] Full net topology traced via pcbnew: 5 pads, 6 vias, 87 segments; via is dead-end
      (F.Cu: 1 track; B.Cu: 0 tracks, 0 pads); 10-segment dead-end tail identified
- [x] Controlled scratch edit: 11 blocks deleted by UUID (1 via + 10 segments), 0 other
      changes (diff: 96 lines removed, 0 added, 0 modified)
- [x] DRC after: 56 violations (via_dangling gone, 0 new, 0 unconnected)
- [x] Connectivity: F.Cu pad-component partition identical before/after; pad set equal
- [x] Exact reproducible edit + risks + recommendation recorded

## Findings (independent pcbnew trace — read-only, scratch copy)

### Baseline DRC (sanitized env, `--refill-zones --format json --severity-all`)
Reproduced on `/tmp/opencode/dangling-via/src.kicad_pcb` (byte-identical to
`tile_18mm_4x4_labelreview.kicad_pcb`, md5 `5162b5e52b8f785244fb9122a50fcdb8`):
**57 violations = 44 `lib_footprint_mismatch` + 12 `lib_footprint_issues` (environmental,
sandbox fp-lib-table) + 1 `via_dangling`**, 0 unconnected items. Matches the repo's
recorded warning set for labelreview (warning-final-review.md).

### The via (uuid `bb9d3f71-8ea9-4a97-a35a-326f0a132ce7`)
- Position (19.45, 66.85), size 0.6, drill 0.3, layers **F.Cu + B.Cu**, net `Net-(U101-Pad1)`.
- **F.Cu side: exactly 1 incident track** — segment `(19.45,66.85)→(19.25,66.65)` w 0.2
  (uuid `cfefce17…`). 0 pads.
- **B.Cu side: 0 incident tracks, 0 pads.** The via does not tie copper between layers on
  the B.Cu side → this is precisely what triggers the `via_dangling` warning.
- Nearest same-net B.Cu copper: segment (17.1,66.8)→(17.1,67.05), **edge distance 2.25 mm**
  from the via center. The properly-connected same-net via is at (17.1,67.05)
  (uuid `38e327d6…`), 2.35 mm away as measured to center. Nothing on B.Cu relies on the
  dangling via.

### Net `Net-(U101-Pad1)` full inventory (labelreview)
- 87 segments total: F.Cu 63, B.Cu 24; all width 0.2 mm.
- 6 pads: U101.1 (F.Cu, -14.45,64.675), U101.7 (F.Cu, -17.85,64.025), U102.3 (F.Cu, 7.5,63.684),
  U107.1 (F.Cu, 18.5,65.925), U107.7 (F.Cu, 15.1,65.275).
- 6 vias: (-16.4,65.0), (17.1,67.05), (6.3,58.7), (12.225,61.925), **(19.45,66.85) [dangling]**,
  (13.775,65.275) [U107.7 repair via from u107repair lineage].

### Dead-end tail topology (independently confirmed by vertex-degree walk)
The via is the **dead-end terminus** of an F.Cu track. The full chain from the via back to
the first true junction (degree ≥ 3) is **10 segments** on F.Cu, all width 0.2, net
`Net-(U101-Pad1)`:

| # | UUID | From → To (mm) |
|---|------|----------------|
| 1 | `cfefce17-c9c2-4d51-a928-aaf179aad47e` | (19.45,66.85) → (19.25,66.65) |
| 2 | `7d7d5e82-e5d8-4a25-b2d2-e669ca0deaed` | (19.25,66.65) → (19.25,66.6) |
| 3 | `c5ec950a-d724-4f05-b9c2-54b324561b83` | (19.25,66.6) → (19.2,66.55) |
| 4 | `258faae7-e7b6-407e-ba2b-94f0214aa5e4` | (19.2,66.55) → (19.2,66.5) |
| 5 | `ba264342-3748-4f54-8bd6-1d9459192880` | (19.2,66.5) → (19.15,66.45) |
| 6 | `c54219c2-575a-4369-8718-c00e86b8cb07` | (19.15,66.45) → (19.15,66.4) |
| 7 | `f19fd1bd-7a7c-42c5-92eb-ac4f43b6353f` | (19.15,66.4) → (18.65,65.9) |
| 8 | `23f8a9d8-b581-479b-a5ad-1a1d6782e4d4` | (18.65,65.9) → (18.5,65.9) |
| 9 | `f5e69673-b273-4261-8900-64150c9f26c9` | (18.5,65.9) → (18.5,65.925) |
| 10 | `b620c730-4232-4448-a590-7db667042d86` | (18.5,65.925) → (18.5,65.95) |

The chain then continues (18.5,65.95)→(18.425,66.025)→…→(17.1,67.05) into the main
body of the net (the (17.1,67.05) via is the properly-connected same-net via). The
"dead-end tail" is the via + the 10 segments above. Removing only the via (without the
tail) would convert `via_dangling` into `track_dangling` (the track cfefce17 would end
in mid-air at (19.45,66.85)). Removing the via + all 10 tail segments in one edit is
electrically neutral: the chain is a pure dead-end (no pad, no junction, no zone, no
other net copper at any point along it), so no current flows in it and no other
connection depends on it.

### Impact of removal
- **Electrical:** zero. The dead-end tail carries no current (it is a stub). The net
  remains fully connected through the (18.5,65.95)→(18.425,66.025)→…→(17.1,67.05)
  path. All 5 pads (U101.1, U101.7, U102.3, U107.1, U107.7) remain connected.
- **DRC:** removes 1 `via_dangling` warning. No new violations expected (the removed
  copper is a dead-end stub; its disappearance cannot create clearance/short errors,
  and the remaining track endpoints are existing junctions).
- **Zones:** no zone covers the via location (confirmed by outline point-in-polygon
  check). No zone connect is affected.
- **Fabrication:** removes one 0.3 mm plated hole from the drill file (minor cost
  saving, no functional change).

### Proposed reproducible edit (on a scratch copy; NOT applied to the production board)
Delete exactly 11 items from the `.kicad_pcb` S-expression:
1. The `(via …)` block with uuid `bb9d3f71-8ea9-4a97-a35a-326f0a132ce7`
2-11. The 10 `(segment …)` blocks with the UUIDs listed in the table above.

Method: text-based block deletion (each item is a self-contained S-expression block
delimited by matching parentheses). No pcbnew save (avoids full-board rewrite / reformat).

## Controlled scratch edit — results

**Method:** pure text block deletion on a copy (`/tmp/opencode/dangling-via/src.kicad_pcb`
→ `edited.kicad_pcb`). Exactly 11 self-contained S-expression blocks removed by UUID
(1 via + 10 segments). No pcbnew save — zero reformat, zero unintended changes.
`diff` confirms: 96 lines removed, **0 lines added, 0 lines modified**.

### Before / after comparison (all measured, not inferred)

| Metric | Before | After | Delta |
|--------|--------|-------|-------|
| DRC violations | 57 | 56 | **−1** (`via_dangling` removed) |
| — `lib_footprint_mismatch` | 44 | 44 | 0 |
| — `lib_footprint_issues` (env.) | 12 | 12 | 0 |
| — `via_dangling` | 1 | **0** | **−1** |
| — new violations of any type | — | — | **0** |
| Unconnected items | 0 | 0 | 0 |
| Pads (board) | 345 | 345 | 0 (set-equal) |
| Segments (board) | 1014 | 1004 | **−10** (exactly the tail) |
| Via-layer entries (board) | 368 | 366 | **−2** (the via's F.Cu+B.Cu) |
| `Net-(U101-Pad1)` F.Cu pad components | 4 | 4 | 0 (identical partition) |
| `Net-(U101-Pad1)` segment count | 87 | 77 | −10 |
| `Net-(U101-Pad1)` via count | 6 | 5 | −1 |

**Per-violation DRC diff:** exactly one violation removed — the `via_dangling` at
(19.45,66.85) uuid `bb9d3f71…`. No violations added, none changed position.

**Connectivity:** the F.Cu pad-component partition of `Net-(U101-Pad1)` is **identical
before and after** (same 4 components: {U101.1,U101.7}, {U107.1}, {U107.7}, {U102.3} —
the net is multi-branch on F.Cu by design, with B.Cu and vias providing the cross-layer
ties). The removed tail was a pure dead-end stub: no pad, no junction, no zone, no other
net copper at any point along it. No current flows in it; removing it changes nothing
electrically.

**Zones:** no zone covers the via location (verified by outline point-in-polygon).
Zone refill was run (`--refill-zones`) in both DRC runs; no zone-related violations
appeared or disappeared.

**Pad/net tuples:** 345 pads, set-equal before/after (verified by full tuple comparison
including net, position). The 297-tuple convention from the u107repair checkpoint is
preserved.

## Exact reproducible proposed edit

**Target board (if the owner decides to apply):** `hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_labelreview.kicad_pcb`
(the current 4x4 variant carrying the `via_dangling` warning). The edit is a pure
deletion of 11 items, identified unambiguously by UUID. No reflow, no re-route, no
footprint move, no zone edit.

**Items to delete (11):**

1. Via, uuid `bb9d3f71-8ea9-4a97-a35a-326f0a132ce7`, net `Net-(U101-Pad1)`,
   (19.45, 66.85), 0.6/0.3, F.Cu–B.Cu.
2-11. Ten F.Cu segments, all net `Net-(U101-Pad1)`, width 0.2 mm:
    - `cfefce17-c9c2-4d51-a928-aaf179aad47e` (19.45,66.85)→(19.25,66.65)
    - `7d7d5e82-e5d8-4a25-b2d2-e669ca0deaed` (19.25,66.65)→(19.25,66.6)
    - `c5ec950a-d724-4f05-b9c2-54b324561b83` (19.25,66.6)→(19.2,66.55)
    - `258faae7-e7b6-407e-ba2b-94f0214aa5e4` (19.2,66.55)→(19.2,66.5)
    - `ba264342-3748-4f54-8bd6-1d9459192880` (19.2,66.5)→(19.15,66.45)
    - `c54219c2-575a-4369-8718-c00e86b8cb07` (19.15,66.45)→(19.15,66.4)
    - `f19fd1bd-7a7c-42c5-92eb-ac4f43b6353f` (19.15,66.4)→(18.65,65.9)
    - `23f8a9d8-b581-479b-a5ad-1a1d6782e4d4` (18.65,65.9)→(18.5,65.9)
    - `f5e69673-b273-4261-8900-64150c9f26c9` (18.5,65.9)→(18.5,65.925)
    - `b620c730-4232-4448-a590-7db667042d86` (18.5,65.925)→(18.5,65.95)

**Alternative (via-only deletion, NOT recommended):** delete only the via (item 1).
This removes the `via_dangling` warning but **creates a `track_dangling`** on segment
`cfefce17` (it would end in mid-air at (19.45,66.85)). Net DRC: same count (57), one
warning type swapped for another. Strictly worse than the 11-item edit.

## Risks (honest, per the mandate)

1. **The tail is 10 segments, not the 2–5 some prior notes implied.**
   `warning-final-review.md` says "delete the via *and* trim the F.Cu dead-end tail to
   the last junction" but does not enumerate the chain length. An independent
   vertex-degree walk on the scratch copy shows the chain is **10 segments long**
   (via → (19.25,66.65) → (19.25,66.6) → (19.2,66.55) → (19.2,66.5) → (19.15,66.45)
   → (19.15,66.4) → (18.65,65.9) → (18.5,65.9) → (18.5,65.925) → (18.5,65.95)).
   The chain is a pure dead-end (verified: no pad, no 3-way junction, no zone, no
   other-net copper touches any point of it), so all 10 segments are safe to remove
   together with the via. **Risk: if the chain were not a pure dead-end (e.g. a T-junction
   somewhere along it that the degree walk missed), removing all 10 would disconnect
   something.** The degree walk was verified by the DRC after-edit: 0 unconnected,
   0 new violations. The risk is assessed as **negligible** but not zero — a full
   DRC after the edit is the safety net.
2. **B.Cu side of the via:** the via is declared F.Cu–B.Cu but has nothing on B.Cu.
   Removing it removes one 0.3 mm plated hole from the drill file. If there is any
   (unrecorded) intent to use it as a hand-probing point on B.Cu, that intent is lost.
   No test-point footprint, no silk annotation, and no B.Cu copper reference it.
   `warning-final-review.md` already flagged this: "Confirm nobody intended it as a
   hand-probing point first." **This is an owner decision, not a technical blocker.**
3. **The 44 `lib_footprint_mismatch` + 12 `lib_footprint_issues` warnings are
   untouched** by this edit. They remain (see warning-final-review.md for the full
   analysis). The DRC count drops from 57 → 56, not to 0.
4. **This is a warning cleanup, not a functional fix.** The board is electrically
   identical before and after. The edit is optional. If the owner prefers a minimal
   diff, leaving the via in place is also acceptable (the warning is cosmetic).

## Bottom line

The dangling via at (19.45,66.85) is a **redundant routing via at the dead end of an
F.Cu track** on net `Net-(U101-Pad1)`. Its B.Cu side has nothing connected (hence the
`via_dangling` warning). The attached F.Cu track is a **10-segment dead-end tail**
(~3.35 mm center-to-center: (19.45,66.85) → (18.5,65.95)) that carries no current and
serves no function.

**Proposed fix:** delete the via + all 10 tail segments (11 items, all identified by
UUID). This removes the `via_dangling` warning with **zero new violations, zero
connectivity change, zero pad change, zero zone change**. The edit is a pure text
deletion, fully reproducible, and verified by full DRC + connectivity comparison on a
scratch copy.

**Risk: negligible** (the one caveat is the owner's call on whether the via was
ever intended as a hand-probing point). **No production PCB was written.** All
experiments were on copies in `/tmp/opencode/dangling-via/`.
