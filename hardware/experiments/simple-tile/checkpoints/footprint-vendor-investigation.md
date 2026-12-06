# Footprint vendor investigation — 90° pad geometry on R/C, U106, J102/J103

- **Session**: subagent (footprint-warning vendor/land-pattern investigation)
- **Date**: 2026-12-06
- **Scope**: read-only critical review of
  `hardware/experiments/simple-tile/checkpoints/warning-final-review.md`,
  focused on the claim that the 90/270° pad-rotation class
  (22 footprints incl. R103–R110, R115–R119, R123–R124, R201–R203, R205,
  C203/C206/C209, U106, J102, J103) is "benign for assembly".
- **Constraints**: no board writes, no library edits, no rule changes, no new
  structural blocks. Sanitized `tools/kicad-cli.sh` wrapper only, no GUI.
  Toolport kicad server: discovery + non-writing tools only.
- **Sole write checkpoint**: this file.

## Status

- [x] Checkpoint created (early)
- [x] Review warning-final-review.md critically
- [x] Identify actual MPNs (schematic; rev-A BOM is stale for this board — see below)
- [x] Extract as-fabricated pad geometry (position/size/rotation/paste/mask) from board
- [x] Empirically settle KiCad pad-rotation rendering convention (SVG render measurement)
- [x] Compare against manufacturer recommended land patterns (datasheets) + KiCad docs/forum
- [x] Distinguish supported vs unsupported claims in warning-final-review.md
- [x] Determine precise fixes and physical tradeoffs (recommendations only, no edits)

## Evidence log

### Method (all read-only; scratch scripts in /tmp/opencode, no repo writes)

- `/tmp/opencode/fp_extract.py`, `fp_residues2.py`: parse board + KiCad 10 library
  (`~/.local/share/flatpak/runtime/org.kicad.KiCad.Library.Footprints/.../footprints`).
- Rendered-geometry measurement: `tools/kicad-cli.sh pcb export svg --layers
  F.Cu,F.Paste,F.Mask` and `B.Cu,B.Paste,B.Mask` (`--mode-single
  --fit-page-to-board --exclude-drawing-sheet`) into `/tmp/opencode/svg/`,
  then polygon bbox measurement. SVG→board mapping fitted from the five SSOP-8
  footprints: `svg = board + (27.04, 7.45)`, **no y-flip** (consistent across all
  five, residual < 0.02 mm; viewBox height 100.6602 = board y-span + 7.45).
- MPN source: project top sheet is `tile_18mm_2l` (labelreview `.kicad_pro`
  `schematic.top_level_sheets`); instance data lives in `tile.kicad_sch`,
  `power.kicad_sch`, `counter.kicad_sch`, `tile_18mm_2l.kicad_sch`.

### MPNs actually used by this board (schematic fields)

- R103 `10k` = Yageo **RC0603FR-0710KL**; R201 `33R` = RC0603FR-0733RL; R/C 0603
  class = Yageo RC0603FR-07 series / Samsung **CL10B104KB8NNNC** (C203 `100n`),
  footprint `Resistor_SMD:R_0603_1608Metric` / `Capacitor_SMD:C_0603_1608Metric`.
  NOTE: `hardware/fabrication/rev-a/bom.csv` is **stale for this board**: it lists
  R_0805 HandSolder / MSOP-8 for U106; the schematic and board use R_0603 and
  `Package_SO:SSOP-8_2.95x2.8mm_P0.65mm`.
- U106 = TI **SN74LVC2G32DCTR** (SSOP-8 / DCT, 2.95×2.8 mm body, 0.65 mm pitch) —
  warning-final-review calls it "SSOP-8" correctly; the rev-A BOM "MSOP-8" row is
  wrong for this netlist generation.
- J102 = Würth **613010143121** (WR-BHD PinSocket 1×08 horizontal, 2.54 mm);
  J103 = Würth **61300811021** (WR-BHD PinHeader 1×08 horizontal).

### Rendered (as-fabricated) pad geometry — measured from SVG, not inferred

Rendered rectangle = (x-extent × y-extent) in board frame; axis = component pad axis.

| Ref | fp rot | stored pad rot | rendered Cu/Paste/Mask | vs library intent |
|-----|--------|----------------|------------------------|-------------------|
| R103 | −90 | 0 | 0.8 × 0.95, axis vertical → **0.95 along / 0.8 across** | rotated 90° |
| R104 | 0 | 90 | 0.95 × 0.8, axis horizontal → **0.95 along / 0.8 across** | rotated 90° |
| R105 | 90 | 180 | 0.8 × 0.95, axis vertical → **0.95 along / 0.8 across** | rotated 90° |
| C203 | 0 | 90 | 0.95 × 0.9, axis horizontal → **0.95 along / 0.9 across** | rotated 90° |
| U106 | 180 | 270 | 1.6 × 0.3 per pad, pitch along y, pads extend along x | **= library intent** (180° invariant) |
| R110 (B) | 0 | 270 | 0.95 × 0.8, axis horizontal → 0.95 along / 0.8 across | rotated 90° |
| R122 (B) | 0 | 180 | 0.8 × 0.95, axis horizontal → 0.8 along / 0.95 across | **= intent** (180° invariant) |

- Paste and mask openings equal the copper pad in all cases (no paste shrink).
- **Convention settled**: board-file pad rotation is stored/rendered **absolute**
  (R103 fp −90 + stored 0 renders 0.8×0.95 unrotated; R105 fp 90 + stored 180
  renders the same). The checker's expected form is `fp_rot + lib_rot`, matching
  warning-final-review's rule.
- Pad centers are identical to library (±0.825 R / ±0.775 C; U106 ±1.7/±0.325
  steps; J102/J103 0/2.54…17.78). So land-pattern Z (outer span 2.45 R / 2.55? C
  — Z = center span + pad-along) is unchanged for R; only pad orientation differs.

### Recomputed flag taxonomy (my parse vs warning-final-review)

My delta analysis reproduces the DRC flag set exactly (35 class-A + 9 class-B +
1 via): **19 footprints physically rotate 90° if normalized** (R103–R106, R109,
R201–R203, R205, C203, C206, C209 on F.Cu; R110, R115–R119, R123, R124 on B.Cu);
**16 are rotation-invariant** (residue 180: R111–R114, R118, R120, R122,
R128–R133; plus U106 residue 180; J102/J103 residue 270 but square/circle TH
pads). The review's residue-90/270 bucket (22) is right in count but wrong for
U106/J102/J103: normalization there is a **physical no-op** (see Findings).

## Findings (final)

### 1. KiCad rendering convention settled empirically (this was the review's unstated assumption)

Board-file pad rotation is stored and rendered **absolute**. Proof (SVG render
measurement, `svg = board + (27.04, 7.45)`, fitted on five SSOP-8s, residual
< 0.02 mm): R103 (fp −90, stored 0) and R105 (fp 90, stored 180) both render
0.8 mm (board-x) × 0.95 mm (board-y) — identical absolute rectangles — while
R104 (fp 0, stored 90) renders 0.95 × 0.8. The warning-final-review's rule
(checker expects `stored = fp_rot + lib_rot`) is confirmed.

### 2. Recomputed taxonomy vs the review — one bucket is wrong

- Confirmed exactly: 35 class-A flagging footprints reproduce from
  `stored ≠ (fp_rot + lib_rot) mod 360`; class-B = U103/U104/U109 (description),
  J101/J104 + J113–J116 (old-lib silk/courtyard drift, J113–J116 also drill
  1.1 vs current-lib 1.0).
- **Correction**: the review's "residue 90/270" bucket (22) is wrong for U106.
  U106 residue is **180** (stored 270 vs expected 90) — a rect pad rotated 180°
  is geometrically identical. Board SVG measurement confirms U106 renders
  exactly the library-intent pads (0.3×1.6, lead-out along x). Its warning is
  pure bookkeeping, clearable with **zero physical change**.
- **Correction**: for J102/J103 the rotation deltas (270) act on **square
  (1.7×1.7 rect) and circular TH pads with no paste** — rotation-invariant. The
  rotation component of their mismatch is also a no-op. However their board
  copies carry **old-library silk + courtyard drift** (board-only lines at
  ±10.28/19.3 vs lib −10.09/19.11 etc.), so clearing their warning fully would
  additionally require adopting current-lib silk/courtyard (cosmetic only).
  The review's blanket "no physically-identical rewrite that clears these" is
  therefore false for U106, and true for J102/J103 only because of the silk
  drift, not the rotation.
- 19 footprints genuinely rotate 90° vs library intent if normalized
  (R103–R106, R109, R201–R203, R205, C203/C206/C209 on F.Cu; R110, R115–R119,
  R123, R124 on B.Cu): as-fabricated pads are **0.95 mm along the component
  axis × 0.8 mm across (R) / 0.9 mm across (C)**; paste and mask openings equal
  the copper pad in all cases (project paste/mask clearance = 0, per
  docs.kicad.org 10.0 "Solder Mask/Paste": 0 ⇒ aperture = pad).

### 3. Vendor land-pattern comparison for the 19 rotated 0603s (MPNs from schematic)

MPNs (Toolport `kicad__get_schematic_component` + schematic parse):
R-class = Yageo RC0603FR-07 series (R103 10k = RC0603FR-0710KL, R201 33R =
RC0603FR-0733RL); C-class = Samsung CL10B104KB8NNNC (100n, 50V X7R). Note:
`hardware/fabrication/rev-a/bom.csv` is stale for this board (it lists R_0805
HandSolder and MSOP-8 for U106; the schematic/board use R_0603 and
SSOP-8_2.95x2.8mm_P0.65mm).

- **Yageo "Chip Resistors Mounting" data sheet (PYu-R_Mount, V10, Feb 13 2018),
  Fig. 4 + Table 1, reflow, size 0603: A=2.6 (total span along axis), B=0.8
  (gap), C=0.9 (land length ALONG axis), D=0.8 (land width ACROSS axis);
  placement accuracy ±0.25 mm. Wave: A=2.70/B=0.90/C=0.90/D=0.80.**
  - As-fabricated: span 2.6 (**exact match**), along 0.95 (vs 0.9), across 0.8
    (**exact match**), gap 0.7 (vs 0.8).
  - KiCad library intent (IPC-7351 nominal, per footprint descr): span 2.45,
    along 0.8, across 0.95, gap 0.85 — deviates *further* from Yageo's rec
    than the as-fabricated form does, and in the opposite orientation.
  - Termination check: RC0603 body W = 0.80 ±0.10, terminations I1/I2 =
    0.25 ±0.15 (Yageo RC0603 product spec). Across=0.8 covers the nominal
    termination exactly; a max-tolerance 0.9 termination would overhang the
    pad 0.05 mm/side — acceptable (IPC-A-610 side-overhang limit is 50% of
    termination width; Yageo's own placement accuracy is ±0.25 mm).
- **Samsung CL10B104KB8NNNC spec (Samsung MLCC Product Manual, sec. 5-4 "Land
  dimension", reflow footprint, 1608, chip tol ±0.10): a (gap) 0.50–0.55,
  b (land along) 0.60–0.65, c (land across) 0.80–0.85, (a+2b) 1.7–1.85.**
  Samsung's lands are deliberately small (solder-volume/crack control, same
  doc's cautions). As-fabricated (0.95 along × 0.9 across, span 2.6) is larger
  than Samsung's minimum-risk footprint but is the ordinary IPC-7351-style
  nominal pattern rotated; the Samsung catalog table variant for 1608 ±0.10
  (a 0.63–0.73, b 0.71–0.81, c 0.80–0.90, span 2.05–2.35) still contains the
  as-fab across width (0.9 = c max). No defect; slightly more solder than
  Samsung's anti-crack optimum — irrelevant at 0603 scale.
- **U106 = TI SN74LVC2G32DCTR (DCT0008A, SSOP-8)**: TI "Example Board Layout"
  in the datasheet: 8× pads **0.4 (pitch dir) × 1.1 (lead-out dir)**, pitch
  0.65, span (3.8). Board/library: 0.3 × 1.6 at ±1.7 (span 5.0) — narrower
  (0.35 gap: less bridging risk) and 0.5 mm longer lead-out (more fillet, hand
  solder easier). A library choice, **not** mismatch-related: as fabricated,
  U106 = library intent exactly.

### 4. Connectors J102/J103 (Würth WR-PHD)

- J102 = 613010143121 (Angled Socket Header): Würth datasheet (rev 001.002,
  2020-05-27) "Recommended Hole Pattern": **Ø 1.02 +0.05/−0.05 mm**, pitch
  2.54±0.05. Board drill 1.0 mm → inside/at the band. OK.
- J103 = 61300811021 (Angled Pin Header, pin □0.64±0.15): Würth datasheet
  (rev 002.000, 2021-09-24) "Recommended Hole Pattern": **Ø 1.1 +0.2/−0 mm**.
  Board drill 1.1 mm → **exact match**; the current KiCad library's 1.0 mm is
  smaller than Würth's recommendation. (Same reasoning supports the review's
  J113–J116 stance, same WR-PHD family.)
- No pad-size requirement is imposed by Würth; board pads 1.7×1.7 TH, square +
  circular ⇒ rotation-invariant.

### 5. KiCad docs / issue-tracker corroboration

- The warning text itself ("Footprint 'R_0603_1608Metric' does not match copy
  in library 'Resistor_SMD'") is `lib_footprint_mismatch`, severity warning in
  the repo's own run (`tile_18mm_4x4_labelreview-drc.json`).
- Known upstream false-positive class for rotated/flipped footprints:
  KiCad GitLab #16501 ("footprint does not match copy in library" for
  rotated/flipped FP, KiCad 7.99) and #18399 ("False DRC warning … when
  footprint is rotated", KiCad 8.0.4); reproduced here on KiCad 10.0.6 via
  kicad-cli, i.e. still present.
- Paste/mask = pad behavior: docs.kicad.org 10.0 PCB editor manual, Board
  Setup → Solder Mask/Paste ("If it is 0 or blank, the solder paste aperture
  will be the same size as the pad").

### 6. Unsupported / imprecise claims in warning-final-review.md

1. "There is no physically-identical rewrite that clears these [the 22]" —
   **false for U106** (residue 180, invariant, verified render-identical);
   **mis-attributed for J102/J103** (rotation is a no-op on square/circle pads;
   what blocks a free fix is their old-lib silk/courtyard drift).
2. U106 bucketed as residue 90/270; actual residue 180 (stored 270, expected
   90). Count (22) unaffected, membership wrong.
3. "termination still fully covered" as the benignness argument for the 0603s
   is imprecise: across=0.8 does NOT fully cover a max-tolerance 0.9 mm
   termination (0.05 mm/side overhang). The correct support is the vendor
   comparison: as-fabricated ≈ Yageo's own recommended reflow footprint
   (span 2.6 exact, across 0.8 exact), which supersedes the library's
   IPC-7351-nominal form as far as the actual MPNs are concerned.
4. Class-B drill claims are now vendor-backed (Würth Ø1.1 +0.2/−0 for the pin
   header): review's conclusion stands, previously uncited.

## Recommendations (no board/rule changes made)

1. **Zero-risk, zero-physical-change DRC reduction (14 warnings)**: normalize
   stored pad rotations on U106 + the 13 residue-180 footprints (R111–R114,
   R118, R120, R122, R128–R133) to the checker-expected form. Render-verified
   physical no-ops; E8b already DRC-verified the 13. U106 extends this for
   free.
2. **J102/J103**: leave, or clear only as part of a deliberate cosmetic
   library-refresh (silk + courtyard, ~0.19 mm courtyard delta, no electrical
   impact; re-run courtyard-overlap DRC after). The rotation angle itself is
   not an obstacle.
3. **The 19 rotated 0603s: leave as fabricated.** They match Yageo's
   recommended footprint more closely than the library form; "fixing" them
   re-creates real violations (E6: 0.1255 mm zone clearance) because routing
   was done against the as-fabricated rendering. If quieter DRC output is
   wanted, severity-exclude `lib_footprint_mismatch` project-wide with a
   pointer to this file — the upstream checker still flags these on 10.0.6
   (GitLab #16501/#18399), so per-instance whack-a-mole is not durable.
4. Rev-A BOM file is stale for this board generation (0805/MSOP-8 entries);
   flag for whoever owns `hardware/fabrication/rev-a/` — not changed here.
5. No signoff is claimed or implied: this is analysis + recommendations only;
   board, libraries and rule sets untouched.

## Sources (links)

- Yageo, "Chip Resistors Surface Mount — Mounting" (footprint/soldering data
  sheet referenced by all RC0603 datasheets), V10 Feb 13 2018, Fig. 4 + Tables
  1–2: https://yageogroup.com/content/Resource%20Library/Product%20Guide-Catalog/yageo_PYu-R_Mount_10_19050818_343.pdf
  (link via DigiKey forum thread
  https://forum.digikey.com/t/soldering-profile-and-mounting-instructions-for-surface-mount-chip-resistors-from-yageo/37457)
- Yageo RC0603FR-07 product spec (body L 1.60±0.10, W 0.80±0.10, I1/I2
  0.25±0.15; footprint deferred to the mounting sheet):
  https://pdf.datasheet.live/18df2346/yageo.com/RC0603FR-07560K.pdf
- Samsung MLCC Product Manual (shipped as the CL10B104KB8NNNC spec),
  section 5-4 "Land dimension" reflow-footprint table:
  https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/609/CL10B104KB8NNNC_Spec.pdf
- TI SN74LVC2G32 (SCPS207) datasheet, DCT0008A Package Outline / Example Board
  Layout / Example Stencil Design (8× 0.4 × 1.1 lands, 0.65 pitch):
  https://www.ti.com/lit/gpn/sn74lvc2g32
- Würth 613010143121 (WR-PHD Angled Socket Header) datasheet, "Recommended
  Hole Pattern Ø 1.02 +0.05/−0.05":
  https://www.we-online.com/components/products/datasheet/613010143121.pdf
- Würth 61300811021 (WR-PHD Angled Pin Header) datasheet, "Recommended Hole
  Pattern Ø 1.1 +0.2/−0":
  https://www.we-online.com/components/products/datasheet/61300811021.pdf
- KiCad GitLab #16501 — false-positive footprint-parity warning for
  rotated/flipped footprints: https://gitlab.com/kicad/code/kicad/-/issues/16501
- KiCad GitLab #18399 — false DRC footprint-mismatch warning when rotated:
  https://gitlab.com/kicad/code/kicad/-/issues/18399
- KiCad 10.0 PCB editor manual, Board Setup → Solder Mask/Paste (paste/mask
  aperture = pad when clearance 0): https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html
- KiCad user forum thread on the recurring mismatch warning:
  https://forum.kicad.info/t/drc-warning-footprint-does-not-match-copy-in-library-keeps-reappearing/61976/2
