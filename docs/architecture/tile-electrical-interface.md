# Electrical interface — 18.36 mm two-board tile

**Status: design review.** The existing rev-B circuit and connector pinouts are
the reference. This document defines what the routed tile must demonstrate
before numerical operating limits can be published. Rev A is the hardware
reference; rev-B simulation and routing are comparison data.

## Four-pair routed candidate

The current two-layer trial is
`hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_normfix.kicad_pcb`.
It is a design candidate, not a fabrication release. KiCad 10 DRC with zone
refill reported zero errors, zero unconnected items and 30 footprint-library
mismatch warnings. The warnings are not suppressed: the remaining differences
include pad geometry and intentional connector footprint edits. Check actual
component land patterns and finished hole sizes before fabrication.

The edge connector MPNs include ten- and eight-position parts used with
shorter footprints; cutting down three connectors is assumed, not physically
validated. The six- and eight-position alternatives and the connector hole
tolerances still require confirmation. Some component references are hidden on
the silkscreen, including J103, J110 and J115. SN74HC161DR timing at 3.3 V,
clock signal integrity and the mechanical stack remain unverified in hardware.
No operating-frequency limit or manufacturing signoff is implied.

## Fixed interface

- Nominal supply is 3.3 V, with VCC on pin 1 of each edge connector and ground
  on the pins listed in the [edge-connector pinout](protocol.md#signals-between-tiles).
  The edge connectors mate directly, top to bottom and left to right. The key
  board receives power and ground through the stacking connectors.
- Each mated edge link has **one direct ground-to-ground contact**: pin 6
  for left/right, or pin 8 for top/bottom. Other ground-designated pins at
  only one end of the link implement presence sensing at the other end;
  they are not parallel ground returns.
- A source at the bottom connection drives `B_clk` and `B_latch` and receives
  `B_data`. The tile forwards clock and selects returning data according to
  the existing [frame and topology contract](protocol.md#inside-a-tile).
  The bottom and right clock pins are one shared input net and must not be
  actively driven against one another. Rev B splits each outbound data and
  latch pair with separate series resistors at the common driver; assess
  both load branches when both links are mated.
- The [rev-A fabrication BOM](../../hardware/fabrication/rev-a/bom.csv)
  identifies the parts fitted to rev A. Use the exact MPN fields in
  `hardware/kicad/tile/` for rev B. In particular, rev B retains the
  SN74HC161DR at U109; the SN74LV161A timing model is a separate comparison.

## Reference checks

A fresh KiCad netlist export of rev B matches the 68 revision-A reference
nets after collapsing the seven added series resistors and omitting the
nine added local decoupling capacitors. Compare the new tile directly with
rev B without those exceptions.

The [candidate schematic](../../hardware/kicad/tile-18mm-2l/tile_18mm_2l.kicad_sch)
matches rev B in KiCad's Toolport netlist view: **83 components and 75 nets**.
The direct netlist comparison used no exceptions. Candidate schematic ERC
has no errors and three warnings in the same categories as rev B. This
verifies the schematic baseline; it does not verify any placement or
routing.

A fresh, all-severity KiCad check of the tracked rev-B project found no errors,
opens or schematic-parity issues. There were three ERC warnings and 99 DRC
warnings. Sixteen DRC warnings concern copper connection widths, including
the counter reset, U107 enable and key-board ground. Review those areas in
the new routing; do not use the presence of the warnings in the reference
as a waiver.

The final tracked rev-B `B_clk` tree contains **147.34 mm** of planar copper
(107.04 mm on F.Cu, 40.30 mm on B.Cu), with three vias and six IC inputs.
The connector-to-connector path is **53.49 mm**; it becomes a branch to an
open connector when the other input is unmated. The longest planar route
from J103.2 to an IC is **93.48 mm** (U101.2); from J104.2 the longest is
**97.82 mm** (also U101.2). Use both feed directions in the candidate
review. These lengths come from the copper, exclude barrel traversal,
and are not propagation-delay measurements.

The first-stage latch receiver U106 (SN74LVC2G32) specifies **VIH ≥ 2.0 V**,
**VIL ≤ 0.8 V**, and **Δt/ΔV ≤ 10 ns/V** at 3.3 V ±0.3 V. Check on
the receiver-local waveform, including any plateau near threshold. The
clock loads include the SN74HC161DR, so the U106 numbers cannot serve
as limits for the entire tile.

Review the `B_clk` high-impedance interval separately from actively driven
edges. The R109 10 kΩ pull-up establishes the idle level, but cannot be
assumed to produce a clean clock transition if a driver releases the
line low. For example, a lumped 30–40 pF load would take about
**0.20–0.26 µs** to rise from 0.8 V to 2.0 V at 3.3 V. This is a
first-order sensitivity estimate, not an extracted load. Test that the
turnaround does not let the passive edge become an unintended clock at
any live receiver.

The rev-B routed distance from driver to series resistor is **2.49–3.82 mm**
across R201–R207. Keep that short placement in the new layout. Model the
un-terminated internal branches too: the driver-to-U102 data path is
**33.29 mm** and the driver-to-U105 latch path is **35.85 mm** in rev B.
They are on the driver side of the series resistors and their receiver
behavior cannot be inferred from the outbound branch alone.

## Limits to establish

Measure or model voltages relative to the receiver's local ground. State the
voltage, temperature, loading and connector conditions for every reported
limit. Use guaranteed device limits where available and label typical models
and estimates separately.

For analysis at 3.3 V ±0.3 V, apply the range **at the IC supply pins**.
Budget the loss and noise between the tile connector and those pins before
specifying the connector limits. Separate static current, activity-dependent
average current, and short switching transients: a quiescent-current estimate
cannot size the decoupling loop or bound receiver-local ground movement.

| Limit | Review evidence required |
|---|---|
| Supply range at the edge and at the ICs | DC drop in VCC and ground, and rail disturbance at the worst-affected devices during simultaneous switching. Include the shared contacts, stacking connection, effective ceramic capacitance under bias and C105's capacitance and ESR. |
| Input high/low levels and permitted edge rates | Receiver thresholds, input transition limits, voltage excursions and threshold recrossings. Sweep rising and falling edge rates separately from shift-clock rate, for isolated edges and bursts. |
| Clock high/low and latch timing | Minimum pulse widths at all affected pins, latch assertion width, latch release to first useful clock, and skew from the connector to the devices. Include propagation over the path that supplies the first data bit. |
| Data timing and output loading | Output levels, allowable load and input-to-output delay bounds for the selected path, including receiver setup/hold and data validity through the top-to-left handoff. Check for unintended clock edges, overlapping enables and floating intervals. |

## Stack-up decision

Start with two copper layers on both boards. Review filled copper over the
actual fabrication stack-up, with the rev-B BOM and pinouts held fixed:

The [fabricator review](../../hardware/experiments/simple-tile/checkpoints/two-layer-fab-stackup.md)
supports a nominal 1.6 mm, 1 oz two-layer trial with 0.20 mm trace/clearance
and 0.60 mm via pads with 0.30 mm drills. Start `B_clk` at 0.30 mm over
continuous bottom ground and use wider trunk sections only where useful.
The trial trace over a thick core will not reproduce the old 55 Ω geometry;
use the actual copper and stack-up for the electrical check.

1. Verify schematic parity, connectivity and DRC. Review the new pitch and
   connector fit independently of the rev-A placement-invariants check.
2. Inspect IC decoupling loops and critical signal returns, including the
   `B_clk` fanout, connector exits and layer transitions. Follow the return
   current through the mating connector as well as on the board. Ground
   stitching alone does not bridge different reference nets.
3. Check power and timing under identical conditions before comparing stack-ups.
   Keep two layers where the routed design meets the limits. If a problem
   remains after placement or routing changes, use four layers only if the
   comparison shows that they fix the problem. A part-data or connector limit
   that affects both stack-ups remains open.

The final review must record the selected stack-up and which electrical
limits are supported by component guarantees, by layout models, or still
await measurement. No maximum clock rate or input edge-rate range is
qualified for the new tile yet.

## Mechanical assumptions for electrical review

Assume straight-line insertion along each connector's mating axis, with
neighbouring tiles or rows freed as needed. A fixed horizontal and vertical
neighbour cannot both be engaged by one rigid straight-line insertion.
Review the assembled stack and a plausible sequence (for example, build
rows first and align the row offset before mating vertically). Do not
count pin flex as alignment tolerance. Include board spacing, connector
pin and body tolerances, and the clearance under the key board. The
electrical model assumes fully engaged contacts; partial mating is a
different condition.

## Review evidence

- [Power, decoupling, and reference waveforms](../../hardware/experiments/simple-tile/checkpoints/two-layer-power-integrity.md#reviewer-findings):
  actual routed rev-B geometry and sensitivity runs. The return simulation
  does not substitute for connector or assembled-board measurements.
- [Parts and timing](../../hardware/experiments/simple-tile/checkpoints/two-layer-parts-timing.md#reviewer-findings):
  verified ordering codes, datasheet conditions, and the U109 3.3 V timing
  gap. U109 is unchanged.
- [Connectors and bulk capacitor](../../hardware/experiments/simple-tile/checkpoints/two-layer-part-fit.md#reviewer-findings):
  exact-count connector options, mechanical assumptions, and candidate
  capacitor evidence. The rev-B C105 MPN remains open.

Once the routed candidate is available, compare its schematic netlist
directly against the tracked rev-B netlist, review KiCad's full ERC/DRC
reports and warning categories, and extract both clock feed paths from
the candidate itself. Keep the stack-up decision open until those
candidate checks can be reviewed together.
