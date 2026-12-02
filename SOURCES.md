# Sources and Further Reading

This guide favors official documentation and well-documented experimental work.
Pages can change over time, so record the access date when using a source for a
formal experiment or publication.

Last source review: 2026-11-21.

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

## OrcaSlicer

The application comparison in the settings reference is based on OrcaSlicer
`v2.4.2`, source commit `8500fcdccaa10b5099ac20d252af3a7c560046f1`.
The terminology review used the official OrcaSlicer Wiki at commit
`f132cbf1c1e48573d229d1783ee471e61e50aaf3`, dated 2026-09-17. Fixing these
revisions makes later UI changes distinguishable from errors in this edition.

- [Calibration overview](https://github.com/OrcaSlicer/OrcaSlicer/wiki/Calibration)
- [Official OrcaSlicer downloads](https://github.com/SoftFever/OrcaSlicer/releases/latest)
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
