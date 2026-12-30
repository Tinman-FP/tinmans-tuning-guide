# Speed Tab

> **At a glance**
> - **Decide:** feature speeds, accelerations and cornering limits
> - **Test:** MVS and motion tests first; then the feature that shows the defect; then the speeds the real part actually prints
> - **Keep:** speeds inside the MVS and accelerations the motion system holds

All groups in this chapter are **Shared 2.4.2**. Tinman Preview 8 adds four
controls ported from PrusaSlicer to three of them (Other layers speed, Overhang
speed and Acceleration). They are marked **Tinman addition (PrusaSlicer port)**
below ([Difference Labels](11-orca-tinmanx1-settings-reference.md#difference-labels))
and are not in OrcaSlicer 2.5.1. All four are off by default, and no
field print has tested them yet, so this chapter gives each one's job, default
and a test, not a value.

A speed target is a request, not a guarantee: acceleration, path length,
cooling, and maximum volumetric flow may prevent the machine from reaching it.
The cooling limit is the filament's minimum layer time: the **Layer time** in
the **Max fan speed threshold** row of the filament's **Cooling** page. When
**Slow printing down for better layer cooling** is on, Tinman slows a short
layer's features until the layer takes that long, down to **Min print speed**.
**Don't slow down outer walls** exempts the outer wall. Read the speeds the
part actually prints in the preview's speed legend, not the targets on this
tab. A slowed wall can land in a speed band the machine prints badly (see
[Motion Diagnostics](19-motion-diagnostics.md#minimum-layer-time-can-move-a-wall-into-the-textured-band)).

## First Layer Speed

| This group | |
| --- | --- |
| **What it controls** | Controls extrusion and travel while adhesion is being established. |
| **Change it when** | The first layer drags, curls, fails to join, or is disturbed by fast travel even though Z offset and plate preparation are correct. |
| **Aim for** | Continuous, well-attached roads with clean direction changes and no nozzle pickup. |

| Control | What it does |
| --- | --- |
| `Initial layer speed` | Covers first-layer walls and ordinary extrusion. |
| `Initial layer infill speed` | Sets broad first-layer fill independently. |
| `Initial layer travel speed` | Controls non-extruding moves near fresh roads. |
| `Number of slow layers` | Ramps toward normal speed instead of changing abruptly after layer one. |

## Other Layers Speed

| This group | |
| --- | --- |
| **What it controls** | Assigns speed targets by feature role. |
| **Change it when** | One role has a different finish, dimensional, cooling, or flow requirement from the rest of the part. |
| **Aim for** | Visible and critical features receive conservative motion, while hidden, well-supported features use available throughput safely. |

| Control | What it does |
| --- | --- |
| `Outer wall speed` | Strongly influences visible finish and dimensional consistency. |
| `Inner wall speed` | Can be faster, provided it remains within melt and motion limits and does not disturb the outer wall. |
| `Small perimeter speed` | Its size threshold slow short loops that cannot settle thermally or dynamically. |
| `Sparse infill speed` | Usually throughput-oriented. |
| `Internal solid infill speed` | Must still provide a stable base for top skins. |
| `Top surface speed` | Trades time for visible consistency and closure. Compare two speeds with the [top surface speed test](08-seams-and-surfaces.md#top-surface-speed-test). |
| `Gap infill speed` | Protects short, pressure-sensitive roads. |
| `Ironing speed` | Works with ironing flow and spacing. |
| `Support speed`, `support interface speed` | Separate disposable structure from the layer touching the model. |
| `Over support interface` (**Tinman addition (PrusaSlicer port)**, Preview 8) | Caps the speed of the walls, infill and gap fill printed directly on a support interface. mm/s; 0 = off (default); Advanced. It acts only with a top Z distance of 0 and is greyed out otherwise: with a gap, that layer already prints as a bridge. |

If a defect begins only above a certain speed, confirm maximum volumetric flow
before lowering every feature speed.

Test **Over support interface** (speed here, acceleration in
[Acceleration](#acceleration)) as one change at a time on a part printed over
a zero-gap interface, usually a soluble one. Judge the surface that rested on
the support and how the support came away. No field print has tested either
yet.

**Per-filament sparse infill caps (Tinman Preview 8, PrusaSlicer port).** A
filament can also cap sparse-infill speed outside this tab, separately for
crossing and non-crossing patterns, and the lowest limit wins (in a CLI slice
of a CORE One Benchy, a 30 mm/s crossing cap slowed all 3,781 Grid infill
moves from 184.2 mm/s; not yet printed). The controls, pattern lists and a
test are in [Set a Production Limit](03-volumetric-flow.md#set-a-production-limit).

## Overhang Speed

| This group | |
| --- | --- |
| **What it controls** | Slows partially unsupported walls by degree and assigns external and internal bridge speeds. |
| **Change it when** | Ordinary walls are clean but overhang edges curl or bridges sag. |
| **Aim for** | Each new road remains attached to the previous layer and has time to cool before the next pass. |

- `Slow down for overhangs` enables percentage-based overhang bands.
- The four overhang speeds cover increasingly unsupported portions of a road;
  zero means use the normal wall behavior for that band.
- `Slow down for curled perimeters` reduces speed where the slicer predicts a
  collision-prone curled edge.
- External and internal `bridge speed` can differ because visible spans and
  buried spans have different priorities. By default they are coupled: the
  **Internal** bridge speed is 150 % of the bridge speed (an OrcaSlicer
  default), so slowing external bridges also slows the internal bridges under
  top surfaces. Set the internal value explicitly when you save a bridge
  result; the matching fan default and a field case are in
  [Internal Bridges Follow the External Ones](06-cooling-and-retraction.md#internal-bridges-follow-the-external-ones).
- **Over bridges** (**Tinman addition (PrusaSlicer port)**, Preview 8;
  `over_bridge_speed`, below the Bridge row). Caps the speed of the internal
  solid infill printed directly above an external bridge: the bridge area of
  the layer below, grown by 1 mm. mm/s, or % of the internal solid infill
  speed; 0 = off (default); Advanced; can be set per object or modifier. It
  only ever lowers a speed.

Cooling and nozzle temperature can dominate this test. Keep them fixed while
comparing speeds.

### Check the order of the four overhang speeds

The physical rule: the less of a road that rests on the layer below, the
slower it should go. Tinman labels its four fields **10 %, 25 %, 50 %** and
**75 %** (`overhang_1_4_speed` … `overhang_4_4_speed`), from mild to steep, so
the values you set should not rise from left to right (ignore fields at 0).

PrusaSlicer numbers its overhang speeds the other way: `overhang_speed_0` is
the steepest. Porting a PrusaSlicer profile by copying the numbers in order
inverts them. The correct mapping is `overhang_speed_3` → 10 %,
`overhang_speed_2` → 25 %, `overhang_speed_1` → 50 % and `overhang_speed_0` →
75 %. Check the order after every import (see
[Porting a Profile](20-profile-integrity-and-experimental-resets.md#porting-a-profile-to-another-printer-or-material)).

*Printer-specific:* in Tinman Preview 8 and older, the stock process presets for
the plain Prusa CORE One, CORE One L and CORE One MMU3 carry the inverted order.
For example, "0.20mm STRUCTURAL @CORE One 0.4" put 45 mm/s in the 50 % field,
where it belongs in the 25 % field. OrcaSlicer's own report found the steepest
overhangs on ten of these presets printing at about 91 mm/s. Tinman Preview 9
(PR 133) and OrcaSlicer 2.5.2 correct them; the CORE One INDX presets always had
the right order. A preset you saved or imported earlier keeps its own values, so
check the four fields before you judge an overhang.

### Height ranges and multi-tool printers

Tinman Preview 8 and older, and OrcaSlicer 2.5.1 and 2.5.2, work out each
layer's overhang speed against the last layer they prepared, not always the
layer below. Three cases print wrong:

- a height range that turns **Slow down for overhangs** on prints every wall of
  its first layer as fully unsupported, at bridge speed, vertical walls
  included;
- a range that turns it off gives the first layer above the range wrong
  overhang speeds;
- on a multi-tool printer with the setting off for one tool, overhang speed
  (and the overhang fan) can change from layer to layer.

Discard the boundary layer of a height-range overhang test, and keep **Slow
down for overhangs** the same on every tool a job uses. Tinman Preview 9
(PR 133) and OrcaSlicer 2.5.3 fix it. An overhang graded with a height range on
an older build is worth one reprint.

### Testing Over bridges

**Over bridges** targets the crater or rough patch that the first solid layer
over a bridge can leave on a deck (see
[Bridge Controls](06-cooling-and-retraction.md#bridge-controls)).
**Quality > Extra bridge layers (beta)** targets the same defect, so test one
of them at a time, not both.

Watch one coupling in the speed legend. A slower feature makes its layer take
longer, so minimum-layer-time slowdown can then slow the rest of that layer
*less*. In a CLI slice of a Benchy with Over bridges at 50 %, the solid infill
over the bridge went from 138.9 to 100 mm/s while the walls and sparse infill
on the same layer went from 138.9 to 154.2 mm/s. With Over bridges at 0 the
G-code was unchanged. It has not been printed. PrusaSlicer ships 50 % on its
CORE One, MK4/MK4S, MK3.5 and MINI profiles; that is a vendor value, not a
guide result.

To test it, print **Calibration > Tuning Guide tests > Cooling and bridges**
twice, with Over bridges off and then on and nothing else changed. Check the
deck layers' speeds in both slices first. Then compare the deck tops and each
deck's end-referenced sag, measured with calipers
([Measure Sag Two Ways](06-cooling-and-retraction.md#measure-sag-two-ways)).
Treat a difference no larger than the gap between two prints of the same
G-code as noise.

## Travel Speed

| This group | |
| --- | --- |
| **What it controls** | Sets non-extruding movement speed. |
| **Change it when** | Travel time contributes to ooze, stringing, or heat marks, or the machine becomes noisy and inaccurate during rapid repositioning. |
| **Aim for** | Prompt movement between features without skipped motion, frame excitation, or disturbance of fresh plastic. |

High travel speed can reduce ooze time but only if acceleration and mechanics
can support it. A short move may never reach the requested value.

## Acceleration

| This group | |
| --- | --- |
| **What it controls** | Controls how quickly speed changes for each feature role. |
| **Change it when** | Ringing, rounded corners, weak start/stop behavior, or excessive print time comes from transitions rather than steady speed. |
| **Aim for** | The highest acceleration that preserves placement, corner quality, extrusion response, and mechanical reliability. |

- `Normal printing acceleration` is the fallback.
- Outer wall, inner wall, bridge, sparse infill, internal solid infill, top
  surface, first layer, first-layer travel, and travel accelerations provide
  role-specific limits.
- `Acceleration to deceleration` and its factor limit abrupt transition energy
  where supported by the selected firmware and G-code flavor.
- **Over support interface** (**Tinman addition (PrusaSlicer port)**,
  Preview 8; `over_support_interface_acceleration`, below Bridge) caps the
  acceleration of the same extrusions as the speed control of that name in
  [Other Layers Speed](#other-layers-speed). mm/s²; 0 = off (default); only
  with a top Z distance of 0.
- **Short travel to outer wall** (**Tinman addition (PrusaSlicer port)**,
  Preview 8; `short_travel_acceleration`, below Travel). See below.

Pressure advance must be calibrated for the actual acceleration regime. Do not
use low acceleration to conceal badly tuned extrusion pressure.

### Short travel to outer wall

The hop from the inner wall to the outer wall's start is short and ends where
the visible surface begins. A hard acceleration on that hop can leave the
toolhead still moving when the wall starts. **Short travel to outer wall** sets
the acceleration of travels to an outer wall's start that are shorter than the
retraction's **Travel distance threshold** (`retraction_minimum_travel`), on
every layer including the first.

- **Units and default:** mm/s², 0 = off (default), set per nozzle variant,
  Advanced. Greyed out unless **Normal printing** and **Travel** acceleration
  are both above 0.
- **At 0:** Tinman already runs those hops at the outer-wall acceleration, an
  inherited OrcaSlicer rule.
- **What it writes:** its own acceleration command before each such hop, then
  the travel value again: `M204 T` on Marlin 2 and RepRapFirmware, `M204 S` on
  legacy Marlin, `M202` on Repetier, `SET_VELOCITY_LIMIT ACCEL=` on Klipper.
  Account for these lines when you audit an acceleration test
  ([Motion Diagnostics](19-motion-diagnostics.md#run-an-acceleration-tower-as-a-controlled-experiment)).
- **Imported Bambu Studio profiles:** Tinman deliberately does not read Bambu
  Studio's `travel_short_distance_acceleration`, which many bundled Bambu and
  Qidi processes set.
- **Evidence so far:** CLI slices only. At 250 mm/s², a CORE One estimate rose
  from 42m07s to 42m33s (666 short travels changed); with 0 the G-code was
  byte-identical on three printers. Not printed. PrusaSlicer ships 250 mm/s²
  for its CORE One, CORE One L, CORE One INDX, MINI, MK3.5, MK4, MK4S and XL
  profiles; that is a vendor value, not a guide result.

To test it, print **Calibration > Tuning Guide tests > Seams** twice, with only
this setting changed, and compare the seam starts under the same light.
*Inference, not yet tested:* if a seam-start defect changes with this setting
alone, its cause is motion at the hop rather than pressure advance or
retraction.

## Junction Deviation

| This group | |
| --- | --- |
| **What it controls** | Requests a cornering model based on allowed path deviation rather than a direct instantaneous speed-change number. |
| **Change it when** | The firmware and G-code flavor support junction deviation and corner behavior needs a profile-level limit. |
| **Aim for** | Controlled corner speed without visible ringing or excessive rounding. |

Do not tune junction deviation and classic jerk simultaneously. Confirm which
model the firmware actually consumes.

## Jerk (XY)

| This group | |
| --- | --- |
| **What it controls** | Supplies feature-specific corner-transition limits for firmware that uses classic jerk-style controls. |
| **Change it when** | Supported firmware shows ringing, harsh motion, or rounded corners that depend on feature role. |
| **Aim for** | Crisp but mechanically calm direction changes. |

| Control | What it does |
| --- | --- |
| Default, outer-wall, inner-wall, infill, top-surface, first-layer, first-layer-travel, and travel jerk | Targets are available. |

Values and meanings are firmware-specific. A number copied from another motion
system is not a calibration.

## Advanced Speed

| This group | |
| --- | --- |
| **What it controls** | Limits how quickly commanded extrusion rate may change along a path. |
| **Change it when** | A high-flow transition creates gloss bands, pressure shocks, or inconsistent width even though maximum volumetric flow and pressure advance are already calibrated. |
| **Aim for** | Smoother extrusion-rate transitions without slowing the entire model more than necessary. |

| Control | What it does |
| --- | --- |
| `Maximum volumetric extrusion rate slope` | Limits rate-of-change. |
| `Slope segment length` | Sets the distance over which the limiter evaluates the change. |
| `External perimeter only` | Confines smoothing to visible walls when internal throughput need not be limited. |

This is an advanced transition tool, not a replacement for the filament's
maximum volumetric speed.

Use [Motion Diagnostics](19-motion-diagnostics.md) when the question is whether
texture comes from acceleration, input shaping, VFA, or hidden geometry rather
than a single feature-speed setting, or whether minimum layer time slowed a
wall into a speed band the machine prints badly.

Continue with the [Support tab](15-support-tab.md).
