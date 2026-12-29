# How to Use This Guide

> **At a glance**
> - **Decide:** what the profile is for, how you will know it is finished, and when you will stop
> - **Test:** none yet: write three to five pass marks and plan one change per print
> - **Keep:** the written pass marks and an experiment record for every test

Filament tuning is controlled experimentation. The goal is not to make one
calibration model look perfect. The goal is to produce a profile that behaves
predictably on real parts and can be explained, repeated, and maintained.

## The Three Layers of a Profile

Keep these categories separate:

| Category | Examples | Store the result in |
| --- | --- | --- |
| Machine | steps or rotation distance, bed mesh, tool offsets, input shaping | printer or firmware profile |
| Filament | temperature, flow ratio, PA, cooling, MVS, shrinkage | filament/material profile |
| Process | layer height, line width, walls, infill, support, speed strategy | process/print profile |

A symptom can cross categories, but a correction should live where its cause
lives. A single spool should not redefine the machine's X-axis calibration.

Values in the filament layer are still machine-specific unless independently
validated elsewhere. PA, MVS, retraction, cooling response, and temperature
under flow can change with the extruder, hotend, nozzle, and enclosure. Use a
separate compatibility-gated filament profile for each proven
machine/tool/nozzle combination.

## Prove the Test Identity

One-variable testing is meaningful only after the baseline identity is true.
The physical tool and nozzle, printer profile, filament profile, process
geometry, and final G-code must agree. A familiar preset name or settings-panel
screenshot proves intent, not execution.

Run the [profile-integrity gate](20-profile-integrity-and-experimental-resets.md)
before the first calibration and after nozzle, hotend, firmware, slicer, or
profile changes.

## Step 0: Decide What Good Enough Means

Before the first tuning print, write down what the profile is for and how you
will know it is finished. Three to five pass marks are enough. For example:

```text
Purpose: functional brackets in PCTG, quality over speed.
Layer bonding: test bars bend or whiten before they break; no clean split
  along a layer.
Stringing: no more than light wisps between features 10 mm apart.
Bridges: 20 mm clean; 30 mm with only slight droop.
Dimensions: within +/- 0.10 mm over 50 mm, both axes.
```

This is the step most often skipped, and skipping it is expensive. One field
run tuned cooling and bridges for four prints without visible progress,
because nobody had said what "good enough" meant, so there was no point at
which to stop. The restart began by writing these criteria.

Pass marks should be things you can check with the tools you have. If you
cannot judge a surface by fingertip feel, write criteria you can photograph or
measure with calipers instead.

## Define the Question Before Printing

A useful test begins with one sentence:

> With every listed condition fixed, does changing **X** from **A** to **B**
> improve **Y**, measured by **Z**?

Example:

> With temperature, global flow, pressure advance, speed, and geometry fixed,
> does increasing top-surface flow from 1.00 to 1.04 close the visible channels
> without creating ridges or wall buildup?

If the test cannot be stated this way, it probably changes too many variables.

## Broad Search, Then Fine Search

Use a broad test to find the useful region, then narrow the increments:

1. Search a safe range with large steps.
2. Reject clearly bad regions.
3. Repeat around the best region with smaller steps.
4. Confirm the selected value on a separate print.

This is faster and more reliable than making many tiny changes from an unknown
starting point.

## Keep a Control

Preserve either the previous accepted specimen or an unchanged control in the
same print. A control reveals whether room temperature, filament moisture,
hardware state, or a slicer update changed between sessions.

For visual tests:

- use the same material color and lighting;
- photograph the same faces in the same orientation;
- label samples physically;
- avoid judging glossy material from a single flash angle.

**Know the noise before you read a difference.** Two prints of the same file,
or two measuring sessions on the same part, never agree exactly. Find out by
how much before you credit a setting with a small change. From the field runs:

| What was repeated | Spread | Printer, material, date |
| --- | --- | --- |
| the same hole bar, same settings, on two plates | up to 0.28 mm on the same hole | K2 Plus, 3D-Fuel Pro PCTG, 2026-11-26 |
| the same part measured in two sessions | about 0.1 mm over 70 mm, put down to caliper placement | CORE One L+, Fiberon PPS-CF10, 2026-11-28 |
| the same bridge G-code, before and after a leaking toolhead cover was taped | 40 mm sag 1.16 → 0.49 mm | K2 Plus, 3D-Fuel Pro PCTG, 2026-11-27 |

The last row is not noise: it is a physical condition outweighing every
setting under test. That is the reason to reprint an unchanged file after any
hardware change before comparing settings.

## Freeze the Test Conditions

Unless the selected variable requires a change, hold these constant:

- printer, tool, nozzle, and nozzle wear state;
- build plate, cleaning procedure, and adhesive;
- filament spool, drying cycle, and feed path;
- chamber, door, lid, ambient temperature, and draft exposure;
- layer height, line width, wall count, infill, and model orientation;
- temperature, speed, acceleration, cooling, and retraction;
- bed mesh, Z offset, and tool offsets;
- slicer version and profile inheritance.

## Record Evidence, Not Memory

Save the complete project and final G-code when possible. A screenshot of a
settings panel is not enough because inherited or hidden settings can alter the
slice.

Use four result states:

- `candidate`: promising but not independently confirmed;
- `accepted`: repeatable and promoted to the profile;
- `rejected`: tested and unsuitable under the recorded conditions;
- `superseded`: once accepted, later replaced with evidence.

The [experiment log](../templates/experiment-log.md) captures the minimum useful
record.

If a later audit finds that the wrong nozzle, tool, or resolved profile was
used, preserve the observation but change its status to `rejected - invalid
baseline`. Such a trial can show how a control influences a defect, but its
numerical value cannot be promoted to the intended profile.

## Measure Carefully

- Let the part fully cool before measuring.
- Use a suitable instrument and confirm its zero.
- Measure several locations, not the seam, corners, or elephant foot.
- Repeat the measurement and report resolution honestly.
- Use a larger artifact when a small dimensional error approaches the tool's
  uncertainty.
- Test both external and internal features before claiming a tolerance.
- Read round features (bosses, pins, posts) on two diagonals that avoid the
  seam: across the seam a caliper reads high.
- Near a tight limit, take three readings and use the mean, and re-measure a
  value that fails by 0.02 mm or less before you grade it.
- Read widths above the first layer unless the first layer is what you are
  grading.
- For parts that are annealed or otherwise conditioned, measure cold before
  and after, at the same caliper spots.

A 0.02 mm difference measured once with ordinary calipers is not necessarily
real. A repeatable 0.13 mm difference on multiple axes deserves attention.
The field cases behind these rules are in
[Dimensional Accuracy](07-dimensional-accuracy.md#measure-after-extrusion-is-stable);
VAL01's own measuring rules are in [Validation](09-validation.md#pass-marks).

## Separate Observation from Interpretation

Write both:

```text
Observation: parallel open channels remain between top lines.
Interpretation: top-surface deposition may be low; global under-extrusion is
less likely because the walls are continuous and dimensions are correct.
```

This preserves useful evidence even when the first interpretation is wrong.

## Know When to Stop

Stop tuning when the profile meets the defined requirements with margin. A
functional enclosure and a display model can need different profiles for the
same spool. Chasing an invisible difference can reduce strength, speed, or
reliability.

Within a single step, stop when both of these are true:

1. the remaining defects do not matter for the parts you print, and
2. your last change gave no measurable improvement.

When a step stalls, do not add a third and fourth variable. Go back to the
earliest step that could cause the defect (see the
[tuning path](../README.md#start-here)), or accept the limit and write it into
the profile's notes. Some limits belong to the hardware: fine whiskers on
features smaller than two nozzle widths disappeared on one printer only when a
smaller nozzle was fitted.

**After a failed validation, the stop rule.** When VAL01 fails a check, go
back to the chapter that owns the defect, make one change, save it as a new
`CANDIDATE`, and print VAL01 again. **If the same check fails twice, stop and
decide:** accept the limit and write it, with the measured value, into the
profile's notes, or change the process. Don't start a new series of test
plates. One K2 Plus PCTG run that did spent four days on custom plates; back
on the rule, it passed one print later
([The Stop Rule](09-validation.md#the-stop-rule)).

**Stopping is not skipping.** A stop rule ends a step; it doesn't remove one.
A PPS-CF run that skipped the cooling model and the seam test, relying on
VAL01 to check both, passed VAL01's 40 mm window with almost no margin and then failed a 42.4 mm bridge on a
production part. VAL01 checks one span; the cooling model finds the limit
([Near-Limit Passes](09-validation.md#near-limit-passes-and-exceptions)).

**Use the guide's tests before you make your own.** The required path is the
one in [Start Here](../README.md#start-here). Run a step a chapter marks as
optional when its question matters for your parts, not by default: one run
that kept adding optional steps was sent back to the guide's process by its
owner. Make a new test only when the guide has none for the question you need
to answer. Then write it up as the guide does: what the test is, its pass and
fail limits, written before printing, and when and why to run it. Several
tests in this edition began that way, among them
[FOOT01](07-dimensional-accuracy.md#foot01-elephant-foot-blocks),
[HOLE01](07-dimensional-accuracy.md#hole01-four-hole-bars),
[HOLE02](07-dimensional-accuracy.md#hole02-adaptive-hole-compensation),
[BOSS01](07-dimensional-accuracy.md#boss01-round-boss-sizes),
[BOSS02](07-dimensional-accuracy.md#boss02-adaptive-boss-compensation),
[OVH01](06-cooling-and-retraction.md#ovh01-overhang-fan-bands-in-one-print) and
[BAND01](24-benchy-inspection-and-measurement.md#band01-production-part-band-ab).

## How the Guide Is Organized

- **Start Here** on the [home page](../README.md#start-here) is a one-page
  quick path through the whole process.
- **Every chapter** opens with an "At a glance" box: what you decide, the test
  to use, and what you keep.
- **Chapters 01–09** explain each step: what it measures, how to read it, and
  what went right and wrong in real runs. Tests that field runs created are
  written up in the chapter that uses them, each with when and why to run it,
  its pass marks and its evidence.
- **[Running Tinman's Calibration Tests](25-running-tinman-calibrations.md)**
  covers the Calibration menu itself and its traps. In Tinman Preview 7 and
  later, **Calibration > Tuning Guide tests** loads the guide's own test
  parts: 3DBenchy, first layer, full-bed first layer, bond check, cooling and
  bridges, dimensional accuracy (DIMS01), seams, top surface A/B and VAL01 v2.
- **[Worked Examples](26-worked-examples.md)** follows eight tuning runs on
  four printers, wrong turns included.
- **Chapters 11–24** are reference: every slicer settings tab, profile
  integrity, upgrades, motion tests, and Benchy grading.
- **[Using This Guide with PrusaSlicer](27-prusaslicer.md)** maps every value
  the guide tunes to PrusaSlicer 2.9.8 and the 3.0 alpha, and gives each
  test's PrusaSlicer procedure.

Move to [Foundations](01-foundations.md) before changing filament values.
