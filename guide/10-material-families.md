# Material-Family Priorities

> **At a glance**
> - **Decide:** what to watch for in a material before tuning it
> - **Test:** the same sequence as every other material
> - **Keep:** the field results only as examples of a finished tune; a value borrowed from another printer is a starting point to measure again

These notes describe common tendencies, not fixed settings. Formulations vary
widely. Start with the manufacturer's current limits and safety information,
then use the same calibration workflow. Where the guide's own runs tuned a
material, the results are given as examples of a finished tune on one setup,
never as values to copy.

Several products have now been tuned on more than one printer. Their chosen
temperatures often agree; their PA, MVS and size values often don't (see
[Size Values Do Not Carry Between Printers](07-dimensional-accuracy.md#size-values-do-not-carry-between-printers)).

## PLA and PLA Blends

Priorities:

- avoid excessive chamber heat and heat creep;
- provide enough cooling for overhangs and small features;
- verify high-flow strength rather than judging appearance alone;
- retest filled, silk, matte, foaming, and impact-modified products separately.

Silk and filled PLA can require different flow, temperature, PA, and MVS from a
plain PLA of the same brand.

## PETG and PCTG

Priorities:

- dry thoroughly before blaming retraction for strings;
- avoid excessive nozzle squish on the first layer;
- balance cooling against layer bonding: keep the normal fan low and use the
  overhang and bridge fan for geometry;
- bracket temperature high enough to find the true optimum at production flow;
- expect sticky buildup on the nozzle to create blobs and scars.

If a temperature tower keeps improving at the hottest section, the optimum has
not been bracketed. Extend the range within manufacturer limits and include a
[bond check](02-conditioning-and-temperature.md#a-simple-bond-check). If it
keeps improving at the coolest section, do not go below the maker's minimum;
check bonding instead.

**Field results, 3D-Fuel Pro PCTG** (maker: 250–280 °C, low fan, hardened
nozzle recommended):

| Printer, nozzle | Temperature | MVS | PA | Flow | Notes |
| --- | --- | --- | --- | --- | --- |
| K2 Plus, 0.6 mm hardened | 245 °C | 32 | 0.026 | 0.9476 | stringing and bridge sag rose with every hotter band; shrinkage XY 100 % |
| CORE One+ INDX, 0.4 mm high-flow | 250 °C | 19 | 0.055 | 1.00 | normal fan 10–15 %; chamber pre-warmed; shrinkage XY 99.6 % |
| CORE One L+, 0.6 mm high-flow | 250 °C | 27 | 0.035 | 0.97 | MVS set by a firmware warning |
| Qidi Plus4, 0.6 mm hardened | 255 °C | 28 | 0.032 | 0.9875 | chamber 45 °C |

Every one of these chose a temperature at the cool end of, or below, the
maker's range, because stringing and bridge sag rose with temperature while
bonding stayed good. That is a pattern worth knowing, not a rule: confirm
bonding before accepting a cool temperature.

## ABS and ASA

Priorities:

- stable enclosure and chamber conditions;
- controlled drafts and conservative cooling;
- bed adhesion and heat soak;
- dimensional shrinkage after extrusion is tuned;
- ventilation appropriate for the material.

Warping, corner lift, and layer splitting are usually thermal-management
problems before they are flow problems.

**Field results, Push Plastic ABS on three printers** (heated chamber at
about 50 °C on all three):

| Printer, nozzle | Colour | Temperature | MVS | PA | Flow | Overhang and bridge fan | Shrinkage (XY) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Snapmaker U1, 0.4 mm Pika copper hotend | black | 240 °C | 26 (floor) | 0.026 | 0.95 | 70 % (normal fan at most 20 %) | 99.60 % |
| K2 Plus, 0.6 mm hardened | black | 240 °C | 45 (not reached at 50) | 0.025 | 0.97 | 60 % (normal fan 10–30 %) | 99.6 %, confirmed |
| Qidi Plus4, 0.4 mm hardened | aqua green | 240 °C (245 °C first layer) | 19.5 | 0.04 | 0.97 | 90 % | 100 % |

- **All three chose 240 °C, for different reasons.** The U1 tower showed the
  same stringing in every band and a matte surface at 225–230 °C, so 240 °C
  was taken from the middle of the clean range. On the K2 a pitted texture
  rose with temperature from 245 °C, and 240 °C was the hottest clean band,
  kept for functional parts.
- **A borrowed start, measured again.** The K2 run started from other
  printers' tuned ABS values. Flow and shrinkage held; PA did not (0.035
  borrowed, 0.025 measured). With the guide's order and one change per print,
  the K2 profile took 13 prints to `TUNED` (2026-12-05 to 12-09).
- **Shrinkage.** The Qidi's frames suggested 99.8 %, which over-corrected
  VAL01; 100 % passed (see
  [chapter 07](07-dimensional-accuracy.md#a-small-frame-correction-that-did-not-hold)).
  Its colour differs from the other two, so colour is a second variable in
  that comparison.

## Polycarbonate and PC Blends

Priorities:

- very dry filament;
- suitable high-temperature hardware and build surface;
- stable warm chamber when recommended;
- low uncontrolled cooling;
- strength validation at the intended flow rate.

Check the entire filament path and spool temperature rating before drying or
printing at high temperature. Check the printer's real bed limit, too: on a
Qidi Plus4, a 130 °C bed setting shut the printer's controller down twice,
so its PC profile uses 120 °C, with part cooling off and a 55 °C chamber.

**Field result so far, Push Plastic PC-PBT on a CORE One+ INDX** (0.4 mm
high-flow nozzle, smooth PEI with Nano Polymer, chamber target 55 °C,
2026-12-02 to 12-14, still `CANDIDATE`): 250 °C (its bond check was cancelled
and not repeated), MVS 17, PA 0.054, flow 0.94, Shrinkage (XY) 99.3 %, bed
115 °C. VAL01 passed A–F but failed G (corner lift) and H (a separation line
low on the back wall). One change per print followed, with the plate cleaned
and freshly coated before each of the last four:

| Single change | Largest corner lift (feeler gauge) |
| --- | --- |
| normal fan maximum 25 → 15 % | 0.78 mm |
| chamber warm-up minimum 40 → 50 °C (plate also re-washed and re-coated) | 0.78 mm |
| bed 115 → 120 °C, the firmware ceiling | 0.51 mm |
| bridge fan 90 → 50 % | not reported |
| bridge speed 16 → 32 mm/s | 0.51 mm |
| part fan off (bridge fan kept at 90 %) | 0.508 mm |
| bridge fan off as well | 0.508 mm |
| **brim that touches the part:** 25 mm outer-only, gap 0, elephant-foot compensation 0 | **0.356 mm**, and the line at Z 4.2 gone |
| the same brim, with the bed cooled 120 → 60 °C over about half an hour | 0.356 mm |

![Corner of a VAL01 v2 base in Push Plastic PC-PBT on a CORE One+ INDX at bed 120 °C: the corner has lifted off its brim (the dark gap; the largest corner lift on this part was 0.51 mm by feeler gauge against a 0.20 mm limit), and a ridge runs all round the base at Z 4.2, the channel-roof bridge layer that took about five minutes at 90 % fan. Field photograph from the guide's tuning runs, 2026-12-07; cropped and labeled.](../assets/field-tests/indx-pc-pbt-val01-corner-lift.jpg)

Two changes moved the lift: the bed, and a brim that really touched the part.
Every print before that one had a brim gap of 0.1 mm plus 0.2 mm of
elephant-foot compensation, so its brim ended about 0.3 mm away
([BRIM01](17-others-tab.md#brim01-layer-1-brim-contact-check)). Check the brim
first: it costs one look at layer 1.

The last 0.356 mm is not adhesion. The part stayed down until it was removed
and curled then, and a slow cool changed nothing. *Inference:* stress is stored
in each layer as it cools in a chamber far below the blend's softening point.
Two things follow for a PC blend:

- **Know what chamber the printer can reach.** A print told to wait for 55 °C
  never started: bed heat alone could not get that chamber there, and the wait
  never released
  ([A Chamber Wait the Printer Cannot Reach](22-filament-and-printer-settings.md#a-chamber-wait-the-printer-cannot-reach)).
- **Plan for the part, not for one more print.** The options left are a hotter
  chamber, annealing the part while it is clamped flat, a filled grade, or a
  written limit. None has been tried in this run.

A high-shrink blend can pass every coupon and still lift on a 70 mm part. On DIMS01 the same material's 120 mm frame also
lifted, at a 110 °C bed with no brim, and skewed the size fit (see
[X and Y disagree](07-dimensional-accuracy.md#x-and-y-disagree)). Measure
lift the same way every time: an earlier reading of 0.68 mm taken another
way can't be compared with these.

## PMMA (Acrylic)

PMMA is a clear, stiff, brittle amorphous plastic. It breaks after very little
stretch (about 2 % strain at break on the maker's sheet), so it snaps rather
than bends.

Priorities:

- overhang and bridge cooling even when the maker says "part fan 0 %": that
  advice protects walls from warping, and does not cover overhangs that curl
  into the nozzle's path (see
  [Fan-Off Materials Still Need Overhang Cooling](06-cooling-and-retraction.md#fan-off-materials-still-need-overhang-cooling));
- a firm hold on the plate (a wide outer brim fused to the part);
- small holes and round features that print small;
- a clean nozzle: browned specks of old material showed up in PMMA parts
  twice;
- pass marks written for a brittle, clear material before VAL01 (see
  [VAL01's pass marks](09-validation.md#pass-marks)): a test pin may snap
  without bending, and debossed text may not show in photographs.

**Field result, Push Plastic PMMA (clear) on a CORE One L+** (0.4 mm
hardened nozzle, 0.20 mm process, 2026-11-21 to 11-26, one spool):

| Setting | Value | How it was chosen |
| --- | --- | --- |
| Nozzle | 255 °C (260 °C first layer) | tower: 255 °C clean; 260–270 °C curled and strung; 250 °C and cooler left blobs on bridges |
| MVS | 11.5 | onset about 13.0 mm³/s, × 0.88 |
| PA | 0.020 | the lowest clean value plus one step |
| Flow | 1.00 | every YOLO coupon looked alike |
| Fans | part 0; overhang and bridge 60 % | 40 % was enough for the Benchy; at 60 % the cooling model's bridges were clean to 20 mm and hung strands at 30–40 mm, and 80 % was not printed |
| Retraction | 0.6 mm | strings only at 1.5–1.9 mm |
| Shrinkage (XY) | 99.4 % | fit 99.39 % and 99.45 % |
| Bed, chamber | 120 °C, 60 °C | both firmware maxima, kept from an escalation (below); not tested lower |
| Brim | 30 mm outer-only, zero gap, elephant-foot compensation 0, in its own process | keeps the brim touching the part |

The first PMMA prints came off the plate, and raising the bed and chamber to
their limits did not stop it. The release that was watched was a nozzle
strike on a curled, uncooled overhang, not lost adhesion; a 40 %
overhang-and-bridge fan fixed it (see
[Lost Adhesion or Knocked Loose?](01-foundations.md#lost-adhesion-or-knocked-loose)).

VAL01 passed with written variants for F, G and H (see
[Limits Written for Other Setups and Materials](09-validation.md#limits-written-for-other-setups-and-materials)).
Its Ø3.4 mm M3 holes measured 3.00–3.03 mm, about 0.4 mm small, yet M3 screws
passed them freely: the screw test decides criterion B.

## Nylon and Polyamide Blends

Priorities:

- strict moisture control and printing from a dry enclosure;
- nozzle wear for filled grades;
- dimensional conditioning after printing;
- creep, flexibility, and functional-fit validation;
- conservative MVS for highly filled formulations.

Nylon can change dimensions as it absorbs moisture. Define when dimensions are
measured and the expected service humidity.

**Field result so far, Filamatrix Nylon Kevlar (PAKV) on a Qidi Plus4**
(0.4 mm hardened nozzle, 0.16 mm layers, chamber 50 °C, 2026-12-14 to 12-23,
still `CANDIDATE` r7):

| Setting | Value | How it was chosen |
| --- | --- | --- |
| Drying | dry before anything else | undried, the same filament lost adhesion three times on another printer |
| Nozzle | 250 °C (260 °C first layer) | tower 270 → 245 °C: strong in every band; 270 °C strung and blobbed |
| Bed and plate | 105 / 100 °C | the tower came loose once near its end, then held on a cleaned plate with Nano Polymer |
| MVS | 12.5 | onset at 19.79 mm on a 4 → 24 ramp = 13.9 mm³/s, × 0.90 |
| PA | 0.056 | tower cleanest at 29.44 mm; the pattern was clean over its whole range, 0.040 to 0.072, so it could not narrow it |
| Flow | 0.99 | YOLO +0.01 on 0.98 |
| Overhang and bridge fan | 50 %, part fan 0 % elsewhere | 20 % curled the 55° fin; 50 % was clean to 55° |
| Retraction | 0.8 mm | no strings at any length on the tower, so confirmed on the seam test |
| Shrinkage | XY 100 %, Z 99.6 % | DIMS01 fitted 1.0002 with all compensation off |

- **Shrinkage belongs to the printer as well as the filament.** The values tuned
  for this filament on a CORE One L+ (98.931 % XY) would have made parts on the
  Qidi about 1 % too large. *Inference:* the warmer chamber lets less shrinkage
  build up. Measure DIMS01 again on every printer.
- **Small holes print small.** Ø8, Ø5 and Ø3 came out 0.12–0.15 mm under size,
  as ABS did on the same printer. The notes tell the designer to draw them
  0.15 mm larger.
- **It failed VAL01 on a 40 mm bridge.** With thick external bridges on, the
  strands of the 40 mm deck dropped, and the label printed over it could not be
  read. *Inference, not yet tested:* thick strands of this filament are too heavy
  for that span, as they were for PPS-CF on the same printer. The next step was
  [BAB01](06-cooling-and-retraction.md#bab01-bridge-ab-coupons), not another
  VAL01.
- **Its type name matters.** `PAKV` is not `PA` to Tinman or to the printer's
  screen; enter the same type in both, or slot matching will not find it
  ([Material Slots at Send Time](23-application-and-project-help.md#material-slots-at-send-time)).

## TPU and Other Flexible Materials

Priorities:

- low-resistance filament path and controlled extruder tension;
- conservative speed and volumetric flow;
- minimal necessary retraction;
- PA tuned specifically for the material and path;
- dimensional tests under relaxed, uncompressed conditions.

Hardness alone does not define print behavior. Different TPU chemistries with
the same Shore rating can need different profiles.

**Audit the printer's start and tool-change code before the first flexible
print.** Vendor macros may clean, push or purge filament on their own rules,
not the filament's. On a CORE One+ INDX with a 0.4 mm high-flow tool,
SainSmart PEBA 90A wrapped the extruder gears during the start sequence,
before the first layer, on a single-tool print from a dry spool (2026-11-30).
An audit of the macros found that they:

- cleaned the nozzle at `max(160, target − 60)` °C, 170 °C for a 230 °C
  target, before reheating;
- purged at about 3.6 mm³/s, 1.8 times the filament's own 2 mm³/s MVS;
- pushed 1.6 mm of filament after cleaning.

A second revision raised the temperature to 235 °C (so cleaning runs at
175 °C), set the purge speed with `filament_flush_volumetric_speed` 2.4, and
changed retraction to 1.0 mm at 25 mm/s. It had not been printed when this
edition was written, and the cause of the first failure is not established
(the run ranked cold cleaning first, then the purge rate). Make the first flex
print single-tool, and watch the load and the start sequence. The printer's
flex branch in those macros was also selected only by the exact filament type
`TPU` (see [Filament and Printer Settings](22-filament-and-printer-settings.md#firmware-and-g-code)).

## Fiber-, Metal-, Wood-, and Mineral-Filled Materials

Priorities:

- manufacturer-required nozzle hardness and minimum diameter;
- nozzle wear tracking;
- reduced clog risk and suitable retraction;
- MVS testing rather than relying on the unfilled base polymer;
- ventilation and handling appropriate to the filler;
- dimensional validation because fillers alter shrinkage and anisotropy;
- for parts annealed after printing, shrinkage tuned for the annealed state
  (see [Parts That Are Annealed After Printing](07-dimensional-accuracy.md#parts-that-are-annealed-after-printing)).

The base-polymer profile is only a starting point.

**Nozzle size decides small-feature quality.** Carbon-filled PET (PET-CF) on a
0.6 mm hardened nozzle printed clean walls but left fine whiskers on every
feature narrower than about two nozzle widths, whatever the temperature, fan
or retraction. A 0.4 mm hardened nozzle removed them. For filled materials,
0.4 mm hardened is a practical minimum; 0.6 mm is more forgiving of clogs
but cannot draw fine features.

**Fibre texture hides small differences.** On PET-CF, PA tests and seam-gap
tests showed no visible change across their whole range. Choosing the lowest
value (PA 0) or a middle value (seam gap 15 %) and moving on was the right
call. PPS-CF on two printers gave the same flat PA towers; both runs kept
0.02 rather than 0, a value below the tower's too-high boundary.

**Field result, Elegoo PET-CF on a Qidi Plus4** (0.6 mm, chamber 50 °C):
275 °C, flow 1.04, PA 0, MVS 19 (no limit reached), retraction
0.4 mm, normal fan 20 %, overhang fan 100 %, XY contour compensation
−0.13 mm. The 0.4 mm profile reuses these values with MVS capped at
10, which is recorded in its notes as inherited, not re-tested.

### PPS-CF on Two Printers

Polymaker Fiberon PPS-CF10 is a carbon-filled, semi-crystalline
high-temperature material. Two runs tuned it on different printers, both with
0.4 mm hardened nozzles and a 50 °C chamber:

| | Qidi Plus4 | CORE One L+ |
| --- | --- | --- |
| Dates | 2026-11-28 to 12-06 | 2026-11-26 to 11-28 |
| Nozzle temperature | 340 °C: pins weak at 315–330 °C, strong from 335 °C | 345 °C: 345–355 °C broke stronger than 305–340 °C |
| Bed | 90 °C | 90 °C |
| MVS | 17 (a sustained colour change from 19.25 mm³/s) | 14 (no clear onset; possible pinholes near 18 mm³/s) |
| PA | 0.020 (flat tower) | 0.02 (no too-low band) |
| Flow | 0.95 | 1.00 (all coupons alike) |
| Fans | part 0; bridge 50 % (80 % was worse) | part 0; overhang and bridge 20 % |
| Bridges | thick bridges off; 40 mm decks sagged more with them on | 40 mm at its limit (below) |
| Retraction | 0.7 mm (no strings at any length) | 0.7 mm (the tower never strung) |
| Shrinkage (XY) | 100.4 % and contour −0.03 mm; annealed twin 100.2 % | 100 %; annealed twin 99.8 % |
| Round features | holes 0.06–0.10 mm small with polyholes on | bosses and holes about 0.2 mm small; design allowance in the notes |
| Status | `TUNED` 2026-12-06, VAL01 A–H passed | `TUNED` 2026-11-28, with VAL01 A recorded as not passed (boss and height) |

What carried across, and what didn't:

- **Temperature came from a bond boundary on both**: each run kept at least
  one 5 °C step above the last weak band ([Selection Rule](02-conditioning-and-temperature.md#selection-rule)).
- **Size did not carry.** The same filament printed about 0.3 % large on the
  Qidi and on size on the L+. The anneal took about 0.2 % off on both
  ([chapter 07](07-dimensional-accuracy.md#parts-that-are-annealed-after-printing)).
  An annealed twin needs its own VAL01, printed from the twin and annealed,
  with at least A, B and C passing, before it is `TUNED`
  ([ANNEAL01](07-dimensional-accuracy.md#anneal01-annealed-twin-profile)).
  Both PPS-CF twins skipped it by the owner's decision and are recorded as
  exceptions, not as a model.
- **Round features lose size** in this material: see
  [BOSS01](07-dimensional-accuracy.md#boss01-round-boss-sizes).
- **Bridges are near their limit.** On the L+, which skipped the cooling
  model, VAL01's 40 mm window passed with 0.49 mm sag against about 0.5 mm
  allowed, then a 42.4 mm production bridge hung loose strands (2026-12-07; see
  [Near-Limit Passes and Exceptions](09-validation.md#near-limit-passes-and-exceptions)).
- **Hardware first.** Before the first print above about 290 °C, the L+ run
  hot-tightened the hardened nozzle and checked it for leaks; there was no
  leak at 355 °C.

## Support and Soluble Materials

Priorities:

- moisture control;
- reliable tool-change purge and priming;
- interface temperature compatibility;
- idle-temperature and ooze management;
- storage and post-processing safety.

Validate the complete material pair, not each filament in isolation.

**Match the shrinkage, too.** Whenever support can print, the support filament
counts when Tinman checks that a job's filaments share one shrinkage value.
If they differ, Tinman turns shrinkage compensation off for the whole job,
body included. Give the
support filament the body's value for the job, or check the notice (see
[Multi-filament prints](07-dimensional-accuracy.md#where-the-settings-live-in-tinman)).

**Watch the bed temperature on mixed plates.** Many printer profiles set the
bed from the hottest filament used on the plate. On a Snapmaker U1, an ABS
support material set a 105 °C bed under a PCTG part whose own setting was
80 °C, for ten hours, and the body lifted from the plate (the bed was never
proven to be the cause). The fix was a support profile
with an 80 °C bed and, for PCTG, HIPS as the support material instead of an
ABS-based support. Check the bed temperature in the G-code of any job that
mixes materials.

**HIPS with PCTG** is a convenient pair: HIPS printed around 240 °C with a
low MVS (8 mm³/s) and an 80 °C bed in the U1 run, and a long multi-tool tray
completed with it. The pairing was still a candidate when this edition was
written; check that the HIPS on the bed stays down at your bed temperature.
