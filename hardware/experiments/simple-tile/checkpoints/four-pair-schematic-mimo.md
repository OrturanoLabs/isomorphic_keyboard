# Four-Pair Schematic — J105–J108 1×8 → 4× 2×1×4 (MiMo writer — COMPLETE)

**STATUS (2026-12-03): DONE. Final schematic in `hardware/kicad/tile-18mm-4x4/` validated with
real KiCad 10.0.6: ERC 0 errors + 3 warnings (identical categories to baseline), netlist 75
nets, 32/32 connector contacts mapped per the approved split, all nonconnector bindings and
values identical to baseline and to the regenerated revB original reference. Reviewer's
`four-pair-erc-review.md` fix reproduced and adopted (mapping corrected per its approved-split
table; Qwen `four-pair-schematic.md` v13 ref/value scheme SUPERSEDED). Originals untouched;
nothing committed; no PCB edits; no new persistent scripts.**

## Ownership and scope
- Own only `hardware/kicad/tile-18mm-4x4/` schematic/project assets + this checkpoint file.
- User-approved scope: 4× 1×4 pairs replacing the two 1×8 stacking connectors, **function/pin
  mapping preserved** (32 contacts 1:1), **fixed key outline** (Edge.Cuts unchanged — PCB-side
  constraint, no PCB edits here). No other new blocks.
- Sibling checkpoints not owned/edited: `four-pair-schematic.md` (Qwen, now stale),
  `four-pair-erc-review.md` (independent review), `four-1x4-fit.md` / `four-pair-centered-*.md`
  (PCB side).

## Mapping decision (conflict resolution — read this first)
Two candidate ref/value schemes existed for the same geometry:
- Qwen `four-pair-schematic.md` v13 plan: J109 (`_HI`) = orig pads 1–4, J110 (`_LO`) = pads 5–8.
- Review `four-pair-erc-review.md` ("approved split"): J110 (`_LO`) = orig pads 1–4,
  J109 (`_HI`) = pads 5–8 (table rows: `J105.1=VCC → J110.1`, …, `J105.8=GND → J109.4`).

**Adopted: the review's scheme.** Rationale:
1. Parent instruction: avoid the stale Qwen v13 fix where it conflicts.
2. PCB-side approved split (`four-1x4-fit.md` §1): "J105a = J105 pads 1–4, J105b = pads 5–8"
   (same for J106–J108); the review maps a=1–4=`_LO`, b=5–8=`_HI`.
3. Value semantics: `_HI`/`_LO` = high/low signal indices — pads 5–8 carry L9–L11 / L3–L5 /
   BTN9–11 / BTN3–5 (`_HI`), pads 1–4 carry VCC+lower signals (`_LO`). Qwen's scheme would
   label the VCC+L6–L8 half `_HI`.
4. Reviewer independently validated its mapping with real ERC + netlist (exp4_full_fix);
   reproduced here from its scratch artifacts before adopting ("inspect/reproduce, don't assume").
Mating is preserved either way: J110↔J114 and J109↔J113 (both pads 1–4 / both pads 5–8), etc.
Refs stay numeric **J109–J116** (KiCad-recognized). Renaming is a user decision if ever wanted.

## Final connector map (all 32 contacts verified in the exported netlist)
| new ref | value | footprint | pins (1→4) | from |
|---|---|---|---|---|
| J110 | BTNs_L_MSB_LO | PinSocket_1x04_P2.54mm_Vertical | VCC, BTNs_L6, BTNs_L7, BTNs_L8 | J105 p1–4 |
| J109 | BTNs_L_MSB_HI | PinSocket_1x04_P2.54mm_Vertical | BTNs_L9, BTNs_L10, BTNs_L11, GND | J105 p5–8 |
| J112 | BTNs_L_LSB_LO | PinSocket_1x04_P2.54mm_Vertical | VCC, BTNs_L0, BTNs_L1, BTNs_L2 | J106 p1–4 |
| J111 | BTNs_L_LSB_HI | PinSocket_1x04_P2.54mm_Vertical | BTNs_L3, BTNs_L4, BTNs_L5, GND | J106 p5–8 |
| J114 | BTNs_MSB_LO | PinHeader_1x04_P2.54mm_Vertical | VCC_T, BTNs6, BTNs7, BTNs8 | J107 p1–4 |
| J113 | BTNs_MSB_HI | PinHeader_1x04_P2.54mm_Vertical | BTNs9, BTNs10, BTNs11, GND_T | J107 p5–8 |
| J116 | BTNs_LSB_LO | PinHeader_1x04_P2.54mm_Vertical | VCC_T, BTNs0, BTNs1, BTNs2 | J108 p1–4 |
| J115 | BTNs_LSB_HI | PinHeader_1x04_P2.54mm_Vertical | BTNs3, BTNs4, BTNs5, GND_T | J108 p5–8 |

## Verification results (real KiCad 10.0.6, live tree, 2026-12-03)
Commands (from repo root):
```
python3 /tmp/transform_1x4.py hardware/kicad/tile-18mm-2l/tile_18mm_2l.kicad_sch \
  hardware/kicad/tile-18mm-4x4/tile_18mm_2l.kicad_sch
env -u APPDIR -u APPIMAGE -u LD_LIBRARY_PATH KICAD_EXTRA_FS=/tmp/opencode \
  tools/kicad-cli.sh sch erc --format json [--severity-all] -o <out>.json \
  hardware/kicad/tile-18mm-4x4/tile_18mm_2l.kicad_sch
env -u APPDIR -u APPIMAGE -u LD_LIBRARY_PATH KICAD_EXTRA_FS=/tmp/opencode \
  tools/kicad-cli.sh sch export netlist --format kicadsexpr \
  hardware/kicad/tile-18mm-4x4/tile_18mm_2l.kicad_sch -o <out>.net
```

### ERC — 0 errors, warnings = baseline categories exactly
| run | violations | errors | categories |
|---|---|---|---|
| baseline `tile-18mm-2l` (default and `--severity-all`) | 3 | 0 | 1× lib_symbol_mismatch (U105 74AHC1G04 vs 74xGxx), 2× multiple_net_names |
| final `tile-18mm-4x4` (default and `--severity-all`) | 3 | 0 | identical: 1× lib_symbol_mismatch, 2× multiple_net_names |

Artifacts: `4x4-erc-final.json`, `4x4-erc-final-all.json`, `baseline-erc-all.json`.
- The review's "15 violations" baseline/candidate runs included **12× footprint_link_issues**
  that are a /tmp-copy artifact: `fp-lib-table` resolves `Switch_Keyboard_Hotswap_Kailh` via
  `${KIPRJMOD}/../lib/…`, which does not exist under the review's scratch dir. On the live
  tree the library resolves in both baseline and final — hence 3 = 3. Category-equality holds
  under both run conditions (review: 15 = 15 including its artifact; live: 3 = 3).
- The `multiple_net_names` GND warning's *partner name* varies between runs of the same file
  (observed B_endcol / R_endrow / T_first — all from the untouched `/tile/` subsheet, where
  GND power symbols share items with hierarchical labels B_endcol/R_endrow/T_first). It is
  nondeterministic report-pair selection on a pre-existing multi-name GND net (revB has no
  separate B_endcol/R_endrow nets either — merged into GND there too). Category count (2×) is
  stable. This is why acceptance is by **warning categories vs baseline**.
- The v12-era 1 error (#FLG0204 pin_not_connected) and 4 unconnected_wire_endpoint warnings
  are gone: GND/GND_T stubs extended to the new pin column, no NC markers remain.

### Netlist — 75 nets, full equivalence
Artifact: `/tmp/opencode/mimo-4x4-sch-20261203/4x4-netlist-final.net`
- comps 87 (= 83 − J105–J108 + J109–J116); nets **75** (= baseline = revB).
- **[1] 32/32 contacts** match the table above exactly (verified pin-by-pin from the export).
- **[2]** each J109–J116 has exactly pins 1–4, all connected, none floating.
- **[3]** all 8 values and 4-pin footprints correct (PinSocket for J109–J112, PinHeader for
  J113–J116, matching the original socket/header split).
- **[4]** nonconnector membership: 0 baseline nets missing / 0 extra in final; per net name,
  0 differing nonconnector node sets.
- **[5]** translating J105–J108 nodes through the approved mapping (p1–4→_LO pin k,
  p5–8→_HI pin k−4), **every** net's full membership equals the baseline netlist.
- **[6]** regenerated revB original reference `/tmp/opencode/isomorphic-tile-revb-reference.net`
  (from `hardware/kicad/tile/isomorphic_tile.kicad_sch`, 83 comps / 75 nets): with the same
  connector translation, membership equals the final netlist on **all 75 nets, 0 differences**
  (names already normalized — identical net-name sets).
- **[7]** all nonconnector values identical to baseline.
- **[8]** final netlist is membership- and comp-identical to the review's independently
  validated `exp4_netlist.net` (i.e. my regenerated file == their exp4_full_fix scratch).

### Structure
- Refs J109–J116 numeric, `(property "Reference")` == `(instances … (reference))` for all 8;
  KiCad recognizes them (they appear as comps in its own netlist export).
- 282 UUIDs in the root sheet, all unique. `(no_connect …)` count 0. S-expression balanced.
- Symbol placements (rot 0, unmirrored) match the review's "correct at" table exactly:
  J110 (176.53,71.12), J109 (176.53,81.28), J112 (181.61,38.10), J111 (181.61,48.26),
  J114 (254.00,82.55), J113 (254.00,92.71), J116 (259.08,49.53), J115 (259.08,59.69).
  Each half sits on the original pin rows it carries (pads 1–4 at y0−7.62..y0, pads 5–8 at
  y0+2.54..y0+10.16), so the physical contact rows are unchanged vs the 1×8.
- Sub-sheets `counter/keyboard/power/tile.kicad_sch` and `fp-lib-table` byte-identical to
  `tile-18mm-2l/`. Source tree unmodified. `hardware/kicad/tile-18mm-4x4/` has no PCB file.

## Geometry ground truth used (verified, do not re-derive)
- KiCad resolves the embedded Connector_Generic pins Y-FLIPPED in this file: 1×8 pin i
  terminal (x0−5.08, y0−7.62+2.54(i−1)) — pin 1 (VCC) at y0−7.62, pin 8 (GND) at y0+10.16
  (cross-checked against source wires and the baseline netlist); 1×4 pin j terminal
  (x−5.08, y−2.54+2.54(j−1)) (repro3 netlist proof).
- Split placement: pads 1–4 half at (x0+12.7, y0−5.08), pads 5–8 half at (x0+12.7, y0+5.08);
  each pin terminal = original terminal + (12.7, 0). All 8 pin-side wire endpoints per
  connector move x0−5.08 → x0+7.62 (32 moves); label ends and the stub corners/verticals to
  the power symbols stay put and remain connected.
- ERC JSON coordinates are in cm (×100 = mm); `unconnected_wire_endpoint` reports the wire's
  start point, not the dangling end.

## Transform record
`/tmp/transform_1x4.py` (worker temp, edited in place; pre-edit copy in
`/tmp/opencode/mimo-4x4-sch-20261203/transform_1x4.pre-mimo.py`): v13 = corrected pin-point
model (y-flip), all 8 endpoints per connector moved (assert 32), no no_connect generation,
REF_MAP per the adopted scheme (J105→J110+_LO/J109+_HI, J106→J112/J111, J107→J114/J113,
J108→J116/J115), values `_LO` on the pads 1–4 half, `_HI` on the pads 5–8 half. Deterministic
except fresh uuid4s per run.

## Artifacts
- `/tmp/opencode/mimo-4x4-sch-20261203/pre-mimo-snapshot/` — pre-edit copy of the project dir
  (v12-era file).
- `/tmp/opencode/mimo-4x4-sch-20261203/4x4-erc-final.json`, `4x4-erc-final-all.json`,
  `baseline-erc-all.json`, `4x4-netlist-final.net`, `v12-vs-v13.diff`.
- `/tmp/opencode/isomorphic-tile-revb-reference.net` — regenerated revB reference (was missing).
- `/tmp/opencode/four-pair-erc-review-20261203/` — reviewer's scratch (exp4_full_fix etc.),
  read-only reference.
- Stale, superseded: `four-pair-schematic.md` (Qwen; its verification section describes a
  J105A/B custom-symbol state that no longer exists), `/tmp/opencode/4x4-sch-review.ecjEHV/`
  (v0-era ERC, 86 violations, ignored).

## Open items (out of this task's scope)
- PCB side: 1×8 → 4× 1×4 footprint placement and re-routing remain open
  (`four-pair-centered-geometry.md` / `four-1x4-fit.md` handle this; fixed key outline
  constraint lives there).
- Optional user decision: rename J109–J116 to J105A/B-style refs (pure rename; electrically
  irrelevant). If done, update downstream checkpoints that still use J105–J108 names.
