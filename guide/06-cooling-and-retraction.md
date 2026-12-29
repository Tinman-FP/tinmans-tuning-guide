# Cooling, Bridges, Retraction, and Travel

> **At a glance**
> - **Decide:** fan speeds (normal, overhang and bridge, internal bridge), bridge settings and retraction length
> - **Test:** check the part-fan airflow, then **Calibration > Tuning Guide tests > Cooling and bridges**, then **Calibration > Retraction**, then a real part. When those can't decide: OVH01 (overhang fan), BAB01 (bridge A/B coupons) or SRT01 (short retraction tower)
> - **Keep:** the least fan that passes, bridge sag measured two ways, and the shortest clean retraction confirmed on real travels

Cooling and retraction both affect strings and small features, but they solve
different physical problems. Tune cooling first for deposited geometry, then
use retraction and travel controls for pressure and ooze during non-print moves.

This step comes after temperature, MVS, pressure advance and flow are settled.
One field run tuned bridges and cooling first, on top of an unfinished
temperature step, and spent four prints without progress before restarting
from temperature.

## Cooling Is a Tradeoff

More part cooling can improve:

- overhang definition;
- short bridges;
- small features and minimum-layer-time behavior;
- resistance to curl on newly deposited edges.

Too much cooling can cause:

- weak layer bonding;
- warping or cracking;
- inconsistent shrinkage;
- poor chamber stability;
- nozzle-temperature droop when airflow strikes the heater block.

Use the least cooling that delivers the required geometry and strength.

### Minimum Layer Time Moves Speed as Well as Fan

A short layer must not start before the one below it has cooled. The
filament's **Cooling** page handles that two ways: the part fan rises toward
its maximum as the layer time falls, and **Slow printing down for better layer
cooling** slows the layer until it takes the minimum layer time. By default
(**Cooling slowdown logic: Uniform cooling**) every feature slows alike, outer
wall included. Since Preview 8, Tinman also has **Consistent surface**, which slows infill
and inner features first and keeps the outer wall and first inner wall at speed
where it can, and **Perimeter transition distance** (default 0, off). Both are
Advanced, act only while the slowdown is on, and have not been printed in a
field run ([Bands That Follow Layer Time](08-seams-and-surfaces.md#bands-that-follow-layer-time)).
Preview 9 adds **Max layer time step**, which eases the change from one slow
layer to its fast neighbours
([its section](08-seams-and-surfaces.md#max-layer-time-step)).

**A tall, thin part can outrun its own cooling.** *Observed (Qidi Plus4,
Polymaker G-Flex PETG, 2026-12-14):* golf tees printed with a 4.5 mm shaft,
77 mm tall, had layers of about 3.5 s at the top. The shafts twisted and
slumped. The next plate carried twelve tees, so each layer took about 24 s and
every shaft could cool while the others printed; its grade was not reported.
Before printing one small, tall part, read the layer times in the preview. More
copies, or a second object on the plate, buy cooling time that a fan cannot.

On a part whose layer time changes with height (a tapering or multi-colour
part), the fan and the outer-wall speed then change from layer to layer, and
both can leave bands. On one CORE One+ INDX PCTG part the slowdown put the
outer wall inside that printer's textured VFA band; the case, the check and
the options are in
[Motion Diagnostics](19-motion-diagnostics.md#minimum-layer-time-can-move-a-wall-into-the-textured-band).
When you judge surfaces on small parts, record the slowdown logic: it is a
coupled variable.

## Separate Fan Roles

Printers may have several fans:

- hotend heatsink fan;
- part-cooling fan;
- auxiliary or side fan;
- chamber circulation fan;
- chamber exhaust fan.

Do not treat them as one percentage. An auxiliary fan can create a directional
surface difference or warping that the main part fan does not. Tinman's
filament **Cooling** page holds the part-fan minimum and maximum (each with a
layer-time threshold), **Overhangs and external bridges fan speed** with its
activation threshold, internal-bridge and support-interface fan speeds, the
auxiliary and exhaust fans and, since Preview 8, the
[Graded overhang fan](#graded-overhang-fan).

Two of these settings are coupled:

- **One field, two features.** **Overhangs and external bridges fan speed** is
  one value, so a value chosen on overhang fins also changes every external
  bridge, and the reverse. Recheck the other feature after changing it. A K2
  Plus PCTG profile kept 90 % after
  [OVH01](#ovh01-overhang-fan-bands-in-one-print) showed 60 % as good on
  overhangs, because 90 % had helped its bridges.
- **Internal bridges follow by default.** **Internal bridges fan speed**
  defaults to −1: use the overhang and external-bridge fan
  ([Internal Bridges Follow the External Ones](#internal-bridges-follow-the-external-ones)).

### The Overhang Fan Runs Only on Overhang Paths

The overhang fan runs only while an overhanging wall prints; for the rest of
the layer the fan drops back to the layer's own value. On a half-minute layer
the overhanging edge spends most of its time in weak air, can curl up before
the nozzle comes round again, and is then ploughed.

*Observed (K2 Plus, 3D-Fuel Pro PCTG, 0.6 mm, 0.24 mm layers,
2026-11-22/23):* a 3DBenchy curled and blobbed along the lower bow flare
(about 45–50°), and the nozzle was seen ploughing the curl. The G-code ran the
80 % overhang fan only during the hull's outer wall, and 10–25 % for the other
20–40 s of each layer. A Benchy cut off at 15 mm with one change, the part fan
held at 80 % for the whole layer, lost the large curl.

![K2 Plus 3DBenchy in PCTG with curl and blobs along the lower bow flare. The 80 % overhang fan ran only during the hull's outer wall, and the layer fan fell to 10 to 25 % between passes; on a reprint the nozzle was seen ploughing this curled edge. Holding the fan at 80 % for the whole layer removed the large curl in a cut-Benchy test. Field photograph from the guide's tuning runs, 2026-11-22; cropped, background blurred and labeled.](../assets/field-tests/k2-pctg-benchy-bow-curl.jpg)

*Inference (medium confidence):* curl on a moderate overhang can come from the
edge warming between passes, not from the overhang fan's value; holding the
fan constant is a one-variable test for it. The full Benchy was smooth a week
later, but by then cover, fans, nozzle and retraction had all changed, so no
single setting gets the credit. Check the airflow first
([Check the Cooling Hardware First](#check-the-cooling-hardware-first)).

### Graded Overhang Fan

Since Preview 8, Tinman has a second way to cool overhangs, ported from PrusaSlicer.
The threshold fan above is all-or-nothing: past its activation threshold, an
overhanging wall gets the full overhang fan. The graded fan scales with how
much of each line hangs in the air.

- **Where and default:** **Filament > Cooling**, below **Internal bridges fan
  speed**, Advanced. **Graded overhang fan** (`enable_dynamic_fan_speeds`) is
  off by default. Its **Overhang fan speeds** row sets the fan at **25%, 50%,
  75%** and **100%** overhang, each 0–100 %, default 0.
- **What it does:** while a wall prints, the fan is interpolated between those
  points by the share of each line's width that overhangs, down to no extra
  fan on a supported wall. It only raises the fan: with **Force cooling for
  overhangs and bridges** also on, the higher wins. It skips the first layer,
  the **No cooling for the first** layers and rafts, follows the **Full fan
  speed at layer** ramp, and is not capped by **Max fan speed**. Bridges keep
  the overhang-and-bridge fan; auxiliary and chamber fans are untouched.
- **Evidence:** CLI slices only. Off, the G-code is byte-identical. On, a test
  part's fan followed the geometry's prediction within about 1 %, and a
  Benchy's fan commands rose from about 1,500 to 2,300–2,600. Not printed.
- **Vendor values:** PrusaSlicer ships 0/0/100/100 in these fields for its
  CORE One and MK4S PLA presets and 0/0/0/40 for PETG: vendor values, not
  guide results.

To test it, print the cooling model (or
[OVH01](#ovh01-overhang-fan-bands-in-one-print)) with it off and then on,
nothing else changed; grade the fins as below and check the bridges did not
change.

## Cooling Test Method

Tinman Preview 7 and later load the guide's cooling model from **Calibration >
Tuning Guide tests > Cooling and bridges**. It starts a new project with the
selected printer, filament and process, changes no preset and sets support off
on the object ([Tuning Guide Tests](25-running-tinman-calibrations.md#tuning-guide-tests)).
The model is a 100 × 90 mm plate with

- bridges of 10, 20, 30 and 40 mm over 8 mm openings, under 2.0 mm decks;
- overhang fins at 30, 45, 55, 65 and 70 degrees;
- small pins: 3 mm round, 5 mm round and 5 mm square, 20 mm tall.

In another slicer, build the same plate; keep the decks at least 2 mm thick.

Hold temperature, flow, and speed constant. Change one fan setting per print,
as a project-only change, until a value passes. Write the pass marks before
printing, including the sag you will accept at 40 mm. There is no universal
value; VAL01 allows about 0.5 mm, measured as in
[Measure Sag Two Ways](#measure-sag-two-ways).

Evaluate:

- overhang edge curl and underside shape;
- bridge sag (calipers, two numbers), strand separation, and anchoring;
- the top of each bridge deck (a deck thinner than about 2 mm cannot show
  whether the bridge spoiled the surface above it);
- small-feature deformation;
- layer adhesion after cooling;
- directional differences between faces;
- warping, lifting, or inter-layer cracks.

High-shrink materials should be tested in the same enclosure and chamber state
used for production.

![Bridge undersides of the shared cooling model in PCTG on a CORE One+ INDX: 10, 20, 30 and 40 mm spans at 90 % bridge fan, all attached, with the 40 mm span slightly ridged. Field photograph from the guide's tuning runs, 2026-11-20; cropped.](../assets/field-tests/indx-pctg-cooling-bridges.jpg)

![Overhang fins of the same cooling model on the CORE One+ INDX, which printed clean up to 65 degrees; the 70 degree fin had a serrated edge. Field photograph from the guide's tuning runs, 2026-11-20; zoom crop.](../assets/field-tests/indx-pctg-overhang-fins.jpg)

### Fins to 65° for Stiff Filaments

**What it is.** The same plate without the 70° fin. In Tinman it is
**Calibration > Tuning Guide tests > Cooling and bridges, fins to 65°**, in
builds after Preview 9. In another slicer, leave the 70° fin out of the plate
and change nothing else.

**When and why.** Use it for stiff or fibre-filled filaments (carbon-, glass-
or aramid-filled), and for any filament whose full plate has already shifted
layers at the fins. The 70° fin is expected to fail on many printers (see the
table below). A soft filament's failed fin droops or curls and the nozzle rides
over it. A stiff filament's strands can stand above the layer, where the nozzle
can strike them. Losing the 70° fin costs little: most runs here passed no fin
above 55°, and only one was clean at 65°.

This plate may not prevent a layer shift. Its 2 mm bridge decks are the same,
and lifting decks alone have stopped a print (below). Watch the deck layers the
first time you print either plate in a stiff filament.

**Pass and fail.** As for the full plate. Bridges, deck tops, pins and warping
grade the same way. Record the highest clean fin angle up to 65°. A layer
shift fails the print: it spoils every number above the shift's height.

*Observed (Qidi Plus4, 0.4 mm CM2 nozzle, 0.16 mm layers, Filamatrix Nylon
Kevlar, part fan 0 % outside overhangs and bridges, 2026-12-18 and 12-19):*
the full plate shifted at the deck tops (Z 10.92) twice, with the overhang and
bridge fan at 20 % and at 50 %, nothing else changed. The shifts were 6.15 by
5.73 mm and 5.71 by 5.71 mm in X and Y. The printer logged no fault. At 50 %
the 30–55° fins were clean, the 65° fin complete, and the 70° fin failed into a
tangle of strands near its top. In the G-code, each 0.16 mm layer of the 70°
fin's wall reaches 0.44 mm past the layer below, more than the 0.42 mm line
width, so it prints on air.

*Then the nozzle hit the same filament with no fins on the plate* (2026-12-23). Four
[BAB01](#bab01-bridge-ab-coupons) coupons were stopped at Z 10.44, close under
their deck tops, when raised deck edges caught the hot end and it skipped steps.
In the G-code the fan ran at 50 % on the bridge layer only. Every deck layer
above it had the part fan at 0 %, as on the two plates above.

*Inference (medium confidence):* the uncooled deck edges curl up a little more
with each layer until the nozzle hits them. On a CoreXY, equal shifts in X and Y
mean that one motor skipped, here about 8 mm. The failed fin may have added to
the first two shifts, but it isn't needed to explain them. This section first
blamed the fin and ruled out the fan, because both fan settings shifted at the
same height. That reasoning was wrong: only the overhang and bridge fan had
changed, and the deck layers had no fan either time.

*Limits:* one printer, one filament, three prints. The test that would settle
it, the same coupon with the part fan on for the deck layers, has not been
printed. Neither has the fins-to-65° plate in a stiff filament.

### Check the Cooling Hardware First

A cooling or bridge result belongs to the fan, duct and toolhead cover as much
as to the filament. Before a cooling or bridge test:

1. Run the part fan at 100 % with the toolhead cover fitted and feel the air
   at the nozzle tip. Look for air escaping elsewhere, for example out of the
   front of the cover.
2. After any duct, fan or cover change, including refitting a cover after a
   crash, print the last graded cooling file again, unchanged, before you
   change a setting. After a crash, also check the nozzle: on the same K2 Plus
   a nozzle damaged in a collision flattened a temperature tower
   ([When a Tower Loses a Trend](02-conditioning-and-temperature.md#when-a-tower-loses-a-trend-it-showed-before)).
3. Print the same file twice before comparing settings, and treat the
   difference as noise.
4. Log the chamber temperature through the test. A side or auxiliary fan can
   change it.

*Observed (K2 Plus, 3D-Fuel Pro PCTG, 0.6 mm, a three-piece bridge plate,
2026-11-27 to 11-29):* the toolhead cover had been refitted after a collision,
and part-fan air was escaping from its front. One sliced file, printed three
times, gave these 40 mm sags (end-referenced, mm):

| Piece | Cover leaking | Front taped | New cover |
| --- | --- | --- | --- |
| A | 1.16 | 0.49 | 0.34 |
| B | 0.61 | 0.30 | 0.54 |
| C | 1.02 | −0.08 | −0.02 |

![The same K2 Plus PCTG bridge plate (10, 20, 30 and 40 mm spans) printed twice from identical G-code. Top: with part-fan air leaking from the toolhead cover, loops hang in the 20, 30 and 40 mm cells and the 40 mm span sags 1.16 mm. Bottom: with the cover's front taped, the shorter cells are clean apart from fine hairs and the 40 mm span sags 0.49 mm. Check the airflow before changing settings. Field photographs from the guide's tuning runs, 2026-11-27; cropped and labeled.](../assets/field-tests/k2-pctg-bridge-leaking-vs-taped-cover.jpg)

The chamber was 56 °C on the bridge layers in the first two runs. Piece B's
spread over three prints of one file, 0.30–0.61 mm, was as large as the
differences between the settings on the plate. Running the side fan on that
printer raised the chamber from 45 to 54–56 °C, because the stock chamber
macros keep the chamber fan off while the heater target is above 40 °C.
*Inference (high confidence for the leak):* an airflow fault can outweigh
every setting under test; several earlier grades on that printer were made
under the leak.

### Fan-Off Materials Still Need Overhang Cooling

Some filament makers specify 0 % part fan, to protect layer bonding and limit
warping. That advice protects walls; it does not say what an overhang needs.
An overhang printed with no air can curl up into the nozzle's path. For
fan-off materials, keep **Force cooling for overhangs and bridges** on, with an
overhang fan chosen on the cooling model.

*Observed (CORE One L+, Push Plastic PMMA, 0.4 mm, 2026-11-21):* printed at
the makers' 0 %, a Benchy came off again and again with bed and chamber at
their firmware maximums (120 and 60 °C). In the watched release the nozzle
struck the curled, uncooled bow overhang and levered part and brim off
together, first layer intact. A 40 % overhang-and-bridge fan, part fan still
0 % elsewhere, let it finish; the cooling model later set 60 %. The full case
is in [Lost Adhesion or Knocked Loose?](01-foundations.md#lost-adhesion-or-knocked-loose).

Do not skip the cooling model for these materials and rely on VAL01: its one
40 mm span does not find a limit. A PPS-CF run on the same printer did; VAL01's
40 mm window passed at the edge of its limit, and a 42.4 mm floor bridge on a
production part then printed with loose, drooping strands (2026-12-07).

### Field Results with the Same Model

| Printer, filament | Change | Result |
| --- | --- | --- |
| K2 Plus, PCTG, 0.6 mm | overhang and bridge fan 40 → 80 % | the 40 mm deck top closed; spans still sagged; fins unchanged |
| K2 Plus, PCTG | bridge flow 1.0 → 0.85 | no visible change |
| K2 Plus, PCTG | chamber heater off | no gain |
| K2 Plus, Push Plastic ABS, 0.6 mm, thick bridges on, 2026-12-07 | overhang and bridge fan 60 → 80 % | 40 mm deck 2.99 → 2.92 mm at mid-span (about 2.5 mm expected with no sag), inside caliper scatter; 60 % kept |
| CORE One+ INDX, PCTG, 0.4 mm | bridge fan 90 % | 10–40 mm bridges pass; overhangs clean to 65 degrees |
| CORE One+ INDX, PCTG | normal fan maximum 40 → 15 % | geometry unchanged; pins bend before breaking |
| CORE One+ INDX, Push Plastic PC-PBT, 0.4 mm, thick bridges off, 2026-12-03/04 | one change per print: bridge fan 25 → 90 → 100 %; then, at 90 %, bridge flow 1.0 → 0.9; then also bridge speed 50 → 16 mm/s | 90 %: 20 and 30 mm spans fixed, 40 mm sag 0.48 mm. 100 %: 0.44, no real change. Flow 0.9: 0.40, marginal. 16 mm/s: 0.235, about halved, accepted (sags end-referenced) |
| U1, Push ABS, 0.4 mm | overhang and bridge fan 45 → 70 % | 70 degree fins print full height |
| Qidi Plus4, PET-CF, 0.6 mm | overhang fan 100 % above 50 % overhang | curl fixed; bonding survived |
| Qidi Plus4, Push Plastic ABS, 0.4 mm, thick bridges on, chamber 50 °C, 2026-11-25 | overhang and bridge fan 90 % | no strand dropped; 40 mm deck 2.50 mm |
| Qidi Plus4, Fiberon PPS-CF10, 0.4 mm, thick bridges on, part fan 0, 2026-11-30 to 12-01 | bridge fan 20 → 50 → 80 % | 20 %: drooping strands. 50 %: 40 mm deck 2.68 mid-span, 2.40 and 2.48 at the ends. 80 %: 2.85, 2.70 and 2.76, thicker everywhere. 50 % kept |
| CORE One L+, Push Plastic PMMA, 0.4 mm, part fan 0, 2026-11-23 | overhang and bridge fan 60 % | bridges clean to 20 mm; the 30 and 40 mm spans hung strands |

**Overhang fins across setups.** The fins' limit moves with the nozzle and
layer height, the toolhead's airflow and the material; no single one of them
explains the table.

| Printer, nozzle, layer | Filament | Overhang fan | Fins |
| --- | --- | --- | --- |
| CORE One+ INDX, 0.4 mm HF, 0.20 mm | 3D-Fuel Pro PCTG | 90 % | clean to 65°; 70° serrated edge |
| U1, 0.4 mm | Push Plastic ABS | 45 → 70 % | clean to 55°, 70° failed → 70° full height |
| CORE One L+, 0.4 mm, 0.20 mm | Push Plastic PMMA, part fan 0 | 60 % | clean to 55°; 65° rough; 70° failed |
| Qidi Plus4, 0.4 mm, 0.16 mm | Push Plastic ABS, chamber 50 °C | 90 % | clean to 45°; 55° complete but ribbed; 65° rough; 70° failed |
| K2 Plus, 0.6 mm, 0.24 mm, original cover (2026-11-19 to 11-21) | 3D-Fuel Pro PCTG | 40 → 80 % | clean to 45°, usable to 55°; 65–70° rough, lumpy and curled |
| K2 Plus, 0.6 mm, 0.24 mm, new covers (2026-12-01) | 3D-Fuel Pro PCTG | 60, 80, 100 % | 30–55° alike at all three; 65–70° even ribs, serrated edges, no curl |
| K2 Plus, 0.6 mm, 0.24 mm, new covers (2026-12-07) | Push Plastic ABS | 60 → 80 % | clean to 55°; 65–70° full length but curled and ragged at both |
| Qidi Plus4, 0.4 mm CM2, 0.16 mm (2026-12-18 and 12-19) | Filamatrix Nylon Kevlar, part fan 0 % elsewhere | 20 → 50 % | 20 %: fins of 55° and up curled. 50 %: clean to 55°, 65° complete, 70° failed into a tangle. Both prints shifted at the deck tops; the cause is not settled ([Fins to 65°](#fins-to-65-for-stiff-filaments)) |

Earlier editions put the K2's 65–70° failures down to the 0.6 mm nozzle and
0.24 mm layers. On covers redesigned for better airflow over the nozzle, the
same PCTG's 65–70° fins no longer curled. *Inference (medium confidence):* the
toolhead's airflow at the time was part of the old result. The comparison is
not exact: the new-cover fins grew from a wall instead of the plate, and the
roll was new.

### Testing Bonding Under a Fan Setting

The fan limit you are testing only applies on layers where it is reached. On
the shared model, the pins share their lower layers with the large, slow deck
layers, which run at the minimum fan in *every* print. One run printed two fan
limits and saw identical clean breaks, because both pins broke on those deck
layers. A "pins only" model, where every layer is short, applied the limit to
the pins and gave a clear result. Use the
[bond check](02-conditioning-and-temperature.md#a-simple-bond-check) on a model
whose layer times put the fan where you are testing it.

### OVH01: Overhang Fan Bands in One Print

**When and why.** The overhang fan is a filament setting, so one sliced file
carries one value, and comparing three values normally takes three prints,
each with its own scatter. OVH01 prints the cooling model's fins in three
height bands and lets a post-processing script give each band its own overhang
fan, so one print compares three values. A K2 Plus run made it to learn
whether redesigned toolhead covers had changed the best overhang fan for a
tuned PCTG profile. Run it after a part-fan, duct or cover change, or to
bracket the overhang fan when the cooling model's fins are borderline. It does
not test bridges, which share the setting.

**The model and settings.** Not on Tinman's menu; build it from these
dimensions.

- Three identical walls, 70 × 5 mm and 37.5 mm tall, in a row 50 mm apart,
  each the same way round to any side fan. Each carries the cooling model's
  five fins (10 mm wide, 3 mm thick, 10 mm tall slabs, leaning back at 30, 45,
  55, 65 and 70° from vertical, undersides leaving the wall's back face) in
  its own band: Z 2.5–12.5 mm on the first wall, 14.5–24.5 on the second,
  26.5–36.5 on the third. Every layer then holds three walls and one fin set,
  so layer time, layer fan and any slowdown match in every band.
- A post-processing script, set as a project-only change, rewrites only the
  overhang-fan commands by Z band. Set the overhang fan to a value no other fan
  command uses (90 % gives `M106 S229` on a 0–255 scale) so the script can
  find it. The script's validity rules are in
  [Post-processing Scripts](17-others-tab.md#post-processing-scripts).
- Everything else is the profile under test, unchanged. Support off.

**Procedure.**

1. Write the three fan values and the pass marks below in the log.
2. Slice and export. Before sending, check that every band changed, no
   overhang-fan command kept the original value or strayed outside its band,
   and the layer fan and outer-wall speeds match across bands on the fin
   layers. Any failure means no send.
3. Send, then confirm the printer's copy matches the export (Tinman runs the
   script on both).
4. After at least 30 minutes of cooling, photograph each wall's fin undersides
   from behind and from the side, and grade every fin.

**Pass marks.**

| Check | Pass if |
| --- | --- |
| A band | its 30, 45 and 55° fins have smooth undersides, with no curl and no loose strands |
| 65 and 70° fins | graded and recorded, not pass/fail |
| The value to keep | the band with the highest clean angle; bands within one angle step of each other: the lowest fan |

The rule was written for one 0.6 mm nozzle at 0.24 mm layers, where 55° was
the realistic limit. On a setup whose cooling model is clean to 65°, move the
pass line up one fin and write that down before printing (not yet tried).

**If it fails.**

- No band passes 55°: check the airflow
  ([Check the Cooling Hardware First](#check-the-cooling-hardware-first)),
  then overhang speed ([Speed Tab](14-speed-tab.md#overhang-speed)), then
  temperature ([Read the Tower](02-conditioning-and-temperature.md#read-the-tower)).
- All bands alike: the overhang fan is not the limit. Keep the current value;
  a change would need a new `CANDIDATE` and VAL01 for no measured gain.
- One band fails on a single lump or on strings that do not follow the fan:
  that is ooze or stringing, not cooling; go to the
  [Retraction Test](#retraction-test).

**Evidence and limits.** One print: K2 Plus, 3D-Fuel Pro PCTG, 0.6 mm,
0.24 mm layers, tuned profile, new toolhead covers, 2026-12-01. At 60, 80 and
100 % the 30–55° fins were alike. By the rule 60 % passed (highest clean angle
55°); 80 and 100 % failed on one lump or one loose strand at 55° that did not
follow the fan. *Inference:* the overhang fan was not the limit on the new
covers; the profile kept 90 % for its bridges
([Separate Fan Roles](#separate-fan-roles)). A 68-minute filament-runout pause
in the top band was graded above the resume line. Limits: the fins grow from a
wall, not the plate, so they are not the cooling model's fins; the top band
sits 26.5–36.5 mm up a 5 mm wall, where wobble is possible; one printer, one
material, phone photographs.

## Bridge Controls

Bridges can have their own speed, flow, line width, strand height, cooling,
PA, and direction. Tune them as a feature after general temperature and
cooling are credible.

- Too much bridge flow can produce heavy sagging strands.
- Too little can produce thin, broken, or poorly anchored strands. In Tinman,
  a low enough bridge flow can also print a quarter of what was asked
  ([Low Bridge Flow Hits a Slicer Cliff](#low-bridge-flow-hits-a-slicer-cliff)).
- Too fast can break anchoring or stretch strands excessively.
- Too slow can give the strand more time to sag. In the field runs below,
  though, 16 mm/s sagged less than faster bridges more often than not.
- More fan can help shape but may hurt bonding or high-shrink materials.

Test the span lengths and directions that matter to the actual part.

**What the field runs found, control by control** (evidence in the tables
above and the sections below):

| Control | Field results |
| --- | --- |
| Bridge fan | helped up to a point, then stopped or reversed (INDX PC-PBT, K2 PCTG and ABS, Qidi PPS-CF) |
| Bridge speed | slower was better in two runs (INDX PC-PBT 16 mm/s; Qidi PET-CF kept 16 mm/s, faster was worse). Qidi PPS-CF 16 → 30 mm/s shrank the 40 mm opening by 0.25 mm with thick bridges on and grew it by 0.14 mm with them off ([BAB01](#bab01-bridge-ab-coupons)) |
| Bridge flow | small or none (K2 PCTG 0.85, INDX PC-PBT 0.9); Qidi PET-CF 0.9 was best of four on one plate |
| Thick external bridges | opposite directions for two materials on one Qidi Plus4 ([Thick Bridges](#thick-bridges)) |
| Wall count | six walls over a bridge came loose at the deck edges while the middle passed ([Walls over a Bridge](#walls-over-a-bridge)) |
| Toolhead airflow | a leaking cover changed 40 mm sag by up to about 1 mm with the same file ([Check the Cooling Hardware First](#check-the-cooling-hardware-first)) |

No control was the lever on every printer. Change one at a time, measure with
calipers, and know the print-to-print spread first. The INDX PC-PBT run
changed fan, then flow, then speed, one per print, and had its answer in five
prints. A K2 run that printed six plates of several bridge settings each,
without going back to VAL01, spent four days without converging; see
[Know When to Stop](00-how-to-use-this-guide.md#know-when-to-stop).

Rough patches or craters on top of a bridge deck can come from the first solid
layer printed over the bridge, which runs at the internal solid-infill speed.
Tinman's **Quality > Extra bridge layers (beta)** adds a second bridge layer
and is the setting to try for that defect. Since Preview 8, **Speed > Overhang
speed > Over bridges** is a second option: it caps the speed of the solid
infill printed directly over an external bridge (off by default; not yet
printed in a field run). Try one or the other, not both; see
[Testing Over bridges](14-speed-tab.md#testing-over-bridges). OrcaSlicer 2.5.4
also closes gaps that extra bridge layers could leave above *internal*
bridges. Tinman builds after 2026-12-25 have that fix (PR 186); in Preview 9 and
older, look for them in the preview.

### Measure Sag Two Ways

Measure each span with calipers, not by eye or from photographs, at mid-span
and at both anchor ends, about 2 mm in from each pillar: the opening's height
(the gap under the deck) where you can reach it, or the deck's thickness. Then
record two numbers:

- **End-referenced sag:** how far the mid-span opening falls below the mean of
  its two end readings (for a deck measured by thickness, how much thicker it
  is at mid-span). It isolates the droop of the span; VAL01's criterion D
  grades it ([Pass Marks](09-validation.md#pass-marks)).
- **Absolute offset:** the mid-span reading against the design value. It
  catches an opening that sits low, or a deck that is thick, along its whole
  length, which the end-referenced number cannot see.

Each number misses a case the other catches:

| What happened | End-referenced sag | Absolute offset | Field case |
| --- | --- | --- | --- |
| The strand hangs below its layer, so the ends are off the design value before any sag | right | over-reads | the ends of a 2.0 mm deck read 0.3–0.5 mm thick on a K2 Plus (0.6 mm, thick bridges on, ABS, 2026-12-07; the slice predicted 2.3–2.5 mm with no sag) and 0.35–0.50 mm on a CORE One+ INDX (0.4 mm, thick bridges off, PC-PBT, 2026-12-03/04) |
| The whole span drops evenly | misses it | right | VAL01's 4.00 mm channel read 3.05 mm at mid-span and 3.06 and 3.13 at its ends: end-referenced sag 0.03–0.04 mm, both openings 0.8–0.95 mm low end to end (Qidi Plus4, 0.4 mm, PPS-CF, thick bridges on, 2026-12-03). [BAB01](#bab01-bridge-ab-coupons) traced it to thick bridges |

![Side section of a bridged opening: measure the height at both anchor ends and at mid-span. End-referenced sag is the mean of the ends minus mid-span, which VAL01 D grades; the absolute offset is mid-span minus the design height. A thick-bridge strand hangs below its layer, so the ends can already read low. Two field cases: a K2 Plus PCTG channel with 0.21 mm sag but ends about 0.5 mm low, and a Qidi Plus4 PPS-CF channel and window with 0.03–0.04 mm sag that sat 0.8–0.95 mm low end to end. Original diagram, CC BY 4.0.](../assets/bridge-sag-two-numbers.png)

Thin strands hang below their layer too; thick ones (about a nozzle diameter
tall) hang furthest. Judge droop on the end-referenced number, and investigate
a large absolute offset separately: in the field runs it pointed to strand
height, not to fan or speed. Two more checks:

- If the two ends differ by more than the sag you are judging, measure again
  before you compute. On one K2 piece, an end 0.67 mm thicker than the other
  turned a sagging span into a "negative" sag.
- Where you can reach both, measure gap and deck at the same point. They
  should add up to the design total, 10 mm on the cooling model (8 mm opening
  plus 2 mm deck). On four Qidi PPS-CF coupons they summed to 9.90–10.00 mm:
  the deck tops held their height, and the sag showed as a thicker deck.

Photographs cannot rank bridges: a photo ranking of four PPS-CF coupons came
out in the reverse order of the calipers (Qidi Plus4, 2026-12-04; see
[BAB01](#bab01-bridge-ab-coupons)).

*Earlier editions* measured the deck at mid-span only and counted anything
above 2.0 mm as sag. The Qidi PET-CF run they cite compared four bridge
settings in one print that way and kept bridge flow 0.9 at 16 mm/s; its
numbers include the ends' offset and are not comparable with end-referenced
sag.

### Thick Bridges

A thin bridge strand is a flat ribbon one layer tall. **Thick external
bridges** prints each external bridge strand about a nozzle diameter tall
instead: round, stiffer and heavier, and hanging below its layer. **Thick
internal bridges** does the same for bridges inside the part. In Tinman the
external switch is off by default and the internal one on, both under
**Quality > Bridging**.

*Observed (Qidi Plus4, 0.4 mm, 0.16 mm layers, chamber 50 °C, bridge flow 0.85
at 16 mm/s, one run per material):*

| Filament | Change | Result |
| --- | --- | --- |
| Push Plastic ABS, bridge fan 90 % | thick external bridges off → on | VAL01 channel 3.61 mm at mid-span with dropped, tangled strands → 3.90–4.03 mm with continuous strands; D failed, then passed (2026-11-25/26) |
| Fiberon PPS-CF10, bridge fan 50 % | on → off, first as a per-object A/B ([BAB01](#bab01-bridge-ab-coupons)) | 40 mm mid-span gap 6.94 → 7.49 mm (design 8.00); then VAL01 channel 3.05–3.13 → 3.81–3.92 mm and D passed (2026-12-04) |

On a K2 Plus (PCTG, 0.6 mm, 0.24 mm layers), thick bridges gave the only usable
40 mm underside of four settings on one plate (photo grade, 2026-11-27, under
the leaking cover), and the profile kept them.

*Inference (medium confidence on the direction, low on the cause):* thick
bridges are a variable to test, not a default. One possible cause, not
tested: a thin 0.16 mm ABS strand cannot hold its shape over 40 mm, while a
heavy round PPS-CF strand, in a material that stays soft longer, hangs under
its own weight. Test on and off side by side with
[BAB01](#bab01-bridge-ab-coupons) and decide with calipers.

### Walls over a Bridge

Every wall loop that crosses a bridge layer prints before the bridge infill,
in mid-air. Tinman, like OrcaSlicer, classes these loops as "Overhang wall";
on the field process below they printed at the bridge flow and speed. With two
walls they are a small part of the layer. With many, the deck's edges become a
ribbon of nearly separate round strands that can sag or come loose even when
the bridge infill between them is flat.

*Observed (K2 Plus, 3D-Fuel Pro PCTG, 0.6 mm, 0.24 mm layers, six classic
walls, thick bridges on, 2026-11-27 to 11-29):*

- With the middle of a 40 mm deck fixed by fan, cover and bridge settings, the
  strands along its outer edges still sagged and came loose, on every piece of
  three prints.
- In the G-code the outer 3.5 mm or so of each deck edge was wall loops,
  printed first, innermost to outermost, at 16 mm/s: round strands about
  0.60 mm across at a 0.56–0.58 mm pitch, barely overlapping. On one side the
  innermost loop sat 0.25 mm clear of the first bridge line.
- The loops were 31–32 % of the bridge layer's path, against 2–7 % on a
  two-wall CORE One+ INDX that passed 40 mm.
- A diagnostic plate (one print, photo-graded, chamber held at 50 °C) tried
  **Print infill first**, and two walls on the bridge layer only (a
  height-range modifier). Neither visibly fixed the edges.

![The bridge layer of a deck on a 6-wall process. Every wall loop that crosses the gap prints first, in mid-air, at bridge flow and speed: on the K2 Plus 0.6 mm test plates those loops were 31–32 % of the layer, against 2–7 % on a 2-wall 0.4 mm process. The section shows round 0.60 mm strands that barely touch and a 0.25 mm air gap to the first bridge line, which is why the deck edges came loose while the middle held. Original diagram, CC BY 4.0.](../assets/walls-over-bridge.png)

![Looking into the 40 mm cell of a K2 Plus PCTG bridge plate printed with six walls: a bundle of separate strands hangs along the deck's outside edge, while the middle of the deck sagged only 0.34 mm. The strands are the wall loops that cross the bridge, printed first in mid-air with the bridge flow and speed. Field photograph from the guide's tuning runs, 2026-11-29; cropped, background blurred and labeled.](../assets/field-tests/k2-pctg-bridge-deck-edge-strands.jpg)

*Inference (medium confidence):* on a many-wall process, part of what reads as
bridge sag is these loops. Bridge flow, speed and thick bridges change them
but cannot join them. Fewer walls on the whole process is the lever the
evidence points to; it was not tested on the K2.

In the preview, show the bridge layer and count the "Overhang wall" loops
along the deck edges. If the edges fail while the middle passes, suspect the
wall count, not the bridge settings. On the same K2 process VAL01's 40 mm
window lintel sliced as ten mid-air wall loops with no bridge infill at all,
so check the lintel before you grade it
([VAL01](09-validation.md#val01-functional-bracket-and-fit-coupon)).

### Internal Bridges Follow the External Ones

Internal bridges are the first layer printed over sparse infill, under a top
surface. By default two of their settings follow the external bridge:

| Setting | Default | Meaning |
| --- | --- | --- |
| **Internal bridges fan speed** (filament **Cooling**) | −1 | use the overhang and external-bridge fan |
| **Internal** bridge speed (**Speed > Overhang speed**) | 150 % | 150 % of the external bridge speed |
| **Internal bridge flow ratio** (**Quality > Bridging**) | 1.0 | separate; does not follow |
| **Thick internal bridges** (**Quality > Bridging**) | on | separate switch |

A slow, high-fan setting tuned for visible bridges therefore also reaches the
internal bridges under top surfaces. When you save a bridge result, set the
internal fan and speed explicitly if they should stay as they were, and check
the internal-bridge layer's fan and speed in the G-code.

*Observed (CORE One+ INDX, Push Plastic PC-PBT, 0.4 mm, 2026-12-04/05):*
saving 90 % fan and 16 mm/s for the external bridges took the dimensional
test's one internal-bridge layer from 25 % fan and 75 mm/s to 90 % and
24 mm/s, and that print's tops came out rough and hairy. *Inference:* the
coupling is certain (configuration and G-code); that it caused the rough tops
is not shown, because the clean reprint also changed tool and drying.

### Low Bridge Flow Hits a Slicer Cliff

*Tinman Preview 8 and older, OrcaSlicer 2.5.1 and 2.5.2.* With **Thick
external bridges** off, lowering the bridge flow narrows the bridge line. Once
the line would be no wider than the layer is tall, the slicer prints a round
strand instead, and on these builds an arithmetic error gives that strand only
a quarter of the cross-section asked for. Below a *cliff ratio* r\*, set by the layer
height and the bridge line width, a bridge-flow sweep therefore collapses
suddenly: the slicer, not the material.

- At layers half the line width only ratios of 0.44 or less are affected; tall
  layers bring the cliff into the tuning range (0.28 mm layers under a 0.4 mm
  line put it at 0.65). The field runs in this chapter used 0.85–1.0 at layers
  of half the line width or less, well clear of it.
- The same path prints overhang walls without thick bridges, and support
  bottom interfaces with thick bridges off or a zero gap. Internal bridges,
  thick by default, are not affected.

Fixed in Tinman Preview 9 (PR 131) and OrcaSlicer 2.5.3. The cliff is worked
out from the code; no print has shown it. On an older build, stay above r\* or
turn thick bridges on (a change to the bridge itself, so its own one-variable
step). A bridge flow tuned below r\* on an older build prints about four times
as much plastic per strand after the fix, so test it again. The formula, a table of r\* and a slice-only check are in
[SLICE01: Bridge-Flow Cliff Check](21-slicer-upgrades-and-calibration-changes.md#slice01-bridge-flow-cliff-check).

### BAB01: Bridge A/B Coupons

**When and why.** The cooling model carries one bridge setting per print and
takes hours. When its bridges sag and fan steps don't fix them, or VAL01 D
fails, or passes with openings low along their whole length, the next question
is which bridge control is the lever, and process controls such as thick
bridges and bridge speed interact. BAB01 cuts the cooling model's 40 mm span
down to a coupon, so four settings print side by side on one plate as
per-object settings. A Qidi Plus4 PPS-CF run made it on 2026-12-03, after the
VAL01 whose openings sat 0.8–0.95 mm low end to end
([Measure Sag Two Ways](#measure-sag-two-ways)).

**The model and settings.**

- Each coupon: a 56 × 28 × 0.8 mm base; two pillars 4 × 20 × 8 mm whose inner
  faces are 40 mm apart; a 48 × 20 × 2.0 mm deck across them. Gap under the
  deck 8.0 mm, gap plus deck 10.0 mm. A raised letter on the base names the
  coupon.
- Four coupons: one control with the profile unchanged, and three with one or
  two per-object overrides each (in Tinman, **Process > Objects**). The field
  run crossed **Thick external bridges** on or off × bridge speed 16 or
  30 mm/s.
- Everything else is held: filament, process, fans, bridge flow. Support off.
- The field run took about 3.5 hours for four coupons at 0.16 mm layers.

**Procedure.**

1. Write the decision rule (below) and the noise margin before printing.
2. Slice and confirm each coupon's bridge layer height and speed in the
   G-code; Tinman (Preview 7 and later) lists the per-object overrides in its
   `TINMAN_OBJECT_OVERRIDES` block. Print.
3. After at least 30 minutes of cooling, with calipers: the gap under the deck
   at both ends (about 2 mm in from each pillar) and at mid-span, and the deck
   thickness at mid-span. Check that gap plus deck is close to 10.0 mm.
4. Work out each coupon's end-referenced sag and absolute offset
   ([Measure Sag Two Ways](#measure-sag-two-ways)).
5. Look at the undersides for loose or dropped strands and at the deck tops
   for craters. Record the plate layout too: the letters may wear unreadable.

**Pass marks.**

| Check | Pass if |
| --- | --- |
| Continuity | strands attached at both pillars; deck top closed |
| Winner | the largest mid-span gap (closest to 8.0 mm) among coupons that pass continuity |
| Margin | the winner beats the control by at least the margin written before printing (0.2 mm in the field run); otherwise keep the current settings |
| Two winners | if they differ by less than the margin, take the one with a single change |

The 0.2 mm margin is provisional: it was written for one run. On a K2 Plus,
one piece's sag varied by 0.31 mm across three prints of the same file, so
print the control twice and set the margin above your own spread.

**If it fails.** If no coupon beats the control, keep the settings and record
the span as a limit of this material on this printer: keep bridges shorter,
or support them. If the edges fail while the middles pass, see
[Walls over a Bridge](#walls-over-a-bridge). If one coupon wins, save it as
one change in a new `CANDIDATE` (in the process, if it is a process setting),
check the internal bridges if the fan or speed changed, and print VAL01 again.

**Evidence and limits.** One print: Qidi Plus4, Fiberon PPS-CF10, 0.4 mm,
0.16 mm layers, chamber 50 °C, bridge fan 50 %, bridge flow 0.85, 2026-12-04.
One end was measured per coupon.

| Coupon | Thick external bridges | Bridge speed, mm/s | End gap | Mid gap | Deck at mid | End-referenced sag | Absolute offset |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A (control) | on | 16 | 7.30 | 6.94 | 3.06 | 0.36 | 1.06 |
| B | off | 16 | 7.78 | 7.49 | 2.45 | 0.29 | 0.51 |
| C | on | 30 | 6.59 | 6.69 | 3.21 | −0.10 | 1.31 |
| D | off | 30 | 7.86 | 7.63 | 2.32 | 0.23 | 0.37 |

- End-referenced sag alone would have ranked C, the lowest deck, first
  (−0.10 mm). The real difference was the absolute offset, as on that VAL01,
  and the rule, written on the mid-span gap, caught it.
- B and D beat the control by 0.55 and 0.69 mm and differed by 0.14 mm, under
  the margin, so the single change, B (thick bridges off), was adopted. The
  next VAL01 passed D ([Thick Bridges](#thick-bridges)).
- A photo grade made first ranked them the other way: A and C (thick bridges)
  looked best, with fused, attached strands; B and D worst, with stray loose
  strands under a deck that sagged far less.
- Limits: one printer, one material, one print. Thick bridges went the other
  way for ABS on the same printer. The coupons shared a brim and were
  identified by their position on the plate.

*A second run, stopped* (same printer and coupons, Filamatrix Nylon Kevlar,
bridge fan 50 %, part fan 0 % elsewhere, 2026-12-23). All four decks lifted, and
their raised edges stopped the hot end at Z 10.44, so nothing was measured. By
eye, no coupon beat the control: it was the most intact, both 16 mm/s with thick
bridges off and 30 mm/s with them on dropped strands along the front edge, and
the coupon with both changes split there. The strikes caused an unknown part of
that damage. The bridge settings stayed as they were
([what the lifting decks mean](#fins-to-65-for-stiff-filaments)).

### Keep Bridge Evidence Separate from Normal Cooling

A tall temperature or flow tower may contain occasional bridging, but it does
not replace a bridge-focused artifact. Record the bridge-fan and bridge-speed
overrides separately from the normal part-cooling value.

It is valid to use an aggressive bridge-only fan setting to find the geometry
limit while keeping a lower normal fan value for layer bonding. Do not silently
copy that stress-test fan value into a production profile. After choosing a
bridge setting, confirm it on a representative part at the intended chamber
condition. On that part, also check each bridge layer's **time** and fan
against the layers around it: a bridge setting chosen on a coupon can make one
long, high-fan layer in a stack of short ones.

*Observed (CORE One+ INDX, Push Plastic PC-PBT, 0.4 mm, VAL01, 2026-12-07 to
12-10):* a line that caught a fingernail ran around the base, and around the
separate fit-coupon pins, at one height: Z 4.2, the channel-roof bridge layer.
That layer took about 290 s at 16 mm/s with the bridge fan at 90 %, against
13–31 s at 15 % fan for its neighbours, on every object on the plate. Bridge
fan 90 → 50 % left the line; bridge speed 16 → 32 mm/s (about 170 s) left it
too. The same model passed every check in PCTG on that printer.
A print with every fan off, the bridge fan included, still had it.

*Then the line went away with a brim* (2026-12-13/14). Every print so far had a
brim that stopped about 0.3 mm short of the part. With a 25 mm outer brim at
gap 0 and elephant-foot compensation 0, so that it really touched, the Z 4.2
line was gone.
*Inference (medium confidence):* the line marked where the base lifted a little
while the long layer printed, so it was a holding-down fault that showed at the
slowest layer. A line at one height on every object is a layer-wide event: look
at that layer's time, fan, any pause and chamber changes, and at whether the
brim touches the part
([BRIM01](17-others-tab.md#brim01-layer-1-brim-contact-check)).

Since Preview 7, Tinman warns after slicing about a layer, other than the
first, that takes 120 s or more and at least three times the median of the
five layers below and five above it. The warning names the layer, the times
and any boosted overhang or bridge fan that runs for half the layer or more;
for this layer it read "Layer 21 (Z 4.20 mm) takes about 5m 20s; the layers
around it take about 20s (median of 10). The overhang/bridge fan runs at 90 %
for 4m 51s of it." Its times are the cooling estimate, without acceleration;
its thresholds were chosen from this one print; it does not change the G-code.

## Retraction Purpose

Retraction temporarily relieves or removes material from the nozzle entrance
during travel. It cannot remove moisture, correct PA, or fix an excessively hot
and leaking nozzle by itself.

Tune retraction only after:

- the filament is dry;
- temperature is accepted;
- PA is reasonable;
- travel moves are fast and mechanically reliable;
- the nozzle is clean and not partially clogged.

## Retraction Test

Use **Calibration > Retraction** (default 0 → 2 mm in 0.1 mm steps): two
pillars on a 0.4 mm base, each step above the base a 1 mm band, each band's
length written into the G-code. Since Preview 7 the pillars carry a notch at
the start of every band, every fifth one deeper; count notches. The bottom
band, base included, prints the start length, and the length after the k-th
notch is `start + step * k` (on a tower without notches, band `n` counted from
0 at the base). Builds before 2026-11-21, and OrcaSlicer 2.5.1, made some
bands four layers and others six: read those from the G-code comments, not by
counting millimetres. The notches had not been checked on a printed tower when
this edition was written; details are in
[Running Tinman's Calibration Tests](25-running-tinman-calibrations.md#retraction).

1. Choose a range appropriate to the extruder path and manufacturer guidance.
2. Keep retraction speed fixed while tuning distance.
3. Select the shortest distance that gives the cleanest repeatable result.
4. Refine speed only if needed.
5. Confirm on a model with realistic travel distances and feature sizes.

If strings appear only in the top bands, the tower cannot tell long
retraction from height, heat or time; run the
[short retraction tower](#srt01-short-retraction-tower) before choosing.

Too much retraction can create:

- delayed restart or gaps after travel;
- filament grinding;
- heat-creep or clog risk;
- bubbles caused by drawing air into the melt zone;
- unnecessary wear and print time.

Retraction length lives in the printer's extruder settings. A filament can
override it on **Filament > Setting Overrides > Retraction**. Use the override
when one filament needs its own length: a K2 Plus PCTG profile set 1.0 mm
there and left other filaments on the printer's 1.5 mm.

### When the Tower Never Strings

On fast, modern printers the tower may show no strings at all, even at 0 mm.
Four of the guide's printers showed no strings, or almost none, at any length.
Small pillars print slowly, at the minimum layer time, with very short
travels, so there is little time for ooze. A clean tower at 0 mm does not
prove 0 mm is right.

![A PCTG retraction tower on a CORE One+ INDX after a 0 to 2 mm test: no strings at any length, so the tower could not choose a value. Field photograph from the guide's tuning runs, 2026-11-21; cropped.](../assets/field-tests/indx-pctg-retraction-tower-no-strings.jpg)

When that happens:

- keep the printer or filament maker's value (or the shortest clean band plus
  one step of margin);
- confirm it on a part with real travel distances, such as the seam test in
  [Seams and Surfaces](08-seams-and-surfaces.md). On the INDX, a five-shape
  seam model with about 25 travels per layer showed one fine wisp at
  1.6 mm, which confirmed the value.

### SRT01: Short Retraction Tower

**When and why.** On the retraction tower, length rises with height, so the
longest lengths print last, after the most heat and time. Strings only in the
top bands can come from long retraction or from height, chamber heat or layer
time, and one tower cannot separate them. Tinman's Retraction dialog accepts
only a rising range (end at least start plus one step), so the tower cannot be
turned upside down. A K2 Plus PCTG run met this on 2026-11-25. Run SRT01
whenever a tower strings only in its top bands, before you choose a length
from it.

![On a rising retraction tower the longest lengths print last, at the top, so strings there could come from length or from height, heat and layer time. A short tower over only the stringy range moves those lengths low: on a K2 Plus with PCTG, 1.7 mm and longer still strung, now low on the tower, while 1.3–1.5 mm stayed clean, so the strings followed length. Original diagram, CC BY 4.0.](../assets/retraction-tower-confound.png)

**The model and settings.** **Calibration > Retraction** again, over the
stringy range only: start one or two steps below the first length that
strung, end at the full tower's end, same step, so those lengths print low and
early. On the K2 that was 1.3 → 2.1 mm in 0.2 mm steps: five bands, 5.4 mm
tall, about 5 minutes. Keep filament, process, retraction speed, wipe and
Z hop exactly as on the full tower; the G-code settings block should match
apart from the range.

**Procedure.**

1. On the full tower, note the height where strings start and the lengths
   printed there.
2. Print the short tower over that range and read each band by its length
   (notches on Preview 7 and later, G-code comments on older builds).
3. Compare with the full tower (below), then confirm the length you choose on
   a part with real travels, such as the seam test.

**Pass marks.**

| What the short tower shows | Means | Do |
| --- | --- | --- |
| The same lengths string, now low on the tower | length is the cause | choose a length in the clean range, below the first stringy one, and confirm it on a real part |
| Strings back at the top, at the shorter lengths now printed there, or none at all | height, heat or layer time | leave the length alone; look at chamber temperature, minimum layer time and nozzle temperature |

A length passes when it is clean on both towers and on the confirming part.

**If it fails.** If strings follow height, go back to temperature
([Read the Tower](02-conditioning-and-temperature.md#read-the-tower)) and the
chamber state. If strings grow with length on a setup with wipe and Z hop,
test wipe and Z hop one at a time
([Wipe Changes the Effective Speed](#wipe-changes-the-effective-speed)). If
the confirming part still strings at a length both towers passed, the travels
are the difference: see [Travel, Wipe, and Z Hop](#travel-wipe-and-z-hop).

**Evidence and limits.** K2 Plus with a DXC2 extruder, a Micro Swiss
FlowTech hotend and a CM2 0.6 mm nozzle; retraction 40 mm/s, wipe 1 mm with
70 % retracted before the wipe, Z hop 0.4 mm.

| Filament, date | Tower | Result |
| --- | --- | --- |
| 3D-Fuel Pro PCTG, 2026-11-25 | full, 0.3 → 2.1 mm | 0.3–1.1 mm clean; a few loose strands and a blob at 1.3–1.5 mm; dense strings at 1.7–2.1 mm (Z 7.6–10.4) |
| 3D-Fuel Pro PCTG, 2026-11-25 | short, 1.3 → 2.1 mm | 1.3–1.5 mm clean at Z 0.4–2.4; every band of 1.7 mm or more strung, at Z 2.6–5.4 |
| Push Plastic ABS, 2026-12-07 | ordinary tower only, 0.2 → 2.0 mm | clean to 1.0 mm; strings from about 1.2 mm, densest at 1.6–2.0 mm. No short tower was run |

- Only PCTG ran the short tower. Its strings followed length, not height, from
  about 1.7 mm; the printer's 1.5 mm sat one step below that. A 1.0 mm
  filament override was then confirmed on the seam model, with fewer wall
  hairs than at 1.5 mm and no seam gaps.
- ABS kept 1.0 mm from its ordinary tower alone, which cannot separate length
  from height.
- Longer retraction giving more strings is the reverse of plain ooze. One
  possible mechanism, not verified, is melt drawn back and re-primed through
  the wipe and the hop.
- One short tower, on one extruder and hotend; not yet tried on other
  extruders or materials.

### Wipe Changes the Effective Speed

When wipe is on, Tinman spreads part of the retraction over the wipe move. The
extruder then retracts more slowly than the configured retraction speed. On a
Qidi run this worked out to about 5 mm/s at the extruder for a 30 mm/s
setting. Test retraction with the same wipe settings production uses, and
change wipe and retraction separately.

### Small-Feature Whiskers Are Often Geometry

Fine whiskers on features narrower than about two nozzle widths may not respond
to retraction, temperature or fan at all. A PET-CF run on a 0.6 mm nozzle
tried a 5 °C drop, more fan, retract-before-wipe and a longer retraction with
little gain; switching to a 0.4 mm nozzle removed the whiskers. Size the
nozzle to the smallest feature before tuning retraction for it.

## Travel, Wipe, and Z Hop

- **Travel speed** reduces ooze time but must remain mechanically reliable.
- **Avoid crossing walls/perimeters** can hide strings inside a part at the
  cost of longer travel.
- **Wipe** can reduce material left at a seam, but interacts with PA and
  retraction.
- **Z hop** can avoid collisions, but adds time and may increase ooze or surface
  marks. Use it for a demonstrated need. Cooling and overhang test models are
  one: they are built to curl. A K2 Plus cooling test was struck by the
  toolhead during a travel at 0.4 mm hop and 200 mm/s with avoid crossing
  walls off, and later tests went wrong until the nozzle was replaced (see
  [the K2 worked example](26-worked-examples.md#the-second-detour)).
  Print those models with avoid crossing walls on or a larger hop.
- Z hop's **On surfaces** setting at **Top Only** or **Top and Bottom** makes
  the travels before the first top surface lift or not at random in Tinman
  Preview 8 and older, so two slices of one project can differ there. Treat
  that difference as noise, not a profile change. Fixed in Preview 9 (PR 132)
  and OrcaSlicer 2.5.3.
- **Minimum travel for retraction** decides which short hops retract at all.
  Hops shorter than it neither retract nor wipe; see
  [line-end defects](08-seams-and-surfaces.md#read-repeated-line-end-defects-as-path-evidence).
- **Extra restart/prime** is rarely the first fix for a tuned modern extrusion
  system; it can trade a gap for a blob.

Ordinary travel retraction and tool-change retraction are separate settings.
Qualify them separately on multi-tool printers. A single-tool retraction tower
does not test what happens around a tool change. Before a tool change Tinman
can also insert a wide spiral lift. In Preview 8 and older only **Normal**
Z hop with a prime tower avoids it; newer builds lift straight in more cases
([Audit the Whole Tool Lifecycle](20-profile-integrity-and-experimental-resets.md#audit-the-whole-tool-lifecycle)).

## Diagnose Strings by Shape

| Evidence | First suspects |
| --- | --- |
| Fine hairs everywhere | moisture, temperature, material tendency |
| Thick strings between towers | retraction distance/speed, travel time |
| Strings that get worse as retraction gets longer, at any height | too much retraction for this extruder, wipe and Z-hop combination; confirm with the [short retraction tower](#srt01-short-retraction-tower) |
| Blob followed by string | seam pressure, PA, ooze, wipe |
| Gap after every travel | excessive retraction or insufficient restart |
| Strings only on one side | fan direction, airflow, travel path |
| One string at the end of the print | the final move away from the part, not retraction length |
| Whiskers only on tiny features | nozzle size and geometry |
| Strings and specks only on multi-tool parts | moves before a tool change, many tiny colour visits, the restart after a change; see [Tool Changers with a Nozzle per Tool](16-multimaterial-tab.md#tool-changers-with-a-nozzle-per-tool) |

Once deposited geometry and travel behavior are stable, move to
[Dimensional Accuracy](07-dimensional-accuracy.md).
