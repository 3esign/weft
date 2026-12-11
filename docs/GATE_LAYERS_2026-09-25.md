# The layered gate — what KRAK taught the gate (2026-09-25)

`core/weft_gate_layers.js` · `node weft.mjs check` · `node weft.mjs build` · `index.html` (Download G-code, gated)
· test: `tests/gate_layers.test.mjs` · runner: `tools/gate_layers_run.mjs`

## Why

On 2026-09-24 KRAK was printed on both machines and both copies were destroyed, and the support gate
(`core/weft_gate.js`, `check_gcode.py`) had said **PASS, 0 problems** for both files. That gate — called
**S1** from now on — answers one question: *is there material under this point*. It answered it
correctly. The object died of questions it does not ask.

Read from the sixteen photographs and Semir's report
(`specimens/2026-09-24_KRAK_*/FINDINGS_2026-09-25_photographs_and_layered_gate.md`): the terrace's
returning hairpins **blossom** — the loops rise above the plane they were laid in — and a risen loop
is a **hook**. The nozzle, printing, passes through the space the hook now occupies, catches it and
drags; on the A2L the object sheared at the top of the terrace, on the Ender it left the plate. Semir
stopped both.

## The principle: layers, not a hierarchy

Each layer below asks ONE question, measures ONE quantity over the final G-code bytes, and judges it
against the printed record. The layers are not ranks: any layer may refuse on its own, no layer can
overrule another, and the result is a **vector** of verdicts —

    S2 INFO · S3 FAIL · S4 FAIL · S5 INFO · S7 INFO · S8 WARN · ORDER FAIL

— not one PASS. Had the layers been ranked with S1 on top, KRAK would have passed, which is what
happened.

| layer | question | quantity | verdict |
|---|---|---|---|
| **S1** support (`weft_gate.js`) | is there material under this point | distance to material below; bridges, cantilevers, membranes, islands | refuses (unchanged) |
| **S2** quantity | how much thread hangs | free runs > 10 mm per layer, free metres, longest run | **reports** — falsified as a discriminator, see below |
| **S3** free tips | how far a loose tip reaches, and is it ever tied | median reach of a layer's loose tips to SOLID material; tips never tied | **refuses** above 17.6 mm |
| **S4** overflight | does extrusion pass over a tip nothing tied | passes within the nozzle cone over untied tips ≥ 2 layers below | **refuses** at ≤ 12 mm clearance |
| **S5** plate | what holds the object against what is built above it | first-layer contact / (height × lever) | reports; refuses only against a given printed failure |
| **S7** joint | is a carrying layer laid on points | fraction of a layer on material, layers with ≥ 20 above | reports |
| **S8** stacking | does every layer cross the one below | fraction within a quarter bead of the layer below; A-B-A-B period; crossing angles | reports |
| **ORDER** | is the risk band the last thing printed | undeclared layers above a zone that absorbed findings | **refuses** |

### Loose material stays loose

The one idea that made S3 and S4 see what S1 cannot: **material that stands only on loose material is
loose.** A hairpin laid on a hairpin laid in air is a cantilever pile however many layers tall; S1
sees each layer resting on the last and is blind to that, which is how every K1 layer of KRAK after
the first passed it. The instrument keeps, per cell of the layer below, a *depth*: 0 for solid,
1 for a hairpin or free end laid in air, n + 1 for a hairpin laid on depth n. Depth propagates only
through hairpin and free-end piles — a woven V between two crossings is a bridge and stays solid,
and a wall ring laid over the top of a terrace starts again at 0 (whether it holds is S4's and S7's
question). A pile 12 layers deep is taken as consolidated: the terraces that printed flat on OBRTAJ
are 12 layers of hairpins. That number is an assumption drawn from one held object.

"Reach" of a loose tip is its distance to the nearest **solid** material of the layer below, so the
twelfth hairpin of a pile reaches as far as the first. A tip is **tied** when the next layer or the
one after lays material within 1.5 mm of its apex (a thread crossing the loop's legs that close to the
apex is a weld on the tip); material laid higher over the same XY is not a tie but an overflight.

### Declared zones and ORDER

An experiment declares its risk bands in `summary.experiments.zones` (`{name, z0, z1, declares?}`),
exactly as it already does for the S1 second gate at the evidenced 16.2 mm ceiling. A finding inside a
zone that declares its layer is **DECLARED**, not refusing. ORDER then insists that nothing undeclared
stands above such a zone except a closing pass of at most 1 mm (`--above-risk`): KRAK put its riskiest
terrace at the bottom, 49 undeclared layers stood on it, and four of six predictions were never
tested. *The object must be able to die from the top.*

## Calibration — the same instrument on both sides of the record

Every limit was set by running this instrument over the shipped G-code of the printed objects. Hold
and fail are therefore comparable numbers, not numbers from two different measurements.

| object | printed | S3 median reach, worst layer (mm) | S3 tips never tied | S4 overflights (clearance) | S2 worst layer: runs > 10 mm / free mm | S5 ratio | vector |
|---|---|---|---|---|---|---|---|
| LIMIT16_A2L_v1 | 2026-09-04, held | 3.0 | 9 (the tabs) | 0 | 0 / 0 | 12.4 | S3 WARN · S4 PASS |
| OBRTAJ_ENDER_H7 | 2026-09-23, six flat terraces | **17.6** (66 terrace layers, 6–17.6) | **0** | **0** | 203 / 6 488 | 0.343 | **S3 PASS · S4 PASS** |
| RAZMAK_A2L_H4 | 2026-09-23, nested at terrace 1, stopped | **30.7** | see FINDINGS | see FINDINGS | 280 / 20 977 | 0.698 | **S3 FAIL** |
| KRAK_A2L_X1 | 2026-09-24, destroyed | **24.5** (K1: twelve layers 22.6–24.5) | 90 | **809** (6–12 mm, K2 over K1) | 36 / 1 249 | 0.352 | **S4 FAIL · ORDER FAIL** (S3 declared) |
| KRAK_ENDER3V4_X1 | 2026-09-24, destroyed | **24.5** | 92 | **877** (same pattern) | 36 / 1 483 | 0.433 | **S4 FAIL · ORDER FAIL** (S3 declared) |
| PRAG_A2L_X1 / _ENDER_X1 | not printed | 20.7 (unevidenced band) | 88 / 96 | 13 / 7 (own stacking, 1.6–1.7 mm) | 31 / 1 323 | 1.07 / 1.30 | S3 DECLARED · S4 DECLARED · **ORDER PASS** |
| KUKA_A2L_X1 / _ENDER_X1 | not printed | 20.7 | 265 / 236 | 58 / 16 (own stacking) | 62 / 956 | 1.07 / 1.30 | S3 DECLARED · S4 DECLARED · **ORDER PASS** |

What the table settles:

- **S3 separates the record with one statistic.** Every OBRTAJ terrace layer has a median reach at or
  under 17.6 mm; every KRAK K1 layer is at 22.6–24.5; RAZMAK's first terrace is at 30.7. The hold
  limit is 17.6, the fail evidence begins at 22.6, and the band between is refused outside a declared
  zone. PRAG and KUKA sit in that band on purpose (20.7 mm).
- **S2 was falsified.** The earlier reading's central number — 512 free runs longer than 10 mm in
  KRAK's K1 — is real, but OBRTAJ's first terrace layer carries 203 such runs and 6.5 m of free
  thread in one layer, five times KRAK's, and it held. Quantity does not decide. S2 reports.
- **The longest tip does not decide either.** OBRTAJ held a 37.6 mm tip; KRAK failed with none
  longer than 24.6. The shortest tip (OBRTAJ 2.0–3.4, RAZMAK 12.4, KRAK 21.7) is consistent with
  "short tips carry the long ones" but is one comparison, so it is reported, not refused.
- **S4 is KRAK's second mechanism and OBRTAJ has none of it.** 809 passes of the K2 castle legs
  straight over K1's never-tied tips, 6–12 mm below; the ziggurat's steps go inward, nothing ever
  flies over a fringe. The nozzle envelope is capped at 2 mm laterally because every evidenced pass
  lies within 1.5 mm of a tip; the heater block above the cone is deliberately not modelled — it
  would also flag the next-tier walls of the object that held.
- **S5 cannot refuse on this record.** 0.343 held on the Ender (OBRTAJ), 0.433 left the Ender plate
  (KRAK), 0.352 held on the A2L plate (KRAK): the number is per machine and per plate state.
- **S7 and S8 cannot refuse on this record.** OBRTAJ's first terrace layer is 11.8 % carried with
  939 layers above it and held; OBRTAJ has 114 A-B-A-B layers and printed flat. Semir's weave rule
  (every layer must cross the one below, 2026-09-18) stays a generator rule; S8 reports where it is
  broken so the generator can be held to it.

## What is assumed, in one place

- the 12-layer consolidation depth of a pile (one held object);
- the nozzle cone (0.6 mm tip, 0.7 mm/mm, capped at 2 mm laterally) — from the toolhead drawings,
  not measured;
- the 12 mm clearance under which an overflight is refused — 5.0 mm is the evidenced failure and
  nothing above it is evidenced either way;
- the 1.5 mm tie radius and the two-layer tie window;
- 1 mm of closing pass allowed above a declared band.

Each is named in the code beside its number. None of them is evidence, and the next printed object
can move any of them.

## How it runs

    node weft.mjs check FILE.gcode --machine a2l                 # S1, then S2–S8 + ORDER; either refuses
    node weft.mjs check FILE.gcode --machine a2l --zones z.json  # with declared zones [{name,z0,z1,declares?}]
    node weft.mjs build ... --geo G.json --machine a2l --out DIR # writes <name>_gate_layers.json; refuses on S3/S4/ORDER
    node tools/gate_layers_run.mjs FILE.gcode --bead 0.45 --json out.json --per-layer   # the raw instrument
    node tests/gate_layers.test.mjs                              # synthetic HOLD / KRAK / DECLARED objects + the printed LIMIT16

`index.html` loads `core/weft_gate_layers.js` beside `core/weft_gate.js`; **Download G-code (gated)**
now needs both verdicts.

## What the gate still cannot see

How high a given hairpin rises, and when. Whether a corbel of 2.5 mm steps at 22 mm of reach is a
shelf or a hook (PRAG asks at five tip gaps; KUKA at five end conditions, the terrace last on both).
The fan, the bed temperature, the speed — S6 in the earlier plan — which is why every rung on those
objects is printed twice, 180° apart.

---

## Addendum 2026-12-10 — what PRAG printed into the record

PRAG was printed on both machines on the evening of 2026-09-25, about two hours after the table above
was committed. Outcome records and ten photographs are in the two PRAG specimen folders.

| specimen | printed | median reach as the gate measures the file | read from the photographs |
|---|---|---|---|
| PRAG_ENDER_X1 (pink) | 2026-09-25, sent 20:36 | **20.6 mm** | terrace complete round the circumference, teeth flat, no empty sector; stringing inside the drum |
| PRAG_A2L_X1 (black) | 2026-09-25 | **20.4 mm** | two bodies, each with its terrace; one displaced and leaning; loose thread and one tangle on the plate |

- **The figure.** The table above gives 20.7 mm for PRAG. The stored gate reports and a rerun give
  20.6 mm (Ender) and 20.4 mm (A2L). 20.7 appears only in prose.
- **What moved.** The band 17.6–20.6 mm now holds one clean printed object, with the terrace printed
  **last**. The unevidenced band is 20.6–22.6 mm.
- **What did not move.** The limit in `core/weft_gate_layers.js` stays 17.6 in this commit. Raising it
  would let the gate pass a 20.6 mm terrace with material printed above it, and no print supports that.
  A limit that carries the ORDER condition is future work.
- **Limits of the evidence.** One geometry, one material, one print per machine, photographs without
  scale, nothing measured on the object.

---

## Addendum 2026-12-11 — what the "worst layer" column holds

The S3 column of the calibration table is headed "median reach, worst layer". A rerun of this instrument
(`gate-layers-2026-09-25-krak`, this repository at `341aa70`) over LIMIT16, OBRTAJ and RAZMAK, and the two
stored KRAK reports, show that for three of the five printed rows the figure is not the worst layer of the
file.

| object | figure in the table | what the figure is | worst layer of the whole file, as the instrument reports it |
|---|---|---|---|
| LIMIT16_A2L_v1 | 3.0 | worst layer of the file | 3.0 (layer 40, 9 tips) |
| OBRTAJ_ENDER_H7 | 17.6 | worst layer of the file | 17.6 (layer 164, 124 tips; 66 terrace layers, 6.2–17.6) |
| RAZMAK_A2L_H4 | 30.7 | **first layer of terrace 1** (layer 301, 280 tips) | 301.6 (layer 306, **one tip**); not a physical reach, see below |
| KRAK_A2L_X1 | 24.5 | **worst layer of terrace K1** (twelve layers, 22.6–24.5) | 38.3 (terrace K2) |
| KRAK_ENDER3V4_X1 | 24.5 | **worst layer of terrace K1** (twelve layers, 22.7–24.5) | 38.3 (terrace K2) |

- **KRAK.** The stored reports list the layers over the limit. Those of K2 run 18.0–38.3 mm on the A2L file
  and 17.7–38.3 on the Ender file; those of K3 run 17.8–29.3 and 18.1–29.4. In each file 15 layers of K2
  and K3 have a median between 17.6 and 22.6 mm. On the A2L everything above K1 had separated and was
  printed on in that state (`outcomes.md`), so those layers carry no readable outcome; for the Ender the
  record does not say how far the print got. "S3 separates the record with one statistic" therefore holds
  for the terrace at which each object failed, not for every layer of every file.
- **RAZMAK.** After the first layer of a comb laid wholly in air the instrument finds one or two tips per
  layer: layers 302 and 303 give medians of 47.7 and 168.5 mm from two tips each, layers 304–311 give
  301.4–301.6 mm from a single tip. 301.6 mm is longer than the object's longest chord (180 mm); it is an
  artefact of how tips are found, not a reach. The comment beside the tip selection in
  `core/weft_gate_layers.js` names this limit and says it is recorded in this document. It was not; it is
  now. The print was stopped during terrace 1, so terraces 2 and 3 (medians 11.6–14.0 and 10.8 mm) carry no
  outcome.
- **What does not change.** The hold limit, 17.6 mm, is OBRTAJ's worst layer over the whole file. The fail
  evidence still begins at 22.6 mm, the lowest layer of KRAK's K1. No code changes with this addendum.
- **Seen in the same rerun and not resolved.** "OBRTAJ held a 37.6 mm tip" is the longest tip of its first
  terrace; over the whole file the instrument reports tips up to 66.6 mm (third terrace), and whether those
  are loops or the same single-run artefact was not checked. The table gives RAZMAK 280 runs / 20 977 mm of
  free thread in its worst layer; the rerun gives 280 / 20 515 mm, and the cause of the difference is not
  known. `FINDINGS_2026-09-23_terrace_measurement.md` measures from geometry, a different quantity, and
  gives OBRTAJ's first terrace layer 18.1 mm; 17.6 is this instrument's figure over G-code.
- **Files.** LIMIT16 was measured over `LIMIT16_A2L_v1_routeB.gcode` in this repository and over the G-code
  inside the printed container, with the same result. The OBRTAJ and RAZMAK G-code is not in the
  repository; each was rebuilt from the stored geometry with this commit's builder and, with one empty line
  restored before `; WIPE_END`, its SHA-256 equals the one in the specimen's `manifest.json`. For neither
  is the hash of the file executed on the printer recorded.
