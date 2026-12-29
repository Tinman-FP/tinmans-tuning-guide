# Quality Tab

> **At a glance**
> - **Decide:** which Quality group (layers, widths, seams, precision, walls, bridges, overhangs) fits the defect
> - **Test:** the "Change it when" row of each group; for bridge settings, the bridge A/B coupons (BAB01) in chapter 06
> - **Keep:** defaults unless a print shows the matching symptom

**Version note:** every group below is **Shared 2.4.2**. Source comparison found
no TinmanX1-only Quality controls in the stated baseline. TinmanX1 adds related
tools elsewhere, especially [Strength Lens, fiber planning, and Wave
Overhangs](18-tinmanx1-fiber-and-strength-tools.md).

OrcaSlicer 2.5, and so current Tinman, adds precise seam placement and changes
wall generation; see [what the 2.5.1 base changed](21-slicer-upgrades-and-calibration-changes.md#what-the-251-base-changed-for-tuners).
The historical shared-control label does not imply identical new toolpaths.

Tinman Preview 8 added no Quality-tab controls. Its bridge control,
**Over bridges**, is on the [Speed tab](14-speed-tab.md#overhang-speed), and
its overhang-fan and slowdown controls are on the filament **Cooling** page
([Cooling and Retraction](06-cooling-and-retraction.md#graded-overhang-fan)).
Preview 9 corrects low bridge flow. Builds after Preview 9 add **Widths made for
nozzle** in the Line width group
([Mixed Nozzle Sizes](16-multimaterial-tab.md#mixed-nozzle-sizes)) and let
X-Y compensation work on colour-painted objects. OrcaSlicer 2.5.2 and 2.5.3 also
changed **Resolution** and **Only one wall**; neither change is in Tinman yet.
Each is noted in its group below.

The Quality tab controls how the slicer turns model geometry into printable
roads. It can improve a surface only when the defect matches the kind of path
this tab changes. Do not use it to disguise wet filament, a loose machine, a
clog, or a melt-flow limit.

## Layer Height

| This group | |
| --- | --- |
| **What it controls** | Sets the vertical thickness of normal and first layers. It changes detail, staircase visibility, print time, and the amount of plastic demanded by each road. |
| **Change it when** | Curves look stepped, tiny Z details disappear, the first layer needs a different thickness, or the chosen height is poorly matched to the nozzle. |
| **Aim for** | The coarsest layer height that preserves the required geometry, with a first layer that adheres without excessive squish. |

| Control | What it does |
| --- | --- |
| `Layer height` | Controls ordinary layers. |
| `Initial layer height` | Trades first-layer detail for tolerance of small bed and Z errors. A thicker value is not permission to ignore a bad mesh or incorrect Z offset. |

### Adaptive Layer Height

A fixed layer height is a compromise. On a nearly flat slope, each layer shows
as a step, so thin layers look better. On a vertical wall, thickness hardly
shows, so thick layers only save time. **Adaptive layer height** changes the
layer height along Z to follow the slope of the model.

In Tinman and OrcaSlicer it is a tool, not a profile setting: select an object,
choose **Variable layer height** in the toolbar, set the slider and press
**Adaptive**. Then tick **Keep min** and press **Smooth**. The slider trades
quality (0) for speed (1). The tool stays within
the printer's **Min** and **Max layer height** (**Printer > Extruder >
Layer height limits**), so those two limits have to be right first.

**Set the slider low, and keep the minimum.** Sliced in Tinman with a 0.4 mm
nozzle, 0.20 mm layers in the process and limits of 0.08 and 0.28 mm
(2026-12-22), a shallow dome 24 mm wide and 4 mm high came out like this:

| Setting | Layers in the dome | Layer height near the top | On its 26° slope |
| --- | --- | --- | --- |
| Fixed 0.20 mm | 20 | 0.20 mm | 0.20 mm |
| Slider 0.5, Smooth | 23 | 0.11 mm | 0.19 mm |
| Slider 0.5, Keep min and Smooth | 25 | 0.10 mm | 0.19 mm |
| Slider 0.3, Keep min and Smooth | 31 | 0.08 mm | 0.15 mm |
| Slider 0, Keep min and Smooth | 46 | 0.08 mm | 0.08 mm |

![The same shallow dome sliced twice, seen from above. With a fixed 0.20 mm layer height the rings near the top are wide steps; with adaptive layer height they stay narrow almost to the top.](../assets/adaptive-layer-height-dome.png)

At the middle of the slider, slopes over about 25° print no finer than with the
fixed layer height, so 0.3 is a better start. **Smooth** alone thickens the thin
layers the slope needs; **Keep min** stops that. On vertical walls smoothing
keeps the layers at 0.20 to 0.24 mm rather than the full 0.28 mm.

**Use it for** domes, shallow curves, rounded tops and other gentle slopes.
**Don't use it for** parts with only flat and vertical faces, where it gains
nothing on looks, or to hide a speed-dependent wall texture
([VFA](19-motion-diagnostics.md#use-a-vfa-sweep-for-speed-dependent-texture)).

Three restrictions:

- layers don't line up with flat faces, so a flat top or a ledge can print up to
  half a layer high or low (up to 0.11 mm in the slices above). Use a fixed
  layer height, or a height range, where a height has to be exact;
- organic tree supports don't work with it;
- a prime tower needs every object on the plate to have the same layer
  heights.

Tune the filament first. From 0.08 to 0.28 mm layers, flow at one speed about
triples, so a wrong maximum volumetric speed or a PA that suits
only one flow shows up as uneven walls. If the PA Pattern shows a different
best value at slow and fast flow, run the
[adaptive PA test](04-pressure-advance.md#when-a-fixed-value-is-not-enough)
before this one.

#### Run the Adaptive Layer Height Test

**Calibration > Adaptive layer height** (Tinman builds after Preview 9) has three
steps in one window:

1. **Print the ladder.** A tower of six numbered 6 mm bands, each printed at
   its own layer height, the thinnest at the bottom. The default range is 20 to
   70 % of the nozzle diameter: 0.08, 0.12, 0.16, 0.20, 0.24 and 0.28 mm for a
   0.4 mm nozzle. One side leans out and in at 45°.
2. **Enter the thinnest and thickest good band.** **Save to printer** writes
   them to the printer's layer height limits.
3. **Print the comparison.** Two copies of one part, **F** with the process's
   layer height and **A** with adaptive layer height, at the slider value in the
   window (0.3 to start with) and with **Keep min**. The part has a shallow
   dome, a ledge 12 mm above the bed, an 8 mm hole through its side and square
   corners.

*Without the menu item* (older Tinman, OrcaSlicer): give a plain 36 mm tower
six height ranges with different layer heights, set the printer's limits from
it, then print any part with a shallow dome twice, once with the tool's
**Adaptive**, **Keep min** and **Smooth** and once without.

#### Pass or Fail

| Print | Check | Pass |
| --- | --- | --- |
| Ladder, each band | Walls | closed and even, without gaps, bubbles or scraping |
| Ladder, each band | 45° side | clean, without drooping or curling |
| Ladder, each band | Bond | no gaps or splits between the layers |
| Ladder, result | Limits | at least 0.02 mm apart, with the process's own layer height between them |
| Comparison | Dome | **A** visibly smoother than **F**, under raking light |
| Comparison | Ledge height | 12 mm within 0.15 mm (half a layer from the slicer, plus measuring) |
| Comparison | Walls | no line or colour change where the layer height changes |
| Comparison | Hole and corners | no worse than on **F** |
| Comparison | Print time | **A** no more than 15 % longer than **F**, from the slicer's estimate of each part alone |

If the ladder's thickest band fails, lower the maximum. If **A** takes too long,
move the slider up in steps of 0.1. In Tinman's estimate for one ASA profile
with limits of 0.08 and 0.24 mm, **A** took 11 % longer than 0.20 mm layers and
1 % longer than 0.16 mm layers. If only the comparison's
walls show lines, check PA and maximum volumetric speed before the limits. If the
dome looks the same on both parts, adaptive layer height gains nothing for this
nozzle and process: keep the fixed layer height.

**Limits of this test.** The method and its criteria follow from how the feature
works; no printer run in this guide has completed them yet (December 2026). Treat
the first run on your printer as the evidence, and record the limits, the
process, and photographs of both domes.

## Line Width

| This group | |
| --- | --- |
| **What it controls** | Sets the planned width of roads for each feature. Width changes the number of paths, contact between adjacent roads, detail resolution, flow demand, and wall thickness. |
| **Change it when** | A particular feature is weak, poorly closed, too coarse, or visibly different from the rest of the print after global flow is calibrated. |
| **Aim for** | Widths that the nozzle can deposit consistently, with joined roads and no unnecessary loss of detail. |

| Control | What it does |
| --- | --- |
| `Default line width` | The fallback. |
| `Initial layer line width` | Changes bed contact. |
| `Outer wall line width` | Trades fine geometry against a broader, more forgiving shell road. |
| `Inner wall`, `sparse infill`, `internal solid infill line width` | Govern structural roads. |
| `Top surface line width` | Directly affects top closure and visible line scale. |
| `Support line width`, `bridge line width` | Affect unsupported structures. |
| `Widths made for nozzle` | **Tinman addition**, after Preview 9; shown only when the printer's nozzles differ in size. Says which nozzle the millimetre widths above were written for, so each tool gets widths in proportion to its own nozzle ([Mixed Nozzle Sizes](16-multimaterial-tab.md#mixed-nozzle-sizes)). |

Change width before feature-specific flow when the problem is road geometry.
Change flow when road geometry is sensible but deposited volume is wrong.

## Seam

| This group | |
| --- | --- |
| **What it controls** | Controls where perimeter loops begin and end and how pressure is handed across that transition. |
| **Change it when** | One vertical scar, blobs, pits, hairs, or start/stop defects repeat at the seam while the rest of the wall is sound. |
| **Aim for** | A predictable transition that is either hidden in a chosen location or distributed without creating widespread marks. |

| Control | What it does |
| --- | --- |
| `Seam position` | Chooses the placement strategy: nearest, aligned, rear, or random. Aligned is best for diagnosis. |
| `Staggered inner seams` | Separates inner-wall starts from the visible outer seam. |
| `Seam gap` | Deliberately leaves a small end gap; too much creates a notch and too little can leave a ridge. |
| `Wipe speed`, `wipe on loops`, `wipe before external loop` | Control motion around the stop/start event. |
| Scarf | Controls spread the transition over distance: `scarf joint type`, conditional use, threshold angles, speed, start height, full-loop use, minimum length, steps, inner-wall use, and flow ratio. |

Tune pressure advance and global flow first. A scarf can distribute a bad
transition, but it cannot make an incorrect extrusion system correct.

## Precision

| This group | |
| --- | --- |
| **What it controls** | Changes how closely sliced paths follow geometry and applies targeted dimensional corrections. |
| **Change it when** | Measured errors have a known model: constant contour offset, hole-only error, bottom-layer flare, curve faceting, or lost narrow geometry. |
| **Aim for** | Cooled parts meet the intended dimensions without applying one correction to unrelated errors. |

| Control | What it does |
| --- | --- |
| `Slice gap closing radius` | Closes very small gaps in sliced regions. Excessive values can merge features that should remain separate. |
| `Resolution` | Controls curve simplification; smaller values keep more points but produce larger, busier paths. Default 0.01 mm. Below 0.005 mm, sparse-infill corner smoothing can send a Klipper host more moves than it plans, and the printer pauses mid-infill though the preview shows none ([Motion Diagnostics](19-motion-diagnostics.md#separate-the-failure-families); fixed in OrcaSlicer 2.5.2 and in Tinman after Preview 9). |
| `Arc fitting` | Replaces suitable short segments with arcs when the output and firmware support them. |
| `X-Y contour compensation` | Offsets outside contours. It is for a nearly constant external error, not proportional material shrinkage. On colour-painted objects see the note below. |
| `X-Y hole compensation` | Offsets internal holes separately, all by the same amount per side. |
| `Adaptive hole compensation` | Tinman builds after Preview 9: gives each round upright hole the correction for its size from the filament's **Hole corrections**. On by default; does nothing until the filament has some ([HOLE02](07-dimensional-accuracy.md#hole02-adaptive-hole-compensation)). |
| `Adaptive boss compensation` | The same for round upright bosses, pins and posts, from the filament's **Boss corrections** ([BOSS02](07-dimensional-accuracy.md#boss02-adaptive-boss-compensation)). |
| `Elephant foot compensation` | Pulls the first layer's outline in by the set amount, against bottom flare. **Elephant foot compensation layers** tapers it: layer 1 gets the full value and each layer above less, up to the set count. **Elephant foot layers density** sets the internal solid infill density of those layers. |
| `Precise wall` | Improves wall placement where line-center approximations would bias thickness. |
| `Precise Z height` | Adjusts layer planning to finish closer to the requested height. |
| Polyhole | Controls convert eligible round holes to printer-friendly polygons and define the size threshold and orientation. |

**Compensation on painted and multi-part objects.** Through Preview 9, and in
OrcaSlicer 2.5.x, a colour-painted object on a printer with several filaments
silently used 0 for both X-Y values, with a warning. Tinman builds after
Preview 9 (PR 151) apply them. Only the outside outline and the holes move;
borders between colours or parts stay where they are. A negative hole value now
also works on objects made of several parts, where it used to do nothing. So a
painted part that was sized by eye on an older build can change size: measure it
again.

See [Dimensional Accuracy and Tolerances](07-dimensional-accuracy.md) before
using compensation; for a flare taller than one layer, see
[Bottom layers alone are enlarged](07-dimensional-accuracy.md#bottom-layers-alone-are-enlarged).

Elephant-foot compensation also moves the brim's contact: the brim keeps the
uncompensated outline while layer 1 shrinks, so the real gap is the brim gap
plus the compensation. On a CORE One L+ PMMA run (2026-11-21) a 0.1 mm gap
plus 0.2 mm of compensation meant the brim never touched the hull, and the
Benchy lifted off a brim that stayed down. For calibration objects, set the
compensation to 0 or check layer 1 in the preview with
[BRIM01](17-others-tab.md#brim01-layer-1-brim-contact-check), which also
covers **Brim follows compensated outline**.

## Ironing

| This group | |
| --- | --- |
| **What it controls** | Makes an extra low-flow pass over selected solid top surfaces to press and redistribute plastic. |
| **Change it when** | An already closed, supported top needs a smoother cosmetic finish. Do not use it to repair open channels, pillowing, or sparse support below the roof. |
| **Aim for** | A more uniform sheen and reduced ridge height without edge bulges, drag marks, or heat damage. |

| Control | What it does |
| --- | --- |
| `Ironing type` | Selects which surfaces receive the pass. |
| `Pattern` | Chooses rectilinear or concentric motion. |
| `Flow` | Supplies the small amount of material used to fill valleys. |
| `Spacing` | Sets pass density; tighter spacing increases smoothing and heat. |
| `Inset` | Keeps the tool away from perimeter edges. |
| `Angle`, `fixed angle` | Control direction. |
| `Ironing speed` | On the Speed tab and must be judged with flow and spacing. |

Tune ironing last.

## Z Contouring

| This group | |
| --- | --- |
| **What it controls** | Varies path height within a layer to represent sloped top geometry with less visible stair stepping. |
| **Change it when** | A shallow, upward-facing slope is visibly terraced and ordinary layer-height reduction is too slow or still leaves objectionable steps. |
| **Aim for** | A smoother slope with stable extrusion and no collisions or thin unsupported ridges. |

| Control | What it does |
| --- | --- |
| `Z contouring` | Enables the strategy. |
| `Minimize wall height angle` | Limits where variable-height walls are attempted. |
| `Minimum Z height` | Protects against impractically thin vertical changes. |
| `Do not alternate fill direction` | Keeps the fill direction consistent when alternating it would harm the contoured surface. |

This changes three-dimensional path geometry. Inspect the preview carefully and
validate clearance before production use.

## Wall Generator

| This group | |
| --- | --- |
| **What it controls** | Chooses how the slicer fits wall roads into changing thickness. Classic uses mostly fixed widths; Arachne varies width to fill narrow or tapered areas. |
| **Change it when** | Thin features vanish, wall thickness changes create gaps, or variable-width walls themselves create an uneven visible finish. |
| **Aim for** | Complete walls with stable widths, preserved detail, and no needless width oscillation. |

| Control | What it does |
| --- | --- |
| `Wall generator` | Chooses Classic or Arachne. |
| `Wall transition angle`, `filter deviation`, `transition length` | Decide how readily Arachne changes wall count and width. |
| `Wall distribution count` | Controls how many neighboring walls share a width transition. |
| `Minimum wall width`, `first-layer minimum wall width` | Reject roads too narrow to print reliably. |
| `Minimum feature size`, `minimum wall length` | Suppress tiny fragments. |
| `Maximum wall resolution`, `maximum wall deviation` | Simplify highly detailed wall paths while limiting geometric error. |

For surface finish, start with the generator choice and preview the outer wall.
Classic can look more uniform on simple boxes; Arachne often fills variable
geometry better. Neither corrects a wet filament or unstable extrusion system.

## Walls and Surfaces

| This group | |
| --- | --- |
| **What it controls** | Controls wall order, flow by feature, travel around walls, and special handling of small or top regions. |
| **Change it when** | Walls are dimensionally sound but show order-related marks, small top areas behave differently from broad ones, or one feature needs a small flow correction after global calibration. |
| **Aim for** | A clean outer shell, closed surfaces, minimal travel scars, and feature-specific flow that does not disturb the validated global profile. |

| Control | What it does |
| --- | --- |
| `Wall printing order` | Controls whether outer or inner walls are printed first. Outer-first can protect dimensions; inner-first often gives the visible wall more support. Inner-outer-inner is a deliberate compromise. |
| `Print infill first` | Changes what supports the wall and can make infill marks more visible through a thin shell. On a bridge layer it did not visibly fix loose deck-edge strands in one K2 Plus print ([Walls over a Bridge](06-cooling-and-retraction.md#walls-over-a-bridge)). |
| `Wall loop direction` | Can move seam and overhang behavior relative to machine cooling and geometry. |
| `Print flow ratio` | Top, bottom, first-layer, wall, overhang, sparse-infill, solid-infill, gap-fill, support, and support-interface flow ratios are targeted multipliers. Enable the additional ratios only when evidence identifies a feature-specific error. |
| `Only one wall` | Options reduce walls on the first layer or top surfaces where extra walls would crowd a narrow region. With **Only one wall on top surfaces** and **Top surface expansion** both on, OrcaSlicer 2.5.2 and later remove (Classic) or clip (Arachne) more inner walls under a top surface than Tinman does; compare top surfaces between them only with those two settings and the wall generator held fixed. |
| `Minimum top-surface width` | Decides what is treated as a visible top. |
| `Avoid crossing walls`, `maximum detour` | Trade travel distance for fewer scars across visible shells. |
| `Small-area flow compensation` | Its model reduce overfill caused by very short extrusion segments. Treat the model as an advanced calibration curve, not a cosmetic randomizer. |

This group is often relevant to surface finish, but change path order or the
specific feature before disturbing global flow.

A narrow top can have no top-surface path at all. On a K2 Plus with a 0.6 mm
nozzle and six Classic walls, VAL01's 14 mm-wide fit-coupon top printed
entirely as wall loops, with pinholes where the loops met (PCTG and ABS,
2026-11-29 and 12-09; accepted as a
[written limit](09-validation.md#limits-written-for-other-setups-and-materials)).
A CORE One+ INDX with two Arachne walls passed the same check. Check narrow
tops in the preview before blaming top flow. Whether **Only one wall on top
surfaces** or fewer walls would close them was not tested.

## Bridging

| This group | |
| --- | --- |
| **What it controls** | Controls roads laid across air or sparse internal support. |
| **Change it when** | Unsupported spans sag, separate, curl, or become too dense while ordinary walls print correctly. |
| **Aim for** | Straight, attached bridge lines with acceptable sag and a usable surface above them. |

| Control | What it does |
| --- | --- |
| External and internal `bridge flow` | Change material per bridge road. They are separate: changing the external ratio leaves the internal one. With thick external bridges off, a low enough external ratio delivered a quarter of the request in Tinman Preview 8 and older ([the cliff](06-cooling-and-retraction.md#low-bridge-flow-hits-a-slicer-cliff); fixed in Preview 9). |
| External and internal `bridge density` | Change spacing between roads. |
| `Thick external bridges`, `Thick internal bridges` | Print bridge strands about a nozzle diameter tall instead of one layer tall: stiffer, heavier and hanging below the layer. External is off by default, internal on. On one Qidi Plus4, turning external thick bridges on fixed ABS and turning them off fixed PPS-CF ([Thick Bridges](06-cooling-and-retraction.md#thick-bridges)); test both ways. |
| `Extra bridge layer` | Adds a reinforcing layer above chosen bridges. For craters on a deck it competes with the Speed tab's **Over bridges** (Preview 8); test one at a time. |
| `Filter small internal bridges` | Decides whether short internal spans receive bridge treatment. |
| `Counterbore-hole bridging` | Chooses how flat-bottom holes are closed. |

Bridge speed is on the Speed tab and cooling is in the filament profile. Tune
the three together with separate tests. Three couplings catch people:

- the internal bridges' fan and speed follow the external ones by default, so
  a bridge result also reaches the internal bridges under top surfaces
  ([Internal Bridges Follow the External Ones](06-cooling-and-retraction.md#internal-bridges-follow-the-external-ones));
- every wall loop that crosses a bridge layer prints first, in mid-air, so a
  many-wall process can fail at the deck edges while the bridge infill passes
  ([Walls over a Bridge](06-cooling-and-retraction.md#walls-over-a-bridge));
- a thick strand reads low at the ends of an opening before any sag, so
  measure sag against the ends, not only the design value
  ([Measure Sag Two Ways](06-cooling-and-retraction.md#measure-sag-two-ways)).

To choose between bridge settings in one print, use the
[bridge A/B coupons](06-cooling-and-retraction.md#bab01-bridge-ab-coupons).

## Overhangs

| This group | |
| --- | --- |
| **What it controls** | Changes wall generation for partially unsupported edges. |
| **Change it when** | Steep walls curl, droop, lose their edge, or need geometry adaptation before ordinary support is added. |
| **Aim for** | Attached overhang roads and a stable edge without needless geometry distortion. |

| Control | What it does |
| --- | --- |
| `Detect overhang wall` | Allows feature-specific speed and flow behavior. |
| `Make overhang printable` | Modifies difficult geometry; angle and hole-size limits determine where that modification is allowed. |
| `Extra perimeters on overhangs` | Creates more local support. |
| `Reverse on even`, `reverse internal only` | The reversal threshold change direction between layers to balance one-sided deposition effects. |

Overhang speed belongs to the Speed tab, while fan and layer-time controls
belong to the filament profile. Since Preview 8 that includes the
[Graded overhang fan](06-cooling-and-retraction.md#graded-overhang-fan), which
raises the fan by how much of each line overhangs (off by default, not yet
printed). TinmanX1's experimental Wave Overhang system is
documented separately because it generates a different supportless path family.

Continue with the [Strength tab](13-strength-tab.md).
