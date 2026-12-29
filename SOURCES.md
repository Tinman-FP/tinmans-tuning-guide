# Sources and Further Reading

This guide favors official documentation and well-documented experimental work.
Pages can change over time, so record the access date when using a source for a
formal experiment or publication.

Last source review: 2026-12-23, with three Tinman changes added on 2026-12-29.

## December 29, 2026 Additions

Edition 1.4.0 adds these to the review below. All three are in Tinman's `main`
branch and in no release yet.

- Tinman pull requests [209](https://github.com/Tinman-FP/Tinman/pull/209)
  (adaptive hole compensation, HOLE02) and
  [212](https://github.com/Tinman-FP/Tinman/pull/212) (adaptive boss
  compensation, BOSS02): chapter 07. Both were checked in the G-code; neither
  plate had been printed.
- Tinman pull request [186](https://github.com/Tinman-FP/Tinman/pull/186), which
  merged OrcaSlicer 2.5.4 on 2026-12-25: chapters 04, 06, 12, 15, 19, 21, 22 and
  25. The OrcaSlicer
  changes listed in chapter 21 were each found in Tinman's history. Tinman's
  other changes after pull request 178 are not covered in this edition.

## December 23, 2026 Review

The additions since edition 1.3.0 were checked against these sources on
2026-12-23.

**Tinman.**

- [Tinman Preview 9](https://github.com/Tinman-FP/Tinman/releases/tag/v2026.12.14-preview.9)
  (`v2026.12.14-preview.9`, source revision `5c18e3cbde`), the newest release
  and the build this guide now describes. It has pull requests 128 to 142.
  "After Preview 9" in this guide means Tinman's `main` branch up to pull
  request 178, which is in no release yet. Both are on the OrcaSlicer 2.5.1 base.
- *Upstream fixes now in Tinman:* [130](https://github.com/Tinman-FP/Tinman/pull/130),
  [131](https://github.com/Tinman-FP/Tinman/pull/131) (bridge-flow cliff),
  [132](https://github.com/Tinman-FP/Tinman/pull/132) (`T` command order, Top
  Only lift), [133](https://github.com/Tinman-FP/Tinman/pull/133) (overhang
  speeds), [134](https://github.com/Tinman-FP/Tinman/pull/134) (Max flowrate
  first loop, Type 1 tower prime volume) and
  [135](https://github.com/Tinman-FP/Tinman/pull/135) (flush multiplier,
  compatible printers): chapters 03, 06, 09, 14, 16, 20–22 and 25.
- *Calibration:* [129](https://github.com/Tinman-FP/Tinman/pull/129) (Prusa line
  length), [147](https://github.com/Tinman-FP/Tinman/pull/147) (a test's
  schedule is saved in the project), [160](https://github.com/Tinman-FP/Tinman/pull/160)
  (PA Pattern outline), [164](https://github.com/Tinman-FP/Tinman/pull/164) (fins
  to 65°), [166](https://github.com/Tinman-FP/Tinman/pull/166) and
  [167](https://github.com/Tinman-FP/Tinman/pull/167) (adaptive PA and adaptive
  layer height): chapters 01, 04, 06, 12, 23 and 25.
- *Cooling, brims and size:* [136](https://github.com/Tinman-FP/Tinman/pull/136)
  (Max layer time step), [141](https://github.com/Tinman-FP/Tinman/pull/141)
  (brim follows the compensated outline on Prusa) and
  [151](https://github.com/Tinman-FP/Tinman/pull/151) (X-Y compensation on
  painted objects): chapters 08, 12 and 17.
- *Several tools or nozzles:* [161](https://github.com/Tinman-FP/Tinman/pull/161),
  [162](https://github.com/Tinman-FP/Tinman/pull/162) and
  [173](https://github.com/Tinman-FP/Tinman/pull/173) (prime tower),
  [168](https://github.com/Tinman-FP/Tinman/pull/168) (lift at a tool change),
  [169](https://github.com/Tinman-FP/Tinman/pull/169) and
  [171](https://github.com/Tinman-FP/Tinman/pull/171) (mixed nozzle sizes):
  chapters 16, 20 and 23.
- *Sending and names:* [137](https://github.com/Tinman-FP/Tinman/pull/137) and
  [145](https://github.com/Tinman-FP/Tinman/pull/145) (binary G-code),
  [138](https://github.com/Tinman-FP/Tinman/pull/138) (upload reply limit),
  [149](https://github.com/Tinman-FP/Tinman/pull/149),
  [153](https://github.com/Tinman-FP/Tinman/pull/153),
  [155](https://github.com/Tinman-FP/Tinman/pull/155),
  [156](https://github.com/Tinman-FP/Tinman/pull/156),
  [157](https://github.com/Tinman-FP/Tinman/pull/157) and
  [158](https://github.com/Tinman-FP/Tinman/pull/158) (material slots),
  [159](https://github.com/Tinman-FP/Tinman/pull/159) (Name on printer) and
  [163](https://github.com/Tinman-FP/Tinman/pull/163) (sliced files): chapters
  20, 22 and 23.
- *Other:* [128](https://github.com/Tinman-FP/Tinman/pull/128) (preset generator
  widths), [144](https://github.com/Tinman-FP/Tinman/pull/144) (assistant adds
  parts), [146](https://github.com/Tinman-FP/Tinman/pull/146) (repeat slices
  match), [172](https://github.com/Tinman-FP/Tinman/pull/172),
  [174](https://github.com/Tinman-FP/Tinman/pull/174),
  [176](https://github.com/Tinman-FP/Tinman/pull/176),
  [177](https://github.com/Tinman-FP/Tinman/pull/177) and
  [178](https://github.com/Tinman-FP/Tinman/pull/178) (fiber tools), and
  [175](https://github.com/Tinman-FP/Tinman/pull/175) (empty U1 feeder): chapters 16,
  18, 23 and 27.

**Other slicers.**

- [OrcaSlicer 2.5.4](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/v2.5.4)
  (2026-12-14), the latest release at review time: its release notes, and its
  source compared with 2.5.3 and with Tinman's `main` branch at pull request 178.
  None of its changes is in Tinman. The stock-profile and preset rows in
  chapter 21 rest on [17760](https://github.com/OrcaSlicer/OrcaSlicer/pull/17760), [17909](https://github.com/OrcaSlicer/OrcaSlicer/pull/17909), [18006](https://github.com/OrcaSlicer/OrcaSlicer/pull/18006),
  [18109](https://github.com/OrcaSlicer/OrcaSlicer/pull/18109), [18254](https://github.com/OrcaSlicer/OrcaSlicer/pull/18254), [18277](https://github.com/OrcaSlicer/OrcaSlicer/pull/18277), [18278](https://github.com/OrcaSlicer/OrcaSlicer/pull/18278)
  and [18331](https://github.com/OrcaSlicer/OrcaSlicer/pull/18331). The same comparison added two fixes to the 2.5.2 and
  2.5.3 table: [17276](https://github.com/OrcaSlicer/OrcaSlicer/pull/17276) (U1 rod height) and [17731](https://github.com/OrcaSlicer/OrcaSlicer/pull/17731)
  (staggered seams).
- [PrusaSlicer 3.0.0-beta1](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-beta1)
  (2026-12-16): its release notes only. PrusaSlicer 2.9.8 was still the latest
  stable release.

**Field evidence.** New results come from the guide's own tuning runs and
production prints, 2026-12-12 to 2026-12-23, on the CORE One+ INDX, CORE One L+,
Qidi Plus4, K2 Plus and Snapmaker U1. They are setup-specific evidence, not
general recommendations. Mixed nozzle sizes, the two adaptive tests and Max layer
time step had no graded print at review time.

## December 12, 2026 Review

Edition 1.3.0 was checked against these sources on 2026-12-12.

**Tinman releases.**

- [Tinman Preview 8](https://github.com/Tinman-FP/Tinman/releases/tag/v2026.12.12-preview.8)
  (`v2026.12.12-preview.8`, source revision `bbc4a439a2`), the build this
  edition describes, and [Tinman Preview 7](https://github.com/Tinman-FP/Tinman/releases/tag/v2026.12.10-preview.7)
  (`v2026.12.10-preview.7`, source revision `3687da71bb`), the release before
  it. Both are on the OrcaSlicer 2.5.1 base. Setting names, defaults and test
  behaviour new in this edition were read from the Preview 8 source.

**Tinman pull requests**, by topic. Pull requests 54 to 104 are first in
Preview 7, and 107 to 126 in Preview 8.

- *Tuning Guide tests:* [59](https://github.com/Tinman-FP/Tinman/pull/59),
  [61](https://github.com/Tinman-FP/Tinman/pull/61),
  [73](https://github.com/Tinman-FP/Tinman/pull/73),
  [74](https://github.com/Tinman-FP/Tinman/pull/74) and
  [78](https://github.com/Tinman-FP/Tinman/pull/78): the
  **Calibration > Tuning Guide tests** entries, VAL01's spread layout, and
  support off on every test object.
- *Calibration tests:* [56](https://github.com/Tinman-FP/Tinman/pull/56) and
  [57](https://github.com/Tinman-FP/Tinman/pull/57) (a test keeps the
  process's wider brim), [67](https://github.com/Tinman-FP/Tinman/pull/67)
  (temperature tower ranges), [84](https://github.com/Tinman-FP/Tinman/pull/84)
  and [85](https://github.com/Tinman-FP/Tinman/pull/85) (PA Tower and PA
  Pattern speed caps), [96](https://github.com/Tinman-FP/Tinman/pull/96)
  (labels for 0.6 mm nozzles), [97](https://github.com/Tinman-FP/Tinman/pull/97)
  (retraction-tower notches), [101](https://github.com/Tinman-FP/Tinman/pull/101)
  (Cancel stops a test) and [107](https://github.com/Tinman-FP/Tinman/pull/107)
  (tests print from the edited filament's slot): chapters 02–06, 17, 21 and 25.
- *G-code audit and warnings:* [58](https://github.com/Tinman-FP/Tinman/pull/58)
  (the `TINMAN_OBJECT_OVERRIDES` section), [94](https://github.com/Tinman-FP/Tinman/pull/94)
  (floating-region warning) and [98](https://github.com/Tinman-FP/Tinman/pull/98)
  (long-layer warning): chapters 06, 09, 15, 17 and 25.
- *Dimensions:* [76](https://github.com/Tinman-FP/Tinman/pull/76) (which
  filaments the shrinkage check compares) and
  [80](https://github.com/Tinman-FP/Tinman/pull/80) (shrinkage accepts `%`):
  chapters 07 and 15.
- *Profiles, projects and tool changes:* [54](https://github.com/Tinman-FP/Tinman/pull/54)
  (transfer or discard; the Flow ratio dialog's arithmetic),
  [60](https://github.com/Tinman-FP/Tinman/pull/60) (tool-change G-code keeps
  filament overrides), [62](https://github.com/Tinman-FP/Tinman/pull/62)
  (command-line `result.json`), [66](https://github.com/Tinman-FP/Tinman/pull/66),
  [68](https://github.com/Tinman-FP/Tinman/pull/68),
  [77](https://github.com/Tinman-FP/Tinman/pull/77) and
  [82](https://github.com/Tinman-FP/Tinman/pull/82) (project copies and
  slots), [81](https://github.com/Tinman-FP/Tinman/pull/81) (quit and
  unsaved-changes answers logged), [120](https://github.com/Tinman-FP/Tinman/pull/120)
  (project backups) and [124](https://github.com/Tinman-FP/Tinman/pull/124)
  (presets generated from PrusaSlicer 3.0): chapters 05, 09, 20, 21 and 23.
- *Support, painting and arrange:* [95](https://github.com/Tinman-FP/Tinman/pull/95)
  (tree-support reach at auto spacing), [99](https://github.com/Tinman-FP/Tinman/pull/99)
  (sunk objects stay sunk), [117](https://github.com/Tinman-FP/Tinman/pull/117)
  (Height Range painting, 0.1 mm brush) and
  [123](https://github.com/Tinman-FP/Tinman/pull/123) (organic trunks under
  low overhangs): chapters 08, 15, 21 and 24.
- *Settings ported from PrusaSlicer, not yet printed in any field run:*
  [110](https://github.com/Tinman-FP/Tinman/pull/110) (used filament
  compensation), [112](https://github.com/Tinman-FP/Tinman/pull/112)
  (per-filament infill speed caps), [113](https://github.com/Tinman-FP/Tinman/pull/113)
  (short travel acceleration), [114](https://github.com/Tinman-FP/Tinman/pull/114)
  (speeds over bridges and support interfaces),
  [115](https://github.com/Tinman-FP/Tinman/pull/115) (graded overhang fan),
  [116](https://github.com/Tinman-FP/Tinman/pull/116) (cooling slowdown logic)
  and [125](https://github.com/Tinman-FP/Tinman/pull/125) (prime-tower
  de-retraction spread on tool changers): chapters 03, 06, 08, 11, 13–16, 19
  and 22. The PrusaSlicer vendor values the chapters quote ("PrusaSlicer ships
  …") are as these pull requests report them; they are not guide results.
- *Application:* [86](https://github.com/Tinman-FP/Tinman/pull/86) (settings
  search), [89](https://github.com/Tinman-FP/Tinman/pull/89) (update check),
  [100](https://github.com/Tinman-FP/Tinman/pull/100),
  [104](https://github.com/Tinman-FP/Tinman/pull/104) and
  [109](https://github.com/Tinman-FP/Tinman/pull/109) (AI assistant control),
  [108](https://github.com/Tinman-FP/Tinman/pull/108) (stalled uploads),
  [111](https://github.com/Tinman-FP/Tinman/pull/111) (PrusaSlicer 3
  projects), [118](https://github.com/Tinman-FP/Tinman/pull/118) (preview
  legend memory), [121](https://github.com/Tinman-FP/Tinman/pull/121)
  (starred settings), [122](https://github.com/Tinman-FP/Tinman/pull/122) and
  [126](https://github.com/Tinman-FP/Tinman/pull/126) (preset lists):
  chapters 20, 21 and 23.

**OrcaSlicer.**

- [OrcaSlicer 2.5.2](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/v2.5.2)
  (2026-11-21) and [OrcaSlicer 2.5.3](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/v2.5.3)
  (2026-11-28, the latest release at review time), reviewed for differences
  from the 2.5.1 base. None of their fixes was in Tinman Preview 8; Preview 9 has
  several. They are the
  basis for [OrcaSlicer 2.5.2 and 2.5.3 for Tuners](guide/21-slicer-upgrades-and-calibration-changes.md#orcaslicer-252-and-253-for-tuners)
  and the [Known Issues](guide/25-running-tinman-calibrations.md#known-issues-in-current-builds)
  tables.
- In 2.5.2: [17699](https://github.com/OrcaSlicer/OrcaSlicer/pull/17699)
  (Max flowrate first loop), [17597](https://github.com/OrcaSlicer/OrcaSlicer/pull/17597)
  (only one wall on top), [17424](https://github.com/OrcaSlicer/OrcaSlicer/pull/17424)
  (Type 1 tower prime volume), [17599](https://github.com/OrcaSlicer/OrcaSlicer/pull/17599)
  and [17600](https://github.com/OrcaSlicer/OrcaSlicer/pull/17600) (Arachne
  regions), [17630](https://github.com/OrcaSlicer/OrcaSlicer/pull/17630)
  (smoothed infill and Klipper hosts), [17605](https://github.com/OrcaSlicer/OrcaSlicer/pull/17605)
  (CORE One overhang speed slots) and [17700](https://github.com/OrcaSlicer/OrcaSlicer/pull/17700)
  (Tree Hybrid first layer kept on the bed).
- In 2.5.3: [17643](https://github.com/OrcaSlicer/OrcaSlicer/pull/17643)
  (bridge-flow cliff), [14763](https://github.com/OrcaSlicer/OrcaSlicer/pull/14763)
  and issue [14753](https://github.com/OrcaSlicer/OrcaSlicer/issues/14753)
  (`T` command order), commit [97d9881](https://github.com/OrcaSlicer/OrcaSlicer/commit/97d9881a50a4bc7d00442d5e52bef8a53483dc71)
  (flush multiplier after viewing G-code), [17949](https://github.com/OrcaSlicer/OrcaSlicer/pull/17949)
  (Top Only lift), [16861](https://github.com/OrcaSlicer/OrcaSlicer/pull/16861)
  (overhang speed after skipped layers), [17770](https://github.com/OrcaSlicer/OrcaSlicer/pull/17770)
  and [17833](https://github.com/OrcaSlicer/OrcaSlicer/pull/17833)
  (compatible printers kept) and [17746](https://github.com/OrcaSlicer/OrcaSlicer/pull/17746)
  (preview PA readout).
- On the development branch, in no release (read 2026-12-12):
  [17540](https://github.com/OrcaSlicer/OrcaSlicer/pull/17540),
  [17535](https://github.com/OrcaSlicer/OrcaSlicer/pull/17535),
  [17534](https://github.com/OrcaSlicer/OrcaSlicer/pull/17534),
  [16982](https://github.com/OrcaSlicer/OrcaSlicer/pull/16982),
  [16299](https://github.com/OrcaSlicer/OrcaSlicer/pull/16299),
  [17621](https://github.com/OrcaSlicer/OrcaSlicer/pull/17621) with commit
  `bff0641b28`, [18038](https://github.com/OrcaSlicer/OrcaSlicer/pull/18038),
  [18278](https://github.com/OrcaSlicer/OrcaSlicer/pull/18278),
  [17994](https://github.com/OrcaSlicer/OrcaSlicer/pull/17994) and
  [17353](https://github.com/OrcaSlicer/OrcaSlicer/pull/17353): the watch list
  in [Coming Upstream](guide/21-slicer-upgrades-and-calibration-changes.md#coming-upstream-unreleased).
- OrcaSlicer's repository moved from `SoftFever/OrcaSlicer` to
  `OrcaSlicer/OrcaSlicer`; old links redirect.

**Field evidence.** The new field results, tests and worked examples come
from the guide's tuning runs, 2026-11-21 to 2026-12-12, on the K2 Plus,
CORE One+ INDX, CORE One L+, Qidi Plus4 and Snapmaker U1: photographs,
caliper readings, sliced G-code and decisions. They are setup-specific
evidence, not general recommendations; each chapter names the printer,
nozzle, material and date behind a result.

## December 2, 2026 Addition

- Bambu Lab Wiki, [Identify and fix first layer issues with a test print](https://wiki.bambulab.com/en/knowledge-sharing/identify-and-fix-first-layer-issues-with-a-test-print),
  consulted 2026-12-02: a 0.2 mm cube scaled to the bed as a whole-plate first
  layer check. Basis for the method in [Full-Bed First Layer Test](guide/01-foundations.md#full-bed-first-layer-test).
- Tinman pull request [73](https://github.com/Tinman-FP/Tinman/pull/73): the
  **Full-bed first layer** item on the Calibration menu.

## November 21, 2026 Review

- [Tinman source](https://github.com/Tinman-FP/Tinman) at `main` revision
  `baf3f00dfe`: the Calibration menu, dialogs, generators and G-code output
  described in [Running Tinman's Calibration Tests](guide/25-running-tinman-calibrations.md).
  Behavior statements in that chapter were checked against this source.
- Tinman pull requests [20](https://github.com/Tinman-FP/Tinman/pull/20)
  (OrcaSlicer 2.5.1 base), [32](https://github.com/Tinman-FP/Tinman/pull/32)
  (presets kept across vendor updates), [45](https://github.com/Tinman-FP/Tinman/pull/45)
  (names with `|` on macOS) and [53](https://github.com/Tinman-FP/Tinman/pull/53)
  (retraction-tower bands and PA Pattern tags).
- [OrcaSlicer 2.5.1 release](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/v2.5.1)
  and the [OrcaSlicer releases list](https://github.com/OrcaSlicer/OrcaSlicer/releases).
- 3D-Fuel, [Developing Pro PCTG settings for a printer without a PCTG profile](https://support.3dfuel.com/hc/en-us/articles/33676470547095)
  (nozzle `250-280 C`, low part-cooling fan) and
  [How to get the best printing experience with Pro PCTG](https://3dfuel.com/blogs/news/how-to-get-the-best-printing-experience-with-pro-pctg),
  consulted 2026-11-21 for the PCTG field results.
- The field results in chapters 02-10 and [Worked Examples](guide/26-worked-examples.md)
  come from the guide's own tuning records (photographs, caliper readings,
  sliced G-code and decisions) for a Creality K2 Plus, a Prusa CORE One+ INDX
  and CORE One L+, a Qidi Plus4 and a Snapmaker U1, November 2026. They are
  setup-specific evidence, not general recommendations.

## 3DBenchy Official References - October 22, 2026

- [Creative Tools: geometric feature descriptions](https://www.3dbenchy.com/features/).
- [Official nominal dimensions and measurement drawings](https://www.3dbenchy.com/dimensions/).
- [Official generic FFF print settings](https://www.3dbenchy.com/3d-print/).
- [Official model license and creator attribution](https://www.3dbenchy.com/license/).

Reviewed 2026-10-22 for the [Benchy inspection chapter](guide/24-benchy-inspection-and-measurement.md).
These pages supply design references, not a numerical grading scale or universal
acceptance tolerances. The chapter's evidence categories and foundation decision
rules are this guide's operational interpretation, not an official endorsement.
No third-party drawings or model files are reproduced in that addition.
The original inspection/dimension schematics paraphrase the cited facts and
are independently drawn, not copied from official website illustrations.

## Product-Specific Conditioning Reference - October 22, 2026

- [Elegoo PET-CF specifications](https://www.elegoo.com/products/pet-cf):
  drying before use, 80 +/- 5 C for 8 hours; nozzle 260-290 C, bed 90-110 C,
  chamber 45-60 C. Product/spool/dryer limits still govern safe application.

The conditioning chapter's October 22 field case separates a possible
moisture contribution from an established cause and records an unresolved
285-265 C diagnostic. Manufacturer guidance is not proof of the cause of a
photographed defect. Earlier 255 C field evidence remains explicitly historical.

## Prusa Research

- [Extrusion multiplier calibration](https://help.prusa3d.com/article/extrusion-multiplier-calibration_2257)
- [Drying filament](https://help.prusa3d.com/article/drying-filament_332086)
- [Warping](https://help.prusa3d.com/article/warping_2011)
- [ABS material guide](https://help.prusa3d.com/article/abs_2058)
- [Under-extrusion](https://help.prusa3d.com/article/under-extrusion_2007)
- [Calibration index](https://help.prusa3d.com/category/calibration_199)
- [CORE One, CORE One L, and CORE One INDX belt alignment and tension](https://help.prusa3d.com/article/adjusting-belt-tension-core-one-core-one-indx-core-one-l_845048)
- [CORE One L+ belts upgrade](https://help.prusa3d.com/guide/3-belts-upgrade_1178740)
- [CORE One L selftest and X-rail settling](https://help.prusa3d.com/article/selftest-failed-core-one-l_972648)
- [CORE One family X-homing and motor-pulley checks](https://help.prusa3d.com/article/homing-error-x-31304-core-one-35304-core-one-l-36304-core-one-indx-17304-xl_857401)
- [GT1.5 21-tooth pulley](https://www.prusa3d.com/product/pulley-gt1-5-21t/)
- [CORE One and CORE One L phase stepping](https://help.prusa3d.com/article/phase-stepping-core-one-l-core-one_914247)
- [Input Shaper](https://help.prusa3d.com/article/input-shaper-core-one-mk4-s-mk3-9-s-mk3-5-s-xl-mini_451816)
- [Firmware 6.8.1 release and CORE One L+ GT1.5 support](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases/tag/v6.8.1)

Prusa documents both visual and measured extrusion-multiplier methods. This
guide recommends the visual/tactile top-surface method for routine filament
flow tuning, while using dimensions and fit tests for geometry.

## PrusaSlicer

Checked 2026-12-12 for [Using This Guide with PrusaSlicer](guide/27-prusaslicer.md).
No field run in this guide used PrusaSlicer.

- [PrusaSlicer 2.9.8](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_2.9.8),
  the latest stable release (2026-12-10), and
  [3.0.0-alpha15](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_3.0.0-alpha15),
  the newest 3.0 pre-release (2026-11-24).
- [PrusaSlicer release notes](https://github.com/prusa3d/PrusaSlicer/releases)
  from 2.6.0 to 3.0.0-alpha15: feature dates and 3.0 changes.
- [PrusaSlicer source](https://github.com/prusa3d/PrusaSlicer), tags
  `version_2.9.8` and `version_3.0.0-alpha15`: setting labels, keys, defaults
  and scopes; cooling and fan logic; the PA emission; elephant-foot scope; the
  Flow and Temperature Tower plugins.
- Prusa help, accessed 2026-12-12:
  [Insert pause or custom G-code at layer](https://help.prusa3d.com/article/insert-pause-or-custom-g-code-at-layer_120490),
  [Pressure Advance](https://help.prusa3d.com/article/pressure-advance_814986)
  and [Modifiers](https://help.prusa3d.com/article/modifiers_1767).
- Tinman pull requests that port PrusaSlicer features or read its files:
  [110](https://github.com/Tinman-FP/Tinman/pull/110),
  [111](https://github.com/Tinman-FP/Tinman/pull/111),
  [112](https://github.com/Tinman-FP/Tinman/pull/112),
  [113](https://github.com/Tinman-FP/Tinman/pull/113),
  [114](https://github.com/Tinman-FP/Tinman/pull/114),
  [115](https://github.com/Tinman-FP/Tinman/pull/115),
  [116](https://github.com/Tinman-FP/Tinman/pull/116),
  [117](https://github.com/Tinman-FP/Tinman/pull/117),
  [118](https://github.com/Tinman-FP/Tinman/pull/118),
  [121](https://github.com/Tinman-FP/Tinman/pull/121),
  [123](https://github.com/Tinman-FP/Tinman/pull/123),
  [124](https://github.com/Tinman-FP/Tinman/pull/124) and
  [125](https://github.com/Tinman-FP/Tinman/pull/125).

## OrcaSlicer

The application comparison in the settings reference is based on OrcaSlicer
`v2.4.2`, source commit `8500fcdccaa10b5099ac20d252af3a7c560046f1`.
The terminology review used the official OrcaSlicer Wiki at commit
`f132cbf1c1e48573d229d1783ee471e61e50aaf3`, dated 2026-09-17. Fixing these
revisions makes later UI changes distinguishable from errors in this edition.

- [Calibration overview](https://github.com/OrcaSlicer/OrcaSlicer/wiki/Calibration)
- [Official OrcaSlicer downloads](https://github.com/OrcaSlicer/OrcaSlicer/releases/latest)
- [Temperature calibration](https://github.com/OrcaSlicer/OrcaSlicer/wiki/temp_calib)
- [Pressure-advance calibration](https://github.com/OrcaSlicer/OrcaSlicer/wiki/pressure_advance_calib)
- [Flow ratio and pressure advance settings](https://github.com/OrcaSlicer/OrcaSlicer/wiki/material_flow_ratio_and_pressure_advance)
- [Material information and shrinkage](https://github.com/OrcaSlicer/OrcaSlicer/wiki/material_basic_information)
- [Precision and XY compensation](https://github.com/OrcaSlicer/OrcaSlicer/wiki/quality_settings_precision)
- [Tolerance calibration](https://github.com/OrcaSlicer/OrcaSlicer/wiki/tolerance-calib)
- [Seam settings](https://github.com/OrcaSlicer/OrcaSlicer/wiki/quality_settings_seam)
- [Line-width settings](https://github.com/OrcaSlicer/OrcaSlicer/wiki/quality_settings_line_width)
- [Top and bottom shell settings](https://github.com/OrcaSlicer/OrcaSlicer/wiki/strength_settings_top_bottom_shells)
- [Infill and surface pattern reference](https://github.com/OrcaSlicer/OrcaSlicer/wiki/strength_settings_patterns)
- [VFA calibration](https://github.com/OrcaSlicer/OrcaSlicer/wiki/vfa_calib)

## Firmware Documentation

- [Klipper pressure advance](https://www.klipper3d.org/Pressure_Advance.html)
- [Klipper resonance compensation](https://www.klipper3d.org/Resonance_Compensation.html)
- [Klipper accelerometer-based resonance measurement](https://www.klipper3d.org/Measuring_Resonances.html)
- [Klipper ringing-tower test model](https://github.com/Klipper3d/klipper/blob/master/docs/prints/ringing_tower.stl)
- [Marlin Linear Advance](https://marlinfw.org/docs/features/lin_advance.html)

Firmware implementations use different commands and numeric ranges. Never copy
a pressure-advance value between firmware families without recalibrating.

## Experimental Guides

- [Ellis' Print Tuning Guide](https://ellis3dp.com/Print-Tuning-Guide/)
- [Ellis: extrusion multiplier](https://ellis3dp.com/Print-Tuning-Guide/articles/extrusion_multiplier.html)
- [Ellis: determining maximum volumetric flow](https://ellis3dp.com/Print-Tuning-Guide/articles/determining_max_volumetric_flow_rate.html)
- [Ellis: common misconceptions](https://ellis3dp.com/Print-Tuning-Guide/articles/misconceptions.html)
- [CNC Kitchen: extrusion-system benchmark tool](https://www.cnckitchen.com/blog/extrusion-system-benchmark-tool-for-fast-prints)

These authors emphasize empirical testing and distinguish melt-capacity limits
from commanded extrusion. Their exact methods and conclusions should be read at
the source before reproducing a formal benchmark.

## Dimensional Metrology and Test Artifacts

- **FDM Assessment Protocol — Kickstarter/Autodesk project.**
  [Primary repository and protocol](https://github.com/kickstarter/kickstarter-autodesk-3d/tree/master/FDM-protocol).
  Used here as the credited source for the tiered X/Y measurement concept and
  the warning that a meaningful X-versus-Y difference needs investigation.
- **Calistar (formerly Fleur de Cali) — `dirtdigger`.**
  [Primary repository, worksheet, and GPL-3.0 license](https://github.com/dirtdigger/fleur_de_cali).
  Used here as the credited source for the multi-point dimensionality/skew
  artifact and matched inner/outer measurement approach. Calistar models and
  worksheets remain the author's work. This repository includes only the
  separately identified, unmodified GPL-3.0 measurement-layout SVG and its
  PDF rendering in `assets/third-party/calistar/`; it does not reproduce the
  Calistar models or worksheet.
- **Teaching Tech Calibration Guide — Teaching Tech.**
  [Primary calibration guide](https://teachingtechyt.github.io/calibration).
  Used here as the credited source for the distinction between commanded raw
  motion measured with rigid metrology and dimensions of printed plastic.
- **Califlower Calibration Tool Mk2 — Adam Meadows / Vector 3D.**
  [Official paid product page](https://vector3d.shop/products/califlower-calibration-tool-mk2).
  Listed as a separately licensed commercial option for dimensional-and-skew
  calibration. It is not the source of the Calistar measurement diagram and
  none of its files or instructions are reproduced here.

These sources distinguish characterization of a cooled printed part from
calibration of commanded machine motion. Use their models and worksheets under
their respective licenses and retain their attribution. Except for the
explicitly identified GPL-3.0 figure assets, this repository does not
redistribute their files.

## Motion-System Mechanics

- [CoreXY kinematic theory](https://corexy.com/theory.html)
- [Gates PowerGrip GT3 drive-design manual](https://www.gates.com/content/dam/documents-library/catalogs/powergrip-gt3-drive-design-manual-en.pdf)
- [Gates light-power and precision-drive manual](https://www.gates.com/content/dam/documents-library/catalogs/light-power-and-precision-manual.pdf)
- [THK linear-guide mounting and maintenance](https://www.thk.com/us/en/products/lm_guide/maintenance/0002/)

The CoreXY transform and belt-drive references support the angle-to-loop and
tooth-order method in the motion-diagnostics chapter. They do not establish
that a matching frequency identifies one failed component; pulley, idler,
belt-plane, rail, and gantry interfaces still require controlled physical
inspection and a one-change repeat.

## Source Use

No source listed above endorses Tinmans Tuning Guide. This repository does not
bundle third-party calibration models. The attributed Calistar figure above
is an explicitly licensed image exception. Follow each source's license
and attribution requirements before redistributing its files.

The settings chapters are an original operational interpretation. Upstream
documentation and source code were used to identify controls and behavior, then
the material was reorganized around diagnosis, appropriate use, and acceptance
criteria. Text was not copied from the OrcaSlicer Wiki.

## Historical TinmanX1 Reference

The TinmanX1 comparison and custom-feature documentation are based on source
commit `cf0cabb04146c4ff9f21b963517717acfec66055`, whose application compatibility
version is `2.4.2`. The installed macOS application examined on 2026-09-21 also
reported `CFBundleShortVersionString 2.4.2`. TinmanX1 custom features documented
from that revision include continuous-fiber planning, FibreSeek profile
contracts, Strength Lens, and experimental Wave Overhangs.

TinmanX1 is now the private experimental test bed. Historical feature labels do
not guarantee inclusion or validation in public Tinman.

## October 19, 2026 Release Review

- [Public Tinman Preview 5](https://github.com/Tinman-FP/Tinman/releases/tag/v2026.10.19-preview.5),
  the current download at review time.
- [Tinman's Preview 5 review and backport scope](https://github.com/Tinman-FP/Tinman/blob/eb1bd6d028/docs/ORCA_2_5_REVIEW.md),
  with packaged calibration export checks and the linked platform build results.
- [OrcaSlicer 2.5.0-alpha release](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/v2.5.0-alpha),
  published 2026-10-16; an alpha, not the latest stable release.
- [OrcaSlicer stable 2.4.2](https://github.com/OrcaSlicer/OrcaSlicer/releases/tag/v2.4.2).

The [upgrade chapter](guide/21-slicer-upgrades-and-calibration-changes.md)
links individual upstream pull requests for calibration, seam planning,
per-nozzle settings, profile migration, CLI behavior, and affected toolpaths.
These are software-behavior sources, not evidence that a numerical filament
tune has passed on a particular printer. Its backup, comparison, and validation
procedure is this guide's operational recommendation.
