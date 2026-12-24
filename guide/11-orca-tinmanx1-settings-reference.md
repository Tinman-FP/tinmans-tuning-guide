# OrcaSlicer and Tinman Settings Reference

> **At a glance**
> - **Decide:** which settings group matches a symptom
> - **Test:** the tab chapters that follow, starting from the symptom
> - **Keep:** one change per print, and the default when there is no evidence

This part of the guide translates the process-profile screens into practical
decisions. It is not a replacement for calibration and it is not a rewritten
copy of the OrcaSlicer Wiki. Each setting group answers three questions:

1. **What does this group control?**
2. **When should you use it?**
3. **What result should you be trying to produce?**

The control maps name the settings found in the interface, but the advice is
organized around print evidence. If a part does not show the symptom described
for a group, leave that group alone.

## Version Basis

The current release review was checked on 2026-12-23 against Tinman Preview 9,
the Tinman builds after it, and the OrcaSlicer 2.5.2, 2.5.3 and 2.5.4 releases.
The detailed tab survey in chapters 12–18 keeps its explicitly identified
historical source baseline; changed behavior is documented in
[Slicer Upgrades and Calibration Changes](21-slicer-upgrades-and-calibration-changes.md)
and [Running Tinman's Calibration Tests](25-running-tinman-calibrations.md).

| Reference | Version or revision | What it establishes |
| --- | --- | --- |
| Tinman Preview 9 | `v2026.12.14-preview.9`, source `5c18e3cbde` (2026-12-14), on the OrcaSlicer 2.5.1 base since 2026-11-15 | Calibration menu, dialogs, generators and setting labels described in this edition |
| Tinman after Preview 9 | merged pull requests 144 to 178 (2026-12-14 to 2026-12-23) | Lines marked "after Preview 9"; not in a public download until the next preview |
| Tinman Previews 7 and 8 | `v2026.12.10-preview.7` (2026-12-10) and `v2026.12.12-preview.8`, source `bbc4a439a2` (2026-12-12), same base | The releases before; lines marked with a later preview are not in them |
| OrcaSlicer releases | `v2.5.0` (2026-11-07), `v2.5.1` (2026-11-14), `v2.5.2` (2026-11-21), `v2.5.3` (2026-11-28), `v2.5.4` (2026-12-14, latest) | Current official upstream. Most print-changing fixes of 2.5.2 and 2.5.3 are in Tinman Preview 9; none of 2.5.4's is in Tinman (compared change by change on 2026-12-23) |
| Older public Tinman previews | Preview 5 `v2026.10.19-preview.5`; Preview 6 pre-release `v2026.10.22-preview.6` | Public downloads that predate the 2.5.1 base (2.4.2 with selected backports) |
| OrcaSlicer application source (historical survey) | `v2.4.2`, commit `8500fcdccaa10b5099ac20d252af3a7c560046f1` | The 2.4.2 process tabs and controls surveyed for chapters 12–17 |
| OrcaSlicer Wiki survey (historical) | commit `f132cbf1c1e48573d229d1783ee471e61e50aaf3`, dated 2026-09-17 | Historical tab terminology |
| Historical TinmanX1 source | compatibility base 2.4.2, commit `cf0cabb04146c4ff9f21b963517717acfec66055` | The original custom-feature survey, not a public-download promise |

Record the product version, release tag, and source revision shown in
**Help > About**, not just a number embedded in an exported preset. TinmanX1
remains the private experimental test bed.

Official download pages:

- [OrcaSlicer releases](https://github.com/OrcaSlicer/OrcaSlicer/releases/latest)
  (the repository moved from `SoftFever/OrcaSlicer`; old links redirect)
- [Public Tinman releases](https://github.com/Tinman-FP/Tinman/releases)

Use the releases list to distinguish stable and preview builds. Compare
the downloaded version with the baseline above before assuming every screen
and option will be identical.

## Difference Labels

- **Shared 2.4.2:** the group and surveyed controls are present in both
  OrcaSlicer 2.4.2 and the TinmanX1 baseline.
- **TinmanX1 addition:** the group or control is part of TinmanX1 and is not in
  upstream OrcaSlicer 2.4.2.
- **Profile contract:** the field describes hardware or saved planner data. It
  normally belongs to a validated printer, filament, or process preset rather
  than routine user tuning.
- **Experimental:** preview the sliced paths and validate on a disposable test
  before using the feature on a valuable print.
- **Tinman addition:** a Tinman control that neither OrcaSlicer 2.5.1 nor
  PrusaSlicer has. See [Later Tinman Additions](#later-tinman-additions).
- **Tinman addition (PrusaSlicer port):** added in Tinman Preview 8 from
  PrusaSlicer 2.8–3.0; not in OrcaSlicer 2.5.1. The keys are PrusaSlicer's,
  so a PrusaSlicer configuration carries them over. See
  [Tinman Preview 8 Additions](#tinman-preview-8-additions). For PrusaSlicer's
  own names, tabs and keys for the values the guide tunes, see the
  [PrusaSlicer settings map](27-prusaslicer.md#settings-map).

These labels describe the original tab-survey revisions, not every older or
future release. **TinmanX1 addition** is historical provenance, not proof that
the feature is available or validated in public Tinman. The upgrade chapter
takes precedence for changed behavior. A control documented for OrcaSlicer 2.5
exists in Tinman on the 2.5.1 base, but not necessarily in the older public
previews. For fixes released in OrcaSlicer 2.5.2 to 2.5.4, chapter 21 says
which Tinman build has each.

Where a tab chapter's introduction calls all its groups **Shared 2.4.2**, that
predates Preview 8; the controls in the next two sections are the exceptions.

## Tinman Preview 8 Additions

These controls came with Preview 8 and are labelled **Tinman addition (PrusaSlicer
port)**. All are Advanced-mode settings. Every one except the de-retraction
spread is off by default, and with it off the G-code is unchanged; Tinman's
CORE One INDX printer profiles also ship **Used filament compensation** at
0.955, which changes only the estimates. The chapter named in the last column
describes what each does and how to test it as a single change; no field
print had tested them when this edition was written, so the guide gives no
values for them.

| Control | Where | Default | Chapter |
| --- | --- | --- | --- |
| **Graded overhang fan** and **Overhang fan speeds** (25/50/75/100 %) | Filament > Cooling | off; 0 | [Cooling and retraction](06-cooling-and-retraction.md#graded-overhang-fan) |
| **Cooling slowdown logic** (Uniform cooling or Consistent surface) and **Perimeter transition distance** | Filament > Cooling | Uniform cooling; 0 mm | [Seams and surfaces](08-seams-and-surfaces.md#bands-that-follow-layer-time), [Motion diagnostics](19-motion-diagnostics.md#minimum-layer-time-can-move-a-wall-into-the-textured-band) |
| **Max non-crossing infill speed** and **Max crossing infill speed** | Filament > Volumetric speed limitation | 0 (no limit) | [Volumetric flow](03-volumetric-flow.md#set-a-production-limit), [Speed tab](14-speed-tab.md#other-layers-speed) |
| **Over bridges** (speed of the solid layer above a bridge) | Process > Speed > Overhang speed | 0 (off) | [Speed tab](14-speed-tab.md#testing-over-bridges), [Cooling and retraction](06-cooling-and-retraction.md#bridge-controls) |
| **Over support interface** (speed and acceleration of the layer resting on zero-gap support) | Process > Speed > Other layers speed; Acceleration | 0 (off) | [Speed tab](14-speed-tab.md#other-layers-speed), [Support tab](15-support-tab.md#advanced-support) |
| **Short travel to outer wall** (acceleration) | Process > Speed > Acceleration | 0 (off) | [Speed tab](14-speed-tab.md#short-travel-to-outer-wall) |
| **De-retraction spread ratio** (tool changers only) | Process > Multimaterial > Prime tower | 0.125; 0 turns it off | [Multimaterial tab](16-multimaterial-tab.md#prime-tower) |
| **Used filament compensation** (scales estimates, never extrusion) | Printer > Basic information > Advanced | 1; CORE One INDX profiles 0.955 | [Filament and printer settings](22-filament-and-printer-settings.md#filament-identity-and-physical-properties), [Volumetric flow](03-volumetric-flow.md#gravimetric-extrusion-method) |

## Later Tinman Additions

Added in Preview 9 and the builds after it. Each is Advanced-mode, and with it
off or empty the G-code is unchanged.

| Control | Where | Default | First in | Chapter |
| --- | --- | --- | --- | --- |
| **Max layer time step** (`cooling_layer_time_step`): how much the layer time may change from one layer to the next | Filament > Cooling | 0 (off) | Preview 9 | [Seams and surfaces](08-seams-and-surfaces.md#max-layer-time-step) |
| **Binary G-code** (`binary_gcode`): export and upload `.bgcode` | Printer > Basic information > Advanced | off; on for stock CORE One, MK4, XL and MINI profiles after Preview 9 | Preview 9 | [Filament and printer settings](22-filament-and-printer-settings.md#firmware-and-g-code) |
| **Prime volume** group: each filament's purge on a Type 1 tower (from OrcaSlicer 2.5.2) | Filament > Multimaterial | the profile's | Preview 9 | [Multimaterial tab](16-multimaterial-tab.md) |
| **Widths made for nozzle** (`line_width_nozzle_diameter`): scales line widths in mm to the nozzle that prints them | Process > Quality > Line width; shown only when the printer's nozzles differ | 0 (off); set in the stock Snapmaker U1, CORE One INDX and XL 5T processes | after Preview 9 | [Multimaterial tab](16-multimaterial-tab.md#mixed-nozzle-sizes) |
| **Name on printer** (`filament_printer_type`): the material name a Prusa printer compares | Filament > Basic information | empty | after Preview 9 | [Filament and printer settings](22-filament-and-printer-settings.md) |
| **Arrange the prime tower too** | Arrange options, not a profile setting | off | after Preview 9 | [Multimaterial tab](16-multimaterial-tab.md) |

## Scope

The following chapters cover every process-profile tab and group in the
reference builds:

- [Quality](12-quality-tab.md)
- [Strength](13-strength-tab.md)
- [Speed](14-speed-tab.md)
- [Support](15-support-tab.md)
- [Multimaterial](16-multimaterial-tab.md)
- [Others](17-others-tab.md)
- [TinmanX1 fiber and strength tools](18-tinmanx1-fiber-and-strength-tools.md)

The last chapter also explains the continuous-fiber fields in the TinmanX1
filament and FibreSeek printer profiles. Those fields are outside the ordinary
process tabs, but they are included because a complete fiber setup depends on
all three profile layers.

## How to Use the Reference

Start with the symptom, not the menu. Read the group-level **What**, **Use it
when**, and **Desired result** statements. Change the smallest relevant control,
slice again, and inspect the preview before printing. Preserve a control sample
and avoid changing material flow, geometry compensation, and path generation in
the same experiment.

Expert mode exposes more controls but does not make them equally useful. Zero
often means "inherit," "automatic," or "disabled," depending on the field.
Confirm the field's units and preview the effect instead of assuming that zero
has one universal meaning.

Continue with the [Quality tab](12-quality-tab.md).
