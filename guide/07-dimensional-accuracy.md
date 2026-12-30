# Dimensional Accuracy and Tolerances

> **At a glance**
> - **Decide:** which compensation matches the size error, and whether holes, bosses or the first layers need a fix of their own
> - **Test:** **Calibration > Tuning Guide tests > Dimensional accuracy** (DIMS01: nested frames plus a row of holes), all compensation off; then HOLE02 and BOSS02 for holes and round bosses that are small by different amounts, and FOOT01, HOLE01 or BOSS01 for another feature that is still off
> - **Keep:** **Shrinkage (XY)** for a proportional error; contour compensation for a constant one; both when the fit needs both; the filament's **Hole corrections** and **Boss corrections** for round holes and bosses; a written design allowance for what is left

Dimensional tuning works only when the cause of the error is classified. A
proportional scale error, a constant contour offset, an undersized hole, and an
elephant foot require different controls.

After a slicer upgrade, compare the same model's resolved compensation and
exported dimensions before revising the material tune. GUI and CLI workflows
must resolve the same profile inheritance; see [upgrade and migration checks](21-slicer-upgrades-and-calibration-changes.md#profiles-across-updates).

## Measure After Extrusion Is Stable

Settle temperature, MVS, PA, flow, and cooling first. Otherwise a geometry test
can accidentally encode an extrusion defect into compensation.

Measurement protocol:

1. Let the part fully cool and condition consistently.
2. Zero and check the measurement tool.
3. Measure several points and both principal XY axes.
4. Avoid seams, corners, embossed text, and bottom flare.
5. Record raw values before averaging.
6. Use a larger test piece when the expected correction approaches the tool's
   uncertainty.
7. Include external and internal features.

Four field lessons on where readings go wrong:

- **The first layers.** Measure above any bottom flare. On a Qidi Plus4 ABS
  bracket with no elephant-foot compensation, the depth read 40.19 mm at the
  base and 40.02 mm above the first layer (2026-11-26).
- **The seam on a round feature.** A caliper across the seam reads high, by
  0.09–0.19 mm on the posts of a PPS-CF boss test, enough to make round posts
  look oval. Read round features on two diagonals clear of the seam, or turn
  the calipers around the feature and keep the smallest reading (CORE One L+,
  Fiberon PPS-CF10, 2026-11-27/28).
- **Readings near a limit.** Take three readings and use the mean. Caliper
  placement alone moved a 70 mm reading by about 0.1 mm between two sessions
  on the same part (CORE One L+, PPS-CF, 2026-11-28). In a 3 mm hole,
  caliper jaws tend to read low; a pin gauge, drill shank or the real screw
  is the firmer check.
- **The state of the part.** Measure after at least 30 minutes of cooling. If
  production parts are annealed, measure them annealed and cold as well (see
  [Parts That Are Annealed After Printing](#parts-that-are-annealed-after-printing)).

## Choose the Test by the Question

No one print can establish every kind of geometric accuracy. Use the artifact
that separates the suspected causes instead of applying a correction from the
most convenient print.

| Question | Appropriate evidence | Do not conclude |
| --- | --- | --- |
| Is the printer broadly producing a clean, recognizable part? | A Benchy or another geometry-rich benchmark; inspect hull, bridges, text, holes, overhangs, seams, and ringing. | That one Benchy dimension proves axis calibration or a global scale value. |
| Is cooled-part size proportional over several sizes? | A tiered dimensional stack with several nominal X/Y lengths, such as DIMS01 (**Calibration > Tuning Guide tests > Dimensional accuracy**); record the signed X and Y results for every tier. | That a single 20 mm cube is enough to distinguish flow, contour width, shrinkage, or motion. |
| Does one feature need its own fix: small holes, round bosses, or the first layers? | A feature test with a control and one setting per piece: [HOLE01](#hole01-four-hole-bars), [BOSS01](#boss01-round-boss-sizes), [FOOT01](#foot01-elephant-foot-blocks). | That a value fitted to the frames also fixes holes, posts or the base. |
| Are X/Y scale, skew, and flow-related contour offset separable? | A purpose-built multi-point grid such as the open-source Calistar pattern; measure matched outer and inner spans at every marked location. | That a shared XY shrinkage value is valid when the axes disagree. |
| Does the machine move the commanded distance? | A dial indicator or other rigid external metrology while commanding raw axis motion. | That a printed plastic feature alone justifies changing rotation distance or steps. |

### Calistar 120 x 3 measurement layout

![Calistar 120 × 3 measurement map. Blue arrows identify outer measurements; red arrows identify inner measurements. Record X1 through X3, Y1 through Y3, and both diagonal directions.](../assets/third-party/calistar/measurement-locations-120x3.png)

**Figure attribution and license.** This figure is rendered from the original,
unmodified SVG measurement map from
[Calistar (formerly Fleur de Cali) by dirtdigger](https://github.com/dirtdigger/fleur_de_cali).
It is distributed with the Calistar project under GPL-3.0; the source SVG and
a copy of that license are included in this repository at
`assets/third-party/calistar/` and are **not** relicensed under this guide's
CC BY 4.0 license. The PNG above is only a white-background raster rendering
for this PDF. Calistar is an independent, open-source tool; use its models and
worksheet under the project's own license and attribution terms.

**Commercial alternative credit.** The separately licensed, paid
[Califlower Calibration Tool Mk2 by Adam Meadows / Vector 3D](https://vector3d.shop/products/califlower-calibration-tool-mk2)
is the official for-profit product commonly associated with this style of
dimensional-and-skew calibration. It is not the source of the Calistar diagram
above, and no Califlower files or instructions are reproduced in this guide.

The [Kickstarter/Autodesk FDM assessment protocol](https://github.com/kickstarter/kickstarter-autodesk-3d/tree/master/FDM-protocol)
is a useful tiered reference: it asks for separate X and Y measurements at
multiple nominal sizes and explicitly compares the axis averages. Its published
scoring conditions use a controlled PLA material; a PCTG run is still valuable
as a machine-and-material characterization, but its score is not comparable to
that PLA reference.

Benchy is an excellent diagnostic artifact, not a dimensional-compensation
calculator. Its nominal 60 × 31 × 48 mm envelope is a useful reference, but
the hull/deck transition, wall sequencing, infill support, cooling, and line
width make it the wrong sole basis for changing machine motion or a whole-model
scale. Treat a localized hull line as a model/thermal diagnostic unless the
same periodic or directional error appears on a separate artifact.

## Classify the Error Model

### Proportional material scale error

The error grows with feature size. Use per-filament shrinkage or scale
compensation.

### Nearly constant external offset

Different-sized external features are all too large or small by a similar
absolute amount. Use contour compensation after confirming flow and PA.

### Proportional and constant together

Both errors can be present at once: the material shrinks or grows in
proportion to size, and every wall face also sits a fixed distance outside
(or inside) where the slicer drew it, because the bead is wider or narrower
than the slicer's model of it. Fit both terms to the frames:

```text
outside span = s × nominal + 2c
inside span  = s × nominal − 2c
wall         = (outside − inside) / 2 = s × nominal wall + 2c
```

Here `s` is the scale and `c` the offset per side (positive when outside
spans are large and inside spans small). The wall is the quickest tell: scale
changes a 5 or 6 mm wall by only a few hundredths of a millimetre, so a wall
that is thick by the same amount at every frame size is the constant term. A
least-squares fit over DIMS01's six spans in each axis does the same job and
also shows the scatter.

If neither term alone explains the readings, use both settings:
**Shrinkage (XY)** from `100 × s` (if the test printed with compensation
off), and a negative **X-Y contour compensation** to pull outside contours
in. Contour compensation moves outside contours only; inside spans and holes
are handled as in [Holes and Fits](#holes-and-fits).

![Signed error against nominal size for the three error models. Scale moves outside and inside spans together and fixes with Shrinkage (XY), as on INDX PCTG at 0.9960; a constant contour error is the same at every size and fixes with X-Y contour compensation, as Qidi PET-CF's +0.27 mm at 70, 45 and 20 mm; both together need both settings, as Qidi PPS-CF's 100.4 % plus −0.03 mm. The wall thickness tells them apart: scale barely changes a 6 mm wall, a constant offset adds the same amount on every frame. Original diagram, CC BY 4.0.](../assets/dimension-error-models.png)

**Field result (Qidi Plus4, 0.4 mm hardened nozzle, Fiberon PPS-CF10 at
340 °C, 2026-12-01 to 12-06).** DIMS01 with all compensation off fitted
X s = 1.0023 with c = +0.077 mm, and Y s = 1.0034 with c = +0.069 mm. Scale
alone or offset alone left 0.14–0.28 mm rms; both together left
0.02–0.05 mm. With Shrinkage (XY) 100.4 % alone, VAL01's 6 mm wall printed
6.11 mm and failed criterion A by 0.01 mm. Adding contour compensation
−0.03 mm, with a wall of about 6.05 mm predicted before printing, gave
6.04 mm, and VAL01 passed A–H. The run had expected the slightly smaller
pins to fit one step looser; the tightest sliding pin stayed Ø7.8. One
printer, one spool.

### Internal holes differ from external contours

Use hole compensation, precise-wall controls, polyholes, or a design tolerance
after testing multiple hole sizes and orientations.
[HOLE01](#hole01-four-hole-bars) compares them side by side on one plate.

### Round outside features print small

Bosses, posts and pins can come out small while frames and straight walls are
on size. That is not shrinkage: a shrinkage or contour change would move the
frames and walls too. From Tinman Preview 10 on, run
[BOSS02](#boss02-adaptive-boss-compensation), which gives each size its own
correction. Elsewhere, measure it with [BOSS01](#boss01-round-boss-sizes) and
fix it in the design, or with a per-material limit written down before VAL01 is
printed.

### Bottom layers alone are enlarged

Use elephant-foot compensation, first-layer/Z correction, or bed-temperature
changes. Do not scale the entire model.

Measure the flare's height as well as its width. Flare per side is
`(width at the base − width 3 mm up) / 2`. A flare one layer tall needs a
one-layer value. A flare several layers tall needs the compensation tapered
over those layers with **Elephant foot compensation layers**: Tinman pulls
the first layer in by the full value and each layer above it by less, up to
the set layer count. A one-layer value big enough to reach a taller flare
would make layer 1 smaller than nominal.
[FOOT01](#foot01-elephant-foot-blocks) compares the two on one plate.

### X and Y disagree

Investigate belts, squareness, mechanics, axis-specific motion, cooling
direction, and measurement method before applying one shared material value.

**First check that one frame isn't skewing the fit.** A frame that lifted
or warped reads short in the direction it curled. On a CORE One+ INDX with
Push Plastic PC-PBT (2026-12-06), the 120 mm frame's edges lifted. The fit
over all six spans per axis gave X 0.9958 and Y 0.9928, and the 120 mm frame
itself read −0.03 mm in X but −0.84 mm in Y. Without that frame, X and Y
agreed at 0.9931 and 0.9932: a plain proportional error. A reprint at
99.3 %, with a hotter bed and a brim (changed together), did not lift and
came out within 0.1 % in both axes. On a K2 Plus PCTG run (2026-11-26) the
80 mm frame read 0.29–0.31 mm small on every span while the 120 and 40 mm
frames were close to size; the cause stayed unknown, and the run did not let
that one frame set a value. Check that every frame sat flat, re-measure an
odd one, refit without it, and fix adhesion before trusting a large frame.

### Opposite-signed X/Y error is a stop condition

If one axis is long while the other is short, do **not** apply a shared XY
shrinkage value, global model scale, or a flow change. A common proportional
correction cannot make `X = nominal + error` and `Y = nominal - error` both
better. First run a multi-size or multi-point XY artifact, keep the material
profile unchanged, and inspect belt path/tension, gantry squareness, motion
repeatability, cooling direction, and the measurement method. Only then decide
whether the result is a motion issue, skew, a persistent contour offset, or
material behavior.

For example, a Benchy whose length is +0.50 mm from its nominal reference
while width is -0.50 mm is evidence for an axis-specific follow-up test, not
evidence for a +/- 0.5 mm slicer-scale edit. Record the signed readings;
averaging their magnitudes would hide the diagnostic fact that the signs
disagree.

## Proportional Compensation Formula

For slicers that request the measured cooled percentage, including OrcaSlicer's
documented shrinkage field:

```text
measured percentage = measured dimension / nominal dimension * 100
effective correction scale = 100 / measured percentage
```

If a nominal 100.00 mm feature measures 99.40 mm:

```text
measured percentage = 99.40%
correction scale = 100 / 99.40 = 1.006036
```

The slicer expands the model by about 0.6036%.

If the test was printed with a shrinkage value already set, the new value is
the old one times the measured ratio:

```text
new percentage = current percentage × measured / nominal
```

A K2 Plus DIMS01 in Push Plastic ABS, printed at 99.6 %, fitted 1.00049 in X
and 1.00027 in Y. That gives 99.65 % and 99.63 %, and the run kept 99.6 %
(2026-12-08).

## Worked Field Example

A controlled 20.00 mm cube measured:

```text
X = 20.13 mm
Y = 20.13 mm
Z = 20.00 mm
```

The measured XY percentage was:

```text
20.13 / 20.00 * 100 = 100.65%
```

The corresponding effective scale was:

```text
100 / 100.65 = 0.993542
```

After entering 100.65% as the XY measured percentage and retaining 100% in
Z, the confirmation cube measured exactly 20.00 × 20.00 × 20.00 mm.

This result comes from a controlled September 2026 experiment in the guide's
tuning runs, analyzed by Codex. It demonstrates the convention, not a universal
material value. A small cube is a fast test; confirm the result on a larger
artifact and a functional tolerance model.

## Two Field Results That Needed Different Fixes

![A dimension test of nested frames and a hole bar, and how its readings separate a proportional error (shrinkage) from a constant offset (contour compensation). Original schematic, CC BY 4.0.](../assets/dimension-frames-test.png)

Both runs used a simple model of nested square frames at several sizes, each
frame measured outside and inside, plus a bar of round holes. All
compensation was off for the first print.

**Proportional error (CORE One+ INDX, PCTG).** Frames of 120, 80 and
40 mm measured 119.54, 79.62 and 40.06 mm in X and 119.64, 79.61
and 40.01 mm in Y; inside spans followed the same pattern. A straight-line
fit gave a scale of 0.9960 in both X and Y, with a contour offset under
0.05 mm. Same sign, both axes, growing with size: a material shrinkage
error. The profile got **Shrinkage (XY) 99.6 %**, which makes Tinman scale
parts by `100 / 99.6 = 1.00402`. The confirmation print held the 120 mm
frame within 0.10 mm. A Snapmaker U1 ABS run found the same pattern and the
same 99.60 % (a different material on a different printer landing on the
same number; values don't transfer as a rule, see
[Size Values Do Not Carry Between Printers](#size-values-do-not-carry-between-printers)).

**Constant offset (Qidi Plus4, PET-CF).** Frames of 70, 45 and 20 mm all
measured about 0.27 mm too large outside, at every size. The error did not
grow with size, so it was not shrinkage. The profile got **XY contour
compensation -0.13 mm** (about half the error per side) and kept shrinkage
at 100 %. The confirmation print measured 69.97–70.00, 45.02–45.06 and
19.96–20.02 mm.

What neither run could fix with one setting: small round holes. Holes of
3–5 mm stayed about 0.1–0.2 mm small while 8–10 mm holes were close to
size, so a single hole-compensation value would make some holes worse. Both
runs left hole compensation at 0 and noted it for part design: draw small
holes slightly larger, or use polyholes (the Qidi run turned them on).
Later runs found larger small-hole errors (up to about 0.45 mm on PMMA and
0.9 mm on a 0.6 mm nozzle) and, on one printer, a combination that brought
every size in; see [Holes and Fits](#holes-and-fits).

### Where the Settings Live in Tinman

- **Filament > Basic information > Shrinkage (XY)** and **Shrinkage (Z)**:
  the measured percentage (99.6 if 100 mm measured 99.6 mm). Tinman
  scales the part by `100 / value`.
- **Process > Quality > Precision**: X-Y contour compensation, X-Y hole
  compensation, elephant foot compensation and **Elephant foot compensation
  layers**, **Convert holes to polyholes**.

**Calibration > Tuning Guide tests > Dimensional accuracy** (Tinman
Preview 7 and later) loads DIMS01, the model of the INDX run above: square
frames of 120, 80 and 40 mm with 5 mm walls, 6 mm tall, and an 80 × 14 mm bar
with 3, 5, 8 and 10 mm holes. A chamfer on one corner of each piece marks its
orientation. The entry changes no preset and sets support off on its pieces;
on a multi-filament printer, check that the pieces print from your
filament's slot. The pieces are spaced so that a brim up to about 27 mm wide
can't reach another piece's holes, but an inner brim fills the frame
openings and the holes on layer 1: use an outer-only brim, or none, and check
layer 1 in the preview before grading. A grid such as Calistar answers the
skew question, which DIMS01 doesn't.

**Multi-filament prints:** if the filaments a print uses have different
shrinkage values, in XY or in Z, Tinman turns shrinkage compensation off for
the whole print and shows a notice. Nothing else changes, so the parts come
out off by exactly the shrinkage you meant to correct. Unused slots do not
count. A prime-tower filament does, and so does a support filament whenever
support can print: auto support, a raft, enforced layers, or a support
enforcer or painting. Since Preview 7 the notice also lists the filaments it
compared.

- **Treat the notice as a stop.** On a CORE One+ INDX, a shared process whose
  support filament had been set to a HIPS slot dropped the PCTG's 99.6 % even
  on jobs that printed no support, and parts came out about 0.4 % small
  (2026-11-21/22, before Tinman PR 76 made manual support without enforcers
  stop counting). On a PC-PBT DIMS01 the notice came from Z alone: the
  filament had inherited Shrinkage (Z) 99.78 % from the template it was built
  on, against the HIPS support's 100 % (2026-12-04). Record a template's Z
  value as unmeasured until you measure Z.
- **A support-only filament** can be given the body's shrinkage value for
  the job, so compensation stays on (Snapmaker U1, Push Plastic ABS at 99.6 %
  with HIPS support, 2026-12-03).
- **Check the emitted span.** With 99.6 %, a 120 mm frame's outer wall is
  commanded at about 120 × 100 / 99.6 = 120.48 mm. If the preview or G-code
  shows 120 mm, compensation is off.
- **Typing the value.** Since Preview 7 the fields accept "99.6" or "99.6%";
  older builds reject the % sign. PrusaSlicer stores the amount shrunk
  ("0.22%") where Tinman wants the size after cooling (99.78 %); convert it
  when you copy a value across.

## Size Values Do Not Carry Between Printers

Shrinkage and contour compensation belong to the printer, nozzle, process and
spool together, as MVS does. The guide's runs have now measured the same
products on more than one printer:

| Material | Printer, nozzle | Kept | How it was found |
| --- | --- | --- | --- |
| 3D-Fuel Pro PCTG | CORE One+ INDX, 0.4 mm high-flow | Shrinkage (XY) 99.6 % | frame fit, both axes |
| 3D-Fuel Pro PCTG | K2 Plus, 0.6 mm hardened | 100 % | DIMS01: no offset, fit within 0.2 % of 100 % |
| Push Plastic ABS, Black | Snapmaker U1, 0.4 mm Pika copper hotend | 99.60 % | frame fit |
| Push Plastic ABS, Black | K2 Plus, 0.6 mm hardened | 99.6 % | taken from another printer's profile, then confirmed by DIMS01 (99.63–99.65 %) |
| Push Plastic ABS, Aqua Green | Qidi Plus4, 0.4 mm hardened | 100 % | frames said 99.8 %; VAL01 failed A at 99.8 % and passed at 100 % (below) |
| Fiberon PPS-CF10 | Qidi Plus4, 0.4 mm hardened | 100.4 % and contour −0.03 mm | DIMS01 fit, then VAL01 ([above](#proportional-and-constant-together)) |
| Fiberon PPS-CF10 | CORE One L+, 0.4 mm hardened | 100 % | DIMS01 fit 99.96 %, within the calipers' uncertainty |

What this shows (one spool per row):

- **A value can repeat, or not, and you can't tell in advance.** Push Plastic
  ABS landed on 99.6 % on the U1 and the K2 Plus, and needed 100 % on the
  Qidi. The same PCTG needed 99.6 % on one printer and no correction on
  another, and the same PPS-CF printed about 0.3 % large on one printer and on
  size on another. The three ABS rows are three different colours, which
  confounds that comparison.
- **Compensation travels with a copied profile.** The Qidi ABS process was
  copied from a tuned PET-CF process and carried its −0.13 mm contour
  compensation. The ABS frames showed no constant offset, so it went back to
  0 (2026-11-23).
- **Working rule.** When you copy a profile to another printer or material,
  treat its shrinkage and compensation as a starting point, not a result:
  either reset them to neutral before DIMS01, or print DIMS01 with them and
  correct with the formula in
  [Proportional Compensation Formula](#proportional-compensation-formula).
  Either way, measure on the new setup.

### A Small Frame Correction That Did Not Hold

Qidi Plus4, 0.4 mm hardened nozzle, Push Plastic ABS (Aqua Green),
2026-11-23 to 11-27. The frames fitted 0.9979 (X 0.9975, Y 0.9983) with an
offset under 0.03 mm, so the filament got Shrinkage (XY) 99.8 %. On VAL01 the
base then printed 70.39 × 40.41 mm against 70.14 × 40.08 mm in the slice,
and A failed. At 100 %, VAL01 measured 70.02 × 40.02 mm with a 5.99 mm wall
and passed, and a Benchy came within 0.06 mm of its nominal size.

Two explanations fit, and neither was tested: the dense VAL01 base shrank
less than the thin frames, or the 99.8 % base readings included first-layer
flare (the 100 % part's flare added 0.17 mm to its depth; see the
[field lessons](#measure-after-extrusion-is-stable)). Until more runs settle it, treat a frame result close to 100 % (this one
was 0.2 % away) as provisional: VAL01 criterion A decides.

## Why a Value Above 100% Can Be Correct

The field name may say "shrinkage," but OrcaSlicer documents it as the
percentage actually measured after cooling. If a printed feature is larger than
nominal, the measured percentage is above 100%, and the slicer scales it down.
Fiberon PPS-CF10 on a Qidi Plus4 printed about 0.2–0.3 % large, and its
profile uses 100.4 % ([above](#proportional-and-constant-together)).

Always verify the convention used by the exact slicer and version. Other tools
may request a correction percentage rather than a measured percentage.

## Never Fix Material Scale with Axis Steps

Axis steps or rotation distance describe the machine's motion. Changing them to
fix one filament makes every other material and machine coordinate wrong. Use
axis calibration only for a demonstrated motion error, and use filament
shrinkage for material-specific proportional error.

## Holes and Fits

Printed holes are influenced by polygon approximation, extrusion width,
pressure, cooling, seam placement, bridge behavior, and the measurement axis.
Test several diameters and orientations.

For mating parts, tune to the required clearance rather than an abstract perfect
number. Keep separate acceptance classes for sliding, locating, press, and
threaded fits.

Small holes printed small on every setup the guide's runs measured, by
different amounts. Diameter errors in mm, from DIMS01's hole bar with no hole
compensation and no polyholes:

| Printer, nozzle | Material | Ø3 / Ø5 | Ø8 / Ø10 |
| --- | --- | --- | --- |
| K2 Plus, 0.6 mm hardened | 3D-Fuel Pro PCTG | −0.89 / −0.67 | −0.34 / −0.20 |
| CORE One L+, 0.4 mm hardened | Push Plastic PMMA | −0.46 / −0.28 | −0.14 / −0.17 |
| Qidi Plus4, 0.4 mm hardened | Push Plastic ABS | −0.29 / −0.14 | −0.09 / −0.11 |
| CORE One L+, 0.4 mm hardened | Fiberon PPS-CF10 | −0.22 / −0.19 | −0.06 / −0.09 |
| CORE One+ INDX and Snapmaker U1, 0.4 mm | PCTG, ABS | about −0.1 to −0.2 | close to size |

Single readings from the guide's runs, November 2026. The processes differ
(wall count and wall generator), so the rows show a pattern, not values to
expect. Two lessons:

- The loss is largest on the smallest holes, and it was largest on the
  0.6 mm nozzle run. One hole-compensation value that fixes Ø3 makes Ø10
  oversize. On the PMMA and PPS-CF runs the 8 and 10 mm holes sat within
  0.06 mm of what the frames' scale and offset predicted; the 3 mm hole (and
  in PPS-CF the 5 mm) was the outlier.
- The screw is the test that matters. A hole that measures under VAL01's
  fallback of screw size plus 0.2 mm can still pass its screw: on PMMA, Ø3.4
  holes that measured 3.00–3.03 mm passed an M3 screw. On the K2, a 2.75 mm
  hole did not and a 3.35 mm hole did. Try the screw before you fail a hole
  on calipers alone (see
  [VAL01 criterion B](09-validation.md#pass-marks)).

From Tinman Preview 10 on, run [HOLE02](#hole02-adaptive-hole-compensation):
it gives every size its own correction. To choose between polyholes and one
value for all holes, run [HOLE01](#hole01-four-hole-bars). Where no
setting fixes every size, write the allowance into the profile's notes for
part design. The CORE One L+ notes, for example, say to draw 3–5 mm holes
about 0.2 mm oversize in PPS-CF and 3 mm holes about 0.4 mm oversize in
PMMA. Round outside features (bosses, posts and pins) have their own tests,
[BOSS02](#boss02-adaptive-boss-compensation) and [BOSS01](#boss01-round-boss-sizes).

## Tests for One Feature

DIMS01 sorts the error into scale, offset, holes and the base. When one
feature is still off, these tests compare fixes for that feature side by
side. The filament and process stay as saved, and each piece gets one
setting, as an object setting, so nothing is saved by accident. Each test was
created during the guide's tuning runs for a specific failure.

HOLE02 and BOSS02 are the exceptions: their corrections are saved in the filament.

For FOOT01, HOLE01 and BOSS01: check in the G-code that each piece got only its own setting
(Tinman Preview 7 and later lists object overrides in a
`TINMAN_OBJECT_OVERRIDES` section above the config block), check layer 1 in
the preview for brim inside holes, and measure after at least 30 minutes of
cooling.

### FOOT01: Elephant-Foot Blocks

**When and why.** On a K2 Plus with a 0.6 mm nozzle, VAL01 failed criterion
G with a bottom flare of 0.565 mm per side that was 1.11 mm tall: about five
layers (3D-Fuel Pro PCTG, 2026-11-26). The guide said to use elephant-foot
compensation, but not how much or over how many layers. FOOT01 answers one
question: does a larger one-layer value remove the flare, or does the
compensation need tapering over the flare's height? Run it when a base flares
more than about 0.1 mm per side (on VAL01, a frame, or a part that won't sit
flat), before printing VAL01 again.

![FOOT01 blocks seen from the side: a flare about five layers tall. Elephant-foot compensation of 0.15 or 0.2 mm on one layer left 0.28–0.375 mm per side; 0.5 mm tapered over 5 layers (0.5, 0.4, 0.3, 0.2, 0.1 mm) left 0.02–0.035 mm and passed. The taper also widens small bottom-face cavities, so fine lettering on the bottom can fill in. Original diagram, CC BY 4.0.](../assets/foot01-tapered-compensation.png)

**The model and settings.** Three solid blocks, 30 × 30 × 6 mm, each with a
letter debossed on top. One pair of values per block, as object settings
(**Elephant foot compensation** and **Elephant foot compensation layers**,
**Process > Quality > Precision**):

| Block | Compensation | Question |
| --- | --- | --- |
| A | the process's current value (control) | how large is the flare now? |
| B | a larger value on 1 layer | does one layer reach it? |
| C | about A's value plus the measured flare per side, over as many layers as the flare is tall | does tapering remove it? |

C's value is an inference from one run, not a rule: on the K2 the control's
0.15 mm plus its 0.36 mm flare comes to about 0.5 mm, and 0.5 mm over five
layers removed the flare.

Optional: a one-layer patch, 40 × 20 mm at the first-layer height, to check
that the first layer itself prints at the height the slicer asked for.

**Procedure.**

1. On the part that flared, measure the width at the base and about 3 mm up,
   in X and Y, and the height at which the side becomes straight.
   Flare per side = `(base − 3 mm up) / 2`. Layers = flare height ÷ layer
   height, rounded up.
2. Build the blocks and set each one's compensation. In the preview, check
   that layer 1's outline is smaller on B and C, and that C's outline steps
   back out over its layer count.
3. Print with the brim the process normally uses.
4. Measure each block at the base and 3 mm up, in X and Y, the flare's
   height, and any corner lift. Measure the patch at its four corners and
   centre.

**Pass marks.** Written for the K2 run (0.6 mm nozzle, 0.20 mm first layer)
before printing:

| Check | Pass if |
| --- | --- |
| Flare per side | 0.10 mm or less, in X and Y |
| Corners | no lift |
| Patch (optional) | 0.17–0.23 mm for a 0.20 mm first layer |

The block that passes with the smallest change wins. Also record the width
3 mm up: the compensation doesn't reach it, so if it is off by the same
amount on every block, that is an outer-size question for DIMS01, not part
of this decision. The 0.10 mm limit puts numbers on VAL01 G's "no bottom
flare that stops a straight edge sitting flat"; it has been used on one
printer only.

**If it fails.** If no block passes, the flare is not a compensation
problem: go back to the first layer itself, its Z offset, first-layer flow
and bed temperature ([Foundations](01-foundations.md#first-layer)). If the
patch is far from its target, fix the first-layer height first. If C passes,
check small features on the bottom face (see below), then confirm with
VAL01 G.

**Evidence and limits.** K2 Plus, 0.6 mm hardened nozzle, 3D-Fuel Pro PCTG,
0.24 mm layers with a 0.20 mm first layer, 85 °C bed, 2026-11-26:

| Block | Compensation | Flare per side, X / Y | Result |
| --- | --- | --- | --- |
| A | 0.15 mm on 1 layer | 0.36 / 0.375 mm | fail |
| B | 0.2 mm on 1 layer | 0.28 / 0.33 mm | fail |
| C | 0.5 mm over 5 layers | 0.035 / 0.02 mm | pass; base within 0.04 mm of nominal |

- Each extra 0.05 mm of one-layer compensation removed only about 0.05 mm
  per side.
- VAL01 printed with 0.5 mm over 5 layers showed no flare (39.86 mm at the
  base edge, 39.87 mm 3 mm up). The same process setting later passed VAL01
  G with Push Plastic ABS on the same printer.
- Trade-off: on a Benchy printed afterwards, the lettering on the bottom
  face was illegible. The run put this down to the tapered compensation
  narrowing small bottom features; that was not tested separately.
- On the same plate the first layer went from 0.25 to 0.20 mm for every
  block. The control's flare (0.37 mm) was smaller than VAL01's (0.565 mm at
  0.25 mm), but on a different part, so that comparison is only indicative.
- The patch read 0.29 mm, one reading, unexplained; no change was made.
- All three blocks read 0.07–0.18 mm under 30 mm at 3 mm up.

FOOT01 has not been run on a 0.4 mm nozzle or with another material.

### HOLE01: Four Hole Bars

**When and why.** On a K2 Plus with a 0.6 mm nozzle, DIMS01 put the outer
sizes on target but the holes 0.20–0.89 mm small, worst on the smallest
(3D-Fuel Pro PCTG, 2026-11-26). At those sizes VAL01 would fail B (screws)
and C (pins). The guide listed the remedies but gave no way to choose between
them, and one hole-compensation value can't fit both Ø3 and Ø10. HOLE01
prints the remedies side by side. Run it when holes are off while outside
sizes are right: before VAL01, or after VAL01 B or C fails.

**The model and settings.** DIMS01's hole bar (80 × 14 × 6 mm, holes Ø3,
Ø5, Ø8 and Ø10), four times, each with a debossed letter, all in the same
orientation. One hole setting per bar, as object settings:

| Bar | Setting |
| --- | --- |
| A | control: as DIMS01 |
| B | **X-Y hole compensation**, positive; it acts per side, so start from half the Ø8 hole's diameter error |
| C | **Convert holes to polyholes** on (default margin and twist) |
| D | polyholes and the same hole compensation as B |

If the plate has room, add a second control bar. The K2 run's two controls
were separate prints; a second control on the same plate would show the
noise between bars directly (not yet tried).

**Procedure.**

1. Check layer 1 in the preview: no brim inside any hole.
2. Print, and let it cool for at least 30 minutes.
3. For each hole, take a caliper reading (on polyholes, across the flats, not
   the corners) and a fit check with the drill shank, pin or screw the part
   will use: free, snug, or won't go.
4. Work out each bar's mean absolute error and compare it with the
   difference between the controls.

**Pass marks.** Written for the K2 run before printing:

| Holes | Pass if |
| --- | --- |
| Ø8 and Ø10 | within +0.10 / −0.05 mm of nominal |
| Ø3 and Ø5 | the matching drill shank, or the screw the part uses, goes in |
| All | prefer a setting that makes no hole oversize: a tight hole can be drilled out, a loose one can't be fixed |

A difference between bars smaller than the difference between the controls is
noise. On the K2, differences under about 0.15 mm were treated as noise.

**If it fails.** If one setting is best but the small holes still fail,
interpolate between bars (the K2 run did, below) and confirm on VAL01 B and
C, or write a design allowance into the profile's notes. If the holes scatter
more than the settings move them, check the measurement (pin gauges) and
where the hole's seam sits before changing settings.

**Evidence and limits.** K2 Plus, 0.6 mm hardened nozzle, 3D-Fuel Pro PCTG,
6-wall process with the classic wall generator, 2026-11-26. Diameter errors
in mm:

| Bar | Ø3 | Ø5 | Ø8 | Ø10 | Mean abs. error |
| --- | --- | --- | --- | --- | --- |
| DIMS01, an earlier print (control) | −0.89 | −0.67 | −0.34 | −0.20 | 0.53 |
| A, control | −0.94 | −0.39 | −0.22 | −0.18 | 0.43 |
| B, hole compensation +0.17 | −0.27 | +0.02 | +0.22 | +0.31 | 0.21 |
| C, polyholes | −0.25 | −0.32 | −0.06 | −0.02 | 0.16 |
| D, both | +0.35 | +0.19 | +0.23 | +0.32 | 0.27 |

- Polyholes alone were the most accurate and never oversize.
- Hole compensation of +0.17 mm per side opened the holes by 0.4–0.7 mm on
  the diameter, more than the 0.34 mm the value implies: measure its effect,
  don't compute it.
- The two controls differed by 0.05–0.28 mm on the same holes.
- An M3 screw passed only bar D's Ø3 hole (3.35 mm). The run then chose the
  middle by interpolation, polyholes plus +0.08 mm, which was never printed
  as a bar. On VAL01 it gave Ø5.5 holes of 5.54–5.56 mm and Ø3.4 holes of
  3.31–3.34 mm, and B passed. With Push Plastic ABS on the same process,
  DIMS01's holes then measured 3.01, 4.99, 8.00 and 10.08 mm (2026-12-08).

HOLE01 has been printed on one printer. It has not been tried on a 0.4 mm
nozzle or with the Arachne wall generator.

### HOLE02: Adaptive Hole Compensation

**When and why.** Small round holes print further under their size than large
ones. In the table under [Holes and Fits](#holes-and-fits) the 3 mm holes are
short by more than the 10 mm holes on every row, by up to four and a half times
as much. A single hole-compensation value has to be wrong for one of them. On
two of the guide's runs the outcome was "no hole compensation, because one value
can't fit both". HOLE02 measures the error at eight sizes and gives the filament
a correction for each.

Two causes are usually named; this guide has not measured them apart. On a tight
curve the inner half of a line has less room than the outer half, so plastic is
pushed into the hole, and more so the tighter the curve. And a ring that cools
pulls itself smaller along its own length. Neither is a shrinkage of the whole
part, so **Shrinkage (XY)** can't correct it.

**Where it belongs.** After [DIMS01](#choose-the-test-by-the-question), with
**Shrinkage (XY)** saved, and before
[VAL01](09-validation.md#val01-functional-bracket-and-fit-coupon). Shrinkage
scales the holes together with the part, so a later change to it moves every
hole again. Run it when DIMS01's hole bar shows errors over 0.1 mm that differ
between sizes. Skip it when all four holes are within 0.1 mm, or when your
parts have no holes that must fit.

**The setting.** From Tinman Preview 10 on (PR 209) the filament has
**Hole corrections**: a list of hole diameters and what to add to each, in mm on
the diameter. `3:0.24, 5:0.12, 10:0.08` prints a 3 mm hole 0.24 mm wider and a
10 mm hole 0.08 mm wider. Sizes in between get a value in between. Sizes beyond
the ends get that of the nearest end. A negative value makes a hole smaller.

- It changes only round holes that stand upright, as the slicer sees them layer
  by layer: through holes, blind holes, counterbores and countersinks. Slots,
  hexagons, D-shaped holes, modelled threads and holes lying on their side keep
  their size, and so do the outside walls. So does a hole drawn with eight
  sides or fewer: export the model finely.
- **Adaptive hole compensation** (**Process > Quality > Precision**, on by
  default) uses the list. Turn it off for an object whose holes are already
  drawn larger to make up for printing small, or they are corrected twice.
- It adds to **X-Y hole compensation**, which acts per side and on every hole.
  Polyholes are made around the corrected size.
- It isn't used on an object with painted fuzzy skin; Tinman says so.

**The model.** A plate of 117 × 50 × 5 mm with two rows of holes: 2, 3, 4, 5, 6,
8, 10 and 16 mm. Row **A** is at the front. Row **B** has the same holes in
reverse order, so an error that depends on the place on the bed shows as a
difference between the rows.

![The hole plate, sliced and seen from above: row A at the front with holes from 2 to 16 mm, row B behind it in reverse order, each size engraved beside its hole, and a brim around the outside only. Original Tinman preview, CC BY 4.0.](../assets/hole02-plate.png)

**Procedure.** **Calibration > Adaptive hole compensation**:

1. Select the process you print parts with. Nozzle, line width, layer height,
   wall count and order, polyholes and **X-Y hole compensation** all change how
   large holes print, and the corrections hold only for the ones you tested.
2. **Print the hole plate.** Its brim is on the outside only, even if your
   process also puts one inside. Check layer 1 in the preview: every hole open.
   In builds after Preview 10, **Print the hole and boss plates together** puts
   this plate and [BOSS02](#boss02-adaptive-boss-compensation)'s on one bed, so
   each round takes one print, and the hole plate's seams are at the back.
3. Let it cool for at least 30 minutes, then measure above the first layers:
   - *6 mm and smaller:* pin gauges or drill shanks. The largest one that slides
     in under its own weight or with light finger pressure is the size. Caliper
     jaws have flat tips, which touch a small hole on their corners: tips 1 mm
     wide read a 3 mm hole as 2.83 mm (√(3² − 1²)), tips 0.5 mm wide as
     2.96 mm.
   - *Larger:* caliper jaws, in X and in Y, clear of the seam. Enter the mean.
4. Open the window again and enter the diameters: two sizes at least. The
   window shows the corrections and names readings to look at again.
5. **Save to filament.** Leave **X-Y hole compensation** as it was when the plate
   printed. The corrections add to it, and it acts per side, so a change of
   0.05 mm puts every hole off by 0.1 mm. Builds after Preview 10 warn you.
6. **Print the hole plate again.** It now prints with the corrections. If a size
   is still out, enter the new diameters and save: Tinman adds what is missing to
   the corrections the plate was printed with. A size you leave out keeps the
   correction it has, so you can measure one size again on its own. This second
   round matters: in HOLE01, an offset opened the holes by 1.2 to 2 times what
   it implied.

![The Adaptive hole compensation window after a first print, with example readings: 3 mm holes that measure 2.88 and 2.86 mm give a correction of +0.13 mm, 5 mm holes at 4.80 and 4.82 mm give +0.19 mm, and a 10 mm hole at 10.02 mm gives −0.02 mm. Original Tinman window, CC BY 4.0.](../assets/hole02-window.png)

*Without the menu item* (older Tinman, OrcaSlicer): there is no correction by
size. Use [HOLE01](#hole01-four-hole-bars), or give parts with one important
hole size **X-Y hole compensation** as an object setting, half of that size's
diameter error.

**Pass marks**, for the second or a later print:

| Check | Pass if |
| --- | --- |
| Every size | mean of rows A and B within 0.10 mm of nominal |
| Rows A and B | within 0.15 mm of each other |
| The holes your parts use | the pin, drill shank or screw they are for goes in |
| Outside of the plate | within 0.10 mm of the first print: only holes may change |

Stop when it passes. Two prints of the same holes differed by 0.05–0.28 mm in
HOLE01, so chasing hundredths corrects noise.

**If it fails.** If the rows differ, look at the bed's flatness, airflow and
belts before any correction. If one size stands out from its neighbours, measure
it again; the seam may sit where you measured. If a correction would exceed
1.5 mm, or large holes are short by as much as small ones, go back to
[flow ratio](05-flow-ratio.md) and [pressure advance](04-pressure-advance.md):
that is not a hole problem. If the holes pass but VAL01's pins or screws do not,
trust VAL01 and record a design allowance.

**Run it again** after a change of nozzle size, line width, wall settings, flow
ratio or shrinkage.

**Limits of this test.** Two printers have completed the two rounds, in one
material each (below). Treat the first run on your printer as the evidence, and
record both sets of diameters.

**Field example: every size on target in two prints.** CORE One L+, 0.4 mm hardened nozzle,
Push Plastic ABS, 0.20 mm layers, **Shrinkage (XY)** saved first,
2026-12-29/30. Means of rows A and B, in mm:

| Hole | First print | Correction | Second print |
| --- | --- | --- | --- |
| 2 mm | 1.65 | +0.28 | 1.975 |
| 3 mm | 2.83 | +0.13 | 2.995 |
| 4 mm | 3.91 | +0.06 | 4.00 |
| 5 mm | 4.98 | +0.02 | 5.005 |
| 6 mm | 6.01 | −0.01 | 5.995 |
| 8 mm | 8.075 | −0.075 | 8.005 |
| 10 mm | 10.105 | −0.105 | 10.005 |
| 16 mm | 16.12 | −0.12 | 16.00 |

- Every size passed, the worst 0.025 mm from nominal. From 5 mm up, the holes
  changed by what was asked for, within 0.005 mm. The 2, 3 and 4 mm holes opened
  0.03 to 0.045 mm more than that.
- The corrections for those three are smaller than their readings ask for. M2 to
  M4 screws had to be threaded in on the first print and M5 pushed in, which fits
  caliper tips about 0.5 mm wide reading small holes low (step 3). So the
  operator corrected for the size the screws pointed to, not for the reading.
- One hole-compensation value could not have done this: holes up to 5 mm were
  small and holes from 6 mm up were large.
- M2, M3, M4 and M5 screws fit in both rows of the second print.
- Rows A and B differed by 0.11 mm on the 2 mm hole, the smallest and hardest to
  measure, and by 0.03 mm or less on the rest.
- Two things besides the corrections changed between the prints: the fan on
  bridges (60 % to 25 %) and the contour compensation in BOSS02's example.
  Neither acts on a hole's wall. The outsides of the second plates were not
  measured, so that pass mark is open.

**The same on a second printer and material.** FibreSeek Seeker 3, right nozzle,
0.4 mm, Fiberon PET-CF17, 0.20 mm layers, 2026-12-29/30. Here the corrections
are nominal minus the first readings, as the window saved them:

| Hole | First print | Correction | Second print |
| --- | --- | --- | --- |
| 2 mm | 1.535 | +0.465 | 2.01 |
| 3 mm | 2.79 | +0.21 | 2.99 |
| 4 mm | 3.765 | +0.235 | 4.005 |
| 5 mm | 4.815 | +0.18 | not read |
| 6 mm | 5.845 | +0.155 | 5.985 |
| 8 mm | 7.86 | +0.14 | 7.995 |
| 10 mm | 9.875 | +0.125 | 10.005 |
| 16 mm | 15.89 | +0.11 | 15.99 |

- Every hole that was read came within 0.015 mm of nominal, and changed by what
  was asked for within 0.015 mm. M2 to M5 screws fit. On the first print M2 did
  not go in at all.
- The second readings were not saved: what is left is smaller than a caliper
  repeats.
- Every hole was small here, where the ABS above had large holes from 6 mm up.
  Corrections belong to one filament on one printer.

**In the G-code.** Checked with a 0.4 mm nozzle
profile, shrinkage at 100 % and the test list `2:0.4, 5:0.2, 10:0.08, 16:-0.06`:

| Hole | Asked for | Change of the hole's wall in the G-code |
| --- | --- | --- |
| 2 mm | +0.40 | +0.40 |
| 3 mm (in between) | +0.33 | +0.33 |
| 5 mm | +0.20 | +0.20 |
| 10 mm | +0.08 | +0.08 |
| 16 mm | −0.06 | −0.06 |

- All eight sizes were within 0.01 mm of the target in both rows, with the
  Classic and the Arachne wall generator.
- With no corrections the slicer drew every hole within 0.01 mm of nominal. So
  what a printed hole is short by comes from printing, not from the slicing.
- On VAL01 only the round holes changed. The pins kept their size.

### BOSS01: Round Boss Sizes

**When and why.** On a CORE One L+ with a 0.4 mm hardened nozzle, VAL01's
Ø14 boss measured 13.78 mm and failed criterion A (14.00 ± 0.15 mm), while
the base, depth and wall were on size (Fiberon PPS-CF10, 2026-11-27). The
G-code drew the boss round, at Ø13.988 mm, so the slicer's geometry was not
the cause. The guide had no test for round outside features. BOSS01 asks how
much round posts lose, whether the loss depends on size, and whether it is
heat on short layers. Run it when VAL01 A fails on the boss while the frames
are on size, or before designing pins and bosses in a new material.

![BOSS01 plan (posts Ø6–Ø20 on the bed and on an 8 mm deck, plus a copy of VAL01's boss) and how to read a post: a caliper across the seam read 0.09–0.19 mm high and made 6 of 9 posts look oval, while two diagonals clear of the seam agreed within 0.02–0.06 mm. Clean losses on a CORE One L+ in PPS-CF were 0.25 mm at Ø6 down to 0.17 mm at Ø20, outside the ±0.10 mm pass. Original diagram, CC BY 4.0.](../assets/boss01-and-caliper-seam.png)

**The model and settings.** Solid posts of Ø6, Ø10, Ø14 and Ø20 mm, 10 mm
tall, in two rows: one on the bed, and one on an 8 mm deck, so those posts
print on short layers like VAL01's boss. The deck also carries a copy of
VAL01's Ø14 boss with its Ø5 bore. 8 mm between posts and 12 mm between rows
leave room for caliper jaws; a label on the deck's front face marks the
front. 108 × 60 × 18 mm in all. The filament and process are exactly
VAL01's, unchanged.

**Procedure.**

1. Note each post's commanded diameter if you can read it: the outer wall's
   centreline diameter in the G-code plus one outer-wall line width.
   Otherwise use the nominal size; on the run below the two agreed within
   0.03 mm.
2. Print, let it cool for at least 30 minutes, and remove the brim.
3. Read each post at mid-height of its exposed part, twice, 90° apart and
   both clear of the seam (the two diagonals when the seam is at the back).
   Or turn the calipers around the post and record the smallest and largest
   reading: the smallest is the clean diameter, the spread is the seam bump.
4. Loss per post = commanded diameter − the mean of its clean readings.

**Pass marks.** Written before the run:

| Result | Reading |
| --- | --- |
| Every post within ±0.10 mm of its commanded diameter | pass: no allowance needed |
| Loss about the same at every size (spread 0.05 mm or less) | a fixed allowance: draw bosses and pins that much larger |
| Loss roughly proportional to diameter | a percentage allowance |
| Deck posts lose at least 0.05 mm more than bed posts of the same size | heat on short layers: try light cooling on those layers in a second BOSS01 |
| The VAL01 copy differs from the solid deck Ø14 by more than 0.05 mm | the bore matters |

If the two readings of one post differ by more than 0.05 mm, check them for
the seam first. If the difference follows one axis on every post, it is an
X/Y motion question before a material one.

**If it fails.** Fix the loss in the design (an allowance in the profile's
notes) or with a per-material limit for VAL01's boss, written down before
VAL01 is printed (see [VAL01's pass marks](09-validation.md#pass-marks)).
Don't use XY shrinkage or contour compensation for it: both would also move
the frames and straight walls, which are on size. From Tinman Preview 10
on the losses can go straight into the filament's **Boss corrections**
([BOSS02](#boss02-adaptive-boss-compensation)). Slower small perimeters or a
different outer-wall setting have not been tested.

**Evidence and limits.** CORE One L+, 0.4 mm hardened nozzle, Fiberon
PPS-CF10, 0.20 mm process, outer seam aligned to the back, 2026-11-27/28:

- Readings that crossed the seam read 0.09–0.19 mm high and made 6 of 9
  posts look oval. Clean readings on each post agreed within 0.02–0.06 mm.
- Clean losses on the diameter: Ø6 0.25, Ø10 0.21, Ø14 0.18 and Ø20
  0.17 mm; the VAL01 copy 0.17 mm. Larger on the smaller posts, and not
  proportional.
- On the diagonal readings the deck Ø14 lost the same as the bed Ø14; the
  swept minimums put the deck posts 0.05–0.08 mm below the bed posts. Heat
  adds at most a little; most of the loss comes from the round wall itself.
- The VAL01 copy matched the solid Ø14, so neither the bore nor VAL01's
  surroundings cause the loss. Annealing did not change it (13.76–13.83 mm).
- Outcome: a fixed allowance in the profile's notes (about +0.25–0.3 mm at
  Ø6, +0.2 mm from Ø10 to Ø20), and a PPS-CF boss limit for VAL01,
  13.80 ± 0.15 mm, written before it was used. Small holes in the same
  material printed 0.19–0.22 mm small, so round features lost size inside
  and out.

VAL01 bosses on other setups, net of each material's overall shrink, mostly
from single readings with the seam at the back: K2 Plus PCTG 0.01 mm, Qidi
Plus4 ABS 0.06–0.09 mm, CORE One L+ PMMA 0.10 mm, CORE One+ INDX PCTG
0.12 mm, CORE One L+ PPS-CF 0.15–0.20 mm. BOSS01 itself has been printed on
one printer, in one material. The cause is not proven; deposition on tight
curves is the leading idea.

### BOSS02: Adaptive Boss Compensation

**When and why.** Round bosses, pins and posts print under their size while
straight walls come out right. Often the small ones lose the most
([BOSS01](#boss01-round-boss-sizes)), but not always: in the field example below
every size lost about the same. No setting for the whole part can fix
that. A shrinkage or contour value large enough for a Ø14 boss pushes the
length, depth and walls out. BOSS02 measures the error at five sizes and gives
the filament a correction for each, so only round outsides change.

Run it when [VAL01](09-validation.md#val01-functional-bracket-and-fit-coupon)
fails A on the boss alone, when DIMS01's frames are on size but your pins or
bosses are not, or before you print parts whose round outsides must fit.

**Where it belongs.** After [DIMS01](#choose-the-test-by-the-question), with
**Shrinkage (XY)** saved, after [HOLE02](#hole02-adaptive-hole-compensation),
and before VAL01. Holes come first for a reason. A pin and its hole usually
both print small, so part of the two errors cancels and the pin still goes in.
Correct only the pin and that slack is gone: it fits tighter than before. Skip
the test when a Ø6 and a Ø14 boss are both within 0.1 mm clear of the seam, or
when your parts have no round outsides that must fit.

**The setting.** From Tinman Preview 10 on (PR 212) the filament has
**Boss corrections**: a list of diameters and what to add to each, in mm on the
diameter. `6:0.25, 14:0.18` prints a 6 mm pin 0.25 mm wider and a 14 mm boss
0.18 mm wider. Sizes in between get a value in between. Sizes beyond the ends
get that of the nearest end. A negative value makes a boss smaller.

- It acts wherever a whole outline is a circle on a layer: bosses, pins, posts,
  tubes, and round parts such as knobs and lids. A cone or a dome is corrected
  layer by layer.
- It leaves everything else alone: straight walls, hexagons, D-shaped shafts,
  modelled threads, rounded corners and a cylinder lying on its side. So does a
  circle drawn with eight sides or fewer: export the model finely.
- Only a full circle counts. Where a boss runs into a wall or a rib, or a round
  part has a notch, those layers keep their size. At the height where the circle
  becomes whole the wall then steps out by half the correction, about 0.1 mm. If
  that line would show, turn the setting off for that object.
- Parts that print in place, one inside another, lose clearance when only the
  bosses are corrected. Correct the holes too, and check the gap in the preview.
- **Adaptive boss compensation** (**Process > Quality > Precision**, on by
  default) uses the list. Turn it off for an object whose bosses are already
  drawn larger, or they are corrected twice.
- It adds to **X-Y contour compensation**, which acts per side and on every
  outside. The bore of a boss is a hole and follows **Hole corrections**.
- The plate ends at 20 mm, and larger rounds get the 20 mm value. The loss may be
  smaller there. If a large round part must fit, print and measure that part.
- It isn't used on an object with painted fuzzy skin; Tinman says so.

**The model.** A base of 103 × 56 × 2 mm with two rows of solid posts, 9 mm
tall: 4, 6, 10, 14 and 20 mm. Row **A** is at the front. Row **B** has the
same posts in reverse order, so an error that depends on the place on the bed
shows as a difference between the rows.

![The boss plate, sliced and seen from above at an angle: row A at the front with posts from 4 to 20 mm, row B behind it in reverse order, each size engraved beside its post. Original Tinman preview, CC BY 4.0.](../assets/boss02-plate.png)

**Procedure.** **Calibration > Adaptive boss compensation**:

1. Select the process you print parts with. Nozzle, line width, layer height,
   wall count and order, outer-wall speed and **X-Y contour compensation** may
   all change how large bosses print, and the corrections hold only for the
   ones you tested.
2. **Print the boss plate.** Tinman sets the seam to the back of every post for
   this print only.
3. Let it cool for at least 30 minutes. Measure each post **from left to
   right**, with the caliper jaws down to its middle. That keeps clear of the
   seam: across it a caliper read 0.09–0.19 mm high in BOSS01, about as much as
   the error you are looking for.
4. Open the window again and enter the diameters: two sizes at least. The
   window shows the corrections and names readings to look at again.
5. **Save to filament.** If the filament has no hole corrections, the window
   reminds you that its pins now fit tighter. Leave **X-Y contour compensation**
   as it was when the plate printed: the corrections add to it, and it acts per
   side. Builds after Preview 10 warn you if it has changed.
6. **Print the boss plate again.** It now prints with the corrections. If a size
   is still out, enter the new diameters and save: Tinman adds what is missing.
   A size you leave out keeps the correction it has.

![The Adaptive boss compensation window after a first print, with example readings. Original Tinman window, CC BY 4.0.](../assets/boss02-window.png)

*If you have already measured round posts clear of the seam*, for example with
BOSS01, you can type nominal minus measured for each size into **Boss
corrections** yourself. Then print the plate once to check the result.

*Without the menu item* (older Tinman, OrcaSlicer): there is no correction by
size. Use [BOSS01](#boss01-round-boss-sizes) and draw bosses and pins larger.

**Pass marks**, for the second or a later print:

| Check | Pass if |
| --- | --- |
| Every size | mean of rows A and B within 0.10 mm of nominal, clear of the seam |
| Rows A and B | within 0.15 mm of each other |
| The pins your parts use | go into the holes they are for |
| Base of the plate | within 0.10 mm of the first print: only round outsides may change |

**If it fails.** If the rows differ, look at the bed's flatness, airflow and
belts before any correction. If one size stands out from its neighbours, measure
it again, clear of the seam. If every size is off by about the same amount and
DIMS01's walls are too, that is a contour error, not a boss problem: go back to
[Classify the Error Model](#classify-the-error-model). If the bosses pass but
VAL01's pins no longer slide, the holes still print small: run HOLE02.

**Run it again** after a change of nozzle size, line width, wall settings, flow
ratio or shrinkage. A VAL01 boss limit that was written for a small boss lapses
once the filament has boss corrections: grade against 14.00 ± 0.15 mm again.

**Limits of this test.** Two printers have completed the two rounds, in one
material each (below). Treat the first run on your printer as the evidence, and
record both sets of diameters. The seam still stands about 0.1 mm proud of the round
wall after the correction, so a close fit can still bind there.

**Field example: every size on target in two prints.** The same CORE One L+, ABS and dates as
HOLE02's. Means of rows A and B, in mm; the second 10 mm post is one reading:

| Post | First print | Correction | Second print |
| --- | --- | --- | --- |
| 4 mm | 3.735 | +0.265 | 4.00 |
| 6 mm | 5.715 | +0.285 | 6.02 |
| 10 mm | 9.765 | +0.235 | 10.01 |
| 14 mm | 13.73 | +0.270 | 14.02 |
| 20 mm | 19.78 | +0.220 | 20.00 |

- Every size passed, the worst 0.02 mm from nominal. The posts grew by what was
  asked for, within 0.03 mm.
- For the second print the process's **X-Y contour compensation** was set to
  0.03 mm, which widens every outside by 0.06 mm. The saved corrections were
  lowered by 0.06 mm by hand to match, so the table gives the two together.
- The outsides of the second plate were not measured, so that pass mark is open.

**The same on a second printer and material.** The Seeker 3 and PET-CF17 of
HOLE02's second example, both plates on one bed for the second print:

| Post | First print | Correction | Second print |
| --- | --- | --- | --- |
| 4 mm | 3.585 | +0.415 | 3.995 |
| 6 mm | 5.59 | +0.41 | 6.02 |
| 10 mm | 9.705 | +0.295 | 10.025 |
| 14 mm | 13.81 | +0.19 | 13.985 |
| 20 mm | 19.925 | +0.075 | 19.97 |

- Every post came within 0.03 mm of nominal, and rows A and B within 0.02 mm of
  each other.
- Here the small posts lost over five times as much as the large one; on the ABS
  above, all sizes lost about the same.

**In the G-code.** Checked with a 0.4 mm nozzle
profile, shrinkage at 100 % and the test list `4:0.4, 10:0.2, 14:0.08, 20:-0.06`:

| Post | Asked for | Change of the post's wall in the G-code |
| --- | --- | --- |
| 4 mm | +0.40 | +0.39 to +0.40 |
| 6 mm (in between) | +0.33 | +0.33 |
| 10 mm | +0.20 | +0.20 |
| 14 mm | +0.08 | +0.08 |
| 20 mm | −0.06 | −0.06 |

- That held in both rows, with the Classic and the Arachne wall generator.
- With no corrections the slicer drew every post within 0.03 mm of nominal. So
  what a printed post is short by comes from printing, not from the slicing.
- The window's round trip was tried in the app with the BOSS01 readings shown
  above. The second plate's posts were drawn wider by 0.25, 0.21, 0.19 and
  0.19 mm, as saved, and a second set of readings added only what was missing.
- The seam was at the back of every post, with one exception: in one slice the
  front 20 mm post started at the front on 9 of its 56 layers. A reading from
  left to right is clear of both places.
- On VAL01, with BOSS01's losses as the list, the boss was drawn 0.18 mm wider
  and the pins 0.23 mm. No straight wall moved.

## Parts That Are Annealed After Printing

Annealing holds a printed part above its glass-transition temperature for
hours, so the polymer can crystallize further and the stresses frozen in
during printing can relax. It is common for semi-crystalline and filled
materials such as PPS, PA and PC-CF, and for heat-resistant PLA grades.
Crystalline regions pack more densely, so parts usually get slightly
smaller, and not always by the same amount in every direction.

If production parts will be annealed, their final size depends on the anneal
as well as the print. Tune shrinkage for the state the part is used in.

Two runs measured the same filament, Fiberon PPS-CF10, before and after the
same anneal: 110 °C for 18 hours, cooled in the closed oven. That is below
the maker's 125 °C for 16 hours, because 110 °C was the oven's limit.

| | Qidi Plus4, 0.4 mm hardened | CORE One L+, 0.4 mm hardened |
| --- | --- | --- |
| DIMS01 fitted scale, change | X −0.17 %, Y −0.23 % | X −0.27 %, Y −0.15 % |
| DIMS01 constant offset | unchanged | unchanged (within ±0.01 mm) |
| DIMS01 holes | closed a further 0.08–0.20 mm | no change beyond one reading's scatter |
| DIMS01 fit residuals | tripled (rms 0.09 against 0.02–0.05 mm) | rose (rms 0.04–0.05 against 0.02–0.04 mm) |
| VAL01 | X −0.10 %, Y −0.15 %, height unchanged | no X change within scatter; height and boss unchanged; G and H still pass |
| Benchy | length −0.18 %, height −0.06 %, no warp | not printed |
| Shrinkage (XY) | 100.4 % as printed; 100.2 % annealed | 100 % as printed; 99.8 % annealed |

Dates: Qidi Plus4 2026-11-30 to 12-06; CORE One L+ 2026-11-26 to 11-28. One
spool on each printer.

What this suggests (medium confidence, one schedule, one material):

- The anneal took about 0.2 % off XY on both printers, and both annealed
  values sit 0.2 points below their as-printed values, although the
  as-printed values differed by 0.4 %.
- On both printers the constant wall offset did not change, so the annealed
  profile changes shrinkage, not contour compensation.
- On the L+, every Y reading moved by about the same amount at every size,
  which looks more like a measuring difference than a shrink. That is
  another reason to read the same points the same way in both sessions.
- A single part dimension can't resolve the change: 0.2 % of 70 mm is
  0.14 mm, about the size of the session-to-session caliper scatter seen on
  the L+ (about 0.1 mm). Set the annealed value from a frame fit across sizes;
  use a part to confirm limits.
- Shrinkage does not fix small holes that close further in the anneal; carry
  those in the design allowance.

### ANNEAL01: Annealed Twin Profile

**When and why.** Both PPS-CF runs above tuned a material whose production
parts go into an oven after printing, and the anneal took about 0.2 % off
their size. ANNEAL01 measures that change and gives a second filament profile, the
*annealed twin*, identical except for its shrinkage, so annealed parts land on
size. Run it for any material whose parts are annealed in service, after the
as-printed profile has its own DIMS01 result.

![ANNEAL01 in six steps: measure DIMS01 cold as printed, anneal the same pieces on the production schedule, re-measure the same points cold, fit scale and offset, save a twin profile that differs only in Shrinkage (XY), then confirm with an annealed VAL01. In PPS-CF at 110 °C for 18 h, frames shrank about 0.2–0.3 %, giving twins of 100.2 % (Qidi Plus4) and 99.8 % (CORE One L+); caliper scatter of about 0.1 mm was as large as the change. Original diagram, CC BY 4.0.](../assets/annealing-twin-profiles.png)

**The model and settings.** The DIMS01 pieces from the as-printed run (frames
and hole bar), then VAL01 as the confirmation. The anneal is the production
schedule: the same oven, temperature, time and cool-down.

**Procedure.**

1. Measure the DIMS01 pieces cold, as printed: all twelve frame spans and the
   four holes. Mark where each reading was taken, and take each reading three
   times; the spread is that session's scatter.
2. Anneal the same pieces on the production schedule. Let them cool in the
   oven, then at least an hour at room temperature.
3. Re-measure the same points the same way, with the same calipers.
4. Fit scale and offset for both states (see
   [Proportional and constant together](#proportional-and-constant-together)).
   Annealed shrinkage = the as-printed profile's shrinkage + the change in
   the fitted percentage (for example 100.4 % − 0.2 = 100.2 %). Leave contour
   compensation as it is unless the fitted offset changed by more than its
   scatter.
5. Save the twin as its own `CANDIDATE` filament profile, named for the
   anneal, with only the shrinkage changed.
6. Print VAL01 from the twin, anneal it on the same schedule, and grade it
   cold. This VAL01 is the twin's release gate
   ([Validation](09-validation.md#name-version-and-promote)).

**Pass marks.** The first two checks are the ones the field runs made, and
they are provisional; the third is the guide's release rule:

| Check | Pass if |
| --- | --- |
| The change is real | X and Y move the same way, and the fitted change is larger than the session scatter |
| Parts stay usable | pieces sit flat after the anneal, with no warp |
| The twin works | VAL01 printed with the twin and annealed passes at least A, B and C, with A judged on means of three readings; grade D–H too and record them |

**If it fails.** If the change is inside the scatter, keep the as-printed
value for annealed parts and say so in the notes. If VAL01 G or H fails only
after annealing, the anneal is the variable to look at, not the print.

**Evidence and limits.** The two PPS-CF runs above. Neither printed step 6:
both twins were promoted to `TUNED` by the owner's decision from the
before-and-after data, and their notes say so. That is an exception to the
rule, not a model for it. Not yet tried on PA, PC-CF, PLA grades or other
schedules, where the size of the change may differ.

## Avoid Double Compensation

Do not manually scale a model when the filament profile already applies
shrinkage unless the model needs an additional intentional change. Likewise,
do not bake a calibration transform into a project and apply the same profile
correction again.

The same goes for design allowances. An allowance in a profile's notes ("draw
3–5 mm holes 0.2 mm oversize") was measured with that profile's hole and
contour settings. If you later turn on polyholes or hole compensation, measure
again before keeping both.

With geometry credible, refine [Seams and Surfaces](08-seams-and-surfaces.md).
