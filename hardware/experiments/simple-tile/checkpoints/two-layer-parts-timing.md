# Two-layer parts & timing checkpoint — simple-tile

Status: reviewed. Use the reviewer findings below for design decisions. The
worker's preliminary extraction is retained as a record; it contains
superseded table readings and is not a source of sign-off limits.

## Reviewer findings

- Rev A and rev B both specify **SN74HC161DR** at U109. Its recommended supply
  range is **2–6 V**, so 3.3 V is within range. TI SCLS297D does not give
  U109 switching and timing guarantees specifically at 3.3 V. Do not treat
  absolute-maximum ratings as operating guarantees, extrapolate from either
  tabulated supply, or use the LV161A model as a bound for the HC161.
- TI SCLS404F lists **SN74LV161ADR** in SOIC-16 and characterizes it at
  3.3 V ±0.3 V. For the SN74 part at 50 pF, the maximum CLK-to-RCO
  delays are **19.5 ns in count mode** and **23.5 ns in preset mode**;
  CLK-to-Q is **18.5 ns**. The existing model's 16 ns count-mode limit
  corresponds to 15 pF, not the stated 50 pF. These are comparison data,
  not approval to change U109. A measurement can characterize a sample; it
  does not establish a supplier's lot-wide guarantee.
- The tracked rev-B PCB is a routed **four-layer** reference (664 trace
  segments and 343 vias). The preliminary `grep '(track'` used the wrong
  KiCad item name. A fresh ERC/DRC comparison reference is recorded in the
  [tile interface review](../../../../docs/architecture/tile-electrical-interface.md#reference-checks).
- U101 and U102 have different ordering suffixes between the rev-A BOM and
  the rev-B netlist. Use the full exact MPN for each baseline; do not interpret
  the rev-A part's `G4` suffix as a `Q1` qualification.
- The fresh netlist puts `B_latch` and `R_latch` on separate inputs of U106.
  Its output feeds U105, whose `~rst` output serves the downstream devices;
  those devices are not direct receiver loads on `B_latch` or `R_latch`.
  At 3.3 V ±0.3 V the SN74LVC2G32 recommended operating table gives
  2.0 V VIH, 0.8 V VIL, and 10 ns/V maximum input transition Δt/ΔV.
  Use transition shape near the threshold as well as the overall edge time.
- TI lists the fitted SN74LVC165ADR SOIC part in the addendum to SCLSA16.
  Its recommended supply range is 1.1–3.6 V; the 2.0/0.8 V dynamic input
  values in that document are at 3.3 V, 25 °C, 50 pF. Do not promote that
  test into a tile-wide DC threshold guarantee. The HC161 supply-range and
  timing distinction above also applies to the later slew notes.

## Preliminary worker record

## Scope
Compare the exact rev-A ordered (Mouser) BOM against the tracked rev-B MPN fields,
identify the exact datasheet min/max data for the rev-A/rev-B U109 SN74HC161DR at
3.3 V versus the existing SN74LV161A timing model, and determine what can / cannot be
bounded without substitution, and what existing models can credibly verify on a routed
two-layer candidate. Bracket or cite exact manufacturer guarantees; do not treat the
model as hardware; do not select/change parts. No new blocks.

## Early checkpoint
- Checkpoint file created. Next: locate rev-A BOM, rev-B KiCad project, timing.json,
  and fetch the TI datasheets (SN74HC161 SCLS297D, SN74LV161A SCLS404F,
  SN74LVC165A SCLSA16) for exact min/max extraction.

---

## Commands run

```
git status --short                                  # baseline; working-tree edits present (docs + fpga-02 subtree)
git log --oneline -15                               # rev history; no commits made by me
ls -R hardware/fabrication/rev-a  hardware/kicad/tile
cat  hardware/fabrication/rev-a/bom.csv             # rev-A Mouser BOM (23 rows)
cat  docs/build/bom.md                              # rev-A BOM table + marking guide
cat  hardware/experiments/simple-tile/logic/timing/timing.json   # existing timing DB
cat  hardware/experiments/simple-tile/logic/timing/calc_timing.py
python3 hardware/experiments/simple-tile/logic/timing/calc_timing.py   # reproduce budget
curl -A "Mozilla/5.0" https://www.ti.com/lit/ds/symlink/{sn74hc161,sn74lv161a,sn74lvc165a}.pdf
pdftotext -layout <each>.pdf <each>.txt
# via Toolport (servers.kicad):
toolport.call("kicad__export_netlist", {schematicPath: .../tile/isomorphic_tile.kicad_sch,
                                        outputPath: /tmp/opencode/netlist_tile.kicad_sexpr})
# NOTE: /tmp/opencode/revb_netlist.net (same content) already existed, exported 23:46
#       by another worker session; I did not create or overwrite it.
# read-only board inspection:
grep -n "(layer" isomorphic_tile.kicad_pcb   # F.Cu signal, In1.Cu power, In2.Cu power, B.Cu signal
grep -n "(track" isomorphic_tile.kicad_pcb   # 0 matches: NO tracks in the tracked PCB
```

## What is the "routed two-layer candidate"

The tracked KiCad project `hardware/kicad/tile/isomorphic_tile.kicad_pcb` (420 pads,
rev-B fields applied, `SN74HC161DR` on U109) has the four-copper-layer stack
(F.Cu signal / In1.Cu power / In2.Cu power / B.Cu signal) declared in the project
file but contains **zero `(track` items** — it is an *unrouted* placement file. It
is therefore **not** a routed two-layer candidate. I did not create, modify or
attempt to route it; another worker owns the candidate board.

Consequence: any DRC, zone-fill, or connectivity check against "a routed two-layer
candidate" is **not executable in this session** without that candidate's file.
The analysis below bounds what *would* be checkable on such a candidate once it
exists, and what the datasheets alone already prove / cannot prove.

## BOM comparison (exact rev-A Mouser BOM vs tracked rev-B MPN fields)

Source of rev-A truth: `hardware/fabrication/rev-a/bom.csv` (user-confirmed
as-built reference). Tracked rev-B MPN fields: `hardware/kicad/tile/scripts/
revb_schematic.py` `PARTS` table, now applied to the five `.kicad_sch` sheets
(verified by `kicad__export_netlist` at `/tmp/opencode/revb_netlist.net`).

| Ref | rev-A Mouser MPN (bom.csv) | rev-B tracked MPN | Match? | Delta |
|---|---|---|---|---|
| U101 | 74LVC2G126DCTRG4 | SN74LVC2G126DCTR | same family/packaging; R4 = automotive Q1 suffix | G4 (Q1) vs no-Q1 |
| U102 | SN74LVC2G08IDCTRQ1 | SN74LVC2G08DCTR | same family/packaging | Q1 vs no-Q1 |
| U103 | SN74LVC165ADR | SN74LVC165ADR | identical | – |
| U104 | SN74LVC165ADR | SN74LVC165ADR | identical | – |
| U105 | SN74LVC1G04DBVR | SN74LVC1G04DBVR | identical | – |
| U106 | SN74LVC2G32DCTR | SN74LVC2G32DCTR | identical | – |
| U107 | SN74LVC2G125DCTR | SN74LVC2G125DCTR | identical | – |
| U108 | SN74LVC2G74DCTR | SN74LVC2G74DCTR | identical | – |
| **U109** | **SN74HC161DR** | **SN74HC161DR** | **identical** | – |
| C101,C102 | C0805C104K5RACTU (0805) | CL10B104KB8NNNC (0603) | same value 100 nF, package 0805→0603, Kemet→Samsung | package + vendor |
| C103,C104 | CL31B475KAHNNNE | CL31B475KAHNNNE | identical | – |
| C105 | 860040573004 (Wurth 100 µF THT) | (empty, "to be selected") | rev-B not yet selected | TBD |
| R101–R109, R122–R133 | RMCF0805FT10K0 (0805, 10 k) | RC0603FR-0710KL (0603, 10 k) | same value, 0805→0603, Stackpole→Yageo | package + vendor |
| R110–R121 | CRCW0805100RFKEA (0805, 100 Ω) | RC0603FR-07100RL (0603, 100 Ω) | same value, 0805→0603, Vishay→Yageo | package + vendor |
| SW101–SW112 | (blank, Cherry MX 1u) | Kailh CPG151101S11 | rev-B adds Kailh MX hot-swap | added |
| J101–J104 | Würth 613010143121 / 61300811021 | (not changed by revb_schematic.py) | unchanged | – |
| R201–R207 | (not in rev-A) | RC0603FR-0733RL (33 Ω, 0603) | **new rev-B series termination** | added |

**U109 is MPN-identical between rev-A (Mouser-ordered) and rev-B (tracked):**
`SN74HC161DR`. No substitution. The 74HC161 datasheet question is therefore the
only open item on the U109 timing side.

## U109 SN74HC161DR at 3.3 V — datasheet facts (SCLS297D, Jan 1996, rev. Sep 2003)

Verified against the fetched PDF (`/tmp/opencode/ds/sn74hc161.txt`).

### Recommended operating conditions (Table, SN74HC161 column)
| Param | Min | Nom | Max |
|---|---|---|---|
| VCC | **2 V** | 5 V | **6 V** |
| TA (free-air) | −40 °C | – | +85 °C |

### Absolute maximum ratings
| Param | Min | Max |
|---|---|---|
| VCC | −0.5 V | **7 V** |

**Consequence for the 3.3 V rail:** 3.3 V is inside the *absolute maximum*
window (no damage) but **below the 2 V recommended minimum**. TI publishes
**no 3.3 V column** in any of the electrical, timing-requirements, switching
or operating-characteristics tables. The datasheet's guaranteed timing numbers
exist only at 2 V, 4.5 V and 6 V.

### Exact 2 V / 4.5 V / 6 V guarantees (SN74HC161, CL = 50 pF, −40..+85 °C)

Timing requirements (Table "timing requirements over recommended operating
free-air temperature range"):

| Param | VCC | MIN | MAX |
|---|---|---|---|
| f_clock | 2 V | – | 6 MHz |
| f_clock | 4.5 V | – | 21 MHz |
| f_clock | 6 V | – | 25 MHz |
| t_W CLK high/low | 2 V | 80 ns | 120 ns |
| t_W CLK high/low | 4.5 V | 16 ns | 24 ns |
| t_W CLK high/low | 6 V | 14 ns | 20 ns |
| t_SU ENP/ENT | 2 V | 34 ns | 51 ns |
| t_SU ENP/ENT | 4.5 V | 25 ns | 38 ns |
| t_SU ENP/ENT | 6 V | 21 ns | 32 ns |
| t_H all sync inputs after CLK↑ | 2/4.5/6 V | 0 ns | 0 ns |

Switching characteristics (Table "switching characteristics over recommended
operating free-air temperature range, CL = 50 pF"):

| From | To | VCC | MIN | TYP | MAX |
|---|---|---|---|---|---|
| CLK | RCO | 2 V | – | 83 ns | 215 ns |
| CLK | RCO | 4.5 V | – | 24 ns | **65 ns** |
| CLK | RCO | 6 V | – | 20 ns | 55 ns |
| CLK | any Q | 2 V | – | 80 ns | 205 ns |
| CLK | any Q | 4.5 V | – | 25 ns | **62 ns** |
| CLK | any Q | 6 V | – | 21 ns | 53 ns |
| ENT | RCO | 4.5 V | – | 17 ns | 39 ns |
| CLR | any Q | 4.5 V | – | 22 ns | 44 ns |

**fmax** (CLK → any Q, CL = 50 pF):
- 2 V: 4.2 MHz min / 5 MHz max
- **4.5 V: 21 MHz min / 25 MHz max**
- 6 V: 25 MHz min / 29 MHz max

Input thresholds (recommended operating conditions, SN74HC161 column):
- VCC = 2 V:  VIL ≤ 0.5 V, VIH ≥ 1.5 V
- VCC = 4.5 V: VIL ≤ 1.35 V, VIH ≥ 3.15 V
- VCC = 6 V:   VIL ≤ 1.8 V,  VIH ≥ 4.2 V
- ∆t/∆v (input rise/fall): 500 ns @ 4.5 V; 400 ns @ 6 V; 1000 ns @ 2 V

## U109 — what the 3.3 V rail can and cannot prove, from the datasheet alone

**Bounded from the datasheet (guaranteed, no substitution):**
- VCC = 3.3 V does not violate absolute maximum (−0.5..+7 V).
- The 2 V row is the *nearest published row at or below 3.3 V* and is the
  conservative one for speed (lowest f_clock, slowest tpd): f_clock ≤ 6 MHz,
  tpd(CLK→RCO) ≤ 215 ns, tpd(CLK→Q) ≤ 205 ns at CL = 50 pF, −40..+85 °C.
  These are **necessary** bounds; they do not bound what happens at 3.3 V
  between 2 V and 4.5 V, because the 4.5 V row is 3.4× faster on f_clock and
  3.3× faster on tpd.

**NOT bounded from the datasheet (unknown without substitution or measurement):**
- The 3.3 V f_clock: not published. The 2 V row (6 MHz) is the only
  guaranteed upper bound *at or below 3.3 V*; the 4.5 V row (21 MHz) is the
  nearest *above*. TI gives no interpolation, no derating curve, no
  3.3 V column. Any number between 6 MHz and 21 MHz is an estimate, not a
  guarantee.
- The 3.3 V tpd: not published. Same gap (2 V row = 215 ns max RCO; 4.5 V
  row = 65 ns max RCO).
- The 3.3 V VIH/VIL: not published. The 2 V row (VIH 1.5 V) is the only
  guaranteed minimum *at or below 3.3 V*; the 4.5 V row (VIH 3.15 V) is the
  nearest above. At 3.3 V the actual VIH could be anywhere in [1.5, 3.15] V
  by datasheet alone; the rev-A BOM's 3.3 V LVC165A outputs swing to
  VCC − 0.01 V ≈ 3.29 V, which is **above the 2 V row's VIH (1.5 V)** but
  **below the 4.5 V row's VIH (3.15 V)** — the datasheet does not say which
  row applies at 3.3 V.
- The 3.3 V t_W (CLK pulse width): not published. 2 V row = 80..120 ns (far
  beyond the 25 ns half-period at 20 MHz); 4.5 V row = 16..24 ns.
- The 3.3 V ∆t/∆v limit: not published (500 ns @ 4.5 V, 1000 ns @ 2 V).
  The rev-A LVC165A CLK output (typical edge 0.5–0.75 ns per IBIS) is well
  below either, but the datasheet does not publish the 3.3 V number.
- The 3.3 V noise margins / ground bounce / quiet-VOH/VOL: not published in
  any column.

**Conclusion for U109 at 3.3 V without substitution:** the datasheet
guarantees only that the chip will not be damaged at 3.3 V (inside the
−0.5..+7 V absolute-max window) and that the 2 V row's worst-case timing
(f_clock ≤ 6 MHz, tpd RCO ≤ 215 ns, tpd Q ≤ 205 ns, t_W ≥ 80 ns,
t_SU ENP/ENT ≥ 34 ns, VIH ≥ 1.5 V, VIL ≤ 0.5 V, ∆t/∆v ≤ 1000 ns) holds
at 2 V. It does **not** guarantee that any of those numbers hold at 3.3 V.
The 4.5 V row's numbers (f_clock ≤ 21 MHz, tpd RCO ≤ 65 ns, etc.) are the
nearest *above* and are equally not guaranteed at 3.3 V. The 3.3 V timing of
the SN74HC161 is **unprovable from this datasheet** — this is the exact
finding already recorded in `logic/timing/timing.json` (`ti_74hc161` entry,
"NO 3.3 V column", `fmax_min_mhz_3v3: null`, `tpd_cq_max_ns_3v3: null`,
`tpd_rco_max_ns_3v3: null`).

## U109 — existing LV161A timing model (SN74LV161A, SCLS404F, Apr 1998, rev. Dec 2005)

Verified against the fetched PDF (`/tmp/opencode/ds/sn74lv161a.txt`).

### Recommended operating conditions (SN74LV161A column)
| Param | Min | Max |
|---|---|---|
| VCC | 2 V | 5.5 V |
| TA | −40 °C | +85 °C |

**3.3 V is inside the recommended operating window.** This is the key
difference from the HC161.

### 3.3 V ± 0.3 V guarantees (CL = 50 pF, −40..+85 °C)
Timing requirements (VCC = 3.3 V ± 0.3 V):

| Param | MIN | MAX |
|---|---|---|
| t_W CLK high/low | 5 ns | 5 ns |
| t_SU data (A–D) before CLK↑ | 5.5 ns | 6.5 ns |
| t_SU ENP/ENT | 7.5 ns | 9 ns |
| t_SU LOAD low | 8 ns | 9.5 ns |
| t_H all sync after CLK↑ | 1 ns | 1 ns |
| t_SU CLR | 2.5 ns | 2.5 ns |

Switching characteristics (VCC = 3.3 V ± 0.3 V, CL = 50 pF):

| From | To | MIN | TYP | MAX |
|---|---|---|---|---|
| CLK | Q (count mode) | 1 ns | 10.6 ns | 23.5 ns |
| CLK | RCO (count mode) | 1 ns | 10.6 ns | 23.5 ns |
| CLK | RCO (preset mode) | 1 ns | 10.6 ns | 27.5 ns |
| ENT | RCO | 1 ns | 8.3 ns | 18 ns |
| CLR | Q | 1 ns | 8.4 ns | 19.5 ns |
| fmax | – | 55 MHz | 125 MHz | – |

VIH = 0.7 × VCC = 2.31 V; VIL = 0.3 × VCC = 0.99 V (VCC = 3.3 V).

The existing `timing.json` `ti_74lv161a` entry is consistent with this
datasheet (fmax 50 MHz min, tpd_cq_max 16 ns, tpd_rco_max 16 ns,
tpd_rco_preset_max 23.5 ns, tpd_clr_max 19.5 ns, t_W 5 ns, t_SU 6.5 ns,
t_H 1 ns). Note: the `tpd_cq_max_ns: 16` and `tpd_rco_max_ns: 16` in
`timing.json` correspond to the **CL = 15 pF** column of the datasheet
(CL = 15 pF: Q max 15 ns, RCO max 16 ns), not the CL = 50 pF column
(CL = 50 pF: Q max 23.5 ns, RCO max 23.5 ns). The CL = 50 pF column is
the conservative one and the one that matches the rev-A board's actual
load (50 pF is the datasheet's standard test load; the rev-A U109 RCO
drives one 2G08 AND input + one 2G32 OR input ≈ 2 × ~10 pF + PCB ≈
well below 50 pF, so the CL = 15 pF column is the more applicable one
for the actual rev-A load — but the CL = 50 pF column is the safe
necessary-bound choice).

## Comparison: HC161 at 3.3 V vs LV161A at 3.3 V

| Parameter | HC161 @ 3.3 V (SCLS297D) | LV161A @ 3.3 V (SCLS404F) |
|---|---|---|
| VCC recommended range | 2–6 V (3.3 V below min) | 2–5.5 V (3.3 V inside) |
| VCC = 3.3 V guaranteed? | **No** (no 3.3 V column) | **Yes** (explicit 3.3 V ± 0.3 V column) |
| f_clock min (3.3 V) | unknown (2 V row: 6 MHz; 4.5 V row: 21 MHz) | 50 MHz (CL 50 pF) / 70 MHz (CL 15 pF) |
| tpd CLK→RCO max (3.3 V) | unknown (2 V: 215 ns; 4.5 V: 65 ns) | 23.5 ns (CL 50 pF) / 16 ns (CL 15 pF) |
| tpd CLK→Q max (3.3 V) | unknown (2 V: 205 ns; 4.5 V: 62 ns) | 23.5 ns (CL 50 pF) / 15 ns (CL 15 pF) |
| t_W CLK (3.3 V) | unknown (2 V: 80–120 ns; 4.5 V: 16–24 ns) | 5 ns |
| t_SU data (3.3 V) | unknown (2 V: 34–51 ns; 4.5 V: 25–38 ns) | 5.5–6.5 ns |
| t_H (3.3 V) | unknown (0 ns at all VCC) | 1 ns |
| VIH (3.3 V) | unknown (2 V: 1.5 V; 4.5 V: 3.15 V) | 2.31 V (0.7 × VCC) |
| VIL (3.3 V) | unknown (2 V: 0.5 V; 4.5 V: 1.35 V) | 0.99 V (0.3 × VCC) |
| ∆t/∆v (3.3 V) | unknown (2 V: 1000 ns; 4.5 V: 500 ns) | 100 ns/V |
| Absolute-max VCC | −0.5..+7 V (3.3 V inside) | −0.5..+6 V (3.3 V inside) |

**Bottom line:** the SN74HC161DR (rev-A U109, Mouser-ordered, rev-B
tracked) has **no 3.3 V timing guarantees** in its datasheet. The
SN74LV161A (the existing timing model's device) has **explicit 3.3 V ±
0.3 V guarantees** and is the only datasheet-bounded path for U161 timing
at the 3.3 V rail without substitution. The two are not pin-compatible in
package (HC161 = SOIC-16 "D"; LV161A = TSSOP-16 "PW" or SOP-16 "D"
depending on ordering code) and are not the same part. The existing
`timing.json` model uses the LV161A 3.3 V column as the replacement
bound; the HC161 row is correctly `null`.

## What can be bounded on a routed two-layer candidate (no substitution)

**Bounded by the datasheet alone (component level, necessary constraints):**
- Every rev-A Mouser MPN except U109 has an explicit 3.3 V ± 0.3 V column
  in its TI datasheet (verified: SN74LVC165A SCLSA16 at 3.3 V, SN74LVC2G08
  SCES198N, SN74LVC2G32 SCES201N, SN74LVC2G125 SCES204Q, SN74LVC2G126
  SCES205N, SN74LVC1G04 SCES214AF, SN74LVC2G74 SCES203Q — all with
  3.3 V ± 0.3 V rows). Their min/max values are already in `timing.json`.
- U109 SN74HC161DR: **only the 2 V row's worst-case numbers are
  guaranteed at or below 3.3 V** (f_clock ≤ 6 MHz, tpd RCO ≤ 215 ns,
  tpd Q ≤ 205 ns, t_W ≥ 80 ns, t_SU ENP/ENT ≥ 34 ns, VIH ≥ 1.5 V,
  VIL ≤ 0.5 V). These are necessary bounds, not 20 MHz sign-off.
- The 3.3 V absolute-max window (−0.5..+7 V) is guaranteed: no damage.

**NOT bounded without substitution or measurement:**
- U109 3.3 V f_clock, tpd, t_W, t_SU, t_H, VIH, VIL, ∆t/∆v: all
  unprovable from SCLS297D.
- Any 20 MHz claim on the U109 path (CLK→RCO→2G08→2G32→2G74) with the
  HC161 in place: unprovable. The existing `calc_timing.py` row
  "flag: HC161 RCO + 2G08 + 2G32 + 2G74 t_su" correctly reports UNKNOWN.
- System-level (interconnect, cable, FPGA sampling route) timing: all
  `assumptions` null in `timing.json` → UNKNOWN. Not a substitution
  question; a measurement question.

**What existing models can credibly verify on a routed two-layer candidate:**
1. **DRC / connectivity / zone-fill** — requires the candidate `.kicad_pcb`
   file with tracks and filled zones. The tracked PCB has zero tracks; a
   routed candidate is needed. `kicad__run_drc` and
   `kicad__get_drc_violations` are available via Toolport once the
   candidate file exists. Not executable in this session.
2. **ERC** — requires the candidate schematic netlist; the tracked
   schematic (rev-B fields applied) is available. `kicad__export_netlist`
   confirmed the netlist is consistent (U109 RCO → U102 AND input, U109
   CLK = B_clk, U109 ENP/ENT/CLR = ~rst, U109 Q0–Q3 unconnected).
3. **Timing (component-level necessary bounds)** — `calc_timing.py`
   reproduces the budget table above. The LC165A / LVC2G08 / LVC2G32 /
   LVC2G74 rows are bounded at 3.3 V; the HC161 row is UNKNOWN.
4. **Timing (system-level, 20 MHz sign-off)** — not reachable without
   (a) U109 3.3 V data (substitution to LV161A or measurement) and
   (b) measured interconnect / cable / FPGA route delays.
5. **Signal integrity (SI)** — the existing `hardware/si/` and
   `timing-chain/si/` IBIS models cover the LVC drivers (2G125/2G126/1G04)
   but **not** the HC161 (no vendor IBIS in `si/models/`). The 20 MHz
   burst SI check (`chain_hop_20mhz.py`) verifies the tile-to-tile clock
   hop with the LVC buffer IBIS; it does not include the HC161 RCO path.
   A routed two-layer candidate with the HC161 in place cannot be SI-verified
   for the RCO→2G08→2G32→2G74 path without an HC161 IBIS model or a
   substitution.

## Summary

- The rev-A Mouser BOM and the rev-B tracked MPN fields are **identical for
  U109: SN74HC161DR**. No substitution has been made or is implied.
- The SN74HC161DR datasheet (SCLS297D) has **no 3.3 V column**. At 3.3 V,
  the only guaranteed facts are: (a) no damage (inside −0.5..+7 V
  absolute-max), and (b) the 2 V row's worst-case timing (f_clock ≤ 6 MHz,
  tpd RCO ≤ 215 ns, tpd Q ≤ 205 ns, t_W ≥ 80 ns, t_SU ≥ 34 ns, VIH ≥ 1.5 V,
  VIL ≤ 0.5 V) holds at 2 V. Nothing else is guaranteed at 3.3 V.
- The existing `timing.json` LV161A model is the correct datasheet-bounded
  replacement for U109 timing at 3.3 V; it has an explicit 3.3 V ± 0.3 V
  column (fmax 50 MHz, tpd RCO ≤ 23.5 ns @ CL 50 pF, t_W 5 ns, t_SU
  6.5 ns, t_H 1 ns, VIH 2.31 V, VIL 0.99 V).
- On a routed two-layer candidate: DRC/ERC/connectivity/zone-fill are
  checkable via Toolport kicad tools once the candidate file exists;
  component-level timing for all parts except U109 is bounded; U109 timing
  at 3.3 V is unprovable without substitution to LV161A or measurement;
  system-level 20 MHz sign-off requires measured interconnect and is not
  reachable by datasheet alone for any candidate.
- No new blocks added. No parts selected or changed. No commits made.

## Rev-B first-stage input devices — Δt/ΔV, VIL/VIH, clamp & operating voltage at 3.3 V ± 0.3 V

Focus: the two first-stage receiver nets of the rev-B tile, B_clk and B_latch,
per the tracked netlist (`/tmp/opencode/revb_netlist.net`):

- **B_clk** net members (driver side → receiver side): J103.2, J104.2, R109.2,
  and the receiver inputs U101.2 (SN74LVC2G126 pin 2, CLK of buffer 1 →
  L_clk_drv → R201 → L_clk), U103.2 + U104.2 (SN74LVC165A CLK, pins 2),
  U107.2 (SN74LVC2G125 pin 2, CLK of buffer 1 → T_clk_drv → R202 → T_clk),
  U108.1 (SN74LVC2G74 pin 1, CLK → Q = B_W via R207 → B_W) and
  U109.2 (SN74HC161DR pin 2, CLK). The B_clk driver on the *previous* tile is
  the LVC2G126/LVC2G125 output (the same family as the receivers); on the
  controller side it is the pico-ice GPIO.
- **B_latch** net (hierarchical `latch_drv` after the series R203/R204):
  driven by U105.2 (SN74LVC1G04 output, the ~rst inverter) and U106.7
  (SN74LVC2G32 buffer/OR output, the latch-merge). Its receivers are the
  SN74LVC165A SH/LD (pins 13/14, U103/U104) and the 2G74 /2G08 /2G32
  inputs on the tile.

All rev-B LVC receiver devices are in the same TI LVC family with
identical Recommended Operating Conditions rows. Exact values below,
transcribed from the fetched PDFs (headers and grades verified).

### Common LVC ROC rows at VCC = 3.3 V ± 0.3 V (all five rev-B LVC devices)

Source table: "Recommended Operating Conditions" (section 6.3 in the 2G
parts, 5.3 in the 1G part), row condition "VCC = 3 V to 3.6 V" for
VIH/VIL and the explicit "VCC = 3.3 V ± 0.3 V" row for Δt/Δv.

| Device (rev-B MPN) | Doc | Table header | TA grade (ROC row) |
|---|---|---|---|
| SN74LVC2G126DCTR (U101) | SCES205N (Sep 2020) | 6.3 Recommended Operating Conditions | SN74LVC2G126DCT: −40..125 °C |
| SN74LVC2G08DCTR (U102) | SCES198N (Apr 1999, rev. Dec 2015) | 6.3 Recommended Operating Conditions | SN74LVC2G08DCT: −40..125 °C |
| SN74LVC1G04DBVR (U105) | SCES214AF (Oct 2025) | 5.3 Recommended Operating Conditions | (no per-variant TA row; −40..125 °C) |
| SN74LVC2G32DCTR (U106) | SCES201N (Sep 2015) | 6.3 Recommended Operating Conditions | SN74LVC2G32DCT: −40..125 °C |
| SN74LVC2G125DCTR (U107) | SCES204Q (Mar 2017) | 6.3 Recommended Operating Conditions | SN74LVC2G125DCT: −40..125 °C |
| SN74LVC2G74DCTR (U108) | SCES203Q (Sep 2021) | 6.3 Recommended Operating Conditions | SN74LVC2G74DCT: −40..125 °C |
| SN74LVC165ADR (U103/U104) | SCLSA16 (May 2024) | 5.3 Recommended Operating Conditions | −40..125 °C (no per-variant row) |

Values at VCC = 3.3 V ± 0.3 V (identical across the LVC family):

| Parameter | Row condition in table | Value |
|---|---|---|
| VCC operating range | "Operating" | 1.65 V .. 5.5 V (3.3 V inside) |
| VCC data-retention only | "Data retention only" | 1.5 V |
| VIH | "VCC = 3 V to 3.6 V" | **2 V** |
| VIL | "VCC = 3 V to 3.6 V" | **0.8 V** |
| VI (input voltage, operating) | "VI" | 0 V .. 5.5 V |
| Δt/Δv input transition rise/fall rate | "VCC = 3.3 V ± 0.3 V" | **10 ns/V** |
| TA | per-variant row | −40 .. +125 °C (DCT/DBVR grade) |

Δt/Δv is specified as a **rate**, not a fixed time: the maximum permitted
rise or fall time is 10 ns/V × VCC. At VCC = 3.3 V the maximum permitted
input transition (10 % to 90 % is not the stated definition; TI defines it
as the rate of the input voltage swing) is **33 ns**. This is the
manufacturer's maximum permitted Δt/ΔV at 3.3 V for every rev-B LVC input
in the B_clk and B_latch first stages.

### SN74LVC165A at 3.3 V (B_clk receiver CLK; B_latch receiver SH/LD)

SCLSA16 (May 2024), "5.3 Recommended Operating Conditions", −40..125 °C:

| Parameter | Row condition | Value |
|---|---|---|
| VCC operating | "Operating" | 1.1 V .. 3.6 V (3.3 V inside) |
| VI (input, overvoltage-tolerant) | "VI" | 0 V .. 5.5 V |
| Δt/Δv input transition rise/fall rate | (single row, all VCC) | **10 ns/V** |
| TA | – | −40 .. 125 °C |

The 165A has **no VIH/VIL row** in the ROC table (it uses the dynamic
input levels in "5.8 Noise Characteristics"): VIH(D) = 2.0 V, VIL(D) =
0.8 V at VCC = 3.3 V, CL = 50 pF, TA = 25 °C. These are the dynamic
thresholds; the DC VIH/VIL are not separately published for the 165A at
3.3 V (the 10 ns/V rate and the 0..5.5 V VI range are the DC guarantees).

### Input clamp / operating voltage — distinction (not abs-max as functionality)

**Operating (functional) input voltage range** — the range over which the
device is *guaranteed to function correctly as a logic device* (ROC
"VI" row): **0 V .. 5.5 V** for every rev-B LVC device, at any valid
VCC (1.65..5.5 V). This is the overvoltage-tolerant input range; inputs
may go as high as 5.5 V while VCC is anywhere in 1.65..5.5 V and the
device still meets its logic-level and timing specs.

**Absolute maximum input voltage** — the stress limit beyond which
permanent damage may occur (AMP "VI" row): **−0.5 V .. 6.5 V** for
every rev-B LVC device. The datasheet note reads: "The input
negative-voltage and output voltage ratings may be exceeded if the input
and output current ratings are observed" (IIK = −50 mA for VI < 0).
This is a *stress rating, not a functional guarantee*: operation between
5.5 V and 6.5 V (or below −0.5 V) is not covered by any functional spec
and may damage the device if the clamp current exceeds ±50 mA.

**Input clamp diode behaviour:** the LVC input has a clamp diode to GND
(for VI < 0) but **no clamp diode to VCC** (for VI > VCC) — this is why
the input is overvoltage-tolerant to 5.5 V/6.5 V. The GND-side clamp is
limited to IIK = −50 mA (AMP). At VCC = 3.3 V, an input driven to 5.5 V
(forward-biases no diode, since there is no VCC clamp) is within the
operating range; an input driven below 0 V forward-biases the GND clamp
and must stay within −50 mA.

**Contrast with the SN74HC161DR (U109) at 3.3 V:**

| Parameter | HC161 (SCLS297D) | Rev-B LVC devices |
|---|---|---|
| Operating VCC range (ROC) | 2 V .. 6 V (3.3 V **below min**) | 1.65 V .. 5.5 V (3.3 V inside) |
| Operating VI range (ROC) | 0 V .. VCC (= 0..3.3 V at 3.3 V) | 0 V .. 5.5 V (overvoltage-tolerant) |
| Absolute max VCC (AMP) | −0.5 V .. 7 V | −0.5 V .. 6.5 V |
| Absolute max VI (AMP) | 0 V .. VCC + 0.5 (no separate VI row; note 1: input/output ratings may be exceeded if current ratings observed) | −0.5 V .. 6.5 V |
| Input clamp IIK (VI < 0 or VI > VCC) | ±20 mA (AMP) | −50 mA (VI < 0 only; no VCC clamp) |
| Δt/∆v at 3.3 V | **not published** (2 V: 1000 ns; 4.5 V: 500 ns; 6 V: 400 ns) | **10 ns/V** (33 ns at 3.3 V) |
| VIH at 3.3 V | **not published** (2 V: 1.5 V; 4.5 V: 3.15 V) | 2 V (DC) / 2.0 V (165A dynamic) |
| VIL at 3.3 V | **not published** (2 V: 0.5 V; 4.5 V: 1.35 V) | 0.8 V (DC) / 0.8 V (165A dynamic) |

**Functional consequence for B_clk / B_latch first stages:** the rev-B
LVC receivers (126/125/165A/2G74/2G08/2G32/1G04) are all guaranteed to
function at VCC = 3.3 V ± 0.3 V with inputs in 0..5.5 V, transitions
≤ 33 ns (10 ns/V at 3.3 V), VIH = 2 V, VIL = 0.8 V, at −40..+125 °C
(DCT/DBVR grade). The HC161 (U109) on the same B_clk net is **not**
guaranteed to function at 3.3 V (below its 2 V ROC minimum; no 3.3 V
column; no Δt/Δv, VIH, VIL published at 3.3 V). The clamp/operating
voltage distinction above applies to the LVC devices as functional
guarantees; for the HC161 the AMP row (−0.5..7 V) is the only
guarantee at 3.3 V and it is a stress rating, not a functional one.

## Pending / out of scope for this session
- Routed two-layer candidate file does not exist in the tracked project
  (zero tracks in `isomorphic_tile.kicad_pcb`); another worker owns it.
  DRC/SI checks against that file are not executable here.
- U109 3.3 V measurement (oscilloscope on a built rev-A tile) would bound
  the unknown; no hardware access in this session.
- HC161 vendor IBIS model not present in `si/models/`; SI verification of
  the RCO path is blocked.
