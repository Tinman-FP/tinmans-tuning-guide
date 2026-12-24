# Profile Integrity and Experimental Resets

> **At a glance**
> - **Decide:** whether the setup you are testing is the one you think
> - **Test:** the identity gate: tool, nozzle, profiles and final G-code; the porting checklist before the first slice of a copied preset
> - **Keep:** machine-specific, compatibility-gated profiles

A controlled test is only controlled when the printer, tool, nozzle, filament,
and process geometry are the ones the experiment claims to use. A slicer can
display a familiar profile name while inherited values, a stale project,
firmware state, or the selected physical tool describe a different setup.

This chapter explains how to recognize that failure, preserve the useful
evidence, and reset without discarding the whole tuning history.

## The Four Identities That Must Agree

Before accepting a tuning result, verify four independent descriptions of the
job:

| Identity | What to verify |
| --- | --- |
| Physical machine | Installed tool, actual nozzle diameter, nozzle condition, filament path, and active material |
| Printer profile | Compatible machine, tool index, nozzle diameter, firmware flavor, limits, offsets, and start G-code |
| Filament profile | Machine compatibility, temperature, flow, PA, MVS, cooling, retraction, and compensation |
| Process and output | Layer height, line widths, wall order, seam controls, selected tool, and the commands emitted in final G-code |

The profile label is evidence of intent, not proof of execution. Confirm the
resolved settings and the emitted file. For networked printers, compare the
important commands with live firmware state when practical.

To see where a value comes from, open **Help > Profile Overview** in Tinman.
It traces each effective value to its source: a system, user or project preset,
an unsaved edit, a tool variant, or an object, part or range override. An AI
assistant connected to Tinman reads the same trace (see
[Application and Project Help](23-application-and-project-help.md#ai-assistant-control)).

## Preflight Identity Gate

Run this gate before the first calibration and after any nozzle, hotend,
firmware, slicer, or profile change:

1. Physically identify the selected tool and measure or verify its nozzle.
2. Confirm that the printer profile assigns that diameter to the same tool.
3. Confirm that layer height and every important line width are credible for
   that nozzle.
4. Confirm that the filament profile is compatibility-gated to the intended
   machine, tool, and nozzle.
5. Slice a small known model and inspect the final G-code for tool selection,
   temperatures, PA, MVS, fan behavior, line geometry, and unexpected material
   or auxiliary-tool commands.
6. Start a fresh project or restart the slicer if cached project state does not
   agree with the saved profiles.

Do not begin fine tuning until all six checks agree.

Selecting a printer is not a neutral step. It also loads the filament and
process Tinman remembers for that printer, and on one CORE One L+ (2026-12-10)
selecting the physical-printer entry selected a different machine preset from
the one the tune was made on. Run checks 2–4 again after every printer
selection.

## Isolate Concurrent Slicer Sessions

When several printers are being tuned at once, keep each job's state separate.
Give each job its own project, named after the machine, material, tool, and
purpose, and select its printer, process and filament explicitly before slicing.
A fresh project is not always enough: cached tool assignments, inherited
materials, and queued uploads can survive between projects, so check the
selections again before every slice.

Do not run two copies of the slicer on the same data folder at the same time.
In Tinman a second window on the same data folder could not open the Print or
Settings dialogs, and one copy's save can overwrite another's prepared project.
If several people or tools share one installation, take turns: one job at a
time, from opening the project to confirming the upload. For fully separate
work, use a separate installation with its own data folder. Opening a project
file from outside the app can start a second copy: in one CORE One+ INDX run
(2026-11-23 to 11-26), opening a 3MF from the command line while Tinman was
running started a second process on the same data folder.

On a shared installation, another user's save can change your results without
touching your profile. In one INDX run (2026-11-21), another user saved the
shared 0.20 and 0.10 mm processes with auto support and a HIPS support
filament. Every job with support then became a two-filament job, outside the
single-tool scope the `TUNED` PCTG filament was validated for, and the HIPS's
different shrinkage value switched Tinman's shrinkage compensation off (see
[Dimensional Accuracy](07-dimensional-accuracy.md#where-the-settings-live-in-tinman)).
The filament itself was untouched. The run found the change by hashing every
saved preset file before and after each other user's turn, and kept those
hashes as a standing check. Two habits follow:

- **Hash the saved presets around shared use.** A checksum (for example
  SHA-256) of each preset file before and after someone else's turn shows any
  change at once; a profile name does not.
- **Keep material-specific process values in a material-specific process.**
  When a material needs process values, such as bridge flow and speed, save a
  process copy for that material rather than editing a process other materials
  use. Only the fan values can live in the filament.

An isolated data folder is not proof of profile freshness. Compare its resolved
profiles with your saved, authoritative profiles and the machine's tuning record
before slicing. Recheck selection after imports, synchronization, calibration
generation, resets, and reopening. Do not resolve ambiguity by silently
substituting a generic or another machine's tune.

Before launching each physical print, home the printer and verify that the
remote job is actually associated with the intended uploaded file. An upload or
start request that times out is not proof of failure or success; check the
printer's live filename, state, tool, and targets before proceeding.

A failed upload can also leave a partial file under the job's name. On one
CORE One L+ (2026-12-03), a 52 MB PrusaLink upload timed out after about
10.5 minutes and left one on the printer. Never start a file whose upload
failed: compare its size with the G-code on your computer, send it again, or
use USB for very large files. Since Preview 8, Tinman stops an upload to
PrusaLink, PrusaConnect, OctoPrint or Moonraker that has moved no data for
2 minutes and says so; a slow upload that keeps moving is not stopped.
Preview 9 also limits the wait for the printer's reply once all data has been
sent (PR 138): one PrusaLink upload had sat at 100 % for 26 minutes. On Prusa
printers, [binary G-code](22-filament-and-printer-settings.md#firmware-and-g-code)
makes the file about a third of the size, which is the surest way to a shorter
upload.

## Audit the Whole Tool Lifecycle

A multi-tool job is not safe to promote merely because its first tool command
is correct. Inspect the complete executable G-code, including start macros,
object assignments, transition/tool-change macros, purge or cutter routines,
and end G-code. Verify that each command which selects, loads, unloads, cuts,
or purges filament maps to the intended physical path.

This matters especially when a profile is remapped from a stale tool or a
different material system. An otherwise successful specimen can end by trying
to unload from an unintended lane, leaving the printer paused or faulted after
the geometry is complete. Treat that as a workflow defect to fix before the
next job, not as evidence that the selected material path worked.

A tool-changer run (CORE One+ INDX, painted PCTG parts, 2026-11-23 to 11-25)
added three checks.

**Diff the rendered tool-change blocks, not only the settings.** For one
project and build, the tool-change blocks differed between sessions while the
config blocks at the end of the files were identical. After any edit in the
open session, the blocks carried the printer's retraction (0.8 mm) and park
height (`Z1.5`); from a freshly reopened project they carried the filament's
(1.6 mm and `Z1`). A single checkbox edit reproduced it on all 705 parks of
one job. Tinman Preview 7 fixed this (PR 60), but the lesson stands: before a
multi-tool send, diff the tool-change blocks of the file you will send against
a known-good slice, and slice from a freshly reopened project. When you compare
tool-change G-code sliced after an edit in an older build with Preview 7 or
later, a difference there may be the fix, not a tuning change.

**Look at the last moves before every tool command.** Before a tool change,
Tinman inserts a helical lift inherited from Bambu Studio: `G17`, then a full
circle with Z rising (`G2` or `G3` with a Z word) just before the `T` command.
Its radius is lift ÷ (2π × tan(travel slope)). With the filament's 1 mm Z hop
and a 1° travel slope that is 9.12 mm, so the circle reached about
18 mm from where it started and took about 4.8 s, roughly an hour over a
part with 800–900 changes.

- Without a prime tower the circle always runs, whatever the Z-hop type, and
  it runs over the part. On the INDX job it swung into a cavity on all 585
  colour visits; 124 circles crossed a wall top 0.25–0.5 mm above it, matching
  a nest of strings there (medium confidence that it caused them).
- With a prime tower, the Auto, Spiral and Slope Z-hop types also give the
  circle; only Normal avoided it in the code (not printed).
- A steeper travel slope shrinks the circle but changes every travel ramp in
  the print.

Later builds lift straight up in more cases:

| Z-hop type | Preview 8 and older | Preview 9 (PR 130) | After Preview 9 (PR 168) |
| --- | --- | --- | --- |
| **Normal** | circle without a tower, straight with one | straight | straight |
| **Slope** on a tool changer | circle | circle | straight |
| **Auto** and **Spiral** | circle | circle | circle |

The gain can be large. On a 550-layer INDX job the Slope circles numbered 1,413,
each 18 mm wide and about 5 s long; the estimate fell from 17 h 21 min to
15 h 53 min without them. Bambu Lab and single-nozzle printers are unchanged. On
any build, find where the circles land, and keep a prime tower at least the
circle's diameter clear of the part; that run used about 20 mm.

**Check the settings that live only in the project.** Prime-tower position and
the flush-volume table are saved in no preset. A template project carries them
into every project built from it, as it did into 24 batch-built projects in
that run. Check them in each project.

## Warning Signs of a False Baseline

Stop and re-audit identity when:

- many seam settings move or spread the defect but never remove it;
- a modest setting change creates a disproportionately large visual change;
- the best value keeps landing at the edge of the tested range;
- line widths or layer heights look appropriate for a different nozzle;
- a project behaves differently after reopening even though the named profile
  appears unchanged;
- final G-code selects a different tool or emits commands not expected for the
  intended material path;
- a formerly stable profile changes immediately after hardware or firmware
  work;
- machine faults, failed probing, or nozzle damage make the baseline
  non-repeatable;
- a slot shows a project copy of a filament, named `<name>(<project>.3mf)`,
  perhaps of an older revision. The slot list truncates names, so read
  `filament_settings_id` in the G-code: on one K2 Plus a hole test sliced with
  an old revision's project copy, and only the G-code audit caught it;
- a tuned profile appears for printers it was never tuned on.

Some of these came from Tinman bugs that are now fixed, but files saved on the
older builds still carry them:

| Trap | Builds | Check |
| --- | --- | --- |
| Closing a project that used project copies of a filament put the printer's default filament into those slots for the next job (tuned PCTG slots became PLA on one INDX) | before Preview 7 (fixed by PR 66) | every slot's filament before the next job |
| Saving a project copy of a filament into the library wrote an empty compatible-printers list, so it showed for every printer, and no filament ID | before Preview 7 (fixed by PR 68) | reopen such a preset, set its printer scope, and check `compatible_printers` and `filament_id` in its file |
| Adding or removing a filament reset the open project's presets, slot assignments and unsaved edits | before Preview 7 (fixed by PR 82) | every selection after the change |
| A preset with unsaved edits, saved in a project and reopened, comes back with an empty **Compatible printers** list (all printers); saving the preset then loses its list | Tinman through Preview 8; fixed in Preview 9 (PR 135) and OrcaSlicer 2.5.3. PR 68 covers only project copies | the filament's and process's **Compatible printers** after reopening, before saving either |
| A filament preset with no parent and several drying values (some Bambu Lab ones have them) becomes a project copy each time its multi-filament project is reopened, and edits then go to the copy | every Tinman build so far; fixed in OrcaSlicer 2.5.4 ([18277](https://github.com/OrcaSlicer/OrcaSlicer/pull/18277)) | each slot's name after reopening; choose the library preset again before editing |

The last two rows are known from the OrcaSlicer reports behind the fixes; no
Tinman field run has shown them apart from the project-copy case above them.

Repeated machine faults are not filament data. Suspend material tuning until
the machine can repeat its baseline, and record those events separately from
accepted and rejected material experiments.

## Worked FibreSeek Seam Reset

A FibreSeek ABS tuning sequence produced a broad disturbed band at the aligned
rear seam of a circular part. Conventional seam gaps, scarf height, scarf
length, scarf step count, scarf flow, scarf speed, entire-loop scarfing,
inner-wall scarfing, and staggered inner seams were tested one variable at a
time.

The trials taught useful local lessons:

- scarfing moved or spread the disturbance but did not remove it;
- more scarf steps made the transition worse;
- reducing scarf flow past the best trial reopened the defect;
- longer and entire-loop scarfing distributed the error over more wall;
- staggered inner seams created several disturbed regions instead of one;
- increasing conventional seam gap eventually opened the seam while retaining
  adjacent ridges.

Those are valid observations about the failure mode, but they were not valid
profile-acceptance results. A later audit found that the coupons had been
sliced as if the plastic tool used a 0.6 mm nozzle, with 0.30 mm layers and
approximately 0.60/0.63 mm outer/inner line widths. The installed plastic
tool and the machine configuration identified that nozzle as 0.4 mm.

![A rejected FibreSeek seam trial made under the mismatched 0.6 mm process assumption. Staggering distributed the disturbed transition across a broad wall region. This photograph is diagnostic evidence, not an accepted profile result.](../assets/field-tests/fibreseek-seam-mismatched-0p6-staggered.jpeg)

The experiment was reset on the same geometry with the true 0.4 mm plastic
tool, 0.20 mm layers, 0.40/0.42 mm outer/inner line widths, the established
0.030 pressure-advance value, inner-before-outer walls, an aligned rear seam,
and no scarf, stagger, or wipe. The broad disturbed zone collapsed into one
narrow, straight, repeatable seam while the surrounding wall remained smooth.

![The same FibreSeek geometry after restoring the correct 0.4 mm machine and process baseline. The remaining seam is narrow and repeatable, making ordinary seam-gap refinement meaningful again.](../assets/field-tests/fibreseek-seam-corrected-0p4.jpeg)

The improvement came from restoring the correct baseline, not from discovering
a universal FibreSeek seam value. The next seam-gap adjustment remained a
candidate until a functional production part could confirm it.

## How to Reset Without Losing the Experiment

1. Freeze the current files and mark their status honestly.
2. Label results made under a mismatched identity as `rejected - invalid
   baseline`, not merely `bad print`.
3. Preserve observations that remain useful, such as whether scarfing spread a
   disturbance or whether a fan change had no effect.
4. Restore the last verified physical and profile identity.
5. Re-slice the exact same geometry with conservative, ordinary settings.
6. Change no cosmetic control until the corrected baseline prints repeatably.
7. Resume with the smallest one-variable test that addresses the remaining
   defect.

This procedure separates two questions: whether a setting can influence the
symptom, and whether its numerical value is valid for the intended setup.

## Keep Tuned Profiles Machine-Specific

A filament profile contains machine-dependent values even when the spool is the
same. PA, MVS, retraction, cooling response, temperature under flow, and
dimensional compensation depend on the extruder, hotend, nozzle, duct, motion,
and enclosure.

Use a distinct profile for each validated machine/tool/nozzle combination:

```text
Filament: STATUS - Machine ID - Nozzle mm - Brand Product Material - rNN
Process: STATUS - Machine ID - Nozzle mm - Brand Product Material - Layer mm Purpose - rNN
```

The status comes first and the revision last. The machine and material parts
may come in either order, as long as all of one printer's profiles use the
same order.

Compatibility-gate the profile to that printer definition, or use Tinman's
**Printer scope** when saving. Preserve the generic or supplier profile as a
parent or untouched reference. Do not let a tuned FibreSeek profile silently
appear as a valid choice for another printer.

The gate has to include every printer preset you actually slice with. A K2
Plus process saved from a parent compatible only with the base printer was
hidden for the "- Copy" printer the K2 projects used, until both printers were
added (2026-11-30). A Qidi Plus4 case is in the
[porting table](#porting-a-profile-to-another-printer-or-material).

Use a stable physical machine ID, not merely a model shared by several printers.
Include color, formulation, or hardware variants when their tuning differs.
For example:

```text
TUNED - Qidi Plus4 - 0.6mm - Elegoo PET-CF - r14
TUNED - Qidi Plus4 - 0.6mm - Elegoo PET-CF - 0.24mm Production - r25
```

Separate the parts with ` - `. Earlier editions used `|`, but profiles are
saved as files and Windows does not allow `|` in file names; Tinman's save
dialog once refused such names outright. The full rules are in
[Name, Version and Promote](09-validation.md#name-version-and-promote).

Use `CANDIDATE` during partial validation, `TUNED` only after the required
sequence and representative validation for that exact setup, and
`RETIRED - DO NOT USE` for superseded choices. Keep completed stages, remaining
tests, evidence, approval date, and limitations in notes and the tuning record.
A single successful coupon or inherited untested value is not a release.

Keep one current tuned filament per machine/nozzle/material variant and one
current tuned process per corresponding layer-height/purpose combination.
Increment the revision for meaningful approved changes. Promote the tested
candidate itself, update IDs, compatibility, inheritance and associations where
needed, then reopen/reselect and verify effective settings and a representative
slice. Record the exact recommended filament/process pair.

Detach every revision save, not only the promotion. Saving a new revision can
write it as a child of the previous one, holding only the changed keys: the
first save of an INDX PC-PBT r2 held three keys and inherited the rest from r1
(2026-12-02). Retire r1 and r2 loses its values. Use **Detach from parent** as
described in [Name, Version and Promote](09-validation.md#name-version-and-promote).

Retirement is recoverable: back up the replaced user preset with an old-to-new
mapping, then move it outside active selections or clearly label it retired.
Do not leave an obsolete generic or Copy preset looking equally recommended
for that scope. Preserve stock parents, generics needed by other machines,
dependent presets, and profiles recorded by active jobs. Resolve dependencies
before changing shared entries; never delete the only backup.

**Renaming without changing the tune.** One INDX run renamed a `TUNED` PCTG
filament to correct the vendor's name, and proved nothing else changed
(2026-11-26):

1. List every copy and reference: user presets, presets that point at it, and
   projects that use it. Back them up.
2. Slice a known project before the change.
3. Change only the name and `filament_settings_id`; keep vendor, compatible
   printers, values and status. Move the old file to a recoverable folder and
   update the remembered slots that name it.
4. Save once in Tinman under the new name and compare the saved file with the
   one you wrote. Only the two name values should differ (187 keys there).
5. Reload, reselect, and slice the same project again.
6. Compare the executable G-code. In that run 0 of 491,136 lines differed.

Old projects still offer the old name as a project copy. Reselect each slot to
the new name before slicing, or the G-code keeps naming the old profile.
Reselecting reset the slot colours and recomputed the flush table from them;
on that tool changer it changed no executable line.

## Porting a Profile to Another Printer or Material

Copying a tuned preset is the normal way to start a new printer or material,
and the copy silently brings along values that belong to the source. Six cases
in field runs were each found only by reading the G-code or after a fault:

| Carried value | What happened | Printer, material, date |
| --- | --- | --- |
| Chamber control on | The filament's chamber wait (`M191 S50`) ran before the start macro had heated the bed, and the firmware's chamber-heater check shut the printer down ([details](22-filament-and-printer-settings.md#nozzle-bed-and-chamber-temperatures)) | Qidi Plus4, PPS-CF copied from a CORE One L+ profile, 2026-11-28 |
| XY contour compensation | An ABS process copied from a PET-CF process kept −0.13 mm; ABS needed 0 | Qidi Plus4, ABS, 2026-11-23 |
| File-name format | G-code was named after the source material and revision, twice | Qidi Plus4, PPS-CF, 2026-11-28 and 2026-12-04 |
| Support on | A Max flowrate test came up with support ticked from the copied process | Qidi Plus4, ABS, 2026-11-22 |
| Bed temperature | A flattened copy of the stock generic kept an 80 °C bed where the run's standard for that PCTG was 85 °C. The full-bed first layer lifted at 80 and passed at 85, but the plate was also washed between the runs | Snapmaker U1, PCTG, 2026-12-01 |
| Compatibility | A profile scoped to one exact printer preset could not be used with a test copy of that printer | Qidi Plus4, 2026-11-27 |

Since Preview 7, Tinman's calibration objects print with support off as an
object setting (PR 78), so the support case no longer reaches calibration
tests; it still reaches every other print.

**Before the first slice of a copied or ported preset**, reset or check:

1. **Identity.** Name with `CANDIDATE` status, the new machine or material and
   a new revision; `filament_id` and vendor; **Compatible printers**,
   including any printer copies you slice with; **Printer scope**.
2. **Chamber.** **Activate temperature control**, target and minimal
   temperature, and where the chamber wait lands relative to the printer's
   start macro (see
   [Filament and Printer Settings](22-filament-and-printer-settings.md#nozzle-bed-and-chamber-temperatures)).
3. **Temperatures.** Nozzle, first layer and bed for this material and plate.
4. **Dimensional compensation.** Shrinkage (XY and Z), XY contour and hole
   compensation, and elephant-foot compensation. Values measured on another
   printer or material are not a starting point (see
   [Size Values Do Not Carry Between Printers](07-dimensional-accuracy.md#size-values-do-not-carry-between-printers)).
5. **Material limits.** MVS, pressure advance (and whether the printer takes
   it from Tinman's field or from the filament start G-code), flow ratio and
   retraction. Mark each "inherited, not retested" until its test runs.
6. **Process.** Support on or off, brim type and width, `filename_format`, and
   any process value a material result put there (bridge flow and speed, for
   example).
7. **Material type.** If `filament_type` is a name the printer profile has not
   seen before, search its start, tool-change and end G-code for tests of that
   string (see
   [Firmware and G-code](22-filament-and-printer-settings.md#firmware-and-g-code)).
8. **Start block.** Slice a small model and read the start block, the first
   tool selection and the temperature, fan and chamber commands in the G-code.

To change a printer limit, edit a user printer preset that inherits the system
one. On a Snapmaker U1, editing `printable_height` in the system preset files
on disk had no effect, because Tinman loads system presets from its own cache;
a user preset inheriting the system preset worked (2026-12-01).

**From PrusaSlicer.** PrusaSlicer and Tinman store some values differently.
Tinman's profile-porting script for profile makers (PR 124) handles or names
most of these traps; check every row yourself when you port by hand.

| PrusaSlicer | Tinman |
| --- | --- |
| A % line width is a percentage of the layer height (2.x; 3.0 uses the nozzle diameter) | A % line width is a percentage of the nozzle diameter; convert to mm |
| Shrinkage is the amount the part shrinks ("0.22%") | Shrinkage is the size after cooling ("99.78%") |
| `overhang_speed_0` is the steepest overhang | The 10 % field is the mildest (see [Speed tab](14-speed-tab.md#check-the-order-of-the-four-overhang-speeds)) |
| Keys a profile leaves out take PrusaSlicer's built-in defaults (brim type: outer only in 2.x, none in the 3.0 alpha) | They take Tinman's defaults (brim type: Auto) |
| Pressure advance is often sent as `M572` in the filament start G-code | A ported profile keeps it there, as Tinman's bundled INDX profiles do; Tinman's own PA field may then not be what prints (see [Firmware Notes](04-pressure-advance.md#firmware-notes)) |

Profiles imported from Bambu Studio lose one value on purpose: Tinman does not
read `travel_short_distance_acceleration`. Set **Short travel to outer wall**
yourself if you want it ([Speed tab](14-speed-tab.md#short-travel-to-outer-wall)).
A vendor bundle's version number identifies its contents only within one
application (see
[Profiles Across Updates](21-slicer-upgrades-and-calibration-changes.md#profiles-across-updates)).

## Promotion Gate

Before calling a reset profile accepted:

- verify the selected physical tool and nozzle again;
- inspect resolved printer, filament, and process values;
- inspect final G-code for effective tool, PA, temperatures, fan commands,
  line geometry, and unintended auxiliary-tool commands;
- reproduce the corrected result from a clean project;
- print a representative functional part;
- measure required dimensions and fits after cooling;
- record provisional values separately from accepted values;
- after promotion, run a reload gate: in a fresh Tinman window, reselect the
  new pair, confirm only it is offered for that printer, and re-slice the
  validation project. Every executable G-code line should match the file
  that passed; two K2 Plus promotions matched on all 113,150 and 112,730
  lines;
- after quitting a test session, confirm that the saved preset files did not
  change (compare their hashes).

The last check comes from one K2 Plus session (2026-12-06). When Tinman quit,
the unsaved-changes dialog's Save branch ran within about 0.3 s with no dialog
seen: a PA Pattern's test values were saved into the filament and process, and
the printer copy was rewritten with about 230 inherited values. The files were
restored from verified copies. The cause is still open; since Preview 7 Tinman
logs how that dialog was answered (PR 81). The Tinman steps for promotion
itself are in [Name, Version and Promote](09-validation.md#name-version-and-promote).

The functional part is the final judge. A calibration ring can show that the
seam transition is controlled, but it cannot prove fit, strength, long-layer
behavior, or production reliability.

Return to [Foundations](01-foundations.md) when the identity gate fails. Return
to [Seams and Surface Quality](08-seams-and-surfaces.md) when the corrected
baseline leaves one localized transition. Finish with [Validation and Profile
Release](09-validation.md) before promoting the machine-specific profile.
