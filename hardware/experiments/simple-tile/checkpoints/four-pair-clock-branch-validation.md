# `/tile/B_clk` true-branch SI audit (follow-up) — `tile_18mm_4x4_connectorfix.kicad_pcb`

Status: DONE (read-only design audit; no board writes; scratch only in `/tmp/opencode/clkbranch/`)
Scope: follow-up to `four-pair-routed-timing.md`, requested branch-aware re-model of `/tile/B_clk`:
model the **actual branched routed topology** (not a straight tap chain), include the **inactive
connector stub**, and replace the near-zero source resistor with the **evidenced 33 Ω case**
(neighbouring-tile forwarded clock) plus an explicit 0 Ω sensitivity bound. Same board family:
B_clk copper is byte-identical on `u107repair` / `connectorfix` / `silkfix` (195 items
segments+arcs+vias, normalized-content MD5 `0b9b7e9b3c27d76720825c7e13fbc796` on all three), so
everything here applies to those boards too. All numbers below are **model output under labeled
approximations, not measured or guaranteed board performance**. No Fmax is derived anywhere.

## Reviewer qualification — what this model is and is not

* The copper topology is **measured** (exact extraction from the board file; see below).
* The electrical model is **lossless** transmission-line approximation + typical TI IBIS-lite
  driver/receivers. Lossless = upper bound on ringing duration; real copper/dielectric loss damps
  ringing, so real re-crossing counts are fewer than modelled (overshoot/doubling less affected).
* **Z0 is swept 80/110/140 Ω as sensitivity only — NOT an impedance spec.** No field solve was done.
  Analytic bracket from `four-pair-routed-timing.md`: bare microstrip ~133–163 Ω, CPWG with pour
  ~60–90 Ω. The true value depends on the 2-layer stackup and pour clearance.
* **The off-board source is UNKNOWN for a direct controller connection and is NOT modelled.**
  It is not equated with 0 Ω. Two explicit source cases are simulated:
  * `Rs = 33 Ω` — neighbouring-tile forwarded clock, evidenced by rev-B `R201/R202 = 33 Ω`
    (RC0603FR-0733RL) in series with `/tile/L_clk` and `/tile/T_clk` (both this board and rev-B
    `isomorphic_tile.kicad_pcb`). In the real inter-tile link this resistor sits on the *other*
    tile behind its connector and a cable; **the cable/connector L and C are NOT modelled**.
  * `Rs = 0 Ω` — explicit lower-bound sensitivity only (driver's intrinsic IBIS Rout only;
    stand-in 1 mΩ in the deck). Not a model of any known source. The prior audit's near-zero
    added source resistance corresponds to this case.
* 74HC161 (U109) at 3.3 V is off-AC-datasheet: its input capacitance and switching threshold are
  **unvalidated**. C_in is bracketed 3.34 pF (LVC proxy) vs 10 pF (HC datasheet-typical class);
  thresholds are counted at generic-HC 0.7/0.3·VCC = 2.31/0.99 V and margins are additionally
  quoted against 1.65 V (typical switching point) and 2.0/0.8 V (LVC). **No number is substituted
  for real HC161 3.3 V timing — no Fmax claim is made.**
* 350 kHz and 20 MHz appear only as **representative edge patterns** (isolated edges; 25 ns
  edge-to-edge burst), not specs.

## Evidence — net mapping and connections (verified on the board, cross-checked vs rev-B)

`/tile/B_clk` pads on `tile_18mm_4x4_connectorfix.kicad_pcb` (identical mapping on rev-B):

| Pad | Position mm | Part / pin | Function (verified) |
|---|---|---|---|
| J103.2 | (9.78, 90.61) | Conn_BOTTOM | external clock entry (source point) |
| J104.2 | (36.90, 72.875) | Conn_RIGHT | external clock entry (source point) |
| R109.2 | (16.955, 70.69) | 10k RC0603FR-0710KL | pull-up to VCC (pad 1 = VCC, verified) |
| U101.2 | (−14.45, 64.025) | SN74LVC2G126DCTR pin 2 | input 1A (out pin 6 = `/tile/L_clk_drv` → R201 33 Ω) |
| U103.2 | (13.275, 77.975) | SN74LVC165ADR pin 2 | CP clock input (symbol pin name `CP`, verified in `tile.kicad_sch`) |
| U104.2 | (−4.025, 77.775) | SN74LVC165ADR pin 2 | CP clock input |
| U107.2 | (18.50, 65.275) | SN74LVC2G125DCTR pin 2 | input 1A (out pin 6 = `/tile/T_clk_drv` → R202 33 Ω) |
| U108.1 | (19.00, 82.025) | SN74LVC2G74DCTR pin 1 | clock input `C` (symbol pin name, verified) |
| U109.2 | (25.075, 68.225) | SN74HC161DR pin 2 | CK (symbol `74xx_IEEE:74LS161` pin 2 name `CK`, verified) |

kicad-cli netlist export is sandbox-blocked in the flatpak, so U101/U107 pin *directions* are
inferred from the part logic (2G126/2G125 pin 2 = input, pin 6 = output); pin *names* above are
from the schematic symbol definitions. U101.6→`/tile/L_clk_drv` and U107.6→`/tile/T_clk_drv`
through 33 Ω = the forwarded-clock precedent used to justify the Rs=33 source case.

## True routed topology (measured)

Extraction: direct s-expression parse of the board (`(net "/tile/B_clk")`), split-edge copper
graph (segment endpoints + T-projections + crossing splits + via bridges + pad-shape bridging,
0.02 mm node snap) **plus a shape-overlap merge pass** — KiCad connects copper by shape overlap,
not just endpoints. Three joins exist that endpoint-only extraction misses (false "open islands"):
seg-seg 0.141 mm at (20.9,66.8)↔(21.0,66.7), seg-seg 0.100 mm at (27.3,74.8)↔(27.4,74.8),
via-annulus 0.300 mm at (20.7,66.7)↔(21.0,66.7). After merging, the net is ONE connected component
(matches DRC 0 opens). Item counts: 182 segments, 0 arcs, 13 vias, 180.068 mm planar total
(F.Cu + B.Cu; 17 tiny in-pad fragments 3.84 mm excluded from the electrical tree — they cannot
carry wave propagation).

Macro topology after contracting 0-length joins: a **tree** (cycle rank 17 = only the in-pad
fragments) with 5 junctions and 13 real limbs (176.23 mm). 13 vias = 11 mid-limb layer
transitions + 2 at junction nodes (JC, JE), self-consistent.

### Limbs (ordered per-layer runs)

| limb | total mm | runs along limb |
|---|---|---|
| U104.2 – J103.2 | 34.62 | F:3.56 + B:9.13 + F:21.92 |
| U104.2 – U101.2 | 26.75 | F:1.71 + B:22.38 + F:2.66 |
| U103.2 – JB | 20.70 | F:4.74 + B:2.84 + F:13.12 |
| JC – JA | 19.43 | B:4.40 + F:15.03 |
| R109.2 – JE | 15.91 | F:1.13 + B:14.78 |
| U107.2 – JE | 14.31 | F:2.84 + B:11.47 |
| J103.2 – JA | 12.98 | F:12.98 |
| JB – JA | 8.92 | F:3.92 + B:4.90 + F:0.10 |
| JC – J104.2 | 7.57 | B:7.57 |
| JD – U109.2 | 7.00 | F:7.00 |
| JD – JC | 5.95 | F:5.95 |
| U108.1 – JB | 1.89 | F:1.89 |
| JD – JE | 0.20 | F:0.20 |

Junctions (board coordinates): JA = J(20.70,89.90), JB = J(17.40,82.70), JC = J(32.10,78.30),
JD = J(27.60,74.80), JE = J(27.40,74.80). All degree 3.

### Topology facts that the linear-chain model got wrong

* **J103.2 is a pass-through node**, not a chain end: it hangs on JA with one limb toward the
  junctions and one 34.62 mm limb to U104.2, which itself passes through to U101.2. The
  J103→U104→U101 side is one long branch; U103/U108 and U109/U107/R109 hang on two other branches.
* **J104.2 is a true stub end** (7.57 mm B.Cu limb off JC). When driving from J103 the whole
  J103→JA→JC→J104 path (39.98 mm) is an **open-ended stub** with the connector pad at its end —
  included as a real branch in the model (open, no load), unlike the prior audit.
* Driving from J104, the J103.2 node and the U104/U101 branch beyond it are likewise open/loaded
  copper at the end of the tree; the wave reaches U101 only *through* the J103.2 node.

### Pad-to-pad geodesics (true copper-graph distances, mm / vias)

| from ↓ | U108.1 | U104.2 | U103.2 | U109.2 | U107.2 | R109.2 | other conn | U101.2 |
|---|---|---|---|---|---|---|---|---|
| J103.2 | 23.79 / 2 | 34.62 / 2 | 42.59 / 4 | 45.36 / 2 | 52.87 / 4 | 54.47 / 4 | 39.98 / 1 | **61.36 / 4** |
| J104.2 | 37.81 / 3 | 74.60 / 3 | 56.61 / 5 | 20.52 / 1 | 28.03 / 3 | 29.64 / 3 | 39.98 / 1 | **101.35 / 5** |

Source-path composition (through junctions) — e.g. from J104.2 to U101.2:
J104.2 → JC → JA → J103.2 → U104.2 → U101.2 (101.35 mm); from J103.2 to U109.2:
J103.2 → JA → JC → JD → U109.2 (45.36 mm).

## SI model (ngspice 44.2, IBIS-lite of real TI parts)

Deck: the full 13-limb tree as distributed **lossless LC ladder** (2 mm sections, 6 ps/mm;
Z0 sets L/C per section), both connector nodes present in every run:

* Driver at the entry pad: TI SN74LVC2G126 output model `LVC2G126_OUT_33` (typical column;
  C_comp 5.79 pF; GND/Pulldown/Pullup tables; ramp-derived 0–100 % tr = 751.7 ps, tf = 595.0 ps),
  package L 1 nH (si_lib precedent), then explicit source Rs to the entry pad.
* Loads: 5× LVC input `LVC2G125_IN_33` (C_comp 3.34 pF + GND clamp, **no VCC clamp** — LVC inputs
  are 5 V tolerant, overshoot genuinely unclamped) at U101/U103/U104/U107/U108; U109 = HC proxy
  (C_in bracket 3.34/10 pF; GND clamp proxied from the LVC IBIS — no HC161 IBIS exists, labelled
  approximation). R109 10 kΩ pull-up to VCC at its measured position. Inactive connector = open.
* Thresholds for counting: LVC VIH = 2.0 V / VIL = 0.8 V; U109 generic-HC 2.31/0.99 V.
  Per-edge, per-polarity counting: each commanded edge gets its own time window up to the next
  commanded edge; up-VIH and down-VIL crossings counted **separately**; expected counts are
  1/0 for a rise and 0/1 for a fall; any excess is a spurious event and is classified by
  waveform (VIL runt = down-up-down around VIL; VIH chatter = down-up-down around VIH).
* Patterns: `edge` = one isolated rise + one isolated fall 100 ns apart (represents the 350 kHz
  case, whose 1.43 µs half-period is ≫ any settling time in the tree); `burst20` = 2 rises + 2
  falls at 25 ns edge-to-edge (represents 20 MHz edge interaction). Representative only.

**T-line deck does not converge in this ngspice build**: the same tree modelled as lossless
T-elements timed out twice (600 s ngspice-level, then 700 s harness-level) — documented, no
results taken from it. The LC-ladder deck converges and is validated below. Trapezoidal ringing
is controlled by cross-checking method=gear and finer discretization (below).

### Solver validation (same case J103/Rs=33/Z0=110/edge unless noted)

| check | result |
|---|---|
| ladder 1 mm/5 ps cap vs 2 mm/10 ps cap (0–200 ns) | max ΔV per node ≤ 7 mV at loads, 20.6 mV at J104 stub; identical threshold-crossing counts; event times within 4 ps |
| timestep halving (2 mm ladder, 10 ps → 5 ps cap) | identical per-edge counts; extrema within 2 mV |
| method trap vs gear (nominal case) | identical per-edge counts; extrema within 1 mV |
| method trap vs gear (worst-ringing case J103/Rs=0/Z0=140/edge) | identical counts (U104/U101 double VIL-down in both); undershoot −0.214 V trap vs −0.218 V gear → trapezoidal ringing is not driving the events |
| trap vs gear, fine ladder (1 mm/5 ps, burst20 0–60 ns) | max ΔV ≤ 7.6 mV (J104 stub), ≤ 2.2 mV at loads |
| U109 C_in bracket 3.34 pF vs 10 pF (J103/Rs=0/Z0=140/edge) | identical event counts; overshoot 45.1 % vs 40.1 %, undershoot −0.16 vs −0.21 V (coupled tree: the U109 load C measurably shifts other nodes' extremes) |
| counting cross-check | all matrix rows re-derived from saved waveforms by two independent counters (window counter + excursion detector) agreeing |

Known artifact, excluded: the fine-ladder burst20 validation case was intentionally run with a
60 ns window (benchmark of the fine config); its last-edge windows (`fall@80n`) are empty and
print `nan`/`MISSdn` — truncated-window artifacts, not physics. Its usable windows (rise@5n,
fall@30n, rise@55n) agree with the coarse runs.

## Results matrix

All rows: lossless LC-ladder model output. `spur` = number of (load, edge) windows with excess
threshold crossings; `over%` = worst load overshoot (% of 3.3 V); `under` = worst undershoot (V).
Full per-edge records in scratch (`/tmp/opencode/clkbranch/out/results_{A,B,CD}.json`).

### Core matrix (batch A: nominal tr 0.75 ns)

| entry | Rs | Z0 | pattern | spur | over% | under V | events (load@edge/type) |
|---|---|---|---|---|---|---|---|
| J103 | 0 | 80 | edge | 2 | 17.1 | −0.94 | U104,U101@rise VIH-chatter |
| J103 | 0 | 110 | edge | 3 | 31.0 | −1.03 | U101@rise chatter; U104,U101@fall VIL runt |
| J103 | 0 | 140 | edge | 2 | 40.1 | −1.07 | U104,U101@fall VIL runt |
| J104 | 0 | 80 | edge | 0 | 11.2 | −0.79 | — |
| J104 | 0 | 110 | edge | 0 | 18.0 | −0.84 | — |
| J104 | 0 | 140 | edge | 0 | 25.2 | −0.89 | — |
| J103 | 33 | 80 | edge | 3 | 1.4 | −0.05 | U104,U101,U109@fall VIL runt |
| J103 | 33 | 110 | edge | 2 | 2.2 | −0.09 | U104,U101@fall VIH chatter |
| J103 | 33 | 140 | edge | 0 | 3.3 | −0.13 | — |
| J104 | 33 | 80 | edge | 0 | 2.9 | −0.07 | — |
| J104 | 33 | 110 | edge | 0 | 3.4 | −0.07 | — |
| J104 | 33 | 140 | edge | 2 | 3.6 | −0.17 | U103,U108@fall VIL runt |
| J103 | 0 | 80 | burst20 | 4 | 17.1 | −0.95 | U104,U101@both rises chatter |
| J103 | 0 | 110 | burst20 | 6 | 31.7 | −1.04 | U101@rises chatter; U104,U101@falls runt |
| J103 | 0 | 140 | burst20 | 4 | 41.2 | −1.07 | U104,U101@falls VIL runt |
| J104 | 0 | 80 | burst20 | 0 | 13.2 | −0.85 | — |
| J104 | 0 | 110 | burst20 | 0 | 18.0 | −0.85 | — |
| J104 | 0 | 140 | burst20 | 0 | 26.8 | −0.89 | — |
| J103 | 33 | 80 | burst20 | 6 | 1.8 | −0.05 | U104,U101,U109@falls VIL runt |
| J103 | 33 | 110 | burst20 | 4 | 2.2 | −0.10 | U104,U101@falls VIH chatter |
| J103 | 33 | 140 | burst20 | 0 | 3.3 | −0.14 | — |
| J104 | 33 | 80 | burst20 | 0 | 4.1 | −0.11 | — |
| J104 | 33 | 110 | burst20 | 2 | 3.4 | −0.17 | U104,U101@fall VIL runt |
| J104 | 33 | 140 | burst20 | 4 | 5.3 | −0.20 | U103,U108@falls VIL runt |

### Edge-rate bracket (batch B: Z0 = 140 Ω, tr = 0.50 ns / 1.50 ns)

| entry | Rs | tr ns | pattern | spur | over% | under V | events |
|---|---|---|---|---|---|---|---|
| J103 | 0 | 0.50 | edge | 2 | 41.3 | −1.09 | U104,U101@fall VIL runt |
| J103 | 0 | 1.50 | edge | 2 | 36.0 | −1.01 | U104,U101@fall VIL runt |
| J104 | 0 | 0.50 | edge | 0 | 27.8 | −0.92 | — |
| J104 | 0 | 1.50 | edge | 0 | 19.4 | −0.85 | — |
| J103 | 33 | 0.50 | edge | 2 | 4.2 | −0.15 | U104,U101@fall VIH chatter (dips 1.632/1.602 V) |
| J103 | 33 | 1.50 | edge | 0 | 1.1 | −0.04 | — |
| J104 | 33 | 0.50 | edge | 3 | 4.1 | −0.18 | U103,U108,U107@fall VIL runt |
| J104 | 33 | 1.50 | edge | 0 | 2.2 | −0.12 | — |
| J103 | 0 | 0.50 | burst20 | 4 | 42.1 | −1.09 | U104,U101@falls VIL runt |
| J103 | 0 | 1.50 | burst20 | 4 | 36.0 | −1.02 | U104,U101@falls VIL runt |
| J104 | 0 | 0.50 | burst20 | 0 | 28.9 | −0.92 | — |
| J104 | 0 | 1.50 | burst20 | 0 | 22.1 | −0.87 | — |
| J103 | 33 | 0.50 | burst20 | 0 | 4.2 | −0.16 | — (in-burst reflection state differs; no chatter) |
| J103 | 33 | 1.50 | burst20 | 0 | 1.1 | −0.05 | — |
| J104 | 33 | 0.50 | burst20 | 6 | 6.3 | −0.22 | U103,U108,U107@falls VIL runt |
| J104 | 33 | 1.50 | burst20 | 0 | 3.4 | −0.14 | — |

### U109 input-cap bracket (batch C: J103 entry, Rs=0, Z0=140, C_in = 3.34 pF vs 10 pF default)

| case | spur | over% | under V | events |
|---|---|---|---|---|
| edge, C_in 3.34 pF | 2 | 45.1 | −0.97 | U104,U101@fall VIL runt (same class as 10 pF row) |
| burst20, C_in 3.34 pF | 4 | 45.1 | −0.97 | U104,U101@falls VIL runt (same class) |

Event counts are insensitive to the U109 C_in bracket; peak voltages shift by up to ~60 mV
(overshoot 45.1 % vs 40.1 %, undershoot −0.97 vs −1.07 V) because the loads are coupled through
the tree. The U109 *threshold* remains unvalidated regardless (see margins quoted below).

### Event classes and severity (measured on the saved waveforms)

Every spurious event was classified by waveform and its critical voltage measured:

1. **VIL runt** (commanded fall: below VIL, bounce above VIL ~0.35–1.22 ns, below again).
   Peak range across ALL cases: **0.800–1.295 V**. With Rs=33 the worst peak is 1.139 V
   (U109, J103/Z0=80); U103/U108 ≤ 0.996 V; U104/U101 ≤ 0.832 V; U107 ≤ 0.844 V.
   With Rs=0 (sensitivity): ≤ 1.295 V. **All peaks are below the typical LVC switching
   threshold (~1.65 V)**, so a typical input would not re-trigger, but all lie in the
   datasheet-undefined 0.8–2.0 V band (U109 events also above its 0.99 V generic-HC VIL).
2. **VIH chatter** (commanded fall: below VIH, re-cross above VIH ~0.92–1.06 ns, below again).
   Dip range 1.602–1.850 V (Rs=33) and 1.974–1.991 V at rises (Rs=0).
   **Critical corner: J103 entry, Rs=33, Z0=140, tr=0.5 ns → dips 1.602 V (U101) / 1.632 V
   (U104)** — i.e. below a typical ~1.65 V input threshold. A real input with that threshold
   would see fall-rise-fall at the commanded fall = a potential **false clock edge**. This is
   the only modelled case that crosses a typical switching threshold. At tr=1.5 ns the same
   corner is clean; at Z0=80/110 the dips (1.824–1.850 V) stay above it.
3. Overshoot: ≤ 6.3 % (Rs=33) / ≤ 42 % (Rs=0). Undershoot: ≥ −0.22 V (Rs=33) / to −1.09 V (Rs=0).

**Reading of the results (model-specific).** With the evidenced forwarded-clock source (33 Ω)
the tree is well damped at nominal edge rates: no modelled event crosses a typical input
threshold, and only noise-margin-band violations remain. The residual modelled hazard is
edge-rate- and Z0-dependent: fast 0.5 ns edges at the high (bare-microstrip) end of the
unvalidated Z0 bracket produce a VIH-chatter dip below the typical threshold at U101/U104
(J103 entry) and VIL runts at U103/U108/U107 (J104 entry). Since Z0 was not field-solved and
losses (which damp exactly these events) were not modelled, this corner is a **risk flag, not a
prediction**. For a direct controller source, nothing is predicted: its Rout/series-R/cable
inductance are unknown.

## Comparison with `four-pair-routed-timing.md` (what the linear model got wrong)

1. **Distances.** Chain/tap distances vs true copper geodesics from J103.2 (mm):
   U108 23.11→23.79, U104 34.62→34.62, U103 40.21→42.59, U109 43.33→45.36, U107 51.27→52.87,
   R109 52.67→54.47, U101 58.78→61.36. From J104.2: U109 18.80→20.52, U107 26.73→28.03,
   R109 28.14→29.64, U108 37.23→37.81, U103 54.33→56.61, U104 74.30→74.60, U101 98.46→101.35.
   The chain understated the far loads by up to 2.9 mm and, more importantly, forced all loads
   onto one straight line with no branch splits.
2. **Stub omission.** The linear model omitted the inactive-connector stub (39.98 mm open path
   for a J103-driven wave, of which 7.57 mm is the pure J104 limb beyond the JC split). The
   stub reflection is included here and visibly participates in the branch-reflection events
   (the U104/U101 chatter on the J103→U104→U101 branch coincides with the JC split reflection).
3. **Source resistor.** The prior deck used a near-zero added source resistance (test case) and
   its own reviewer note flagged this. This audit separates the cases: Rs=33 (evidenced) is far
   better damped (over ≤ 6.3 %, under ≥ −0.22 V, no typical-threshold crossings except the fast
   edge/Z0=140 corner) than the prior Rs≈0 results (over up to 42 %, under to −1.09 V, VIL runts
   to 1.295 V). The prior table's `2!`/`3!` spurious-crossing cells belong to the Rs≈0 class.
4. **Direct controller source.** Still UNKNOWN and deliberately not modelled; the prior audit's
   "0.01 Ω" style source must not be read as its characterization.

## Limitations / unvalidated assumptions (do not over-read)

1. Lossless lines → upper bound on ringing *duration*; real loss damps the runts/chatter further.
2. Z0 = 80/110/140 Ω sensitivity only. No field solve; 2-layer board with pours; true Z0 unknown.
3. Off-board source unknown (direct controller) or partially known (neighbouring tile: 33 Ω
   evidenced on the far side of a connector + cable whose L/C are NOT modelled). Rs=0 is a bound,
   not a source model. All entries are driven at the connector pad; connector contact resistance
   and mating inductance are not modelled.
4. Solid GND return assumed for every node; a broken/inductive 2-layer return would add L and
   worsen ringing. Return-path impedance not extracted.
5. IBIS-lite: linear-ramp switching (no [Rising/Falling Waveform] tables), typical columns,
   no package parasitics beyond 1 nH; adequate for ~0.5–1.5 ns edges on <10 cm interconnect but
   not a full IBIS simulation.
6. U109 = 74HC161 at 3.3 V: input C and switching threshold unvalidated (bracketed only);
   GND clamp proxied from LVC. HC161 AC timing at 3.3 V uncharacterized → **no Fmax**.
7. Thresholds are datasheet DC noise-margin values; real input switching thresholds (~1.65 V
   typical for LVC) are part-to-part spread and are quoted separately where it matters.
8. 350 kHz / 20 MHz appear only as representative edge patterns. No clock-rate claim.
9. In-pad copper fragments (3.84 mm) excluded from the electrical tree.
10. All results are this model's output. Nothing here is measured or guaranteed board
    performance.

## Reproduction (scratch, transient)

* `/tmp/opencode/clkbranch/extract.py` — board s-expression extraction of `/tile/B_clk`
* `/tmp/opencode/clkbranch/graph.py` — split-edge copper graph, shape-merge, macro tree, geodesics
* `/tmp/opencode/clkbranch/model_tree.py` — ngspice deck generator + per-edge crossing counter
* `/tmp/opencode/clkbranch/{summary,eventcat,glitch,render}.py` — result aggregation/event classes
* `out/results_{A,B,CD}.json`, `out/wave_*.txt` — per-case records and waveforms
* ngspice 44.2 in the `localhost/ngspice` container (`podman run --userns=keep-id -e HOME=/tmp
  -v /tmp/opencode/clkbranch:/work:Z -v .../hardware/si:/si:ro -w /work localhost/ngspice python3
  model_tree.py '<cases json>'`)
