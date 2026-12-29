# Pressure Advance and Linear Advance

> **At a glance**
> - **Decide:** the pressure-advance value
> - **Test:** a **PA Tower** to find the band, then a **PA Pattern** at your real speeds and accelerations
> - **Keep:** the lowest value with sharp corners and full lines in every pattern; if a test shows only one side, see [When Only One Side Shows](#when-only-one-side-shows)

Molten polymer, filament, Bowden tubes, and the extrusion path behave like a
spring-damper system. When toolhead speed changes, nozzle pressure does not
change instantly. Pressure advance (PA) compensates for that lag by adjusting
extruder motion around acceleration and deceleration.

Common names include:

- Pressure Advance in Klipper and RepRapFirmware;
- Linear Advance or K-factor in Marlin;
- flow dynamics or similar vendor-specific terms.

The values are not portable between algorithms, firmware families, or even
printers. The guide's field runs recorded 0.026 (K2 Plus), 0.035 (CORE One
L+), 0.055 (CORE One+ INDX), 0.032 (Qidi Plus4, PCTG), 0 (Qidi Plus4,
PET-CF), and 0.150 (Sovol SV08 Max). Later runs added 0.054 (CORE One+ INDX,
PC-PBT) and 0.020 (CORE One L+ with PMMA, and both CORE One L+ and Qidi Plus4
with PPS-CF). The same Push Plastic ABS came out at 0.026 (Snapmaker U1), 0.025
(K2 Plus) and 0.04 (Qidi Plus4), and the K2 run's starting value, borrowed
from another printer's tuned ABS (0.035), did not carry over. Compare a value
only with earlier values from the same printer and hotend.

## What PA Can and Cannot Fix

Correct PA can reduce:

- bulging at corners and line ends;
- thin starts after acceleration;
- pressure-related seam blobs or gaps;
- inconsistent width during speed transitions.

PA does not correct:

- the total amount of material commanded;
- wet filament;
- a partial clog;
- backlash, loose belts, or resonance;
- a wrong dimensional scale;
- poor cooling or unsupported geometry.

## Prerequisites

Before testing:

- settle temperature;
- stay below the safe MVS ceiling, and enter the MVS from
  [chapter 03](03-volumetric-flow.md) before the PA test: Tinman's PA tests
  take their speeds from it;
- use a mechanically sound extruder and nozzle;
- disable conflicting slicer pressure tricks where the firmware documentation
  requires it;
- choose representative speed and acceleration;
- confirm which firmware or slicer owns the active PA value;
- put the chamber in its production state (doors, lid, vents, chamber fans,
  heater), and keep it there for the whole test.

## Test Methods

Tinman's **Calibration > Pressure advance** offers three methods. Pick the
extruder type first (**DDE** for direct drive, **Bowden**); it sets sensible
default ranges. The fields and formulas are in
[Running Tinman's Calibration Tests](25-running-tinman-calibrations.md#pressure-advance).

### PA Tower: find the band

A hollow two-wall tower in which PA rises in equal bands, about one step per
millimetre of height.
It shows repeated corners and does not depend on the first layer. Use it first,
over a wide range (the default 0 → 0.1 in 0.002 steps suits most direct
drives), to find where corners turn from swollen to sharp to starved.

PA at a height `h` mm above the first layer is about:

```text
PA = start + step * h
```

The exact value of each band is in the G-code's PA command at that height; use
it to settle a borderline reading. Read the corners away from the seam.

The tower prints its walls fast, from the filament's MVS, capped since Preview 7
at the printer's maximum X/Y speed. That is good for seeing PA, but it is one
speed and one acceleration, and it may not be yours. A tower run before the new
MVS is entered is read at the old speed (an example is in
[Why Tune MVS Before Flow Ratio](03-volumetric-flow.md#why-tune-mvs-before-flow-ratio)).

### PA Pattern: choose the value at production conditions

A set of chevrons for each combination of speed and acceleration you list,
with every other PA value printed beside the lines, then the pattern's
volumetric flow and acceleration. Enter your profile's real outer-wall,
inner-wall and infill speeds, and its accelerations. Print it over the narrow
band the tower found, in small steps.

Keep every pattern below the filament's MVS: a pattern above the flow onset
mixes flow starvation into the PA reading. Since Preview 7, Tinman lowers any
pattern speed above the MVS when slicing and lists the changes; patterns
lowered to the same speed are duplicates, so enter speeds the MVS allows. Older
builds and OrcaSlicer don't cap typed speeds. Convert each speed to flow
(speed × line width × layer height) and drop any above the MVS. On a CORE One+
INDX with PC-PBT (MVS 17, onset 19 mm³/s), patterns typed at 250 and 300 mm/s
printed at 20.4 and 24.4 mm³/s; at 200 mm/s (16.3 mm³/s) every chevron from
0.054 to 0.070 was sharp, and 0.054 was chosen (2026-12-03).

Since Preview 8 the pattern prints from the slot whose filament was opened for
editing, and draws its lines with that filament's flow ratio and diameter.
*Preview 7 and older, and OrcaSlicer:* the pattern sizes its lines from slot 1,
so put the filament under test in the first filament slot (and see the
[T-order check](21-slicer-upgrades-and-calibration-changes.md#slice02-t-order-check)
if your printer has several slots). From a 0.6 mm nozzle, Preview 7 and later
print larger numbers beside the lines.

On a Creality K2 Plus with PCTG, a tower printed with its walls forced to
100 mm/s suggested 0.032 was too high and chose 0.022–0.026. A PA Pattern
from 0.016 to 0.036 at the production speeds 33, 62 and 82 mm/s and
accelerations 1200 and 3600 mm/s² showed no too-high sign anywhere up to
0.036, rounded tips below 0.022 at the fastest speed, and matching tips
from about 0.026. The pattern at production conditions decided: 0.026.

![PA Pattern for PCTG on a K2 Plus: one of six patterns, chevrons from PA 0.016 at the top to 0.036, with the PA values printed beside the lines. Field photograph from the guide's tuning runs, 2026-11-21; cropped.](../assets/field-tests/k2-pctg-pa-pattern.jpg)

### PA Line: quick, first-layer only

Rows of slow-fast-slow lines on the first layers, labelled if **Print numbers**
is ticked. It is fast and uses little material, but it depends heavily on
first-layer quality and the bed mesh.

### Adaptive PA

Adaptive PA sets a different PA for each feature from its flow and
acceleration. It is a second step after a good fixed value; see
[When a Fixed Value Is Not Enough](#when-a-fixed-value-is-not-enough).

## Read the Result

![Reading a PA Pattern chevron: a bulging, rounded tip means PA is too low; a line that thins or breaks at the tip means it is too high; choose the lowest value with a sharp tip and even width. Original schematic, CC BY 4.0.](../assets/pa-chevron-reading.png)

| Appearance | Likely interpretation |
| --- | --- |
| Corner protrudes or remains swollen; tip of a chevron rounded | PA too low |
| Line becomes thin before or after speed change; gap at the chevron tip | PA too high |
| Corner is sharp with continuous adjacent line | useful region |
| Only layer-change corner is damaged | seam/retraction contamination; read other corners |
| All values look poor | wrong range, flow saturation, mechanical problem, or wet filament |
| All values look the same | the test conditions do not show PA; see below |

Klipper specifically advises ignoring the corner with the seam when reading its
tower. When several values are equally good, choose the lower acceptable value;
excessive PA can create subtle starvation and demands more extruder response.

### When Nothing Changes

If corners look the same from the bottom to the top of a wide tower, at speeds
at or above your production speeds, the honest answer is the lowest value. On a
Qidi Plus4 with PET-CF and slow production walls, a 0 → 0.080 tower showed
no difference, and the profile uses PA 0. Write down the speeds and
accelerations it was tested at, and test again if you raise them.

That rule is for a wide tower. Two related cases:

- **A narrow PA Pattern around an earlier result** that shows no difference
  confirms the current value. It doesn't justify moving to the lowest value
  printed; a K2 Plus run kept its current value this way.
- **A value already validated for this material on a similar setup** is also
  an honest choice. On a Qidi Plus4 with PPS-CF, a flat 0 → 0.1 tower kept the
  inherited 0.020 rather than 0 (2026-11-29), and VAL01 then passed. Fibre texture can hide
  small PA differences, as it did with PET-CF.

Record which rule you used and the speeds the test ran at.

### When Only One Side Shows

A tower or pattern can show one boundary and not the other: corners turn bad
above some value but never look too low, or the reverse. Such a result gives a
limit, not a range with a middle.

| What the test shows | Choose | Field example (one printer, one spool each) |
| --- | --- | --- |
| Clean from the lowest value up to a too-high boundary; no too-low band | First run a PA Pattern at production speeds over the clean range: it may show the low side. Otherwise choose a value in the lower part of the clean range, not 0, unless a part at production speed shows no corner bulge at 0 | K2 Plus, ABS, 2026-12-06: the tower turned too high from about 0.064 with no low side; a PA Pattern from 0 to 0.06 then showed knobs at 0–0.010 and sharp tips from 0.020, and 0.025 was chosen. CORE One L+, PPS-CF, 2026-11-26: the tower was sharp from 0 to about 0.056 with gaps from 0.06; 0.02 was kept because 0 was unproven on a part |
| Too low below a boundary, then unchanged to the top | The lowest clean value plus one step, confirmed on a pattern at production speeds | CORE One L+, PMMA, 2026-11-23: the tower bulged at or below about 0.010 and was unchanged from 0.010 to 0.100; a pattern at 80 and 130 mm/s was clean from about 0.015, and 0.020 was chosen |

*Inference (medium confidence):* a one-sided result says nothing about the
missing side at production speed, so a value well inside the clean side keeps
a margin on both. Check that the tower ran at your production speed: Tinman
sets its wall speed from the profile's MVS.

### Lighting and Photographs

Glossy filament and mixed light can make one part of a pattern look better
than another. On the K2 pattern above, lighting changed across the plate in the
same direction as the PA values. Photograph under even, diffuse light, turn the
part and compare again, and do not claim more precision than the photographs
support: "about 0.026" is honest; "0.025 exactly" usually is not.

## When a Fixed Value Is Not Enough

The best PA usually falls as flow and acceleration rise. One fixed value is a
compromise: it suits the outer wall, for example, and leaves fast infill and
inner walls slightly over-advanced or slow details slightly under-advanced.
**Adaptive PA** measures PA at several flows and accelerations and lets Tinman
write the matching value before each feature.

### When to Run the Adaptive PA Test

Run it when all of these hold:

- the filament already has a good fixed PA, flow ratio and MVS;
- the profile prints over a wide range of flows, such as slow outer walls with
  fast infill, or layer heights that change with
  [adaptive layer height](12-quality-tab.md#adaptive-layer-height);
- the PA Pattern shows a different best value at the slow and the fast speeds,
  or corners look right on one feature and wrong on another.

Skip it when:

- the printer runs Prusa's Buddy firmware. There every PA change waits for the
  motion planner to empty, so a change per feature can stall motion and leave a
  blob; the INDX run kept a single fixed value for this reason;
- the printer sets PA itself, or ignores the slicer's PA commands;
- the patterns all read the same. A fixed value then does the same job.

### Run the Adaptive PA Test

**Calibration > Adaptive pressure advance** (Tinman builds after Preview 9) has
three steps in one window. Open it again after each print; it remembers the
patterns and readings for that printer and filament.

1. **Print the patterns.** Tinman works out three speeds and up to two
   accelerations from the process, below the filament's maximum volumetric
   speed, and prints one PA Pattern for each combination. Keep the suggested
   values for the first run. Keep the chamber in its production state.
2. **Enter the best value of each pattern.** Read each pattern as in
   [Read the Result](#read-the-result): the lowest value with a sharp tip and
   an even line. The window lists the patterns by the flow and acceleration
   printed beside them, and says when a reading looks wrong. **Save to
   filament** turns adaptive PA on in the filament and keeps your fixed value.
3. **Print the check tower.** Eight 4 mm bands alternate between the fixed value
   (**F**) and the adaptive one (**A**). The upper four bands, marked with a
   bar, print their walls at half speed. Everything else is the same, so the
   tower compares only the two PA methods. Its corners are 90°, 60° and 45°.
   If Tinman asks about unsaved settings first, choose **Discard**: the patterns
   changed them only for themselves.

![Adaptive PA check tower in the slicer's preview: eight bands, F for fixed and A for adaptive PA in turn from the bottom. The lower four print at full wall speed; the upper four, marked with a bar, at half speed.](../assets/adaptive-pa-check-tower.png)

*Without the menu item* (older Tinman, OrcaSlicer): run a PA Pattern at three
speeds and two accelerations, then enable adaptive PA in the filament and type
one line per pattern into its measurements: `PA,flow,acceleration`, for example
`0.026,8.4,3600`. Flow and acceleration are the numbers printed beside the
pattern. Give each acceleration at least two flows.

### Pass or Fail

| Check | Pass | If it fails |
| --- | --- | --- |
| Readings against flow | PA falls or holds steady as flow rises | A rise usually means a misread line or slipping at the high flow. Read again, then repeat that pattern |
| Readings against the range | No best value is the first or last line printed | Print again over a wider range |
| Spread of the readings | More than one PA step between the lowest and highest | Keep the fixed value; adaptive PA gains nothing |
| Check tower, full speed (lower four bands) | Corners of the **A** bands are at least as sharp as those of the **F** bands next to them | Turn adaptive PA off, or repeat the patterns |
| Check tower, half speed (upper four bands) | The same | The same |
| New marks | No blob, gap or line on the **A** bands that the **F** bands don't have, away from the seam | The firmware may pause at PA changes: turn adaptive PA off |

Adaptive PA passes only if every row passes. If the A and F bands look the same,
keep the fixed value: it is simpler, and it works on any slicer.

**Limits of this test.** The method and its criteria follow from how the feature
works; no printer run in this guide has completed them yet (December 2026). Treat
the first run on your printer as the evidence, and record the readings, the
speeds and accelerations, and photographs of both halves of the tower.

Retest adaptive PA whenever you would retest a fixed PA (see
[Dependence on Print Conditions](#dependence-on-print-conditions)). Outside the
measured flows and accelerations Tinman uses the nearest measured value, so
measure again after raising the profile's speeds well beyond the tested ones.

## The Chamber Changes PA

On a Prusa CORE One+ INDX, three PA towers of the same PCTG read differently:

- the first tower: 0.062 at the front corner, 0.068 at the back;
- a narrow retest: corners clean at different heights, 0.052–0.065, with a
  faint horizontal line partway up;
- a tower with the chamber pre-warmed and its fans held off: a clean, single
  reading of 0.055 and no line.

The printer's chamber fans had started partway through the first towers, once
the chamber passed its target temperature. Every corner changed at that moment.
A tall tower made it visible; a test printed at bed level would never have
shown it.

Record the chamber state with every PA reading, warm the chamber before you
start if production prints run warm, and read a tower only within one
condition.

## Firmware Notes

- **Klipper:** `SET_PRESSURE_ADVANCE`. A PA Pattern finishes with PA set to
  the test's *start* value, which then stays active until something sets it
  again. The next job's start code normally does; if yours does not, add a reset
  to the end G-code. One U1 run added one.
- **Marlin:** M900 K. Values from a Klipper machine do not transfer.
- **Prusa Buddy:** M572 or M900 K. In the INDX run's reading of the
  firmware source, each change waits for queued moves to finish. In Tinman
  Preview 8 and older the PA Pattern's G-code contains a 116-character
  `EXCLUDE_OBJECT_DEFINE` line that stopped a CORE One L+ with an Attention
  screen until it was confirmed on the printer; the pattern then printed
  normally (2026-11-23). Preview 9 leaves that line out (PR 129).
- **Printer-side calibration:** some printers run their own pressure or flow
  calibration at the start of a job, which can replace the slicer's PA and
  flow. On a K2 Plus, the printer's own saved **flow detection** setting
  decides for jobs sent over the network; Tinman's **Calibrate before
  printing** box does not reach it, and with the box off the printer still
  printed a flow-line coupon in a plate corner (2026-12-02). Turn the
  printer's own calibration off on the printer, look for such a coupon, and
  check the first layer's commands (details in
  [Printer-Side Calibration](25-running-tinman-calibrations.md#printer-side-calibration)).
- **Tool commands:** a printer macro that runs on `T0` can set its own
  temperature or PA. When a plate prints only from filament 1 on a non-Bambu
  printer with several filament slots, Tinman Preview 8 and older write the
  filament's PA *before* `T0`, so such a macro wins. Preview 9 writes `T0`
  first (PR 132). Run the
  [T-order check](21-slicer-upgrades-and-calibration-changes.md#slice02-t-order-check)
  once for your printer.

## Dependence on Print Conditions

PA can change with:

- material and moisture;
- temperature and volumetric flow;
- nozzle and hotend;
- direct-drive versus Bowden path;
- acceleration and requested speed;
- chamber temperature and airflow;
- flexible or highly compressible filament.

Retest after a meaningful upstream change. If a production profile spans a very
wide flow and acceleration range, validate the compromise at slow external
walls and fast internal features.

Enter the result in **Filament > Flow ratio and Pressure Advance**: tick
**Enable pressure advance** and set **Pressure advance**. Some printer profiles
set PA from the filament's start G-code instead; check which one your printer
uses before trusting the field. Confirm it in the G-code's PA command, not in
the preview: when a file sets no PA itself (PA off in the filament, or set by
firmware or a start macro), the preview can show a random PA value (fixed in
OrcaSlicer 2.5.3 and in Tinman after Preview 9).

## Do Not Judge PA by the Seam Alone

Seam placement, retraction, wipe, travel distance, ooze, and layer change can
hide an otherwise correct PA value. Use non-seam corners for the initial PA
decision, then return to seam tuning later.

Next, tune [global flow ratio](05-flow-ratio.md).
