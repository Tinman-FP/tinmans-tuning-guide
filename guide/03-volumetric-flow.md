# Maximum Volumetric Flow

> **At a glance**
> - **Decide:** the maximum volumetric speed (MVS)
> - **Test:** **Calibration > Max flowrate**, with an end value past the expected limit
> - **Keep:** 0.90–0.95 of the flow where defects start, in **Max volumetric speed**; save it before the PA and flow tests

Maximum volumetric speed (MVS) is the amount of plastic the complete extrusion
system can melt and deposit per second under defined conditions. It is not a
universal hotend specification. Filament, temperature, nozzle geometry,
extruder grip, and cooling all affect the result.

## The Basic Equation

For a straight extruded path:

```text
volumetric flow (mm^3/s) = speed (mm/s) * line width (mm) * layer height (mm)
```

Rearranged:

```text
maximum speed = maximum volumetric flow / (line width * layer height)
```

Example:

```text
MVS = 15 mm^3/s
line width = 0.45 mm
layer height = 0.20 mm
maximum steady extrusion speed = 15 / (0.45 * 0.20) = 166.7 mm/s
```

The machine may still be limited by acceleration, motion, minimum layer time,
or feature-specific speed.

The rectangle is an approximation. Slicers model a bead as a rectangle with
rounded sides, so the real cross-section is slightly smaller than
`width x height`: for a 0.45 × 0.20 mm line, about 0.0814 mm² instead of
0.09 mm². The simple formula therefore slightly underestimates the speed a
given MVS allows, which errs on the safe side.

## Why Tune MVS Before Flow Ratio

A flow-ratio test printed beyond the melt limit can look under-extruded even
when the ratio is correct. Establish a safe throughput region first so later
tests evaluate the requested setting rather than hotend saturation. Tinman's
flow-ratio and pressure-advance tests also size their speeds from the
filament's MVS, so a credible MVS makes those tests credible. Save the new
MVS before running them: a PPS-CF PA tower run while the profile still held a
placeholder MVS of 8 mm³/s printed its walls at that cap, below production
speed (CORE One L+, 2026-11-26).

## Run the Ramp in Tinman

Use **Calibration > Max flowrate**. Before you start, open the filament you are
tuning with its slot's edit button
([why](25-running-tinman-calibrations.md#the-safe-recipe)).

1. Set **Start**, **End** and **Step** in mm³/s. The default 5 → 20 is too
   low for most modern hotends. Choose an end well past your expected limit;
   the field runs used 10 → 30 on a 0.4 mm high-flow nozzle and
   20 → 45 or 20 → 50 on a 0.6 mm nozzle. Read all three fields back before
   **OK**: in two runs a value typed after a triple-click or Tab landed in the
   wrong field and changed the start (see
   [Known Issues](25-running-tinman-calibrations.md#known-issues-in-current-builds)).
2. Tinman builds a single-wall spiral (vase) part, 1.75 × the nozzle wide and
   0.8 × the nozzle high per layer, and raises the wall speed with height.
3. On a multi-filament printer, check the slot. Since Preview 8, Tinman
   prints the test from the slot whose filament you opened for editing, and a
   notification names it; don't move the part to another slot afterwards.
   *Preview 7 and older:* the part starts on filament 1; move it to your
   filament's slot before slicing.
4. Slice, and check the preview's flow or speed legend: it must rise all the
   way to the top.

The requested flow at a height `h` in millimetres is:

```text
flow (mm^3/s) = start + step * h
```

For a 10 → 30 ramp with step 0.5, a defect starting at 21 mm means
`10 + 0.5 * 21 = 20.5 mm³/s`.

![Reading a Max flowrate ramp: find the height where defects start, convert it to flow with start + step × height, and keep 0.90 to 0.95 of that flow as the profile MVS. Original diagram, CC BY 4.0.](../assets/mvs-ramp-reading.png)

### If the Ramp Goes Flat

The test raises the MVS of the filament **open for editing** to at least
200 mm³/s so the ramp is not limited. If a different filament prints the
part, that filament's own MVS still caps the speed, and the upper part of the
ramp prints at one flat value. A K2 Plus ramp requested 20 → 45 mm³/s but
printed flat at 32 above mid-height for exactly this reason. Opening the
printing slot's filament first fixed it: the same test then printed
20.7 → 46.1 mm³/s. (Fixed in Tinman Preview 8, PR 107: the test now prints
from the edited filament's slot. Since then, a warning that no slot holds
the edited filament means the same trap; open the filament from its slot
again and recreate the test.)

After the test, that filament still shows the raised MVS as an unsaved change.
Do not save it.

## Read the Ramp

Print while watching for the first **sustained** change. Failure evidence
includes:

- matte or changed gloss that persists;
- thin, rough, or discontinuous lines;
- gaps between walls, often on the straight sides first;
- missing material after acceleration;
- extruder clicking, skipping, or filament grinding;
- a sudden loss of layer adhesion;
- inability to hold nozzle temperature under load.

Ignore a single isolated blemish. Select the start of a sustained trend.
Measure its height with calipers after the part cools, on more than one side.
Report a range when the sides disagree; on one ramp the onset ran from 29 mm
at the prong tips to 37 mm on the outer walls, so the earliest height decided
the limit.

**Ignore the first spiral loop on older builds.** In Tinman Preview 8 and
older, and OrcaSlicer 2.5.1, the first loop of the spiral ramps its flow up
from zero to the start value, so the bottom few millimetres can look different
from the rest: thin, or smoother and glossier. It is the generator's ramp-in,
not a flow limit. The formula above holds from the next loop up. Tinman
Preview 9 (PR 134) and OrcaSlicer 2.5.2 print that loop at the start flow.

**The first sign differs by material.** On the field ramps it was gaps on the
straight walls (PCTG), the first hole in the wall (ABS), and a sustained
change of colour and gloss before any pinholes (PPS-CF). All of them count as
the onset.

## Know Which Signal Ended the Test

Write down what actually stopped the ramp. They lead to different decisions.

| What happened | What it means | What to do |
| --- | --- | --- |
| Visible defects from a certain height | The melt limit at this temperature | Profile MVS = onset flow x 0.90–0.95 |
| The printer stopped or warned (for example a "stuck filament" or extruder warning) | A firmware or sensor limit, which may sit below or above the melt limit | Treat the warning height as the ceiling; 0.90 of it is a safe MVS. Note the cause in the profile |
| No defect anywhere in the range | The limit is *at least* the top of the range | Either extend the range, or set MVS to 0.90 of the top and label it "not reached" |
| Defects everywhere, even at the bottom | Not an MVS result | Go back: temperature, nozzle, first layer, wet filament, feed path |

A ramp that never failed is a floor, not a measurement. On a Qidi Plus4 with
PET-CF, nothing failed up to 21 mm³/s; the profile records 19 as a safe
value, while the real limit is unknown. That is fine for a profile whose
fastest feature needs about 8 mm³/s.

## Field Results

| Printer and nozzle | Filament, temperature | Ramp | What ended it | Profile MVS |
| --- | --- | --- | --- | --- |
| Creality K2 Plus, 0.6 mm hardened | 3D-Fuel Pro PCTG, 245 °C | 20 → 45, step 0.5 | visible onset 34.5–38.5 mm³/s | 32 (7 % under the earliest onset) |
| Prusa CORE One+ INDX, 0.4 mm high-flow | 3D-Fuel Pro PCTG, 250 °C | 10 → 30, step 0.5 | gaps on straight walls from 21 mm = 20.5 mm³/s | 19 (93 %) |
| Prusa CORE One L+, 0.6 mm high-flow | 3D-Fuel Pro PCTG, 250 °C | printed ramp | firmware stuck-filament warning near 30 mm³/s | 27 (90 %) |
| Snapmaker U1, 0.4 mm | Push Plastic ABS, 240 °C | 8 → 30 | no defect to 31 mm³/s | 26 (floor) |
| Qidi Plus4, 0.6 mm | Elegoo PET-CF, 275 °C | custom 2 → 21 | no defect to 21 mm³/s | 19 (floor) |
| Creality K2 Plus, 0.6 mm hardened | Push Plastic ABS, 240 °C | 20 → 50 | no defect to the top | 45 (floor, "not reached") |
| Qidi Plus4, 0.4 mm hardened | Push Plastic ABS, 240 °C | 8 → 30 | first hole in the wall at about 21.8 mm³/s | 19.5 (89 %) |
| Qidi Plus4, 0.4 mm hardened | Fiberon PPS-CF10, 340 °C | 5 → 25, step 0.5 | sustained colour change from 28.5 mm = 19.25 mm³/s, pinholes above | 17 (88 %) |
| Prusa CORE One L+, 0.4 mm hardened | Push Plastic PMMA, 255 °C | 2 → 16, step 0.5 | onset at about 22 mm = 13.0 mm³/s | 11.5 (88 %) |
| Prusa CORE One L+, 0.4 mm hardened | Fiberon PPS-CF10, 345 °C | 4 → 20, step 0.5 | nothing by eye; possible pinholes near 18 mm³/s in photos | 14 (78 % of 18: an uncertain onset and unchecked bonding) |
| Prusa CORE One+ INDX, 0.4 mm high-flow | Push Plastic PC-PBT, 250 °C | 10 → 30, step 0.5 | onset at 18 mm = 19 mm³/s | 17 (89.5 %, a structural margin) |

![Top of a PCTG Max flowrate ramp on a CORE One+ INDX. Above the onset height the spiral wall opens into gaps and loose strands on the straight sides first. Field photograph from the guide's tuning runs, 2026-11-19; cropped.](../assets/field-tests/indx-pctg-max-flowrate-onset.jpg)

Two lessons stand out. First, the same filament gave 19 on one printer and
32 on another: MVS belongs to the hotend and nozzle as much as to the
filament. Second, an early, undried K2 test at 280 °C reached about
63 mm³/s; the dried spool at 245 °C reached about 35. A value measured at
another temperature or moisture state does not transfer.

The later rows (the last six, one spool each) confirm the first lesson. The
same Push Plastic ABS reached no limit at 50 mm³/s on a 0.6 mm K2 Plus and
failed at about 22 on a 0.4 mm Qidi Plus4, and the same PPS-CF gave 19.25 and
an uncertain 18 on two 0.4 mm printers, 5 °C apart. They also show the
margins used: most runs kept 0.88–0.90 of the onset, at or just under the low
end of the margin suggested below; one kept 0.78 because its onset was uncertain and its
bonding at that flow unchecked. Dates: K2 Plus ABS 2026-12-06; Qidi Plus4 ABS
2026-11-22, PPS-CF 2026-11-29; CORE One L+ PMMA 2026-11-22, PPS-CF
2026-11-26; CORE One+ INDX PC-PBT 2026-12-02.

## Gravimetric Extrusion Method

An optional bench method commands a known filament length at increasing rates,
weighs the output, and compares actual mass with expected mass. This can reveal
gradual flow drop-off before obvious print failure. It requires a reliable scale,
known filament density or a consistent reference mass, safe collection of hot
extrudate, and careful control of temperature and timing.

The printed-ramp method is simpler and includes motion and deposited-line
behavior. The gravimetric method is useful for comparing hotends or diagnosing
the extrusion system itself. Do not treat the two results as interchangeable.

Take the expected mass from the extrusion the G-code commands (its E values,
with the filament's diameter and density), not from Tinman's filament
estimate. Since Preview 8 a printer profile can scale the estimates with
**Used filament compensation** (**Printer > Basic information > Advanced**,
default 1); Tinman's CORE One INDX profiles use 0.955. It changes the
reported length, weight and cost, never the extrusion.

## Set a Production Limit

For a general-quality profile, set the slicer MVS below the first sustained
quality loss. A practical starting margin is 5–10%:

```text
profile MVS = observed onset * 0.90 to 0.95
```

Use a larger margin for structural parts, long jobs, variable ambient
conditions, or spools with inconsistent diameter. A speed-focused infill
profile may accept more risk than an external-wall profile, but the tradeoff
must be explicit.

A ramp spends seconds at each flow; a production job can spend most of an
hour near the cap. On a CORE One+ INDX, a PC-PBT dimension test that ran
about 45 minutes at 96–100 % of MVS in a 55 °C chamber grew loops on one
tool (2026-12-04). They did not come back on another tool after the spool
was dried again, so long flow near the cap, moisture, the tool and a USB
stick removed during the print are still confounded.
Whether a ramp's margin holds for long jobs at the cap has not been tested.

Enter the value in the filament settings: **Filament > Volumetric speed
limitation > Max volumetric speed**. It cannot be zero.

**Infill-only caps (Tinman Preview 8).** Two more per-filament limits sit
under Max volumetric speed, in Advanced mode, and cap sparse infill alone:

- **Max crossing infill speed** (`filament_infill_max_crossing_speed`): for
  patterns whose lines cross inside a layer (Grid, Triangles, Tri-hexagon,
  Cubic, Adaptive Cubic, Quarter Cubic, Support Cubic), where the nozzle
  passes over lines it has just laid;
- **Max non-crossing infill speed** (`filament_infill_max_speed`): for the
  rest (Rectilinear, Gyroid, Honeycomb, Cross Hatch, Lightning and others).

Both are in mm/s and default to 0, which means no cap. They apply after the
MVS cap and the first-layer and slow-down adjustments, so the lowest limit
wins; with both at 0 the G-code is unchanged. In a test slice, a cap slowed
only the capped filament's infill on a two-tool printer. They let one filament
slow its infill without a separate process. PrusaSlicer 3.0 ships
crossing-infill caps of about 200 mm/s for PLA and 100–140 mm/s for PETG and
PCTG; no field run in this guide has printed with either cap. To test one with
this guide's method, print the same part twice with only the cap changed, and
compare the infill (gaps, rough or weak lines) and the print time.

## Retest When These Change

- filament material, formulation, color, or moisture state;
- nozzle diameter, material, geometry, or wear;
- hotend, heater, heatbreak, or extruder;
- nozzle temperature;
- high-flow insert or nozzle;
- substantial layer-height or line-width regime;
- unusual backpressure from filled, flexible, or highly viscous material.

## Strength Is a Separate Limit

The highest flow that looks continuous may not produce the strongest layer
bond. If the part is structural, compare strength at the intended production
flow and at a slower control (see [the bond check](02-conditioning-and-temperature.md#a-simple-bond-check)).
Surface appearance alone does not establish melt quality throughout the bead.

With a safe flow envelope established, tune
[pressure advance](04-pressure-advance.md).
