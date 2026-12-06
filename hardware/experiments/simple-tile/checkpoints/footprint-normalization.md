# Footprint normalization — tile_18mm_4x4_normfix (residue-180 pad rotation cleanup)

- **Session**: subagent (footprint normalization, residue-180 class only)
- **Date**: 2026-12-06
- **Scope**: new copies `hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_normfix.kicad_pcb/.pro`
  from `tile_18mm_4x4_stubfix.kicad_pcb/.pro`; normalize stored pad rotations for
  the 13 residue-180 resistor footprints (R111–R114, R118, R120, R122, R128–R133)
  and U106 **only if** 180° pad-shape symmetry is demonstrated including mask/paste.
- **Constraints**: no library edits, no DRC-setting changes, no 90° pad rotations,
  no rev-A/FPGA work, no scripts in the repo, no commits. Sanitized
  `env -u APPDIR -u APPIMAGE -u LD_LIBRARY_PATH tools/kicad-cli.sh` only; never
  `flatpak run org.kicad.KiCad kicad-cli`.
- **Sole write checkpoint**: this file.
- **Source reports**: `footprint-vendor-investigation.md` (U106 residue corrected
  to 180), `warning-final-review.md` (13-residue-180 set, E8b experiment). Both
  reports' counts are being re-verified against the stubfix board, not taken on
  trust.

## Status

- [x] Checkpoint created (early)
- [x] Copy stubfix → normfix (pcb + pro, new files)
- [x] Verify exact refs present in stubfix board; recompute residue taxonomy
      independently (do not trust prior counts)
- [x] Verify pad-shape 180° symmetry per pad, incl. mask/paste implications
- [x] Apply angle-token-only edits in normfix
- [x] Gerber export + comparison (copper/mask/paste, timestamps ignored)
- [x] Netlist / positions / zones invariance proof
- [x] DRC compare in project environment (expect only the target warnings cleared)
- [x] Final checkpoint update

## Result (final)

**Done.** `tile_18mm_4x4_normfix.kicad_pcb` normalizes stored pad rotations on
exactly R111, R112, R113, R114, R118, R120, R122, R128, R129, R130, R131, R132,
R133 and U106 (all residue-180). Rendered copper/mask/paste geometry proven
unchanged; netlist/positions/zones invariant; DRC goes 44 → 30 with exactly the
14 target warnings cleared and nothing else changed.

## Evidence log

### Files

- New copies created: `hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_normfix.kicad_pcb`
  and `.kicad_pro` (byte-copies of `tile_18mm_4x4_stubfix.kicad_pcb/.pro`).
  normfix is the only file modified.

### Ref verification (independent parse of stubfix, not taken from prior reports)

- All 14 target refs exist in stubfix: R111–R114, R118, R120, R122, R128–R133
  (all `Resistor_SMD:R_0603_1608Metric`, layer B.Cu, fp_rot 0, pads roundrect
  0.8×0.95 rratio 0.25 at ±0.825, layers B.Cu+B.Mask+B.Paste, stored pad angle
  **180**, no per-pad mask/paste margins) and U106
  (`Package_SO:SSOP-8_2.95x2.8mm_P0.65mm`, F.Cu, fp_rot **180**, pads rect
  0.3×1.6 at (±1.7, ∓0.975/±0.325), layers F.Cu+F.Mask+F.Paste, stored pad
  angle **270**, no per-pad margins).
- Library (KiCad 10 flatpak runtime footprints): R_0603 lib pad angle 0 ⇒
  checker-expected stored = fp_rot+lib = 0; SSOP-8 lib pad angle 270 ⇒
  expected stored = 180+270 mod 360 = **90**.
- Residues (stored − expected) mod 360: **180 for all 14** — confirms
  footprint-vendor-investigation.md's correction of warning-final-review.md
  (which had bucketed U106 as 90/270). All 14 qualify: rect and roundrect pads
  with uniform (zero) mask/paste margins are exactly 180°-symmetric.
- Sanity diff of board fp items vs library: resistors differ only by the
  F→B layer mapping (expected for flipped footprints); U106 geometry items
  token-identical to library. No silk/courtyard/descr drift on the 14
  (U106's Reference *text* was moved to y=−4.4 vs lib −2.4 — if the checker
  compares text positions its warning may persist; the pad fix itself stays a
  physical no-op either way; DRC will settle it).

### Edit (normfix only)

- Exactly 34 pad-angle tokens changed, nothing else (`diff` verified):
  - 13 resistors × 2 pads: `(at ±0.825 0 180)` → `(at ±0.825 0)`
  - U106 × 8 pads: `(at ±1.7 ±y 270)` → `(at ±1.7 ±y 90)`
- No 90°-class footprint touched (R103–R106, R109, R110, R115–R119, R123, R124,
  R201–R203, R205, C203/C206/C209, J102, J103 all left as fabricated).
- No library, .pro (DRC severities), or other file edits.

(work in progress: verification)

### Verification 1 — Gerber rendered geometry (sanitized kicad-cli, KiCad 10.0.6)

- `env -u APPDIR -u APPIMAGE -u LD_LIBRARY_PATH KICAD_EXTRA_FS=/tmp/opencode
  tools/kicad-cli.sh pcb export gerbers --layers <L> --no-x2 --no-netlist`
  for F.Cu, B.Cu, F.Mask, B.Mask, F.Paste, B.Paste from both boards into
  /tmp/opencode/normfix/gerber_{a,b}/ (scratch, not the repo).
- F.Cu / F.Mask / F.Paste: **byte-identical** after stripping the two metadata
  lines (TF.GenerationSoftware timestamp line and `Created by KiCad … date …`).
- B.Cu / B.Mask / B.Paste: not byte-identical, but the only textual differences
  are (a) TF.ProjectId job name, (b) creation date, (c) aperture-table
  renumbering: stubfix emitted two mutually point-reflected RoundRect macros
  per shape (the 180° and 0° forms of the same pads), normfix deduplicates one
  pair, shifting D-codes. Shape equivalence proven by re-parsing both Gerbers
  into geometry event streams (selection+flash/draw ops, X/Y, keyed by a
  canonical aperture shape that identifies point-reflected RoundRect macros):
  **all six layers identical** (F.Cu 20185, B.Cu 19263, F.Mask 273, B.Mask 192,
  F.Paste 153, B.Paste 72 events). Rendered copper, mask and paste geometry
  unchanged, including every zone fill (zones plot as part of F.Cu/B.Cu).

### Verification 2 — positions / netlist / zones

- `pcb export pos --units mm --format csv`: files **byte-identical**.
- `pcb export ipcd356`: only the rotation *token* field differs (U106 R090→R270,
  the 13 resistors R180→R000); all pad X/Y coordinates, aperture sizes
  (X0315Y0374 = 0.8×0.95 mm) and net assignments identical. (Note: KiCad 10
  kicad-cli has no `pcb export netlist`; IPC-D-356 is the PCB netlist export.)
- Zone definitions untouched (file diff = 34 pad-angle tokens only); filled
  zone copper unchanged (F.Cu/B.Cu Gerber event streams identical); no new
  clearance/unconnected findings (DRC below).

### Verification 3 — DRC compare in project environment

- `pcb drc --format json --severity-all` run on both boards in
  `hardware/kicad/tile-18mm-4x4/` (project .pro present; sanitized invocation):
  - stubfix: **44 violations** (all `lib_footprint_mismatch`), 0 unconnected.
  - normfix: **30 violations** (all `lib_footprint_mismatch`), 0 unconnected.
  - Cleared set = exactly {R111, R112, R113, R114, R118, R120, R122, R128,
    R129, R130, R131, R132, R133, U106}; **0 created**.
  - Remaining 30 = the untouched 90°-class (R103–R106, R109, R110, R115–R119,
    R123, R124, R201–R203, R205, C203/C206/C209), J102/J103, and the library-
    drift set (J101, J104, J113–J116, U103/U104/U109). Nothing else moved.
- Project DRC settings verified untouched: `tile_18mm_4x4_normfix.kicad_pro`
  byte-identical to stubfix .pro (`cmp`); `drc_exclusions: []`; no library or
  fp-lib-table edits; stubfix files themselves never modified (mtimes predate
  the work; all scratch files in /tmp/opencode).
- Note: kicad-cli auto-created `tile_18mm_4x4_normfix.kicad_prl` on first use
  (new-file side effect, not an edit); it is byte-identical to the stubfix .prl
  except its own `meta.filename`, so the local project environment matches.
- Skepticism notes resolved: warning-final-review's "45 warnings" belonged to
  the labelreview board (incl. 1 via_dangling); stubfix has 44, all
  lib_footprint_mismatch (the dangling via was already addressed in stubfix).
  The 13-ref set and the U106 residue-180 correction from
  footprint-vendor-investigation.md were both independently confirmed here.
  U106's Reference text offset (y −4.4 vs lib −2.4) does not affect the
  checker; its warning cleared.

## Files written

- `hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_normfix.kicad_pcb` (new; 34
  pad-angle tokens changed vs stubfix)
- `hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_normfix.kicad_pro` (new;
  byte-copy of stubfix .pro, unchanged)
- `hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_normfix.kicad_prl` (auto-created
  by kicad-cli, disclosed above)
- This checkpoint. No other repo files touched; no commits; scratch data in
  /tmp/opencode/normfix/.
