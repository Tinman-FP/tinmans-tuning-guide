# Using This Guide with PrusaSlicer

> **At a glance**
> - **Decide:** where each value the guide tunes lives in your PrusaSlicer version, and how to change one value at a time there
> - **Test:** the guide's own tests, chapter by chapter, on models exported from Tinman's **Calibration > Tuning Guide tests** or built from the chapters; vary the value with a height range modifier, with G-code added at a layer, or one value per print. PrusaSlicer 3.0's Flow Tower and Temperature Tower fit chapters 02 and 03
> - **Keep:** each value in PrusaSlicer's own notation, in the filament or print preset named below, and checked in the exported G-code

The guide's method does not depend on the slicer. Dry the filament; find the
temperature, the flow limit, pressure advance (PA) and flow; then tune cooling,
retraction, dimensions and surfaces; and prove the result on VAL01. This
chapter covers PrusaSlicer users: where each of those values lives, how to run
each test, and where PrusaSlicer behaves differently from Tinman and
OrcaSlicer.

**What this chapter rests on.** None of the guide's field runs tuned or
printed with PrusaSlicer. This chapter is based on:

- PrusaSlicer's source, tags `version_2.9.8` and `version_3.0.0-alpha15`;
- the profiles and calibration plugins bundled with PrusaSlicer
  3.0.0-alpha11;
- PrusaSlicer's release notes from 2.6 to 3.0.0-alpha15;
- Prusa's help pages, accessed 2026-12-12;
- the release notes of 3.0.0-beta1, read on 2026-12-23. Its source was not
  reviewed, so tables below that say "3.0 alpha" describe alpha15.

The PrusaSlicer window was not opened for it. Where this chapter says what
PrusaSlicer does, that is what its source says. Confirm it in the preview and
in the G-code, as the guide asks of every slicer.

## Version Basis

Checked on 2026-12-23 against PrusaSlicer's GitHub releases:

| Release | Published | Status | Use for tuning |
| --- | --- | --- | --- |
| PrusaSlicer 2.9.8 | 2026-12-10 | latest stable release | the version to tune with |
| PrusaSlicer 3.0.0-beta1 | 2026-12-16 | **beta**, the newest 3.0 pre-release | a preview of 3.0 ([what it changes for tuners](#what-30-beta1-changes)) |
| PrusaSlicer 3.0.0-alpha15 | 2026-11-24 | alpha | the 3.0 source this chapter was written from; ships Prusa printer profiles only |

- **2.9.8** is a maintenance release of the 2.9 line. It has the settings
  Tinman Preview 8 took from PrusaSlicer 2.6–2.9 (see
  [Earlier Features Tinman Took](#earlier-features-tinman-took-from-prusaslicer)).
- **The 3.0 alphas** (alpha11 of 2026-09-01 to alpha15) are a large rework.
  Alpha11's notes list what was not yet ported, including:
  - third-party printer profiles (the alphas carry Prusa's only);
  - post-processing scripts;
  - the custom G-code editor.

  The alphas keep their presets in a configuration folder of their own, so
  2.9.8 and a 3.0 alpha installed side by side have separate presets. A
  value tuned in one is not in the other. A 3.0 project opens in 2.x as
  geometry only.

Statements below are labelled **2.9.8** or **3.0 alpha** (the alpha15 source;
the alpha11 app where noted). Alpha behaviour can change before 3.0 is
released.

## PrusaSlicer, OrcaSlicer and Tinman

PrusaSlicer is Prusa Research's continuation of Slic3r. Bambu Studio began as
a fork of PrusaSlicer, OrcaSlicer as a fork of Bambu Studio, and Tinman is
built on OrcaSlicer 2.5.1. Much of the slicing core is shared by descent:

- the same model of an extruded line;
- the same idea of a volumetric limit;
- the same layer-time cooling logic. The formula that sets the fan from the
  layer time is the same in PrusaSlicer's and Tinman's cooling code.

So the physics carries over. The names, tabs and defaults do not:

- **The same quantity, another name.**
  - Flow ratio is PrusaSlicer's **Extrusion multiplier**.
  - Walls are perimeters.
  - The prime tower is the wipe tower.
  - Z-hop is lift.
- **Other defaults.** The programs' built-in defaults differ (table below),
  and both vendors' profiles set values of their own. A test that says "the
  profile, unchanged" means your PrusaSlicer profile, not Tinman's defaults.
- **Some behaviour differs.** These work differently, each marked in the
  [settings map](#settings-map):
  - pressure advance;
  - the auto-cooling switch and the bridge fan;
  - hole and elephant-foot compensation;
  - percentage line widths.

| Built-in default | PrusaSlicer 2.9.8 | PrusaSlicer 3.0 alpha15 | Tinman Preview 8 |
| --- | --- | --- | --- |
| Brim type | Outer brim only | No brim | Auto |
| Thick bridges | on | on | off |
| Seam gap | 15 % of the nozzle diameter | 15 % | 10 % |
| Part fan off for the first | 3 layers | 3 layers | 1 layer |

*Inference (medium confidence; no field run has tested it):* some values
describe the filament, the hotend and the firmware: nozzle temperature, MVS,
PA, shrinkage, and flow at the same line width and layer height. Those should
transfer between PrusaSlicer and Tinman on the same printer, nozzle and
firmware. Other values correct the slicer's own geometry: XY and elephant-foot
compensation, bridge settings, seam gap, scarf. Those belong to one slicer. Use
a value from the other slicer as a starting point and confirm it with the
chapter's test.

## Settings Map

How to read the tables:

- **2.9.8 paths** are tab > page > group. Print, Filament and Printer are the
  **Print Settings**, **Filament Settings** and **Printer Settings** tabs.
  Several of these settings appear only in **Expert** mode; switch to it
  before looking.
- **3.0 alpha paths** are tab > category > group.
- **Tinman paths** are tab > page > group, as in the rest of the guide.
- **Keys** are the same in 2.9.8 and the 3.0 alpha unless a cell says
  otherwise.

### Filament Values: Temperature, Flow, PA, MVS and Shrinkage

| Guide value (key) | PrusaSlicer 2.9.8 | PrusaSlicer 3.0 alpha | Tinman Preview 8 |
| --- | --- | --- | --- |
| Nozzle temperature (`first_layer_temperature`, `temperature`) | Filament > Filament > Temperature: Nozzle | Filament > Material & temperatures > Nozzle temperature | Filament > Filament > Print temperature (`nozzle_temperature_initial_layer`, `nozzle_temperature`) |
| Bed temperature (`first_layer_bed_temperature`, `bed_temperature`) | Filament > Filament > Temperature: Bed | Filament > Material & temperatures > Bed & chamber temperature | Filament > Filament > Bed temperature, one pair per plate type |
| Chamber (`chamber_temperature`, `chamber_minimal_temperature`) | Filament > Filament > Temperature: Chamber, Nominal and Minimal | Filament > Material & temperatures > Bed & chamber temperature | Filament > Filament > Print chamber temperature (`chamber_temperature`) |
| Max volumetric speed (`filament_max_volumetric_speed`) | Filament > Advanced > Print speed override | Filament > Overrides > Print speed override | Filament > Filament > Volumetric speed limitation |
| Pressure advance | no setting; Prusa's presets send it from Filament > Custom G-code > Start G-code | Filament > Extrusion & calibration > Pressure advance: mode (`pressure_advance`) and value (`pressure_advance_value`) | Filament > Filament > Flow ratio and Pressure Advance (`enable_pressure_advance`, `pressure_advance`) |
| Flow ratio (`extrusion_multiplier`) | Filament > Filament > Filament: Extrusion multiplier | Filament > Extrusion & calibration: Extrusion multiplier | Filament > Filament > Flow ratio and Pressure Advance: Flow ratio (`filament_flow_ratio`) |
| Filament diameter (`filament_diameter`) | Filament > Filament > Filament: Diameter | Filament > Extrusion & calibration: Diameter | Filament > Filament > Basic information: Diameter |
| Shrinkage (`filament_shrinkage_compensation_xy`, `_z`) | Filament > Advanced > Shrinkage compensation (2.8 and later) | Filament > Extrusion & calibration > Compensation | Filament > Filament > Basic information: Shrinkage (XY) (`filament_shrink`), Shrinkage (Z) |
| Infill speed caps (`filament_infill_max_speed`, `filament_infill_max_crossing_speed`) | Filament > Advanced > Print speed override (2.8 and later) | Filament > Overrides > Print speed override | Filament > Filament > Volumetric speed limitation (Preview 8, PR 112) |

- **Two MVS limits.** PrusaSlicer also has a print-level **Max volumetric
  speed** (`max_volumetric_speed`). It is under Print > Speed > Autospeed
  (advanced) in 2.9.8 and Print > Speed > Volumetric speed in the 3.0 alpha.
  The lower of the two non-zero limits applies. Prusa's own print presets set
  the print-level one to 0. Keep the guide's MVS in the filament and the
  print-level value at 0, or record both.
- **Flow ratio.** Prusa's help notes that the printer's own flow setting
  (`M221`) multiplies the slicer's: total flow = M221 × extrusion multiplier
  ([Extrusion multiplier calibration](https://help.prusa3d.com/article/extrusion-multiplier-calibration_2257),
  accessed 2026-12-12). Leave the printer's flow at 100 % while you tune.
- **Shrinkage** is written differently from Tinman; see
  [Shrinkage Notation](#shrinkage-notation).
- **Pressure advance** lives in a different place in each version; see the
  next section.

### Pressure Advance in PrusaSlicer

**2.9.8 has no PA setting.** Prusa's filament presets send PA from the
filament's start G-code. They pick the command by printer and the value by
nozzle. Prusa's PETG base preset (`*PETPG*`), abridged:

```text
{if printer_notes!~/.*(MK4IS|XLIS|MK4S|MK3.9S|COREONE).*/}
M900 K{...one value per nozzle...} ; Legacy LA
{else}
M572 S{if nozzle_diameter[filament_extruder_id]==0.4}0.053{elsif ...}{endif} ; Pressure advance
{endif}
```

To tune PA in 2.9.8, work in a copy of the filament preset. Either:

- edit the value in the branch your printer uses, for your nozzle; or
- in a preset kept for one printer and one nozzle, replace the whole block with
  one line for your firmware:
  - `M572 S<value>` (Prusa firmware);
  - `M900 K<value>` (Marlin linear advance);
  - `SET_PRESSURE_ADVANCE ADVANCE=<value>` (Klipper).

Then find the command in the G-code.

**The 3.0 alpha has a PA setting:** Filament > Extrusion & calibration >
Pressure advance, a mode and a value.

- PrusaSlicer writes the value **after** the filament's start G-code, each
  time a tool starts or changes. The firmware keeps the last command, so the
  setting wins over any PA line in the start G-code.
- **Disabled** writes nothing; the start G-code or the firmware default then
  applies.
- **Automatic calibration** writes the value and then, in the tooltip's words,
  triggers the firmware's automatic pressure advance calibration (`M573 R`,
  Prusa firmware only).
- A value of 0 writes nothing.
- Prusa's 3.0 presets carry a value per nozzle and per high-flow variant. They
  use Enabled for some filaments and Automatic calibration for others, such as
  the CORE One INDX filaments. Check which nozzle the printer is set to before
  you read or change the value.

| Firmware flavour (Printer > General) | What the 3.0 alpha writes |
| --- | --- |
| Prusa firmware (`prusabuddy`); Marlin 2 on a Prusa Research printer profile | `M572 S<value>` |
| Marlin 2 on other profiles; Marlin (legacy) | `M900 K<value>` |
| Klipper | `SET_PRESSURE_ADVANCE ADVANCE=<value>` |
| RepRapFirmware | `M572 D0 S<value>` |

For the guide's tests in the 3.0 alpha, set the mode to **Enabled**, so the
value you test is the value that prints. How the firmware's calibration uses
or replaces your value is outside this chapter: see printer-side calibration
in [Firmware Notes](04-pressure-advance.md#firmware-notes). Prusa's help
describes the firmware side. From firmware 5.0.0, pressure advance replaced
linear advance on Prusa's newer printers, an `M900` value is converted 1:1,
and the most recent `M900` or `M572` wins
([Pressure Advance](https://help.prusa3d.com/article/pressure-advance_814986),
accessed 2026-12-12).

### Cooling

| Guide value (key) | PrusaSlicer 2.9.8 | PrusaSlicer 3.0 alpha | Tinman Preview 8 |
| --- | --- | --- | --- |
| Fan speed range (`min_fan_speed`, `max_fan_speed`) | Filament > Cooling > Fan settings | Filament > Cooling > Fan control & limits | Filament > Cooling > Part cooling fan: Fan speed (`fan_min_speed`, `fan_max_speed`) |
| Layer-time thresholds (`fan_below_layer_time`, `slowdown_below_layer_time`, `min_print_speed`) | Filament > Cooling > Cooling thresholds | Filament > Cooling > Cooling thresholds | Filament > Cooling > Part cooling fan: Layer time (`fan_cooling_layer_time`, `slow_down_layer_time`), Min print speed (`slow_down_min_speed`) |
| Slowdown switch (`cooling`) | Filament > Cooling > Enable: Enable auto cooling | Filament > Cooling > Cooling logic | Filament > Cooling > Part cooling fan: Slow printing down for better layer cooling (`slow_down_for_layer_cooling`) |
| Keep fan on (`fan_always_on`) | Filament > Cooling > Enable | Filament > Cooling > Fan control & limits | Filament > Cooling > Part cooling fan: Keep fan always on (`reduce_fan_stop_start_freq`) |
| First layers (`disable_fan_first_layers`, `full_fan_speed_layer`) | Filament > Cooling > Fan settings | Filament > Cooling > First layers | Filament > Cooling > Cooling for specific layer (`close_fan_the_first_x_layers`, `full_fan_speed_layer`) |
| Bridge and overhang fan (`bridge_fan_speed`) | Filament > Cooling > Fan settings: Bridges fan speed | Filament > Cooling > Fan control & limits | Filament > Cooling > Part cooling fan: Overhangs and external bridges fan speed (`overhang_fan_speed`), Internal bridges fan speed, activation threshold |
| Graded overhang fan (`enable_dynamic_fan_speeds`, `overhang_fan_speed_0`–`_3`) | Filament > Cooling > Dynamic fan speeds (2.6 and later) | Filament > Cooling > Dynamic fan speed | Filament > Cooling > Part cooling fan: Graded overhang fan (Preview 8, PR 115) |
| Slowdown logic (`cooling_slowdown_logic`, `cooling_perimeter_transition_distance`) | Filament > Cooling > Enable (2.9.3 and later) | Filament > Cooling > Cooling logic | Filament > Cooling > Part cooling fan (Preview 8, PR 116) |

- **The auto-cooling switch does more in PrusaSlicer.** With **Enable auto
  cooling** off, PrusaSlicer drops both the slowdown and the layer-time fan.
  The fan then runs at its minimum if **Keep fan always on** is set and is off
  if not, apart from bridges. Tinman's switch stops only the slowdown: its fan
  follows layer time either way. Both behaviours are from the two programs'
  cooling code. To test a fan setting in PrusaSlicer, change the fan values,
  not the switch.
- **One bridge fan.** PrusaSlicer has one value, **Bridges fan speed**, for
  every bridge infill and every overhanging perimeter it detects. It is used
  only when it is above the layer's own fan. Tinman separates the overhang and
  external bridge fan, the internal bridge fan and an activation threshold (see
  [Separate Fan Roles](06-cooling-and-retraction.md#separate-fan-roles)). In
  PrusaSlicer, a change to the overhang fan is a change to the bridge fan too.
- **Graded fan fields.** PrusaSlicer counts by *overlap*. `overhang_fan_speed_0`
  is "speed for 0% overlap (bridge)" and `_3` is 75 % overlap. Tinman's
  fields count *overhang*: `_3` is its 25 % field and `_0` its 100 % field.
  The keys are the same, so a PrusaSlicer configuration fills the right
  fields.
- **The 3.0 alpha caps the graded fan.** Since alpha11, a dynamic fan speed
  above **Max** fan speed is lowered to it, and one below **Min** becomes 0
  (release notes and source). Tinman does not cap it
  ([Graded Overhang Fan](06-cooling-and-retraction.md#graded-overhang-fan)).
  The same numbers can therefore give different fan commands. Compare the
  `M106` lines.
- **Consistent surface** is PrusaSlicer's own answer to the walls that slow
  down for minimum layer time
  ([Minimum Layer Time Moves Speed as Well as Fan](06-cooling-and-retraction.md#minimum-layer-time-moves-speed-as-well-as-fan)).
  It slows other features first and keeps the first two perimeters at speed
  until that is not enough. PrusaSlicer has no **Don't slow down outer walls**
  switch.

### Bridges and Overhangs

| Guide value (key) | PrusaSlicer 2.9.8 | PrusaSlicer 3.0 alpha | Tinman Preview 8 |
| --- | --- | --- | --- |
| Bridge flow (`bridge_flow_ratio`) | Print > Advanced > Flow | Print > Infill > Advanced | Process > Quality > Bridging: Bridge flow ratio (`bridge_flow`) |
| Thick bridges (`thick_bridges`) | Print > Layers and perimeters > Quality | Print > Walls & perimeters > Walls quality | Process > Quality > Bridging: Thick external bridges, Thick internal bridges |
| Bridge speed (`bridge_speed`) | Print > Speed > Speed for print moves: Bridges | Print > Speed > Support and bridges | Process > Speed > Overhang speed: External (bridge) |
| Over bridges (`over_bridge_speed`) | Print > Speed > Speed for print moves (2.9.1 and later) | Print > Speed > Support and bridges (reworked in alpha15) | Process > Speed > Overhang speed: Over bridges (Preview 8, PR 114) |
| Overhang speeds (`enable_dynamic_overhang_speeds`, `overhang_speed_0`–`_3`) | Print > Speed > Dynamic overhang speed | Print > Speed > Dynamic overhang speed | Process > Speed > Overhang speed: Slow down for overhangs and four fields (`enable_overhang_speed`, `overhang_1_4_speed`–`overhang_4_4_speed`) |
| Overhang detection (`overhangs`) | Print > Layers and perimeters > Quality: Detect bridging perimeters | Print > Walls & perimeters > Walls quality | Process > Quality > Overhangs: Detect overhang walls (`detect_overhang_wall`) |

- **Overhang speeds count the other way too.** `overhang_speed_0` is the
  steep end, Tinman's 75 % field; `_3` is the mildest, Tinman's 10 % field.
  The keys differ, so copy these by hand (see
  [Check the order of the four overhang speeds](14-speed-tab.md#check-the-order-of-the-four-overhang-speeds)).
- **Thick bridges.** PrusaSlicer has one switch for all bridges, on by
  default. Tinman has two, off by default. A thick strand hangs below its
  layer, so record the setting with every sag reading
  ([Measure Sag Two Ways](06-cooling-and-retraction.md#measure-sag-two-ways)).

### Dimensions

| Guide value (key) | PrusaSlicer 2.9.8 | PrusaSlicer 3.0 alpha | Tinman Preview 8 |
| --- | --- | --- | --- |
| XY offset (`xy_size_compensation`) | Print > Advanced > Slicing: XY Size Compensation | Print > Precision & slicing > Dimensional accuracy: XY size compensation | Process > Quality > Precision: X-Y contour compensation and X-Y hole compensation, separate (`xy_contour_compensation`, `xy_hole_compensation`) |
| Elephant foot (`elefant_foot_compensation`) | Print > Advanced > Slicing | Print > Precision & slicing > Dimensional accuracy | Process > Quality > Precision: Elephant foot compensation, and its number of layers |
| Shrinkage | see [Filament Values](#filament-values-temperature-flow-pa-mvs-and-shrinkage) | | |

- **One XY value for outside and holes.** PrusaSlicer's XY size compensation
  moves every contour of the slice. A positive value grows the part and
  shrinks its holes. There is no hole compensation and no polyhole option in
  2.9.8 or the 3.0 alpha.
  - A constant offset that makes the outside large and the holes small by the
    same amount is corrected by one negative value.
  - Where holes and the outside need different corrections, PrusaSlicer has
    no setting for it. Change the model, and write the allowance down (see
    [Internal holes differ from external contours](07-dimensional-accuracy.md#internal-holes-differ-from-external-contours)).
- **Elephant foot is one layer.** PrusaSlicer shrinks the first layer only,
  and applies nothing when the print has a raft (2.9.8 source). There is no
  layer count.
- **Per object, not per height.** In 2.9.8 both XY and elephant-foot
  compensation can be set per object (right-click the object > **Add
  settings**), but not per height range. The 3.0 alpha allows XY per object,
  and elephant foot per tool, object or part.

### Retraction, Wipe and Lift

| Guide value (key) | PrusaSlicer 2.9.8 | PrusaSlicer 3.0 alpha | Tinman Preview 8 |
| --- | --- | --- | --- |
| Retraction length and speeds (`retract_length`, `retract_speed`, `deretract_speed`) | Printer > Extruder 1 > Retraction | Print > Extrusion & retraction > Retraction | Printer > Extruder 1 > Retraction (`retraction_length`, `retraction_speed`, `deretraction_speed`) |
| Minimum travel (`retract_before_travel`) | Printer > Extruder 1 > Retraction: Minimum travel after retraction | Print > Extrusion & retraction > Retraction | Printer > Extruder 1 > Retraction: Travel distance threshold (`retraction_minimum_travel`) |
| Wipe (`wipe`, `retract_before_wipe`) | Printer > Extruder 1 > Retraction | Print > Extrusion & retraction > Retraction | Printer > Extruder 1 > Retraction: Wipe while retracting, Wipe distance, Retract amount before wipe |
| Lift (`retract_lift`, `travel_ramping_lift`, `travel_max_lift`, `travel_slope`) | Printer > Extruder 1 > Travel lift | Print > Motion & dynamics > Vertical lift | Printer > Extruder 1 > Z-Hop: Z-hop height (`z_hop`), Z-hop type, On surfaces |
| Per-filament override | Filament > Filament Overrides | Filament > Overrides | Filament > Setting Overrides > Retraction |
| Firmware retraction (`use_firmware_retraction`) | Printer > General > Advanced | Printer > General > Capabilities & features | Printer > Basic information > Advanced |

- **The 3.0 alpha moves retraction into Print settings.** It can be overridden
  per tool and per filament, but not per object.
- **No wipe distance.** PrusaSlicer has no wipe-distance setting. The guide's
  note that [wipe changes the effective speed](06-cooling-and-retraction.md#wipe-changes-the-effective-speed)
  was worked out in Tinman. Read PrusaSlicer's own wipe moves in the G-code
  before you compare.
- **No "On surfaces".** PrusaSlicer limits lift by height instead (**Above
  Z** and **Below Z**). The Top Only behaviour described in
  [Travel, Wipe, and Z Hop](06-cooling-and-retraction.md#travel-wipe-and-z-hop)
  is Tinman's.

### Seams, Surfaces, Supports, Adhesion and Tower

| Guide value (key) | PrusaSlicer 2.9.8 | PrusaSlicer 3.0 alpha | Tinman Preview 8 |
| --- | --- | --- | --- |
| Seam position (`seam_position`) | Print > Layers and perimeters > Advanced | Print > Walls & perimeters > Seams | Process > Quality > Seam: Seam position (Rear is Tinman's Back) |
| Seam gap (`seam_gap_distance`) | Print > Layers and perimeters > Advanced: Seam gap distance; a filament can override it | Print > Walls & perimeters > Seams | Process > Quality > Seam: Seam gap (`seam_gap`) |
| Scarf seam (`scarf_seam_placement` and others) | Print > Layers and perimeters > Advanced (2.9.0 and later) | Print > Walls & perimeters > Seams | Process > Quality > Seam: Scarf joint seam (beta) (`seam_slope_type` and others) |
| Wall order (`external_perimeters_first`) | Print > Layers and perimeters > Advanced: External perimeters first | Print > Walls & perimeters > Walls quality | Process > Quality > Walls and surfaces: Walls printing order (`wall_sequence`) |
| Wall generator (`perimeter_generator`) | Print > Layers and perimeters > Advanced | Print > Precision & slicing | Process > Quality > Wall generator (`wall_generator`) |
| Top pattern (`top_fill_pattern`) | Print > Infill > Infill: Top fill pattern | Print > Layers & surfaces > Surface patterns | Process > Strength > Top/bottom shells: Top surface pattern (`top_surface_pattern`) |
| Ironing (`ironing`, `ironing_type`, `ironing_flowrate`, `ironing_spacing`, `ironing_speed`) | Print > Infill > Ironing; speed on Print > Speed | Print > Layers & surfaces > Ironing | Process > Quality > Ironing (`ironing_type`, `ironing_flow`, `ironing_spacing`); speed on Process > Speed |
| Supports (`support_material`, `support_material_style`, `support_material_contact_distance`) | Print > Support material: Generate support material, Style, Top contact Z distance | Print > Supports > Generation: Generate supports (Off, Manual only, On); Interface separation | Process > Support: Enable support, Type, Top Z distance (`support_top_z_distance`) |
| Brim (`brim_type`, `brim_width`, `brim_separation`) | Print > Skirt and brim > Brim | Print > Bed adhesion > Brim | Process > Others > Brim (`brim_object_gap`) |
| Wipe or prime tower (`wipe_tower` and others) | Print > Multiple Extruders > Wipe tower | Print > Multi-material > Wipe tower | Process > Multimaterial > Prime tower (`enable_prime_tower`) |
| Line widths (`extrusion_width` and the others) | Print > Advanced > Extrusion width; a % is of the **layer height** | Print > Extrusion & retraction > Extrusion width; a % is of the **nozzle diameter** | Process > Quality > Line width; a % is of the nozzle diameter (`line_width` and the others) |
| Layer heights (`layer_height`, `first_layer_height`) | Print > Layers and perimeters > Layer height | Print > Layers & surfaces > Layer height | Process > Quality > Layer height |

- **Scarf seams are separate implementations.** PrusaSlicer 2.9 has its own;
  Tinman's comes from OrcaSlicer. The settings do not carry across; tune them
  in the slicer you print from ([Scarf Seams](08-seams-and-surfaces.md#scarf-seams)).
- **Top patterns.** PrusaSlicer's **Monotonic** and **Monotonic lines** are
  Tinman's Monotonic and Monotonic Line.
- **Line widths.** Write widths in millimetres when you record or move a
  profile. A 2.9.8 width of 150 % at 0.20 mm layers is 0.30 mm. In the 3.0
  alpha, 150 % on a 0.4 mm nozzle is 0.60 mm. The 3.0 alpha converts a 2.x
  project's percentages when it imports the project.

### Settings Tinman Preview 8 Took from PrusaSlicer

The cooling, infill-cap and over-bridges rows are in the tables above. The
rest:

| Guide value (key) | PrusaSlicer 2.9.8 | PrusaSlicer 3.0 alpha | Tinman Preview 8 |
| --- | --- | --- | --- |
| Short travel acceleration (`travel_short_distance_acceleration`) | Print > Speed > Acceleration control (advanced) (2.9.3 and later) | Print > Motion & dynamics > Travels acceleration | Process > Speed > Acceleration: Short travel to outer wall (`short_travel_acceleration`, PR 113) |
| Over support interface (`over_support_interface_speed`, `over_support_interface_acceleration`) | none | Print > Speed > Support and bridges; Print > Motion & dynamics > Bridges acceleration (alpha15) | Process > Speed > Other layers speed; Acceleration (PR 114) |
| De-retraction spread (`wipe_tower_deretraction_spread_ratio`) | none | Print > Multi-material > Wipe tower (alpha13) | Process > Multimaterial > Prime tower (PR 125) |
| Used filament compensation (`used_filament_compensation`) | not in the settings tabs | not in the settings tabs; Prusa's presets set 0.95 for the CORE One, CORE One L, MK3.5, MK4 and XL, and 0.955 for the CORE One INDX | Printer > Basic information > Advanced (PR 110) |

- **Short travel acceleration** acts on the same moves in both programs:
  travels to an outer perimeter shorter than the minimum travel after
  retraction. Tinman's label says so. In 2.9.8 use it only with a non-zero
  travel acceleration: 3.0.0-alpha11's notes fixed a case where it was written
  while travel acceleration was 0.
- **Used filament compensation** scales the filament estimates only, never the
  extrusion, in both programs. They count on slightly different bases: on the
  INDX, PrusaSlicer's estimate includes the tool lock's push at each pick-up.
  For any weighed-mass check, use the G-code's E values, not the estimate.
- None of these Tinman settings had been printed in a field run when this
  edition was written ([Tinman Preview 8 Additions](11-orca-tinmanx1-settings-reference.md#tinman-preview-8-additions)).

## Running the Guide's Tests in PrusaSlicer

### Three Ways to Change One Value

PrusaSlicer can vary a setting in a print three ways. Which one works depends
on where the setting lives.

![Three ways to change one value in a PrusaSlicer test print: a height range modifier for print settings such as wall speed, bridge speed and bridge flow; G-code added at a layer from the preview slider for values with a firmware command, such as nozzle temperature and pressure advance; and one value per print for filament and printer values with neither, such as the extrusion multiplier, fan speeds and slicer retraction. Original diagram, CC BY 4.0.](../assets/prusaslicer-vary-one-value.png)

| What you vary | Route in PrusaSlicer |
| --- | --- |
| A print setting that has an object scope: wall speed, bridge speed, bridge flow, overhang speeds, top pattern, seam position | **Height range modifier.** 2.9.8: right-click the object > **Height range Modifier**, set the ranges in millimetres, then add settings to each range. 3.0 alpha: the **Height range** tool, or one box modifier per band, as the Flow Tower plugin does. Prusa's [Modifiers](https://help.prusa3d.com/article/modifiers_1767) page (accessed 2026-12-12) describes it |
| A value with a firmware command: nozzle temperature (`M104`), PA (`M572`, `M900`, `SET_PRESSURE_ADVANCE`) | **G-code at a layer.** In the preview, drag the vertical layer slider to the layer, click the plus icon on it with the right mouse button, and choose **Add custom G-code**. The code runs before that layer prints; a grey cross removes it. Not available with sequential printing (Prusa's [Insert pause or custom G-code at layer](https://help.prusa3d.com/article/insert-pause-or-custom-g-code-at-layer_120490), accessed 2026-12-12; alpha15 stops offering it for sequential prints) |
| A filament or printer value with neither: extrusion multiplier, fan speeds, slicer retraction, shrinkage | **One value per print.** Change it in the preset as a project-only change, slice, export, print; repeat for the next value |

Fan commands do not work as layer G-code. PrusaSlicer's cooling logic writes
its own `M106` commands and does not know about an added one. The fan can
change back at any layer.

### A Safe Recipe for PrusaSlicer

1. Start a new project. Select the printer, filament and print preset under
   test.
2. Load the test model: the guide's download; one of Tinman's **Calibration >
   Tuning Guide tests**, exported with **File > Export > Export all objects as
   STLs**; or a model built from the chapter's dimensions. Tinman's Tuning
   Guide tests change no preset and vary nothing by layer, so their geometry
   is the whole test. Only the "support off" object setting is lost on export.
3. Turn supports off: in 2.9.8 untick **Generate support material**; in the
   3.0 alpha set **Generate supports** to Off. Set the brim as the test asks.
4. Make the change the test calls for: a height range, layer G-code, or a
   preset change you do not save. PrusaSlicer marks an unsaved preset as
   modified. Discard the change after the test, as in Tinman's
   [Safe Recipe](25-running-tinman-calibrations.md#the-safe-recipe).
5. Slice. In the preview, check the legend that shows the varied value: speed,
   volumetric flow rate, fan speed or temperature.
6. Export a plain `.gcode` copy for review, and search it for the commands
   (`M104`, `M572`, `M900`, `M106`, `G1 E-`). 2.9.8 writes binary `.bgcode`
   when the printer profile's **Supports binary G-code** (Printer > General >
   Firmware) and the binary G-code preference are both on. The 3.0 alpha lets
   you pick the format in the save dialog.
7. Print, and record the slicer name, exact version and every changed value
   in the experiment log ([Slicer Baseline](01-foundations.md#slicer-baseline)).

### Test by Test

The pass marks are the chapters' own. Only the way the print is made
changes.

| Chapter and test | Model | How the value changes in PrusaSlicer | Store the result in |
| --- | --- | --- | --- |
| [24](24-benchy-inspection-and-measurement.md), 3DBenchy | the stock 3DBenchy STL at 100 %, or Tinman's 3DBenchy entry | nothing; the profile as it stands | (grading only) |
| [01](01-foundations.md#measure-the-first-layer-not-only-look-at-it), First layer and Full-bed first layer | Tinman's entries, or five 40 × 40 × 0.8 mm boxes; a box one first layer thick, scaled to the bed × √0.95 | nothing; brim off for the full bed | the printer's Z offset, on the printer or Printer > General |
| [02](02-conditioning-and-temperature.md#run-the-tower-in-tinman), Temperature | 3.0: **Temperature Tower** plugin; 2.9.8: a banded tower | `M104` at each band, by layer G-code (the plugin adds them) | Filament > Filament > Temperature (3.0: Filament > Material & temperatures) |
| [02](02-conditioning-and-temperature.md#a-simple-bond-check), Bond check | Tinman's entry (three 10 × 5 × 45 mm bars) | one temperature per print | as above |
| [03](03-volumetric-flow.md#read-the-ramp), MVS ramp | 3.0: **Flow Tower** plugin; 2.9.8: a single wall with height ranges | wall speed per height range | Filament > Advanced (3.0: Overrides) > Max volumetric speed |
| [04](04-pressure-advance.md#test-methods), PA | a hollow two-wall tower | `M572`, `M900` or `SET_PRESSURE_ADVANCE` by layer G-code | 2.9.8: the filament start G-code; 3.0: Filament > Extrusion & calibration > Pressure advance |
| [05](05-flow-ratio.md#read-the-coupons), Flow ratio | one flow coupon or block with a broad top | one extrusion multiplier per print | Filament > Filament (3.0: Filament > Extrusion & calibration) > Extrusion multiplier |
| [06](06-cooling-and-retraction.md#cooling-test-method), Cooling and bridges; OVH01; BAB01 | Tinman's Cooling and bridges entry; the chapter's dimensions | one fan value per print; bridge settings per object | Filament > Cooling; Print settings for bridges |
| [06](06-cooling-and-retraction.md#retraction-test), Retraction; SRT01 | two pillars | one length per print, or firmware retraction by layer | Printer > Extruder 1 (3.0: Print > Extrusion & retraction), or a filament override |
| [07](07-dimensional-accuracy.md#choose-the-test-by-the-question), DIMS01; FOOT01; HOLE01; BOSS01 | Tinman's Dimensional accuracy entry; the chapter's dimensions | shrinkage per print; XY and elephant foot per object | Filament > Advanced (3.0: Filament > Extrusion & calibration) > Shrinkage compensation; Print > XY and elephant-foot compensation |
| [08](08-seams-and-surfaces.md#a-seam-test-that-works), Seams; Top surface A/B | Tinman's entries | seam position and top pattern per object; seam gap per print | Print settings |
| [09](09-validation.md#val01-functional-bracket-and-fit-coupon), VAL01 and the TUNED Benchy | `models/val01.stl` or your own render; the stock Benchy | nothing; the tuned presets as saved | (grading only) |

### 01: First Layer

Measure the five squares against the sliced first-layer height, as in
[Measure the First Layer](01-foundations.md#measure-the-first-layer-not-only-look-at-it).
For the [Full-Bed First Layer Test](01-foundations.md#full-bed-first-layer-test),
the chapter's "In any slicer" recipe works as written. Set the brim type to
No brim, and keep the sheet clear of the purge line that your printer's start
G-code draws. The Z offset in Printer Settings (`z_offset`) is a slicer
offset. Many printers, Prusa's among them, also keep a first-layer offset of
their own. Record which one you changed.

### 02: Temperature

**3.0 alpha: Plugins > Calibration > Temperature Tower.** Read from the
plugin's source:

- **Fields:** Min Temperature (default 190), Max Temperature (230), Num Steps
  (5).
- **Geometry:** a 1 mm base, then one 10 mm step per temperature. The
  temperature is embossed on each step.
- **Order:** the tower prints **hottest at the bottom**, like Tinman's. Each
  step is (max − min) / (steps − 1) cooler than the one below.
- **Temperature commands:** the plugin adds `M104 S<temperature>` as layer
  G-code one layer above each step's start.
- **Other changes:** it first **removes every layer G-code already on the
  bed**. It sets the bed's print preset to 15 % infill, 3 bottom and 5 top
  layers, and the tower object to 0 % infill.

The defaults give 10 °C steps. For the guide's 5 °C steps, set Num Steps to
(max − min) / 5 + 1. For 240–270 °C that is 7. Use the maker's range, extended
by one or two steps where that is safe, as in
[Run the Tower in Tinman](02-conditioning-and-temperature.md#run-the-tower-in-tinman).
`M104` does not wait, so each step's first layers print while the nozzle
changes temperature. Judge above the transitions
([Design a Temperature Tower](02-conditioning-and-temperature.md#design-a-temperature-tower)).

The plugin's steps are not Tinman's bands. This chapter has not compared them
in a print. Read the features they carry with
[Read the Tower](02-conditioning-and-temperature.md#read-the-tower). If they
lack a bridge or a stringing feature, take that reading from the Bond check or
the cooling model.

**2.9.8.** Use any banded tower: export the geometry of Tinman's
**Calibration > Temperature** tower, or use your own. Add `M104 S<t>` at the
first layer of each band from the preview slider. Follow
[Design a Temperature Tower](02-conditioning-and-temperature.md#design-a-temperature-tower),
and check the commands' heights in the G-code. Keep the band with the
[Selection Rule](02-conditioning-and-temperature.md#selection-rule) and store
it in the filament preset.

The [Bond check](02-conditioning-and-temperature.md#a-simple-bond-check)
prints one setting per print, so it needs nothing special.

### 03: Maximum Volumetric Flow

**3.0 alpha: Plugins > Calibration > Flow Tower.** Read from the plugin's
source:

- **Fields:** Min Vol. Flow Rate (default 1 mm³/s), Max (25 mm³/s), Num Steps
  (15), Step Depth (3 mm, rounded down to whole layers), ticks and brim on.
- **Geometry:** one serpentine wall, about 160 × 100 mm, printed at 0.75 × the
  nozzle diameter per layer and 1.75 × the nozzle diameter wide, with a 5 mm
  outer brim.
- **Steps:** each step is a modifier that sets the wall speed for one flow.
  Step `i` (counting from 1 at the bed) asks for:

  ```text
  flow (mm^3/s) = min + (max - min) * (i - 1) / (steps - 1)
  ```

  So step `i` starts at height (i − 1) × step depth. The defaults go up by
  about 1.71 mm³/s per 3 mm step.
- **Ticks:** at each step boundary, the outer wall is 1.5 × wider for one
  layer. Count ticks from the bottom.
- **Other changes:** the plugin sets the bed's layer and first-layer heights,
  and sets the MVS of the **bed's first material slot** to 0 (no limit).

Check before printing:

- **The slot.** If the tower prints from another slot, that filament's MVS
  still caps it and the top of the tower prints at one flat value (compare
  [If the Ramp Goes Flat](03-volumetric-flow.md#if-the-ramp-goes-flat)).
- **The print-level limit.** A non-zero print-level MVS also caps it.
- **The legend.** In the preview, the **Volumetric flow rate** legend must
  step up all the way to the top.
- **Don't save.** Do not save the presets afterwards.

**2.9.8.** Build the same test by hand:

1. Take a single-wall object: one perimeter, 0 % infill, no top or bottom
   layers, as object settings. Set the layer height and the external
   perimeter width in millimetres, so that you know `h` and `w` below.
2. Add height range modifiers, one per step, each setting **Perimeters** and
   **External perimeters** speed (`perimeter_speed`,
   `external_perimeter_speed`).
3. Work out each speed from the flow you want. PrusaSlicer's line has a
   cross-section of `(w - h) * h + 3.1416 * (h / 2)^2` (the formula the Flow
   Tower plugin uses), so: speed = flow / that area. For a 0.70 mm wide,
   0.30 mm high line, the area is 0.191 mm², and 20 mm³/s needs 105 mm/s.
4. Set the filament and print MVS to 0 for the test, without saving.
5. Check the preview's volumetric flow legend, and check that the printer's
   **Machine limits** don't cap the top speeds.

**Reading a stepped ramp.** Read it with
[Read the Ramp](03-volumetric-flow.md#read-the-ramp). The steps change how you
turn the onset into a number:

- The onset is bracketed: it lies between the last clean step and the first
  failing step.
- Either rerun between those two flows with finer steps, or apply the guide's
  margin of 0.90–0.95 to the last clean step
  ([Set a Production Limit](03-volumetric-flow.md#set-a-production-limit)).
  That is conservative.
- *Inference:* the first failing step's flow, times 0.90–0.95, can overshoot
  by up to one step.

### 04: Pressure Advance

PrusaSlicer has no PA tower or pattern generator in 2.9.8 or the 3.0 alpha.

**PA tower.** Use a hollow box with sharp corners: 2 perimeters, 0 % infill and
0 top layers, as object settings. Or export Tinman's PA Tower object. Then
either:

- **Add one command per band** from the preview slider: `M572 S<value>` (Prusa
  firmware, or `M572 D0 S` on RepRapFirmware), `M900 K<value>` (Marlin) or
  `SET_PRESSURE_ADVANCE ADVANCE=<value>` (Klipper); or
- **Let the layer-change G-code write them.** Put a formula, as a change you
  do not save, in Printer > Custom G-code > **After layer change G-code**. It
  runs after every layer change except the first. For bands of 5 layers, from
  0 in steps of 0.002:

  ```text
  {if layer_num % 5 == 0}M572 S{0.002 * (layer_num / 5)}{endif}
  ```

  Change the command, step and band height for your setup. The 3.0 alphas
  have no custom G-code editor yet (alpha11 notes). Check that the field
  accepts the text before you rely on it.

Then:

- The first band prints at the profile's own PA. Ignore it, or set the
  profile's value to the start of the range for the test.
- In the INDX run's reading of Prusa's firmware, each PA change waits for
  queued moves to finish (see
  [Firmware Notes](04-pressure-advance.md#firmware-notes)). Write the command
  only when the band changes, as above, not on every layer.
- Read each band's value from the G-code, as in
  [PA Tower: find the band](04-pressure-advance.md#pa-tower-find-the-band).
- In the 3.0 alpha, the PA setting is written only at tool starts and changes.
  Your layer commands then win until the next tool change, so run the tower on
  one tool.

Neither the formula nor the tower has been printed in a field run. Check the
`M572` lines and their heights in the G-code before printing.

**Production conditions.** The guide decides PA with a
[PA Pattern](04-pressure-advance.md#pa-pattern-choose-the-value-at-production-conditions)
at the profile's real speeds and accelerations. PrusaSlicer has no equivalent.
Two ways to cover it:

- Print a second, narrow tower with its walls set to your outer-wall speed and
  acceleration, as object or range settings.
- Or generate the PA Pattern in Tinman with the same printer, firmware, nozzle
  and filament, and type in your PrusaSlicer profile's speeds. PA is a firmware
  value, so the pattern measures the same thing. *Inference; not tried in a
  field run.*

Store the value as described in
[Pressure Advance in PrusaSlicer](#pressure-advance-in-prusaslicer), and check
the last PA command before the first extrusion in the G-code.

### 05: Flow Ratio

PrusaSlicer has no flow-coupon generator. The extrusion multiplier is a
filament value with no object or height scope in either version, so one plate
cannot carry several values.

**Procedure.**

1. Print one coupon per value: the same block with a broad top surface each
   time, at the same place on the bed. Export one of Tinman's flow-ratio
   coupons as an STL, or use any such block.
2. Follow [Coarse and Fine Passes](05-flow-ratio.md#coarse-and-fine-passes):
   1–2 % steps to find the region, then 0.5 % steps.
3. Read the coupons as in [Read the Coupons](05-flow-ratio.md#read-the-coupons),
   including the advice when every coupon looks the same.

The arithmetic is simpler than in Tinman: the new multiplier is the
multiplier the best coupon printed with. Each coupon is a separate print, so
print-to-print scatter is part of every comparison. Print the control (the
current value) again whenever two neighbours are hard to tell apart.

Prusa's help documents a vase-wall method (measure a single wall, multiplier =
0.45 / average wall) and a visual method in 1–2 % steps. It says the
calibration is "not needed for a new factory-fresh printer"
([Extrusion multiplier calibration](https://help.prusa3d.com/article/extrusion-multiplier-calibration_2257),
accessed 2026-12-12). The guide prefers the top-surface comparison; see
[Measured Single-Wall Methods](05-flow-ratio.md#measured-single-wall-methods)
for why.

### 06: Cooling, Bridges and Retraction

- **Cooling model.** Export Tinman's **Cooling and bridges** entry. The guide
  already changes one fan setting per print
  ([Cooling Test Method](06-cooling-and-retraction.md#cooling-test-method)),
  and that is the only route PrusaSlicer has.
  - Remember that **Bridges fan speed** is the overhang fan too.
  - Remember that **Enable auto cooling** off also stops the layer-time fan.
- **Graded fan.** Print the fins with **Enable dynamic fan speeds** off, then
  on, nothing else changed
  ([Graded Overhang Fan](06-cooling-and-retraction.md#graded-overhang-fan)).
- **OVH01.** OVH01 rewrites the overhang fan by height band with a
  post-processing script
  ([OVH01](06-cooling-and-retraction.md#ovh01-overhang-fan-bands-in-one-print)).
  - In 2.9.8, set the script in Print > Output options > Post-processing
    scripts.
  - The 3.0 alphas have no post-processing scripts yet: run the script on the
    exported G-code yourself.
  - Give **Bridges fan speed** a value no other fan command uses, with
    **Detect bridging perimeters** on and dynamic fan speeds off, so the fins'
    overhangs get it. OVH01's fins have no bridges, so sharing the value with
    bridges does no harm there.
- **BAB01.** The bridge coupons work as per-object settings in both versions
  ([BAB01](06-cooling-and-retraction.md#bab01-bridge-ab-coupons)). Thick
  bridges is an object setting; bridge speed and bridge flow can be set per
  object (and per height range in 2.9.8). PrusaSlicer writes no per-object override
  summary into the G-code, so check each coupon's bridge moves in the preview.
- **Retraction tower and SRT01.** PrusaSlicer has no retraction tower, and
  slicer retraction cannot change by object or height in either version. Use
  either route below. Read with the chapter's own pass marks:
  [Retraction Test](06-cooling-and-retraction.md#retraction-test) and
  [SRT01](06-cooling-and-retraction.md#srt01-short-retraction-tower).
  - **One length per print.** Print a small two-pillar model, a few minutes a
    print, over the range you would give the tower. Print the lengths in
    random order, so that long ones do not always print last. This also
    answers SRT01's question.
  - **Firmware retraction.** With **Use firmware retraction** on, PrusaSlicer
    writes `G10`/`G11` and the firmware's length applies. You can then change
    the length by layer G-code: `M207 S<length>` on Marlin or
    RepRapFirmware, `SET_RETRACTION RETRACT_LENGTH=<length>` on Klipper. Only
    where your firmware supports it; this chapter has not checked Prusa's
    firmware for it. The length then lives in the firmware, not the slicer
    profile. Record where it lives.

### 07: Dimensions

Export Tinman's **Dimensional accuracy** entry (DIMS01). Use an outer-only
brim or none.

- **Shrinkage.** Type it in PrusaSlicer's notation (next section).
- **Emitted span.** Check it as in
  [Where the Settings Live in Tinman](07-dimensional-accuracy.md#where-the-settings-live-in-tinman).
  At 0.4 % (Tinman's 99.6 %), a 120 mm frame's outer wall is commanded at
  about 120.48 mm.
- **Matching filaments.** PrusaSlicer, like Tinman, applies shrinkage
  compensation only when every filament the print uses has the same value.

The feature tests:

- **[FOOT01](07-dimensional-accuracy.md#foot01-elephant-foot-blocks).**
  Blocks A (control) and B (a larger one-layer value) work as object
  settings. Block C needs compensation tapered over several layers, which
  PrusaSlicer does not have. If B does not remove the flare, record that, and
  look at the flare's causes (Z squish, heat, first-layer flow) rather than
  the compensation.
- **[HOLE01](07-dimensional-accuracy.md#hole01-four-hole-bars).** Only the
  control bar can be built: PrusaSlicer has no hole compensation and no
  polyholes. Use the control to size the holes in the model, and keep that
  design allowance with the profile.
- **[HOLE02](07-dimensional-accuracy.md#hole02-adaptive-hole-compensation).**
  Print a plate with the same holes and measure it. PrusaSlicer has no
  correction by hole size, so put each size's error into the model.
- **[BOSS01](07-dimensional-accuracy.md#boss01-round-boss-sizes).** BOSS01
  is geometry only and works unchanged.
- **[BOSS02](07-dimensional-accuracy.md#boss02-adaptive-boss-compensation).**
  PrusaSlicer has no correction by boss size. Use BOSS01, and put each size's
  error into the model.

### 08: Seams and Surfaces

Export Tinman's **Seams** and **Top surface A/B** entries.

- **Seams.** Seam position is an object setting. Seam gap is print-wide in
  2.9.8, or a filament override, so change it one print at a time. For "no
  scarf", set **Scarf joint placement** to Nowhere.
- **Reading.** Read the seam in the G-code or the preview, not the photo
  ([A Seam Test That Works](08-seams-and-surfaces.md#a-seam-test-that-works)).
- **Top surface A/B.** Set **Top fill pattern** per object: **Monotonic
  lines** on row A, **Monotonic** on row B.

### 09: VAL01 and the TUNED Benchy

VAL01 and its pass marks are unchanged
([VAL01](09-validation.md#val01-functional-bracket-and-fit-coupon)).

- **Model.** Use `models/val01.stl` or your own render with the material and
  revision label ([The Model](09-validation.md#the-model)).
- **Settings.** Slice from the tuned presets, supports off, at the profile's
  own layer height.
- **Thick bridges.** It is on by default in PrusaSlicer. Record it with the
  sag readings: a thick strand reads as sag on an absolute offset
  ([Measure Sag Two Ways](06-cooling-and-retraction.md#measure-sag-two-ways)).
- **G-code review.** Review a plain `.gcode` copy
  ([Review the G-Code](09-validation.md#review-the-g-code)). 2.9.8 writes
  its full configuration at the end of the file, between
  `; prusaslicer_config = begin` and `end`, so you can check each tuned value
  there:
  - temperatures;
  - the PA command;
  - the extrusion multiplier;
  - MVS;
  - retraction;
  - fans.
- **TUNED Benchy.** The same applies to the
  [TUNED Confirmation Benchy](09-validation.md#tuned-confirmation-benchy).
  "Select the printer only and check that the `TUNED` presets load" means, in
  PrusaSlicer, that the saved filament and print presets are the ones your
  printer selects.

## What PrusaSlicer 3.0 Changed for Tuners

From the 3.0.0-alpha11 to alpha15 release notes and the alpha15 source. Alpha
features can change before 3.0.

| Change | Since | In Tinman? |
| --- | --- | --- |
| Pressure advance is a filament setting (Disabled, Enabled, Automatic calibration), written after the filament start G-code | 3.0 alphas (alpha11's presets use it) | PrusaSlicer only. Tinman has its own PA setting, from OrcaSlicer |
| A % line width is computed over the nozzle diameter, not the layer height; 2.x projects are converted on import | alpha11 | PrusaSlicer only. Tinman's % widths were already over the nozzle diameter |
| Built-in Flow Tower and Temperature Tower, as Lua plugins on the Plugins menu | alpha11 | PrusaSlicer only. Tinman has its own Calibration menu |
| Retraction and travel lift move to Print settings, with per-tool and per-filament overrides; a fourth preset type for per-tool print settings | 3.0 alphas | PrusaSlicer only |
| Settings can be starred into a favourites list | alpha11 | also in Tinman Preview 8 (PR 121) |
| Organic supports fixed under low overhangs | alpha11 | also in Tinman Preview 8 (PR 123) |
| The graded fan is capped at Max fan speed, and a value below Min becomes 0 | alpha11 | PrusaSlicer only; Tinman's graded fan is not capped |
| The preview remembers which features are hidden | alpha13 | also in Tinman Preview 8 (PR 118) |
| 0.1 mm painting brush; Height range in seam and fuzzy-skin painting | alpha13 | also in Tinman Preview 8 (PR 117) |
| Wipe tower on tool changers: de-retraction spread over the purge line; travels retract and lift | alpha13 | also in Tinman Preview 8 (PR 125) |
| Wipe tower **Maximal print speed** | alpha13 | PrusaSlicer only |
| Shrinkage compensation no longer skipped in some cases | alpha13 | PrusaSlicer only (a PrusaSlicer fix; Tinman's compensation is OrcaSlicer's code) |
| Speed and acceleration over zero-gap support interfaces; Over bridges reworked | alpha15 | also in Tinman Preview 8 (PR 114) |
| Combo boxes and number fields change with the mouse wheel when hovered | alpha15 | PrusaSlicer only; it can be turned off in Preferences ("Scroll wheel changes value") |
| Objects can be lifted off the bed | alpha11 | PrusaSlicer only |

### What 3.0 Beta1 Changes

From the beta's release notes (2026-12-16). Two of these move or remove a value
this guide tunes, so check them before you carry a 3.0 alpha preset forward.

| Change | What it means for a tune |
| --- | --- |
| The print-level **Max volumetric speed** is gone; the limit is the filament's `filament_max_volumetric_speed` | The trap of a print-level limit capping a ramp cannot happen in beta1. It still can in 2.9.8 |
| **Internal bridge flow ratio** (`internal_bridge_flow_ratio`) and **Thick internal bridges** are new; **Thick bridges** is now **Thick external bridges** | Internal and external bridges can be tuned apart, as in Tinman. Test one at a time |
| Both bridge flow ratios can be overridden for each filament | A bridge result can live in the filament profile |
| Nozzles too different to share one print preset, such as 0.25 and 0.8 mm, can be used together, and single extruders can be switched off | See Tinman's [Mixed Nozzle Sizes](16-multimaterial-tab.md#mixed-nozzle-sizes) for the checks; they apply to any slicer |
| Printer sync shows which material and nozzle are loaded | Compare it with the spool, not only the screen |
| Fixes for the gap between the wipe tower and its first layer, tower depth with multi-tool ramming, and gaps in narrow solid infill | Recheck a tower or a narrow top that was judged on an alpha |
| Projects from 2.x with unknown printers open; user presets can be deleted | – |
| Beta presets are kept in a folder of their own (`PrusaSlicer3-dev`) | A value tuned in 2.9.8 or an alpha is not there until you import it |
| An AI-assistant (MCP) server, off by default, on this computer only | The same rules as for [Tinman's](23-application-and-project-help.md#ai-assistant-control) |

### Earlier Features Tinman Took from PrusaSlicer

These came in PrusaSlicer 2.6–2.9 and are in 2.9.8. Tinman added them in
Preview 8 under PrusaSlicer's keys, except short travel acceleration, which
Tinman stores under its own key.

| PrusaSlicer feature | Since | Tinman Preview 8 |
| --- | --- | --- |
| Dynamic fan speeds (graded overhang fan) | 2.6.0 | **Graded overhang fan** (PR 115) |
| Per-filament infill speed caps | 2.8.0 | **Max non-crossing / crossing infill speed** (PR 112) |
| Over bridges speed | 2.9.1 | **Over bridges** (PR 114) |
| Consistent surface cooling and perimeter transition distance | 2.9.3 | **Cooling slowdown logic** (PR 116) |
| Travel short distance acceleration | 2.9.3 | **Short travel to outer wall** (PR 113) |

PrusaSlicer's shrinkage compensation (2.8.0) was not ported. Tinman's
**Shrinkage (XY)** and **(Z)** come from OrcaSlicer and use the other notation.

## Moving Between PrusaSlicer and Tinman

### Projects

- **PrusaSlicer 3 project → Tinman (Preview 8, PR 111).** Tinman opens the
  objects, parts, modifiers, support blockers and enforcers, names, layer
  ranges, mapped per-object settings, painting and beds. It does **not** load
  the project's printer, print or filament presets. The project brings the
  geometry and the object choices, not the tune. The full list is in
  [Import and Export](23-application-and-project-help.md#import-and-export).
  PR 111 covers 3.x projects only; it does not cover a 2.x project.
- **Tinman → PrusaSlicer.** Export the objects as STL (**File > Export >
  Export all objects as STLs**). Object settings do not carry over; set them
  again in PrusaSlicer, starting with support off.

### Presets

Tinman does not read PrusaSlicer presets. Two routes:

- **By hand.** Use the maps above and the porting table in
  [Porting a Profile](20-profile-integrity-and-experimental-resets.md#porting-a-profile-to-another-printer-or-material).
- **Tinman's preset generator (PR 124)**, a script for profile makers:
  `scripts/prusa_yaml/prusa_yaml_to_tinman.py` in Tinman's source.
  - It reads PrusaSlicer 3.0's YAML vendor presets.
  - Its `generate` command writes standalone Tinman printer, process and
    filament presets for **File > Import > Import Configs**, with a report of
    every key it could not map.
  - `compare` checks generated presets against Tinman's bundled ones, and
    `list` shows the printer configurations.
  - It starts with the CORE One INDX. It needs only Python's standard
    library.
  - It converts shrinkage and moves PA into the filament start G-code for
    Prusa firmware.
  - It converts % widths to millimetres. Since Preview 9 (PR 128) it uses the
    **nozzle diameter**, the 3.0 rule, unless the bundle or
    `--prusaslicer-version` says 2.x, which used the layer height. Presets
    generated with Preview 8's script have widths about half as wide as intended
    at 0.2 mm layers with a 0.4 mm nozzle: generate them again.

### Shrinkage Notation

PrusaSlicer and Tinman write the same correction in two ways:

| | PrusaSlicer | Tinman |
| --- | --- | --- |
| What you type | how much the part shrinks: 100 mm measured 99.4 mm → **0.6 %** | the size after cooling: **99.4 %** |
| Scale applied | 100 / (100 − value) | 100 / value |
| Range | −10 to 10 % | 50–150 % |
| Conversion | PrusaSlicer = 100 − Tinman | Tinman = 100 − PrusaSlicer |

Both apply the same scale, 100 / 99.4 = 1.006036 in the example; that is the
[Proportional Compensation Formula](07-dimensional-accuracy.md#proportional-compensation-formula).

To re-measure a part printed with compensation set, convert to Tinman's form,
apply the chapter's formula, and convert back. A part printed at 0.4 % (99.6)
that fits 1.00049 of nominal gives 99.6 × 1.00049 = 99.65, which is 0.35 % in
PrusaSlicer.

A Tinman value typed into PrusaSlicer (99.78) is outside PrusaSlicer's range.
A PrusaSlicer value typed into Tinman (0.22) is not a valid size: Tinman's
bundled INDX Generic ABS once carried "0.22%" in Z and would not slice (fixed
in Preview 8, PR 110).

### Checks After Porting a Preset

Slice the same test model in both programs from the old and the ported
presets, then compare the G-code as text, as in
[Profiles Across Updates](21-slicer-upgrades-and-calibration-changes.md#profiles-across-updates):

1. **Start block:** the same heating, waits, mesh and purge.
2. **Temperatures:** the same `M104`/`M109` and `M140`/`M190` values, and the
   change after the first layer.
3. **PA:** the last `M572`, `M900` or `SET_PRESSURE_ADVANCE` before the first
   extrusion carries the tuned value, and nothing later replaces it.
4. **Widths and flow:** the line widths in millimetres; the flow ratio; the
   MVS (the highest value in the preview's flow legend).
5. **Fans:** the `M106` commands on the first layers, on a bridge and on an
   overhang. The fan ramp, the bridge fan and the graded fan differ between
   the programs.
6. **Retraction and lift:** the retraction length and speed (`G1 E-` moves),
   the minimum travel, wipe and lift.
7. **Size:** the emitted span of a known feature, with shrinkage on.
8. **Defaults:** brim, thick bridges, seam gap and fan-off layers, which the
   ported preset may have left to the program's default.

Then print VAL01 from the ported presets before you call them tuned. Treat a
ported preset like a new one ([VAL01](09-validation.md#val01-functional-bracket-and-fit-coupon)).

## Known Traps

- **Two installs, two sets of presets.** 2.9.8 and a 3.0 alpha keep separate
  configurations. Record which one a value was tuned in.
- **% widths changed meaning in 3.0.** The 2.x base is the layer height; the
  3.0 base is the nozzle diameter. Record widths in millimetres.
- **PA can live in two places.**
  - In 2.9.8 it is in the filament start G-code, in a branch chosen by printer
    and nozzle. Editing the wrong branch changes nothing.
  - In the 3.0 alpha, the setting wins over the start G-code, and Automatic
    calibration asks the firmware to calibrate.
  - Check the last PA command in the G-code.
- **Shrinkage is the amount shrunk.** 0.22 % in PrusaSlicer is 99.78 % in
  Tinman.
- **Enable auto cooling off also stops the layer-time fan.**
- **One fan for bridges and overhangs.** Changing it for one changes both.
- **XY size compensation moves holes too,** and elephant-foot compensation is
  one layer, none over a raft.
- **The calibration plugins edit the current bed.** In the 3.0 alpha the Flow
  and Temperature Towers change the bed's presets without saving them, and
  the Temperature Tower removes the bed's existing layer G-codes. Run them in
  a new project, and don't save the presets afterwards. This is from the
  plugin source; this chapter has not run them.
- **The Flow Tower lifts the limit on one slot only** (the bed's first
  material slot). A print-level MVS or another slot flattens the ramp.
- **Layer G-code is not offered for sequential prints** (**Complete
  individual objects**). A tower printed sequentially gets no band commands.
- **Binary G-code can't be searched as text.** Export a `.gcode` copy for
  review.
- **Filament estimates can be scaled.** Prusa's 3.0 printer presets scale
  filament estimates by 0.95, or 0.955 on the INDX. Use the G-code's E values
  for mass checks.
- **The mouse wheel changes values** in the 3.0 alpha when the pointer is over
  a field. Check a setting you scrolled past, or turn the behaviour off in
  Preferences.
- **Defaults differ.** Brim, thick bridges, seam gap and fan-off layers differ
  from Tinman's ([table](#prusaslicer-orcaslicer-and-tinman)). A test copied
  from a Tinman run is the same test only if those match.
