# Foundations: Establish a Trustworthy Baseline

> **At a glance**
> - **Decide:** whether the printer is ready for filament tuning; when a part
>   comes off, whether it lost adhesion or was knocked loose
> - **Test:** a measured first layer (caliper the base), a full-bed first layer
>   after any bed change, and one baseline print; all three are on
>   **Calibration > Tuning Guide tests** in Tinman
> - **Keep:** a first layer that repeats, and a record of the machine baseline

Filament calibration cannot compensate for a loose printer, a partially
blocked nozzle, an unstable bed, or an incorrect tool offset. Prove the machine
first.

## Hardware Checklist

Inspect and record:

- nozzle diameter, material, installation, contamination, and wear;
- hotend assembly, heater, temperature sensor, and fan operation;
- extruder gear cleanliness, tension, alignment, and filament path drag;
- belts, pulleys, fasteners, rails, wheels, bearings, and lubrication;
- build plate type, flatness, attachment, cleanliness, and damage;
- part-cooling duct position and fan response, and that the air leaves only
  at the nozzle: run the part fan at 100 % with the toolhead cover on and feel
  for air escaping elsewhere;
- printed toolhead parts (covers, ducts, fins): their clearance to the heater
  block and sock, and whether their material can take that heat;
- chamber sensors, doors, lids, and exhaust behavior;
- spool path, reverse Bowden tube, buffer, or material changer resistance.

Filled or abrasive materials can enlarge a soft nozzle. A worn nozzle changes
line geometry and may make a formerly valid profile appear over-extruded.

The cooling items matter more than they look. On one K2 Plus (0.6 mm nozzle,
3D-Fuel PCTG, 2026-11-27 to 11-29), a toolhead cover that leaked part-fan air
gave one 40 mm bridge 1.16 mm of sag; with the leak taped, the identical
G-code gave 0.49 mm (see
[Check the Cooling Hardware First](06-cooling-and-retraction.md#check-the-cooling-hardware-first)).
On the same printer, the fins of a printed ABS cover softened beside the
heater sock and dropped blobs on a long fan-off print (see
[If a Check Fails](#if-a-check-fails)). After any change to the duct, cover or
hotend, reprint the last graded file unchanged before you change a setting.

## Firmware and Motion Checklist

Confirm:

- X, Y, Z, and extruder motion calibration are mechanically correct;
- homing and endstop behavior are repeatable;
- bed tramming and mesh probing are valid at the intended temperature;
- the expected mesh and tool offsets are actually loaded;
- input shaping or resonance compensation is appropriate for the machine;
- acceleration and speed limits do not cause skipped steps;
- thermal protection is enabled and temperature control is stable.

Extruder rotation distance or E-steps is a machine relationship between motor
motion and commanded filament feed. Establish it with the extruder operating in
the manufacturer's supported manner. Do not retune it for every spool.

## First Layer

The first layer must be repeatable before material tuning:

- adjacent lines touch without deep ridges;
- the line adheres through corners and direction changes;
- the nozzle does not scrape the plate;
- the bottom is not so compressed that it creates a large elephant foot;
- the plate reaches a stable temperature before probing and printing.

Do not judge global flow from a first layer. First-layer height, Z offset, bed
texture, and initial-layer flow deliberately change its appearance.

### Measure the First Layer, Not Only Look at It

Slice a simple flat part with a known base thickness, for example a 0.8 mm
solid base, print it, and measure the base with calipers. It should match the
sliced thickness within a few hundredths of a millimetre.

In Tinman (Preview 7 and later), **Calibration > Tuning Guide tests > First
layer** loads five 40 × 40 × 0.8 mm squares: one at the bed centre and one
20 mm in from each corner (the centre square only, on a bed under 170 mm). It
changes no preset and sets support off on the squares. Measure all five: each
should match the sliced 0.8 mm, and a difference between corners is a tramming
or mesh question for the [Full-Bed First Layer Test](#full-bed-first-layer-test).

A K2 Plus cooling model's base measured 0.71 mm against 0.72 mm sliced once
the Z offset was right; earlier, a retraction tower's base measured 0.69 mm
against 0.40 mm sliced, and the first layer had almost no squish.

The cause there was mechanical: the K2 Plus's stock spring-mounted bed moved
down about 0.23–0.25 mm under the nozzle's load, so the probe's zero was
right for a bed at rest and wrong for a bed being printed on. A printer-side
offset of −0.25 mm fixed it. Machines differ; the caliper check finds the
problem whatever its cause.

## Repeatable Is Not the Same as Correct

Probing can be perfectly repeatable and still wrong. On a Qidi Plus4, contact
probing read the same height every time, within 0.005 mm, yet the first
layer printed far too thick. Plastic left on the nozzle tip after the purge was
touching the bed first, so every touch set zero 0.3–0.4 mm too high, with
excellent repeatability. First-layer coupons sliced at 0.30 mm measured
0.45–0.66 mm. Every temperature, PA and flow test printed on that foundation
had to be marked invalid.

What fixed it:

- cleaning the nozzle tip after the purge, with the nozzle cooling, before the
  probe touches the bed;
- a gate in the start G-code that compares the probe with a known-good
  reference and stops the print if it is outside a window;
- the caliper check above, on every new setup.

Related traps from the same runs:

- **Changing the build plate** changes what a proximity probe sees. After a
  plate change, the probe's model or offset must be recalibrated. On the Qidi,
  the gate read +0.45 mm on a new plate until it was.
- **A cold recalibration can replace a hot one.** Loading filament on an
  unhomed printer triggered a homing run that saved a new probe model at room
  temperature over the hot one. The next prints failed the gate until the
  saved model was reloaded.
- **Large Z searches first.** When a first layer is clearly wrong, try steps of
  0.05–0.10 mm before fine 0.01 mm changes; the Qidi error was ten times
  larger than the first searches.
- **A flow ratio outside about 0.90–1.05** is a warning sign that the first
  layer or Z offset is wrong, not a flow result. See
  [Flow Ratio](05-flow-ratio.md#a-sanity-bound).

### Read a Probe Gate Across Attempts

A probe gate that stops the print tells you something is wrong, not what. The
pattern of its readings over several attempts does. These are the patterns one
Qidi Plus4 showed between 2026-11-21 and 2026-12-23. Its start macro compares a
contact touch with the proximity reading and allows −0.150 to +0.010 mm;
between attempts it wipes the nozzle hot and again at 150 °C, then re-homes.

| Pattern across attempts | Readings (mm) | Likely cause | What cleared it |
| --- | --- | --- | --- |
| Rising with each attempt, filament loaded | +0.017, +0.023, +0.032 | material on the nozzle tip | cleaning the tip before the resend |
| Erratic, all on one side | +0.219, +0.027, +0.081 | material on the tip | cleaning the tip; the next start read −0.000 |
| Steady, three times, toolhead empty | +0.060, +0.067, +0.068 | a filament load from the printer's screen had homed the printer cold and replaced the hot probe model | restoring the saved hot model; the next start read −0.004 |
| Steady, contact repeatable within 0.004 | −0.17 to −0.18 | a new carbon-fibre plate, fitted that morning | recalibrating the probe on that plate (a new probe was fitted in the same change) |
| Nozzle-touch mesh points spread wider than the sample tolerance | −0.021 to −0.048 | residue on the tip | cleaning the tip |
| Steady and far off, right after a new probe model was made | −0.714, −0.726, −0.700 | the model was made with the probe cooler (about 51–58 °C) than at print start (65–70 °C) | not proven by one change; make the model at print-start heat |
| Touch samples only just too far apart, tip clean | spread 0.013 to 0.016 against a limit of 0.012 | the limit is as tight as the probe's own scatter | a limit of 0.020, with the owner's approval |

**Inference (medium confidence, one printer).** Readings that rise or scatter
point to material on the tip; a steady offset that survives wipes and re-homes
points to the probe's saved model or to the plate. One steady offset (−0.19)
had no recorded cause and passed on a later attempt, so not every case is
explained. A gate pass that drifts from the printer's usual range (−0.021,
against a clean range of −0.004 to +0.008) is worth recording before it fails.

**Three things that ended starts on that printer without any fault in the
print** (2026-12-16 to 12-23):

- *The mesh was as big as the object's outline, not the object.* An adaptive mesh
  is sized from the outline the slicer writes. Tinman's PA Pattern used to
  declare almost the whole bed, so a 13-minute pattern got a full-bed touch scan
  of 81 points, and three of its starts failed in that scan or because of that
  outline. Builds after
  Preview 9 write the real outline: 20 points (PR 160).
- *A harmless notice cancelled the job.* That printer's screen treats any line
  starting with `!!` as fatal and cancels. If a job stops with no real error,
  read the log for the last `!!` line and what printed it.
- *A touch limit with no margin.* Record the spread of several good starts, and
  set the limit clearly above it. A limit inside the normal scatter fails at
  random, and wiping the nozzle again seems to help only by luck. Never loosen a
  gate to get past a reading you can't explain.

The table applies to printers that gate a contact probe against a proximity
reading (Beacon-type probes). The method, judging the pattern rather than one
reading, applies to any probe gate.

### A Second Nozzle Has Its Own Height

On many printers with two nozzles, only one of them touches the bed to set
zero. The other relies on a stored height difference, so the usual check before
a print can pass while the second nozzle is too low.

Run the printer's nozzle-offset calibration:

- after changing or removing either nozzle or hot end;
- after a nozzle strikes the bed or a part;
- when one nozzle's first layer is wrong and the other's is right.

Compare the date of the last calibration with the date of the last hot-end work
before you send a job. Then watch the first layer.

*Observed (FibreSeeker 3, 2026-12-25):* a print sent after hot-end work, on a
two-day-old offset, scratched the plate in the outline of the model. The next
offset calibration failed on that nozzle, which was then found broken. With a
new nozzle, the stored difference went from 0.185 to 0.370 mm, and repeat
touches agreed within 0.01 mm. What broke the nozzle, and when, is not known.

## Build-Plate Preparation and Adhesion

Treat plate preparation as a controlled tuning input. A calibration tower that
releases from the plate is not valid evidence for temperature, maximum flow,
pressure advance, or flow ratio above the release point.

Record the exact plate, cleaning method, adhesive and application state, bed
temperature, first-layer controls, and brim with every calibration. If the
part moves, stop. Find out how it came off first
([Lost Adhesion or Knocked Loose?](#lost-adhesion-or-knocked-loose)), then
correct that cause before changing unrelated filament settings.

### Tinman field result: R3Men carbon-fiber plate

On the R3Men carbon-fiber build plate used in the Tinman fleet, Vision Miner
Nano Polymer is the only bed adhesive we have found to work consistently. This
is a field result for the tested plates, materials, and procedures, not a
universal compatibility claim.

The photographed K2 Plus pressure-advance test below used dry 3D-Fuel PCTG, a
0.6 mm nozzle, an 85 °C bed, and the same hash-verified G-code in every run.
Three attempts released by PA 0.018, including one after the Beacon cover was
secured and the plate had been cleaned. The failed third attempt formed the
filament nest shown here.

![K2 Plus PA tower detached from an R3Men carbon-fiber plate at PA 0.018 during the third controlled attempt. The Beacon cover had been secured and the plate cleaned, but the small-footprint specimen released. Printer camera frame from the guide's tuning runs, 2026.](../assets/field-tests/r3men-pctg-pa018-adhesion-failure.jpg)

For the fourth attempt, the operator thoroughly washed the plate with warm
water and dish soap, rinsed and dried it, then applied a fresh coat of Vision
Miner Nano Polymer. The printer, material, profile, 5 mm outer-only zero-gap
brim, and PA 0.016–0.048 schedule were unchanged. The tower remained attached
through PA 0.048 and completed normally.

![The unchanged K2 Plus PCTG PA tower completed and remained attached after a thorough warm soap-and-water wash and fresh Vision Miner Nano Polymer application. Printer camera frame from the guide's tuning runs, 2026.](../assets/field-tests/r3men-pctg-nano-polymer-completion.jpg)

The lesson is not that adhesive can compensate for a dirty plate. Adhesive
presence alone did not make the earlier attempts reliable. The repeatable
procedure is:

1. Let the plate reach a safe handling temperature and remove all failed-print
   residue.
2. Wash thoroughly with warm water and residue-free dish soap, rinse well, and
   dry with a clean lint-free material. Do not touch the print area afterward.
3. Apply a fresh, even Nano Polymer coating according to its product
   instructions.
4. For a small-contact calibration object, use a 5 mm outer-only, zero-gap
   brim and verify the emitted brim actually joins the model. With
   elephant-foot compensation on, a zero gap still leaves a gap about as wide
   as the compensation, because layer 1 is shrunk and the brim is not; check
   layer 1 with the [brim contact check](17-others-tab.md#brim01-layer-1-brim-contact-check).
5. Keep the preparation identical for confirmation and production prints, and
   log any change as an experimental variable.

Camera evidence can prove retention and completion. It cannot by itself grade
fine PA faces, surface finish, or layer strength; inspect the cooled part
physically before promoting a profile value.

### Lost Adhesion or Knocked Loose?

A part on the floor of the printer does not prove an adhesion failure. The
nozzle can also knock a well-stuck part loose, when an edge curls up into its
path. The two need opposite fixes, so find out which happened before changing
anything.

| Sign | Lost adhesion (warping) | Knocked loose (nozzle strike) |
| --- | --- | --- |
| How it starts | corners or edges lift first, over several layers | the whole part moves at once |
| Where in the print | any height, often early, worst on long flat bases | at the height where an overhang or bridge begins |
| The brim | lifts with the part; or the part lifts off a brim that stays down, because the two never touched | part and brim come off together, first layer intact |
| Edges at the release height | base corners curled up; no strike marks | curled up, scraped or ploughed |

Watch or film the layer where it releases; the camera evidence above is
enough for this question. If a curled overhang meets the nozzle, fix overhang
and bridge cooling first
([Fan-Off Materials Still Need Overhang Cooling](06-cooling-and-retraction.md#fan-off-materials-still-need-overhang-cooling)),
even for materials whose maker says to print with the fan off, and leave bed
and chamber heat alone. If the part lifted off a brim that stayed down, check
that they touched ([brim contact check](17-others-tab.md#brim01-layer-1-brim-contact-check)).

![Clear PMMA Benchy on a CORE One L+ with an overhang and bridge fan of 40 % and the part fan otherwise off: the bow tip has curled up into the nozzle's path. The attempt before this one, with no overhang fan, was levered off the plate by this strike with its first layer intact, which looked like an adhesion failure. Field photograph from the guide's tuning runs, 2026-11-21; cropped and labeled.](../assets/field-tests/prusa-core-one-lplus-pmma-benchy-nozzle-strike.jpg)

**Field example: PMMA on a CORE One L+.** Push Plastic PMMA (clear), 0.4 mm
hardened nozzle, High Temp plate with Nano Polymer, 0.20 mm layers, spool
dried and fed from a 65 °C dry box; 2026-11-21. The PMMA data sheets the run
consulted give part fan 0 %. A temperature tower came off twice, the second
time on fresh adhesive. Benchy attempts then changed one thing each:

1. a 30 mm outer-only brim: the brim stayed down and the hull lifted (the brim
   had never touched the hull; see the brim check);
2. part fan off;
3. bed 120 °C, the maker's top value and the bed's firmware limit: the part
   lifted at about 6 mm, where the first deck bridges start;
4. chamber 60 °C, the firmware limit;
5. the brim fused to the hull (gap 0, elephant-foot compensation 0): it still
   failed. The operator watched this one: the nozzle struck the uncooled bow
   overhang, which had curled up, and levered part and brim off together. The
   first layer was intact.

The next attempt added an overhang and bridge fan of 40 %, with the part fan
still off elsewhere, and completed: the first complete PMMA print after seven
releases.

**Inference.** High confidence that the last release was a collision with a
curled overhang, not an adhesion failure: it was seen directly. Raising bed and
chamber heat to their limits treated the wrong cause. Medium confidence that
the makers' fan-off advice is about walls and warping, not overhangs. Not
settled: bed 120 °C and chamber 60 °C stayed in the final profile and were never
reverted, so whether this PMMA needs them is untested. One printer, one
material.

## Full-Bed First Layer Test

A full-bed first layer is one single-layer sheet covering about 95 % of the
printable area. Small first-layer coupons only show the part of the bed they
sit on. The full-bed sheet shows the whole plate at once: tramming, the
probe's offset, the mesh, plate cleanliness and bed temperature, from corner
to corner.

### When and Why to Run It

Run it:

- after any change under the nozzle: a new bed or build plate, a different
  plate type, re-tramming, or new leveling hardware;
- after a probe, Z offset or mesh change, or a firmware update that touches
  probing;
- when parts lose adhesion or show a different first layer in one region of
  the bed but not others;
- before filament tuning on a printer whose bed has changed. Calibration
  coupons are small and usually sit near the center, so they can pass while
  the corners are wrong.

It is a bed test, not a filament test. Print it with a filament the printer
already prints well, and keep its first-layer settings unchanged. Do not use it
to set flow ratio: first-layer height, Z offset and initial-layer flow change
how the sheet looks (see [First Layer](#first-layer)).

It costs one layer: on a 270 × 270 mm bed, about 30 minutes and 18 g at
0.20 mm.

### The Model

- **In Tinman:** **Calibration > Tuning Guide tests > Full-bed first layer**.
  It sizes the sheet from the selected printer and process: one first layer
  thick, 95 % of the printable area, no brim, 1 mm from the back and right
  edges, with the spare room at the front and left where start G-code usually
  primes. It leaves room for a skirt when the process has one, and it keeps
  out of any excluded bed area.
- **In any slicer:** add a cube, set its height to the process's first-layer
  height, and scale each side to the bed's side × √0.95 (about 0.975).
  Turn the brim off. Move the sheet clear of the start G-code's purge or prime
  line; read the start G-code to find where that line runs. Bambu Lab's wiki
  describes the same method with a 0.2 mm cube scaled to the bed.

Prepare the plate exactly as for production (see
[Build-Plate Preparation](#build-plate-preparation-and-adhesion)), heat-soak
as usual, and let the printer mesh at printing temperature.

### Pass Marks

Watch the first few minutes, then judge the finished sheet on the bed before
it cools and starts to release.

| # | Check | Pass if |
| --- | --- | --- |
| A | Coverage | the sheet is complete to all four corners and edges, with no bare patches |
| B | Even squish | lines look the same at the four corners, the edge midpoints and the center: touching, with no gaps (too high) and no ridges, ploughing or thin see-through film (too low) |
| C | Adhesion | no line lifts, curls or is dragged by the nozzle anywhere during the print |
| D | Release | once cool, the sheet comes off in one piece, and its underside carries the plate's texture or gloss evenly across the whole sheet |
| E | Thickness (recommended) | caliper five points, the four corners about 20 mm in and the center: every reading within ±0.04 mm of the sliced first-layer height |

The ±0.04 mm limit in E is a starting value for a 0.4 mm nozzle and a
0.20 mm first layer, about twice the probe repeatability seen in the field run
below. It has not been validated across printers. If your setup needs another
limit, write it and the reason in the experiment log before printing.

On a cooled sheet, bands of a different shade can appear along the edges as
the sheet starts to lift off the plate. Do not read those as squish
differences; judge squish from the line shape, or before the sheet cools.

### If a Check Fails

Change one thing at a time and print the sheet again.

| What you see | Likely cause | Go back to |
| --- | --- | --- |
| Lines lift or drag in one area; the rest is fused and even | contamination on the plate, often skin oil from handling during leveling | wash the plate ([Build-Plate Preparation](#build-plate-preparation-and-adhesion)) and rerun with nothing else changed, before touching Z |
| Gaps between lines everywhere | nozzle too high | Z offset: steps of 0.05 mm first, then 0.01 mm |
| Ridges, ploughing or a see-through film everywhere | nozzle too low | Z offset, as above |
| Gaps in one region and ridges in another | tramming or mesh | re-tram; check that the mesh is made at printing temperature and covers the sheet; see [Repeatable Is Not the Same as Correct](#repeatable-is-not-the-same-as-correct) |
| Only the corners or edges lift | bed temperature, drafts, or a mesh that stops short of the edges | the filament's bed temperature, the enclosure, and the mesh limits |
| Repeated thin or missing streaks along the print direction | partial clog, dirty nozzle or a feed problem | the [Hardware Checklist](#hardware-checklist) |
| Blobs or curls dropped on the sheet | material gathering on the nozzle; a printed toolhead part softening near the heater block during the long fan-off layer | the nozzle, sock and printed toolhead parts ([Hardware Checklist](#hardware-checklist)), before Z or flow |

The sheet is a long print with the part fan off: on a 0.6 mm K2 Plus it took
about two hours. On that printer (3D-Fuel PCTG, 2026-12-02/03) the fins of a
printed ABS toolhead cover, 0.45 mm from the heater sock, softened during the
sheet, caught ooze and dropped blobs on it. Clipping the fins reduced the
blobs but did not remove them all, so they were not the only source. The first
layer itself passed.

### Field Result: Snapmaker U1 After a Bed Change

This is setup-specific evidence, not a general recommendation.

**Setup:** a Snapmaker U1 (Klipper-based firmware) fitted with an R3Men 7 mm
graphite heated bed and the stock magnetic textured PEI sheet. The four
leveling screws were trammed to within 0.027 mm of each other at 80 °C. The
mesh then had a 0.163 mm range: a gentle dome, with the center about 0.20 mm
above the lowest edge points. 0.4 mm nozzle, dry 3D-Fuel Pro PCTG. First layer
0.20 mm, 0.44 mm line width, nozzle 255 °C, 105 mm/s fill, 30 mm/s outer
lines, 720 mm/s² first-layer acceleration, no skirt or brim. The sheet was
264 × 263 mm (95.2 % of the 270 × 270 mm bed), placed 3.5 mm clear of the start
G-code's prime line.

**Observations:**

1. Run 1, bed 80 °C. For about 5 minutes the sheet was fused and glossy. Then
   lines near the right edge lifted and were dragged into strings, leaving
   bare patches. The operator stopped it.
2. The plate was washed. A second run was stopped during heat-up, before it
   printed anything, to raise the bed to the 85 °C the operator uses for this
   PCTG.
3. Run 3, bed 85 °C, otherwise the same. The sheet completed. All four corners
   and the center looked alike: fused, with no gaps or ridges. Once cool, it
   peeled off in one piece, and the underside carried the textured plate's
   pattern evenly, with one small speck of debris. Edge bands of a different
   shade appeared as it cooled and began to release.

**Inference:** run 1's failure was most likely oil on the plate from handling
during leveling: it was local, and the lines around it were well fused. Two
things changed between runs 1 and 3, the washing and the 5 °C hotter bed, so
these runs alone cannot say which one fixed it. Thickness (check E) was not
measured.

## Temperature Stability and Heat Soak

High-temperature materials and large enclosed printers can change as the frame,
bed, chamber, and toolhead warm. Use the same heat-soak procedure for calibration
and production. Record either the soak time or the condition that starts the
print, such as chamber temperature and bed stability.

Read the start G-code for that condition. Some printers start printing at a
chamber *minimum* below the target and keep heating during the first layers:
the CORE One+ INDX profiles wait for 40 °C, then set 55 °C. The lowest
bands of a temperature tower then print in a cooler chamber than the upper
ones, which is a second variable in the tower
([Run the Tower in Tinman](02-conditioning-and-temperature.md#run-the-tower-in-tinman)).
For tuning prints, record both numbers, or raise the start condition to the
target.

The slicer's time estimate leaves the start sequence out. On one Qidi Plus4,
the start macro (chamber heat, a 10-minute soak, homing and probing) took about
30 minutes in all, of which the printer's own print clock showed about 10
(2026-11-29 to 12-01). Record that time separately, so a long estimate error is
not read as a speed problem.

## Slicer Baseline

Create or duplicate a known working printer profile. Record:

- slicer name and exact version;
- firmware flavor and machine limits;
- tool and nozzle assignment;
- layer height and line widths;
- speed and acceleration by feature;
- wall generator and wall order;
- seam strategy;
- top/bottom layers and surface pattern;
- cooling and minimum-layer-time behavior;
- any start G-code that changes mesh, offsets, PA, flow, or temperature.

Calibration generators can leave temporary overrides in a project. Start a
fresh project after using them and verify the resulting G-code.

### Nozzle and profile identity gate

Do not infer nozzle diameter from the profile name. Verify the installed tool,
the printer definition, process line widths, and emitted G-code as separate
pieces of evidence. If they disagree, stop tuning and follow [Profile Integrity
and Experimental Resets](20-profile-integrity-and-experimental-resets.md).

A wrong nozzle assumption can make PA, seam, retraction, line-width, and flow
experiments appear internally consistent while every accepted number belongs
to a setup that does not physically exist.

### Read a Stock Profile Before Its First Print

A profile supplied by the printer or slicer maker is a starting point. It may
favor speed, and it may have been written for another brand of the same
polymer. Before the first print, slice the 3DBenchy, look at the preview by
speed, fan and layer time, and check these six things against the filament
maker's data sheet:

| Check | Where | Pause and decide if |
| --- | --- | --- |
| Nozzle and bed temperature | Filament settings, then the exported G-code | either is outside the filament maker's range |
| Outer-wall speed | Preview, by speed | it is far above the speed of a boat that printed well in a similar material |
| Shortest layer time | Preview, by layer time: chimney and cabin | small layers take only a few seconds |
| Part fan | Preview, by fan speed | it differs from the data sheet and you can't say why |
| Volumetric flow | Preview, by flow | the peak is above any value tested on this printer and filament |
| Drying | Your own record | the spool has not had the maker's time and temperature |

Correct a temperature outside the maker's range before you print. Write the
others down: they are your first suspects if the boat is poor. Save your
changes under a new name and keep the stock profile as it was.

**Field example, 2026-12-25.** A stock PET-CF profile for a FibreSeeker 3 set
310 °C, for a filament whose maker gives 270–300 °C. The G-code asked for outer
walls of up to 500 mm/s; modelled with the printer's acceleration limits, the
lower hull ran at about 190 mm/s. The chimney's layers took about 5 s, and the
fan was off for the whole hull. The spool had been dried for 4 h at 65 °C, where
the maker asks for 10 h at 100 °C. The boat finished without an error and failed on
its surfaces
([the photographs](24-benchy-inspection-and-measurement.md#photographed-comparison-webbed-openings)).
No setting has been tested on its own yet, so the example shows what to check,
not which one was at fault.

## Filament Identity

Give each profile a precise identity:

```text
Manufacturer / product / material / color / diameter / lot / date opened
```

Colorants and additives can change flow, temperature, and cooling behavior.
Treat a different color or lot as unverified until a short confirmation print
passes. If you do not track lot numbers, treat every new spool that way.

Add the filament's condition to its identity: when and how it was dried, the
dry box's humidity, and whether the spool changed color partway through (some
do). See [Conditioning and Temperature](02-conditioning-and-temperature.md#treat-every-new-roll-and-colour-as-unverified).

## Baseline Acceptance Print

Before advanced tuning, print a simple artifact that includes:

- a broad wall;
- a top surface;
- a short bridge;
- an overhang;
- a seam or repeated corner;
- a known external dimension.

The purpose is not perfection. It confirms that the printer can complete a
controlled test and reveals obvious mechanical or thermal faults.

When you start tuning a new filament, make this baseline print a stock
3DBenchy at 100 % scale, without supports, and grade and measure it with the
[official-reference inspection checklist](24-benchy-inspection-and-measurement.md).
Completion alone does not pass the gate, and an invented numerical score is
not an official grading requirement. In Tinman (Preview 7 and later),
**Calibration > Tuning Guide tests > 3DBenchy** loads the stock model at 100 %
with support off on the object, and changes no preset.

If probing, homing, nozzle condition, or tool selection is not repeatable, log
that as a machine event and suspend filament tuning. Do not count failed starts
or hardware faults as material outcomes.

The guide's field runs logged many such events, none of which said anything
about the filament: probe connection drops, a probe that would not agree with
itself before the bed had soaked, a filament feeder's empty-print detection
pausing layer one, a Z-tilt check that diverged, a filament runout on a support
tool, a homing anomaly, and a wrong bed stop fitted after a tool-changer
upgrade. Record each one, fix it, and reprint the same file. Then compare.

Proceed to [Conditioning and Temperature](02-conditioning-and-temperature.md).
