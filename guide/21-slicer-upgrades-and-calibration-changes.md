# Slicer Upgrades and Calibration Changes

> **At a glance**
> - **Decide:** what to re-test after a slicer update, and which upstream fixes your build lacks
> - **Test:** re-slice your last test in the new build, compare the G-code as text, and run the slice-only checks
> - **Keep:** the old tune until a new result passes

An application update can change the experiment even when the preset name and
entered numbers stay the same. Separate a corrected generator, a changed
toolpath, a migrated preset, and an actual change in the filament's behavior.
This review was checked on **2026-12-12** against Tinman Preview 8
(`v2026.12.12-preview.8`, source `bbc4a439a2`) and the OrcaSlicer 2.5.2 and
2.5.3 releases. It is not a claim that every upstream feature has been
physically validated.

## Which Application Are You Using?

Check **Help > About** and write the version and source revision into your
experiment record.

- **Tinman on OrcaSlicer 2.5.1.** Tinman's source moved to OrcaSlicer 2.5.1 on
  2026-11-15 (Tinman PR 20), and Preview 8 is still on that base. The
  calibration menu, dialogs and generators are OrcaSlicer 2.5.1's with the
  Tinman fixes listed in
  [Running Tinman's Calibration Tests](25-running-tinman-calibrations.md#tinman-changes-to-the-upstream-tests).
  None of the OrcaSlicer 2.5.2 or 2.5.3 fixes is in it (see
  [below](#orcaslicer-252-and-253-for-tuners)).
- **Public Tinman previews.** Preview 7 (`v2026.12.10-preview.7`, 2026-12-10)
  and Preview 8 (`v2026.12.12-preview.8`, 2026-12-12) are full releases on the
  OrcaSlicer 2.5.1 base; Preview 8 is the build this edition describes. The
  older Preview 5 (`v2026.10.19-preview.5`) and the Preview 6 pre-release
  (`v2026.10.22-preview.6`) are OrcaSlicer 2.4.2 with selected 2.5 backports.
  Menus and dialogs there can differ from this edition; when they do,
  regenerate tests and read the values from the G-code. Since Preview 7 the
  update check offers Tinman's own releases.
- **OrcaSlicer.** 2.5.0 (2026-11-07), 2.5.1 (2026-11-14), 2.5.2 (2026-11-21)
  and 2.5.3 (2026-11-28, the current latest) are official releases. Chapter 25's
  [Known Issues](25-running-tinman-calibrations.md#known-issues-in-current-builds)
  tables say which calibration traps OrcaSlicer 2.5.3 still has (see
  [Where Tinman Is Ahead](#where-tinman-is-ahead)). Nightly builds of
  OrcaSlicer's development branch are not releases.
- **PrusaSlicer.** If you tune in PrusaSlicer, or bring PrusaSlicer profiles
  or projects into Tinman, see [PrusaSlicer](27-prusaslicer.md) and
  [What PrusaSlicer 3.0 Changed for Tuners](27-prusaslicer.md#what-prusaslicer-30-changed-for-tuners).
- **TinmanX1** is the private experimental test bed. Historical custom-tool
  documentation is not a promise of inclusion in a public Tinman release.

## What the 2.5.1 Base Changed for Tuners

The October edition listed OrcaSlicer 2.5 changes that public Tinman did not
yet have. With the 2.5.1 base they are all present. The ones that change a
tuning experiment:

| Area | What changed | What to do |
| --- | --- | --- |
| PA Pattern, absolute extrusion | Extrusion reset corrected; no large unintended retraction | Regenerate old PA Pattern files; never reprint an old one |
| Retraction tower | Scarf seams disabled on the generated object | Check object overrides after generating |
| Temperature and VFA towers | Optional **Auto-scale for nozzle** resizes the tower and layer height; VFA can adjust to the filament's MVS | Record scale, layer height and range; do not reuse an old height-to-value formula |
| PA Tower and PA Line | Layer-based interpolation; PA Line reports its real footprint | Keep each specimen with its own G-code |
| Adaptive PA | Measurement input is validated; malformed models stop slicing | Keep a fixed PA as the control |
| Scarf seams | Tiny segments and ramp ends corrected | Re-slice a control before judging old scarf settings |
| Nozzle variants | Per-variant settings, including pressure advance | Audit every tool's resolved values on multi-tool printers |
| Tool-change retraction | Separate tool-change retraction settings | Tune travel and tool-change retraction separately |
| Seam placement | Precise seam placement modifiers | Hold seam position fixed while diagnosing pressure transitions |
| Features on "Default" | Use the object's own filament | Check feature-to-filament assignment on multi-material plates |
| Motion tests | Input shaping and cornering use machine limits; high test MVS | Keep calibration overrides out of production presets |
| Filament migration | **Help > Migrate Filament Presets** repairs compatibility after a backup | Reselect and verify the migrated preset |

Upstream sources: OrcaSlicer pull requests
[14473](https://github.com/OrcaSlicer/OrcaSlicer/pull/14473),
[15543](https://github.com/OrcaSlicer/OrcaSlicer/pull/15543),
[14759](https://github.com/OrcaSlicer/OrcaSlicer/pull/14759),
[14440](https://github.com/OrcaSlicer/OrcaSlicer/pull/14440),
[14198](https://github.com/OrcaSlicer/OrcaSlicer/pull/14198),
[15832](https://github.com/OrcaSlicer/OrcaSlicer/pull/15832),
[15986](https://github.com/OrcaSlicer/OrcaSlicer/pull/15986),
[15039](https://github.com/OrcaSlicer/OrcaSlicer/pull/15039),
[12974](https://github.com/OrcaSlicer/OrcaSlicer/pull/12974),
[13658](https://github.com/OrcaSlicer/OrcaSlicer/pull/13658),
[16367](https://github.com/OrcaSlicer/OrcaSlicer/pull/16367), and the
[OrcaSlicer releases](https://github.com/OrcaSlicer/OrcaSlicer/releases).
None of these approves a numerical material value.

## OrcaSlicer 2.5.2 and 2.5.3 for Tuners

OrcaSlicer 2.5.2 (2026-11-21) and 2.5.3 (2026-11-28) are maintenance releases.
They change no calibration formula, dialog default or firmware flavour, and
the only calibration-test change is the Max flowrate first loop. Some of their
fixes do change what an unchanged profile prints. **None of these fixes is in
Tinman Preview 8**, which is still merged with OrcaSlicer 2.5.1; one row is
partly matched by a Tinman change of its own. Until Tinman merges a newer
OrcaSlicer, use the right-hand column.

| Area | What OrcaSlicer fixed | Release | What to do in Tinman Preview 8 |
| --- | --- | --- | --- |
| Bridges and overhang walls without thick bridges; support bottom interfaces | Below a cliff ratio, a low bridge flow gave the line a quarter of the requested flow | 2.5.3 ([17643](https://github.com/OrcaSlicer/OrcaSlicer/pull/17643)) | Stay above the cliff, or turn thick bridges on: [SLICE01](#slice01-bridge-flow-cliff-check) |
| A plate printing only from filament 1 on a printer with several filaments | `T0` now comes before the filament start G-code and PA | 2.5.3 ([14763](https://github.com/OrcaSlicer/OrcaSlicer/pull/14763)) | [SLICE02](#slice02-t-order-check) |
| Viewing a G-code file | No longer resets the flush multiplier to 1 for later projects | 2.5.3 (commit [97d9881](https://github.com/OrcaSlicer/OrcaSlicer/commit/97d9881a50a4bc7d00442d5e52bef8a53483dc71)) | Compare G-code as text; after viewing a file, restore the multiplier in **Flushing volumes** |
| Max flowrate test | The first spiral loop prints at the start flow instead of ramping up from zero | 2.5.2 ([17699](https://github.com/OrcaSlicer/OrcaSlicer/pull/17699)) | Ignore the first loop |
| **Lift Z enforcement** set to Top Only or Top and Bottom | The first travels no longer lift at random | 2.5.3 ([17949](https://github.com/OrcaSlicer/OrcaSlicer/pull/17949)) | Treat first-travel lift differences between two slices as noise |
| Overhang speed with height-range modifiers, or with **Slow down for overhangs** set differently per tool | Measured against the layer below, not the last prepared layer | 2.5.3 ([16861](https://github.com/OrcaSlicer/OrcaSlicer/pull/16861)) | Discard the range's first layer, which prints every wall at bridge speed; keep the setting the same on every tool |
| **Only one wall on top surfaces** with **Top surface expansion** | More inner walls under the expanded top removed (classic) or clipped (Arachne) | 2.5.2 ([17597](https://github.com/OrcaSlicer/OrcaSlicer/pull/17597)) | Don't compare top surfaces between Tinman and OrcaSlicer 2.5.2+ with both on |
| Type 1 prime tower (Bambu Lab and Qidi profiles) | Each filament's prime volume shown; the process **Prime volume** greyed out | 2.5.2 ([17424](https://github.com/OrcaSlicer/OrcaSlicer/pull/17424)) | The process **Prime volume** does nothing on that tower; the filament values set the purge, and Tinman doesn't show them |
| **Compatible printers** after a project round trip | No longer reset to all printers | 2.5.3 ([17770](https://github.com/OrcaSlicer/OrcaSlicer/pull/17770), [17833](https://github.com/OrcaSlicer/OrcaSlicer/pull/17833)) | Partly in Tinman (PR 68, project copies only). Check the list before saving a filament or process |
| Preview's PA readout | No random value when the file sets no PA | 2.5.3 ([17746](https://github.com/OrcaSlicer/OrcaSlicer/pull/17746)) | Read PA from the G-code's PA commands |
| Arachne regions whose Voronoi diagram can't be repaired | Skipped with a log line instead of a crash | 2.5.2 ([17599](https://github.com/OrcaSlicer/OrcaSlicer/pull/17599), [17600](https://github.com/OrcaSlicer/OrcaSlicer/pull/17600)) | Tinman still crashes on them. In OrcaSlicer 2.5.2+, look for empty regions in the preview |
| Smoothed sparse infill with **Resolution** below 0.005 mm | Corners split no finer than 0.005 mm, so Klipper hosts no longer stall mid-infill | 2.5.2 ([17630](https://github.com/OrcaSlicer/OrcaSlicer/pull/17630)) | On Klipper printers, keep **Resolution** at 0.005 mm or more |
| Prusa CORE One, CORE One L and MMU3 stock processes (printer-specific) | Overhang speeds moved to the right slots | 2.5.2 ([17605](https://github.com/OrcaSlicer/OrcaSlicer/pull/17605)) | Check the order: speeds should fall from the 10 % slot to the 75 % slot. Tinman's CORE One INDX processes are unaffected |

The release notes are on the
[OrcaSlicer releases](https://github.com/OrcaSlicer/OrcaSlicer/releases) page.
OrcaSlicer's repository moved from `SoftFever/OrcaSlicer` to
`OrcaSlicer/OrcaSlicer`; old links redirect.

### Where Tinman Is Ahead

The reverse also holds. Tinman Preview 7 and 8 fix three calibration bugs that
OrcaSlicer 2.5.3 still has (OrcaSlicer has fixed them only on its unreleased
development branch, partly in a different way): the Temperature type buttons'
ranges for PA-CF and Custom (Tinman PR 67); a test that edits one filament but
prints with filament 1, with PA Pattern reading slot 1's flow ratio and
diameter and the next slot's retraction (PR 107); and Cancel at the save
prompt still building the test (PR 101). Chapter 25 lists each by build. A
result from OrcaSlicer 2.5.3 and one from Tinman Preview 8 can therefore differ
for a reason that has nothing to do with the filament.

### Coming Upstream (Unreleased)

OrcaSlicer's development branch (2.6 in development, available only as
nightly builds) holds changes that will alter tuning experiments once Tinman
merges a release that contains them. None is in a release or in Tinman. Don't
tune against them yet; when Tinman adopts them, re-run the tests they touch.

| Change | Source | What to re-test |
| --- | --- | --- |
| Layer cooling timed with acceleration, as the preview already is; feed-rate-only lines no longer counted as extrusion time | [17540](https://github.com/OrcaSlicer/OrcaSlicer/pull/17540), [17535](https://github.com/OrcaSlicer/OrcaSlicer/pull/17535) | Minimum layer time, fan thresholds and slowdown on small layers: the same numbers will slow and cool differently |
| Outer walls kept out of the resonance-avoidance range during layer slowdown | [17534](https://github.com/OrcaSlicer/OrcaSlicer/pull/17534) | Outer-wall speed on small layers, with resonance avoidance on |
| **Retract after outer wall** (on by default) | [16982](https://github.com/OrcaSlicer/OrcaSlicer/pull/16982) | Seam results: the seam G-code changes for every profile |
| Feature speeds in mm³/s or % of MVS, and a per-filament **Max external volumetric speed** | [16299](https://github.com/OrcaSlicer/OrcaSlicer/pull/16299) | Speed limits; it overlaps in purpose with Tinman's per-filament infill caps |
| A filament selector in every calibration dialog, temperature range from the filament; tests stop when their save prompt is cancelled | [17621](https://github.com/OrcaSlicer/OrcaSlicer/pull/17621), commit `bff0641b28` | The recipe in chapter 25: the "open the right filament" step changes |
| Overhang speed fields labelled with the overhang they apply at | [18038](https://github.com/OrcaSlicer/OrcaSlicer/pull/18038) | Nothing; read the new labels |
| Tool-change retraction overrides allowed when ordinary retraction is 0 | [18278](https://github.com/OrcaSlicer/OrcaSlicer/pull/18278) | Tool-change retraction on multi-tool printers |
| A modifier's sparse infill flow ratio stays on its own infill | [17994](https://github.com/OrcaSlicer/OrcaSlicer/pull/17994) | Flow tests that use modifiers |
| Chamber temperature commands only where the printer supports them | [17353](https://github.com/OrcaSlicer/OrcaSlicer/pull/17353) | Chamber start conditions; compare the start G-code |

This list was read from the development branch on 2026-12-12 and will change.

## Tinman Changes That Affect Tuning

| Tinman PR | Change | Why it matters |
| --- | --- | --- |
| 53 | Retraction-tower bands are exactly 1 mm; PA Pattern preview tags follow the printer | Older retraction towers had uneven bands; read them from G-code comments |
| 32 | Presets that tuned profiles inherit from are kept in a local layer when a vendor bundle is updated | Before this, an update could delete a profile's parent so it no longer loaded |
| 6, 9, 13, 15 | **Printer scope** when saving; move or import profiles onto one physical printer | A tune made on one printer does not appear for another |
| 35, 45 | Names containing `|` can be saved (macOS) | Windows still forbids `|` in file names; use ` - ` |
| 52 | Opening a project no longer marks the printer preset modified | Fewer false "unsaved changes" prompts |
| 48 | Prime tower is kept off objects; warning before slicing | Fewer failed multi-material starts |
| 54 | Transfer or discard: no empty dialog, one-click Discard, re-selecting the same printer keeps project edits, Discard no longer switches the process to "Default Setting"; the Flow ratio dialog states its arithmetic | Removes the known issue of a reset process |
| 56, 57 | A test keeps the process's wider outer brim | Warping materials keep their brim on towers |
| 58 | The G-code lists object, part and range overrides in a `TINMAN_OBJECT_OVERRIDES` section above the config block | Audit what test objects really used; comment lines only |
| 59, 61, 73, 74 | **Calibration > Tuning Guide tests**: Benchy, first layer, full-bed first layer, bond check, cooling and bridges, DIMS01, seams, top surface A/B, VAL01 v2 | The guide's test parts load without importing models |
| 60 | Tool-change G-code keeps a filament's retraction and Z-hop overrides after an edit in the session | Older tool-change G-code sliced after an edit can differ (CORE One+ INDX: park at Z1.5 instead of Z1, retraction 0.8 instead of 1.6 mm); in a comparison, the new value is the fix |
| 62 | The command line's `result.json` names the preset file and the parent it could not resolve | Find a command-line parent problem quickly |
| 67 | Temperature tower fills the right range for PA-CF and Custom | Check the fields on older builds |
| 76, 80 | Shrinkage check counts a support filament only when support can print, and the notice lists the filaments compared; shrinkage accepts a `%` value | Fewer false "compensation off" prints |
| 78 | Every calibration object prints without support | No need to untick support by hand |
| 84, 85 | PA tower walls capped at the printer's maximum speed; PA Pattern speeds capped at the filament's MVS | Tests stay within machine and filament limits |
| 94, 98 | Warnings name the first floating region's layer, and flag a layer far longer than its neighbours | Find the layer to inspect |
| 95 | Arrange at auto spacing reserves each part's tree-support first-layer reach on plates with tree support | Fewer "Conflicts of G-code paths … layer 0" stops ([Tree Supports](15-support-tab.md#tree-supports)) |
| 96 | Calibration labels sized for nozzles from 0.6 mm | PA and flow labels legible on large nozzles |
| 97 | Retraction-tower notches at each band start | Read the length by counting notches |
| 99 | A sunk object stays sunk when a part, negative part, modifier or support blocker is added from the right-click menu | Band tests ([BAND01](24-benchy-inspection-and-measurement.md#band01-production-part-band-ab)) and blockers keep the part's Z; still check it, since mesh repair re-drops a sunk object |
| 101 | Cancel at the save prompt stops every test | Removes the Cancel known issue |
| 107 | Tests print from the slot whose filament holds their changes; PA Pattern uses its own filament | Removes the filament-1 and slot-1 traps |
| 110 | **Used filament compensation** scales filament estimates only (CORE One INDX profiles 0.955) | Weigh against the G-code's extrusion, not the estimate; a changed estimate is not a changed extrusion |
| 112–116 | New options ported from PrusaSlicer, all off by default: graded overhang fan, consistent-surface cooling, per-filament infill speed caps, speed over bridges and support interfaces, short travel acceleration | Off, the G-code is unchanged; no field print has tested them yet |
| 123 | Organic supports: short trunks under low overhangs stay narrow | Recheck organic-support results on low overhangs |
| 125 | Tool changers: de-retraction spread over the purge start (on by default), no travel back across the tower, tower travels retract | Recheck tool-change starts and tower strings |

The rows from PR 54 to PR 101 are first in Preview 7, and the rows from PR 107
on are first in Preview 8. Pull requests are in the
[Tinman repository](https://github.com/Tinman-FP/Tinman/pulls?q=is%3Apr+is%3Amerged).

## New Controls Do Not Replace the Tuning Order

New settings are tempting during a stalled tune. Leave unrelated
transformations (plugins, textured geometry, color mixing, new infill options,
belt printing, parallel multi-tool printing) out of a baseline. For intentional
use, record versions, generated geometry, tool mapping and mode, then validate
a representative part.

On multi-tool printers, a scalar setting inherited across nozzle variants is
shared: selecting another nozzle does not prove each value was tuned for it.

Tinman Preview 8's PrusaSlicer ports follow the same rule. All but the prime
tower's de-retraction spread are off by default, and with them off the G-code
is unchanged. No field print had tested any of them when this edition was
written, so the chapters that describe them give the control and a test
method, not a value. Switch one on as a single change against the same part
sliced without it.

## Saving a Calibration Is Not Saving Its Schedule

A tower calibration's ramp (its start, end and step) lives in memory, not in
the project file. Reopening a saved temperature, max-flowrate, PA-tower,
retraction or VFA project restores the model and presets but slices it at a
single value. PA Pattern and flow-ratio coupons keep their values in the
project. This was confirmed in Tinman's source on 2026-11-21, no later change
touched it, and it was seen in field runs: a reopened PA test sliced at one
constant PA, and a reopened retraction tower at one length throughout.

Keep the audited G-code with the specimen. To repeat a test, generate it again
from the Calibration menu and check the preview before printing.

## Revalidate Toolpaths, Not Only Entered Values

Several upstream changes alter what an unchanged preset produces:

- Wall ordering and outline consistency can change. Compare perimeter count,
  direction, width, and order before interpreting a surface change as a new
  flow optimum. Sources: [narrow walls, 16174](https://github.com/OrcaSlicer/OrcaSlicer/pull/16174)
  and [outline consistency, 15316](https://github.com/OrcaSlicer/OrcaSlicer/pull/15316).
- Overhang speed/fan targeting and bridge-flow re-slicing can change the
  effective experiment. Inspect feature types, speed, cooling, and deposited
  flow in the affected region; test bridges as well as ordinary walls.
  Sources: [overhang targeting, 15945](https://github.com/OrcaSlicer/OrcaSlicer/pull/15945)
  and [bridge-flow invalidation, 15626](https://github.com/OrcaSlicer/OrcaSlicer/pull/15626).
- Support-interface behavior can change. Recheck layer count, material, contact
  gap, and removal quality before trusting an old support result.
  Source: [support interfaces, 14678](https://github.com/OrcaSlicer/OrcaSlicer/pull/14678).
- OrcaSlicer 2.5.2 and 2.5.3 change bridges at low flow, overhang speed at
  height-range boundaries, and walls under expanded top surfaces (see
  [the table above](#orcaslicer-252-and-253-for-tuners)). Tinman Preview 8 has
  none of these, so the same profile in the two applications is two different
  experiments.
- Tinman Preview 8 changes two toolpaths with no setting: the prime-tower
  sequence on tool changers (PR 125) and organic tree trunks under low
  overhangs (PR 123). Recheck tool-change starts, tower strings and organic
  supports from Preview 7 or older.

Keep old specimens and G-code as evidence; regenerate new work. Do not change
five profile values to compensate for one changed toolpath.

## Re-slice and Compare After Every Update

The field runs used one simple habit after every new build: re-slice the last
completed test in the new build and compare the executable G-code with the old
file. Twice during the K2 Plus run the comparison was identical apart from
timestamps and one comment, so the next result could be compared with the old
ones. Had it differed, the difference would have been explained first.

Compare the files as text, with a diff tool, not in Tinman's G-code viewer:
viewing a file resets the flush multiplier for later multi-material plates
([table above](#orcaslicer-252-and-253-for-tuners)). If you did open one,
restore the multiplier in **Flushing volumes** before slicing.

Some differences are known and are not a change to your profile:

| Difference | Cause | Build |
| --- | --- | --- |
| Z lifts on the first travels differ between two slices of the same project | **Lift Z enforcement** Top Only or Top and Bottom lifts at random there | Tinman Preview 8 and older; fixed in OrcaSlicer 2.5.3 |
| A `TINMAN_OBJECT_OVERRIDES` comment section appears | object overrides are now listed | Tinman Preview 7 and later |
| Filament length, weight or cost in the header changes, with identical moves | **Used filament compensation** in the printer profile | Tinman Preview 8 (CORE One INDX profiles) |
| Tool-change park height or retraction changes on a multi-tool printer | old builds used the printer's values after an edit (PR 60) | fixed in Tinman Preview 7 |
| Tool-change de-retraction and prime-tower travels change | new tool-changer tower sequence (PR 125) | Tinman Preview 8 |

On printers that change settings at start, compare the printer's live state
too. The last command wins: a printer's own start routine, or a tool command's
macro, can replace a value the slicer sent (see
[SLICE02](#slice02-t-order-check)).

## Slice-Only Checks

Two bugs in Tinman Preview 8, both fixed in OrcaSlicer 2.5.3 but not yet in
Tinman, can corrupt an experiment without a warning. Each shows in the sliced
file, so it can be caught before anything is printed.

### SLICE01: Bridge-Flow Cliff Check

**When and why.** A bridge flow ratio below 1 asks for less material per
millimetre. At a fixed layer height the slicer delivers it by narrowing the
line. Once the narrowed line would be no wider than it is tall, the slicer
models it as a round strand instead, and in Tinman Preview 8 (as in OrcaSlicer
up to 2.5.2) an arithmetic error gives that strand only a quarter of the
requested cross-section. A bridge-flow sweep that crosses this point shows a
sudden collapse that is a slicer artefact, not material behaviour.

The ratio where this happens, the *cliff ratio* r\*, depends only on the layer
height h and the line width w of the feature (for bridges, **Line width >
Bridge**; 0 there means the internal solid infill width):

```text
r* = 0.785 / (w/h - 0.215)        (0.785 = pi/4)
```

| h / w | 0.4 | 0.5 | 0.6 | 0.7 | 0.75 | 0.8 | 0.9 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| r\* | 0.34 | 0.44 | 0.54 | 0.65 | 0.70 | 0.76 | 0.88 |

At layers half the line width the cliff is at 0.44, below any ordinary bridge
flow. Tall draft or strength layers move it into the tuning range: 0.28 mm
layers with 0.4 mm lines put it at 0.65, and 0.45 mm layers with 0.6 mm lines
at 0.70. The bug affects external bridges and overhang walls printed with
**Thick external bridges** off (the default), and support bottom interfaces
with thick bridges off or a zero-gap bottom interface. Internal bridges are
thick by default and take another path, which is unaffected.

Run the check before a bridge-flow sweep, or before using a profile, whose
bridge flow is at or near r\* with thick bridges off.

**The model and settings.** The part or test you intend to print, for example
**Calibration > Tuning Guide tests > Cooling and bridges**, sliced once at each
bridge flow you plan to use. Hold everything else fixed. Nothing is printed.

**Procedure.**

1. Compute r\* from your layer height and the bridge's line width. If every
   ratio you plan is clearly above it, the check passes; stop here.
2. Otherwise slice at the lowest planned ratio and at the next one above it.
3. In the preview, select the volumetric flow (or line width) view and read the
   same bridge line in both slices. Alternatively, compare the extrusion per
   millimetre (E ÷ length) of that bridge move in the two G-code files.

**Pass marks.**

| Result | Reading |
| --- | --- |
| Pass | the bridge's flow changes in proportion to the ratio between the two slices (0.60 → 0.50 gives about five-sixths of the flow) |
| Fail | at one step the flow drops to about a quarter of what proportion predicts, and the line shows as a thin strand |

These marks come from the arithmetic, not from prints.

**If it fails.** Keep the bridge flow above r\*, or turn **Thick external
bridges** on, until Tinman includes OrcaSlicer 2.5.3's fix. Thick bridges
change the bridge itself, so treat that as its own one-variable step (see
[Bridge Controls](06-cooling-and-retraction.md#bridge-controls)). Discard any
printed result from a step below r\*.

**Evidence and limits.** Derived from OrcaSlicer pull request
[17643](https://github.com/OrcaSlicer/OrcaSlicer/pull/17643) and checked
against Tinman's source at Preview 8, which still has the old formula. The
pull request's own examples, a 0.4 mm nozzle at 100 % bridge width, reach the
cliff at about 0.88 with 0.36 mm layers and 0.70 with 0.3 mm layers. No field
result in this guide is affected: the K2 Plus bridge tests (0.6 mm nozzle,
0.24 mm layers, bridge flow 0.85) sat far above their cliff of 0.34. The
Qidi Plus4 ABS run used thick bridges; its PPS-CF profile ended with them off,
but bridge flow 0.85 at 0.16 mm layers was also far above its cliff. No field run has crossed the cliff, so the
check has not yet been seen to fail on a real profile.

### SLICE02: T-Order Check

**When and why.** On many multi-slot printers a tool command (`T0`, `T1` …)
runs a printer macro, and some of those macros set the nozzle temperature,
and possibly PA, from the printer's own filament data. Creality's CFS on the
K2 and K1C does this for temperature. The last command wins, so a slicer value
written *before* the tool command is lost.

Tinman Preview 8 writes in that order in one case: a non-Bambu printer whose
profile has two or more filaments, on a plate that prints only from filament 1.
It writes the filament start G-code and the PA command first, then `T0`. Every
other tool change writes the `T` command first. OrcaSlicer 2.5.3 writes `T0`
first, and on single-extruder multi-material printers without a prime tower it
adds an `M104` after it. A test's own PA steps later in the file still apply,
but the first layers can run at the printer's temperature until the slicer's
next `M104`, which never comes if the first-layer and other-layer temperatures
are equal.

Run the check once for each printer profile with several filament slots, and
again whenever a test or part prints only from slot 1 on such a printer. Since
Preview 8 a calibration test opened from slot 1 prints only from slot 1; on
older builds the PA Pattern recipe put the filament there.

**The model and settings.** Any plate that prints only from filament 1, sliced
with your normal printer profile. Nothing is printed; the optional live check
uses an ordinary print.

**Procedure.**

1. Slice and export the G-code.
2. In a text editor, find the first tool command (normally `T0`).
3. Note where the filament start G-code, the PA command
   (`SET_PRESSURE_ADVANCE`, `M900` or `M572`) and the nozzle temperature
   commands (`M104`, `M109`) sit relative to it.
4. Find out whether the printer's tool-command macro sets temperature or PA:
   read the macro (on Klipper, the printer configuration) or the maker's
   documentation. If you can't tell, check live: at the start of a print from
   slot 1, compare the printer's target nozzle temperature with the
   filament's.

**Pass marks.**

| Result | Reading |
| --- | --- |
| Pass | `T0` comes before the slicer's temperature and PA commands; or they are sent again after it, before the first extrusion; or the printer's macro sets neither |
| Fail | the filament start G-code and PA come before `T0`, nothing sends them again after it, and the macro sets temperature or PA (or the live target differs from the filament's) |

**If it fails.** Print from another slot: in Preview 8, open that slot's
filament from its edit button and create the test again. Otherwise wait for a
Tinman build with the OrcaSlicer 2.5.3 fix. Don't change the filament's
temperature or PA to make up for it.

**Evidence and limits.** From OrcaSlicer issue
[14753](https://github.com/OrcaSlicer/OrcaSlicer/issues/14753) (Creality CFS on
the K2 and K1C replaced the slicer's temperature), the fix in pull request
[14763](https://github.com/OrcaSlicer/OrcaSlicer/pull/14763), and Tinman's
source at Preview 8. No field report in this guide shows the symptom: the K2
Plus tuning prints ran from filament 4 and took the ordinary path (a PCTG
temperature tower on 2026-11-20 printed its bands as exported). Which other
firmware acts on a tool command this way (Prusa tool changers, Klipper
tool-changer macros, the Qidi Box) is unverified; one check per printer would
settle it. Profiles with only one filament configured write no `T0` and are not
affected.

## Profiles Across Updates

Tuned profiles usually inherit from a printer or process preset that came with
the slicer. Updates can move or remove those parents.

- **Back up first.** Copy your user profiles (and the printer and process
  presets they inherit from) before installing a new build.
- **Check the parents after updating.** A profile whose parent is gone does not
  load, or loads with defaults. Before Tinman PR 32, updating a vendor's
  bundle deleted presets that user profiles depended on; current Tinman keeps
  them in a local layer.
- **Bundles can also change stock values under you.** If a tuned filament does
  not set its own retraction, a newer printer bundle with a different stock
  retraction changes the filament's effective retraction. Set the values that
  matter in your own profile.
- **A bundle's version number identifies its content only within one
  application.** Tinman and OrcaSlicer can ship different files under the same
  number: Tinman's Prusa bundle `02.04.00.20` still has the CORE One overhang
  speeds in the old slots that OrcaSlicer's `02.04.00.20` corrected.
- **Command-line slicing resolves parents differently.** In one run, slicing
  from the command line with only user presets available silently fell back
  to default walls, widths and layer heights. Writing the important values into
  the tuned process explicitly fixed it. Compare a CLI slice with a GUI slice
  before trusting either. Since Tinman Preview 7 the command line's
  `result.json` names the preset file and any parent it could not resolve. If
  you flatten presets yourself, resolve `inherits` only within the preset's own
  vendor folder, as Tinman does: many vendors use the same parent names, and a
  lookup across all of them differed from the GUI in 32 keys in one CORE One L+
  run.
- **Migration.** **Help > Migrate Filament Presets** repairs filament
  compatibility after making a backup. Reselect the migrated preset and verify
  its effective settings. Never substitute a similar generic material for a
  missing machine-specific tune.

Sources: [migration, 16367](https://github.com/OrcaSlicer/OrcaSlicer/pull/16367),
[follow-up, 16523](https://github.com/OrcaSlicer/OrcaSlicer/pull/16523),
[filament identity, 15513](https://github.com/OrcaSlicer/OrcaSlicer/pull/15513),
[CLI loading, 15438](https://github.com/OrcaSlicer/OrcaSlicer/pull/15438),
[CORE One overhang slots, 17605](https://github.com/OrcaSlicer/OrcaSlicer/pull/17605).

## A Controlled Upgrade Procedure

1. Back up application identity, profiles and parents, a representative project,
   final G-code, and accepted evidence. Keep a rollback.
2. Record the new tag/source revision and actual data directory. Confirm that
   a second installed copy is not the app you launched.
3. Select the physical machine, installed nozzle, process, and filament
   explicitly in a fresh project. Compare against your saved profiles; copied
   data is not necessarily current.
4. Recheck after project imports, device sync, calibration generation, and
   reopening, and after viewing any G-code file on a multi-material printer
   (flush multiplier). Record object overrides and intentional test limits.
5. Re-slice an unchanged control. Compare tools, geometry, speeds, volumetric
   limits, PA, retraction, temperatures, fans, and start/end commands. Profile
   names alone are not the comparison. Run the
   [slice-only checks](#slice-only-checks) that apply to your printer.
6. Repeat tests affected by changed behavior. Finish with a cooled, measured
   functional part. Retain the old tune until the new result passes; an
   application upgrade alone does not justify changing its numerical values.
7. Promote the actual tested candidate. Retire only the superseded preset for
   that machine/nozzle/material/purpose, preserving dependencies and history.

Use [profile integrity](20-profile-integrity-and-experimental-resets.md) and the
[release checklist](../templates/profile-release-checklist.md) to record the
decision. A cosmetic version change requires identity verification; a changed
generator or planner requires evidence appropriate to its affected behavior.
