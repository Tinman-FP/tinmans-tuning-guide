# Multimaterial Tab

> **At a glance**
> - **Decide:** prime tower, purge and tool-change settings; on a tool
>   changer, tower or no tower
> - **Test:** a short multi-material part, or a band of the real part,
>   checked in the G-code
> - **Keep:** clean, repeatable changes with the smallest stable tower

All groups in this chapter are **Shared 2.4.2**, with one exception: the
Prime tower's **De-retraction spread ratio** is a **Tinman addition
(PrusaSlicer port)**, added in Preview 8 (see
[Difference Labels](11-orca-tinmanx1-settings-reference.md#difference-labels)).
TinmanX1's continuous-fiber
system is not configured through these ordinary color/material-change controls;
see [TinmanX1 fiber and strength tools](18-tinmanx1-fiber-and-strength-tools.md).

OrcaSlicer 2.5, and so current Tinman, extends nozzle variants and
tool-change settings; see the [upgrade chapter](21-slicer-upgrades-and-calibration-changes.md#new-controls-do-not-replace-the-tuning-order).
Verify each tool's resolved filament values and slot mapping after sync or
migration, and check the bed temperature the G-code actually uses when
materials with different bed temperatures share a plate.

Some multi-material state lives only in the project, in no preset: the prime
tower's X/Y position and the flushing volumes. A template project carries them
into every project made from it; a new project starts from the defaults.
Reselecting a filament in a slot resets the slot's colour, and Tinman then
recomputes the flushing volumes from the colours.

**Viewing a G-code file resets the flush multiplier.** In Tinman (Preview 8
included, on the OrcaSlicer 2.5.1 base), opening a `.gcode` file in the viewer
sets the flushing-volume multiplier to 1, and it stays 1 through new projects,
preset changes and restarts. Every later multi-material slice then purges a
different amount. Fixed in OrcaSlicer 2.5.3, not yet in Tinman. After viewing
a G-code file, reopen **Flushing volumes** and restore the multiplier before
slicing a multi-material plate, and compare G-code files with a text diff
rather than the viewer.

## Prime Tower

| This group | |
| --- | --- |
| **What it controls** | Creates a sacrificial structure used to restore pressure, purge color or material, and stabilize tool changes. |
| **Change it when** | Multi-material transitions produce missing starts, contamination, unstable pressure, or unreliable nozzle readiness. |
| **Aim for** | Clean, repeatable transitions with the smallest tower that remains mechanically stable. |

| Control | What it does |
| --- | --- |
| Enable | Controls tower creation. |
| Skip points and interface features | Tune path continuity around changes. |
| Interface cooldown | Controls tower cooling during transition work. |
| Framework, width, prime volume, brim width, and infill gap | Control tower structure and purge capacity. |
| Rotation | Changes footprint orientation. |
| Bridging distance, purge-line spacing, extra flow, and maximum purge speed | Control how purge roads are deposited. |
| `De-retraction spread ratio` | **Tinman addition (PrusaSlicer port)**, Preview 8, Advanced; tool changers only. Spreads the new tool's de-retraction over the start of the purge line instead of standing still. Default 0.125; 0 turns the spread off. |
| Wall type, cone angle, rib length/width, and wall fillet | Tune stability. |
| `No sparse layers` | Avoids a weak intermittent tower. |
| Single-extruder multimaterial priming | Enables startup behavior for that hardware class. |

Inspect tower paths and confirm bed clearance. A tower that is too small can
fail late and endanger an otherwise good part.

**Tool-change sequence changed in Preview 8 (tool changers).** On a tool
changer using Tinman's non-Bambu prime tower (several filaments,
single-extruder multi-material off), three things changed together, with no
setting changed by the user:

- the new tool de-retracts while moving back along its first purge line, by a
  length set from the filament's multi-tool ramming volume times the spread
  ratio, instead of standing still at the purge start, which is where a blob
  formed (not on a filament's first use, or with firmware retraction);
- the tower's walls start where the purge ended, with no travel back across the
  tower;
- tower travels at least as long as the retraction's minimum travel now retract
  and Z-hop like the print's own travels.

In an INDX slice, tower travels went from 377 (152 of them unretracted) to 228,
all retracted; filament used was unchanged. Single-extruder, MMU and Bambu AMS
output is unchanged. None of this has been printed in a field run yet. Recheck
any tool-change start or tower-stringing result from Preview 7 or older on
Preview 8 before relying on it.

**Type 1 towers take the filament's prime volume.** On a Type 1 tower (all
Bambu Lab printers, and Tinman's Qidi profiles), each change purges the
filament's own prime volume: 45 mm³ by default for a filament change and 60 mm³
for a hotend change. The process **Prime volume** above is only a fallback
there. Tinman (OrcaSlicer 2.5.1 base) does not show the filament's field, so
changing the process value does nothing on those printers. OrcaSlicer 2.5.2
shows it on the filament's Multimaterial page; not yet in Tinman.

### Tool Changers with a Nozzle per Tool

On a tool changer each tool has its own nozzle, so a colour change swaps
nozzles instead of flushing one nozzle from one colour to the next. Vendor
templates may then prime each tool at a station on the dock instead of on a
tower. On a part with many small colour visits, that can fail.

**Observation.** CORE One+ INDX 8-tool changer, 0.4 mm HF nozzles, 3D-Fuel PCTG
(TUNED), 0.20 mm layers; a part printed standing, black body with red and
white lettering painted 1.2 mm deep; 2026-11-22 to 11-26.

| | No tower (station purge) | Tower on the lettering side |
| --- | --- | --- |
| Tool changes | 885 | 837 |
| Time | 6 h 52 min | 8 h 48 min (about +28 %) |
| Filament | 68 g | 132.6 g, of which the tower 75.8 g |
| Grade | not production quality: a nest of red and white strings inside the part's cavity, colour specks on the black faces, seam blobs on one outer corner, hairs across the letters | "production ready": no cavity nest, no specks, the seam a thin line in an inside corner |

![Top view of a tool-changer plate. Without a tower each tool primed at the dock and its pre-change lift circle, up to 18 mm across, started at the colour detail and swung into the part's cavity; with a 20 mm tower about 20 mm clear on the colour side, every circle and prime happened on the tower. On the CORE One+ INDX in PCTG the tower cost about 28 % more time (6 h 52 min to 8 h 48 min) and 75.8 g of the 132.6 g, 57 %. Original diagram, CC BY 4.0.](../assets/toolchanger-prime-tower.png)

- **Two things changed together.** The same reprint also moved the seam
  enforcer into the inside corner
  ([Seams on Painted Multi-Colour Parts](08-seams-and-surfaces.md#seams-on-painted-multi-colour-parts)).
  The defects that went away fit the tower, but the two are not separated.
- **Tiny visits are mostly purge.** At 1.2 mm paint depth a red visit printed
  a median 0.47 mm of filament into the part, against 1.00 mm at 5 mm depth,
  and each visit was still a full park, pick, clean and purge. With the tower,
  about 98 % of the red filament went into the tower.
- **Where the tower stood.** About 20 mm behind the lettering face, on the
  colour side, so no colour tool crossed the part; width 20 mm, brim 4 mm,
  cone 15°. The pre-change lift on this printer is a circle up to about 18 mm
  across, so the tower must be clear of it
  ([Audit the Whole Tool Lifecycle](20-profile-integrity-and-experimental-resets.md#audit-the-whole-tool-lifecycle)).
  In tower mode the INDX template skips the station purge and primes on the
  tower.
- **Settings that did nothing on this machine.** Flushing volumes: after a slot
  change recomputed the flush table, 0 of 491,136 executable G-code lines
  changed, because each tool has its own nozzle. Ooze prevention and standby
  temperature: parked INDX tools are unheated.
- **A single-tool retraction tower did not predict it.** The same PCTG showed
  no strings at 0–2 mm on the [retraction tower](06-cooling-and-retraction.md#retraction-test),
  while a multi-colour band test was covered in strands.
- **The vendor advice did not fit this part.** Prusa's guidance prefers
  station priming for the INDX and warns that a tower would be unstable with its
  small purges; Bondtech calls a tower recommended but not required. The run
  ranked the tower last; it became the fix, and every later production part
  of this kind finished with it.

**Inference.** Medium–high confidence: with a station purge near the part,
many tiny colour visits drag strings across it, and a tower moves every prime
and pre-change move off the part. The mechanism applies to tool changers with
a nozzle per tool, not to single-nozzle systems that cut and swap filament. The
numbers are one printer, one material and one part.

**What to check on a tool changer:**

1. Read the change template: where it purges, and whether it has a tower mode.
2. Count tool changes and the filament per colour visit in the G-code. Many
   visits of well under a millimetre of filament are the warning sign.
3. Check whether parked tools are heated before tuning ooze prevention or
   standby temperatures, and whether flushing volumes change the G-code at all.
4. Test on a band of the real part rather than the whole job
   ([BAND01](24-benchy-inspection-and-measurement.md#band01-production-part-band-ab)):
   sink the part into the bed and add a negative box above the band. The Cut
   tool can drop multi-material paint unless **Preferences > Experimental >
   Keep painted feature after mesh change** is on.
5. If the station purge leaves strings or specks, try a tower on the colour
   side, clear of the pre-change lift, as one change, and budget for its time
   and filament.

## Filament for Features

| This group | |
| --- | --- |
| **What it controls** | Assigns filament slots to outer walls, inner walls, sparse infill, internal solids, top surfaces, bottom surfaces, and the tower. |
| **Change it when** | Different materials or colors intentionally serve different visual or structural roles. |
| **Aim for** | Each feature uses the intended compatible material, with tool changes and purge volume that are justified by the design. |

Do not assume that a stronger filament automatically produces a stronger mixed
part. The interface between materials may govern failure.

## Ooze Prevention

| This group | |
| --- | --- |
| **What it controls** | Manages idle-tool temperature and preheating before the next use. |
| **Change it when** | An inactive nozzle drools, contaminates the model, or returns too cold and under-extrudes. |
| **Aim for** | The idle tool stays cool enough to resist ooze and reheats early enough to extrude correctly at its next path. |

| Control | What it does |
| --- | --- |
| Enable | Turns the strategy on. |
| Standby temperature delta | Lowers the idle target. |
| Preheat time and steps | Shape the return to printing temperature. |

Avoid temperature changes outside the material's safe processing range.

These controls assume an idle tool that stays hot. Check that first: parked
CORE One+ INDX tools are unheated, so the controls do nothing there
([Tool Changers with a Nozzle per Tool](#tool-changers-with-a-nozzle-per-tool)).

## Flush Options

| This group | |
| --- | --- |
| **What it controls** | Diverts otherwise wasted purge material into internal features or designated objects. |
| **Change it when** | Color purity and material compatibility allow purge to become part of the print. |
| **Aim for** | Reduced waste with no visible contamination, weak interface, or incorrect support behavior. |

- Flush into infill hides compatible purge inside sparse structure.
- Flush into objects uses specifically designated purge objects.
- Flush into support uses disposable support, provided the material remains
  suitable for support and interface roles.

## Advanced Multimaterial

| This group | |
| --- | --- |
| **What it controls** | Creates interlocking geometry between material regions and controls segmented-interface behavior. |
| **Change it when** | Adjacent materials need more mechanical keying than a flat boundary provides. |
| **Aim for** | A larger, mechanically interlocked interface that does not break through visible surfaces or overwhelm small geometry. |

| Control | What it does |
| --- | --- |
| Interlocking beam | Enables the strategy. |
| Interface shells | Add boundary structure. |
| Segmented-region width and depth | Set where segmentation applies. |
| Beam width, orientation, layer count, depth, and boundary avoidance | Define the mechanical key. |

Use test coupons. Chemical compatibility and temperature remain decisive even
when geometry is interlocked.

The segmented-region width also shapes the walls around a painted region: the
body colour's outer wall steps in behind each colour patch, by that width,
through sharp corners, and comes back out. On the INDX lettering parts, faint
streaks beside the letters faded within 10–20 mm of each patch. The run's
leading explanation was the stop-and-go of that detour; pinning the fan did
not remove them, and a slower outer wall finished but was never graded. Treat
it as an open question, not a result.

Continue with the [Others tab](17-others-tab.md).
