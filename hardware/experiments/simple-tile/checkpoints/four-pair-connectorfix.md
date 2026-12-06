# Checkpoint: four-pair-connectorfix (sole writer, new variant)

Status: COMPLETE (2026-12-05 UTC) — correction variant delivered; no SI/hardware
signoff claimed (drawing/file-level only).
Writer: subagent (sole writer of this variant)
Parent session: continue PCB work; new variant only.

## Scope (as delegated)

Correction variant derived from
`hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_u107repair.kicad_pcb` + `.kicad_pro`
(originals PRESERVED untouched; verified byte-identical copies made as
`tile_18mm_4x4_connectorfix.kicad_pcb` + matching `.kicad_pro` at start,
md5 367dcc9e... (pcb) / 166fae4a... (pro) for both source and copy).

Own ONLY:
- WRITE: `hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_connectorfix.kicad_pcb`
  + `tile_18mm_4x4_connectorfix.kicad_pro` (+ .kicad_prl if generated)
- WRITE: this checkpoint file.

Tasks:
1. J103 courtyard: replace the cropped geometry with an accurate FULL real
   body + 0.25 mm margin courtyard, INCLUDING the body overhang beyond the
   board edge. Do NOT blindly shrink to suppress DRC. Audit J101/J102/J104
   actual overhang and their courtyards the same way.
2. If fully-correct courtyards conflict (J103 vs J109 expected), do NOT waive:
   evaluate moving the existing J109 vertical pair (J109 on logic board +
   its mating J113 on key board, moved consistently on BOTH boards) within
   switch-pin clearance. Key lattice and board outline stay FIXED. Verify
   pin XY mapping after any move (J113->J109, J114->J110, J115->J111,
   J116->J112 mates; assembly dx=-11.24, dy=+57.83) and the W (mating) conditions.
3. J103/J104 male header drill 1.0 -> 1.1 finished nominal, ONLY after
   verifying the true manufacturer drawing / selected part and min annular
   ring >= fab rule. Consider J113-J116 likewise if same 0.64 mm pins and
   footprint clearances allow.
4. Socket drill 1.0 vs 1.02 nominal: do NOT assume compliant without
   supplier data; report only.
5. Preserve: 2 layers, 4 GND zones, net tuples, correct fills, zero opens,
   all other trace rules. No new parts / structural blocks / scripts.
   No fab, no commit, no purchase. This is a correction, not an SI/hardware
   signoff claim.

DRC gate: full DRC on both before and after states, sanitized invocation
`env -u APPDIR -u APPIMAGE -u LD_LIBRARY_PATH KICAD_EXTRA_FS=/tmp/opencode
tools/kicad-cli.sh ...` (no popup). Report independent before/after DRC and
actual physical dimensions.

## Progress log

- 2026-12-05: Copied source -> `tile_18mm_4x4_connectorfix.kicad_pcb`/`.pro`
  (byte-identical, originals preserved). Checkpoint created (this early update).
- 2026-12-05: **Baseline (before) DRC** on `tile_18mm_4x4_u107repair.kicad_pcb`
  with the sanitized invocation (`env -u APPDIR -u APPIMAGE -u LD_LIBRARY_PATH
  KICAD_EXTRA_FS=/tmp/opencode tools/kicad-cli.sh pcb drc --output
  /tmp/opencode/drc_before_connectorfix.rpt ...`): **176 violations, 0
  unconnected** = 1 error (courtyards_overlap J103 @12.32,90.61 vs J109
  @15.84,83.77) + 175 warnings. Matches the audit's independent run.
- 2026-12-05: Board geometry parsed (ad-hoc Python in `/tmp/opencode/connfix/`,
  nothing added to the project tree) and compared against the installed stock
  KiCad footprints. Established (local footprint coords, board transform
  `bx = ax + px*cos(th) + py*sin(th)`, `by = ay - px*sin(th) + py*cos(th)`):

  Full stock (uncropped) envelopes and the board copies:

  | fp | lib | body (F.Fab) local | pins/leads to | stock crtyd | board-copy crtyd (cropped) |
  |---|---|---|---|---|---|
  | J103 hdr 1x08 H | PinHeader_1x08_P2.54mm_Horizontal | x[1.50..4.04] y[-1.27..19.05] | x=10.04 (pins), leads x[-0.32..1.5] | x[-1.77..10.54] y[-1.77..19.55] | x[-1.77..2.00] y[-1.77..19.55] |
  | J104 hdr 1x06 H | PinHeader_1x06_P2.54mm_Horizontal | x[1.50..4.04] y[-1.27..13.97] | x=10.04 | x[-1.77..10.54] y[-1.75..14.47] | x[-1.77..2.00] y[-1.77..14.47] |
  | J101 sock 1x06 H | PinSocket_1x06_P2.54mm_Horizontal | x[-10.03..-1.52] y[-1.27..13.97] (mouth at -10.03) | leads x[-1.52..0] | x[-10.55..1.75] y[-1.75..14.50] | x[-2.00..1.75] y[-1.80..14.45] |
  | J102 sock 1x08 H | PinSocket_1x08_P2.54mm_Horizontal | x[-10.03..-1.52] y[-1.27..19.05] | leads x[-1.52..0] | x[-10.55..1.75] y[-1.75..19.55] | x[-2.00..1.75] y[-1.80..19.55] |

  True-material bbox (fab body+pins/leads U pads 1.7mm sq) and the resulting
  **body+0.25 mm** courtyard to install (local):
  - J103: mat x[-0.85..10.04] y[-1.27..19.05] -> crtyd **x[-1.10..10.29] y[-1.52..19.30]**
  - J104: mat x[-0.85..10.04] y[-1.27..13.97] -> crtyd **x[-1.10..10.29] y[-1.52..14.22]**
  - J102: mat x[-10.03..0.85] y[-1.27..19.05] -> crtyd **x[-10.28..1.10] y[-1.52..19.30]**
  - J101: mat x[-10.03..0.85] y[-1.27..13.97] -> crtyd **x[-10.28..1.10] y[-1.52..14.22]**

  Overhang vs board edges (board coords; logic board rect x[-25.37..39.63]
  y[54.23..93.23]):
  - J103 (12.32, 90.61, rot -90): body board x[-6.73..13.59] y[92.11..94.65];
    insulator overhangs south edge y=93.23 by **1.42 mm**; mating pins to
    board y=100.65 (6.0 mm stick-out, all beyond the edge).
  - J104 (36.9, 70.335, rot 0): body board x[38.40..40.94]; overhangs east
    edge x=39.63 by **1.31 mm**; pins to board x=46.94.
  - J101 (-22.64, 70.37, rot 0): body board x[-32.67..-24.16]; mouth reaches
    **7.30 mm** past west edge x=-25.37.
  - J102 (21.5, 56.85, rot -90): body board y[46.82..55.33]; mouth reaches
    **7.41 mm** past north edge y=54.23.

  Facing-edge math for the DRC error (x axis): J103 body end board x=13.59;
  body+0.25 -> 13.84. J109 (unchanged stock 0.5-margin courtyard) edge
  board x=14.07. **Gap 0.23 mm -> corrected courtyards do NOT overlap**
  (0.98 real body-body gap = 0.25 + 0.23 + 0.5). So under the specified
  "real body + 0.25 mm margin" rule no J109/J113 move is required; the
  0.02 mm overlap was stock-0.5-margin-on-both-sides artifact. Will verify
  by DRC after the edit; if any conflict remains, J109/J113 pair move is the
  fallback (with pin XY mapping + W conditions verified).
- 2026-12-05: **Manufacturer drawing verification** (Würth PDFs, drawing revs):
  - RA male header **61300811021** (J103/J104 source part; J104 is the
    cut-down/trimmed variant, see two-layer-part-fit.md) — drawing rev
    ATo 001.002 (2020-05-27): pin 0.64±0.15 sq, pitch 2.54±0.05, insulator
    2.54±0.15 thick, stick-out 6.0±0.2, tail 3.0±0.2, contact offset 1.5±0.2,
    row length (n-1)*2.54+2.54. "Recommended Hole Pattern": **Ø 1.1 ±0.20**
    (verified visually from the rendered drawing, `/tmp/opencode/connfix/
    ws_61300811021.pdf`, crops hdr-1*.png).
  - Vertical male header **61300411121** (J113–J116; /tmp/wurth_pin_1x4.pdf):
    same 0.64±0.15 sq pins, recommended hole **Ø 1.1**.
  - Vertical socket **61300411821** (J109–J112; /tmp/wurth_sock_1x4.pdf):
    tail 0.64 sq, recommended hole **Ø 1.02 ±0.15**; RA socket
    **613010143121** (J101/J102 source) recommended hole **Ø 1.02 ±0.05**.
  - Annular-ring check for Ø1.1 in the existing 1.7 mm square pad:
    (1.7 − 1.1)/2 = **0.30 mm exactly** = the documented fab-rule minimum
    ("≥ 0.30", four-pair-centered-geometry.md §8). Drill-edge gap at 2.54
    pitch = 2.54 − 1.1 = 1.44 mm ≫ min_hole_to_hole 0.25 ✓. Board rules:
    min_through_hole_diameter 0.3, min_hole_clearance 0.25, min_hole_to_hole
    0.25 — all satisfied.

## Edits applied (NEW file only)

All edits to `tile_18mm_4x4_connectorfix.kicad_pcb`; source
`tile_18mm_4x4_u107repair.kicad_pcb` untouched (md5 367dcc9e... re-verified
at end).

1. **Courtyards replaced** on J101–J104 (16 fp_line endpoints rewritten):
   the four cropped rects (headers x[-1.77..2.00], sockets x[-2.00..1.75])
   became the true-material + 0.25 mm boxes listed above. No footprint XY,
   pad, or other graphic changed. (Board copies of these footprints were
   already locally modified vs library — deleted F.Fab/F.SilkS body+pin
   graphics — so this stays within the existing "board copy" deviation.)
2. **Drills 1.0 → 1.1**: 30 pads — J103 (8) + J104 (6) + J113–J116 (4×4=16),
   all verified 0.64 mm sq-pin parts with manufacturer Ø1.1±0.05/±0.20
   recommended holes and 0.30 mm annular ring = fab minimum. Pad size
   (1.7 mm) and pad positions unchanged.
3. **Zone refill**: the drill change alters hole clearance geometry, so the
   stored fills were stale after the edit (fresh-refill comparison showed
   4 zones differ; the untouched source showed 0 differences, proving the
   change was mine). Refilled + saved via the kicad MCP server
   (open_board → refill_zones → save_board; the flatpak `pcbnew.SaveBoard`
   SWIG path segfaults in this environment and was abandoned — file was
   verified intact after each crash). Post-save verification: stored fills
   == fresh refill on all 4 zones (GND/F.Cu 10616 pts, GND_T/F.Cu 7899,
   GND_T/B.Cu 10956, GND/B.Cu 7240).

## DRC (after) — run 2026-12-05

Sanitized invocation, `tile_18mm_4x4_connectorfix.kicad_pcb`
(`/tmp/opencode/drc_after_connectorfix_final.rpt`): **179 violations, 0
unconnected** — 0 errors, 179 warnings.

| category | before | after |
|---|---|---|
| courtyards_overlap (ERROR) | 1 | **0** |
| lib_footprint_mismatch | 40 | 44 |
| silk_over_copper | 83 | 83 |
| silk_overlap | 49 | 49 |
| silk_edge_clearance | 2 | 2 |
| via_dangling | 1 | 1 |
| **total** | 176 | 179 |

Diff vs baseline: the sole error (J103↔J109 courtyards_overlap) is GONE;
the only new findings are 4 `lib_footprint_mismatch` warnings for
PinHeader_1x04_P2.54mm_Vertical (J113–J116), i.e. the intentional drill
deviation from the stock library copy — expected and documented. All 175
pre-existing warnings are unchanged (silk/library cosmetics; via_dangling
pre-exists).

**J109/J113 pair move: NOT needed and not done** (fallback only). With the
specified real-body + 0.25 mm rule the corrected J103 courtyard stops at
board x=13.84 and J109's stock courtyard starts at x=14.07: 0.23 mm clean
gap, 0.98 mm real body-to-body gap. The baseline 0.02 mm overlap was the
stock 0.5 mm-margin artifact on both parts. Pin XY mapping re-verified
anyway (unchanged): all four pairs J113→J109, J114→J110, J115→J111,
J116→J112 exact at dx=−11.23, dy=+57.83, pad k↔pad k, with the cross-board
net pairing VCC_T↔VCC, GND_T↔GND, /keyboard/BTNsN↔/tile/BTNs_LN
(all 16 pins consistent).

## Physical dimensions (final, board coords)

Logic board rect x[−25.37..39.63] y[54.23..93.23] (65 × 39 mm); Edge.Cuts
overall extent x[−27.04..63.76] y[−7.45..93.23] (two loops: key staircase +
logic rect).

| fp | true body (board) | overhang past board edge | courtyard installed (board) |
|---|---|---|---|
| J103 hdr 1x08 | x[−6.73..13.59] y[89.76..100.65] | S: insulator 1.42 mm; pins to y=100.65 (7.42 mm) | x[−6.98..13.84] y[89.51..100.90] |
| J104 hdr 1x06 | x[36.05..46.94] y[69.06..84.30] | E: insulator 1.31 mm; pins to x=46.94 (7.31 mm) | x[35.80..47.19] y[68.81..84.55] |
| J102 sock 1x08 | x[2.45..22.77] y[46.82..57.70] | N: mouth 7.41 mm past y=54.23 | x[2.20..23.02] y[46.57..57.95] |
| J101 sock 1x06 | x[−32.67..−21.79] y[69.10..84.34] | W: mouth 7.30 mm past x=−25.37 | x[−32.92..−21.54] y[68.85..84.59] |

All four courtyards now cover the FULL real body including the overhang
beyond the board edge (this is correct: courtyard = body + margin, not
clipped to the outline). J103 vs J109: body gap 0.98 mm; courtyard gap
0.23 mm.

## Drills — rationale and socket report

- J103/J104 → **1.1 mm** (manufacturer recommended hole for 61300811021,
  Ø1.1±0.20; annular 0.30 = fab min).
- J113–J116 → **1.1 mm** (61300411121, Ø1.1 recommended; same 0.64 sq pins,
  same 1.7 mm pads, annular 0.30; drill-edge gap 1.44 mm at 2.54 pitch).
- **Sockets left at 1.0 mm (report only, per task 4):** J101/J102 (from
  613010143121, recommended Ø1.02±0.05) and J109–J112 (61300411821, Ø1.02
  ±0.15). 1.0 mm is **below the recommended nominal** but within the
  ±0.05/±0.15 tolerance bands around 1.02 in a strict reading (1.02−0.05 =
  0.97); hole tolerance vs pin tolerance stacking is not verified against
  a supplier capability table, so no change made and no compliance claimed.
  Supplier confirmation requested before fab.

## Invariant verification (after edits + refill + save)

- 2 copper layers, layer stack identical to source.
- 4 GND zones (GND F.Cu / GND_T F.Cu / GND_T B.Cu / GND B.Cu), fills
  current (stored == fresh refill), net/layer assignments identical.
- Net tuples identical on every pad of every footprint (cross-checked by
  parse; the only pad-field change is drill).
- Tracks 1014 (segments+arcs) and 184 vias — unchanged; board graphics 16 —
  unchanged; footprint positions/rotations/layers unchanged.
- DRC: 0 unconnected, 0 errors.
- `tile_18mm_4x4_u107repair.kicad_pcb`/`.kicad_pro` preserved (md5
  367dcc9e... / 166fae4a...); `tile_18mm_4x4_connectorfix.kicad_pro`
  byte-identical to source .pro (rules untouched).

## Caveats (not a signoff)

- C1: J101/J104 are cut-down trimmed parts (613010143121 10-pin cut to
  6-pin, 61300811021 8-pin cut to 6-pin): the trimmed-end geometry is not
  covered by a manufacturer drawing; courtyard uses full body length of the
  source part's end (conservative).
- C2: Pin max tolerance 0.64+0.15 = 0.79 sq → diagonal 1.117 mm > 1.10 mm
  hole (four-pair-centered-geometry caveat C5): at tolerance extremes the
  square pin diagonal can touch the hole wall. Manufacturer's own
  recommended pattern says Ø1.1, so this is within the vendor design intent,
  but it is not a clearance guarantee at 4-sigma extremes.
- C3: Annular ring is exactly 0.30 mm = fab minimum (no margin). If the fab
  rule is quoted as a *typical* rather than *minimum* value, ask the fab
  before release.
- C4: 4 new lib_footprint_mismatch warnings are the expected footprint-vs-
  library deviation (drill 1.1 on J113–J116; J101–J104 were already deviant).
- C5: This is a drawing/file-level correction only — no SI analysis, no fab
  output, no commit, no purchase. Silk cosmetics (134 warnings) and 1
  via_dangling pre-exist and are out of scope.

## Artifacts

- Board/pro/pr: `hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_connectorfix.*`
- DRC reports: `/tmp/opencode/drc_before_connectorfix.rpt`,
  `/tmp/opencode/drc_after_connectorfix_final.rpt`
- Analysis scripts (ad-hoc, outside project tree): `/tmp/opencode/connfix/`
  (sexp.py, apply_edits.py, connectorfix_preresave.kicad_pcb backup)
- Manufacturer drawings: `/tmp/opencode/connfix/ws_61300811021.pdf`,
  `/tmp/wurth_pin_1x4.pdf`, `/tmp/wurth_sock_1x4.pdf`
