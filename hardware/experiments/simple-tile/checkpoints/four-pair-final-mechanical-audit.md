# Checkpoint: four-pair-final-mechanical-audit (independent reviewer)

Status: COMPLETE (2026-12-05, UTC)
Started: 2026-12-05 (UTC)
Reviewer: independent read-only audit subagent (GLM, spawned by parent session)

## Scope (as delegated)

Independent read-only review of final PCB
`hardware/kicad/tile-18mm-4x4/tile_18mm_4x4_u107repair.kicad_pcb`
(two-layer 4x1x4 split; unchanged stepped key outline; 65x39 trial logic board).

Own ONLY this checkpoint file. No board writes, no new project scripts, no fab/commit/purchase.

Review items:
1. J103/J109 courtyard DRC error vs actual Würth envelope, and all neighboring-tile collisions.
2. Connector holes 1.0 mm vs manufacturer recommendations.
3. Key through-hole tails vs switch actual body and metal-clip uncertainty.
4. Exposed copper zones / zone islands.
5. Decoupling placements; C105 (6.3x7.7) vs key sockets.
6. Courier (DRC) error recommendation: library-correct fix or measured justification, no waiver/edits.

Parent's independently checked state (input, re-verified here): KiCad DRC 0 unconnected,
1 error (J103/J109 courtyard), 175 warnings.

## Methods / exact commands

- Board parsed directly (s-expression text, ad-hoc Python in `/tmp/opencode/audit4pair/`;
  artifacts kept there, nothing added to the project tree). Footprint blocks extracted by
  depth-tracking from each top-level `(footprint` line; local→board transform
  `board = (ax + px·cosθ + py·sinθ, ay − px·sinθ + py·cosθ)` (KiCad rotation convention).
- DRC reproduced independently:
  `env -u APPDIR -u APPIMAGE -u LD_LIBRARY_PATH flatpak run --command=kicad-cli org.kicad.KiCad pcb drc --output /home/marco/kicad-audit/drc_u107repair.rpt tile_18mm_4x4_u107repair.kicad_pcb`
  → **176 violations, 0 unconnected** = 1 error + 175 warnings (matches parent):
  1× courtyards_overlap (ERROR) + 83 silk_over_copper + 49 silk_overlap +
  2 silk_edge_clearance + 1 via_dangling + 40 lib_footprint_mismatch (all warnings).
- Library diffing against the installed KiCad runtime library
  `~/.local/share/flatpak/runtime/org.kicad.KiCad.Library.Footprints/x86_64/stable/a56ef6f.../files/footprints/`.
- Manufacturer drawings: Kailh `CPG151101S11-16` PDF fetched from kailh.com
  (`/tmp/opencode/audit4pair/kailh_cpg151101s11-16.pdf`, 11 pages), pages rendered with
  `pdftoppm` and read as images (page 1 engineering sheet: profile dims, sections A-A/B-B/C-C,
  RECOMMENDED PCB LAYOUT). Würth 4-pin vertical pair drawings verified from manufacturer
  datasheet mirrors (we-online PDF text via search index; DigiKey/Mouser/Bürklin product data
  corroborate).
- Continuity with prior reviews: footprint placement/orientation diff
  `flipfix` → `u107repair` shows **zero** changes to any connector (J*), switch (SW*), or
  Edge.Cuts geometry — only passives/ICs (C/R/U) moved. The neighbor-lattice conclusions of
  `four-pair-centered-geometry.md` / `four-pair-centered-review.md` therefore carry over.

## Findings

### 1. J103/J109 courtyard error — margin-on-margin artifact; real bodies clear 0.98 mm

DRC error (only error): courtyards_overlap J103 @(12.32, 90.61) vs J109 @(15.84, 83.77).
Measured sliver: **x 14.07..14.09 (0.02 mm wide) × y 88.84..92.61 (~3.8 mm long)**.

Board-measured envelopes (board coords, from the file):

| | body (F.Fab kept on board) | courtyard on board |
|---|---|---|
| J103 (RA header 1x08, rot −90) | x[−5.78..12.64] y[90.29..92.11]; row end x=13.59 | x[−7.23..14.09] y[88.84..92.61] |
| J109 (vertical socket 1x04, rot 0) | x[14.57..17.11] y[82.50..92.66] | x[14.07..17.61] y[82.00..93.16] |

- **Real body-to-body gap: 13.59 → 14.57 = 0.98 mm.** No physical overlap of any kind.
- J109's courtyard is **stock-library identical** (body ±0.5 mm, the KiCad connector-library
  convention) — it is not in the lib_footprint_mismatch list.
- J103's copy is a **deliberate modification** (also J101, J102, J104 — the four RA edge
  connectors): stock courtyard trimmed from x[−1.77..10.54] to x[−1.77..2.00] local, and the
  F.Fab/F.SilkS body-overhang + pin-protrusion graphics deleted. The stock KiCad envelope
  matches the verified Würth drawing (61300811021: body local x[1.5..4.04] = 2.54 deep,
  row length 20.32, mating pins to x=10.04 = 6.0 stick-out; `two-layer-part-fit.md` (a)),
  so what was cut is exactly the part material that hangs over the board edge:
  J103 body front reaches board y=94.65 vs edge 93.23 → **1.42 mm overhang**; J104 body
  overhangs east edge by 1.31 mm; J101/J102 socket mouths reach 7.3 mm past their edges
  (pads−10.03). This is the intended tile-to-tile interleave (mate model verified in
  `two-layer-part-fit.md`: pin tips at pads+10.04, socket mouth at pads−10.03, engagement
  6.17 mm into the 8.5-deep cups).
- The 0.02 mm kiss is therefore **courtyard margin (J103 body-end +0.5) against courtyard
  margin (J109 body −0.5)** — margin-on-margin, zero part material involved.
- Caveat worth recording: the trim does not merely exclude the overhang — 0.62 mm of
  in-board body (y 92.61..93.23) is also outside the trimmed courtyard. Any future part
  placed in that strip would collide with the J103 body without DRC noticing.
- Neighboring-tile collisions: none on this board beyond the J103/J109 courtyard kiss
  (all other courtyard pairs clear; DRC reports exactly one courtyards_overlap). The
  assembled-lattice protrusion clearances (0.62–0.73 mm) were verified in
  `four-pair-centered-review.md` on identical connector/outline geometry (unchanged, see
  Methods).

### 2. Connector drills 1.0 mm vs manufacturer recommendations

All connector pads on J101–J116 are 1.7×1.7 mm with **Ø1.0 mm finished drills**.

| Position | Part (as designed) | Rec hole (manufacturer drawing) | Verdict |
|---|---|---|---|
| J101/J102 (RA socket) | 613010143121 | Ø1.02 ±0.05 | 1.0 ≥ 0.97 min — **OK** (0.02 under nominal) |
| J103/J104 (RA header) | 61300811021 | Ø1.1 ±0.05 | **1.0 < 1.05 min — below the recommended band** |
| J109–J112 (vertical socket) | 61300411821 | Ø1.02 ±0.15 (drawing rev 002.001 2024-04-10, verified this session) | **OK** |
| J113–J116 (vertical header) | 61300411121 | Ø1.10 ±0.15 (drawing rev CPo 003.000 2023-01-08, verified this session) | inside band (0.95–1.25), **0.1 under nominal** |

- Pin fit math: 0.64 sq pin ±0.15 → corner diagonal 0.905 (nom) to **1.117 mm (max)**.
  A Ø1.0 hole accepts the nominal pin with ~0.048 mm/side but **cannot** accept a
  max-tolerance 0.79 sq pin. The manufacturer's own Ø1.1 nominal is itself below 1.117 —
  the rec band is the correct target, and J103/J104 at 1.0 are out of it.
- 4-pin pair existence + stock status verified (DigiKey 732-5317-ND / Bürklin 56F8154/56F8153):
  61300411121 = 4-pin vertical header (insulator 2.54±0.15, mating post 6.0±0.20, post
  3.0±0.20, overall pin 11.54±0.2); 61300411821 = 4-pin vertical socket (body height
  8.5±0.15, tails 3.1, contact 0.74±0.15, L 10.66). Same family numbers as the verified
  8-pin pair in `two-layer-part-fit.md` (b).
- Recommendation: widen J103/J104 drills to Ø1.1 (matches rec nominal; no other geometry
  changes). J113–J116 at 1.0 are permissible but 1.1 would match the drawing exactly.

### 3. Switch legs, hotswap socket envelope, "metal clip" — resolved against the Kailh drawing

Kailh CPG151101S11-16 (PG1511 hotswap socket, KH-PS-2206-43 rev A, ECN-2308-042), page 1:

- RECOMMENDED PCB LAYOUT (tolerance ±0.05): **two Ø3.00 holes at 6.35 × 2.54 offset**,
  SMD terminal pads 2.55 × 2.5 (offsets (2.55)/(2.5) reference dims), "Assembled on the
  bottom of PCB board".
- Vendored footprint `SW_Hotswap_Kailh_MX_1.00u_EdgeTrim` (keyswitch-kicad-library v2.3):
  leg holes **Ø3.05 at Δ(6.35, −2.54)** — spacing exactly matches the drawing; Ø3.05 sits at
  the +0.05 limit of the recommended Ø3.00±0.05 (clearance holes only — the legs are gripped
  by the socket contacts below, not by the holes). Pads 2.25×2.5 (pad 1 trimmed 0.3 for the
  board edge, documented in the footprint descr) and 2.55×2.5 match the drawing's 2.5/2.55.
  The Ø1.75 ×2 at ±5.08 and Ø4.0 center holes correspond to the standard MX switch
  alignment-pin/center hole set (stock KiCad `SW_Cherry_MX_1.00u_PCB` uses Ø1.7/Ø4.0 — the
  vendored values are the same convention, slightly more generous than stock).
- **Metal clip resolved:** the socket is a 2-part assembly — Nylon base + 2 copper-alloy
  terminals (gold contact area 1U" min, tin solder area 80U" min). The "clip" is the
  terminal's leg-gripping spring; Sections A-A/B-B/C-C show **closed-bottom U-cups**: the
  switch legs terminate inside the terminal cups and do **not** protrude below the socket.
  Below-board protrusion is the socket base itself, **2.54 ±0.1 mm** (side-view callout ⑬;
  plan 10.90±0.1 × 4.00±0.1; terminal width 1.20±0.1) — consistent with the KiCad 3D model.
- Consequence for the mated stack: below the key board B.Cu there is only (i) the four
  vertical header bodies (2.54±0.15) at the J113–J116 columns, with mating posts (6.0±0.20)
  continuing down into the socket cups, and (ii) the 12 hotswap sockets (2.54±0.1), whose
  10.9×4.0 plan rectangles are the only below-board footprints. Switch leg tails add nothing
  beyond the socket envelope. Switch envelope vs the 1.4±0.2 mm header-tail protrusion above
  key F.Cu was already reconciled in `four-pair-centered-geometry.md` correction v2.

### 4. Exposed copper / zones / islands — clean

- 4 zones, all GND-family (F.Cu GND + GND_T; B.Cu GND_T + GND), `connect_pads clearance 0.2`,
  fills present (18 filled_polygon segments), **island_removal_mode 0** (islands always
  removed; no `minimum_island_area` override) → no orphaned copper islands by construction.
- **184 vias, all 0.6/0.3, all tented** (zero `solder_mask`-opening tokens) → no exposed
  copper at vias.
- **Zero graphics on F.Mask/B.Mask** anywhere in the file → solder-mask apertures exist only
  at pads; no custom exposed-copper features.
- DRC: no copper-edge or clearance errors; the only via finding is 1 via_dangling *warning*
  — via on `Net-(U101-Pad1)` @(19.45, 66.85) F.Cu–B.Cu (local override noted in the report).
  Cosmetic unless that stub is intentional; worth a look before fab.
- The 83 silk_over_copper + 49 silk_overlap + 2 silk_edge_clearance warnings are silkscreen
  over the GND pours / clipped at edges — cosmetic only.

### 5. Decoupling placement; C105 in the mated stack

- All nine ICs have a 100 nF (Samsung CL10B104KB8NNNC) placed close to a VCC pin,
  center-to-center (pad-to-pad distance, board coords):

| IC (device) | VCC pin | nearest 100 nF | distance |
|---|---|---|---|
| U101 74LVC2G126 | 8 | C201 | 1.76 |
| U102 74LVC2G08 | 8 | C202 | 3.18 |
| U103 74LVC165A | 16 | C101 | 2.09 (C203 at 2.35 also adjacent) |
| U104 74LVC165A | 16 | C204 | 2.32 |
| U105 74LVC1G04 | 5 | C207 | 2.57 |
| U106 74LVC2G32 | 8 | C206 | 5.57 (worst; still local) |
| U107 74LVC2G125 | 8 | C102 | 2.05 |
| U108 74LVC2G74 | 7 | C208 | 2.18 |
| U109 74HC161 | 16 | C209 | 2.64 |

  11 × 100 nF for 9 ICs; worst-case 5.57 mm. No placement objection.
- C105 = CP_Elec_6.3x7.7 SMD (Ø6.3 × H7.7; rev-A MPN Würth 860040573004; rev-B pending
  selection per `two-layer-part-fit.md` (c)) at (−9.5, 62.5) rot 90 on logic F.Cu.
- Mated gap: socket 8.5±0.15 + header insulator 2.54±0.15 → **logic-F.Cu ↔ key-B.Cu gap
  ≈ 11.04 ±0.30 mm** (drawing-derived; the layout's ≈11.0 KiCad-model value sits in the
  verified usable window 5–15 mm, `two-layer-part-fit.md` (b)). Worst-case gap 10.74 mm.
- C105 vs the four header columns: nearest is the J111/J115 column (crty y ≥ 69.82) —
  C105 courtyard top at y 67.20 → **≥ 2.62 mm clear** in plan; other columns farther.
- C105 vs the hotswap-socket z-shadow: C105 centre maps to key coords (1.74, 4.67)
  (transform dx −11.24, dy +57.83). Its Ø6.3 body circle (y 1.52..7.82) sits **between**
  SW102's socket rect (bottom edge y −1.81; 3.33 mm clear) and SW103's socket rect
  (top edge y 10.09; 2.27 mm clear); all other sockets farther. So no socket, no leg, no
  clip is over C105 — the binding constraint is only the flat key-board underside at
  10.74..11.34 mm, vs C105 top 7.7 (8.0 with the ±0.3 case-height tolerance of the
  6.3×7.7 class): **≥ 2.74 mm clearance worst-case**. No collision. (For completeness:
  C105's circle does enter SW102's ±7.25 switch courtyard region, but that envelope is the
  switch body *above* the key board and is irrelevant below it.)

### 6. The DRC error — recommendation

The single courtyards_overlap error is a 0.02 mm margin-on-margin artifact of a deliberate,
correct-in-spirit footprint modification (excluding the edge overhang from J101–J104
courtyards), colliding with the stock 0.5 mm margin convention of J109's library courtyard.
Two clean resolutions, in order of preference:

1. **Library-consistent fix, no waiver:** re-generate the J103 courtyard (and identically
   J101/J102/J104) with the KLC-standard **0.25 mm** margin on the trimmed sides. J103's
   facing edge moves from x=14.09 (body-end 13.59 + 0.5) to 13.84, clearing stock J109
   (edge 14.07) by **0.23 mm**; if J109 is also re-margined to 0.25 (edge 14.32) the
   clearance is the **0.48 mm** figure already documented in
   `four-pair-centered-review.md`. Either way both courtyards still fully cover their
   on-board bodies (the trimmed sides exclude only the deliberate overhang, as today).
2. **Measured justification (if the footprints must not be touched):** record that the
   overlap is 0.02 mm × 3.8 mm of pure courtyard margin; real body clearance is 0.98 mm
   (J103 row end 13.59 → J109 body 14.57); no conductive or plastic part material lies
   within 0.48 mm of the sliver. Accept the single DRC error as a documented, measured
   exception.

A bare waiver without either the margin fix or the measured record is not recommended.

### lib_footprint_mismatch (40 warnings) — characterized

- **J101–J104 (4):** the deliberate edge-trim (courtyard + F.Fab + F.SilkS) described in
  finding 1. Expected, intentional.
- **R_0603 ×29, C_0603 ×3:** verified on R104/C206 — **zero** graphic or pad deltas; only
  the `${REFERENCE}` fab-text angle differs (unlocked text rotated with the part). Benign.
- **SOIC-16 ×3:** an older silk/fab library revision (pin-1 triangle at a different
  position, fab outline drawn as lines vs stock poly; courtyard identical). Cosmetic.
- **SSOP-8 ×1 (U106 only):** board copy verified **byte-identical** to the installed
  library in all graphics and pads (sibling SSOP-8s U101/U102 pass the same check; U106
  differs only in added Manufacturer/MPN fields). Checker quirk, cosmetic.

## Verdict

- One real DRC error, fully explained (finding 1/6), with a concrete no-waiver fix.
- One genuine spec deviation: J103/J104 drills Ø1.0 vs recommended Ø1.1±0.05 (finding 2) —
  recommend widening to 1.1; J113–J116 at 1.0 are inside the drawing band.
- No exposed-copper, island, or zone defects; all vias tented.
- Decoupling placement sound; C105 (6.3×7.7, ≤8.0 tall) clears the mated stack with
  ≥2.74 mm worst-case and is not under any connector column or socket z-shadow.
- Kailh hotswap "metal clip" question closed: terminals are closed-bottom cups inside the
  2.54±0.1 below-board envelope; legs do not protrude; vendored footprint matches the
  Kailh recommended layout (holes Ø3.05 vs rec Ø3.00±0.05, spacing exact).
- No hardware claims: all findings are drawing/file-level; assembly verification on
  physical tiles remains outstanding (as in the prior checkpoints).

## Progress log

- Board file parsed: 87 footprints (12x Kailh MX hotswap keys SW101-SW112,
  4x RA PinSocket J101/J102 + 4x RA PinHeader J103/J104-style edge connectors,
  4x vertical PinSocket J109-J112 + 4x vertical PinHeader J113-J116,
  5x SSOP-8, 3x SOIC-16, 1x SOT-23-5, C105 CP_Elec_6.3x7.7, 40x 0603, 2x 1206).
- Edge.Cuts = 16 gr_lines forming TWO closed loops:
  (a) stepped staircase key board (3 staggered rows of 4 keys, pitch 18.36 x 15.90,
      strips 15.9 mm tall); (b) 65 x 39 rectangle logic board
      (x -25.37..39.63, y 54.23..93.23).
- Assembly transform derived from connector pairs (J115->J111, J116->J112,
  J113->J109, J114->J110): identity rotation, dx = -11.24, dy = +57.83
  (key-board coords -> logic-board coords). Key board hovers over logic board
  when mated via the four 1x04 vertical pairs.
- Prior sourcing checkpoint `two-layer-part-fit.md` gives verified Würth WR-PHD
  drawing numbers (RA 613010143121 socket / 61300811021 header; vertical 8-pin
  61300811821 socket / 61300811121 header; rec holes Ø1.02 socket / Ø1.1 header).
- 2026-12-05: DRC independently reproduced (176 = 1+175, 0 unconnected); J103/J109
  envelopes quantified; J101-J104 footprint modifications characterized vs stock library;
  Kailh CPG151101S11-16 drawing fetched and read as images (rec layout, sections,
  below-board envelope); Würth 61300411121/61300411821 4-pin drawings verified; zones/
  vias/mask analysis (4 zones, island mode 0, 184 tented vias, no mask graphics);
  decoupling table computed; C105 mated-stack check computed (key coords (1.74,4.67),
  clear of all socket rectangles and header columns); flipfix→u107repair placement diff
  (no connector/switch/outline changes). Findings written; status → COMPLETE.
