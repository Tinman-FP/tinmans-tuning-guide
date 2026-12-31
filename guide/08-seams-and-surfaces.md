# Seams and Surface Quality

> **At a glance**
> - **Decide:** seam placement and top-surface settings; on painted
>   multi-colour parts, where each tool restarts
> - **Test:** a small seam model (**Calibration > Tuning Guide tests > Seams**),
>   read from the G-code; **Top surface A/B** for beads along top edges, then
>   **Top surface speed** if both patterns bead; one object-level change per
>   print
> - **Keep:** the plainest setting that meets your pass marks

A seam is the repeated start and stop of a perimeter. It concentrates pressure,
ooze, travel, retraction, wipe, and placement effects into one visible region.
Treat it as a local transition problem, not automatic evidence that global flow
is wrong.

## Read the Seam in Two Parts

### End of the previous perimeter

- Bulge: pressure may remain too high; PA may be low.
- Gap or thin finish: PA may be high, the seam gap may be large, or wipe may be
  excessive.

### Start of the next perimeter

- Blob: ooze, over-prime, short travel, temperature, or inconsistent restart.
- Gap: excess retraction, delayed pressure recovery, large seam gap, or
  insufficient restart.

Long and short travels can produce different starts. Compare both before tuning
one global restart value.

## Tuning Order

1. Dry the filament and settle temperature.
2. Tune MVS, PA, and global flow.
3. Choose a repeatable seam location for diagnosis.
4. Tune retraction and wipe if travel artifacts remain.
5. Adjust seam gap or scarf behavior in small increments.
6. Validate around curves and sharp corners.

Aligned seams make diagnosis easier. Random seams can make cosmetic texture
less concentrated but hide a systematic error.

## Conventional Seam Controls

- seam position or painting;
- seam gap;
- wipe before or while retracting;
- retraction distance and speed;
- travel path and wall-crossing avoidance;
- perimeter order;
- start-point placement and corner preference.

Change one control at a time because several of these alter the same material
transition.

Seam painting can be limited to a height band. Since Tinman Preview 8, seam
painting has the **Height Range** tool (key **H**): it paints a band from the
height under the cursor up to a set height of 0.1–8 mm, to enforce or block the
seam over just those layers.

## Seams on Painted Multi-Colour Parts

On a part with painted colour regions, the seam placer and the tool changes
both move the seam, and the defects look like seam or retraction faults.

**Observation.** CORE One+ INDX 8-tool changer, 0.4 mm HF nozzles, 3D-Fuel
PCTG (TUNED), 0.20 mm layers, black body with red and white lettering painted
1.2 mm deep; G-code audits, band test prints and production prints,
2026-11-22 to 11-26.

- **Aligned** put the body colour's seam at the concave corners that the
  paint cuts into the wall, so a dotted trail of seam marks ran beside each
  letter. On a [BAND01](24-benchy-inspection-and-measurement.md#band01-production-part-band-ab)
  print, the Aligned band showed notches up one side of each letter; the other
  band, whose changes included a painted seam enforcer, showed none.
- **Back** held only on single-colour layers. On painted layers the seam still
  started behind a letter, with the part in either orientation.
- **A painted seam enforcer** put the start at the same point on every layer.
- **Every return restarts at the seam.** After 294 of 299 colour visits, the
  returning body tool restarted at its seam point. With the seam on a visible
  outer corner, that corner collected blobs and colour specks. Moving the
  enforcer into a concave inside corner hid it, but the same reprint also added
  a prime tower ([Tool Changers with a Nozzle per Tool](16-multimaterial-tab.md#tool-changers-with-a-nozzle-per-tool)),
  so the two changes are not separated.
- **Staggered inner seams**, as the one change against an identical control,
  moved inner-wall starts from a median 0.51 to 0.84 mm from the seam and left a
  rough seam patch unchanged. At the patch's height the walls restarted at the
  seam point 1.6–1.95 times per layer, against 1.0 elsewhere.

**Inference.** The run's own reading, at medium confidence: the seam placer
treats points next to another colour as hidden, and prefers them over the Back
rule. High confidence, from the G-code, that a returning tool restarts at its
seam. The placer behaviour is common to OrcaSlicer-family slicers; the numbers
come from one printer and one material.

**What to do on a painted part:**

1. Place the seam with a painted enforcer, not Aligned or Back, for diagnosis
   as well as production: on these parts Aligned follows the paint.
2. Put the enforcer in a concave or hidden corner, because every tool return
   restarts there.
3. Before trying staggered seams on a seam patch, count the wall restarts per
   layer at the seam point in the G-code. Staggering moves each start by about
   one line width; it does not remove extra restarts.

## Know When to Reset the Baseline

If several seam controls only move, lengthen, or multiply the disturbed region,
stop changing seam values. Reconfirm the physical nozzle, selected tool,
resolved line widths, layer height, PA, and final G-code. A false nozzle or tool
baseline can make scarf and stagger experiments look active without making any
of their numerical results valid.

Use aligned seams during diagnosis. Staggering can distribute one transition
error into several wall regions and make cause and effect harder to read. A
scarf can likewise spread an incorrect pressure or geometry transition instead
of curing it.

The photographed [FibreSeek seam reset](20-profile-integrity-and-experimental-resets.md#worked-fibreseek-seam-reset)
shows this pattern: a broad disturbed region survived many cosmetic controls,
then collapsed to one narrow seam when the actual 0.4 mm nozzle and matching
process geometry were restored.

## Scarf Seams

A scarf seam spreads a layer transition over a distance instead of placing the
entire start/stop event at one point. It can reduce a vertical ridge but adds
variables such as scarf length, start height, conditional use, wall selection,
and gap behavior.

Tune scarf settings only after ordinary pressure and flow are stable. A scarf
can spread an incorrect transition without correcting its cause.

Tinman on OrcaSlicer 2.5.1 includes the scarf tiny-segment and ramp
corrections that avoid planner speed dips, and OrcaSlicer's seam-placement
modifiers. Re-slice an unchanged control before deciding whether earlier scarf
settings still help; a source-level fix is not proof of a better surface on
every machine. Placement and pressure quality are different variables: moving
a defect out of sight is not correcting it. See the
[upgrade chapter](21-slicer-upgrades-and-calibration-changes.md).

## A Seam Test That Works

![A five-shape seam and surface test in PCTG on a CORE One+ INDX: cylinder, square, triangle, L-shape and a flat block. Field photograph from the guide's tuning runs, 2026-11-21; cropped.](../assets/field-tests/indx-pctg-seam-test-shapes.jpg)

The field runs used small seam models rather than a full part: a cylinder, a
square, a triangle, an L-shape and a flat block, about 15 mm tall, with
**aligned** seams, a seam gap of about 10 %, no scarf, and the production
wall order. The different shapes give both long and short travels between
objects, so starts after both can be compared.

In Tinman (Preview 7 and later) the model is **Calibration > Tuning Guide
tests > Seams**: the five shapes, with support off on the objects. It changes
no preset, so set aligned seams, the seam gap and no scarf yourself, in the
process or as object settings, and check them in the G-code.

- **Find the seam in the G-code or preview, not in the photo.** The slicer
  chooses the corner; on one U1 test it put the seams on the sharp front
  corners and on the side of a pin facing the next object. Before reading
  seams in Preview, check that the legend shows **Seams**: since Tinman
  Preview 8 the legend keeps whatever was hidden in an earlier session
  (feature types, Travel, Retract, Wipe, Seams). Choosing Line Type in the
  colour list shows every feature type again; Seams has its own eye toggle.
- **Light it at a low angle, without flash.** Flash exaggerates ridges,
  especially on black or glossy plastic.
- **A clean seam test also checks retraction** on realistic travels, which a
  retraction tower may not ([Retraction Test](06-cooling-and-retraction.md#retraction-test)).
- **Filled materials may hide seams entirely.** On a PET-CF run, seam gaps of
  0, 15 and 30 % looked the same because the fibre texture was coarser
  than the difference; 15 % was kept and the test stopped there.

## Surface Artifact Map

| Surface evidence | First suspects |
| --- | --- |
| Repeating vertical line at one XY point | seam transition and placement |
| Bulge on every sharp corner | PA low, acceleration, wall order |
| Thin approach to corners | PA high or flow transition |
| Periodic vertical ripples after corners | ringing/input shaping/mechanics |
| Repeating fine vertical texture | VFA, motor/motion system, belt behavior |
| Random pits or bubbles | moisture, contamination, nozzle debris |
| Horizontal banding at regular Z spacing | Z motion, lead screw, temperature cycle |
| Bands only on some layers of a small, tapering or multi-colour part | outer-wall speed changing with layer time (minimum-layer-time slowdown); see [Bands that follow layer time](#bands-that-follow-layer-time) |
| Blobs or colour specks at one corner of a multi-colour part | the returning tool restarts at the seam ([Seams on Painted Multi-Colour Parts](#seams-on-painted-multi-colour-parts)) |
| Strings and colour specks only on multi-tool parts | tool-change moves and purges near the part ([Multimaterial tab](16-multimaterial-tab.md#tool-changers-with-a-nozzle-per-tool)); a single-tool retraction tower does not test these |
| Gloss changes at feature transitions | speed/flow/temperature/cooling change |
| Rough top only | top flow, support below top, top speed/width/pattern |
| Wall roughness only at high speed | MVS, temperature, extrusion-rate transition |

### Bands That Follow Layer Time

When a layer would print faster than the filament's minimum layer time, the
slicer slows that layer down so it can cool. By default every feature slows
by the same factor, outer wall included. On a small or tapering part, or a
multi-colour part whose layer time grows with the number of colours on the
layer, the outer-wall speed then changes from layer to layer. Pressure, flow
and motion texture all respond to speed, so the wall can show bands that
follow layer time rather than height.

**Field example** (CORE One+ INDX, 3D-Fuel PCTG, painted lettering,
2026-11-22/23). A 12 s minimum layer time slowed the outer wall to
68–106 mm/s on layers without lettering, inside the 40–100 mm/s band where
that printer's VFA sweep was textured, while lettered layers ran at 200 mm/s.
The band print and its limits are in
[BAND01](24-benchy-inspection-and-measurement.md#band01-production-part-band-ab);
the full case is in
[Motion Diagnostics](19-motion-diagnostics.md#minimum-layer-time-can-move-a-wall-into-the-textured-band).

**Check and fix, one change at a time:**

1. Colour the Preview by speed and look at the outer wall on the banded
   layers. If its speed changes there, the slowdown is the suspect.
2. After a [VFA sweep](19-motion-diagnostics.md#use-a-vfa-sweep-for-speed-dependent-texture),
   check that a slowed visible wall stays outside the textured band.
3. **Filament > Cooling > Don't slow down outer walls** keeps the outer
   wall's speed and slows the rest of the layer. The layer then gets less
   cooling time, so watch small features for curl or sag.
4. **Cooling slowdown logic** (Filament > Cooling, Advanced, new in Tinman
   Preview 8; active only with **Slow printing down for better layer
   cooling** on). The default, **Uniform cooling**, is the behaviour above.
   **Consistent surface** slows infill, inner walls and other features first;
   the outer wall and the first inner wall keep their speed unless the rest
   cannot make up the time at the minimum print speed. **Perimeter transition
   distance** (default 0, off) returns the last millimetres of a slowed layer
   to full speed before the next layer's walls start. In one Benchy slice, the
   outer-wall speed differed from an unslowed slice on 176 of 240 layers under
   Uniform cooling and on 67 under Consistent surface. No field run has printed
   it yet: test it as the one change on the part that banded.
5. If the band sits next to one layer that takes far longer than the rest, such
   as a bridge or a top surface, see [Max Layer Time Step](#max-layer-time-step).

### Max Layer Time Step

**What it is for.** A slow layer in a stack of fast ones is a thermal event of
its own: the layers below it get a long cool, and the layers above start on a
colder base. **Max layer time step** (`cooling_layer_time_step`; Filament >
Cooling, after the minimum print speed, Advanced; Tinman Preview 9, PR 136)
spreads that change over several layers. It is off by default (0).

**What it does.** It limits how much the layer time may change from one layer
to the next, in both directions. At 2, a 320 s layer gets neighbours of at
least 160 s, then 80 s, then 40 s. It gets there only by slowing the fast
layers down:

- it never slows a layer below the filament's minimum print speed, so a very
  small layer may not reach its target;
- it adds no pause and no lift, and works only with **Slow printing down for
  better layer cooling** on;
- the fan follows the longer times, as it does for the minimum layer time;
- a value under 1.1 counts as 1.1, and the effect reaches 5 layers each way at
  2 and 9 layers at 1.5;
- *any* long layer counts, large top and bottom surfaces included.

![Bar chart of layer times around one 320-second bridge layer. Without the setting its neighbours take 20 seconds. With Max layer time step at 2 they take 160, 80 and 40 seconds on each side, so the time halves at each step instead of falling at once. Original diagram, CC BY 4.0.](../assets/max-layer-time-step.png)

**What it costs.** On one VAL01 plate with a five-minute bridge layer, the
estimate went from 1 h 45 min to 1 h 51 min at 2 and to 1 h 59 min at 1.5. A
notice after slicing says how many layers were slowed and by how much.

**When to try it, and pass or fail.** Use it when a line or a gloss band sits at
a layer the long-layer warning names, on every object on the plate.

1. First check that nothing lifted there: a brim that does not touch the part
   can leave the same line
   ([the PC-PBT case](06-cooling-and-retraction.md#keep-bridge-evidence-separate-from-normal-cooling)).
2. Reprint the same G-code with only this setting at 2.
3. **Pass:** the line can't be felt with a fingernail and is no plainer than
   the rest of the wall under low-angle light, and overhangs and bridges in the
   slowed layers look no worse.
4. If the line is unchanged, turn the setting off again; try 1.5 only if 2
   made it clearly fainter.

**Limits.** The behaviour is checked in sliced G-code. No printer run in this
guide has graded it yet (December 2026).

## Top and Bottom Surfaces

Surface quality depends on more than flow:

- shell thickness;
- pattern and direction;
- top/bottom speed and acceleration;
- line width;
- overlap with perimeters;
- infill support;
- monotonic ordering;
- ironing, if used;
- lower-layer flatness.

Tune ironing last. It can hide top texture but introduces its own flow, spacing,
speed, heat, and edge behavior.

### Read repeated line-end defects as path evidence

When one edge of a top surface has a bead at nearly every line endpoint while
the center has adequate coverage, do not immediately lower global flow. Inspect
the sliced toolpath first:

1. Count the separate surface strokes and the non-extruding moves between them.
2. Compare those travel distances with the minimum retraction distance.
3. Check whether retraction and wipe are actually emitted in the G-code.
4. Compare line starts with line ends; a fat end and lean start indicates a
   pressure transition rather than too much material across the whole surface.

Short hops between adjacent lines often fall below the retraction threshold.
The nozzle then stops, moves, and restarts pressure repeatedly along the same
boundary. The resulting endpoint beads, hairs, or visible seam can survive an
otherwise correct flow ratio and pressure-advance value.

Change the path topology before disturbing a validated material profile. A
one-variable comparison between Monotonic Line and Monotonic is a useful test:
the former avoids perimeter overlap but can leave visible seams, while the
latter may trade those seams for more material interaction at the perimeter.
Judge both the boundary and the center. If pattern choice does not solve the
artifact, test retraction and wipe behavior separately. Do not combine a
pattern, flow, line-width, and pressure-advance change in one trial.

**Field example.** A PCTG seam test on a CORE One+ INDX left a row of beads
along every top-surface edge. The G-code showed why: the top used Monotonic
Line, whose lines are never joined, so each of the 152 strokes on one block
ended with a 0.53 mm travel to the next. Those hops were shorter than the
1.5 mm minimum travel for retraction, so none of them retracted or wiped.
The next print put the same objects side by side with **Strength > Top/bottom
shells > Top surface pattern** set to Monotonic on one copy only, as an
object-level change. Monotonic joined almost all of those hops into extruded
links. The comparison changes one variable, on the part, without touching the
filament profile. If it does not settle the defect, the next single-variable
tests are a shorter minimum travel for retraction, or a lower top-surface speed
or acceleration.

**In Tinman.** Since Preview 7 this comparison is **Calibration > Tuning Guide
tests > Top surface A/B**: two rows of three shapes, row A with the top surface
pattern set to Monotonic Line and row B to Monotonic, as object settings.
Everything else comes from the selected presets, unchanged. Run it after a seam
test shows a row of beads along top-surface edges. Read it the way the field
example did: keep the pattern with fewer edge beads and an equally closed
centre, and if both rows bead, move to the next single-variable test above: the
[top surface speed test](#top-surface-speed-test) is one of them.
That rule comes from one field run; it is a decision rule, not yet a validated
pass mark.

### Top Surface Speed Test

**Why it can work.** Pushing plastic out faster takes more pressure in the
nozzle. At the end of a line that pressure has to go somewhere, and what is
left over leaves the nozzle as a bead. A slower line needs less pressure, so
less is left over at each end. The cost is print time on every top surface.

**When to run it.** Run it after **Top surface A/B** when both rows bead, or
when the process already uses the better pattern and the edges still bead. Don't
run it for an open centre, which points to flow, or for a top that follows the
infill below it, which points to shells and infill support.

**In Tinman.** In builds after Preview 10 this is **Calibration > Tuning Guide
tests > Top surface speed**. It prints the two rows of the A/B test with your
process's own pattern:

| Row | Top surface speed |
| --- | --- |
| A, at the back | your process's speed |
| B, at the front | half of it |

The speeds are object settings and part of the object names, for example
"Top B - 30 mm/s". If the filament's maximum volumetric speed already holds your
top surfaces below the speed you set, both rows start from that lower speed.
Otherwise half of the setting could print no slower than all of it. In another
slicer, load the shapes twice and set the top surface speed on one copy.

**Before printing,** look at the last layer in the preview, colored by speed. The
two rows must differ. A minimum layer time that slows the whole layer can bring
them together; on such a filament the result says nothing about speed.

**Read it** in low side light, edges first, then centres:

| What you see | What to do |
| --- | --- |
| B has fewer edge beads and an equally closed centre | Save B's speed in the process, and check it on the next real part |
| B has fewer edge beads but a worse centre | Print again with a speed halfway between them |
| Both rows bead alike | Speed is not the cause. Keep your speed, also if B's centre is the worse one; test the minimum travel for retraction, then the top surface acceleration |
| Both rows are clean | Keep your speed: the slower one only costs time |

**Field example: speed ruled out.** CORE One+ INDX, 0.6 mm nozzle, ABS, 0.24 mm
layers, both rows Monotonic, 60 against 30 mm/s, set up by hand, 2026-12-30.
Graded from photos: both rows had loops along the top edges, so the process kept
60 mm/s, and a change that would have cost time on every top surface was not made.

The square printed at 30 mm/s also had open lines in its centre. That looked like
a cost of the slower speed, but the front square had them again on the next
plate, at 60 mm/s, while the back square was closed both times. So speed is not
the likely cause, and the real one is not known. That next plate compared a
**Top/bottom infill-wall overlap** of 25 % with 10 %: the loops stayed in both
rows, and 10 % left a row of small holes along the walls, so 25 % was kept.

**Before you blame the setting for a fault on one shape only,** swap the two rows
on the bed and print again. If the fault stays at the front, it belongs to the
place or the printing order, not to the setting.

**Limits.** This is a decision rule, not a validated pass mark. No print has yet
shown a slower top surface curing beads, so the first two rows of the table rest
on the reasoning above.

## Judge in Appropriate Light

Glossy and dark polymers exaggerate small ridges under flash. Use diffuse and
glancing light, touch the surface, and compare a control. Decide whether the
surface fails the intended use, not whether one photograph can reveal a line.

Subtle defects can also be missed. On the INDX lettering prints
(2026-11-25/26), one grade called a face "even, no gloss bands"; a later grade
found faint streaks in the same photo after enlarging it and raising its
contrast, and corrected the record. When prints are compared, photograph them
from the same side, at the same angle and in the same light, and compare
enlarged, contrast-raised copies side by side.

If the evidence changes with direction or steady wall speed, continue with
[Motion Diagnostics](19-motion-diagnostics.md). Otherwise finish with
[Validation and Profile Release](09-validation.md).
