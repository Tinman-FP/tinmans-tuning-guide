# Others Tab

> **At a glance**
> - **Decide:** skirt, brim, special modes and output options
> - **Test:** the part that needs them; for a brim, the
>   [layer-1 brim check](#brim01-layer-1-brim-contact-check) in Preview
> - **Keep:** only what the part needs

The groups below are **Shared 2.4.2**. They collect adhesion aids, special
slicing modes, texture, output controls, scripts, and notes. Several can change
machine behavior far beyond appearance, so preview and validate them carefully.

## Skirt

| This group | |
| --- | --- |
| **What it controls** | Prints one or more lines around the part without attaching them to it. |
| **Change it when** | The nozzle needs priming, first-layer behavior needs a visual check, or a simple draft shield is useful. |
| **Aim for** | Stable extrusion before the part starts, with no wasted height or collision risk. |

| Control | What it does |
| --- | --- |
| Loops and minimum extrusion length | Control priming quantity. |
| Type | Chooses combined or per-object skirts. |
| Distance and start angle | Place the path. |
| Speed and height | Control deposition and vertical extent. |
| Draft shield and single-loop-after-first-layer | Turn the skirt into a thermal barrier. |

## Brim

| This group | |
| --- | --- |
| **What it controls** | Attaches sacrificial first-layer roads to the part or selected corners to increase bed contact. |
| **Change it when** | Corners lift or a narrow footprint needs more holding force. |
| **Aim for** | The part stays flat and the brim removes without damaging the edge. |

- Type chooses automatic, ears, painted, outer, inner, both, or none.
- Width controls adhesion area.
- Object gap trades holding force for removability. A gap of 0 is not contact
  when elephant-foot compensation is on (below).
- Flow ratio adjusts brim deposition independently.
- **Brim follows compensated outline** (Advanced, default off) makes the brim
  follow the first-layer contour after elephant-foot compensation. Without it,
  layer 1 is shrunk inward by the compensation while the brim keeps the
  uncompensated outline, so the real gap is the brim gap plus the
  compensation. Its tooltip warns that it can fuse the brim to the layers
  above; no field run has printed it yet. Preview 9 turns it on in every stock
  Prusa process (PR 141), because PrusaSlicer, which those profiles come from,
  measures the gap that way. A process of your own keeps the value it was saved
  with, so check yours.
- Combine brims joins nearby objects.
- Ear angle and detection length decide which corners receive ears.

A brim cannot correct oil, debris, a bad Z offset, severe enclosure drafts, or
a nozzle that knocks the part loose
([Lost Adhesion or Knocked Loose?](01-foundations.md#lost-adhesion-or-knocked-loose)).

Calibration tests set their own object brim: 5 mm on the temperature tower and
Max flowrate, ears on the PA tower, 3 mm on the VFA, input-shaping and
cornering tests. Since Tinman Preview 7 (PRs 56 and 57), a wider outer brim
in the process is kept instead. The G-code's config block lists process values
only; since Preview 7 (PR 58), object settings such as a test's brim are listed
in a `TINMAN_OBJECT_OVERRIDES` section just above it. Either way, read layer 1
in Preview.

A brim reaches as far as its width, whatever is there. An inner brim, or an
outer brim wider than the gap between pieces, fills holes, frame openings and
neighbouring pieces on layer 1, which spoils any hole or fit measured later.
Tinman's **Tuning Guide tests** space their pieces for this: DIMS01 for brims
up to about 27 mm, and the VAL01 v2 menu copy about 35 mm apart.

### BRIM01: Layer-1 Brim Contact Check

**When and why.** A brim only holds a part it touches, and it only harms the
places it reaches. Both are decided on layer 1 and can be read in Preview
before anything prints. The check comes from a PMMA run on a CORE One L+
(2026-11-21). A Benchy with a 30 mm outer-only brim lifted while its brim
stayed flat on the plate: the process had inherited a 0.1 mm brim gap, and
elephant-foot compensation of 0.2 mm shrank layer 1 further, so the brim never
touched the hull. Run the check:

- when a part lifts off a brim that stays on the plate;
- when a calibration object or Benchy releases with its brim intact;
- whenever a brim must hold and elephant-foot compensation is above 0;
- on multi-piece tests (DIMS01, VAL01) and parts with holes near an edge,
  whenever the brim is wider than the gap to the next piece, or is an inner
  brim;
- after changing brim type, width or gap, or elephant-foot compensation.

![Layer 1 from above: elephant-foot compensation pulls the wall in, but the brim is still drawn from the uncompensated outline, so a zero-gap brim leaves a gap equal to the compensation. On a CORE One L+ in PMMA, gap 0.1 with EFC 0.2 never touched and gap 0 with EFC 0.2 touched only in spots; gap 0 with EFC 0 touched along 71 % of the wall. Fixes: EFC 0 for that part, or "Brim follows compensated outline" (not yet tried on a print). Original diagram, CC BY 4.0.](../assets/zero-gap-brim-efc.png)

**The model and settings.** The part or test exactly as it will print. Nothing
is printed for the check, and nothing changes between the check and the print.

**Procedure.**

1. Slice. In Preview, show layer 1 only, with the brim and the outer wall
   visible (check the legend hides neither).
2. Zoom on the wall all the way round where the brim must hold. The brim's
   innermost line should visibly touch the part's first-layer outline (its
   outer wall), with no dark gap between them. The G-code viewer shows the
   same lines if you prefer to read the exported file.
3. Optionally, measure it: take the distance between the two lines'
   centrelines from the layer-1 G-code. They touch when it equals half the
   brim line width plus half the outer-wall line width: 0.50 mm at the widths
   of the PMMA run.
4. Look inside every hole, slot, frame opening and channel the brim could
   reach, and at every neighbouring piece.
5. Fix what fails (below), re-slice, and repeat from step 1.

**Pass marks.**

| # | Check | Pass if |
| --- | --- | --- |
| A | Contact | on layer 1, the brim's innermost line visibly touches the part's outline all the way round where the brim must hold, in the preview or the G-code |
| B | Keep-out | no brim line inside any hole, slot, opening or channel, or on a neighbouring piece |

A measured extra for A, provisional: the median centreline distance (step 3)
is at or below the touching distance. It rests on one PMMA slice, whose
passing version had a median of 0.480 mm against a touching distance of
0.50 mm, with 71 % of the wall within 0.51 mm. Use it to compare slices, not
in place of the visible check.

**If it fails.**

- **A fails, elephant-foot compensation above 0:** set the brim gap to 0, and
  either set the compensation to 0 for this part (in its own process if other
  parts need it) or turn on **Brim follows compensated outline** (on in stock
  Prusa processes since Preview 9; not yet field-tested; watch for the brim
  fusing to the layers above).
- **A fails, no compensation:** set **Brim-object gap** to 0, and check that the
  brim type covers the edges that lift (ears, for example, leave the sides
  bare).
- **B fails:** use an outer-only brim, a narrower brim, or spread the pieces
  further apart than the brim width. Before grading a part whose brim still
  touches a measured feature, clean that feature of brim first.
- **Contact passes and the part still releases:** go to
  [Lost Adhesion or Knocked Loose?](01-foundations.md#lost-adhesion-or-knocked-loose).

**Evidence and limits.** Contact: CORE One L+, 0.4 mm hardened nozzle, Push
Plastic PMMA, 0.20 mm layers, Tinman, 2026-11-21, measured on the layer-1
G-code:

| Brim gap | Elephant-foot compensation | Median brim-to-wall centreline distance | Contact |
| --- | --- | --- | --- |
| 0.1 mm | 0.2 mm | 0.779 mm | never touched |
| 0 | 0.2 mm | 0.679 mm | touched in spots |
| 0 | 0 | 0.480 mm | 71 % of the wall within 0.51 mm |

*A second case, with a measured part* (CORE One+ INDX, Push Plastic PC-PBT,
VAL01, 2026-12-13): gap 0.1 mm with 0.2 mm of compensation left the brim about
0.3 mm short of the part on eight prints, while fans, bed and bridge speed were
changed one by one. Gap 0 with compensation 0 cut the corner lift from 0.508 to
0.356 mm and removed a line at Z 4.2 that all eight prints had
([If a Check Fails](09-validation.md#if-a-check-fails)).

On the PMMA run, the fused brim did not by itself save the print: the part was then knocked
loose by the nozzle, and a cooling change completed it. Keep-out: a VAL01 v2
pre-slice with a 30 mm outer-only brim found brim in both M5 holes and all four
Ø8 mm coupon holes (CORE One L+, 2026-11-25), and the bracket's own brim still
filled the floor of the channel's front opening. DIMS01 had to be respaced for
the same brim (2026-11-24). A Qidi Plus4 process with a 25 mm outer-and-inner
brim would have filled every DIMS01 frame opening and hole; its DIMS01 and
VAL01 prints used an outer-only brim instead (2026-11-23 to 12-05). Not tried:
the compensated-outline option in print, and contact distances on other
printers and materials.

## Special Mode

| This group | |
| --- | --- |
| **What it controls** | Changes how geometry is interpreted and how objects or layers are ordered. |
| **Change it when** | The model has unusual mesh topology, needs sequential printing, or is intentionally a single-wall spiral. |
| **Aim for** | A valid, collision-free toolpath whose special behavior is visible and understood in preview. |

| Control | What it does |
| --- | --- |
| `Slicing mode` | Chooses regular, even-odd, or close-holes interpretation. |
| `Print sequence` | Chooses by-layer or by-object printing. |
| `Print order` | Chooses the intra-layer object order. |
| `Spiral vase` | Removes ordinary seams by continuously raising a single wall. |
| Spiral smoothing, maximum XY smoothing, and start/finish flow ratios | Shape the transition into and out of the spiral. |
| `Timelapse` | Changes park/motion behavior for image capture. |
| `Wrapping detection` | Enables the supported wrap/clump detection workflow. |

Sequential printing requires verified toolhead and gantry clearance. A safe
bed layout is part of the setting, not an afterthought.

## Fuzzy Skin

| This group | |
| --- | --- |
| **What it controls** | Perturbs exterior paths to create intentional texture. |
| **Change it when** | Texture is a design choice, improves grip, or masks small surface variations that are already understood. |
| **Aim for** | Controlled, repeatable texture without dimensional loss at fits, holes, or first-layer edges. |

- Scope chooses which surfaces receive texture.
- Mode chooses displacement, extrusion variation, or both.
- Noise type, feature scale, octaves, and persistence shape the texture.
- Point distance and thickness control frequency and amplitude.
- Ripple count, offset, and layers between offsets create organized variation.
- First-layer application extends texture to the bed-contact layer.

Do not use fuzzy skin as evidence that an underlying extrusion defect is fixed.

## G-code Output

| This group | |
| --- | --- |
| **What it controls** | Controls output verbosity, object labeling, cancellation metadata, filenames, and some retraction reduction. |
| **Change it when** | The printer, host, or post-processing workflow needs specific metadata or file organization. |
| **Aim for** | Compatible, traceable G-code that preserves the controls required by the receiving system. |

- `Reduce infill retraction` avoids some unnecessary internal retracts.
- Line numbers and comments aid certain workflows but increase file size.
- Object labels and exclude-object metadata enable supported per-object control.
- Filename format builds traceable names from placeholders.

Open a sample output and verify the actual header and commands before relying on
metadata for automation.

Metadata lines can be too long for the firmware. On a CORE One L+ with Prusa
Buddy firmware (2026-11-23), the PA Pattern's 116-character
`EXCLUDE_OBJECT_DEFINE` line stopped the printer at an Attention screen until
it was confirmed. Tinman Preview 9 leaves that line out of the PA Pattern
(PR 129); the risk remains for any long object name on such firmware.

## Change Extrusion Role G-code

| This group | |
| --- | --- |
| **What it controls** | Runs custom commands when the slicer changes feature role. |
| **Change it when** | An advanced, validated machine workflow genuinely requires a role transition command. |
| **Aim for** | Deterministic commands at the intended transitions, with no unsupported firmware instructions or unsafe state changes. |

Most filament tuning does not need this field. Treat pasted G-code as machine
control software and review it line by line.

## Post-processing Scripts

| This group | |
| --- | --- |
| **What it controls** | Sends completed G-code through external programs. |
| **Change it when** | A documented workflow must transform, validate, sign, or route the output after slicing. |
| **Aim for** | Reproducible transformed output, preserved safety commands, and a visible failure if the script cannot complete. |

Scripts can silently change the file after preview. Archive both the source
project and final sent G-code.

**Worked use: one filament value at several heights in one print.** Some
values can't vary inside a print. The overhang fan is a filament setting, so
it cannot be set per object or per height range. To compare three overhang-fan
values in one print
([OVH01](06-cooling-and-retraction.md#ovh01-overhang-fan-bands-in-one-print)), a K2 Plus run
(0.6 mm nozzle, 3D-Fuel PCTG, 2026-12-01) added a script that rewrote only the
overhang-fan commands, by height band, to 60, 80 and 100 %. What made it a
valid test:

1. **A unique target.** The overhang fan was set to a value no other fan
   command used (90 %, so `M106 S229`), and the script changed only lines with
   that value.
2. **Fail closed.** The script stopped the export or send if any band got no
   changes; here each band got 245.
3. **Equal bands.** Each band held the same layer content, so layer time and
   the layer fan matched across bands (checked in the slice).
4. **Project-only.** The script line was set in the project, not saved into the
   process.
5. **Sent file = exported file.** Scripts run on Export and on Send. The
   printer's copy was byte-identical to the export (same SHA-256), and the
   G-code's config block recorded the `post_process` line.

Write the script path with straight quotes; some systems turn typed quotes
into curly ones, which breaks the command. The bands still differ in height,
which the run recorded as a limit of the method.

## Notes

| This group | |
| --- | --- |
| **What it controls** | Stores human-readable profile context. |
| **Change it when** | Recording assumptions, calibration date, material lot, dependencies, or warnings that numbers alone cannot express. |
| **Aim for** | Another operator can understand why the profile exists and what must be revalidated before reuse. |

Continue with [TinmanX1 Fiber and Strength Tools](18-tinmanx1-fiber-and-strength-tools.md).
