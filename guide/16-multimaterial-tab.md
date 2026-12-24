# Multimaterial Tab

> **At a glance**
> - **Decide:** prime tower, purge and tool-change settings; on a tool
>   changer, tower or no tower
> - **Test:** a short multi-material part, or a band of the real part,
>   checked in the G-code
> - **Keep:** clean, repeatable changes with the smallest stable tower

All groups in this chapter are **Shared 2.4.2**, with these exceptions (see
[Difference Labels](11-orca-tinmanx1-settings-reference.md#difference-labels)).
The Prime tower's **De-retraction spread ratio** is a **Tinman addition
(PrusaSlicer port)** from Preview 8. **Arrange the prime tower too** and
**Widths made for nozzle** are **Tinman additions** in builds after Preview 9.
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

**On older builds, viewing a G-code file resets the flush multiplier.** In
Tinman Preview 8 and older, opening a `.gcode` file in the viewer sets the
flushing-volume multiplier to 1, and it stays 1 through new projects, preset
changes and restarts. Every later multi-material slice then purges a different
amount. Fixed in Preview 9 (PR 135) and OrcaSlicer 2.5.3. The fix does not put
back a value that was already lost: open **Flushing volumes** once and check
the multiplier before the next multi-material plate.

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
Bambu Lab printers, Tinman's Qidi profiles, and any printer profile with **Wipe
tower type** set to Type 1), each change purges the filament's own prime volume: 45 mm³ by default for a filament change and 60 mm³
for a hotend change. The process **Prime volume** above is only a fallback
there, so changing it does nothing. Since Preview 9 (PR 134) the filament's
value is on its **Multimaterial** page; older builds do not show it.

*Observed (Snapmaker U1 set to a Type 1 tower, 3D-Fuel PCTG, a 235 × 231 mm
painted sign on a 270 mm bed, 2026-12-18):* there was hardly room for a tower. Cutting the process prime
volume from 50 to 30 mm³ and the flush multiplier from 0.3 to 0 left the
tower's area on each layer unchanged, about 1,440 mm². The filament's 45 mm³
set it, and the flush multiplier only counts where one nozzle changes colour.
To shrink a Type 1 tower, lower the *filament's* prime volume, one step at a
time, and check the first lines after each change.

### Where the Tower Stands

A tower's position is saved in the project, not in a preset, and every tool
change crosses the plate to reach it. Decide the place on purpose.

- **Put it next to the difficult feature.** On a six- and seven-colour PCTG
  figure job (CORE One+ INDX, 2026-12-21/22), the first print was rejected for
  slits and loose strands in the faces. The cause of the slits is not known: the
  toolpaths were continuous there. In a second slice the tower stood directly in
  front of the faces, and travels over the figures' heads fell from 26–38 mm to
  3–4 mm at the same print time. That version has not been graded.
- **Check that it is not on a part.** Slice, then look for **G-code paths
  conflict** in the notifications. Before the fix below, one U1 slice drew the
  tower across a sign and showed only that notification, which the assistant's
  slice report left out.
- **Keep the brim and the wipe on the bed.** After a tower visit the nozzle
  wipes on past the last line. On any plate but the first, Tinman through
  Preview 9, and OrcaSlicer 2.5.x, send a Type 1 tower's wipe toward plate 1
  instead of along the tower. A U1 job on plate 2, with its tower's brim 1 mm
  from the edge, stopped on layer 1 with "Move out of range" (2026-12-23). Slicing
  gave no warning, because the bed check looks at printed lines and this was a
  retracting wipe. Later Tinman builds fix it (PR 173). Until yours has the fix,
  slice on plate 1, or keep the tower's brim clear of every edge by more than
  the filament's wipe distance (2 mm there; the resend kept about 5 mm).

| Tinman after Preview 9 | What it does |
| --- | --- |
| **Arrange the prime tower too** (tick box in the Arrange options; off by default, PR 161) | Arrange places the parts first, then moves each plate's tower to the free spot nearest them. If there is no room it stays where it was and a notice says so. It chooses the *nearest* spot, not the side with the detail, so check the side yourself. |
| Tower brim spacing (PR 161) | Arrange kept parts three brim widths from a tower; now one. |
| Conflicts in the assistant's slice report (PR 162) | A path conflict, such as a tower over a part, is reported as a critical warning with its height. |

**Before a long multi-tool job, check that every tool has filament.** A colour
and type set for a tool on the printer's screen do not prove that filament is
loaded. A U1 printed without its black parts because head 4 was empty: the
printer listed a filament for that head, its motion sensor read true, and no
runout was raised (2026-12-23). Look at the feeder, or watch each tool draw its
first tower lines before you leave. Tinman builds after Preview 9 (PR 175) also
read the U1's feeders and warn in the upload dialog when a chosen head's feeder
is empty. The warning doesn't stop the print, because a spool can bypass the
feeder.

### Mixed Nozzle Sizes

**When and why.** A tool changer can carry nozzles of different sizes: a
0.25 mm nozzle for lettering beside 0.4 mm nozzles for the body, or a 0.8 mm
nozzle for infill behind 0.4 mm walls. The physics sets the rule: a nozzle
prints well only at line widths near its own diameter (roughly 1 to 1.2 times),
and only at layer heights it can press flat. A 0.45 mm line is sound from a
0.4 mm nozzle, too thin for a 0.8 mm one and far too wide for a 0.25 mm one.

Through Preview 9, Tinman gave every tool the same millimetre width. Builds
after Preview 9 (PRs 169 and 171) fit each line to the nozzle that prints it.

![Three tools, one set of widths. Widths written in millimetres for a 0.4 mm nozzle give 0.45 mm lines from every tool: right for the 0.4, too wide for the 0.25 and too thin for the 0.8. With Widths made for nozzle set to 0.4 mm, each width scales with the nozzle: 0.28, 0.45 and 0.90 mm. Original diagram, CC BY 4.0.](../assets/mixed-nozzle-widths.png)

**Set it up.**

1. Set each tool's real nozzle size in **Printer settings > Extruder N**. Only
   the U1 also has nozzle boxes in the sidebar.
2. In **Quality > Line width**, set **Widths made for nozzle**
   (`line_width_nozzle_diameter`) to the nozzle your process was written for,
   usually 0.4. It appears only when the nozzles differ. The stock U1, CORE One
   INDX and XL 5T processes already set it; your own process keeps 0 (off) until
   you do. Widths written in percent follow the nozzle without it.
3. Give each nozzle size its own tuned filament profile. Maximum volumetric
   speed and pressure advance belong to a nozzle, so a value tuned on a 0.4 mm
   nozzle does not carry over to a 0.25 or 0.8 mm one
   ([Volumetric Flow](03-volumetric-flow.md),
   [Pressure Advance](04-pressure-advance.md)).
4. Choose one layer height that suits *every* nozzle. All tools print the same
   layers; there is no height per nozzle.
5. Set the support filament for each object, because support lines can fit only
   one nozzle. At **Default** they go to the filament of the object's outer
   walls.

**Check before printing.** Slice, then read the preview and the G-code:

| Check | Pass |
| --- | --- |
| Line width for each tool (colour the preview by line width) | about 1 to 1.2 × that tool's nozzle |
| Layer-height warning | none. It names the nozzle and its range |
| Nozzle check in the start code, on printers that have one | each tool's own size |
| Purge lines on the tower | a nozzle smaller than the setting purges no faster than its filament's MVS |
| Flush into infill or objects | off. Tinman skips it when nozzles differ, and says so |

**Pass or fail on the part.** Print one small part that uses every nozzle. It
passes when each nozzle's walls are closed and even, tops are closed, the tower
stands solid to the end, and the border between two nozzles' regions shows no
gap or ridge a fingernail can catch.

**Limits.** All of this is checked in sliced G-code only. One mixed job, 0.25
and 0.4 mm nozzles on a CORE One+ INDX, was printing when this was written
(2026-12-23), and its grade will be added. Layers moved to another tool with a
manual change on the layer slider keep the first tool's widths. A slot that mixes
colours across two nozzle sizes is sized for the first one.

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
