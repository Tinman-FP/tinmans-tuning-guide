# Filament and Printer Settings

> **At a glance**
> - **Decide:** where a value belongs: printer, filament or process
> - **Test:** the identity, temperature and machine-contract sections; for a new material type, what the printer's own start and tool-change code does with it
> - **Keep:** hardware facts in the printer profile, material facts in the filament

Machine settings describe installed hardware and firmware. Filament settings
describe how one material behaves on that hardware. Verify the resolved machine,
tool, nozzle, filament, and process together before changing a value. See the
[identity gate](20-profile-integrity-and-experimental-resets.md).

![Where each tuned value lives in Tinman's filament settings, and which test fills it. Original schematic, CC BY 4.0, drawn from Tinman's source labels.](../assets/filament-settings-map.png)

## Filament Identity and Physical Properties

Material type and vendor identify the profile and may affect compatibility and
loading behavior. The type string can also select branches in the printer's
own start and tool-change G-code (see [Firmware and G-code](#firmware-and-g-code)).
Display color helps identify a spool; it does not measure its formulation.
Diameter and density affect extrusion calculations and mass estimates. Price
affects estimates, not the deposited path. Enter manufacturer data and
measurements rather than adjusting these fields to conceal a flow problem.

**Estimates are not measurements.** Since Preview 8 a printer profile can scale
Tinman's filament *estimates* with **Used filament compensation**
(`used_filament_compensation`; Printer settings > Basic information >
Advanced, under Time cost; 0.5–2, default 1). It scales the length, volume,
weight and cost in the preview, the `; filament used` lines in the G-code
header, `filename_format` and the project's slice info. It never changes an
extrusion move.

- Tinman's CORE One INDX 4T/8T HF profiles set 0.955; every other bundled
  printer sets 1. PrusaSlicer ships 0.95 for several Prusa printers, which
  Tinman does not copy.
- Tinman scales the extrusion moves' E. PrusaSlicer scales the net E, which on
  the INDX includes a 1.6 mm push at each tool pick-up, so on a 50-change INDX
  job Tinman's estimate is about 4.6 % below PrusaSlicer's. Neither has been
  checked against a weighed print.
- A gap between an estimate and a weighed print is not a flow-ratio error.
  Never change flow ratio to make an estimate match. Weigh the print with its
  tower or purge, and compare it with the mass from the G-code's commanded E
  (see [Gravimetric Extrusion Method](03-volumetric-flow.md#gravimetric-extrusion-method)).

Required nozzle hardness is a compatibility limit for abrasive materials.
Support-material and soluble-material flags describe the filament's role; they
do not establish that two materials bond well enough for a particular support
interface. Softening temperature and idle temperature affect standby behavior.
Keep them consistent with the material and the printer's loading procedure.

Use [dimensional accuracy](07-dimensional-accuracy.md) for XY/Z shrinkage. Scale
compensation and extrusion flow solve different error models.

## Nozzle, Bed, and Chamber Temperatures

Tune nozzle temperature with conditioned filament at a known flow demand. Bed
temperature is plate- and material-specific. Initial-layer and later-layer
values have different roles. An active chamber target requires compatible
hardware, firmware, and start G-code; a saved number alone does not prove the
chamber reaches that target.

In Tinman the chamber fields are on **Filament > Print chamber temperature**:
**Activate temperature control**, a **Target**, and a **Minimal** temperature.
What they do depends on the printer's start G-code. On one printer a non-zero
minimal temperature makes the start code hold the bed hot until the chamber
warms; on another the "chamber control" only runs fans to cool the chamber
toward the target, because the printer has no chamber heater.

The printer can also act on its own. A Prusa CORE One+ opened its top vent at
the start of every print because the printer's *own* filament entry for that
material had a low chamber target, whatever the slicer sent; its chamber fans
then started partway through a print and changed the pressure-advance reading
(see [Pressure Advance](04-pressure-advance.md#the-chamber-changes-pa)).
Check the printer's own filament and chamber settings, not only the slicer's.

The order of the waits matters too. On a Qidi Plus4, a PPS-CF filament copied
from a CORE One L+ profile kept **Activate temperature control** on, so Tinman
wrote `M191 S50` (wait for the chamber) *before* the printer's start macro.
That firmware keeps the chamber heater off until the bed has reached a target
of at least 70 °C, and the bed was still cold, so the firmware's heater check
shut the printer down ("Heater chamber not heating at expected rate";
2026-11-28). Turning chamber control off in the filament and letting the start
macro heat the chamber after the bed fixed it. Before the first print with a
copied filament, find where the chamber wait lands relative to the start
macro (see
[Porting a Profile](20-profile-integrity-and-experimental-resets.md#porting-a-profile-to-another-printer-or-material)).

A start sequence can also wait only for a warm-up minimum below the target.
On a CORE One INDX, the start G-code waited for the filament's **Minimal**
chamber temperature (`M191 S40` in a PC-PBT profile) and then set the
**Target** (`M141 S55`), so the first layers printed in a chamber that was
still warming (2026-12-02). Read the lower bands of a tower printed that way
with care (see
[Temperature Stability and Heat Soak](01-foundations.md#temperature-stability-and-heat-soak)).

On multi-material plates, many printer profiles set the bed from the hottest
filament used. Check the bed temperature the G-code actually uses.

Judge adhesion, distortion, extrusion consistency, and strength together. Keep
temperatures within the material and hardware limits. Follow
[conditioning and temperature](02-conditioning-and-temperature.md) before
[maximum volumetric flow](03-volumetric-flow.md),
[pressure advance](04-pressure-advance.md), and [flow ratio](05-flow-ratio.md).

## Loading, Unloading, and Multimaterial

Loading speed, unloading speed, ramming volume, cooling moves, stamping, and
delay fields describe the physical feeder and melt-zone sequence. Incorrect
values can leave a poor filament tip or interfere with a tool change. Begin
with a known-compatible machine procedure and change one phase only when the
observed failure identifies it.

Use [multimaterial](16-multimaterial-tab.md) for purge towers, flush routing,
feature assignments, and interlocking. Check the actual tool/slot mapping and
material pair in the final executable job. A filament profile cannot repair an
incorrect physical tool assignment.

The printer's own macros may ignore the filament's limits. On a CORE One+
INDX, the printer profile's start and tool-change G-code:

- cleaned the nozzle at max(160, target − 60) °C, so at 170 °C for a 230 °C
  flexible filament, before reheating;
- purged at no less than 1.5 mm/s of filament, about 3.6 mm³/s, which is
  1.8 times that filament's 2 mm³/s MVS;
- pushed 1.6 mm of filament at 10 mm/s after cleaning.

A SainSmart PEBA 90A wrapped the extruder gears during that start sequence,
before the first layer (2026-11-30; one failure, cause not established, the
next revision not yet printed). Of the three, only the purge rate could be
lowered from the filament: **Flush volumetric speed**
(`filament_flush_volumetric_speed`) brought it to the macro's 1 mm/s floor,
2.4 mm³/s. The rest lives in the printer profile. Before the first print of a
new material class, read what the start and tool-change code does at that
material's temperature and flow, and make the first print single-tool (see
[TPU and Other Flexible Materials](10-material-families.md#tpu-and-other-flexible-materials)).

## Build Volume and Machine Identity

Printable area, origin, maximum height, exclusions, and bed shape define the
machine's usable coordinate space. Copy them from the verified machine
specification. A model fitting the drawn plate does not prove the carriage or
accessories have clearance. Printer model, variant, nozzle size, and connection
identity must refer to the same physical machine.

Some printers need part of the bed kept clear for their own macros. A Qidi
Plus4's resume-reference macro needs a clear 40 mm corner; a plate that filled
it was cancelled at start (2026-12-06). Enter such an area as **Bed exclude
area** (`bed_exclude_area`) in a user printer preset that inherits the system
one, so Arrange keeps parts out of it.

## Nozzle and Extruder Contract

Nozzle diameter describes installed hardware. Minimum and maximum layer height
bound available layer planning. Extruder offsets describe the tool coordinate
relationship. Filament diameter belongs to the corresponding material/tool.
Do not change these to compensate for a dimensional or flow error elsewhere.

Retraction, wipe, Z hop, lift conditions, and travel behavior depend on the
hotend, extruder, material, and geometry. Use
[cooling and retraction](06-cooling-and-retraction.md). Firmware retraction
requires the correct firmware command support and configuration.

## Firmware and G-code

Firmware flavor determines emitted command conventions. Relative/absolute
extrusion, arc support, acceleration commands, and machine-limit usage must
agree with the controller. Start, end, pause, layer-change, and tool-change
scripts can override temperatures, flow, pressure advance, tools, or homing.

Inspect the entire final G-code and macro chain. An apparently correct preset
is insufficient when startup changes it. Preserve a working script before
editing; assess the actual machine behavior separately from a successful slice.

**The filament type selects macro branches.** Printer G-code often tests the
filament's **Type** (`filament_type`) by exact name. On a CORE One INDX
printer profile (2026-12-02):

- the start code set the nozzle's probing temperature to the first-layer
  temperature − 55 °C only for types `PC` and `PA`, and to 170 °C for every
  other type, so a new type `PC-PBT` fell into the 170 °C branch;
- the flexible-filament handling (slower tool-change retraction and
  de-retraction, and the dock fan from the first layer, among others) ran only
  when the type was exactly `TPU`, so a type named `PEBA` would have received
  none of it.

Before the first print of a new type name, search the printer's start,
tool-change and end G-code for `filament_type` tests and check which branch
the new name takes. If you change a macro, prove the change with before-and-after
slices of every other material. In that run HIPS, PLA, PCTG and PEBA came out
identical, and PC-PBT changed only its probe temperature (`M109 S170` →
`S200`).

Time estimates leave out waits the slicer cannot see: heating, the chamber
wait, and the printer's own start macro. On a Qidi Plus4 the start macro
(chamber heat, a soak, homing, probing and heater waits) added about 10
minutes on the printer's job clock and about 30 minutes in all
(2026-11-29 to 2026-12-01).

## Fans and Air Filtration

Part-cooling, auxiliary, chamber, and filtration fans serve different purposes.
Verify the actual fan mapping before changing control fields. Fan speed-up time
and kick-start behavior describe response and reliable starting, not the ideal
cooling percentage for every material. Use the
[cooling procedure](06-cooling-and-retraction.md) for print-quality decisions.

Since Preview 8 the filament's **Cooling** page also has **Graded overhang
fan** (off by default), which raises the part fan along walls according to how
much of each line overhangs. It is a filament setting and acts only on the
part-cooling fan; see [Graded Overhang Fan](06-cooling-and-retraction.md#graded-overhang-fan).

## Clearance and Sequential Printing

Extruder radius, rod/gantry height, printable exclusions, and object spacing
constrain printing objects sequentially. Use measured hardware clearance,
including toolheads, ducts, probes, and accessories. Inspect the sequence and
collision preview; changing a clearance field does not move the hardware.

## Bed Mesh and First-Layer Baseline

Adaptive-mesh settings must match the firmware's probing contract, coordinates,
and start macros. Verify the active tool/probe, mesh area, offsets, and first
layer before tuning extrusion. See [foundations](01-foundations.md). Do not use
flow or temperature changes to hide a probing or Z-reference error.

## Accessories and Tool Changes

Set nozzle count, feeder type, tool-change mode, offsets, and accessory flags
for the installed machine. Preserve machine-specific docking, cutting, wiping,
and loading contracts. Verify every tool used by startup, calibration, purge,
and printing, even when the model itself uses only one tool.

On a tool changer, calibrate tool offsets and the nozzle cleaner before
multi-colour tuning. One INDX run planned both before its painted multi-colour
reprints and never recorded them done; a thin dark outline round the painted
letters was suspected to be an XY tool offset but was not tested
(2026-11-24). Vendor tool-change templates may also purge at a dock station
instead of on a prime tower; see
[Tool Changers with a Nozzle per Tool](16-multimaterial-tab.md#tool-changers-with-a-nozzle-per-tool)
for when a tower is the fix, and
[Audit the Whole Tool Lifecycle](20-profile-integrity-and-experimental-resets.md#audit-the-whole-tool-lifecycle)
for the lift Tinman inserts before each tool change.

**Tool change time.** Tinman's time estimate counts each tool change as the
printer's **Tool change time** (`machine_tool_change_time`). A Snapmaker U1
profile set 5 s, and a 167-change tray ran about 52 minutes over its
estimate: about 24 s per change, including the incoming tool's heat-up
(2026-11-21). Time a few real changes on your printer and set the field to
match, or long multi-tool estimates run short.

**The `T` command can come after the filament's start G-code.** When a plate
prints only from filament 1 on a printer profile with two or more filaments,
Tinman (OrcaSlicer 2.5.1 base) writes the filament start G-code and the
pressure-advance command first, then `T0`; every other tool change writes the
`T` command first. Firmware that sets temperature or PA when it receives `T`
then replaces the slicer's values. Creality printers with the CFS are reported
upstream to set temperature this way; which other firmware does so is not
established. Fixed in OrcaSlicer 2.5.3, not yet in Tinman. Since Preview 8 a
calibration test prints from the slot whose filament you opened for editing,
so testing the slot-1 filament takes this path. Run the
[T-order check (SLICE02)](21-slicer-upgrades-and-calibration-changes.md#slice02-t-order-check)
once for each such printer, or print from another slot.

## Notes and Profile Dependencies

Record the exact machine/nozzle/material scope, provisional and accepted
values, passed stages, remaining tests, and validation evidence. Compatibility
and inheritance determine which profile appears and what values it resolves.
Keep a recoverable mapping when retiring an old preset. Follow the
[release checklist](../templates/profile-release-checklist.md). When a new
profile starts as a copy of another printer's or material's, run the
[porting checklist](20-profile-integrity-and-experimental-resets.md#porting-a-profile-to-another-printer-or-material)
before its first slice.
