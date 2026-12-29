# Validation and Profile Release

> **At a glance**
> - **Decide:** whether the profile is finished, and what it is validated for
> - **Test:** VAL01, sliced fresh from the saved profile and graded against limits written before printing; after promotion, a TUNED confirmation Benchy
> - **Keep:** the candidate renamed `TUNED`, with a revision number and notes that record the measured margins and the validated scope

A calibration value is not finished when its test looks good. A profile is
finished when the complete settings work together on representative parts and
the evidence can be reproduced.

## Minimum Validation Set

### 1. Broad surface coupon

Checks global and top-surface flow, line continuity, wall contact, and visible
surface defects.

### 2. Dimensional artifact

Checks X, Y, and Z scale, external contours, several hole sizes, elephant foot,
and at least one functional clearance.

Use more than one dimensional artifact when the symptom crosses categories. A
Benchy is a strong geometry-and-surface diagnostic but is not a substitute for
a multi-size dimensional stack, a multi-point XY/skew grid, or raw dial-gauge
motion verification. Preserve signed X and Y readings rather than reporting
only absolute error; opposite signs require an axis-specific investigation
before any global compensation is accepted.

### 3. Geometry artifact

For a Benchy, record the [official feature checks and nominal dimensions](24-benchy-inspection-and-measurement.md),
with local acceptance limits clearly separated from the source specifications.

Checks bridges, overhangs, small towers, text, curves, corners, and travel
stringing.

### 4. Representative production part

[VAL01](#val01-functional-bracket-and-fit-coupon) is the guide's standard functional
part for this step. Add your own production part as well when you have one.

Uses the actual layer height, wall strategy, infill, support, speed, chamber,
and build plate expected in service.

### 5. Mechanical specimen when needed

Validates layer adhesion or functional strength at the production temperature,
flow rate, cooling, orientation, and environmental conditioning.

## Acceptance Criteria

Define limits **before the first tuning print**, not at the end (see
[Step 0](00-how-to-use-this-guide.md#step-0-decide-what-good-enough-means)).
Revisit them here. Examples:

```text
No missing or discontinuous perimeter lines.
No open top-surface channels visible under diffuse light.
External dimensions within +/- 0.10 mm over 50 mm.
Specified pin passes the sliding-fit hole without force.
No corner lift greater than 0.20 mm.
No layer separation in the defined bend comparison.
```

Avoid criteria such as "looks good" without a reference or failure threshold.

A limit includes how it is measured: where, with what instrument, and how many
readings. A corner lift read by one method (0.68 mm) and by a feeler gauge
(0.78 mm) on two similar parts could not be compared (CORE One+ INDX, Push
Plastic PC-PBT, 2026-12-06 and 12-07).

## Confirm the Operating Envelope

Validate the profile at the edges that production will use:

- lowest and highest normal layer heights;
- slow external walls and fastest infill;
- short and long layers;
- small and large bed footprints;
- longest expected print duration;
- enclosure and ambient extremes;
- tool changes or material changes when applicable.

A single cube cannot validate all of these.

Write the **validated scope** into the profile's notes: the tool or toolhead,
nozzle, layer heights, single- or multi-tool, and the longest print the
validation covered. Treat use outside it as unvalidated until a part made that
way passes. Scope drifts quickly. One PCTG profile was validated on one
toolhead at 0.20 mm layers, single-tool, in a 70-minute print. Within five days
it was printing on three other toolheads, at 0.10 mm layers, in multi-tool jobs
of up to 13.5 hours, with the tool offsets not yet checked (CORE One+ INDX,
3D-Fuel Pro PCTG, 2026-11-21 to 11-26).

## Review the G-Code

Before a final release, inspect the sliced result for:

- selected physical tool and nozzle, not only the preset label;
- bed mesh and offset behavior;
- temperature transitions;
- fan commands and chamber behavior;
- PA or Linear Advance commands;
- flow and feature-specific overrides (a feature flow ratio shown in the
  panel can be inactive: read what the G-code extruded);
- object, part and layer-range overrides. The config block at the end of the
  file lists the profile's values only. Since Preview 7 (PR 58), Tinman also
  writes a `TINMAN_OBJECT_OVERRIDES` section just above it, listing every
  value an object replaced, as `key: used value (global: replaced value)`.
  A VAL01 slice should list nothing there but the
  [allowed exceptions](#when-and-why-to-run-it);
- layer times: a layer that takes far longer than its neighbours, such as a
  long, slow bridge, gets its own fan and cooling history. Tinman (Preview 7
  and later, PR 98) warns about it after slicing and names its height;
- actual volumetric-flow range;
- layer heights and line widths consistent with the installed nozzle;
- model scaling and compensation;
- unexpected auxiliary, fiber, or tool-change commands;
- unintended calibration-mode commands.

Where the machine exposes live state, compare the important emitted commands
with the effective firmware values after printing begins. The last writer wins;
an earlier start-G-code command can be replaced by a later slicer command.

For a networked multi-tool printer, extend this review to the complete job
lifecycle. Confirm the uploaded file path, perform a real home before launch,
and audit not only the start tool but every load, purge, cutter, tool-change,
and unload command through the end block. Then verify the remote printer's
active filename, selected tool, temperatures, PA, and job progress after it
starts. A control request timing out does not establish its outcome; live state
is the authoritative record.

## Name, Version and Promote

A profile name should tell you, at a glance in a drop-down list, whether it is
safe to print with and what it is for. The field runs settled on these parts:

```text
Filament: STATUS - Machine - Nozzle - Brand Material - rNN
Process:  STATUS - Machine - Nozzle - Brand Material - Layer Purpose - rNN
```

The status always comes first and the revision last. The parts in between
came in two orders in the field runs: machine first on the Qidi and Snapmaker
printers, material first on the Prusa printers. Either works. Pick one order
for each printer and keep it, so that printer's lists sort the same way every
time. For example:

```text
CANDIDATE - 3D-Fuel Pro PCTG - CORE One+ INDX 8T 0.4 HF - r7
TUNED - Qidi Plus4 - 0.6mm - Elegoo PET-CF - r14
TUNED - Qidi Plus4 - 0.6mm - Elegoo PET-CF - 0.24mm Production - r25
```

Use ` - ` (space, hyphen, space) between parts. Avoid `|`, `/`, `\`, `:`,
`*`, `?`, `"`, `<`, `>`, `[` and `]`: profiles are saved as files, and Windows
does not allow these characters in file names. Tinman on macOS accepts `|`,
but a profile named that way cannot be shared with a Windows machine.

Rules that kept the field runs honest:

- **Status.** `CANDIDATE` while any stage is open. `TUNED` only after the
  required stages and a representative part pass for that exact machine,
  nozzle and material. `RETIRED - DO NOT USE` for anything superseded that must
  stay visible.
- **A new revision for each accepted change.** When a test changes an accepted
  value, save a new revision (`r09 -> r10`) and note which value changed and
  why. When a test confirms the current values, **do not** make a new revision:
  one K2 run finished four confirming tests with no change and stayed at r10.
- **A change to a `TUNED` profile is a new candidate.** Even one flag makes a
  new revision with the status `CANDIDATE`, and it returns to `TUNED` through
  VAL01. One PCTG profile went from r7 to r8 by one flag (**Don't slow down
  outer walls**) and was saved straight as `TUNED`, with a production part's
  grade standing in for VAL01 (CORE One+ INDX, 2026-11-24). The flag acts only
  on layers shorter than the minimum layer time, so the risk was small, but
  nothing recorded which part had stood in for VAL01 or what it covered. If an
  owner does accept a stand-in part, write which part, and why, in the notes.
- **Filament and process counters are independent.** The recommended release is
  a pair, such as filament r14 with process r25, not "both at r14".
- **Promote the tested file unchanged.** `TUNED` is the last `CANDIDATE`
  renamed, with its values byte-for-byte the same and a note of the release
  date. If anything changes during promotion, it is a new candidate. In
  Tinman, detach the new preset from the candidate before you retire the
  candidate (see below).
- **One current generation.** Keep one tuned filament per machine, nozzle and
  material, and one tuned process per layer height and purpose. Move older
  generations out of the active lists into a dated folder with a short note of
  what replaced them, so they can be restored.
- **Test values never reach a release.** Calibration tests leave unsaved test
  values in the presets (see
  [Running Tinman's Calibration Tests](25-running-tinman-calibrations.md#how-a-test-is-built));
  save only the one value the test chose.

**Promoting in Tinman: detach the new preset first.** In Tinman (OrcaSlicer
2.5.1 base, November 2026), saving a `CANDIDATE` under its `TUNED` name with
**Save as** can write the new preset as a *child* of the candidate. Its file
then holds `"inherits": "CANDIDATE …"` and stores only the name, ID and notes;
every tuned value still lives in the candidate. Retire the candidate, as the
rule above says, and the tuned preset is orphaned and loses its values. This
happened on the guide's first release.

1. Turn on **Preferences → Developer → Developer mode**. The save dialog
   shows its parent option only in developer mode.
2. Save the `TUNED` preset with the parent box ticked. It is labelled
   **Detach from parent** when the dialog sees a parent, and **Save without
   parent** when it does not. In the field run the first save offered **Save
   without parent**, unticked, and still wrote a child. Saving again under the
   same name with **Detach from parent** ticked fixed it.
3. Open the saved preset's `.json` file in the user `filament` folder and
   check that `inherits` is empty (`""`).
4. Only then retire the `CANDIDATE`, and reload Tinman to confirm the `TUNED`
   preset still shows the tuned values.

This was last checked in Tinman Preview 8 (2026-12-12), and no later change to
it is known. It is not limited to promotion. Any revision saved with **Save as** from
an earlier one can become its child: the first save of a PC-PBT r2 wrote a
child of r1 that held three keys (CORE One+ INDX, 2026-12-02). Detach every
revision, and check `inherits` each time.

**Save from the library preset, not a project copy.** A filament edited inside
a project becomes a project copy, shown in its slot as
`<name>(<project>.3mf)`. The slot shortens long names, so a reopened project's
copy can look like the library preset: one K2 Plus hole test was sliced from
an old revision's project copy that way, and only the G-code audit caught it
(2026-11-26). In Tinman before Preview 7, saving a project copy into the
library wrote `compatible_printers: []`, which offers the preset for every
printer, and no `filament_id` (K2 Plus, PCTG r12, 2026-11-29; CORE One+ INDX,
PCTG r8, 2026-11-24). Preview 7 keeps both from the source preset (PR 68).
A related path was fixed in Tinman Preview 9 (PR 135) and OrcaSlicer 2.5.3:
saving a project while a preset has unsaved edits, then reopening it, emptied
that preset's compatible-printer list. After any save, check the preset's
compatible printers.

**Prove the promotion.** After the save and the retirement:

1. Quit, open a fresh Tinman window, select the printer, and check that only
   the `TUNED` pair is offered for it.
2. Reslice the VAL01 project with that pair. Every executable G-code line
   should match the printed VAL01; only comments and preset names differ.
   Field gates matched 88,933 lines (CORE One+ INDX, PCTG r7), 113,150 lines
   (K2 Plus, PCTG r12) and 112,730 lines (K2 Plus, ABS r04).
3. Print the [TUNED confirmation Benchy](#tuned-confirmation-benchy).

**Check the preset files after every test session.** Calibration tests leave
unsaved test values in the open presets, and a quit can save them. On a K2
Plus on 2026-12-06, a quit took the Save branch of the unsaved-changes prompt
within about 0.3 s, with no dialog seen, and wrote a PA Pattern's test values
into the filament and process presets. The files were restored from verified
copies. The cause is still open; since Preview 7, Tinman logs how the quit and
unsaved-changes prompts were answered (PR 81). Keep a copy or a checksum of
every `CANDIDATE` and `TUNED` file, and compare them after each session.

Record with every revision:

- the parent printer and process profiles;
- slicer and firmware versions;
- accepted values and their experiment records;
- known limits and provisional values (for example "MVS not reached",
  "0.4 mm values inherited from 0.6 mm, not retested");
- the validated scope (see [Confirm the Operating Envelope](#confirm-the-operating-envelope));
- the VAL01 measurements, with how much of each allowance a pass used (see
  [Near-Limit Passes and Exceptions](#near-limit-passes-and-exceptions));
- date, author, and reason for change.

Keep tuned filament profiles machine-specific and restrict their compatibility
to the matching printer. Tinman can also scope a profile to one physical printer
and nozzle when you save it (**Printer scope**), so a profile tuned on one
machine does not appear for another. Preserve the generic or supplier profile
as an untouched reference.

**Twin profiles for parts that are annealed.** Annealing after printing changes
a part's size, so a profile for annealed parts needs its own shrinkage. Keep it
as a named twin beside the as-printed profile, for example
`TUNED - … - Annealed - rNN`, with only the size values different. Measure
them with [ANNEAL01](07-dimensional-accuracy.md#anneal01-annealed-twin-profile).
The twin is a release of its own: it passes its own VAL01, printed from the
twin, annealed on the production schedule and graded cold, with at least A, B
and C passing on the annealed part, before it is named `TUNED`.

*Exception, not a model:* the two field twins so far skipped that VAL01. Their
owner promoted them from measurements of the same pieces before and after
the anneal (CORE One L+, Fiberon PPS-CF10, 2026-11-28: as printed 100 %, twin
99.8 %; Qidi Plus4, the same filament, 2026-12-06: 100.4 % and 100.2 %). Record
such a release as an exception in the twin's notes, as for any
[release with an exception](#near-limit-passes-and-exceptions).

A visually improved coupon is still a candidate. Promote it only after a clean
project reproduces the slice and a representative functional part passes its
dimensional, fit, surface, and strength requirements.

## VAL01: Functional Bracket and Fit Coupon

VAL01 is a functional bracket with a fit coupon. It is the release gate: the
last print before a filament profile goes from `CANDIDATE` to `TUNED`, on every
printer and for every material.
Each calibration print tests one thing. VAL01 tests everything together, on a
part that has to work.

![The VAL01 model: a bracket with a cable channel, a windowed wall, gussets, a boss and clearance holes, and a fit coupon with four pins. Letters mark the pass marks A to H below; the inset shows the underside, where the deck over the channel has no hole. Rendered from models/val01_template.scad (v2), CC BY 4.0.](../assets/val01-model.png)

### When and Why to Run It

Run VAL01 after chapters 01–08 have chosen their values, with the exact
filament and process pair you intend to release. Slice it fresh from the saved
profiles, with no project-only changes, no object overrides and no supports:
the bridges are part of the test.

**Save first.** Every value the tests chose goes into a new `CANDIDATE`
revision before VAL01 is sliced. A value held only as a project or object
override is not part of the profile, so a VAL01 that passes with it has
validated something you cannot release (the K2 Plus run under
[The Stop Rule](#the-stop-rule) learned this).

**Allowed exceptions.** These settings don't change the profile under test.
Use them when needed, and write them in the record:

- support off on the VAL01 objects. The Tinman menu copy sets this itself, as
  its only object setting;
- the filament slot or extruder that prints VAL01;
- **Outer brim only**, or no brim, when the process brim is wider than about
  8 mm or includes an inner brim. Such a brim fills the Ø8 coupon holes and the
  Ø5.5 bracket holes on layer 1 and spoils criteria B and C. Spreading the
  pieces further apart is the other fix. Even an outer brim runs into the
  front opening of the cable channel; trim it before you grade D. Check
  layer 1 before printing with
  [BRIM01](17-others-tab.md#brim01-layer-1-brim-contact-check).

Anything else in the object-overrides list means the slice is not the
profile.

It was designed during the guide's tuning runs, on a CORE One+ INDX with PCTG
in November 2026. The profile there had passed every calibration test, but
nothing had yet shown that the values worked together on a real part. The
bracket puts the risky features of a typical functional print side by side:

- two 40 mm bridges, one of them under a solid deck that carries a boss (the
  layout that left craters on bridge decks in an earlier cooling test);
- 45° gussets;
- clearance holes for M5 and M3 screws;
- pins with 0.1 to 0.4 mm of clearance in 8 mm holes;
- flat tops with debossed text, seams, and a base that must sit flat;
- a tall wall that must not split.

Run it again as a regression check after a nozzle, hotend, firmware or slicer
change, when the profile is meant to stay `TUNED`.

### The Model

Download [models/val01_template.scad](../models/val01_template.scad)
(OpenSCAD source) or [models/val01.stl](../models/val01.stl) (labelled
"VAL01"). Both are version 2; see the [revision history](#val01-revision-history-why-v1-became-v2)
if you printed VAL01 before 1.2.1. The part is 70 × 85 × 38 mm.

![VAL01 dimensions in millimetres: top view of the bracket and fit coupon, front view of the bracket, and a section through the boss showing the blind bore and, dashed, the withdrawn v1 bore. Original drawing generated from models/val01_template.scad, CC BY 4.0.](../assets/val01-drawing.png)

- **Bracket:** a 70 × 40 × 8 mm base with a cable channel underneath, 40 mm
  wide and 4 mm tall, open at the front. That makes a 40 mm bridge with a 4 mm
  solid deck on top. An upright wall, 6 mm thick and 38 mm tall overall, has a
  40 × 12 mm window, which makes a 40 mm lintel bridge. Two 45° gussets, a
  Ø14 mm boss standing on the bridge deck, two Ø5.5 mm (M5 clearance) holes,
  two Ø3.4 mm (M3 clearance) holes, and a debossed label. The boss has a
  blind Ø5 mm bore, 10 mm deep, whose floor is the deck top, so nothing cuts
  through the bridge.
- **Fit coupon:** a plate with four Ø8.0 mm holes, and four 12 mm pins of
  Ø7.9, 7.8, 7.7 and 7.6 mm. Each pin carries 1 to 4 dimples on top: one
  dimple is the tightest (Ø7.9), four the loosest (Ø7.6).

**Known limitation: the dimples are hard to read.** On the PCTG runs (0.4 mm
nozzle) the dimples printed as short dashes, and the single dimple on the
Ø7.9 pin was barely visible on its small, rough top. The pins also stand in order: seen
from the coupon side, they run from 1 dimple (Ø7.9) on the left to 4 dimples
(Ø7.6) on the right, each in line with a hole. Note that order before you take
them off the plate. The marking does not affect the geometry under test.

Change only the label (`label` at the top of the `.scad` file), to the
material and revision under test, and export your own STL. Print at the profile's own layer height, on
the plate it will be used with.

**In Tinman.** **Calibration > Tuning Guide tests > VAL01 v2** (Preview 7 and
later) loads the same v2 pieces in a new project with the selected printer,
filament and process. It changes no preset. It differs from the download in
three ways:

- the label reads "VAL01";
- support is off on the object, its only object setting;
- the pieces are spread about 35 mm apart along Y (70 × 132 × 38 mm overall),
  so that a wide brim is less likely to reach the next piece's holes. In the
  download's layout the pins stand 8 mm from the coupon plate.

The menu copy suits a quick check. For a release print, render the label from
the template, as the K2 Plus, Qidi Plus4 and CORE One L+ runs did, and place
the pieces apart by hand if your brim is wide. Either way, check layer 1 in
the preview for brim inside the holes before you print.

### Pass Marks

Let the part cool for at least 30 minutes. Measure as for the dimensional
tests: at mid-side, on the upper half of walls, away from seams.

| # | Check | Pass if |
| --- | --- | --- |
| A | Bracket outside dimensions | base length 70.00 ± 0.15 mm; depth 40.00 ± 0.10 mm; wall thickness 6.00 ± 0.10 mm; boss Ø14.00 ± 0.15 mm; overall height 38.00 ± 0.10 mm |
| B | Clearance holes | an M5 screw (or a 5 mm drill shank) passes both Ø5.5 holes freely; an M3 screw passes both Ø3.4 holes freely. The screw test decides. Without screws, a hole that measures at least the screw size plus 0.2 mm (M5: 5.2 mm; M3: 3.2 mm) passes; a smaller reading is not yet a fail (see below). Record the boss bore (Ø5.0 nominal). |
| C | Fit coupon | at least the 3-dimple pin (Ø7.7, 0.3 mm clearance) slides fully through its hole by hand without force. Record the tightest pin that slides. |
| D | Bridges | channel underside: continuous strands, none dropped, sag at mid-span no more than about 0.5 mm (measured as below). Deck top, text and boss: no crater, hole or lifted strand. Lintel underside continuous. |
| E | Overhangs | the 45° gusset faces are clean, with no curl or droop |
| F | Surfaces | tops closed with no open channels; no rows of beads along top edges; the label legible; seams narrow; at most fine hairs of stringing |
| G | First layer and warp | sits flat on a flat surface without rocking; no corner lift over 0.2 mm; no bottom flare that stops a straight edge sitting flat |
| H | Layer adhesion | the wall survives a firm thumb push at its top, toward the front, with no crack or delamination. If you break a pin, it bends before it breaks. |

**Taking readings (A).** Take three readings each for length, depth, wall
thickness and height, and grade the mean. Read length and depth above the
first layer, and the boss on two diagonals that avoid its seam (the field
cases are in
[Dimensional Accuracy](07-dimensional-accuracy.md#measure-after-extrusion-is-stable)).
Re-measure any value that fails by 0.02 mm or less before you grade it:
single readings failed one PPS-CF part by 0.01–0.02 mm on three dimensions,
and three-reading means failed it on the wall alone (Qidi Plus4,
2026-12-04).

**Measuring sag (D).** With calipers, not photographs, measure the height of
each opening at both ends and at mid-span: the channel (4.0 mm nominal) and
the window (12.0 mm nominal). Record two numbers for each opening, as
[chapter 06](06-cooling-and-retraction.md#measure-sag-two-ways) defines them:

- **End-referenced sag:** the mean of the two end heights minus the mid-span
  height. It isolates the droop of the span, and it is the number D grades.
- **Absolute offset:** the mid-span height against the design height. It
  catches an opening that sits low along its whole length. On one PPS-CF
  VAL01 both openings were 0.8–0.95 mm low from end to end, while the
  end-referenced sag was only 0.03–0.04 mm (Qidi Plus4, Fiberon PPS-CF10, r5,
  **Thick external bridges** on, 2026-12-03).

A bridge strand hangs below its own layer, a thick one further, so the ends
of an opening read low before any sag (by 0.3–0.5 mm on two field setups).
Measuring mid-span alone against the nominal height over-reads the sag by
that much. A large absolute offset is not a fail of D: record it and
investigate it (see [If a Check Fails](#if-a-check-fails)), even when D
passes.

**Check the lintel and the tops in the preview (D, F).** Before printing,
look at the window's top layer in the preview. On a process with many walls
the 40 mm lintel in the 6 mm wall can slice as wall loops with no bridge infill
at all: ten mid-air loops on one 6-wall, 0.6 mm process (K2 Plus, 2026-11-26).
Grade it then as "no dropped loop", and say so in the written limit. Check the
fit coupon's top too: with six walls its 14 mm top had no top-surface path,
only wall loops, which leave pinholes where they meet (F).

**Corner lift (G).** Set the part on a flat reference surface and slide a
feeler gauge under each corner; record the largest reading and the method.

**The screw decides B.** The measured fallback (screw size plus 0.2 mm) is
conservative: a hole can measure under it and still pass its screw. On a
CORE One L+ the PMMA part's M5 holes measured 5.15–5.18 mm and its M3 holes
3.00–3.03 mm, and both screws passed freely (2026-11-26); PPS-CF M3 holes of
3.08–3.11 mm also passed their screw (2026-11-27). Try the screw before you
fail a hole on calipers alone.

These limits were written for a 0.4 mm nozzle and 0.20 mm layers, and first
used with PCTG. If a material or setup needs a different limit (a flexible or
high-shrink material, a larger nozzle, thicker layers), write the new limit and
the reason in the experiment log **before** printing. The limits field runs
have written so far are under
[Limits Written for Other Setups and Materials](#limits-written-for-other-setups-and-materials).

The tightest pin that slides (criterion C) is worth keeping: it is the
sliding-fit allowance for this material, nozzle and profile, and it is the
number to use when you design parts.

**Expected before the first print.** In the first run's dimension tests, 8 mm holes
came out about 0.05 mm small and small round parts slightly large. From that,
the 1-dimple pin probably won't fit, the 2-dimple pin may be snug, the 3-dimple
pin should slide and the 4-dimple pin will be loose. This was an inference
written before the first print; the measured result is under
"First result" below.

### Limits Written for Other Setups and Materials

Each of these was written down before the print it graded, with its reason.
They belong to the setup or material named, not to every printer. Any
criterion not listed kept the limit in the table above. The PC-PBT run on the
CORE One+ INDX kept every PCTG limit unchanged.

| Setup or material | Criterion | Limit as written | Why |
| --- | --- | --- | --- |
| 0.6 mm nozzle, 0.24 mm layers, 6 classic walls (K2 Plus; PCTG, then ABS) | D | channel sag no more than 0.5 mm, end-referenced, at the front, middle and back; edge strands may droop if they stay joined to the deck; deck top closed; lintel with no dropped loop | the deck's edges and the whole lintel print as mid-air wall loops on this process |
| same | F | pinholes where wall loops meet, on tops made only of wall loops, are a recorded limit, not a fail | the coupon's top has no top-surface path with six walls |
| Push Plastic PMMA, clear (CORE One L+) | F | label legible under raking light or against a dark background | clear debossing does not show in photographs |
| same | G | the ridge left by breaking off a zero-gap brim is trimmed before judging; elephant foot still fails | the material needed a wide, zero-gap brim |
| same | H | a pin may snap without bending; it fails only if it splits cleanly along one layer at light force | PMMA breaks at about 2 % strain |
| Fiberon PPS-CF10 (CORE One L+) | A, boss only | Ø13.80 ± 0.15 mm, written after BOSS01 and before the grade that used it | round outside features printed about 0.2 mm small on this printer and material |
| same | F, G, H | even fibre fuzz allowed; brim line trimmed; a pin may snap | a stiff, brittle filled material |
| Fiberon PPS-CF10 (Qidi Plus4) | A | means of three readings for length, depth, wall and height; boss read three times clear of the seam | single readings had failed by 0.01–0.02 mm |

![VAL01 v2 fit coupon in PCTG from a six-wall, 0.6 mm K2 Plus process: dark pinholes along the edges and between the holes, where wall loops meet. The 14 mm-wide top has no top-surface path at all, so this is a limit of the process's paths, recorded as a written F limit, not a filament fault. Field photograph from the guide's tuning runs, 2026-11-29; cropped and labeled.](../assets/field-tests/k2-pctg-val01-coupon-wall-loop-pinholes.jpg)

Under the 0.6 mm limits, PCTG passed D with 0.21 mm channel sag and ABS with
0.18 mm. The method transfers to any setup: write the limit first, and check
in the preview whether the lintel is a bridge and whether the tops have a
top-surface path. For the boss tests, see
[BOSS01](07-dimensional-accuracy.md#boss01-round-boss-sizes) and
[BOSS02](07-dimensional-accuracy.md#boss02-adaptive-boss-compensation). A boss limit written
for a small boss lapses once the filament has boss corrections.

### Near-Limit Passes and Exceptions

**Record the margin, not only the verdict.** A pass that used most of an
allowance is a design limit, not headroom. Write it into the profile's notes
as a rule for parts:

- PMMA passed D with 0.35 mm of the 0.5 mm allowed, so the notes can say
  "keep unsupported spans to 40 mm" (CORE One L+, 2026-11-26).
- A PPS-CF VAL01 window passed with 0.49 mm against about 0.5 mm. In
  production, a 42.4 mm floor bridge in the same profile printed loose,
  drooping strands along its whole length, and the part was rejected (CORE
  One L+, Fiberon PPS-CF10, 2026-11-27 and 12-07).

VAL01 grades one span on one geometry; it does not find a bridge limit. That
PPS-CF run had skipped the cooling and bridge model, relying on VAL01 instead.
The PMMA run on the same printer showed the reverse: the cooling model's 30 and
40 mm bridges hung strands at 60 % fan, yet VAL01's 40 mm bridges passed. Run
both.

**Run-to-run scatter.** VAL01's tightest limits are ±0.10 mm. One PPS-CF
profile printed VAL01's height as 37.91, 38.08 and 37.91 mm in three runs at an
unchanged Z scale, a spread of 0.17 mm (Qidi Plus4, 2026-12-03 to 12-05).
*Inference:* the changes between those runs (thick bridges, then contour
compensation) should not move the height, so most of the spread is likely
print and measurement scatter. Until more runs show how large it is, take the
three-reading means above, and re-measure near-limit values.

**Releases with an exception.** This guide's rule stands: `TUNED` needs every
check to pass. One owner promoted a PPS-CF profile with criterion A not passed
as written (boss 13.78 mm against 14.00 ± 0.15, height 37.88 mm against
38.00 ± 0.10), and its
notes and release record say so (CORE One L+, 2026-11-28). If you do the same,
write the criterion, the measured value and the reason in the notes, so the
next reader doesn't take the release for a full pass.

### If a Check Fails

Go back to the chapter that owns the defect, change one variable, and print
VAL01 again.

| Failed | Go back to |
| --- | --- |
| A | [Dimensional accuracy](07-dimensional-accuracy.md): shrinkage or contour compensation. A wall too thick by a fixed amount while lengths are right points to contour compensation, not shrinkage. Only the boss small while the frames are on size: read it again clear of the seam, then [BOSS02](07-dimensional-accuracy.md#boss02-adaptive-boss-compensation), or [BOSS01](07-dimensional-accuracy.md#boss01-round-boss-sizes) and a design allowance in other slicers |
| B, C | For B failed on calipers alone, try the screw first. Then [Dimensional accuracy](07-dimensional-accuracy.md#holes-and-fits): holes, polyholes, design allowance; [HOLE01](07-dimensional-accuracy.md#hole01-four-hole-bars) compares the fixes |
| D | [Bridges](06-cooling-and-retraction.md#bridge-controls); for craters on the deck, try **Extra bridge layers**. Deck edges loose while the middle is flat: the wall loops over the bridge (below). Openings low from end to end with little sag: test thick bridges on and off with [BAB01](06-cooling-and-retraction.md#bab01-bridge-ab-coupons) |
| E | [Cooling](06-cooling-and-retraction.md#cooling-test-method): overhang fan |
| F | [Flow ratio](05-flow-ratio.md), [top surfaces](08-seams-and-surfaces.md#top-and-bottom-surfaces), [retraction](06-cooling-and-retraction.md#retraction-test) |
| G | [Foundations](01-foundations.md): first layer and plate; warping materials in [material families](10-material-families.md). A flare taller than one layer: [FOOT01](07-dimensional-accuracy.md#foot01-elephant-foot-blocks). Corner lift on a high-shrink material: fix G before H (below) |
| H | [Temperature and the bond check](02-conditioning-and-temperature.md#a-simple-bond-check); normal fan in [cooling](06-cooling-and-retraction.md) |

**D: look at the bridge layer in the preview and the G-code.** Two field
cases failed for reasons the bridge settings themselves don't reach.

- *Walls over the bridge.* Every wall loop that crosses the deck prints first,
  in mid-air. With six walls and a 0.6 mm nozzle they were 31–32 % of the
  bridge layer's path, against 2–7 % on a 2-wall, 0.4 mm process, and the
  deck's edges sagged and came loose while its middle passed (K2 Plus,
  3D-Fuel Pro PCTG, 2026-11-27 to 11-29). Count the overhang-wall loops on the
  bridge layer in the preview. If the edges fail and the middle passes, the
  wall count is the suspect, not the bridge settings
  ([Walls over a Bridge](06-cooling-and-retraction.md#walls-over-a-bridge));
  that run then wrote a limit for its process (see the table above).
- *Layer time and fan.* A bridge setting chosen on a coupon (16 mm/s at 90 %
  bridge fan) made VAL01's channel-roof layer take about 5 minutes, against
  about 20 seconds for the layers around it, and a line showed at that height
  on every object on the plate. Neither half the bridge fan nor twice the
  bridge speed removed it (CORE One+ INDX, Push Plastic PC-PBT, 2026-12-07 to
  12-08; details in
  [chapter 06](06-cooling-and-retraction.md#keep-bridge-evidence-separate-from-normal-cooling)).
  A line at one height on every object is a layer-wide event: check that
  layer's time and fan in the G-code. Tinman's long-layer warning (Preview 7
  and later) names such a layer.

**G before H on high-shrink materials.** A base that curls can leave a step
where it moved, and the step reads like a weak layer. On the INDX PC-PBT
VAL01, A–F passed. G failed: the part rocked, with a corner lift of 0.68 mm
by a method not recorded. H failed: a line that caught a fingernail ran along
the back wall at Z 8, the top of the base, and a firm push made cracking
sounds, though nothing came apart (2026-12-06). Reprints with one change each
followed: the normal fan's maximum, the chamber warm-up minimum, the bed
temperature, the bridge fan and the bridge speed. Only the bed (115 → 120 °C)
moved G, from 0.78 to 0.51 mm by feeler gauge; the table is in
[Material Families](10-material-families.md#polycarbonate-and-pc-blends).
*Inference, the run's own, medium confidence:* G and H are one thermal-stress
problem, so fix G first and grade H again after it. The bond check of chapter
02 had been cancelled earlier in that run, so H had no bonding baseline to
compare with.

**G: check that the brim touches before you change anything thermal.** That run
changed fans, warm-up, bed and bridge speed over seven prints. All of them had a
brim gap of 0.1 mm and 0.2 mm of elephant-foot compensation, so the brim ended
about 0.3 mm short of the part and held nothing. A 25 mm outer brim with both
values at 0 cut the lift from 0.508 to 0.356 mm in one print and removed a line
at Z 4.2 that every earlier print had (2026-12-13/14). Run
[BRIM01](17-others-tab.md#brim01-layer-1-brim-contact-check) on the first
failure of G.

What was left did not come from adhesion. The part stayed flat while it was held
down and curled after it came off, and cooling the bed slowly from 120 to 60 °C
over about half an hour gave the same 0.356 mm. *Inference:* stress built up
while the part printed in a chamber far below the material's softening point, and
released when the plate let go. That is a limit of the machine and the material
together: the choices are a hotter chamber, annealing the part while it is
clamped flat, a filled grade, or a written limit for that material
([the Stop Rule](#the-stop-rule)). The profile is still a `CANDIDATE`.

A profile becomes `TUNED` only when every check passes, plus whatever sign-off
your own process requires. Record the result, the measurements and the
tightest sliding pin in the profile's notes.

### The Stop Rule

**When and why.** After a failed check the loop is: the owning chapter, one
change, VAL01 again. The loop needs an end, or a run drifts. On one K2 Plus
PCTG run, VAL01 failed D and G (r11, 2026-11-26), and six custom bridge plates
followed in four days, two to four settings on each, with every fix held in
project and object overrides and none taken back to VAL01
([Worked Examples](26-worked-examples.md#the-second-detour)). The owner
stopped the series. The review that followed found three gaps: no D limit had
been written for the run's 0.6 mm nozzle and 0.24 mm layers, though the pass
marks ask for one; the guide's cooling model had not been rerun on the new
nozzle; and the custom plates had no guide section.

![Flow chart for a failing VAL01 check: rule out the hardware, make one change in the owning chapter, save every measured value into a new CANDIDATE, slice VAL01 fresh and print it. If the same check fails twice, stop and decide: accept the limit in the profile's notes or change the process, without starting a new series of test plates. The K2 Plus PCTG run that led to the rule passed VAL01 one print after it was adopted. Original diagram, CC BY 4.0.](../assets/stop-rule.png)

**The rule.**

1. After a failed check: the owning chapter, one change, VAL01 again.
2. Before that VAL01, save every measured value into a new `CANDIDATE`.
   Project and object overrides are not part of the profile.
3. Before you read a second result, rule out the hardware: the nozzle, the
   toolhead cover and duct, and the chamber control. On the K2 Plus a leaking
   cover moved bridge sag more than any setting
   ([chapter 06](06-cooling-and-retraction.md#check-the-cooling-hardware-first)),
   and a nozzle damaged in a collision flattened a temperature tower
   ([chapter 02](02-conditioning-and-temperature.md#when-a-tower-loses-a-trend-it-showed-before)).
4. **If the same check fails twice, stop**, and decide before the next print.
   Either accept the limit and write it, with the measured value, into the
   profile's notes; or change the process (fewer walls, another layer height,
   another nozzle) and treat the result as a new release pair. Don't start a
   new series of test plates.
5. Make a new test only when the guide has none for the question, and write
   it up (see [Know When to Stop](00-how-to-use-this-guide.md#know-when-to-stop)).

**Signs that you need it:** more than one print since the last VAL01 for the
same check; values that no saved revision holds; a plate with several
settings side by side whose winner never goes back to VAL01.

**Evidence and limits.**

- *K2 Plus, 3D-Fuel Pro PCTG, 0.6 mm, 2026-11-29 and 11-30.* The plan that
  wrote the rule saved r12 from measured values only, wrote the 0.6 mm D limit
  (see [Limits Written for Other Setups and Materials](#limits-written-for-other-setups-and-materials))
  and printed one VAL01. A–H passed, and the profile was released as `TUNED`
  r12 the next day.
- *K2 Plus, Push Plastic ABS, the same process, 2026-12-05 to 12-10.* The next
  run kept to the guide's order with the rule in place, and passed VAL01 at
  the first attempt after 13 prints. The PCTG run on the same printer had taken
  about 24 from 2026-11-21 to its release.
- *Not settled: a planned series of one-change VAL01 reprints.* The CORE One+
  INDX PC-PBT run above failed G on all five VAL01 prints where G was
  measured: a first print and four reprints with one change each. The bed
  temperature change was the only one that moved it. Under the rule, the
  decision would have come after the second failure. Whether a planned series
  of one-change reprints counts as "a new series" is the owner's call for each
  run. If you continue, write the plan and its end point before the third
  print.
- The rule came from one printer's runs. It is a process rule and
  printer-neutral, but no run has yet taken its "change the process" route.

### Field Results

**First result: PCTG passed VAL01 and was released as `TUNED` r7.** VAL01 was
printed twice on 2026-11-21 on a CORE One+ INDX with 3D-Fuel Pro PCTG and the
same profile pair: run 1 from the v1 model, run 2 from v2. Run 1's bridge
failed because of the model (see the
[revision history](#val01-revision-history-why-v1-became-v2)). Run 2 passed
every check, graded from measurements of the part, photographs and the sliced
G-code. With the owner's approval the profile was released the same day as
`TUNED - 3D-Fuel Pro PCTG - CORE One+ INDX 8T 0.4 HF - r7`, with every value
unchanged from the tested r7, and the `CANDIDATE` was retired. A fresh slice of
VAL01 with the released profile gave G-code identical to the passing run, all
88,933 lines apart from comments. It was the first release through VAL01.

The pass covers this scope only: one toolhead with a 0.4 mm high-flow nozzle,
0.20 mm layers (a balanced process with Monotonic top surfaces), a
high-temperature plate at 85 °C, and the enclosure vent closed with the
chamber warmed to 40 °C.

| # | Run 2 (v2), measured or seen | Result |
| --- | --- | --- |
| A | base 70.12 mm (+0.12), depth 40.00, wall 6.01, boss Ø13.88 (−0.12), height 37.93 (−0.07) | pass |
| B | the Ø5.5 hole measured 5.41 mm and the Ø3.4 hole 3.24 mm, so both clear their screws by more than 0.2 mm; graded by measurement, without a screw test | pass |
| C | the 2-, 3- and 4-dimple pins slide by hand; the 1-dimple pin (Ø7.9) does not; tightest sliding pin Ø7.8 | pass |
| D | channel strands continuous, channel height 3.8 mm at mid-span against 4.0 nominal (about 0.2 mm sag); deck top with no crater, hole or lifted strand; window 11.68 mm at mid-span against 12.0 (about 0.3 mm) | pass |
| E | gusset faces clean (photographs) | pass |
| F | tops closed, label crisp, one fine hair at a wall corner (photographs) | pass |
| G | no rocking on a flat surface | pass |
| H | no crack on the thumb push | pass |

- **Sliding fit:** the tightest pin that slides is Ø7.8 in a Ø8.0 hole. So
  PCTG's sliding-fit allowance with this profile is 0.2 mm on the diameter,
  one step tighter than the 0.3 mm expected above. This was checked by hand,
  not inferred.
- **Sag:** only the mid-span heights were measured, so both sag figures assume
  the ends of each opening came out at their nominal height. *Inference:* the
  overall height came out 0.07 mm under, so the error from that assumption is
  small. Measure both ends next time (see the pass marks).
- **Holes:** the small holes came out 0.09 mm (Ø5.5) and 0.16 mm (Ø3.4)
  under size, the small-hole effect described in
  [Dimensional Accuracy](07-dimensional-accuracy.md#holes-and-fits). They
  still clear their screws. Allow for it when you design small holes.
- **Deck top:** no crater on either run. Both times the G-code printed the
  solid infill over the channel bridge at about 233 mm/s, the condition
  suspected of leaving craters in the earlier cooling test. If craters appear
  on a production part, try **Extra bridge layers** next.
- **Rings on the pins:** on both runs each pin shows two faint rings, about
  5 mm and 8 mm up. The G-code changes the conditions at exactly those
  heights. At Z 5 the coupon plate ends and the part fan steps up from 10 % to
  14 %. At Z 8 the bracket base ends, the layer time drops to about 8 s, and
  the pin walls slow from 200 to 120 mm/s. The filament fed per pin layer stays
  the same.
  - *Inference:* these are gloss changes at feature transitions (see the
    [surface artifact map](08-seams-and-surfaces.md#surface-artifact-map)),
    not over-extrusion.
  - They did not stop the pins sliding.
- **Cosmetic only:** the front strand at the channel mouth is slightly wavy,
  and one thin string hangs in the channel.
- **Not covered by this pass:** other layer heights, the other toolheads,
  multi-tool jobs, and prints much longer than this one (about 70 minutes).

**Results since the first release.** All on VAL01 v2, graded by each printer's
owner from caliper readings and photographs. Sag is end-referenced.

| Printer and process | Material | Print | Result | Tightest sliding pin |
| --- | --- | --- | --- | --- |
| K2 Plus, 0.6 mm nozzle, 0.24 mm layers, 6 walls | 3D-Fuel Pro PCTG | r11, 2026-11-26 | failed D (the channel collapsed, about 2 mm sag, at 40 % bridge fan) and G (a flare 0.57 mm per side, 1.1 mm tall) | Ø7.9 did not go |
| same | same | r12, 2026-11-29; the same G-code again on 2026-12-01 after a toolhead cover change and on a new roll | A–H pass under the 0.6 mm limits: channel sag 0.21 mm, lintel 0.32 mm, no flare. `TUNED` r12 | Ø7.9, with minimal force |
| same | Push Plastic ABS | r4, 2026-12-09 | A–H pass at the first attempt: channel sag 0.18 mm, lintel 0.10 mm. `TUNED` r04 | Ø7.8, tight |
| Qidi Plus4, 0.4 mm, 0.16 mm layers, 6 walls | Push Plastic ABS | r05, 2026-11-25 | failed A (base 70.39 × 40.41 mm at Shrinkage (XY) 99.8 %) and D (dropped, tangled strands with thick bridges off) | not graded |
| same | same | r06, 2026-11-26 | A–H pass at 100 % with thick bridges on; channel 4.03 / 3.90 / 3.95 mm and window 11.72 / 11.60 / 11.70 mm (end, middle, end). `TUNED` r06 | Ø7.8 |
| same | Fiberon PPS-CF10 | r5 to r7, 2026-12-03 to 12-05 | r5: both openings 0.8–0.95 mm low from end to end; r6, thick bridges off: wall 6.11 mm; r7, contour compensation −0.03 mm: A–H pass. `TUNED` 2026-12-06 | Ø7.8 |
| CORE One L+, 0.4 mm, 0.20 mm layers | Push Plastic PMMA | r10, 2026-11-25 | A–H pass under the PMMA limits: channel sag 0.35 mm, lintel 0.17 mm. `TUNED` 2026-11-26 | Ø7.8 |
| same | Fiberon PPS-CF10 | r3, 2026-11-27 | A not passed as written (boss 13.78 mm, height 37.88 mm); window sag 0.49 mm. Released by the owner with the exception noted | Ø7.9; all four pins slide |
| CORE One+ INDX, 0.4 mm high-flow, 0.20 mm layers | Push Plastic PC-PBT | r7, ten finished prints, 2026-12-06 to 12-14 | A–F pass; G fails: corner lift 0.356 mm at best, with a brim that touches (see [If a Check Fails](#if-a-check-fails)); H failed on the first print and was not graded again. Still `CANDIDATE` | Ø7.8, tight |
| Qidi Plus4, 0.4 mm, 0.16 mm layers | Filamatrix Nylon Kevlar (PAKV) | r7, 2026-12-22 | failed D (the 40 mm deck's strands dropped, with thick bridges on at 16 mm/s) and F (label unreadable over that deck). C borderline; A and B not measured. Still `CANDIDATE`; [bridge coupons](06-cooling-and-retraction.md#bab01-bridge-ab-coupons) were printing at the time of writing | only the Ø7.6 went in, snug; the Ø7.7 was tight |

![VAL01 v2 in PCTG on a K2 Plus with a 0.6 mm nozzle, failing D: the channel underside has collapsed into tangled loops, about 2.0 mm of sag against a 0.5 mm limit, and the window lintel sags in a curve with loose strands. Both printed at 40 % fan and 16 mm/s. Field photograph from the guide's tuning runs, 2026-11-26; cropped and labeled.](../assets/field-tests/k2-pctg-val01-channel-collapse.jpg)

![Two VAL01 v2 passes on materials other than PCTG, front views. Left: clear PMMA r10 on a CORE One L+ (channel sag 0.35 mm, lintel 0.17 mm). Right: black ABS r4 on a K2 Plus with a 0.6 mm nozzle (channel sag 0.18 mm, lintel 0.10 mm). Square window and channel edges, straight gussets and only fine hairs are what a pass looks like. Field photographs from the guide's tuning runs, 2026-11-25 and 2026-12-09; cropped and labeled.](../assets/field-tests/prusa-core-one-lplus-pmma-k2-abs-val01-v2-pass.jpg)

- *Observed:* with the first release (INDX PCTG) included, the tightest
  sliding pin was Ø7.8 (0.2 mm on the diameter) in six of eight cases. The two
  Ø7.9 cases were PCTG on a process with polyholes and 0.08 mm hole
  compensation, and PPS-CF, whose round outside features printed small.
  *Inference:* 0.2 mm is a sensible first allowance to check on a new setup,
  not one to assume. Each profile's own VAL01 measures it.
- *Observed:* most failures were things the calibration coupons had not shown:
  a frame-derived scale that over-corrected a dense part (Qidi ABS), openings
  that sat low end to end (Qidi PPS-CF), a small boss (CORE One L+ PPS-CF),
  and a curling base (INDX PC-PBT).
- *Observed:* the Qidi nylon failed on a span its coupons never graded. The
  cooling plate's decks had shifted sideways, so only the 10–30 mm bridges could
  be judged, and the first 40 mm bridge anyone graded was VAL01's. If a coupon
  is spoiled, the values it should have set are still open: write that down and
  print it again before VAL01.

![VAL01 v2 in a Kevlar-filled nylon on a Qidi Plus4, seen from above: strands from the failed 40 mm deck hang loose under the bracket, and the label printed over that deck cannot be read. Thick external bridges on, 16 mm/s, 50 percent fan. Field photograph from the guide's tuning runs, 2026-12-23; cropped, background blurred and labeled.](../assets/field-tests/qidi-pakv-val01-deck-strands.jpg)

### VAL01 Revision History: Why v1 Became v2

- **v1 (2026-11-21, withdrawn).** The boss's Ø5 mm bore ran down through the
  4 mm deck into the cable channel. On the first bridge layer, the slicer had
  to print the bore's edge as a loop of wall with nothing under it: the run-1
  G-code has 66 "Overhang wall" segments within 6 mm of the bore. The bridge
  strands were cut by the hole and anchored on that loose loop.
  - *Observed:* on run 1 the strands tangled around the bore and were
    continuous everywhere else.
  - *Inferred, from the G-code:* the loop in mid-air caused the tangle. A
    hole through a bridged span would fail with almost any filament, so v1
    tested the model, not the profile.
- **v2 (2026-11-21, current).** The bore is blind: it starts on the deck top
  (Z 8) and is 10 mm deep, so the deck is one unbroken 40 mm bridge. That is
  the condition criterion D is meant to check. Nothing else changed: the
  outside size, holes, pins, label and pass marks A–H are the same, and the
  files keep their names.
  - *Observed on run 2:* the bridge held, with no tangle under the bore. The
    run-2 G-code has no wall moves around the bore on the bridge layer, and
    the strands run straight across. That supports the inference above.
- If you printed v1, print v2 before you grade the bridges (D).

## TUNED Confirmation Benchy

**When and why.** Promotion is a file operation, and it can go wrong in ways
that a resliced VAL01 does not show: the printer may still load the retired
candidate as its default, a slot may still point at it, or the new preset may
be a child that loses its values. The first print on the new `TUNED` names
checks the promotion itself, and gives a graded record of a second, unrelated
shape. A stock Benchy suits it: the tuning path starts with one (see
[chapter 24](24-benchy-inspection-and-measurement.md)), so the two boats make
a before-and-after. Print it right after promotion.

**The model and settings.** The stock 3DBenchy at 100 %:
**Calibration > Tuning Guide tests > 3DBenchy** (Preview 7 and later; it sets
support off on the object), or the original STL. Slice it from the `TUNED`
pair exactly as saved, in a new project. Held fixed: every value in the pair.
Allowed, if recorded: the filament slot, and the brim. One field run turned
the brim off; the other kept the process's 25 mm brim.

**Procedure.**

1. Promote, including the checks in
   [Name, Version and Promote](#name-version-and-promote).
2. Start a new project and select the printer only. Check that the `TUNED`
   filament and process load as its defaults, and that the retired
   `CANDIDATE` is not offered.
3. Load the Benchy and slice. In the G-code, check the start block, the key
   values against the `TUNED` notes (temperatures, PA, flow ratio, MVS,
   retraction, fans) and the object-overrides section (support off, plus any
   recorded brim change).
4. Print. After at least 30 minutes of cooling, grade it with
   [chapter 24](24-benchy-inspection-and-measurement.md): every official
   feature, and the overall dimensions.
5. After quitting, confirm that the `TUNED` files have not changed.

**Pass marks.**

| Check | Pass if |
| --- | --- |
| Promotion | the `TUNED` pair loads as the printer's default; the G-code carries its values; the files are unchanged after the session |
| Features | each official feature is acceptable, or its defect is a known limit already in the profile's notes |
| Overall size | length, width and height within ±0.10 mm of 60.00 / 31.00 / 48.00 mm. *Provisional:* borrowed from VAL01's A, and measured on one boat so far |
| Before and after | when the run's first Benchy failed, the defect that failed it is gone |

Small vertical bores, such as the chimney, read small
([chapter 24](24-benchy-inspection-and-measurement.md#official-nominal-dimensions-at-100-scale)).
Record them; they are not graded here.

**If it fails.**

- The wrong presets load, or the G-code values differ from the notes: the
  promotion failed. Go back to
  [Name, Version and Promote](#name-version-and-promote) (detach from parent,
  compatible printers, slot defaults). The profile is not confirmed until the
  reload check and this print agree.
- A feature defect that VAL01 did not show: record it, and route it with the
  [diagnostic matrix](diagnostic-matrix.md). A fix is a new `CANDIDATE`
  revision, not an edit to `TUNED`.
- Overall size out while VAL01's A passed: measure again before you act. A
  thin-walled hull and VAL01's dense base are different geometry, so don't
  change the shrinkage from the Benchy alone.

**Evidence and limits.**

- *Qidi Plus4, 0.4 mm, Push Plastic ABS, `TUNED` r06 with process r04,
  2026-11-26.* The `TUNED` pair loaded as the printer's defaults; the
  object-overrides section showed support off only. Two printer hardware stops
  unrelated to the profile came before the print that completed. Measured
  after an overnight cool: 59.98 × 31.06 × 47.96 mm, chimney bore 2.81 mm,
  bow hole 3.95 mm, rear window 8.98 mm. The tops of the rectangular windows
  had small loose strands. Graded a pass.
- *K2 Plus, 0.6 mm, 3D-Fuel Pro PCTG, `TUNED` r12, 2026-11-30.* Brim off, at
  the owner's request. It was the after-picture to the run's first Benchy,
  whose bow had curled and been ploughed by the nozzle: the bow was now
  smooth. Recorded as known characteristics of the pair: illegible bottom
  lettering, beads along the gunwale top, and a loop of strand at one door
  arch. Graded from photographs only; no dimensions. Fans, toolhead cover,
  nozzle, retraction and process all changed between the two boats, so this
  confirms the whole setup, not any one setting.
- Two printers, two materials. Not yet tried on a multi-tool printer, or as
  the short confirmation after a [regression trigger](#regression-triggers).

## Tuning Prints and Validation Prints

![The same PET-CF part after three support settings on its validation print: r05 concentric interface (swirls), r06 ironed solid interface (fused), r07 spaced interface with 100 % interface fan (clean). Field photographs from the guide's tuning runs, 2026-11-19 and 2026-11-20; cropped and labeled.](../assets/field-tests/qidi-pet-cf-support-interface-r05-r07.jpg)

Tuning prints are printed **without supports**, so that supports do not hide or
cause the defect being tuned. Validation prints are printed the way production
will print them, **with supports** where the part needs them. Support settings
are then tuned on the validation part, not on coupons. A PET-CF run's
support-interface lessons are in [Worked Examples](26-worked-examples.md).

**VAL01 is the exception: it is always printed without supports**, because its
bridges are under test. A production part of your own, printed alongside it,
follows the rule above. On one Qidi Plus4 run, the first ABS VAL01 was sliced
with supports, following the general rule. Both 40 mm spans would have printed
on support interface, so D could not have been graded; the print was cancelled
during the heat soak and reprinted without supports (2026-11-25).

## Regression Triggers

Run at least a short confirmation after:

- changing nozzle, hotend, extruder, cooling duct or toolhead cover, including
  refitting one after a collision;
- updating firmware or slicer behavior. After a firmware update, also check
  that printer-side settings and macros survived: one update replaced the
  printer's configuration file and dropped a user include, and the next start
  was refused (FibreSeek Seeker 3, 2026-12-01);
- switching material color, formulation, or lot;
- changing temperature, MVS, or PA materially;
- changing enclosure or chamber operation;
- observing a sudden quality change from a previously stable profile.

The cleanest confirmation reprints the last graded file unchanged, so that
only the hardware or firmware differs. Physical conditions can outweigh any
setting: on a K2 Plus a leaking toolhead cover took the same bridge G-code
from 0.49 to 1.16 mm of sag over 40 mm
([Check the Cooling Hardware First](06-cooling-and-retraction.md#check-the-cooling-hardware-first)).

## Release Decision

Use the [profile release checklist](../templates/profile-release-checklist.md).
A released profile should state what it is optimized for: visual quality,
balanced use, speed, strength, dimensional work, or a specific process. One
profile does not need to win every tradeoff.
