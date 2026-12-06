# connector-final-check.md

## Task

Read-only research subagent. Investigate J101–J104 exact specified schematic MPNs vs BOM and
footprints in `tile_18mm_4x4_normfix`; cross-check vendor datasheets and prior checkpoints
`four-pair-connectorfix.md` / `two-layer-part-fit.md`. Confirm the 10-pin socket `613010143121`
(J101/J102) and the 8-pin/6-pin footprints; determine whether parts are trimmed, whether the fit
is practical, 1.0 mm drilled holes vs vendor Ø1.02 ±0.05 mm, and source appropriate **untrimmed
alternatives only** (no part changes). No board changes, no GUI, no commits.

## Status: COMPLETE (2026-12-06)

## 1. Specified MPNs vs footprints (verified three ways)

Schematic `hardware/kicad/tile-18mm-4x4/tile_18mm_2l.kicad_sch` (fields extracted both by direct
sexp parse and via Toolport `kicad__get_schematic_component`), rev-A BOM
`hardware/fabrication/rev-a/bom.csv`, and board `tile_18mm_4x4_normfix.kicad_pcb` all agree:

| Ref | Value | Schematic/BOM MPN | Schematic + board footprint | Board pads / drill | Vendor stock part |
|---|---|---|---|---|---|
| J101 | Conn_LEFT | **613010143121** | `PinSocket_1x06_P2.54mm_Horizontal` | 6 × 1.7 mm sq, **Ø1.0** | **10-pin** RA socket |
| J102 | Conn_TOP | **613010143121** | `PinSocket_1x08_P2.54mm_Horizontal` | 8 × 1.7 mm sq, **Ø1.0** | **10-pin** RA socket |
| J103 | Conn_BOTTOM | **61300811021** | `PinHeader_1x08_P2.54mm_Horizontal` | 8 × 1.7 mm sq, **Ø1.1** | **8-pin** RA header |
| J104 | Conn_RIGHT | **61300811021** | `PinHeader_1x06_P2.54mm_Horizontal` | 6 × 1.7 mm sq, **Ø1.1** | **8-pin** RA header |

Confirmed: the 10-pin socket order code **613010143121** sits under **8-pin (J102) and 6-pin
(J101) footprints**; the 8-pin header **61300811021** sits under the 8-pin footprint J103
(exact match) and the 6-pin footprint J104. The normfix board carries the connectorfix state
(corrected full-body courtyards on all four; headers bumped to Ø1.1 drill, sockets left at Ø1.0).

Stock KiCad library footprints (flatpak runtime, read directly): both horizontal socket and
header types are 1.7 mm square pads, drill 1.0 — the board matches for sockets, deviates
(intentionally) for headers.

## 2. Trimmed or not?

- **J103: NOT trimmed** — 61300811021 is exactly 8 pins on an 8-pin footprint.
- **J101 (10→6), J102 (10→8), J104 (8→6): necessarily trimmed** — the MPN has more contacts
  than the footprint/pad row. The 2D geometry cannot mate otherwise (pads at 2.54 pitch, fixed
  count). How the longer strips were fitted is **not documented anywhere in the repo** (BOM,
  assembly docs, or checkpoints): this remains the "undocumented as-built detail" flagged in
  `two-layer-part-fit.md`. Honest alternative readings: (a) the BOM MPN is stale/wrong for
  J101/J102/J104; (b) full-length parts were installed with the surplus positions overhanging
  the board edge unconnected (J101's mouth already overhangs the west edge by 7.3 mm per
  `four-pair-connectorfix.md`). Trimming is the only interpretation consistent with the
  footprints, but it is an inference, not a record.
- If trimmed, the cut **must be at the far-from-pin-1 end** (remove pins 9–10 / 7–10 / 7–8),
  keeping pin 1 at pad 1; cutting at the pin-1 end shifts every net by 2–4 positions.

## 3. Practical fit assessment

- **Pitch/pads:** all four Würth parts are 2.54 ±0.05 pitch, 0.64/0.74 contacts — the pad rows
  (6/8 × 2.54, 1.7 mm sq) are unchanged whether the source is the 10-pin part trimmed or the
  exact-count part. Drop-in at pad level.
- **Trimmed-part envelope:** 10-pin socket L 25.9, Pl 22.86 → 1.52 mm end margins; trimmed to
  6/8 pins (cut between pins, i.e. ~1.27 mm half-pitch beyond the last kept pin) the remaining
  body is ≈ 15.5 / 18.1 mm long — the installed courtyards (J101 y[−1.52..14.22],
  J102 y[−1.52..19.30] local) cover this with margin (connectorfix already treated the trimmed
  end conservatively; its caveat C1 stands: the cut end itself is not covered by any drawing).
- **Mating geometry:** identical across the socket family (depth 8.5 ±0.2, height 2.5 ±0.2,
  tails 3.1 ±0.2, contact 0.74 ±0.15) and header family (stick-out 6.0 ±0.2, tails 3.0 ±0.2) —
  trimming does not change engagement with the mating edge connectors.
- **Practicality of trimming:** cutting a molded PBT strip leaves a rough face and open cup
  cavities at the cut end; standard workshop practice, electrically harmless here because the
  mating headers are exactly 6/8 pins aligned to pads 1..n. Not a manufacturer-supported
  configuration (no drawing covers a cut part).

## 4. Holes: 1.0 mm vs vendor Ø1.02 ±0.05 (sockets) — report only, no change

- Vendor drawing (rendered and read visually, rev ATo 001.003 / 001.002, 2020-05-27):
  **Recommended Hole Pattern Ø 1.02 ±0.05** for the RA socket family, pitch 2.54 ±0.05. Board
  drill is **1.0 nominal** on J101/J102.
- 1.0 is inside the vendor band [0.97, 1.07] — 0.02 below vendor nominal, 0.03 above vendor min.
- **But** the vendor band is a drawing spec, not a fab capability window: a typical PCB
  finished-hole tolerance (±0.08–0.10 mm) applied to a 1.0 nominal gives 0.90–0.92 worst-case,
  **below** the 0.97 vendor minimum. Compliance therefore depends on the fab's actual hole
  tolerance — same open item as `four-pair-connectorfix.md` ("supplier confirmation requested
  before fab"). No compliance claimed either way.
- Contact-fit ambiguity: the drawing's 0.74 ±0.15 contact dimension, if a square post, has a
  1.26 mm diagonal that no Ø1.02 hole accepts — so the tail must be effectively round/blade-
  shaped; the 2D text/render does not fully specify the cross-section. The vendor's own
  Ø1.02 recommendation is the authoritative fit statement; do not derive a fit from 0.74 alone.
- Headers J103/J104 at 1.1 equal the vendor-recommended Ø1.1 ±0.20 (61300611021 drawing, rev
  CPo 003.000 2025-11-08; the 61300811021 drawing quoted by the earlier checkpoints as
  ±0.05 vs ±0.20 — the newer 6-pin drawing says ±0.20; minor checkpoint inconsistency, both
  nominal 1.1). Vertical pairs J109–J116 (1.1/1.0 drills) are outside this task's scope.

## 5. Untrimmed alternatives (alternatives ONLY — no part changed, none selected)

Exact-count stock parts in the same WR-PHD family, same pitch/holes/mating geometry — drop-in
at pad level, would remove the trimming step entirely:

| Position | Current (trimmed) MPN | Untrimmed alternative | Vendor data | Recommended hole | Sourcing |
|---|---|---|---|---|---|
| J101 (1×6 RA socket) | 613010143121 (10-pin) | **613006143121** | [Würth datasheet PDF](https://www.we-online.com/components/products/datasheet/613006143121.pdf) (mirror used: [mectronic](https://app.mectronic.com/dsheet/613006143121_WURTH-ELEKTRONIK.pdf)); 6 pins, Pl 12.7, L 13.2, rev ATo 001.003 | Ø1.02 ±0.05 | DigiKey 732-613006143121-ND (active, tube) |
| J102 (1×8 RA socket) | 613010143121 (10-pin) | **613008143121** | [Würth datasheet PDF](https://www.we-online.com/components/products/datasheet/613008143121.pdf); 8 pins, Pl 17.78, L 20.82, rev ATo 001.002 | Ø1.02 ±0.05 (same family drawing) | in catalog, active |
| J103 (1×8 RA header) | 61300811021 (8-pin) | — already exact, untrimmed | [Würth datasheet](https://www.we-online.com/components/products/datasheet/61300811021.pdf) | Ø1.1 | rev-A BOM part |
| J104 (1×6 RA header) | 61300811021 (8-pin, 2 pins removed) | **61300611021** | [Würth datasheet PDF](https://www.we-online.com/components/products/datasheet/61300611021.pdf); 6 pins, Pl 12.7, L 15.24, pin 0.64±0.15 sq, rev CPo 003.000 | Ø1.1 ±0.20 | [DigiKey 4846832](https://www.digikey.lt/en/products/detail/w%C3%BCrth-elektronik/61300611021/4846832), Mouser, Newark 20X0956, RS 1635256 |

Notes on the alternatives:
- Same 2.54 pitch, same recommended holes, same body depths/heights/tails as the trimmed
  sources → the existing footprints and courtyards remain valid without board change (the
  6-pin socket body per drawing is *shorter* than the trimmed part, so the conservative
  courtyard still covers it).
- **Honest ambiguity in the 6-pin socket drawing:** the 613006143121 datasheet states
  L = 13.2 mm vs Pl 12.7 (0.25 mm end margins), while every other drawing in the family
  (3-pin L 8.12 = Pl+3.04; 8-pin L 20.82; 10-pin L 25.9) has 3.04 mm total end margins, and
  0.25 mm cannot physically contain the ~2.4 mm-wide cup housings. The 13.2 is either a
  datasheet anomaly or an unusual body; expected real length ≈ 15.7 mm. Either reading fits
  inside the installed J101 courtyard (≤ 15.74 vs courtyard span 15.74+0 margin at worst);
  flag for a physical sample check if this alternative is ever pursued.
- No alternative was selected, ordered, or written into any design file (per scope).

## 6. Method / provenance

- Toolport `kicad__get_schematic_component` used for schematic fields (stateless, file-based).
  `kicad__get_footprint_info` errored server-side ("Failed to get footprint info") → fell back
  to reading the installed stock `.kicad_mod` files directly and text-parsing the board.
  **`open_board` was deliberately NOT used** (it would set shared in-memory MCP board state);
  the normfix PCB was parsed as text only. No file in the repo was modified; nothing committed.
- Vendor PDFs fetched to `/tmp/opencode/connfinal/` (`ws_613006143121.pdf`,
  `ws_613010143121.pdf`, `hdr_fam.pdf`) and read as text + 150/300 dpi page renders; the
  Ø1.02 ±0.05 hole and L/Pl values were read visually from the drawing, not just the text layer.
- Prior checkpoints used: `four-pair-connectorfix.md` (board state origin of normfix, drill and
  courtyard rationale), `two-layer-part-fit.md` (rev-A BOM reading, trimming flag, first
  untrimmed-MPN pointers — now independently re-verified against vendor PDFs).

## Caveats / open items

1. Trimmed-vs-alternative status of the physical rev-A parts is undocumented (owner
   confirmation pending, carried over from `two-layer-part-fit.md`).
2. Socket hole compliance (1.0 vs Ø1.02 ±0.05) requires fab hole-tolerance data — supplier
   question, not a board edit.
3. 6-pin socket datasheet L = 13.2 mm anomaly (see §5).
4. Header hole tolerance band discrepancy between checkpoints (±0.05 vs ±0.20) — nominal 1.1
   either way; 1.1 equals the 6-pin drawing's nominal.
