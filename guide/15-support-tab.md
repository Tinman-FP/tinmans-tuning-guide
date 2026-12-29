# Support Tab

> **At a glance**
> - **Decide:** support type, gaps and interface for a validation part; where
>   support must not go
> - **Test:** the real part, after the filament is tuned (tuning prints have no
>   supports); the [support-in-cavity audit](#sup01-support-in-cavity-audit)
>   before sending a functional part
> - **Keep:** supports that come off cleanly, stay out of functional holes and
>   pockets, and leave an acceptable underside

Ordinary support, raft, interface, advanced, and tree groups are **Shared
2.4.2**. The Wave groups are **TinmanX1 additions** and **experimental**.
Support tuning is a compromise among underside quality, removability, print
time, material, and the risk of a failed unsupported feature.

OrcaSlicer 2.5, and so current Tinman, changes support-interface generation.
Revalidate counts, materials, and removal quality after upgrading; see
[changed toolpaths](21-slicer-upgrades-and-calibration-changes.md#revalidate-toolpaths-not-only-entered-values).

Supports are tuned on validation parts, not on calibration coupons, which are
printed without supports. Since Tinman Preview 7, every Calibration-menu test
and every **Tuning Guide tests** entry sets support off on its own objects,
whatever the process says. VAL01 is a validation part but is also printed
without supports, because its bridges are under test
([VAL01](09-validation.md#when-and-why-to-run-it)).

Every value in this chapter is a range you choose, not a preset you must
accept: the Z gaps, interface spacing and interface
layers can be set to any value the part needs. A PET-CF run's progression from
hard-to-remove supports to clean undersides is in
[Worked Examples](26-worked-examples.md#qidi-plus4-elegoo-pet-cf).

## Support

| This group | |
| --- | --- |
| **What it controls** | Decides whether support is generated, where it is allowed, and which broad geometry style it uses. |
| **Change it when** | A feature cannot be bridged or overhung reliably in its current orientation. |
| **Aim for** | The least support that makes the model succeed, with stable columns and reachable removal paths. |

| Control | What it does |
| --- | --- |
| `Enable support` | Turns generation on; automatic and manual support types decide whether angle rules or painted/enforced regions drive placement. |
| `Style` | Chooses normal grid/snug or tree-family behavior. |
| `Threshold angle`, `threshold overlap` | Control how unsupported a region may be before support appears. |
| `Initial layer density`, `initial layer expansion` | Stabilize the support's own footprint. |
| `On build plate only` | Prevents support from starting on the model. |
| `Critical regions only` | Limits support to regions judged most likely to fail. |
| `Ignore small overhangs` | Suppresses tiny, often self-supporting islands. |

Orient the part before increasing support. A better orientation can improve
strength and remove more support than any density adjustment.

With support off, Tinman warns when an object has floating regions. Since
Preview 7 the warning names the first one: its layer, height and X/Y position.
Its **Show in Preview** link opens Preview at that layer (layers count from 1,
raft layers included). Look at it and decide whether it matters before you
turn support on for the whole part.

Support painting can be limited to a height band. Since Tinman Preview 8,
support painting has the **Height Range** tool (key **H**), which paints from
the height under the cursor up to a set height of 0.1–8 mm; with **On
highlighted overhangs only**, it enforces support only on the overhangs inside
that band. The brush now goes down to 0.1 mm.

## Raft

| This group | |
| --- | --- |
| **What it controls** | Creates sacrificial layers under the entire supported footprint. |
| **Change it when** | The part or support needs a stable, planar base that a brim cannot provide, or the machine/material combination makes first-layer recovery more important than bottom finish. |
| **Aim for** | A secure print that separates from the raft without tearing the part or leaving a badly distorted bottom. |

| Control | What it does |
| --- | --- |
| `Raft layers` | Controls raft thickness and rigidity. |
| `Raft contact distance` | Controls release versus underside support. Smaller is tighter and cleaner underneath but harder to remove. |

## Support Filament

| This group | |
| --- | --- |
| **What it controls** | Assigns material slots to support base and interface roles. |
| **Change it when** | A multi-material system can use a soluble, breakaway, or non-bonding interface material. |
| **Aim for** | Reliable tool changes and an interface that supports the model yet releases or dissolves as intended. |

| Control | What it does |
| --- | --- |
| `Support filament` | Selects the base material. |
| `Support interface filament` | Selects the contact material. |
| `Avoid interface filament for base` | Preserves expensive or slow interface material for contact layers only. |

Validate material compatibility; some pairs bond too strongly, too weakly, or
at incompatible temperatures.

**Default is not the part's filament.** A support filament of **Default** means
whichever tool happens to be active, not the filament of the part above it. On
a CORE One+ INDX (0.4 mm HF nozzles, PCTG, 2026-11-23), support under a painted
multi-colour part printed in the red and white of the lettering until the slot
was set explicitly. On multi-material parts, set both support slots by number.

**A support filament can switch off shrinkage compensation.** If the support
filament's shrinkage value differs from the part's, Tinman turns shrinkage
compensation off for the whole print and shows a notice; PCTG parts on a CORE
One+ INDX printed about 0.4 % small that way (2026-11-21 to 11-22). Since
Tinman Preview 7 (PR 76) the support filament counts only when support can
actually print. See
[Where the Settings Live in Tinman](07-dimensional-accuracy.md#where-the-settings-live-in-tinman).

## Support Ironing

| This group | |
| --- | --- |
| **What it controls** | Smooths the top of support before the model is printed on it. |
| **Change it when** | Support-interface texture transfers to a broad underside and ordinary interface spacing cannot provide a consistent platform. |
| **Aim for** | A flatter support roof without fusing the interface to the model. |

| Control | What it does |
| --- | --- |
| Enable, pattern, flow, and spacing | Work like ordinary ironing but apply to support. Heat buildup and excessive flow can make removal worse. |

## Wave Overhangs

**Difference:** **TinmanX1 addition, experimental.** OrcaSlicer 2.4.2 does not
have Wave Overhangs.

| This group | |
| --- | --- |
| **What it controls** | Replaces selected unsupported regions with wave-shaped paths intended to grow outward from supported material. |
| **Change it when** | Conventional supports are undesirable and the feature is a candidate for carefully previewed supportless construction. |
| **Aim for** | Connected wave paths that remain anchored and leave only small residual regions for ordinary support. |

| Control | What it does |
| --- | --- |
| `Use wave overhangs` | Enables the generator. |
| `Use wave overhangs instead of bridges` | Extends it to spans that would otherwise use straight bridge roads. |
| `Support remaining areas` | Keeps ordinary support under regions the wave planner cannot cover. |

Always inspect the preview. Leave ordinary support available until the wave
coverage has been validated for the exact part and material.

## Wave Detection

| This group | |
| --- | --- |
| **What it controls** | Decides which overhang regions qualify and how aggressively the planner grows them. |
| **Change it when** | Waves appear on easy geometry, fail to reach a useful region, or consume excessive computation and path complexity. |
| **Aim for** | Only genuinely difficult, sufficiently large regions are selected and solved in a reasonable number of iterations. |

| Control | What it does |
| --- | --- |
| Minimum angle and length | Reject easy or tiny candidates. |
| Maximum iterations | Caps planning work and outward growth. |

## Wave Pattern

| This group | |
| --- | --- |
| **What it controls** | Shapes and spaces the generated wave roads and determines how they meet ordinary perimeters. |
| **Change it when** | Previewed waves lack support, leave gaps, overfill edges, or start in poor locations. |
| **Aim for** | Continuous, evenly supported roads with a controlled joint to the real model boundary. |

- Pattern selects monotonic, zigzag, or smart path ordering.
- Seam mode chooses alternating, aligned, or deterministic random starts.
- Perimeter count retains ordinary walls at the edge.
- Line spacing and spacing mode control wave density and progression.
- Perimeter overlap controls attachment to normal walls.
- Minimum width and minimum new area suppress fragments.
- Flow per path length controls deposited wave volume directly.

## Wave Fringe Reinforcement

| This group | |
| --- | --- |
| **What it controls** | Limits small reinforcing wave regions near the boundary between real geometry and generated cover. |
| **Change it when** | Fringes either fail to support an edge or spread excessive material beyond the useful contact area. |
| **Aim for** | Enough local reinforcement to anchor the fringe, with no large artificial shelf. |

The cover-to-real ratio, maximum cover area, and contact-over-cap compensation
are interacting safety bounds. Change one at a time and inspect the path area,
not just the numeric value.

## Wave Corner Reinforcement

| This group | |
| --- | --- |
| **What it controls** | Increases support near corners where uniform wave spacing can leave a weak or abrupt transition. |
| **Change it when** | Preview or test prints show corner droop, separation, or a visible density step. |
| **Aim for** | A gradual, locally denser corner region without a blob. |

| Control | What it does |
| --- | --- |
| Enable | Turns on corner tapering. |
| Corner spacing, taper distance, and angle threshold | Set its density, reach, and eligibility. |

## Wave Motion

| This group | |
| --- | --- |
| **What it controls** | Assigns extrusion, perimeter, travel, and end-retraction behavior to wave paths. |
| **Change it when** | Geometry is correct in preview but physical waves detach, vibrate, ooze, or mark their endpoints. |
| **Aim for** | Calm deposition that keeps each wave attached while moving cleanly between regions. |

- Wave print, perimeter, and travel speeds separate the motion roles.
- End retraction controls pressure at the finish of a wave route.

## Wave Cooling

| This group | |
| --- | --- |
| **What it controls** | Applies wave-specific fans, nozzle temperature, and minimum timing. |
| **Change it when** | Waves remain soft and curl, or cool so aggressively that they do not bond. |
| **Aim for** | Each path is firm enough to support the next while still bonding to its anchor. |

| Control | What it does |
| --- | --- |
| Part and auxiliary fan | Targets control airflow. |
| Nozzle temperature | Controls bonding and sag. |
| Minimum wave and layer times | Prevent a rapid return to soft material. |

## Wave Floor Layers

| This group | |
| --- | --- |
| **What it controls** | Builds stabilizing layers under the final wave-supported surface. |
| **Change it when** | The top of the generated support needs a more uniform platform or gradual speed/cooling transition. |
| **Aim for** | A stable floor that supports the model without becoming a fused mass. |

| Control | What it does |
| --- | --- |
| Floor layer count | Sets depth. |
| Hilbert | Use, layer count, and density change floor topology. |
| Floor print/perimeter speed, speed ramp, and fan | Targets control the thermal transition into the model. |

## Wave Debug

| This group | |
| --- | --- |
| **What it controls** | Emits diagnostic G-code information for development and path audit. |
| **Change it when** | Reproducing or reporting a planner problem, not as routine print tuning. |
| **Aim for** | Enough trace evidence to explain a generated path without changing production geometry unintentionally. |

## Advanced Support

| This group | |
| --- | --- |
| **What it controls** | Controls the air gaps, patterns, interfaces, clearance, and layer planning that determine support quality and release. |
| **Change it when** | The broad support style is correct but the underside, removal, clearance, or support stability is not. |
| **Aim for** | A continuous interface close enough to support the model, far enough to release, and clear of visible sidewalls. |

- Top and bottom Z distances control vertical separation.
- Support wall loops and base pattern/spacing control base stiffness.
- Pattern angle rotates the support structure.
- Top and bottom interface layers, pattern, and spacing control the contact roof
  and floor.
- Support expansion grows or shrinks normal support laterally.
- Object XY distance protects sidewalls; first-layer gap protects the model's
  first-layer region.
- `Do not support bridges` trusts bridge paths instead of placing support below.
- `Maximum bridge length` limits that trust.
- `Independent support layer height` lets support use its own vertical schedule.

Tune Z distance in layer-height-aware increments. A distance that is not
representable by the layer plan may not behave as the decimal suggests.

**Zero top Z distance (soluble or zero-gap interfaces).** With a gap, the first
object layer above support is printed as a bridge. With no gap it is printed
as an ordinary layer, straight onto the interface, at full speed. Since Tinman
Preview 8, two Advanced settings can slow that one layer: **Speed > Other
layers speed > Over support interface** (mm/s) and **Speed > Acceleration >
Over support interface** (mm/s²). They cap the walls, infill and gap fill
printed directly on the support, only ever lower a value, and are greyed out
unless the top Z distance is 0. Both default to 0, off. They come from
PrusaSlicer 3.0 and have not been printed in a field run; test one at a time
on the part whose underside needs it. With the related **Over bridges** cap,
slices showed the rest of a capped layer printing faster, because the slower
part left minimum-layer-time slowdown less to make up; check the speeds of
that layer in Preview.

## Tree Supports

| This group | |
| --- | --- |
| **What it controls** | Controls branch tips, spacing, density, diameter, angle, and roots for tree-style support. |
| **Change it when** | Support must reach isolated overhangs while avoiding much of the model surface. |
| **Aim for** | Branches that are stiff enough to survive motion, narrow enough to remove, and able to reach the target without collision. |

- Tip diameter controls contact size.
- Branch distance and top rate control how densely tips merge.
- Branch diameter and diameter angle control trunk growth toward the bed.
- Branch angle and preferred slow angle control reach versus stability.
- Organic variants apply to the organic style.
- Auto brim and brim width stabilize the roots.

**Organic trunks under low overhangs (Tinman Preview 8).** A trunk's base
radius is now limited to half the height of its highest tip, so short trunks
under low, shallow overhangs stay narrow instead of flaring and merging. In
slices, one tilted test cube went from two floating support islands to none,
and print time rose by 4–6 % on a slanted slab. There is no setting; taller trees,
the other tree styles and normal supports slice as before. Recheck organic
support results from older builds on low overhangs.

**Tree support needs room at the bed.** A tree's first layer spreads beyond
the part's outline: by the branch radius, the XY distance and the tree brim or
first-layer expansion. On a CORE One L+ plate of PPS-CF parts (2026-12-06),
bases reached 12.8–16.7 mm past their outlines and met across 23.7 mm gaps;
slicing stopped with "Conflicts of G-code paths … layer 0". Treat that message
as blocking. Since Tinman Preview 7 (PR 95), auto spacing (Spacing 0) in
Arrange reserves each part's own tree reach on plates with tree support. A set
Spacing is used as typed, so it must exceed the brim width plus that reach.
Where Tree Hybrid's expanded first layer runs off the bed, the slice is
refused; OrcaSlicer 2.5.2 and Tinman builds after Preview 9 trim it to the bed
instead.

## Keeping Support Out of Holes and Pockets

Automatic support goes wherever an overhang needs it, including inside bores,
bearing seats, pockets and air passages. There it is hard to reach, and
cutting it out can break a stiff part. A **support blocker** is a modifier
volume that removes support from the overhangs it covers. In OrcaSlicer 2.5.1,
and so in Tinman, it acts on the support's *targets*, not on its route:

- The blocker removes the overhangs inside it from what support must reach.
  Branches routed to other overhangs can still pass through it; tree routing
  avoids only the part.
- So cover the overhang that the unwanted column feeds, not the hole the column
  passes through. Overlap that overhang's first solid layer: on one duct with
  enclosed passages, a blocker that exactly filled the passage left the support
  under its ceiling, and the blocker had to grow about 1.2 mm upward, plus
  about 0.4 mm sideways under 0.2–0.4 mm ceilings.
- Blockers are not settings: a comparison of every config key between two jobs
  does not show them. Check the support itself, in Preview or in the G-code.
- Before Tinman Preview 7 (PR 99), adding a blocker or any other part to a
  sunk object dropped it back onto the bed without a message. On older builds,
  check the object's Z after adding one.
- A `SupportBlocker` volume in a PrusaSlicer-format 3MF works, but with
  `modifier=1` in its metadata it silently becomes a settings modifier and
  blocks nothing (2026-12-10).

![Sections through two parts with tree support. A blocker over a hole did not stop the column that ran through it to an arch above; a blocker over the arch it fed did. In an enclosed passage, a blocker that exactly filled the air left support under the ceiling, because the overhang is the first solid layer above the air; grown about 1.2 mm up (and 0.4 mm sideways under 0.2–0.4 mm ceilings) it cut support in the passages from 46,301 to 2,150 G-code points. Original diagram, CC BY 4.0.](../assets/support-blocker-cavity.png)

### SUP01: Support-in-Cavity Audit

**When and why.** Run it before sending any functional part that prints with
support on and has holes, pockets, bearing seats, keyways or passages that must
stay clear, and again after adding a blocker or re-orienting. It is a
production check, not a tuning test. It came from a run of PPS-CF machine parts
on a CORE One L+ (2026-12-01 to 12-10). On a printer base part, a support
column ran from the bed through a motor hole into a coaxial bearing seat;
cutting its trunk with side cutters wedged the part apart and snapped a bridge
at its two Ø10 mm posts. On a later plate, tree support grew up through a motor
hole into a bearing pocket, and a blocker over the hole did not remove it. The
run's comparison of all 920 config keys with the previous job could not show
blockers at all.

**The model and settings.** The real part, sliced exactly as it will be sent.
Nothing is printed for the audit; nothing changes between the audit and the
send.

**Procedure.**

1. List the functional cavities from the drawing or model, with the height
   range of each.
2. Slice. In Preview, show only the support and support-interface features
   (check the legend; since Preview 8 it remembers what was hidden), and step
   through each cavity's height range, looking along the cavity's axis and from
   below.
3. Or count it from the G-code: support extrusion whose path falls inside a
   cavity's outline, layer by layer. The CORE One L+ run counted support
   points this way.
4. Where support appears, add or extend a blocker over the overhang that
   support is feeding (see above), re-slice and repeat from step 2.
5. Before sending, confirm the object's Z position has not changed, and note
   the blockers in the job record: they appear nowhere in the settings.

**Pass marks.**

| # | Check | Pass if |
| --- | --- | --- |
| A | Cavities clear | no support or support-interface extrusion inside any listed cavity, at any layer |
| B | Part unmoved | the object's Z position and orientation are the same as before the blockers were added |

A is a functional rule (support inside a bearing seat must be cut out), not a
measured tolerance. Support outside the listed cavities is judged by this
chapter's usual aims.

**If it fails.**

- Support still in a cavity after a blocker: the blocker covers the route, not
  the target. Move it onto the overhang above, overlapping its first solid
  layer.
- Many cavities, many blockers: re-orient. Re-orienting plus 16 blockers cut
  one plate's support from 51 to 29 g (2026-12-06).
- A cavity that cannot be cleared, on a fragile part: use thin support only
  where needed. The reprint of the printer base part used Organic support,
  critical regions only, 1.5 mm branches that do not thicken, 15 % branch
  density and 2 top interface layers at 0.5 mm spacing: 1.14 cm³ of support
  and an empty bearing seat; its removal result was not yet reported on
  2026-12-12. Cut each branch flush at the part; do not twist or lever.

**Evidence and limits.** One printer (CORE One L+, 0.4 mm hardened nozzle),
one material (Polymaker Fiberon PPS-CF10), tree support, Tinman builds of
2026-12-01 to 12-10. Support counts on the duct fell from 46,301 points (first
version) to 11,259 and then 2,150 as the blockers were corrected. The blocker
behaviour was traced in the OrcaSlicer 2.5.1 code the run cited, and repeated
across several jobs. Not tried: normal (grid) supports, other materials, other
slicers. The confidence that support in holes is the main cause of removal
breakage on stiff, filled parts is medium.

Continue with the [Multimaterial tab](16-multimaterial-tab.md).
