# 3DBenchy: Official References and Evidence-Based Grading

> **At a glance**
> - **Decide:** whether a Benchy passes as a baseline print, or as the confirmation print after a release
> - **Test:** the official features and nominal dimensions, measured after cooling; to test a fix, print only the band with the defect: the boat up to it (Cut Benchy), or a band of a production part (BAND01)
> - **Keep:** a graded record of what passed and what did not, not a score

Source review: 2026-10-22. This chapter uses the original single-part
#3DBenchy by Creative Tools, designed by Daniel Noree. Official references:
[features](https://www.3dbenchy.com/features/),
[dimensions](https://www.3dbenchy.com/dimensions/), and
[generic print settings](https://www.3dbenchy.com/3d-print/).

## What Is Official, and What Is a Local Decision?

Those official pages describe inspection features, nominal geometry, and
generic settings. They do not specify a numerical score, letter grade, or
universal pass/fail dimensional tolerance. Do not invent an official score or
present this guide's acceptance thresholds as Creative Tools requirements.
Report each feature as observed acceptable, defective, or not assessed;
define application-specific limits before a comparison.

A completed boat is evidence of completion, not proof of calibration, strength,
or production qualification. Photos cannot establish dimensions or layer
strength. A Benchy also cannot replace multi-size dimensional or raw-motion
metrology.

## Benchmark Identity and Comparability

Use the original model at 100% scale without supports. The official generic
FFF example uses a 0.4 mm nozzle, 0.2 mm layers, 10% infill, extrusion speeds
up to 50 mm/s, and travel up to 150 mm/s. These are reference conditions, not
mandatory settings for every material or permission to exceed machine limits.

Record nozzle, layer geometry, infill, orientation, brim, material condition,
temperatures, cooling, layer-time slowdown, speed/MVS, and final G-code hash.
A 0.6 mm nozzle or different layer height remains useful for diagnosis, but
must not be called a like-for-like reproduction of that reference setup.
Keep conditions matched when comparing boats. Speed-contest rules are a
separate protocol, not a substitute for quality inspection.

Two more things belong in the record:

- **Elephant-foot compensation:** its amount and how many layers it covers.
  It changes the bottom lettering (see below).
- **Whether the printer ran its own calibration before the job** (see
  [Printer-Side Calibration](25-running-tinman-calibrations.md#printer-side-calibration)).

**In Tinman.** **Calibration > Tuning Guide tests > 3DBenchy** (Preview 7 and
later) loads the stock Creative Tools model at 100 % in a new project, with
support off on the object. Everything else comes from your process,
including its brim: one boat from this entry printed with the process's 25 mm
brim inside and out (Qidi Plus4, 2026-11-26), while another run turned the
brim off as an object setting (K2 Plus, 2026-11-30). Record which.

## Official Feature Checks

![Inspection locations and evidence limits. Original schematic by Codex/OpenAI for the guide, CC BY 4.0; feature descriptions from the official 3DBenchy website. Not an official drawing or a passing-print reference.](../assets/benchy-inspection-map.png)

| Feature | Inspect on the fully cooled boat |
| --- | --- |
| Curved hull | Uneven texture, discontinuous tracks, and overhang distortion |
| Symmetry | Side-to-side skew or warp; confirm with aligned views/metrology |
| Deck, cargo rim, chimney top | Flatness and parallelism to the base |
| Chimney | Concentric bore and outer cylinder; roundness and continuity |
| Cabin openings/interior | Bridge sag, loose strands, and overhang definition |
| Roof and gunwale | Shallow slopes reveal expected layer steps; distinguish these from holes or irregular deposition |
| Rear window, bow holes, rod holder | Opening fidelity, flanges, and obstruction |
| Stern lettering | Tiny-detail readability; separate nozzle-resolution limits from broad wall defects |
| Bottom lettering | First-layer compression and line joining; distinguish removal damage |

These checks paraphrase the official feature descriptions. Deep open bands,
missing perimeter segments, or a distorted chimney are not explained merely
by normal shallow-roof stair stepping.

**Field notes on two features.**

- **Bottom lettering and elephant-foot compensation.** Compensation pulls the
  first layers' outline inward, and so widens small cavities, such as the
  letters on the bottom. Spread over several layers, it can merge them even
  when the base is the right size. On a K2 Plus with 0.5 mm of compensation
  over 5 layers, chosen to remove a 5-layer flare on VAL01, the bottom
  lettering was illegible while the base showed no flare (3D-Fuel Pro PCTG,
  0.6 mm nozzle, 2026-11-30). Grade the lettering against the compensation in
  use, and record it as a trade-off rather than a first-layer fault. The same
  grade also named a first-layer flow ratio of 1.10 as a cause; that field was
  inactive, because its **Set other flow ratios** switch was off, and the
  G-code extruded layer 1 at 1.00. Read the G-code before you name a cause.
- **A curled bow that the nozzle ploughs.** On the curved hull, the lower bow
  flare (about 45–50° there) curled up, and the nozzle struck the curled edge
  on its next pass (K2 Plus, 3D-Fuel Pro PCTG, 0.6 mm nozzle, 2026-11-22). The
  G-code ran the 80 % overhang fan only while the hull's outer wall printed
  ([chapter 06](06-cooling-and-retraction.md#the-overhang-fan-runs-only-on-overhang-paths));
  for the other 20–40 s of each layer the part fan ran at 10–25 %. Holding
  the fan at 80 % for the whole layer removed the large curl on a cut boat
  (see [Cut Benchy](#cut-benchy-test-a-fix-on-the-defect-band-only)). On that
  printer the toolhead cover was also leaking air at the time and the nozzle
  had been damaged in a collision, so check the hardware before the filament.
  A boat that comes off the plate at the bow's height with its first layer
  intact may have been knocked off by the nozzle rather than lost its
  adhesion: on one PMMA run the owner watched the nozzle lever a boat and its
  brim off a curled bow (CORE One L+, 2026-11-21; see
  [Lost Adhesion or Knocked Loose?](01-foundations.md#lost-adhesion-or-knocked-loose)).

## Official Nominal Dimensions at 100% Scale

All linear values below are millimeters. They are nominal design values,
not tolerances. Use the official linked drawings to locate measurement faces.

![Overall envelope, roof faces and chimney measurement locations. Original schematic by Codex/OpenAI for the guide, CC BY 4.0, using official nominal dimensions. Schematic only: use instruments on the cooled specimen, not the illustration.](../assets/benchy-dimension-locator.png)

| Item | Nominal |
| --- | --- |
| Overall length / width / height | 60.00 / 31.00 / 48.00 |
| Roof front-to-rear faces | 23.00 |
| Chimney bore / top outside diameter / blind depth | 3.00 / 7.00 / 11.00 |
| Cargo rim height above base | 15.50 |
| Cargo outside / inside / depth | 12.00 × 10.81 / 8.00 × 7.00 / 9.00 |
| Bow hawsepipe bore / flange depth | 4.00 / 0.30 |
| Front rectangular window | 10.50 × 9.50 |
| Rear window bore / outside / flange depth | 9.00 / 12.00 / 0.30 |
| Stern sign and lettering relief | 0.10 |
| Bow overhang / roof slope, relative to horizontal | 40 degrees / 5.5 degrees |

Measure after full cooling with a zero-checked instrument. Record readings,
resolution, repeatability, signed error (measured minus nominal), and any
access or removal-damage limitation. Do not read dimensions from an
unscaled photograph, infer printed height from final G-code Z, or apply
shrinkage/axis compensation to hide unstable extrusion.

Two access traps from one measured boat (Qidi Plus4, Push Plastic ABS, 0.4 mm
nozzle, 2026-11-27), whose overall size came out within 0.06 mm:

- The cargo box's 10.81 mm outside length runs into the corner where the box
  meets the cabin wall, so caliper jaws may not seat. It read 0.25 mm small,
  against 0.16 mm small across the box. Record it as uncertain.
- Small vertical bores read small: the 3.00 mm chimney bore read 2.81 mm.
  That is a small-hole effect, not a reason to change the shrinkage (see
  [Dimensional Accuracy](07-dimensional-accuracy.md#holes-and-fits)).

## Reusable Grading Record

For each row, save: feature, photo/measurement, observation, local criterion,
result, uncertainty, and next diagnostic action. Separate:

- **Visual quality:** surface continuity, geometry, bridges, detail, and base.
- **Measured accuracy:** actual readings versus nominal, not guessed passes.
- **Mechanical performance:** separately controlled functional/instrumented
  evidence when required; appearance alone is insufficient.

For this guide's foundation gate, tolerate ordinary layer texture and finite
nozzle resolution, but do not accept obvious missing tracks or gross geometry
failure. Preserve the failed boat and inspect the exact emitted commands and
available telemetry at the affected heights. Stable reported temperature does
not prove stable melt delivery; an upstream diameter reading is not an
extrusion-volume measurement. Check conditioning and machine/deposition
repeatability before cosmetic tuning. Change one causal variable in the
smallest justified diagnostic, not several values to improve a score.

This is a triage route, not a new mandatory Benchy stage or a requirement for
a cosmetically perfect boat before temperature tuning. Use
[Foundations](01-foundations.md), the [diagnostic matrix](diagnostic-matrix.md),
and the earliest affected prerequisite. Later dimensional, surface, and
representative validation stages still require their own evidence.

The same grading serves the Benchy printed at the end of a run, on the newly
released profile: see the
[TUNED confirmation Benchy](09-validation.md#tuned-confirmation-benchy).

## Photographed Foundation Failure: Do Not Grade by Completion Alone

![Rejected foundation example: a completed Elegoo PET-CF Benchy with open-looking chimney bands and irregular cabin tracks. Photograph: the guide's maintainer, IMG_6231, 2026-10-22. Model: Daniel Noree / Creative Tools, 3DBenchy.com. This is a defect example, not an official reference print.](../assets/field-tests/pet-cf-benchy-foundation-bands.jpg)

The photographed boat completed on a Qidi Plus4 with a Micro Swiss CM2
0.6 mm nozzle, 0.24 mm body layers, 0.30 mm first layer, 275 °C nozzle,
100 °C bed, 50 °C chamber target, flow 1.00, PA 0 and a 3 mm3/s diagnostic
volumetric cap. These are recorded experimental conditions, not recommended
settings or an accepted tune. Other views of this specimen show hull and
opening irregularities as well.

The chimney's deep discontinuities and malformed rim are different from the
regular layer steps expected on the shallow roof. The local foundation result
is **defective**, not an official numerical grade. Dimensions, internal
bonding and load capacity remain **not assessed**. Neither this image nor a
stable reported nozzle temperature identifies moisture, a clog, or incorrect
flow as the cause. Consult the diagnostic matrix and audit the affected paths
before choosing a one-variable comparison.

## Photographed Comparison: Webbed Openings

![Two rejected Benchys. Top: carbon-filled PET at 310 °C, with whiskers across the round window and doors and a frayed hull edge. Bottom: PCTG at 280 °C, with strings across the same openings, a pebbled hull and a collapsed chimney. Photographs: the guide's maintainer, 2026-12-25 and 2026-10-08. Model: Daniel Noree / Creative Tools, 3DBenchy.com.](../assets/field-tests/webbed-openings-pet-cf-and-pctg.jpg)

Both boats finished, and both fail the foundation check. They share two signs:
strings across nearly every opening, and a rough hull.

| | PET-CF boat | PCTG boat |
| --- | --- | --- |
| Printer and nozzle | FibreSeeker 3, 0.4 mm | K2 Plus, 0.6 mm |
| Filament | Polymaker Fiberon PET-CF17, dried only 4 h at 65 °C; the maker asks for 10 h at 100 °C | 3D-Fuel Pro PCTG, new dry spool |
| Nozzle temperature | 310 °C; the maker gives 270–300 °C | 280 °C, carried over from another, undried spool |
| Speed | outer wall about 190 mm/s on the lower hull (modelled) | volumetric limit 58 mm³/s |
| What happened next | not retested yet | a 270–240 °C tower: webbing grew from 255 °C up; 245 °C chosen |

**What to do with a boat like this:**

1. Check that the nozzle temperature is inside the maker's range, and that it
   was found on this spool, not another one.
2. Confirm the drying. Moisture gives the same strings, so a boat alone can't
   tell heat from water.
3. Print a temperature tower and look for a trend. If every band strings alike,
   temperature is not the cause: go to
   [When Every Temperature Retains the Defect](02-conditioning-and-temperature.md#when-every-temperature-retains-the-defect).
4. Slow the outer wall to a speed that has printed well before.
5. Leave retraction until the temperature is chosen. Longer retraction can make
   strings worse
   ([SRT01](06-cooling-and-retraction.md#srt01-short-retraction-tower)).

**Limits.** On the PCTG boat, temperature and the volumetric limit were both
lowered afterwards, so the tower is the evidence for heat, not the later boats.
For the PET-CF boat, heat, speed and moisture are all still possible causes.

## Cut Benchy: Test a Fix on the Defect Band Only

**When and why.** A defect low on the boat, such as a curled bow flare, can be
tested in a fraction of the print time by printing the boat only up to just
above the defect. Every layer below the cut is the same as on the full boat,
so the band prints on the same geometry with the same heat history beneath
it, and the full boat that showed the defect is the control. Use it to try
one change against a Benchy defect before you print a whole boat, or VAL01,
again.

**The model and settings.** The project and slice of the boat that showed
the defect, with the model cut above the defect band and the lower part kept
where it was. Cut far enough above the band that the new top surface's solid
layers sit above it, not in it. Everything is held fixed except the one change
under test. On the field run the boat was cut at about 15 mm, and each print
took about 35 minutes.

**Procedure.**

1. Find the defect's height on the failed boat, and the matching layer in the
   preview.
2. In that boat's project, cut the model above the band with the **Cut**
   tool. Keep the lower part and don't move it.
3. Slice with no change, and check in the preview or the G-code that the
   layers below the cut match the full boat's.
4. Make one change. Slice, confirm the change in the G-code, and print.
5. Grade the band against the same band on the full boat: the same faces, the
   same light, and measured the same way the defect was found.
6. If the change works, confirm it on a full boat before you save it as a new
   revision. The cut proves the band, not the boat.

**Pass marks.** The defect that failed the full boat is gone, or clearly
smaller than on the full boat's band in matched photographs or readings, and
the band shows no new defect. A partial gain is a lead, not a pass.

**If it fails.** If the band doesn't change, the setting is not the lever. Go
back to the chapter that owns the defect (curling overhangs:
[Cooling](06-cooling-and-retraction.md#cooling-test-method); strings:
[Retraction](06-cooling-and-retraction.md#retraction-test)) rather than adding
a second change to the same cut.

**Evidence and limits.**

- *K2 Plus, 3D-Fuel Pro PCTG, 0.6 mm nozzle, 2026-11-23.* The full boat's
  lower bow flare had curled and been struck by the nozzle. The first cut
  print changed one thing, the part fan held at 80 % for the whole layer, and
  the large curl was gone. The second changed three things at once (a slower
  overhang speed, a skirt, and wipe on loops). None helped its target, and it
  could not show which change did what.
- The constant-fan result was never saved into the profile. The run's final
  boat had a smooth bow, but after many other changes, so the fix can't be
  credited to one setting.
- One printer, one material, one defect low on the boat. A defect high on the
  boat (the chimney top, the roof) saves little time, because everything below
  it still prints. For a band high on a production part, see BAND01 below.

## BAND01: Production-Part Band A/B

**When and why.** A painted multi-colour production part on a tool changer
took 7–9 hours a job, and its validated profile left speed bands and strings
on the part's visible face. Colour changes set each layer's time on that part,
so a coupon could not reproduce the defects, and each idea would have cost a
full job. BAND01 prints only the height band that shows the defect, once with
the current settings (A) and once with the proposed change (B), about an hour
each. It answers one question: does this change remove this defect on this
part? Run it before you change a `TUNED` profile for a production part whose
defect a coupon doesn't show. It is the Cut Benchy's idea applied to a real
part, but the band starts on the plate.

**The model and settings.** The production part, with its paint and project
unchanged, sunk into the bed so the band's bottom sits on the plate, and a
negative box from the band's top upward. Don't cut it: **Cut** and **Replace**
drop painted colours unless **Preferences > Experimental > Keep painted
feature after mesh change** is on, which it is not by default (see
[Import and Export](23-application-and-project-help.md#import-and-export)).
Above its first layers, the band's paths, speeds, tool changes and layer
times match the full part's at those heights, but nothing prints beneath it,
so it suits path questions (strings, specks, seams, speed bands) better than
warping or bonding. Hold everything fixed but
the one change under test: A is the profile as released, B differs by that
change only.

**Procedure.**

1. Find the defect's height on a full print, and pick a band that covers it
   with some margin. The field run used 20 mm of a 127 mm part.
2. Sink the part by the band's start height, and add the negative box above
   the band.
3. Check the object's Z and its filament slot in the Objects list. Before
   Tinman Preview 7, adding the box could drop a sunk part back onto the bed
   without a message, which happened on the field run. Preview 7 (PR 99) keeps
   a sunk object sunk when a part, negative part or modifier is added from
   the right-click menu; that fix has not been tried on a band, so check
   anyway.
4. Slice A and B and compare the two G-code files: only the intended change
   may differ. On a tool changer, compare the tool-change blocks too
   ([Profile Integrity](20-profile-integrity-and-experimental-resets.md#audit-the-whole-tool-lifecycle)).
5. Print both on the same tool and plate. Grade them side by side under the
   same light and angle, with an enlarged, contrast-raised photograph of the
   defect face.

**Pass marks.** B passes if the defect under test is gone, or clearly smaller
than on A, and nothing else is worse. For the field part that meant no strings
on the lettering face, no speed bands, the seam not on a visible face, and no
colour specks. A partial gain is a lead, not a pass. *Provisional:* the only
run changed five things in B.

**If it fails.** Keep A, and test the next single change on a new band, or go
back to the chapter that owns the defect. A B that passes is a proposed
change, not a release: save it as a new `CANDIDATE` revision, which returns to
`TUNED` through VAL01
([Name, Version and Promote](09-validation.md#name-version-and-promote)), and
confirm it on a full part.

**Evidence and limits.** CORE One+ INDX, 0.4 mm high-flow nozzle, 3D-Fuel Pro
PCTG `TUNED` r7, a painted multi-colour part, 2026-11-23. Band A showed a dark
band exactly where minimum layer time slowed its outer wall to 65 mm/s. Band
B, a constant 150 mm/s outer wall with **Don't slow down outer walls** on, had
none. B also changed four other things, among them paint depth and wipe and
travel settings, so the result can't be credited to one setting, though A's
band matched its speed change layer for layer (see
[Motion Diagnostics](19-motion-diagnostics.md#minimum-layer-time-can-move-a-wall-into-the-textured-band)).
The run later saved that flag alone as r8, without a new VAL01 (see
[Name, Version and Promote](09-validation.md#name-version-and-promote)). One
run on one printer; not yet run with one change per band, or on another
printer.

## Figure and Model Attribution

The inspection and dimension locators are original explanatory schematics,
not copies of the official website's drawings and not replacement CAD/STL
files. Editable SVG sources and publication PNGs are retained in `assets`.
The field photograph was made and supplied by the guide's maintainer; publication
conversion removes device/location metadata without altering the specimen.

Daniel Noree designed #3DBenchy while at Creative Tools. Paulo Kiefe named it
and established its online identity. The official [license and attribution
page](https://www.3dbenchy.com/license/) identifies the model as CC0 1.0.
That model license is not assumed to license every website illustration.
Original guide diagrams, text and contributed photographs are distributed
under this repository's CC BY 4.0 license; source creators retain their own
rights. No endorsement is implied.
