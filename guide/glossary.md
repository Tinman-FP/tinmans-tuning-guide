# Glossary

**Absolute offset**  
A bridged span's mid-span reading against its design value. It catches an
opening that sits low, or a deck that is thick, along its whole length, which
end-referenced sag cannot see; record it and investigate a large one
separately.

**Acceleration**  
Rate at which toolhead speed changes, usually in `mm/s^2`. It affects pressure
transients, cornering, and whether a short move reaches its requested speed.

**Annealed twin**  
A second filament profile, identical to a tuned one except for its shrinkage,
for parts that are annealed (held hot after printing so the plastic relaxes and
crystallizes further, usually shrinking slightly). A twin passes its own VAL01,
at least A, B and C on annealed parts, before it is `TUNED`; the two PPS-CF
field twins released without one are recorded as an exception, not a model.

**Binary G-code (`.bgcode`)**  
Prusa's compressed G-code format, about a third of the size of plain G-code with
the same commands. Tinman writes it since Preview 9 for printers with **Binary
G-code** on, when the file name ends in `.bgcode`.

**Boss corrections**  
A filament setting in Tinman after Preview 9: diameters of round bosses and pins,
and what to add to each, because round outsides print under their size while
straight walls do not. Measured with BOSS02.

**Bridge-flow cliff (r\*)**  
The bridge flow ratio at or below which a thin bridge line is narrowed until
the slicer models it as a round strand, which Tinman up to Preview 8 (like
OrcaSlicer up to 2.5.2) then gives only a quarter of the requested flow. It
depends on the line width and layer height; fixed in Tinman Preview 9 and
OrcaSlicer 2.5.3.

**Brim-object gap**  
The space a brim leaves between its innermost line and the part. With
elephant-foot compensation on, the real gap is this value plus the compensation
unless **Brim follows compensated outline** is on; a brim holds the part only
where its inner line touches the outer wall on layer 1.

**Calibration slot**  
The filament slot a Calibration-menu test prints from. Since Tinman Preview 8 it
is the slot whose filament was opened for editing, and a notification names it;
in older builds and in OrcaSlicer, test objects start on filament 1.

**CANDIDATE / TUNED / RETIRED**  
Profile status words. `CANDIDATE` while any stage is open; `TUNED` after the
required stages and a representative part pass; `RETIRED - DO NOT USE` for a
superseded profile kept for recovery.

**Cooling slowdown logic**  
A Tinman Preview 8 filament setting that decides how a layer slows to meet its
minimum layer time. **Uniform cooling** (default) slows every feature alike,
outer wall included; **Consistent surface** slows infill and inner features
first and keeps the outer walls at speed where it can.

**Cut Benchy**  
A Benchy printed only up to just above a defect band, to test one change on
that band in a fraction of the full print's time. BAND01 applies the same idea
to a height band of a production part, A against B.

**De-retraction spread ratio**  
A Tinman Preview 8 prime-tower setting for tool changers, printers that park
and pick whole tools, each with its own nozzle. It spreads the incoming tool's
de-retraction over the start of its purge line instead of standing still;
default 0.125, and 0 turns it off.

**Design allowance**  
An amount written into a profile's notes for the part designer, such as how
much larger to draw small holes or pins, where no slicer setting corrects
every size.

**Edited filament**  
The filament profile open in Tinman's filament settings editor, normally the
one you last opened with a slot's edit button. Calibration tests change this
profile; since Preview 8 they also print from its slot, while older builds
could print the test with a different filament.

**Elephant foot**  
Enlargement of the lowest layers caused by Z compression, heat, or first-layer
flow. Correct it locally rather than scaling the whole part.

**Elephant foot compensation layers (tapered compensation)**  
Spreads elephant-foot compensation over several layers: layer 1 is pulled in by
the full value and each layer above by less, up to the set count. It suits a
flare taller than one layer, where a one-layer value large enough to reach the
flare would make layer 1 undersized.

**End-referenced sag**  
How far a bridged opening's mid-span height falls below the mean of its two end
heights; for a deck measured by thickness, how much thicker it is at mid-span.
It isolates the droop of the span and is the number VAL01 criterion D grades.

**Extrusion multiplier / flow ratio**  
A multiplier on commanded material. 1.00 is 100%; 0.98 is 98%. PrusaSlicer
calls it the extrusion multiplier.

**FFF / FDM**  
Layer-by-layer material-extrusion printing. FDM is a common industry term and a
Stratasys trademark; FFF is the generic term used by many open-source projects.

**Filament shrinkage compensation**  
A per-material model scale intended to offset proportional dimensional change
after cooling. PrusaSlicer writes it as the amount shrunk (0.6 %); Tinman as
the size after cooling (99.4 %). See
[Shrinkage Notation](27-prusaslicer.md#shrinkage-notation).

**Graded overhang fan**  
A Tinman Preview 8 filament option, off by default, that raises the part fan
along walls by how much of each line overhangs, interpolated between fan values
set for 25, 50, 75 and 100 % overhang. It only ever raises the fan, and only
while the wall prints.

**Heat soak**  
Time or temperature condition used to let the bed, chamber, frame, and tool
reach a repeatable thermal state before calibration or printing.

**Height range modifier (PrusaSlicer)**  
Settings attached to a band of an object between two heights. PrusaSlicer
2.9.8 adds them with right-click > Height range Modifier; the 3.0 alpha has a
Height range tool. It is PrusaSlicer's way to vary a print setting by height
within one print. Tinman's equivalent is the height range in the object list.

**Internal bridge**  
The first solid layer printed over sparse infill, under a top surface. By
default its fan (−1) and speed (150 %) follow the external bridge settings,
while its flow ratio and thick-bridge switch are separate.

**Layer custom G-code (PrusaSlicer)**  
G-code added at a layer from the preview's vertical slider (Add custom
G-code). It runs before that layer prints. It is not offered for sequential
printing.

**Line width**  
The nominal width of a deposited path. It influences required flow, geometry,
strength, and speed.

**Long-layer warning**  
A Tinman slicing warning (Preview 7 and later) for a layer, other than the
first, that takes 120 s or more and at least three times the median of the ten
layers around it. It also reports a boosted overhang or bridge fan that runs for
half the layer or more, and changes no G-code.

**Max crossing infill speed / Max non-crossing infill speed**  
Two Tinman Preview 8 filament limits on sparse-infill speed alone: one for
patterns whose lines cross within a layer (Grid, Cubic and similar), one for
the rest (Rectilinear, Gyroid and similar). In mm/s, default 0 (no cap); the
lowest limit that applies wins.

**Max layer time step**  
A filament cooling setting in Tinman after Preview 9: how many times longer one
layer may take than the layer next to it. It slows the neighbours of a long
layer so the time changes in steps. Default 0 (off).

**Maximum volumetric speed (MVS)**  
The profile limit for requested plastic volume per second, in `mm^3/s`. Tinman's
test for it is **Calibration > Max flowrate**; the filament setting is
**Max volumetric speed**.

**Minimum layer time**  
The shortest time a layer may take, so the one below can cool. When a layer
would finish sooner, the fan rises and, with **Slow printing down for better
layer cooling** on, the layer slows, so a wall's printed speed can change from
layer to layer.

**Name on printer**  
A filament field in Tinman after Preview 9 that changes only the material name a
Prusa printer compares with what is loaded, such as `FLEX` for a TPU. The
filament's real type stays the same everywhere else.

**Object override**  
A setting stored on an object, part, modifier or height range that replaces the
preset's value there. Since Tinman Preview 7 the G-code lists these in a
`TINMAN_OBJECT_OVERRIDES` section; the config block at the end of the file shows
only global values.

**Over bridges / Over support interface**  
Tinman Preview 8 caps on the speed of the solid layer printed directly above an
external bridge, and of the paths printed directly on a zero-gap support
interface (which also has its own acceleration). Default 0 (off); they only ever
lower a speed.

**Overhang wall**  
The preview's label for wall paths that hang over air, including wall loops
that cross a bridge layer and print, in mid-air, before the bridge infill under
them. On many-wall processes these loops can sag at a deck's edges while the
bridge itself is flat.

**PA Pattern / PA Tower / PA Line**  
Tinman's three pressure-advance tests: chevrons at chosen speeds and
accelerations; a tower whose PA rises with height; and first-layer test lines.

**Polyhole**  
A round hole printed as a polygon with a few flat sides (Tinman: **Convert
holes to polyholes**), so its flats are not pulled in the way a curved wall is.
Measure it across the flats.

**Pressure Advance (PA) / Linear Advance**  
Firmware compensation for lag in nozzle pressure during speed changes.

**Prime tower**  
A sacrificial tower where each tool or filament change purges and primes before
the next part path. Its position and flushing volumes live in the project, not
in a preset. PrusaSlicer calls it the wipe tower.

**Printer-side calibration**  
A routine the printer runs on its own before a job (flow detection, pressure or
flow calibration) that can replace the PA and flow the slicer sent. Turn it off
on the printer for calibration prints.

**Probe gate**  
A start G-code check that compares one probe reading with another (for example
a contact touch against a proximity reading) and stops the print outside a set
window. Judge the pattern of readings over several attempts, not one reading.

**Project copy**  
A preset stored inside a project file, shown as `<name>(<project>.3mf)` when the
project is reopened. It can differ from the library preset of the same name, so
save tuned values from the library preset.

**Project-only change**  
A setting changed for one project or object without saving it into a profile.
Calibration tests make many of these; they are stored in the project file.

**rNN**  
A profile revision number. A new revision is saved only when an accepted value
changes. Filament and process revisions count separately.

**Retraction**  
Temporary reverse or relief motion in the extrusion path during non-print
travel, intended to reduce ooze.

**Seam**  
The start/stop transition where a perimeter closes or a new layer begins.

**Set other flow ratios**  
The process switch (Advanced, off by default) that makes the per-feature flow
ratios for first layer, walls, overhangs, infill, gap fill and support take
effect. With it off, those values are ignored even when a system preset sets
them; the top, bottom and bridge flow ratios always apply.

**Short travel to outer wall (short travel acceleration)**  
A Tinman Preview 8 acceleration for travels to an outer wall's start that are
shorter than the retraction's travel distance threshold. Default 0 (off), which
keeps those hops at the outer-wall acceleration.

**Slice-only check**  
A check made on the sliced preview or G-code before anything prints, such as
SLICE01 (bridge-flow cliff) and SLICE02 (T-command order).

**Spiral lift (pre-change lift)**  
A helical Z lift (`G2` or `G3` with a Z word) that Tinman inserts just before a
tool change, with radius lift ÷ (2π × tan(travel slope)). Without a prime tower
it circles over the part.

**Stop rule**  
The guide's limit on a failing validation: if the same VAL01 check fails twice,
stop, and either accept and record the limit or change the process, rather than
start a new series of test plates.

**Support blocker**  
A modifier volume that removes the overhangs inside it from what support must
reach. In Tinman (OrcaSlicer 2.5.1 base) it acts on targets, not routes, so
support heading for another overhang can still pass through it.

**Thick bridges**  
Bridge strands printed about a nozzle diameter tall instead of one layer tall:
round, stiffer and heavier, and hanging below their layer. Tinman has separate
switches for external bridges (off by default) and internal bridges (on).

**Top-surface flow**  
A feature-specific multiplier applied to top solid infill, usually multiplied
by the global filament flow ratio.

**TUNED confirmation Benchy**  
A stock Benchy sliced in a new project from the just-promoted `TUNED` profiles
and printed right after promotion. It checks that the promotion took and gives a
before-and-after against the first Benchy.

**Tuning Guide tests**  
Tinman's **Calibration > Tuning Guide tests** submenu (Preview 7 and later),
which loads the guide's own test parts, from 3DBenchy to VAL01 v2. They change
no preset, print without support and vary nothing by layer.

**Used filament compensation**  
A Tinman Preview 8 printer setting (default 1) that scales the filament length,
weight and cost estimates. It never changes an extrusion move, so never adjust
flow ratio to match an estimate.

**Validated scope**  
The conditions a release's VAL01 covered, written into the profile's notes:
tool or toolhead, nozzle, layer heights, single- or multi-tool use and the
longest print. Use outside it is unvalidated until a part made that way passes.

**Volumetric flow**  
Requested deposited volume per second:

```text
Q = speed * line width * layer height
```

**Widths made for nozzle**  
A process setting in Tinman after Preview 9 that names the nozzle size a
process's millimetre line widths were written for. Every other nozzle on the
plate then gets widths scaled to its own size. Default 0 (off).

**XY contour compensation**  
A near-constant offset applied to external contours.

**Hole corrections**  
A filament setting in Tinman after Preview 9: hole diameters, and what to add to
each, because small round holes print further under their size than large ones.
Measured with HOLE02.

**XY hole compensation**  
A near-constant offset applied to internal holes or contours.

**YOLO flow test**  
Tinman's (and OrcaSlicer's) recommended flow-ratio test. Each coupon's label is
**added** to the current flow ratio: `new = current + label`. The older Pass 1
and Pass 2 tests multiply instead.

## Formula Reference

```text
volumetric flow = speed * line width * layer height

maximum speed = MVS / (line width * layer height)

measured percentage = measured dimension / nominal dimension * 100

effective correction scale = 100 / measured percentage

effective feature flow = global flow ratio * feature flow ratio

YOLO flow result = current flow ratio + coupon label
Pass 1/2 flow result = current flow ratio * (100 + coupon label) / 100

Max flowrate test: flow at height h = start + step * h
PA tower: PA at height h = start + step * h
Shrinkage scale = 100 / Shrinkage (%)
new Shrinkage (%) = current Shrinkage (%) * measured / nominal

scale s and offset per side c, fitted together:
  outside span = s * nominal + 2c
  inside span  = s * nominal - 2c

flare per side = (width at the base - width 3 mm up) / 2

end-referenced sag (opening) = mean of the two end heights - mid-span height
end-referenced sag (deck)    = mid-span thickness - mean of the two end thicknesses
absolute offset              = mid-span reading - design value

bridge-flow cliff: r* = 0.785 / (line width / layer height - 0.215)

brim touching distance = brim line width / 2 + outer-wall line width / 2

spiral lift radius = lift / (2 * pi * tan(travel slope))
```
