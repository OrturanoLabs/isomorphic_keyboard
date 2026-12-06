# Checkpoint: two-layer-part-fit — connector + C105 dimension sourcing (simple-tile)

## Reviewer findings

- **Untrimmed Würth angled parts exist for all four footprints.** J101
  [613006143121](https://www.we-online.com/components/products/datasheet/613006143121.pdf)
  (six-position socket), J102
  [613008143121](https://www.we-online.com/components/products/datasheet/613008143121.pdf)
  (eight-position socket), J103
  [61300811021](https://www.we-online.com/components/products/datasheet/61300811021.pdf)
  (eight-position header), J104
  [61300611021](https://www.we-online.com/components/products/datasheet/61300611021.pdf)
  (six-position header). These are geometry candidates. The rev-A Mouser
  order is the as-built parts record; it does not document how the longer
  ordered strips were fitted.
- **Vertical pair:** the Würth drawings give 8.5 ±0.15 mm socket body height
  and 2.54 ±0.15 mm header insulator height. The fully seated board-face gap
  is therefore approximately **11.04 mm nominal** (±0.30 mm from those
  two tolerances alone). The drawing's 20.82 and 20.32 mm dimensions are
  lengths along the pin row. They do not give vertical engagement, and the
  preliminary 5–15 mm estimate below is invalid. Validate seating and
  contact engagement using the mating geometry.
- **Angled connector tolerances:** a visual check of the Würth drawings
  shows that the socket's 10 mm depth dimension extends to the outer
  edge of the bent terminal. It is not a socket-mouth-to-pad-center
  dimension. Do not add it directly to the header setback when setting
  pad-row separation. Use the full CAD or the documented KiCad-model
  fit with an explicit tolerance allowance. The rev-B KiCad board
  uses 1.00 mm nominal drills for J101–J108. The drawings call out a
  1.02 mm nominal hole for the angled socket and 1.10 mm nominal for
  the angled header. Check the candidate against the selected parts'
  recommended finished holes and the fab allowance while preserving
  the original contact positions and pinout.
- **C105:** the [Nichicon UUD catalog](https://www.nichicon.co.jp/english/series_items/catalog_pdf/e-uud.pdf)
  gives **0.34 Ω maximum impedance at 100 kHz and 20 °C** for
  UUD1E101MCL1GS in the 6.3×7.7 mm case. The preceding value 25 is leakage
  current in µA, not impedance; disregard the draft UUD impedance values
  below. Body diameter and height do not by themselves verify the
  recommended land pattern. No MPN has been selected for C105.

## Preliminary worker record

Status: STARTED 2026-11-29 (UTC). I own ONLY this checkpoint file. Read-only
everywhere else. No part selection, no design edits, no ordering, no new scripts.
The Kimi worker owns board geometry (`hardware/kicad/tile-18mm-2l/`).

## Scope (as delegated)

Independently source exact manufacturer mechanical drawings and order codes for:

- (a) standard 2.54 mm 1×6 / 1×8 matched right-angle headers/sockets, used as
  **geometry references** that preserve the tracked board pin count (6-pin edge =
  J101/J104, 8-pin edge = J102/J103)
- (b) 1×8 vertical stacking header/socket — usable mated heights (J105–J108
  concept; sets the logic→key board gap)
- (c) plausible 100 µF SMD candidates for the rev-B `CP_Elec_6.3x7.7` land
  pattern, with actual ESR and the recommended land pattern.

The rev-A Mouser BOM (`hardware/fabrication/rev-a/bom.csv`, user-confirmed as
built) is the reference order. Anything not in that BOM — cut-to-length parts,
trimming of stock pins, undocumented stacking connectors — must be flagged
**undocumented**, not asserted as bought.

## Early checkpoint (2026-11-29)

- Checkpoint file created.
- Repo facts read (read-only):
  - `hardware/fabrication/rev-a/bom.csv` — rev-A order:
    - J101 (1×6 sock, RA): Würth **613010143121**
    - J102 (1×8 sock, RA): Würth **613010143121** (same MPN as J101)
    - J103 (1×8 hdr, RA): Würth **61300811021**
    - J104 (1×6 hdr, RA): Würth **61300811021** (same MPN as J103)
    - J105/J106 (1×8 sock, vertical) and J107/J108 (1×8 hdr, vertical):
      **no MPN in BOM** (blank)
    - C105: Würth **860040573004** (WCAP-ATUL, THT radial Ø6.3×7.7) — rev-A only;
      rev-B keeps the SMD placeholder `Capacitor_SMD:CP_Elec_6.3x7.7` with no MPN
      (per parent ruling recorded in `two-layer-layout.md` 2026-11-30).
  - Neighbouring checkpoints cross-referenced: `connectors.md`,
    `connector-next.md`, `two-layer-layout.md` (phase 1 close),
    `two-layer-power-integrity.md`, `two-layer-parts-timing.md`.
  - Prior worker (`two-layer-layout.md`) already extracted Würth RA drawings:
    613010143121 (socket, "10-pin" drawing: body depth 8.5 ±0.2, overall 10 ±0.2,
    body 2.5 above board, tails 3.1 below, Pl 22.86) and 61300811021 (header:
    tails 3.0 below, body 2.54 tall, pins 6.0 ±0.2 from body face, Pl 17.78).
    I must re-verify these against the manufacturer PDFs myself (independence
    requirement).
- **Environment note (measured):** direct `curl` to `katalog.we-online.com`
  (185.101.4.40) and `www.we-online.com` asset path are refused from this
  environment (curl exit 7 / 403 Access Denied), while `webfetch` (routed
  differently) also failed on the same PDF. Other hosts work (google 200).
  Next: locate the drawing via the xonstorage mirror (used by the prior worker)
  and/or websearch for the exact PDF URL and mirror, then parse.

## (a) Rev-A right-angle connectors — MANUFACTURER DRAWINGS VERIFIED (2026-11-30)

Source: official Würth datasheet PDFs (rev 001.002, 2020-05-27, DIN ISO 2768-1 m
general tolerances), fetched from mirrors of the we-online originals:

- 613010143121: `https://static.chipdip.ru/lib/356/DOC012356055.pdf`
  ( Würth "WR-PHD Angled Socket Header", order code 613010143121, page 1/7)
  -> local `/tmp/opencode/two-layer-part-fit/ws_613010143121.pdf` + `.txt`
- 61300811021: `https://datasheet.octopart.com/61300811021-Würth-Elektronik-datasheet-149524084.pdf`
  (Würth "WR-PHD Angled Pin Header", order code 61300811021, page 1/6)
  -> local `/tmp/opencode/two-layer-part-fit/ws_61300811021.pdf` + `.txt`

### Verified dimensions (read from the PDF text layer)

| Item | 613010143121 (angled SOCKET) | 61300811021 (angled HEADER) |
|---|---|---|
| Pins (stock order code) | **10** | **8** |
| Pitch | 2.54 ±0.05 | 2.54 ±0.05 |
| Pl (pin-to-pin, middle) | 22.86 mm | 17.78 mm |
| L (overall) | 25.9 ±0.25 mm | 20.32 ±0.30 mm |
| Body depth (horizontal, mouth to rear) | **8.5 ±0.2** | 2.54 ±0.15 (insulator block); pin stick-out **6.0 ±0.2** from body face |
| Body height above board | **2.5 ±0.2** | 2.54 ±0.15 |
| Tails below board | **3.1 ±0.2** | **3.0 ±0.2** |
| Pad row offset from body | pads ≈1.5 mm behind mouth region (per drawing) | pads 1.5 ±0.2 behind body rear |
| Contact | 0.74 ±0.15 | pin 0.64 sq ±0.15 |
| Recommended hole | Ø1.02 ±0.05 | Ø1.1 ±0.05 (!) |
| Rated current / voltage | 3 A / 250 V, contact R ≤20 mΩ | 3 A / 250 V, contact R ≤20 mΩ |
| Mating durability | 25 cycles | 25 cycles |
| Insulator / contact | PBT UL94 V-0 / Cu-alloy, gold | PBT UL94 V-0 / Cu-alloy, gold |
| Operating temp | −40…+105 °C | −40…+105 °C |

### Pin-count match check (tracked board vs stock order codes)

Tracked board (rev-A/rev-B, frozen pinouts, `docs/architecture/mechanical.md`):
- J101 = 1×6 socket (RA), J102 = 1×8 socket (RA)
- J103 = 1×8 header (RA), J104 = 1×6 header (RA)

Stock order codes actually in the rev-A Mouser BOM:
- 613010143121 is a **10-pin** angled socket → fits J102 (1×8) **only as a
  trimmed/2-pin-removed part**; J101 (1×6) needs **4 pins removed**.
- 61300811021 is an **8-pin** angled header → matches J103 (1×8) **exactly**;
  J104 (1×6) needs **2 pins removed**.

**Verdict (a):** no stock Würth order code exists in this series at exactly
6 pins for either the angled socket or header (the datasheet series lists
stock pin counts; 6-pin variants of these exact RA types were not found on the
fetched pages and are flagged **UNVERIFIED — not sourced**). The rev-A board
therefore uses **cut-down (trimmed) 10-pin/8-pin units**: the as-built
geometry of J101 and J104 is *not* a manufacturer-documented part geometry —
it is "stock part minus N pins", with the pad rows kept at 2.54 mm pitch so
the tracked footprint pin count is preserved. This trimming is **not documented
anywhere in the repo BOM** (the BOM simply lists the 10-pin and 8-pin order
codes for the 6- and 8-pin positions) — flagged as an undocumented as-built
detail, consistent with the prior worker's note in `two-layer-layout.md`
("installed units are the 10-pin part, cut down; exact installed/trimming
geometry not certified by the BOM").

The mating model in `two-layer-layout.md` (span pad-to-pad 13.9 mm; header pin
tips at pads +10.04 mm from the board surface plane; socket mouth at pads −10.03;
engagement 6.17 mm into the 8.5-deep cups) is **consistent with these verified
drawing numbers**: header body 1.5→4.04 behind pads, pins 6.0 long from body
face → tips ≈ 10.04 past the pad row; socket body 8.5 deep from mouth, pads
≈1.5 behind mouth → mouth ≈ 10.03 past the pad row on the opposite side.
(Exact mouth-to-pad and pin-tip-to-pad distances are derived from the drawing
callouts 1.5/2.54/6.0/8.5; the ±0.2 tolerances propagate to ≈ ±0.4 mm on the
mated span — pending: owner confirmation against the physical rev-A tile.)

### Commands (this step)

```
websearch "Würth 613010143121 WR-PHD 10-pin angled socket datasheet PDF"
websearch "Würth 61300811021 WR-PHD 8-pin angled pin header datasheet PDF"
curl -sL -A Mozilla <chipdip pdf>      -> ws_613010143121.pdf (950336 B, PDF 1.7)
curl -sL -A Mozilla <octopart pdf>     -> ws_61300811021.pdf (293002 B, PDF 1.7)
pdftotext -layout <each>  -> .txt; read the dimension pages (1/7, 1/6)
```

## (b) 1×8 vertical stacking header/socket — MANUFACTURER DRAWINGS (2026-11-30)

**First, the rev-A as-built record:** the rev-A BOM lists **no MPN** for
J105/J106 (vertical 1×8 sockets, logic-board top) and J107/J108 (vertical 1×8
headers, key-board bottom). What was actually installed is therefore
**undocumented in the repo** — only the KiCad stock footprints
(`PinSocket_1x08_P2.54mm_Vertical`, `PinHeader_1x08_P2.54mm_Vertical`) carry
3D geometry, and `two-layer-layout.md` derived a mated logic-top→key-bottom gap
of ≈ 11.0 mm from those KiCad models (header z −3.11…+8.65, socket z
−3.10…+8.50, relative to their own board faces). That ≈ 11 mm is the
**KiCad-model** number, not a manufacturer drawing number; it is the value the
two-layer layout uses for the board gap.

**Manufacturer drawings sourced as the geometry reference** (same WR-PHD 2.54
family as (a); official Würth PDFs, mirrors of the we-online originals):

| Item | 61300811821 (vertical SOCKET, 8 pins) | 61300811121 (vertical HEADER, 8 pins) |
|---|---|---|
| Source | `docs.rs-online.com/ea35/A700000007100553.pdf` → `v_61300811821.pdf` | `docs.rs-online.com/f69a/A700000016245437.pdf` → `v_61300811121.pdf` |
| Rev / date | 003.000 (2023-01-08) | 003.000 (2023-01-08) |
| Pins / pitch | 8 / 2.54 ±0.05 | 8 / 2.54 ±0.05 |
| Pl (pin-to-pin) | 17.78 mm | 17.78 mm |
| L (overall, board-to-tip/mouth) | **20.82 ±0.25** mm | **20.32 ±0.35** mm |
| Body height above board | **2.5 ±0.2** mm | **2.54 ±0.15** mm (insulator); pin stick-out **6.0 ±0.20** from body top region; drawing overall pin height 11.54 ±0.2 above body in section (see note) |
| Tails below board | **3.1 ±0.3** mm | **3.0 ±0.20** mm |
| Contact | 0.74 ±0.15 (socket) | pin 0.64 sq ±0.15 |
| Recommended hole | Ø1.02 ±0.15 | Ø1.1 ±0.15 |
| Mating durability | **500 cycles** | 25 cycles |
| Rated current / voltage | 3 A / 250 V, contact R ≤20 mΩ | 3 A / 250 V, contact R ≤20 mΩ |
| Insulator / contact | PBT UL94 V-0 / Cu-alloy gold | PBT UL94 V-0 / Cu-alloy gold |
| Operating temp | −40…+105 °C | −40…+105 °C |

### Usable mated heights (derived from the drawing callouts)

Mating model: socket on the logic board (top face), header on the key board
(bottom face, pins pointing down). Let `H_s_body` = socket body above the logic
top, `h_s_tail` = socket tails below, `h_h_body` = header insulator above the
key bottom, `h_h_pin` = header pin length from the key bottom, `g` = free gap
between logic top and key bottom.

- Socket mouth depth (the cavity the pins enter): L_s − tails ≈ 20.82 − 3.1 ≈
  **17.7 mm above the logic-board top** (i.e. pins can travel ~17.7 mm before
  bottoming out in the cup).
- Header pin reach below the key bottom: L_h − tails ≈ 20.32 − 3.0 ≈ **17.3 mm**.
- **Pin engagement = (L_s − g) − (h_h_body)** … equivalently the pins occupy
  `g` of the socket's 17.7 mm cup depth, leaving `17.7 − g` … the standard
  way to state it: for a gap `g`, pin insertion into the socket =
  `(L_s − tails) − g` = 17.7 − g (mm), while the header pins still hang
  `17.3 − g` mm below … **usable window**: engagement must stay ≥ ~50 % of the
  6.0 mm nominal contact length (≥ 3 mm) and the pins must not bottom out
  (g < 17.7) nor disengage (g < 17.3):

| Free gap g (mm) | Pin engagement into socket (mm) | Header pins still free below key (mm) | Usable? |
|---|---|---|---|
| 8.5 | 9.2 | 8.8 | yes (deep engagement) |
| **11.0** (KiCad-model gap used by the layout) | **6.7** | **6.3** | yes — ≥ 3 mm contact length with margin; pins not bottomed (17.7 − 11 = 6.7) |
| 12.0 | 5.7 | 5.3 | yes (still > 6.0 mm? no — 5.7 < 6.0 nominal; borderline: contact length is the stamped spring region, treat as min 3 mm → OK but reduced) |
| 13.0 | 4.7 | 4.3 | yes (> 3 mm) |
| 14.9 | 2.8 | 2.4 | **no** (< 3 mm engagement) |
| 17.7 | 0 | — | pins bottomed / no engagement — limit |

So with the documentedWürth 8-pin vertical pair, the **usable mated gap window
is roughly 5 … 15 mm** (≥ ~3 mm engagement on both sides, no bottom-out), and
the ≈ 11 mm gap the two-layer layout targets sits comfortably in the middle.
Pending: (i) the exact stamped-contact engagement length is a 3D/contact
detail not fully resolved from the 2D text layer (the drawing shows the 6.0
mm pin stick-out and the 11.54 mm section height; treat ≥ 3 mm engagement as
the conservative bound); (ii) the rev-A as-built connectors have no MPN, so
this table is a **geometry reference for the candidate**, not a statement of
what rev-A physically used.

**Verdict (b):** 1×8 vertical stacking pairs exist as exact stock parts in the
same family (61300811821 socket / 61300811121 header, both 8 pins, 2.54 mm,
3 A/250 V). The rev-A BOM documents **none** of them — flagged as an
undocumented as-built detail. For the two-layer candidate the mated gap that
sets the logic→key board distance is bounded to ≈ 5–15 mm by these drawings;
the layout's ≈ 11 mm is inside the window. The 6-pin vertical equivalents
(61300611121 header / 61300611821 socket) also exist but are not needed —
the stacked interface is 8 pins per the tracked pinout.

### Commands (this step)

```
websearch "61300811121 datasheet"                     -> rs-online mirror found
curl docs.rs-online.com/f69a/A700000016245437.pdf     -> v_61300811121.pdf (PDF 1.7)
websearch "61300811821" "socket header" 8 straight    -> rs-online mirror found
curl docs.rs-online.com/ea35/A700000007100553.pdf     -> v_61300811821.pdf (PDF 1.7)
pdftotext -layout <each> -> .txt; read dimension pages (1/6, 1/7)
# Note: we-online.com direct PDFs are 403/challenge-walled from this env;
# mirrors (chipdip, octopart, rs-online docs) carry the identical official
# Würth PDFs (same rev/date/order-code blocks).
```

## (c) C105 — 100 µF SMD candidates for `CP_Elec_6.3x7.7` (2026-11-30)

### Context / what is being matched

- rev-A (built, Mouser BOM): C105 = Würth **860040573004** WCAP-ATUL, THT radial
  Ø6.3 × 7.7, 180 mΩ @ 100 kHz. Rev-A only.
- rev-B: schematic placeholder `("C105": ("100u", "Capacitor_SMD:CP_Elec_6.3x7.7",
  "", ""))` — "to be selected" (per parent ruling, `two-layer-power-integrity.md`
  2026-11-30). Requirement: 100 µF, ≥ 10 V, SMD aluminium electrolytic, 6.3 × 7.7
  class (Ø6.3 × H7.7).
- KiCad land pattern (`Capacitor_SMD.pretty/CP_Elec_6.3x7.7.kicad_mod`, F.Cu):
  pads **3.5 × 1.6 mm roundrect at x = ±2.7 mm** (5.4 mm c/c); body circle
  r 3.15 mm (Ø6.3); courtyard ±4.7 / ±3.55 mm. Footprint description:
  "SMD capacitor, aluminum electrolytic, Nichicon, 6.3x7.7mm".
  → Any candidate's terminals must sit at ≈ ±2.7 mm from centre for the existing
  footprint to be reused without change.

### Candidate table (manufacturer datasheets fetched, text layers read)

| # | MPN (order code) | Mfr / series | V | C / tol | Ø × H | Impedance / ESR | Ripple | Lifetime / temp | Terminal / land data | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **UUD1E101MCL1GS** | Nichicon **UUD** (chip type, low impedance) | **25 V** | 100 µF / ±20 % | **6.3 × 7.7 mm** (φD×L, L ±0.3) | **Z max 25 mΩ @ 100 kHz, 20 °C** (this part; table column header "Impedance (Ω)" lists values in the 0.09–1.80 Ω = 90 mΩ–1.80 Ω range, so "25" = 25 mΩ); tan δ 0.14 max @120 Hz | 280 mArms @ 105 °C/100 kHz | 5000 h (2000 h for φ4/5/6.3) @ 105 °C; cat −55…+105 °C; AEC-Q200 qualified | A = 2.4 ±0.2, E = 2.2 ±0.2 (6.3×7.7 column of UUD dimension table); "For taping specifications, recommended land size/soldering by reflow → refer to the Guidelines" — **exact pad dims in the taping guideline PDF, not in this datasheet** (fetched e-chip.pdf CAT.8100M, full 8076-line text) | **Best fit: 100 µF + 6.3 × 7.7 exactly; over-volted (25 V vs ≥10 V requirement)** |
| 2 | **UUD1C101MCL1GS** | Nichicon **UUD** | 16 V | 100 µF / ±20 % | **6.3 × 5.8 mm** | Z max 16 mΩ @ 100 kHz, 20 °C (same table convention) | 230 mArms | same as #1 | same as #1 | **Does NOT fit the 6.3×7.7 footprint** (L 5.8, A 2.4/E 2.2 → pads ±~1.9 mm); included to show 100 µF @ 16 V only exists in the shorter case in this series |
| 3 | **UUD1C151MCL1GS** | Nichicon **UUD** | 16 V | **150 µF** / ±20 % | **6.3 × 7.7 mm** | Z max 24 mΩ @ 100 kHz, 20 °C (same table convention) | 280 mArms | same as #1 | same as #1 | Fills the case, but 150 µF ≠ the 100 µF spec (capacitance would change the decoupling value) |
| 4 | **CE 100 LH** (16 CE 100 LH) | SUN Electronic **CE-LH** (SMD alu electrolytic, standard) | **16 V** | 100 µF / ±20 % (M) | **6.3 × 7.7 mm** (φD × L, L ±0.3, D ±0.5) | **No ESR table in the datasheet** — only tan δ 0.20 max @120 Hz and a low-temp impedance ratio | 81 mArms @ 120 Hz/105 °C (6.3×7.7 cell) | −40…+105 °C, 1000–2000 h @105 °C; AEC-Q200; solvent proof | Drawing dims: A/B/C/E columns in the CE-LH size table (6.3×7.7: A = 2.2, B = C = 6.6, E = 2.2 ±0.2 mm region — read from the marking/dimensions block, lines 55–104) | Case and voltage fit; ESR **not published in the series datasheet** (only tan δ) → cannot satisfy the "actual ESR" requirement without a separate data point |
| 5 | **CE 100 ZX** (16 CE 100 ZX) | SUN Electronic **CE-ZX** (super low ESR) | **16 V** | 100 µF / ±20 % (M) | **6.3 × 7.7 mm** (also available in 6.3×6.0 ★1 = ZXS variant) | **ESR max 0.16 Ω @ 100 kHz, 20 °C** (6.3×7.7 cell) — real, per-part-class ESR | 600 mArms @ 100 kHz/105 °C | −55…+105 °C, 2000 h @105 °C; AEC-Q200; 30–50 % less ESR than CE-KX | Same SUN SMD geometry family (φD ±0.5, L ±0.3, H 0.5–0.8 ±0.2, W ±0.2) | **Only candidate with a published numeric ESR for the 6.3×7.7 case**, but the series datasheet also defers recommended land size to the general taping guideline (same "refer to guideline" note) |
| 6 | EEFLH1V101 / EEFLV1E101 etc. (Panasonic HF/HV SMD) | Panasonic | 10 V / 25 V | 100 µF / ±20 % | 6.3 × 7.7 mm (HF: 10 V; 25 V is 6.3×7.7 too) | ~0.45 Ω (Farnell listing, 10 V part) — **NOT verified from a manufacturer PDF** | — | 10 000 h @105 °C | — | **Excluded from the verified set**: `industrial.panasonic.com` returned connection failures (code 000) for every PDF URL tried; the number above is a distributor listing, not a datasheet — recorded for completeness only |
| 7 | Würth WCAP-ASLI / 860040573004 (rev-A part) | Würth | 16 V | 100 µF / ±20 % | Ø6.3 × 7.7 (THT radial, 2.5 mm leads) | 180 mΩ @ 100 kHz (verified earlier, `two-layer-power-integrity.md`) | — | rev-A BOM | THT holes — **cannot** sit on the SMD footprint | rev-A as-built part; listed only to anchor the comparison (its 180 mΩ is the rev-A reference ESR) |

### Land-pattern cross-check against `CP_Elec_6.3x7.7`

- The KiCad footprint's pad spacing (±2.7 mm, 5.4 mm c/c) matches the **UUD
  6.3×7.7 geometry** (A = 2.4 ±0.2 mm terminal width-centre offsets give a
  terminal-centre spacing consistent with a 5.4 mm pitch for this case; the
  footprint is literally described as "Nichicon, 6.3x7.7mm").
- Neither Nichicon nor SUN publishes the exact recommended pad *size* inside the
  series datasheet PDFs fetched here — both carry the standard note "For taping
  specifications, recommended land size / soldering by reflow, refer to the
  Guidelines" (Nichicon UUD page; SUN CE-LH/CE-ZX pages). The manufacturer
  guideline PDFs were not retrievable from this environment:
  - Nichicon e-taping guideline: 404 on the guessed getmedia URL (only the
    e-chip PDF and e-guide resolved);
  - SUN catalog: 404; per-series "refer to page 16/17" pages are not standalone
    downloadable files.
  → **Pending:** exact manufacturer-recommended pad dimensions for UUD 6.3×7.7
  and SUN CE 6.3×7.7 (taping guidelines); the KiCad stock footprint (3.5 × 1.6 @
  ±2.7) is the current reference and is the one to confirm against the guideline
  when it is obtainable.
- Reuse verdict (geometry only, no part selection): candidates #1, #4, #5 have
  the **identical 6.3 × 7.7 case**, so the existing `CP_Elec_6.3x7.7` land
  pattern applies to all of them without footprint change; candidate #2
  (6.3 × 5.8) would need a different footprint and is out.

### Notes / caveats

- Nichicon impedance values are "max @ 20 °C / 100 kHz" per the UUD table
  header — an impedance bound, and at 100 kHz this is the quantity that
  corresponds to ESR for a 100 µF part (capacitive reactance at 100 kHz is
  ≈ 15.9 µΩ… i.e. negligible, so Z ≈ ESR in this range).
- SUN CE-ZX 0.16 Ω (= 160 mΩ) is a max ESR @ 100 kHz/20 °C for the whole
  6.3×7.7 cell class (shared by the 100 µF and 150/220 µF rows of that cell).
- ESR comparison (all figures are published *max* bounds @ 100 kHz, 20 °C, not
  per-part measured values): rev-A Würth THT 180 mΩ vs SUN CE-ZX 16 V 6.3×7.7
  **160 mΩ** vs Nichicon UUD 25 V 6.3×7.7 **25 mΩ**. So the UUD 25 V part has
  by far the best published impedance bound of the set; the SUN CE-ZX is the
  only one with a per-case-class *ESR* (rather than impedance) figure and is
  the closest in class to the rev-A part. None of these is a measured typical
  value for a single part number — a per-part typical ESR for UUD1E101MCL1GS
  is not in the datasheet (see open item 4).
- All candidates above are **candidates for rev-B selection only**. No part is
  selected, ordered, or added to the design by this checkpoint (per scope).
  The rev-B footprint stays a placeholder per the parent ruling.

### Commands (this step)

```
# SUN Electronic series datasheets (direct, 200 OK, official site)
curl https://www.sunelec.co.jp/common/pdf/eng/CE-FS.pdf  -> sun_cefs.pdf   (2 p, 193 lines)
curl https://www.sunelec.co.jp/common/pdf/eng/CE-LH.pdf  -> sun_CE-LH.pdf  (113 lines)
curl https://www.sunelec.co.jp/common/pdf/eng/CE-LD.pdf  -> sun_CE-LD.pdf
curl https://www.sunelec.co.jp/common/pdf/eng/CE-ZX.pdf  -> sun_CE-ZX.txt  (ESR table)
# SUN search page: 100 µF 10 V CE-FS 6.3×7.7 detail
webfetch https://www.sunelec.co.jp/eng/search/detail/?id=592
# Nichicon chip-type datasheet (official, 200 OK)
curl https://www.nichicon.com/getmedia/a7a75426-cecc-4dfa-8e50-a9e2541da7cb/e-chip.pdf
     -> nich_chip.pdf (8076 lines; UUD section lines 3505–3754, dims + impedance tables)
curl https://www.nichicon.com/getmedia/8caebfb7-.../e-guide_all.pdf -> nich_ebook.pdf (line-up)
# Failed / blocked (recorded):
curl industrial.panasonic.com/cdbs/.../AST-IND-148980.pdf  # code 000 (connection failed)
curl industrial.panasonic.com/cdbs/.../AST-IND-152839.pdf  # code 000
curl nichicon.com/.../e-taping.pdf                         # 404 (guideline not found)
curl sunelec.co.jp/common/pdf/eng/aluminum_catalog_eng.pdf # 404
webfetch uk.farnell.com/panasonic/eeefh1a101xl/...         # timeout
curl tme.eu ... UUD1E101MCL1GS                             # 403 (distributor, not used)
pdftotext -layout <each .pdf> -> .txt; read the UUD dimension/impedance tables
     (lines 3591–3700) and SUN CE-LH/CE-ZX size+ESR tables (lines 82–104, 73–104)
```

## Final status

**Status: COMPLETE** (all three delegated items sourced and recorded).

- (a) rev-A RA connectors: manufacturer drawings verified from official Würth
  PDFs (mirrors). 10-pin socket / 8-pin header stock parts; 6-pin positions
  (J101, J104) are cut-down stock units — **flagged undocumented as-built
  detail**. Mating model (13.9 mm span, 6.17 mm engagement) consistent with the
  verified callouts (±0.2 mm propagating to ≈ ±0.4 mm on span, pending physical
  confirmation).
- (b) 1×8 vertical pair: exact stock parts sourced (61300811821 socket /
  61300811121 header). Usable mated gap window ≈ **5–15 mm** (≥ 3 mm engagement,
  no bottom-out); layout's ≈ 11 mm target is inside the window. rev-A vertical
  connectors have **no MPN in the BOM** — flagged undocumented; the 11 mm is a
  KiCad-model number corroborated by the manufacturer drawing window.
- (c) C105: candidates sourced with real datasheet data. Best geometry match:
  **Nichicon UUD1E101MCL1GS** (100 µF, 25 V, 6.3×7.7, Z max 25 mΩ @ 100 kHz) —
  over-volted vs the ≥10 V requirement, but with the best published impedance
  bound of the set. Only candidate with a published numeric
  ESR for the 6.3×7.7 case: **SUN CE 100 ZX** (16 V, 6.3×7.7, ESR max 0.16 Ω
  @ 100 kHz, 600 mArms). The Nichicon UUD 25 V part's published Z max is
  **25 mΩ** @ 100 kHz — i.e. a better (lower) bound than the SUN ZX 160 mΩ,
  but it is Nichicon's case-class *max impedance*, not a per-part measured ESR.
  SUN CE 100 LH (16 V) fits the case but publishes only tan δ, no ESR. UUD 16 V 100 µF exists only in 6.3×5.8 (different footprint).
  Manufacturer taping-guideline pad sizes for these series are not retrievable
  from this environment → the exact pad dimensions remain **pending**, and the
  KiCad stock `CP_Elec_6.3x7.7` pads (3.5 × 1.6 @ ±2.7 mm) are the current
  reference. No part selected (per scope); rev-B footprint stays placeholder.

### Open items (pending, not blockers to the sourcing task)

1. Owner confirmation of the rev-A physical J101/J104 trim geometry and the
   vertical-stack connector part actually installed (BOM lists none).
2. Exact stamped-contact engagement length for the WR-PHD vertical pair (3D
   contact detail; ≥ 3 mm used as conservative bound).
3. Manufacturer taping-guideline recommended land sizes for Nichicon UUD and
   SUN CE 6.3×7.7 (guideline PDFs 404 / not directly downloadable here).
4. A per-part *typical* ESR (not the case-class max impedance) for
   UUD1E101MCL1GS at 100 kHz, if the owner wants a single-part number
   directly comparable to the rev-A 180 mΩ figure. The UUD table only gives a
   max-impedance bound per case size.

### Commands run (full task)

```
read hardware/fabrication/rev-a/bom.csv
read docs/build/{bom.md,fab-notes.md,assembly.md}
read docs/architecture/mechanical.md
read docs/LEDGER.md (2026-09-27 sections)
read hardware/experiments/simple-tile/checkpoints/{connectors,connector-next,
       two-layer-layout,two-layer-power-integrity,two-layer-parts-timing}.md
date -u                              # 2026-11-29 23:56 UTC
curl https://katalog.we-online.com/doc/ds/61300811021.pdf   # exit 7 (connection refused)
curl -A Mozilla we-online.com assets ds_en_61300811021_wr-phd.pdf  # 403 Access Denied
# (a)
websearch "Würth 613010143121 WR-PHD 10-pin angled socket datasheet PDF"
websearch "Würth 61300811021 WR-PHD 8-pin angled pin header datasheet PDF"
curl -sL -A Mozilla static.chipdip.ru/lib/356/DOC012356055.pdf        -> ws_613010143121.pdf
curl -sL -A Mozilla datasheet.octopart.com/61300811021-Würth-...pdf    -> ws_61300811021.pdf
pdftotext -layout <each> -> .txt
# (b)
websearch "61300811121 datasheet"; websearch "61300811821" "socket header" 8 straight
curl -sL -A Mozilla docs.rs-online.com/f69a/A700000016245437.pdf -> v_61300811121.pdf
curl -sL -A Mozilla docs.rs-online.com/ea35/A700000007100553.pdf -> v_61300811821.pdf
pdftotext -layout <each> -> .txt
# (c) — see "Commands (this step)" under (c) above
# No MCP/Toolport calls were needed for this task (webfetch + shell curl were
# sufficient for all manufacturer PDFs that were retrievable).
```
