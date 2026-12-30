# Running Tinman's Calibration Tests

> **At a glance**
> - **Decide:** how to run a Calibration-menu test, or one of the guide's own test parts, without its traps
> - **Test:** the safe recipe: open the filament from its slot, check the slot the test prints from, check the preview
> - **Keep:** only the value the test chose; discard the other test edits

The earlier chapters explain *what* each test measures and *how to judge* it.
This chapter explains how to run the tests in Tinman's **Calibration** menu
without the traps that cost the guide's field runs whole prints: the test
changing the wrong filament, objects printing from the wrong slot, a ramp that
silently goes flat, and test values leaking into a saved profile.

This edition describes Tinman Preview 9 (`v2026.12.14-preview.9`), which is
still built on OrcaSlicer 2.5.1, and names the changes in builds after it. Its
calibration tests are OrcaSlicer 2.5.1's with the Tinman changes listed at the
end. Several of those changes are not in any OrcaSlicer release yet, so
OrcaSlicer 2.5.1–2.5.4 and older Tinman builds still have the traps they
remove. Lines that differ by build name the build,
and the [Known Issues](#known-issues-in-current-builds) tables list each trap
by build.

## The Calibration Menu

| Menu item | Measures | Chapter |
| --- | --- | --- |
| **Temperature** | nozzle temperature | [Conditioning and temperature](02-conditioning-and-temperature.md) |
| **Max flowrate** | maximum volumetric speed (MVS) | [Volumetric flow](03-volumetric-flow.md) |
| **Pressure advance** | pressure advance (PA): Tower, Line or Pattern | [Pressure advance](04-pressure-advance.md) |
| **Adaptive pressure advance** | PA at several flows and accelerations, then a fixed/adaptive check tower; builds after Preview 9 | [Pressure advance](04-pressure-advance.md#when-a-fixed-value-is-not-enough) |
| **Adaptive layer height** | the thinnest and thickest good layers, then a fixed/adaptive comparison; builds after Preview 9 | [Quality tab](12-quality-tab.md#adaptive-layer-height) |
| **Adaptive hole compensation** | the error of round holes from 2 to 16 mm, saved as a correction for each size; run it after **Dimensional accuracy**; builds after Preview 9 | [Dimensional accuracy](07-dimensional-accuracy.md#hole02-adaptive-hole-compensation) |
| **Adaptive boss compensation** | the error of round posts from 4 to 20 mm, saved as a correction for each size; run it after **Adaptive hole compensation**; builds after Preview 9 | [Dimensional accuracy](07-dimensional-accuracy.md#boss02-adaptive-boss-compensation) |
| **Flow ratio** | flow ratio: Pass 1, Pass 2, YOLO, YOLO (Perfectionist) | [Flow ratio](05-flow-ratio.md) |
| **Retraction** | retraction length | [Cooling and retraction](06-cooling-and-retraction.md#retraction-test) |
| **Cornering** | jerk or junction deviation | [Motion diagnostics](19-motion-diagnostics.md) |
| **Input Shaping** | shaper frequency and damping | [Motion diagnostics](19-motion-diagnostics.md) |
| **VFA** | speed-dependent wall texture | [Motion diagnostics](19-motion-diagnostics.md#use-a-vfa-sweep-for-speed-dependent-texture) |
| **Tuning Guide tests** (submenu) | the guide's own test parts, each at one setting, including **Full-bed first layer** | [Tuning Guide Tests](#tuning-guide-tests) |
| **Calibration Guide** | opens this guide | - |

The items work only in the **Prepare** view. Each dialog's round help button
opens the matching chapter of this guide.

No menu item measures strength. **Bond check** ranks layer bonding between
candidate settings; it does not measure strength (see
[A Simple Bond Check](02-conditioning-and-temperature.md#a-simple-bond-check)).

## Tuning Guide Tests

Since Preview 7, **Calibration > Tuning Guide tests** loads the guide's own
test parts, in the guide's order. Unlike the tests above, these entries change
no preset and nothing in them varies by layer. Each starts a new project with
the selected printer, filament and process, and prints the part at that one
setting.

| Entry | Chapter | Model | Object settings |
| --- | --- | --- | --- |
| **3DBenchy** | [24](24-benchy-inspection-and-measurement.md) | stock Creative Tools model at 100 % | support off |
| **First layer** | [01](01-foundations.md#measure-the-first-layer-not-only-look-at-it) | five 40 × 40 × 0.8 mm squares: bed centre and 20 mm in from each corner (centre only on a bed under 170 mm) | support off |
| **Full-bed first layer** | [01](01-foundations.md#full-bed-first-layer-test) | one first layer over 95 % of the bed | support off, no brim |
| **Bond check** | [02](02-conditioning-and-temperature.md#a-simple-bond-check) | three 10 × 5 × 45 mm bars | support off |
| **Cooling and bridges** | [06](06-cooling-and-retraction.md#cooling-test-method) | 100 × 90 mm plate: 10, 20, 30 and 40 mm bridges under 2 mm decks, 30–70° fins, pins | support off |
| **Cooling and bridges, fins to 65°** | [06](06-cooling-and-retraction.md#fins-to-65-for-stiff-filaments) | the same plate without the 70° fin, for stiff or fibre-filled filaments; builds after Preview 9 | support off |
| **Dimensional accuracy** | [07](07-dimensional-accuracy.md) | DIMS01: 120, 80 and 40 mm frames and a bar with 3, 5, 8 and 10 mm holes | support off |
| **Seams** | [08](08-seams-and-surfaces.md#a-seam-test-that-works) | five shapes | support off |
| **Top surface A/B** | [08](08-seams-and-surfaces.md#top-and-bottom-surfaces) | two rows of three shapes | support off; top surface pattern A Monotonic Line, B Monotonic |
| **Top surface speed** | [08](08-seams-and-surfaces.md#top-surface-speed-test) | the same two rows; builds after Preview 10 | support off; top surface speed A the process's own, B half of it |
| **VAL01 v2** | [09](09-validation.md#val01-functional-bracket-and-fit-coupon) | the VAL01 v2 pieces, labelled "VAL01", spread about 35 mm apart along Y | support off |

The models match the guide's own in size and shape. VAL01 differs in two ways:
its label is neutral, so render your own from the template for a release print,
and its pieces are spread so that a wide brim can't reach the holes (see
[VAL01's model](09-validation.md#the-model)).

Check three things before slicing:

- **The slot.** These entries change no filament and leave their objects on
  filament 1, so the slot rule (Preview 8 and later, recipe step 6) doesn't apply to
  them. On a multi-filament printer, select the objects, press the number key
  of the slot you are testing, and check the filament column in the Objects
  list.
- **The brim.** The parts take your process's brim as it is. A brim wider than
  the gap between two pieces can fill the next piece's holes on layer 1.
  DIMS01 is spaced for brims up to about 27 mm. The guide's own VAL01 layout
  tolerates only about 8 mm, which is why the menu copy is spread. A brim can
  also fill an opening in its own piece, such as the floor of VAL01's cable
  channel. Before grading holes or openings, look at layer 1 in the preview. If
  brim lies inside one, narrow the brim (outer brim only) or spread the pieces
  for that print.
- **The overrides.** The object settings in the table are the only ones. Since
  Preview 7 the G-code lists them (see
  [What Each Test Changes](#what-each-test-changes)). A menu test should list
  nothing but support, the filament slot you set, and the settings in the
  table.

## How a Test Is Built

Knowing what the generator does explains every trap below. This section is
about the tests in the upper part of the menu; the Tuning Guide tests change no
preset. When you start a test, Tinman:

1. starts a new project containing only the test model;
2. writes some test settings onto the model itself (stored in the project),
   such as its own brim. Since Preview 7 they include support off, and since
   Preview 8 the filament slot;
3. changes the **process, filament and printer presets that are open for
   editing**, without saving them. They show a `*` as modified;
4. for the tower tests (Temperature, Max flowrate, PA Tower, Retraction, VFA,
   Cornering, Input Shaping), keeps the ramp (the start, end and step you typed)
   with the open plate. Builds after Preview 9 save it in the project file
   (PR 147); **Preview 9 and older do not**. PA Pattern and Flow ratio are
   different: their values are stored on the plate and the coupons, and survive
   a save in any build.

Four consequences follow:

- **The test changes the filament that is open for editing**, which is the one
  you last opened with a slot's edit (pencil) button. It is not necessarily
  the filament you meant to test.
- **The test prints from that filament's slot (Preview 8 and later).** Tinman puts the
  test objects on the slot the filament was opened from, as long as that slot
  still holds it (otherwise on the first slot that does), and a notification
  names the slot and the filament. If no slot holds it, because the slot's
  filament was changed after its editor was opened, the objects stay on
  filament 1 and a warning says the test prints without its changes. Checked
  in the app on 2026-12-13, in a Tinman build containing PR 107: a temperature
  tower's changes and its object landed in the same slot, and the Tuning Guide
  tests stayed on filament 1; a filament opened from another slot follows the
  same code but was not tried. *Preview 7 and older, and OrcaSlicer 2.5.4:*
  the objects start on filament 1 (see recipe step 6).
- **Test values sit in your presets as unsaved edits.** For example, after
  **Max flowrate** the edited filament shows an MVS of at least 200, and after
  **Temperature** its nozzle temperature equals the tower's start temperature.
  Saving the preset at that moment writes those test values into your profile.
- **A reopened tower project may have lost its ramp.** A project saved by
  Preview 9 or older, or by another slicer, slices as a plain model at one
  value, with no warning. Generate the test again from the menu instead. On a
  Qidi Plus4, a temperature tower saved as a project and reopened would have
  printed entirely at 270 °C; the check of its G-code before sending caught it
  (2026-12-16). Projects saved by a build after Preview 9 keep the ramp
  (PR 147), but an older build that opens one drops it. In every case, check
  the ramp in the preview.

## The Safe Recipe

Use this sequence for every test. It takes a minute and prevents the most
common wasted prints.

1. **Start from a clean state.** Select the printer, nozzle, process and the
   filament profile you are tuning. Save or close any project you care about.
2. **Open the filament you are testing.** Click the edit (pencil) button on the
   filament slot that will print the test, look at it, and close it. That
   filament is now the one the test changes and, since Preview 8, the slot the
   test prints from.
3. **Check the filament's own limits.** Its **Max volumetric speed** must be
   above the top of a Max flowrate ramp, and its flow ratio must be the value
   you mean to test around. Before a PA test, enter the MVS from
   [chapter 03](03-volumetric-flow.md): the PA tests take their speeds from it.
4. **Run the test** from the **Calibration** menu. Fill in the dialog, then
   read every field back before **OK**: a type button refills the temperature
   range, and in some builds a typed value landed in the wrong Max flowrate
   field.
5. **Answer the new-project question.** If Tinman asks what to do with modified
   presets, choose to transfer them into the test project. Since Preview 7,
   Cancel at this prompt, or at the "save first?" prompt before it, stops the
   test and leaves the open project as it was. *Before Preview 7, and in
   OrcaSlicer 2.5.4:* Cancel still builds the test into the open project
   (Flow ratio is the exception), so save or close your project first.
6. **Check the slot; don't move it.** Since Preview 8 a notification names the
   slot and filament the test prints from. Confirm they are the ones you opened
   in step 2. Don't move the objects afterwards: that moves the test away from
   the filament that holds its changes. If a warning says no slot holds the
   edited filament, open it from its slot again and recreate the test.
   *Preview 7 and older, and OrcaSlicer:* the objects start on filament 1.
   Select all test objects, press the slot's number key (for example 2), and
   check the filament column in the Objects list. On those builds PA Pattern
   sizes its lines from the *first* filament slot, so put the filament under
   test in slot 1 for that test.
7. **Slice and inspect before printing.** Read the notifications: the slot
   (since Preview 8), and any PA Pattern speed lowered to the MVS or layer far longer
   than its neighbours (both since Preview 7). In the preview, confirm the values
   change through the part: temperature bands, the speed ramp, PA steps or
   retraction bands. On a multi-tool printer, confirm the G-code uses only the
   intended tool. *Preview 8 and older, and OrcaSlicer before 2.5.3:* if a test
   prints only from slot 1 on a printer with several filament slots, run the
   [T-order check](21-slicer-upgrades-and-calibration-changes.md#slice02-t-order-check)
   once for that printer.
8. **Print, then grade the cooled part** using the chapter for that test. Start
   the job from Tinman with the printer's own calibration off (see
   [Printer-Side Calibration](#printer-side-calibration)). The time estimate
   leaves out the printer's start routine: heat soak, a chamber wait and
   probing can add many minutes with nothing on the plate.
9. **Enter only the chosen value** in the filament profile. Discard the other
   test edits, then save the profile as a new revision (see
   [naming and versioning](09-validation.md#name-version-and-promote)).

> **Field example.** On a Creality K2 Plus a Max flowrate ramp requested
> 20 → 45 mm³/s but printed flat at 32 mm³/s above mid-height. The test had
> raised the MVS of a different, edited filament; the printing filament's own
> MVS of 32 still capped the speed. After step 2 of the recipe, the same test
> printed 20.7 → 46.1 mm³/s. On a Prusa CORE One+ INDX, a PA tower's layer-time
> and wall-speed changes landed on a PLA profile in other slots, so the PCTG
> tower printed at about a quarter of its intended speed. Since Preview 8
> (PR 107) both tests would have printed from the edited filament's slot, and
> the notification would have named that filament. Read it: it names the
> filament the test changed, which is still the one you opened last.

## Test by Test

### Temperature

- **Dialog:** filament type (PLA, ABS/ASA, PETG, PCTG, TPU, PA-CF, PET-CF,
  Custom), start and end temperature, and **Auto-scale for nozzle**. The step
  is fixed at 5 °C.
- **Default ranges by type:** PLA 230 → 190, ABS/ASA 270 → 230, PETG
  250 → 230, PCTG 280 → 240, TPU 240 → 210, PA-CF and PET-CF
  320 → 280, Custom 230 → 190. Replace them with the filament maker's range,
  extended one or two steps each way where that is safe. The type is a starting
  range, not advice for your filament: a nylon-Kevlar on a Qidi Plus4 was
  tested from 270 to 245 °C and tuned at 250, all below the PA-CF button's
  320 → 280 (2026-12-16). *OrcaSlicer
  2.5.1–2.5.4 and Tinman before Preview 7:* the PA-CF button fills in 240 → 210 and Custom
  320 → 280 (Tinman PR 67 fixed this). Type the range you want and read it back.
- **The model:** a stack of blocks, one per 5 °C, **hottest at the bottom**.
  Each block is 10 mm tall for a 0.4 mm nozzle. With **Auto-scale for
  nozzle** on, the tower scales with the nozzle (15 mm blocks for 0.6 mm)
  and prints at a layer height of half the nozzle diameter. Every block carries
  its temperature as a number, an overhang, a bridge window, a hole with a cone
  for stringing, and a curved surface.
- **Reading it:** count blocks from the bottom. The temperature of block `n` is
  `start - 5 * (n - 1)`. The first few layers of the bottom block print while
  the nozzle is still settling, so judge each block above its transition.

### Max flowrate

- **Dialog:** start, end and step in mm³/s (default 5 → 20, step 0.5).
- **The model:** a single-wall spiral (vase) print, 1.75 × the nozzle wide
  and 0.8 × the nozzle high per layer, cut to the height the range needs.
- **Reading it:** the requested flow at height `h` (in mm) is
  `start + step * h`. Measure the height of the first sustained defect, convert
  it with that formula, and set the profile MVS to 0.90–0.95 of that flow.
- **Watch for:** a flat ramp (see the field example above). Use the preview's
  speed or flow legend to confirm the ramp before printing.
- **The first spiral loop.** Since Preview 9 (PR 134), as in OrcaSlicer 2.5.2
  and later, it prints at the start flow. In older builds it ramps up from
  zero, so it always looks thin: ignore it. It is below the part of the ramp
  you read, so the formula above is unaffected either way.

### Pressure advance

- **Dialog:** extruder type (**DDE** for direct drive, **Bowden**), method
  (**PA Tower**, **PA Line**, **PA Pattern**), start, end and step, **Print
  numbers**, and for PA Pattern only, comma-separated **Accelerations** and
  **Speeds**.
- **Defaults (direct drive):** Tower and Line 0 → 0.1, step 0.002; Pattern
  0 → 0.08, step 0.005. Bowden defaults run 0 → 1.0 (step 0.02 for
  Tower and Line, 0.05 for Pattern), because a long tube needs far more PA.
- **PA Tower:** a hollow two-wall tower cut to about one millimetre per PA
  step. Tinman divides the sliced layers evenly among the PA values, so PA at a
  height `h` is about `start + step * h`, counting from the top of the first
  layer. The exact value of each band is in the PA command at that layer
  (`SET_PRESSURE_ADVANCE`, M900 K or M572 S); confirm a borderline reading
  there. The walls print at the filament's MVS divided by the wall's flow per
  millimetre, so a tower run before the new MVS is entered is read at a lower
  speed. Since Preview 7 that speed is capped at the smaller of the printer's
  maximum X and Y speeds (0 means no cap); on a K2 Plus 0.6 mm profile the cap
  took it from 324 to 200 mm/s.
- **PA Line:** rows of slow-fast-slow lines on the first layers, labelled if
  **Print numbers** is ticked. Quick, but it is only as good as the first
  layer. Its numbers stay the same size on every nozzle.
- **PA Pattern:** a set of chevrons per speed and acceleration pair, with every
  other PA value printed beside them, followed by the pattern's volumetric
  flow (in mm³/s) and acceleration. Enter your real production speeds and
  accelerations. The dialog requires the smallest acceleration to be larger than
  the largest speed. Leave the lists empty and Tinman uses one speed (the larger
  of 100 mm/s and the process's outer-wall speed) and the outer-wall
  acceleration, and says so. Each layer of the pattern ends by setting PA back
  to the test's start value.
- **PA Pattern speeds and the MVS:** since Preview 7, any pattern speed that
  would exceed the printing filament's MVS is lowered to it when slicing. A
  notice lists the changes (for example "250 to 208 mm/s, 300 to 208 mm/s"),
  and the flow printed beside each pattern follows the cap. Patterns lowered to
  the same speed print the same thing, so enter only speeds the MVS allows.
  Older Tinman builds and OrcaSlicer don't cap typed speeds: convert each one
  to flow (speed × line width × layer height) and drop any above the MVS. On a
  CORE One+ INDX with PC-PBT (MVS 17, onset 19 mm³/s), patterns typed at 250
  and 300 mm/s printed at 20.4 and 24.4 mm³/s, above the onset, which mixes
  flow starvation into the PA reading. A rerun at 200 mm/s (16.3 mm³/s) was
  sharp throughout (2026-12-03).
- **PA Pattern filament and labels:** since Preview 8 the pattern draws its
  lines, numbers and printed flow with its own object's filament (flow ratio and
  diameter), and retracts with that filament's settings. Older builds used
  slot 1's (recipe step 6). From a 0.6 mm nozzle, Tinman (Preview 7 and later)
  draws larger numbers, about 6 × 3 mm; on older builds, count unreadable values
  from the G-code.
- **PA Pattern on Prusa printers:** since Preview 9 (PR 129) the pattern labels
  its objects with `M486`, as Prusa's Buddy firmware expects. Older builds
  wrote a 116-character Klipper line that stopped the printer with an
  Attention screen as the pattern started.
- **PA Pattern and adaptive bed meshes:** builds after Preview 9 (PR 160) tell
  Klipper the area the pattern really prints. Older builds gave the whole bed
  less 25 mm, so an adaptive mesh such as KAMP probed almost all of it: 81
  points for a 13-minute pattern on a Qidi Plus4, now 20. If a small test
  starts a full-bed mesh, look at the `POLYGON` in its
  `EXCLUDE_OBJECT_DEFINE` line.
- **Placement:** the patterns are placed in object order, not sorted by speed
  or acceleration. Read the flow and acceleration printed beside each pattern
  (a higher flow means a faster speed) instead of assuming a layout.

### Flow ratio

The dialog offers four test types and a top-surface pattern (Archimedean
Chords by default, or Monotonic). The arithmetic differs between them, so
note which one you printed.

| Test type | Coupon labels | Each coupon's flow ratio | New value |
| --- | --- | --- | --- |
| **Pass 1 (Coarse)** | -20 to +20 in steps of 5 (percent) | current x (100 + label) / 100 | current x (100 + best label) / 100 |
| **Pass 2 (Fine)** | 0 to -9 in steps of 1 (percent) | same, from the Pass 1 result | current x (100 + best label) / 100 |
| **YOLO (Recommended)** | -0.05 to +0.05 in steps of 0.01 | current + label | **current + best label** |
| **YOLO (Perfectionist)** | -0.040 to +0.035 in steps of 0.005 | current + label | **current + best label** |

Examples: with a current flow ratio of 0.98, a YOLO coupon labelled +0.02
printed at 1.00, and that coupon chosen gives 1.00. A Pass 1 coupon
labelled +5 printed at `0.98 x 1.05 = 1.029`.

YOLO labels are **added**, not multiplied. A K2 Plus run first recorded a
YOLO choice as x 0.975; the next test showed the coupons had printed at
`current + label`, and the profile value was corrected. Since Preview 7 a grey
note under the test types states the rule for the selected test; older Tinman
builds and OrcaSlicer say nothing. Coupon labels print *m* for minus: m0.040 is
−0.040.

For the YOLO tests, "current" is read from the filament **open for editing**
(recipe step 2), and the coupons only print at the intended flow if they also
print from that slot. Since Preview 8 they do so by themselves; on older
builds, recipe step 6 moves them. Pass 1 and Pass 2 coupons simply scale the
flow ratio of whichever filament prints them.

From a 0.6 mm nozzle, Tinman (Preview 7 and later) engraves the coupon labels as
digits whose strokes and gaps are 1.5 × the nozzle, so they stay legible with
wide lines. On older builds, map an unreadable label from the G-code.

### Retraction

- **Dialog:** start and end length in mm (default 0 → 2) and step (default
  0.1).
- **The model:** two pillars on a base. The base is 0.4 mm high and belongs to
  the first band; every step above it is a 1 mm band. Since Preview 7 a
  negative part named **Band marks** cuts a notch into the outer side of each
  pillar where each band starts: a ledge at the band's first layer, then a 45°
  ramp back to the wall. Notches are 0.6 mm deep, and every fifth is 1.0 mm. A
  seam enforcer on each pillar's inner face keeps the seams facing the other
  pillar. Deleting the Band marks part removes the notches; lengths and layer
  heights are the same either way.
- **Reading it:** count notches, not millimetres. The bottom band, base
  included, prints the start length, and the length after the k-th notch is
  `start + step * k`. A tower without notches (older builds) reads the same
  way by height: the length at band `n`, counting from 0 at the bottom, is
  `start + step * n`. The notches had not been checked on a printed tower when
  this edition was written; if they are hard to see, read the G-code comments.
- **Build note:** in OrcaSlicer 2.5.1 and in Tinman builds before 2026-11-21
  (PR 53), bands alternated between four and six layers because of a rounding
  error, so heights no longer mapped cleanly to lengths. Current Tinman bands
  are exactly 1 mm. In any build, the G-code comments name the length of
  every band.
- **Limits of the test:** a fast printer may show no strings at any length,
  including 0. That does not prove 0 is right; see
  [the retraction step](06-cooling-and-retraction.md#retraction-test). The
  dialog accepts only a rising range, so the longest lengths always print
  last; if strings appear only in the top bands, run the
  [short retraction tower (SRT01)](06-cooling-and-retraction.md#srt01-short-retraction-tower).

### Cornering, Input Shaping and VFA

These are machine tests, not filament tests. Run them when the machine changes,
and keep their results in the printer profile or firmware. See
[Motion Diagnostics](19-motion-diagnostics.md). Tinman adds checks to the VFA
dialog: if the end speed would exceed the filament's MVS, it offers a smaller
layer height or a lower end speed. Do not raise a validated MVS just to pass
this check.

![Where each tuned value lives in Tinman's filament settings, and which test fills it. Original schematic, CC BY 4.0, drawn from Tinman's source labels.](../assets/filament-settings-map.png)

## What Each Test Changes

Every change below is an unsaved edit or a setting on the test object. None of
it reaches a saved profile unless you save the preset while it is showing `*`.
Answer **Discard** for test edits when you close a test project or quit, and
after a calibration session check that your saved presets did not change: one
quit saved test edits with no dialog seen (see
[Known Issues](#still-present-in-tinman)).

Since Preview 7 every test object also has support off, and since Preview 8 the
edited filament's slot; the table doesn't repeat them. The G-code's settings
block at the end of the file lists the process's values, not the object's.
Since Preview 7 a `TINMAN_OBJECT_OVERRIDES` section just above it lists what
each object replaced, as `key: used value (global: replaced value)`. On a CORE
One L+, the settings block said 4 walls and 25 % infill for a PA tower that
printed 2 walls and 0 % (2026-11-22).

| Test | Edited filament | Edited process | Edited printer | Test object |
| --- | --- | --- | --- | --- |
| Temperature | nozzle temperatures set to the start value | minor | resonance avoidance off | layer height, 5 mm outer brim, seam |
| Max flowrate | MVS at least 200, layer-time slowdown off | spiral mode | resonance avoidance off, max layer height | one wall, wide line, tall layer, 5 mm outer and inner brim |
| PA Tower | layer-time slowdown 1 s | wall speeds set from the MVS, capped at the printer's maximum X/Y speed (since Preview 7) | resonance avoidance off | two walls, rear seam, 6 mm brim ears |
| PA Pattern | no retract or wipe on layer change | speeds, accelerations, widths, skirt and brim | no wipe | speed and acceleration per pattern, capped at the filament's MVS when slicing (since Preview 7) |
| Flow ratio | none (reads the flow ratio, caps speeds at the MVS) | layer height half the nozzle | resonance avoidance off | per-coupon flow and surface settings |
| Retraction | none | minor | firmware retraction off | layer height, walls, no infill; Band marks part (since Preview 7) |

VFA, Input Shaping and Cornering give their objects a 3 mm outer brim.

**Brims.** Before Preview 7 a test's own brim replaced the process's, so a
material that needs a wide brim got 5 mm on its towers. On a CORE One L+, PMMA
towers came off the plate with the test's 5 mm brim while the process asked for
30 mm (2026-11-21). Since Preview 7 (PRs 56 and 57) a wider outer brim in the
process wins:

| Process brim | The test object gets |
| --- | --- |
| outer only, wider than the test's | outer only, at the process width (Max flowrate keeps its inner brim) |
| outer and inner, wider than the test's | both, at the process width |
| mouse ears or leading edge | the test's own brim type, at the process width |
| auto, painted, inner only, none, or narrower | the test's own brim |

## Known Issues in Current Builds

Checked on 2026-12-23 against Tinman Preview 9 (`v2026.12.14-preview.9`,
source `5c18e3cbde`), the Tinman builds after it, and OrcaSlicer 2.5.4.
OrcaSlicer 2.5.2, 2.5.3 and 2.5.4 changed no calibration test except the Max
flowrate first loop (2.5.2). Where a row says a 2.5.1 test bug remains in
2.5.4, that was read in the 2.5.3 source or inferred from the release notes
and pull requests since; "not checked" means neither.

### Still Present in Tinman

| Issue | Affects | Workaround |
| --- | --- | --- |
| The preview's PA readout can show a random value when the file sets no PA (PA off in the filament, or set by firmware or a start macro) | Tinman Preview 9 and older; fixed in OrcaSlicer 2.5.3 and in Tinman after Preview 9 (PR 186) | Read PA from the G-code's PA commands |
| File > Open, then Cancel at its save prompt, may drop the open project's pauses, colour changes and custom G-code | noted, not fixed, in PR 101; not tested; OrcaSlicer not checked | Save the project before opening another file |
| Max flowrate dialog: typing after a triple-click or Tab put a value in the wrong field, so the start became 16 | seen in two runs on 2026-11-22 (CORE One L+, Qidi Plus4); a fix is not confirmed | Click into each field, type, and read every field back before **OK**; check the ramp in the preview |
| Quitting or closing with edits open saved them into the filament and process | two sessions: K2 Plus, 2026-12-06, no dialog seen, cause open (Tinman logs the dialog's answer since PR 81); CORE One L+, 2026-12-19, the window was closed with **Save** while a job's eight values sat unsaved on a shared process | Discard test edits before quitting, and keep a job's special values in a preset of their own; afterwards check that saved presets didn't change |
| A process brim wider than the gap between a test's pieces fills their holes on layer 1 | all builds (a Tinman issue for it is open) | See [Tuning Guide Tests](#tuning-guide-tests): check layer 1, narrow the brim, or spread the pieces |

### Fixed in Tinman, Still in Older Builds

| Issue | Affects | Workaround on those builds |
| --- | --- | --- |
| A reopened tower project (Temperature, Max flowrate, PA Tower, Retraction, VFA, Cornering, Input Shaping) slices without its ramp | Tinman Preview 9 and older; OrcaSlicer 2.5.1–2.5.4. Fixed after Preview 9 (PR 147) for projects saved by the fixed build | Generate the test again from the menu |
| PA Pattern reports almost the whole bed as its printed area, so an adaptive mesh probes all of it | Tinman Preview 9 and older, Klipper; OrcaSlicer not checked. Fixed after Preview 9 (PR 160) | Allow the time, or probe without adaptive meshing |
| PA Pattern writes a 116-character `EXCLUDE_OBJECT_DEFINE` line for Marlin and RepRapFirmware too. Prusa Buddy firmware stops on it with an Attention screen | Tinman Preview 8 and older; seen on a CORE One L+ (2026-11-23); OrcaSlicer not checked. Fixed in Preview 9 (PR 129) | Confirm the screen on the printer; the pattern then prints normally |
| Max flowrate: the first spiral loop ramps up from zero flow, so it always looks thin | Tinman Preview 8 and older; OrcaSlicer 2.5.1. Fixed in Preview 9 (PR 134) and OrcaSlicer 2.5.2 | Ignore the first loop; read the first sustained defect higher up |
| A plate that prints only from filament 1, on a non-Bambu printer with two or more filaments configured, writes the filament start G-code and PA *before* `T0`. Firmware that sets temperature or PA on a `T` command overrides them (Creality CFS, reported on K2 and K1C) | Tinman Preview 8 and older; OrcaSlicer 2.5.1 and 2.5.2. Fixed in Preview 9 (PR 132) and OrcaSlicer 2.5.3 | Run the [T-order check](21-slicer-upgrades-and-calibration-changes.md#slice02-t-order-check); print from another slot |
| Opening a `.gcode` file in the viewer resets the flush multiplier to 1, and it stays through new projects and restarts, so later multi-material plates purge several times as much | Tinman Preview 8 and older; OrcaSlicer 2.5.1 and 2.5.2. Fixed in Preview 9 (PR 135) and OrcaSlicer 2.5.3 | Compare G-code as text; after viewing a file, reopen **Flushing volumes** and restore the multiplier. A project saved while the multiplier was 1 keeps it: check older projects once |
| Test objects start on filament 1, whatever filament the test changed | Tinman Preview 7 and older; OrcaSlicer 2.5.4. Fixed in Preview 8 (PR 107) | Open the filament from its slot (recipe step 2), then move the objects to that slot (step 6) |
| PA Pattern draws its lines, numbers and printed flow with slot 1's flow ratio and diameter, and retracts with the next slot's settings | Tinman Preview 7 and older; OrcaSlicer 2.5.4. Fixed in Preview 8 (PR 107) | Put the filament under test in slot 1; on a printer whose firmware acts on `T`, also run the T-order check |
| Cancel at the "save first?" prompt still builds the test into the open project (all tests but Flow ratio), after clearing the project's PA pattern, pauses, colour changes and custom G-code | Tinman before Preview 7; OrcaSlicer 2.5.4. Fixed in Preview 7 (PR 101) | Save or close your project before starting a test |
| Temperature type buttons fill the wrong range: PA-CF 240 → 210, Custom 320 → 280 | Tinman before Preview 7; OrcaSlicer 2.5.1–2.5.4. Fixed in Preview 7 (PR 67) | Type the range and read it back |
| PA Tower wall speed ignores the printer's maximum speed (324 mm/s on a 200 mm/s K2 Plus); PA Pattern typed speeds ignore the MVS | Tinman before Preview 7; OrcaSlicer 2.5.1–2.5.4. Fixed in Preview 7 (PRs 84, 85) | Convert each pattern speed to flow and drop any above the MVS; check tower wall speeds in the preview |
| The process's support setting carries onto test objects | Tinman before Preview 7; OrcaSlicer not checked. Fixed in Preview 7 (PR 78) | Untick support on the test objects |
| A test's own brim (5 mm; 6 mm ears on PA Tower; 3 mm on VFA, Input Shaping and Cornering) replaces a wider process brim | Tinman before Preview 7; OrcaSlicer not checked. Fixed in Preview 7 (PRs 56, 57) | Set the brim on the test object's own settings |
| Discarding changes in "Transfer or discard changes" switched the process to "Default Setting" (seen once, with a detached printer copy) | Tinman before Preview 7; OrcaSlicer not checked. Fixed in Preview 7 (PR 54) | Check the process name after Discard |
| PA Pattern and flow-coupon labels unreadable from a 0.6 mm nozzle | Tinman before Preview 7; OrcaSlicer 2.5.1–2.5.4. Fixed in Preview 7 (PR 96); PA Line unchanged | Count the values from the G-code |
| Retraction bands alternate between four and six layers | Tinman before 2026-11-21; OrcaSlicer 2.5.1 (later releases not checked). Fixed in PR 53 | Read band lengths from the G-code comments |

### Printer-Side Calibration

Some printers run their own pressure or flow calibration before a job, and it
can replace the PA and flow the slicer sent: the last command wins. Where that
switch lives differs by printer, so check the plate rather than trust one
checkbox.

On a K2 Plus (Creality firmware 1.1.x), a job sent over the network follows the
printer's saved **flow detection** setting. Tinman's **Calibrate before
printing** box in the send dialog reaches only the printer's self-test. With
the box off, the K2 still printed its own flow-line coupon in a plate corner
before the job (2026-12-02); with flow detection turned off on the printer's
screen, later uploads started without it. A job started from the touchscreen
uses the screen's own calibration tick instead, and one such start replaced PA
and flow for the first layer of a flow test. Other Creality K-series printers
are likely similar; that is unverified.

For calibration prints, turn the printer's own calibration off on the printer.
A coupon of lines in a plate corner before the part means the printer
calibrated anyway. If in doubt, check the first layer's commands.

## Tinman Changes to the Upstream Tests

In every Tinman build on the 2.5.1 base:

- Help buttons and **Calibration Guide** open this guide.
- The Temperature, PA Tower, VFA, Cornering and Input Shaping towers use
  shared step arithmetic: a range that is not a whole number of steps no
  longer runs one step past its end value. (Max flowrate still ramps
  continuously with height.)
- Retraction-tower bands are exactly 1 mm (PR 53, 2026-11-21).
- PA Pattern preview tags follow the selected printer, which fixes a halved
  time estimate on the first slice for non-Bambu printers (PR 53).
- The PA Line footprint is calculated from the pattern actually printed.
- VFA input checks and layer-height planning (see above).

First in Preview 7:

- **Calibration > Tuning Guide tests** (PRs 59, 61, 73, 74).
- The G-code lists object overrides in a `TINMAN_OBJECT_OVERRIDES` section
  (PR 58).
- Retraction-tower notches at every band start (PR 97).
- The Flow ratio dialog states its arithmetic (PR 54).
- The fixes for support (PR 78), brims (PRs 56, 57), temperature ranges
  (PR 67), speed caps (PRs 84, 85), labels from 0.6 mm (PR 96), Cancel
  (PR 101) and Discard (PR 54) listed in
  [Fixed in Tinman, Still in Older Builds](#fixed-in-tinman-still-in-older-builds).

First in Preview 8: tests print from the slot whose filament holds their
changes, with a notification, and PA Pattern draws and retracts with its own
object's filament (PR 107).

First in Preview 9: PA Pattern labels its objects the way Prusa's firmware
expects (PR 129); the Max flowrate test's first loop prints at the start flow
(PR 134); and `T0` comes before the filament's start G-code and PA on a plate
that uses only filament 1 (PR 132).

In builds after Preview 9:

- A tower's ramp is saved in its project (PR 147).
- PA Pattern tells Klipper the area it really prints (PR 160).
- **Cooling and bridges, fins to 65°** (PR 164).
- **Adaptive pressure advance** (PR 166), **Adaptive layer height**
  (PR 167), **Adaptive hole compensation** (PR 209) and **Adaptive boss
  compensation** (PR 212).

Sources: Tinman Preview 9 (`v2026.12.14-preview.9`, source `5c18e3cbde`;
calibration dialogs, generators and G-code output), Tinman pull requests 20,
53, 54, 56, 57, 58, 59, 61, 67, 73, 74, 78, 84, 85, 96, 97, 98, 101, 107, 129,
132, 134, 135, 147, 160, 164, 166, 167 and 209, the OrcaSlicer 2.5.2, 2.5.3 and
2.5.4 release notes with OrcaSlicer pull requests
[17699](https://github.com/OrcaSlicer/OrcaSlicer/pull/17699),
[14763](https://github.com/OrcaSlicer/OrcaSlicer/pull/14763) and
[17746](https://github.com/OrcaSlicer/OrcaSlicer/pull/17746) and commit
[97d9881](https://github.com/OrcaSlicer/OrcaSlicer/commit/97d9881a50a4bc7d00442d5e52bef8a53483dc71),
and the field reports summarized in [Worked Examples](26-worked-examples.md).
