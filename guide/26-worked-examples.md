# Worked Examples from Real Tuning Runs

> **At a glance**
> - **Decide:** nothing new: this chapter shows complete runs
> - **Test:** nine real tuning runs on four printers, wrong turns included
> - **Keep:** the lessons, not the numbers

These are nine tuning runs from November and December 2026, on four
printers, using Tinman and this guide. The first four were in the guide's
first editions; the K2 Plus PCTG run now has its ending, and five later runs
follow the printer each was tuned on. Two of them, the INDX PC-PBT and the Qidi
nylon, are not finished. They are told as they happened,
including the wrong turns, because the wrong turns teach the most. The values
belong to those machines; use them as a picture of a finished tune, not as
starting numbers. Each example links to the chapter that explains its lesson
rather than repeating it.

Each run printed one test at a time. The printer's owner cleared every print,
graded the parts from photographs and caliper readings, and approved every
change to a profile.

## Creality K2 Plus, 3D-Fuel Pro PCTG, 0.6 mm

**Setup:** K2 Plus with its multi-spool feeder, 0.6 mm hardened nozzle,
0.24 mm layers, bed 85 °C, chamber 45 °C. Maker's range 250–280 °C.

### The first attempt

The early tests ran out of order and on shifting ground:

- The temperature tower was graded from photographs only and picked 245 °C,
  the coolest band tested: an end band, and below the maker's range.
- The spool's first half was yellow and its second half orange. Temperature
  and MVS were set on the yellow half; PA, flow, retraction and four cooling
  tests ran on the orange half.
- Four cooling and bridge tests (fan, chamber heater, bridge flow) followed,
  before temperature and MVS were confirmed. Bridges kept sagging; a small pin
  meant to show bonding broke differently in identical prints.
- Nobody had written down what "good enough" meant.

After the fourth cooling test the owner called a halt: the tests weren't
showing progress, so it was time to go back to basics.

### The restart

| Step | Test | Result | Kept |
| --- | --- | --- | --- |
| 0 | Pass marks written down (bonding, stringing, bridges) | - | - |
| 1 | New roll dried about 65 °C for 6–8 h; feeder desiccant replaced; nozzle cleaned | - | - |
| 2 | **Temperature** 280 → 240 °C | stringing and bridge sag rise steadily with temperature; pins strong in every band | 245 °C |
| 3 | **Max flowrate** 20 → 45 mm³/s | onset 34.5–38.5 mm³/s (measured heights 29–37 mm) | MVS 32 confirmed |
| 4 | **PA Pattern** 0.016 → 0.036 at 33/62/82 mm/s, 1200/3600 mm/s² | no too-high sign; tips match from about 0.026 | PA 0.026 |
| 5 | **Flow ratio, YOLO (Perfectionist)** around 0.9476 | all coupons felt alike, slightly rough | flow 0.9476 |
| 6 | Cooling model plus a new bridge piece | stopped three times by printer faults; not graded yet | open (see the second detour) |

Steps 2–5 confirmed the profile instead of changing it, so no new revision was
made: the profile stayed at r10. That is a good outcome, not a wasted day:
the values had been right; the evidence for them had not.

### The second detour

The run then left the guide's path a second time, at the same step.

- **A collision changed the hardware.** During one of the cooling-model
  attempts (2026-11-21), the toolhead hit the part on a travel move with a
  0.4 mm Z hop. The toolhead cover came off and was refitted; it then leaked
  part-fan air at the front, unnoticed, until 2026-11-27.
- **A damaged nozzle hid the temperature trend.** Afterwards every print had
  hairs and blobs, and a temperature tower showed no trend at all. The same
  G-code on a new 0.6 mm nozzle tracked temperature again
  ([Conditioning and Temperature](02-conditioning-and-temperature.md#common-misreads)).
- **The other values held on the new nozzle.** Temperature (245 °C), the MVS
  onset, PA and flow all repeated. A short retraction tower showed that the
  strings followed long retraction (from about 1.7 mm), not height
  ([SRT01](06-cooling-and-retraction.md#srt01-short-retraction-tower)): r11 is
  r10 with retraction 1.0 mm.
- **The cooling model was never rerun.** The Benchy's curled bow was tested
  on a cut boat instead
  ([chapter 24](24-benchy-inspection-and-measurement.md#cut-benchy-test-a-fix-on-the-defect-band-only)),
  and that result was never saved.
- **VAL01 on r11 failed D and G** (2026-11-26): the channel bridge collapsed
  at the profile's 40 % bridge fan, and the base flared 0.57 mm per side over
  about 1.1 mm of height.
- **Six custom bridge plates followed in four days**, with two to four
  settings side by side on each: bridge fan, bridge speed and flow, thick
  bridges, an extra bridge layer, first-layer height, layer height, a side
  fan, infill order, wall count on the bridge layer, and a chamber limit. The
  toolhead cover and the chamber control changed under them, every fix lived
  only in project and object overrides, and none went back to VAL01.

The plates did establish three things: the cover leak (the same G-code sagged
1.16 mm over 40 mm with the leak and 0.49 mm with it taped); a 90 % bridge fan
closes the 40 mm deck; and with six walls the deck's edges are mid-air wall
loops that no bridge setting joins
([Validation](09-validation.md#if-a-check-fails)). The owner then stopped the
series.

### Back on the path: r12 and release

A plan written on 2026-11-29 took the run back to the guide:

| Step | What was done | Result |
| --- | --- | --- |
| Stop | no more custom plates; one change per print | – |
| Decide | the 6-wall process is the release process; a D limit for 0.6 mm and 0.24 mm layers, written before printing ([Validation](09-validation.md#limits-written-for-other-setups-and-materials)); the chamber held at 50 °C by a printer macro | – |
| Save | only measured values: filament r12 (r11 plus 90 % overhang, bridge and internal-bridge fan, side fan 50 %, chamber hold) and a new process generation (first layer 0.20 mm, thick bridges, elephant-foot compensation 0.5 mm over 5 layers from [FOOT01](07-dimensional-accuracy.md#foot01-elephant-foot-blocks), polyholes plus 0.08 mm hole compensation from [HOLE01](07-dimensional-accuracy.md#hole01-four-hole-bars)) | reload check passed |
| Validate | one VAL01 v2, sliced fresh from the saved presets | A–H pass: channel sag 0.21 mm, lintel 0.32 mm, no flare, tightest sliding pin Ø7.9; pinholes on tops made only of wall loops accepted as a written limit |
| Release | the owner's OK; resliced VAL01 identical to the printed one | `TUNED` r12, 2026-11-30 |

The plan's last rule was new to the guide: if the same check fails twice,
stop, and either accept the limit or change the process. It is now
[The Stop Rule](09-validation.md#the-stop-rule).

After the release, a TUNED confirmation Benchy had a smooth bow where the
run's first boat had curled
([Validation](09-validation.md#tuned-confirmation-benchy)). New toolhead
covers were fitted on 2026-12-01. An overhang-fan test at 60, 80 and 100 %
([OVH01](06-cooling-and-retraction.md#ovh01-overhang-fan-bands-in-one-print)) printed the 30–55° fins
alike at all three; 90 % stayed, because the same setting also drives the
external-bridge fan. VAL01, reprinted with identical G-code on a new roll,
passed A–H again.

### Value chain

| Revision | Change |
| --- | --- |
| r3 | MVS 58 (from a test on an earlier, undried spool at 280 °C) |
| r4 | PA 0.032 (from a tower that detached partway) |
| r6 | flow 0.97185 (Pass 1 and Pass 2) |
| r7 | new dry spool: 255 °C, MVS 32 |
| r8 | 245 °C |
| r9 | PA 0.026 |
| r10 | flow 0.9476 (YOLO, confirmed by the restart) |
| r11 | retraction 1.0 mm, as a filament value (the machine preset's 1.5 mm left more hairs on real travels) |
| r12 | overhang, bridge and internal-bridge fan 90 %, side fan 50 %, chamber held at 50 °C; with a new process generation. `TUNED` 2026-11-30 |

### What to take from it

- An end-band temperature, a color change mid-spool and missing pass marks
  each cost prints. All three are rules in this guide; the run broke them
  before it followed them.
- A PA tower at one forced speed and a PA Pattern at production speeds
  disagreed. The pattern at production conditions decided.
- A YOLO result was first recorded as a multiplication; the arithmetic is
  addition. See [Flow Ratio](05-flow-ratio.md#run-the-coupons-in-tinman).
- The printer stopped jobs for its own reasons many times: probe connection
  drops, feeder empty-print detection, a Z-tilt check. None were filament
  results, and each was logged and reprinted unchanged.
- The second detour cost more than the first. Three things together caused
  it: custom plates with several settings each, in place of "one change,
  VAL01 again"; values held only in project overrides; and no limit written
  for the run's own nozzle and layer height. From 2026-11-21 to its release
  the PCTG run took about 24 prints; the whole ABS run that followed on the
  same printer took 13 (below).
- A leaking toolhead cover dominated every bridge result for a week. After
  any hardware change, reprint the last graded file unchanged before you
  compare settings.

## Creality K2 Plus, Push Plastic ABS, 0.6 mm

**Setup:** the same K2 Plus, nozzle and released 6-wall, 0.24 mm process as
the PCTG run, unchanged; bed 100 °C, chamber held at 50–54 °C by a vent
macro. The first `CANDIDATE` took its values from other printers' tuned ABS
profiles. December 2026, 13 prints.

| Step | Test | Result | Kept |
| --- | --- | --- | --- |
| 0 | Pass marks written; r1 from other printers' values | – | – |
| 1 | 3DBenchy | foundation pass; strings, blobby lettering | – |
| 2 | Temperature 265 → 225 °C | a pitted surface that grew with heat from 245 °C; 225–240 °C clean | 240 °C, the hottest clean band, for functional parts |
| 3 | Max flowrate 20 → 50 mm³/s | no defect to the top | MVS 45, "not reached" |
| 4 | PA Tower 0 → 0.10 | too high from about 0.064; no lower bound | a window of 0–0.060 |
| 5 | PA Pattern 0 → 0.06 | knobs at 0–0.010, sharp from 0.020 | PA 0.025 |
| 6 | Flow ratio, YOLO | a raised ring from 0.99; open grooves at 0.92–0.96 | flow 0.97 |
| 7 | Cooling model, overhang and bridge fan 60 → 80 % | 40 mm mid-span unchanged; 65–70° fins curl at both | 60 % |
| 8 | Retraction 0.2 → 2.0 mm, an ordinary tower | clean to 1.0 mm; strings from about 1.2 mm, densest at 1.6–2.0 mm | 1.0 mm |
| 9 | Seams | aligned; fine hairs, moisture suspected | – |
| 10 | Dimensional accuracy (DIMS01) | fitted 99.63–99.65 %; holes within 0.08 mm | Shrinkage (XY) 99.6 % confirmed |
| 11 | VAL01 v2 | A–H pass at the first attempt: channel sag 0.18 mm, lintel 0.10 mm | `TUNED` r04, 2026-12-10 |

- **Borrowed values were a fair start, not a result.** Flow and shrinkage
  from the other printers held; PA did not (0.035 borrowed, 0.025 measured).
- **The clean path was short.** With the guide's order, pass marks and the
  0.6 mm D limit written before the first print, and one change per print, a
  second filament on this printer and process took 13 prints and passed VAL01
  first time.

## Prusa CORE One+ INDX, 3D-Fuel Pro PCTG, 0.4 mm High-Flow

**Setup:** CORE One+ with an eight-tool INDX changer, all 0.4 mm high-flow
nozzles, tuned on one tool. Smooth PEI, bed 85 °C. A brand-new printer.

The run started with a baseline Benchy, then followed the guide's order. Two
early surprises were machine problems, not filament problems: repeated bed
leveling failures came from a wrong rear bed stop fitted during the build, and
a partly clogged nozzle moved the work to the second tool.

| Step | Test | Result | Kept |
| --- | --- | --- | --- |
| Baseline | 3DBenchy | clean walls, overhangs and text; fine hairs; flat top ridges | accepted |
| Temperature | 270 → 240 °C | 250 °C: straight overhang lip, clean bridge, light stringing; cooler bands sag | 250 °C |
| Max flowrate | 10 → 30 mm³/s | gaps on straight walls from 21 mm = 20.5 mm³/s | MVS 19 (r3) |
| PA Tower | 0 → 0.1 | corners read 0.062 and 0.068; a faint line partway up | inconclusive |
| PA Tower | 0.040 → 0.090 | corners clean at different heights, 0.052–0.065 | inconclusive |
| PA Tower, chamber pre-warmed | same | single clean reading, no line | PA 0.055 (r5) |
| Flow ratio, YOLO | 0.95 → 1.05 | no coupon felt different from the others | flow 1.00 |
| Cooling model | bridges 10–40 mm, fins to 70 deg | all bridges pass at 90 % bridge fan; overhangs clean to 65 deg; pin snaps clean | - |
| Cooling model, max fan 15 % | one setting changed | geometry the same; pin still snaps clean on layers both prints ran at minimum fan | inconclusive |
| Pins only, max fan 15 % | short layers so the fan limit applies | all three 3 mm pins bent before they broke | max fan 15 % (r6) |
| Retraction | 0 → 2 mm | no strings at any length | kept 1.6 mm |
| Dimensions | frames 120/80/40 mm, holes 3–10 mm | same-sign 0.4 % error in X and Y | Shrinkage (XY) 99.6 % (r7) |
| Dimensions, confirm | same model on r7 | 120 mm frame within 0.10 mm | no change |
| Seams and surfaces | five shapes | narrow seams; beads along every top edge from Monotonic Line | A/B under way |

The chamber result is the one to remember. The printer's chamber fans switched
on partway through the first towers, when the chamber passed its target, and
every corner reading changed at that moment. Warming the chamber first and
keeping its fans off gave a single, clean reading. The profile now asks the
printer to warm the chamber before printing.

With Monotonic top surfaces, r7 passed
[VAL01](09-validation.md#val01-functional-bracket-and-fit-coupon), the
representative part, on 2026-11-21. It was released the same day as
`TUNED - 3D-Fuel Pro PCTG - CORE One+ INDX 8T 0.4 HF - r7`, with the values
unchanged, and the candidate was retired.

Three days later the profile became r8: r7 plus one flag (**Don't slow down
outer walls**), saved straight as `TUNED` on the grade of a production part,
without a new VAL01. Within days it was printing on other toolheads, at
0.10 mm layers and in multi-tool jobs of up to 13.5 hours, none of which the
validation had covered. Chapter 09 now treats a change to a `TUNED` profile as
a new candidate, and asks for the validated scope in the notes (see
[Name, Version and Promote](09-validation.md#name-version-and-promote)).

## Prusa CORE One+ INDX, Push Plastic PC-PBT, 0.4 mm High-Flow

**Setup:** the same printer, one tool (tool 2, later tool 7). Push Plastic
PC-PBT, unfilled, dried at 65 °C for 4 h. Smooth High Temp plate; bed
110 °C, later 115 °C; chamber warmed to 40 °C, then held at
55 °C. The first profile was built from the printer's generic ABS template,
the maker's data sheet and the printer maker's own PC-blend profile. December
2026. **Still `CANDIDATE` r7 on 2026-12-23**, with VAL01's G and H open.

| Step | Test | Result | Kept |
| --- | --- | --- | --- |
| Baseline | 3DBenchy, tool 1 | the tool's nozzle was already known to be partly clogged | invalid baseline |
| Baseline | 3DBenchy, tool 2 | complete; light wisps, faint hull lines, a grainy cabin front | accepted |
| Temperature | 265 → 240 °C | stringing and graininess rise from 255 °C; 240–250 °C alike | 250 °C (the maker's preferred value; 240 °C is below the maker's minimum) |
| Bond check | bars at 250 °C | cancelled; not repeated | – |
| Max flowrate | 10 → 30 mm³/s at 250 °C | onset at 19 mm³/s | MVS 17 (about 0.9, a structural margin) |
| PA Tower | 0 → 0.1 | smooth corners from 0.054 to 0.068 | a band |
| PA Pattern | 0.054–0.068 at 200 mm/s only | all sharp | PA 0.054 |
| Flow ratio, YOLO | 0.95–1.05, then 0.90–1.00 | best at the low end, then build-up from 0.95 | flow 0.94 |
| Retraction | 0 → 2 mm | no strings | kept 1.0 mm |
| Cooling and bridges | bridge fan, flow, then speed, one per print | bridge speed 16 mm/s halved the 40 mm sag | bridge fan 90 %, flow 0.9, speed 16 mm/s |
| Dimensions | DIMS01, first prints | rough tops, then loops on tool 2, then an adhesion failure | – |
| Dimensions | DIMS01 on tool 7 | the 120 mm frame lifted; without it, both axes fitted −0.7 % | Shrinkage (XY) 99.3 % |
| Dimensions | DIMS01 at 99.3 %, bed 115 °C, 5 mm outer brim | scale 1.0009 in X and 1.0005 in Y; holes within 0.03 mm | 99.3 % confirmed |
| Seams | Tuning Guide tests > Seams | narrow seams, sharp corners | accepted |
| VAL01 v2 | ten finished prints: fans, warm-up, bed and bridge speed one at a time, then a brim that touches, then a slow cool | A–F pass; G fails at 0.356 mm at best; H not graded again | still `CANDIDATE` |

What it adds:

- **The order worked through chapter 08.** A high-shrink material then failed
  at VAL01 for warping reasons the coupons had not shown. The sequence of
  one-change reprints, and why G is graded before H, are in
  [Validation](09-validation.md#if-a-check-fails).
- **Bridges:** once the fan was at 90 %, bridge speed was the lever. The
  internal-bridge settings follow the external ones by default, so saving a
  bridge result also changed the bridge layer under the tops
  ([Cooling and Retraction](06-cooling-and-retraction.md#bridge-controls)).
  On VAL01 the same slow bridge made one layer take about 5 minutes at 90 %
  fan.
- **PA Pattern:** speeds typed into the pattern's dialog were not capped by
  the filament's MVS. An audit of the first slice found two of its three
  speeds above the flow onset, so the pattern was run at 200 mm/s only.
  Tinman caps them since Preview 7 (PR 85); see
  [Pressure Advance](04-pressure-advance.md).
- **Dimensions:** a frame that lifted off the plate made X and Y look
  different in the fit (X −0.4 %, Y −0.7 %). Fitted without that frame, both
  axes agreed at −0.7 %, and the next print at 99.3 % held
  ([Dimensional Accuracy](07-dimensional-accuracy.md)).
- **The bond check was cancelled and not repeated**, so when H failed there
  was no bonding baseline to compare with.
- **The brim had never touched the part.** Eight VAL01 prints looked for the
  cause of the lift in fans, heat and speed. The brim gap and the elephant-foot
  compensation together had kept the brim 0.3 mm away the whole time. Setting
  both to 0 did more than most of the earlier changes, and it could have been
  seen on layer 1 of the first preview
  ([BRIM01](17-others-tab.md#brim01-layer-1-brim-contact-check)).
- **Then the run reached the printer's limit.** With the part held flat, the
  remaining lift appeared only when it came off the plate, and a slow cool did
  not change it. More prints of the same kind would not have helped; the choices
  left are about the chamber, annealing, the material or a written limit
  ([Polycarbonate and PC Blends](10-material-families.md#polycarbonate-and-pc-blends)).

## Qidi Plus4, Elegoo PET-CF

**Setup:** Qidi Plus4 with a hardened 0.6 mm nozzle, later a 0.4 mm one;
bed 100 °C, chamber 50 °C; filament dried and printed from a heated dry box.

### Foundation first

An earlier series had already "tuned" this filament: a temperature, a PA and a
flow ratio of 1.137. A review found the first layer printing far too thick
(coupons sliced at 0.30 mm measured 0.45–0.66 mm), because plastic left on
the nozzle after the purge made the probe set zero 0.3–0.4 mm high, very
repeatably. Every value from that series was marked invalid. A nozzle wipe
while cooling, and a start-code gate that stops the print when the probe reads
outside a window, fixed the foundation. Then tuning began again.

### The tune (0.6 mm)

| Step | Result | Kept |
| --- | --- | --- |
| Temperature, 285 → 260 °C | 260 °C fails, 265 °C marginal, 270–285 °C equal | 275 °C |
| MVS ramp to 21 mm³/s | no defect anywhere | MVS 19 (a floor) |
| PA tower 0 → 0.080 | no visible difference | PA 0 |
| Flow patches by caliper | top closes toward 1.04; parts keep growing above | flow 1.04 |
| Cooling | overhang fan 100 % fixed curl; bonding survived | overhang fan 100 % |
| Bridges, deck thickness | bridge flow 0.9 at 16 mm/s gave the best deck; faster was worse | bridge flow 0.9 |
| Retraction | no strings at any band | 0.4 mm |
| Dimensions, 70/45/20 mm | constant +0.27 mm outside | XY contour -0.13 mm |
| Seams 0/15/30 % | no visible seam at any setting | 15 % |

Validation on a real part then found fine whiskers on every feature narrower
than about two nozzle widths. A 5 °C drop, more fan, retract-before-wipe and
longer retraction all failed to clear them; a 0.4 mm nozzle did. The 0.4 mm
profile reuses the 0.6 mm filament values with MVS capped at 10, recorded
as inherited.

### Supports on the real part

Calibration prints had no supports. The validation part, a frame with many
holes and ledges, needed them, and getting them right took four process
revisions:

| Revision | Support interface | Result |
| --- | --- | --- |
| r03 | tree supports, 0.2 mm gaps | very hard to remove (a per-object override in the project made it worse) |
| r05 | concentric interface, three layers | came off easily, but each tree tip left a swirl |
| r06 | normal supports, rectilinear interface, support ironing on | clean underside where it came off, but the ironed interface fused to the part |
| r07 | as r06 without ironing; interface spacing 0.2 mm, top gap 0.2 mm; support-interface fan 100 % | a clear improvement: easy removal, clean underside |

![The same PET-CF frame after three support settings: r05 concentric interface (swirls under every tree tip), r06 ironed solid interface (fused to the part), r07 spaced rectilinear interface with 100 % interface fan (clean). Field photographs from the guide's tuning runs, 2026-11-19 and 2026-11-20; cropped and labeled.](../assets/field-tests/qidi-pet-cf-support-interface-r05-r07.jpg)

The released pairs are filament r14 with process r25 for 0.6 mm, and
filament r02 with process r07 for 0.4 mm. The revision numbers differ
because filament and process revisions count separately.

## Qidi Plus4, Push Plastic ABS, 0.4 mm

**Setup:** the same Qidi Plus4 with a 0.4 mm hardened nozzle; one filament
box slot; chamber heated to 50 °C with a 10-minute soak; Nano Polymer on the
plate. Process: 0.16 mm layers, 6 walls. 2026-11-21 to 11-26.

| Step | Test | Result | Kept |
| --- | --- | --- | --- |
| 1 | Baseline block and 3DBenchy | slight lift at a 105 °C bed; bridges and overhangs weak at 60 % fan | bed 110 °C; overhang and bridge fan 90 % |
| 2 | Temperature 255 → 215 °C | gloss and overhangs changed with temperature | 245 °C first layer, 240 °C after |
| 3 | Max flowrate 8 → 30 | first hole at 21.8 mm³/s | MVS 19.5 |
| 4 | PA Tower, then PA Pattern | tower frosted from 0.066; pattern crisp at 0.035–0.05 | PA 0.04 |
| 5 | Flow ratio, YOLO | −0.02 to +0.01 alike | flow 0.97, the middle of the band |
| 6 | Retraction 0 → 2 mm | no strings at any length | 0.8 mm |
| 7 | Dimensional frames | scale 0.9979, no constant offset | 99.8 %, reverted to 100 % after VAL01 |
| 8 | Seams | pass | – |
| 9 | VAL01 v2, r05 | failed A (the base 0.25–0.33 mm large) and D (dropped strands) | 100 %; thick bridges on |
| 10 | VAL01 v2, r06 | A–H pass | `TUNED` r06, 2026-11-26 |
| 11 | TUNED confirmation Benchy | 59.98 × 31.06 × 47.96 mm | – |

What it adds:

- **A frame result close to 100 % needed a dense part to confirm it.** The
  frames fitted 0.9979; on VAL01 that over-corrected the dense base. At 100 %,
  both VAL01 and the confirmation Benchy came out within 0.06 mm
  ([Dimensional Accuracy](07-dimensional-accuracy.md)).
- **Thick bridges decided D.** Off, the channel deck dropped strands; on, the
  same deck held, 3.90 mm at mid-span against 4.00
  ([Cooling and Retraction](06-cooling-and-retraction.md#bridge-controls)).
  The PPS-CF run below found the opposite.
- **The process was copied from the tuned PET-CF process**, and carried its
  XY contour compensation of −0.13 mm. The ABS frames showed no constant
  offset, so it was set to 0. Check every inherited size value when you copy
  a process.
- **The first VAL01 was sliced with supports** and cancelled during the heat
  soak ([Validation](09-validation.md#tuning-prints-and-validation-prints)).
- **The same brand's ABS tuned differently here than on the Snapmaker U1**
  (below): PA 0.04 against 0.026, and shrinkage 100 % against 99.6 %, in a
  different colour on a different printer.

## Qidi Plus4, Fiberon PPS-CF10, 0.4 mm

**Setup:** the same printer and process family. Dried at 100 °C for 8 hours,
then fed from a 65 °C dry box with the filament box bypassed; bed 90 °C;
chamber 50 °C. The plate changed to a carbon-fibre plate and a new probe was
fitted between the dimensional and seam steps. The first profile came from
the CORE One L+ run on the same filament. 2026-11-28 to 12-06.

| Step | Test | Result | Kept |
| --- | --- | --- | --- |
| 1 | 3DBenchy at 345 °C | 60.13 mm long, 48.05 mm high; arch tops sag at fan 0 | – |
| 2 | Temperature 355 → 315 °C, with bond pins | pins weak at 315–330 °C, strong from 335 °C | 340 °C, one step above the boundary |
| 3 | Max flowrate 5 → 25 | a lasting colour change at 19.25 mm³/s, pinholes later | MVS 17 |
| 4 | PA Tower 0 → 0.1 | flat; fibre texture | kept 0.020 |
| 5 | Flow ratio, YOLO, twice | 0.90–1.00 all clean on the second pass | flow 0.95 |
| 6 | Cooling plate at 20, 50 and 80 % fan | 80 % worst | bridge fan 50 % |
| 7 | Retraction 0 → 2 mm | no strings | 0.7 mm |
| 8 | DIMS01, as printed and annealed | proportional and constant error | 100.4 % and contour −0.03 mm; an annealed twin at 100.2 % |
| 9 | Seams | pass | – |
| 10 | Bridge A/B coupons | thick bridges off best | process r2 |
| 11 | VAL01 v2, r5 to r7 | r5 openings low end to end; r6 the wall 0.01 mm over; r7 A–H pass | `TUNED`, 2026-12-06 |

What it adds:

- **Temperature came from bonding, not looks.** The bond pins set the floor,
  and the profile runs one step above it
  ([Conditioning and Temperature](02-conditioning-and-temperature.md)).
- **The MVS onset was a change of colour,** before any hole in the wall
  ([Volumetric Flow](03-volumetric-flow.md)).
- **PA showed no trend**, as with PET-CF: fibre texture hides small
  differences, so the inherited value was kept.
- **More fan made bridges worse.** With thick bridges on, both openings on
  VAL01 r5 sat 0.8–0.95 mm low from end to end while the end-referenced sag
  was only 0.03–0.04 mm. Turning thick bridges off was the lever. On the A/B
  coupons, photographs ranked the bridges backwards: the thick ones looked
  best and measured worst. See
  [Validation](09-validation.md#pass-marks) for the two sag numbers.
- **Size came from the part, not the frames alone.** VAL01 needed 100.4 % and
  a small negative contour to put both the base and the wall on size. The same
  filament had measured 99.96 % on the CORE One L+: size values don't carry
  between printers ([Dimensional Accuracy](07-dimensional-accuracy.md)).
- **Annealed parts have their own twin profile.** It was released from
  before-and-after measurements without a VAL01 of its own, by the owner's
  decision: an exception to the guide's rule, not a model
  ([ANNEAL01](07-dimensional-accuracy.md#anneal01-annealed-twin-profile)).

## Qidi Plus4, Filamatrix Nylon Kevlar, 0.4 mm

**Setup:** the same printer, a new 0.4 mm hardened hot end, 0.16 mm layers.
`PAKV`, a nylon filled with Kevlar fibre. Bed 105 °C, then 100 °C; chamber
50 °C. The first profile was the one tuned for this filament on a CORE One L+.
2026-12-14 to 12-23. **Still `CANDIDATE` r7.**

| Step | Test | Result | Kept |
| --- | --- | --- | --- |
| Baseline | 3DBenchy | the first finished print came with a split hot end and a ruined fan duct, so it was not graded; hot end replaced, printer re-tuned, Benchy repeated | accepted |
| Temperature | 270 → 245 °C, with bond pins | two starts stopped by the probe, one print lost adhesion near its end, then complete on a cleaned plate with adhesive. Pins strong everywhere; 270 °C strung and blobbed | 250 °C |
| Max flowrate | 4 → 24 | gaps from 19.79 mm = 13.9 mm³/s | MVS 12.5 |
| PA Tower | 0 → 0.1 | cleanest at 29.44 mm | PA 0.056 |
| PA Pattern | 0.040–0.072 at 30 and 60 mm/s | four starts stopped before layer 1; then every chevron clean | 0.056 confirmed |
| Flow ratio, YOLO | 0.93–1.03 | closed tops from 0.96 to 0.99, rings from 1.01 | 0.99 |
| Cooling and bridges | overhang and bridge fan 20 %, then 50 % | 20 % curled the 55° fin; 50 % clean to 55°. Both prints shifted at the deck tops; 40 mm bridge not gradable | 50 % |
| Retraction | 0 → 2 mm | no strings | kept 0.8 mm |
| DIMS01 | all compensation off | scale 1.0002, offset 0.027 mm; small holes 0.12–0.15 mm small | XY 100 %, Z 99.6 % |
| Seams | five shapes | narrow seams, at most fine hairs | accepted |
| VAL01 v2 | r7 | D and F fail: the 40 mm deck dropped its strands | still `CANDIDATE` |

What it adds:

- **Most failed starts were the printer, not the filament.** Seven jobs stopped
  before their first layer between 2026-12-16 and 12-18, each for a probing or
  start-macro reason. None of them says anything about nylon. Keep such events
  in the log, but out of the filament's results
  ([Read a Probe Gate](01-foundations.md#read-a-probe-gate-across-attempts)).
- **A spoiled coupon leaves its question open.** Twice the cooling plate shifted
  close under its deck tops, and the 40 mm bridge went ungraded. The run
  moved on with the 10–30 mm results, and VAL01 then failed on exactly 40 mm. A
  small coupon with only the missing span would have cost about three hours
  ([BAB01](06-cooling-and-retraction.md#bab01-bridge-ab-coupons)).
- **Equal shifts in X and Y point to one motor.** The plate moved 5.71 mm in both
  axes. On a CoreXY machine that is one motor losing steps, usually from hitting
  something.
- **A cause that fits is not yet proven.** The shifts were first put down to the
  failed 70° fin. Then bridge coupons with no fins hit the nozzle at nearly the
  same height, which points to lifting deck edges
  ([Fins to 65°](06-cooling-and-retraction.md#fins-to-65-for-stiff-filaments)).
- **Another printer's sizes did not carry over.** The CORE One L+ shrinkage value
  was about 1 % wrong here, the same lesson as PPS-CF.

## Snapmaker U1, Push Plastic ABS, 0.4 mm

**Setup:** Snapmaker U1, four 0.4 mm toolheads, tuned on one; bed 100 °C,
heated chamber 50 °C, textured PEI.

| Stage | Test | Result | Revision |
| --- | --- | --- | --- |
| 1 | Benchy | no warp, clean overhangs; mild stringing; hull 1.25 % short | r01 (240 °C, MVS 20) |
| 2 | Temperature 250 → 225 °C | stringing the same in every band; 225–230 °C matte | keep 240 °C |
| 3 | Max flowrate 8 → 30 | no limit to 31 mm³/s | MVS 26 (r02) |
| 4 | PA Pattern 0.010 → 0.040 at three speeds, two accelerations | sharpest 0.024–0.028 | PA 0.026 (r03) |
| 5 | Flow ratio, YOLO | best coupon at the low end, -0.05 | flow 0.95 (r04) |
| 6 | Flow ratio, YOLO again, centred on 0.95 | raised ring above 0.95 | 0.95 confirmed |
| 7 | Retraction 0.2 → 2.0 | no strings from 0.3 to about 1.5 mm | keep 0.8 mm |
| 8 | Cooling model | bridges pass; fins clean to 55 deg; 70 deg fails | overhang fan 70 % (r05) |
| 8b | Fins again | 70 deg fins print full height | - |
| 9 | Dimension stack | same-sign proportional error in X and Y; holes not a constant error | Shrinkage (XY) 99.60 % (r06) |
| 10 | Seams and surfaces | judged nearly perfect | `TUNED r06` |

Two Tinman lessons came out of this run. The Max flowrate test was built
while a different filament was open for editing, so the ramp was capped at
the printing filament's own limit and had to be corrected by post-processing
the G-code. And because the test objects start on filament 1,
every test had to be moved to the fourth slot before slicing. Both are now
covered by [the safe recipe](25-running-tinman-calibrations.md#the-safe-recipe);
since Preview 8 (PR 107) the Calibration menu's tests print from the slot of
the filament opened for editing.

The run then built a faster "Quality" process on the tuned filament, about
half the print time of the original process, and checked it with the same
dimension stack and seam test: the dimensions stayed within about 0.1 mm of
the slower process and the seams were as clean. Reusing the stage 9 and stage
10 test models as acceptance tests for a new process is a cheap, honest check.

## What All Four Runs Had in Common

These are the four November runs of the guide's first editions.

- **Every one found a foundation or machine problem first**: a soft bed under
  load, a wrong bed stop, plastic on the nozzle, a filament feeder pausing
  layer one. Fixing those mattered more than any filament value.
- **Several tests "failed" by showing nothing**: flow coupons that all felt
  the same, a PA tower with no change, retraction towers with no strings. Each
  of those was a result, and the right response was to keep the current value
  and move on.
- **The same filament tuned differently on every printer.** 3D-Fuel Pro PCTG
  ran at 245, 250, 250 and 255 °C on four machines, with MVS from 19
  to 32 and PA from 0.026 to 0.055.
- **Written pass marks and one change per print** were what finally made each
  run converge.

## What the Later Runs Added

The five later runs in this chapter, and the second half of the K2 Plus PCTG
run, tested the end of the path more than the start: VAL01, promotion and the
decision to stop. VAL01 results from every run, the CORE One L+ runs
included, are in [Validation](09-validation.md#field-results).

- **VAL01 found what the coupons didn't.** Every run reached VAL01 with its
  coupons passed, and five still failed it at least once: a collapsed channel
  and a flared base (K2 Plus PCTG), a frame scale that over-corrected a dense
  base (Qidi ABS), openings that sat low with thick bridges on (Qidi PPS-CF),
  a base that curled on a high-shrink material (INDX PC-PBT), and a 40 mm
  bridge no coupon had graded (Qidi nylon).
- **One change per VAL01, and a stop rule.** The runs that went from a failed
  VAL01 to a pass made one change, saved it, and printed VAL01 again. The one
  that tested many changes on custom plates spent four days and did not pass
  until it went back to that
  ([The Stop Rule](09-validation.md#the-stop-rule)).
- **Limits written for the setup.** The 0.6 mm nozzle with 0.24 mm layers
  needed its own bridge and top limits, written before printing; so did two
  CORE One L+ materials
  ([Validation](09-validation.md#limits-written-for-other-setups-and-materials)).
- **Promotion is part of the test.** A preset saved as a child, a project copy
  saved into the library, and a quit that saved test values each put the
  wrong values, or the wrong printers, into a saved preset. Each was found by
  reloading or by checking the files. Chapter 09 now makes those checks part
  of promotion, and ends with the
  [TUNED confirmation Benchy](09-validation.md#tuned-confirmation-benchy).
- **A second filament on a tuned printer and process was quick.** The K2 Plus
  ABS run took 13 prints and passed VAL01 first time. The Qidi PPS-CF run
  started from another printer's profile and still measured every value
  again; its size values came out different.
