# Diagnostic Matrix

Use this table to select the first controlled experiment. It does not replace
inspection of the machine baseline. Where a row names a test or a check, the
link goes to the section that describes it.

| Symptom | First suspects | Check next | Avoid changing first |
| --- | --- | --- | --- |
| Open top channels, clean walls | top flow, top width, top speed | shell thickness, infill support | axis scale |
| Rough ridged top everywhere | global/top flow high | PA, first-layer carry-through | shrinkage |
| Thin or missing lines at high speed | MVS, temperature, partial clog | extruder grip, spool drag | dimensional compensation |
| Consistent under-extrusion at all speeds | flow ratio, diameter, obstruction | rotation distance, nozzle | cooling alone |
| A feature flow ratio is set, but that feature prints at the global flow | **Set other flow ratios** is off | E per mm in the G-code ([Feature-Specific Flow](05-flow-ratio.md#feature-specific-flow)) | that feature's ratio |
| Weighed print differs from the estimate by a fixed percentage | used filament compensation scales the estimate; tower or purge left off the scale | mass from the G-code's commanded E ([Gravimetric Method](03-volumetric-flow.md#gravimetric-extrusion-method)) | flow ratio |
| Bulged non-seam corners | PA low | acceleration, wall order | global flow alone |
| Starved approach to corners | PA high | flow transitions, MVS | retraction alone |
| PA test shows only a too-high or only a too-low boundary | range or speed doesn't reach the other side; tower ran at an old MVS | PA Pattern at production speeds ([When Only One Side Shows](04-pressure-advance.md#when-only-one-side-shows)) | PA to 0 or to the range end |
| PA Pattern blocks look identical, or a notice lists lowered speeds | pattern speeds above the MVS, lowered to one value (Preview 7 and later) | speed × line width × layer height against the MVS ([PA Pattern](04-pressure-advance.md#pa-pattern-choose-the-value-at-production-conditions)) | the MVS |
| One vertical scar | seam transition | PA, retraction, wipe, gap | whole-model flow |
| Seam changes move or spread a broad defect | tool/nozzle/profile mismatch | resolved widths, layer height, final G-code | more scarf or stagger variables |
| Several scars after staggering | one transition error distributed across walls | aligned baseline, nozzle identity, PA | randomizing again |
| Seam blobs and colour specks at one corner of a multi-colour part | the returning tool restarts at the seam | a painted seam in a hidden corner ([Painted Multi-Colour Parts](08-seams-and-surfaces.md#seams-on-painted-multi-colour-parts)) | retraction |
| Ringing after corners | input shaping, belts, rigidity | acceleration | flow ratio |
| A Klipper printer pauses along infill; the preview shows no pause | host move-rate limit: **Resolution** below 0.005 mm | Resolution, sparse-infill move count ([Failure Families](19-motion-diagnostics.md#separate-the-failure-families)) | motion or flow settings |
| Random pits or bubbles | moisture, contamination | temperature, nozzle debris | seam placement |
| Fine hairs everywhere | moisture, temperature | retraction, travel | dimensions |
| Strings across every opening and a rough hull on the first Benchy | temperature above the maker's range or carried over from another spool; moisture; fast stock speeds | the data sheet, the drying record, then a temperature tower ([Webbed Openings](24-benchy-inspection-and-measurement.md#photographed-comparison-webbed-openings)) | retraction |
| Thick strings between features | retraction, travel time, ooze | temperature, wipe | cooling alone |
| Gap after travel | retraction too high, restart | PA, clog, spool drag | more retraction |
| Strings get worse as retraction lengthens | retraction too long for the extruder, wipe and Z hop together | [SRT01](06-cooling-and-retraction.md#srt01-short-retraction-tower), a seam model | more retraction |
| Strings, specks or swept marks only on multi-tool parts | pre-change lift circling over the part; dock purge and moves near it; tiny colour visits | where the lift lands ([Tool Lifecycle](20-profile-integrity-and-experimental-resets.md#audit-the-whole-tool-lifecycle)); tower and change template ([Tool Changers](16-multimaterial-tab.md#tool-changers-with-a-nozzle-per-tool)) | single-tool retraction length |
| Weak layers | temperature, moisture, excess cooling | production flow, chamber | seam settings |
| Bond-check bars all break alike | bars slowed to the minimum-layer-time floor with the fan at its maximum | the speed and fan the bars really get, in the preview ([Bond Check](02-conditioning-and-temperature.md#a-simple-bond-check)) | the temperature |
| ABS/ASA warp or split | chamber, drafts, bed adhesion | fan, geometry, heat soak | axis steps |
| Corner lift on a high-shrink material, with a step or weak line at the top of the base | warp (VAL01 G) read as a bond failure (H) | bed temperature and adhesion first; grade G before H ([If a Check Fails](09-validation.md#if-a-check-fails)) | nozzle temperature, part fan |
| Poor bridge with good walls | bridge flow/speed/fan | bridge PA, line width | global flow first |
| Bridge middle flat, deck edges sag or come loose | wall loops printed in mid-air over the bridge (many walls, large nozzle) | "Overhang wall" loops on the bridge layer in the preview ([Walls over a Bridge](06-cooling-and-retraction.md#walls-over-a-bridge)) | bridge flow and speed |
| Deck edges above a bridge rise, and the nozzle strikes them or layers shift near the deck top | deck layers printed with no part fan (seen on a Kevlar-filled nylon; cause not proven) | the fan on the layers above the bridge, in the preview ([Fins to 65°](06-cooling-and-retraction.md#fins-to-65-for-stiff-filaments)) | acceleration, belts |
| Bridged opening low from end to end, end-referenced sag small | thick-bridge strands hanging below their layer | absolute offset; thick bridges on and off ([BAB01](06-cooling-and-retraction.md#bab01-bridge-ab-coupons)), read with calipers | bridge fan |
| Bridge sag unchanged by more fan | strand height, walls over the bridge, air leaking from the toolhead | [Cooling Hardware](06-cooling-and-retraction.md#check-the-cooling-hardware-first); [BAB01](06-cooling-and-retraction.md#bab01-bridge-ab-coupons) | more fan |
| Same file, different sag on a reprint | toolhead cover or duct leak, chamber temperature | reprint the last graded file after any hardware change; log the chamber ([Cooling Hardware](06-cooling-and-retraction.md#check-the-cooling-hardware-first)) | any setting |
| Bridges collapse to thin strands below one bridge-flow step | slicer cliff below r\* with thick external bridges off | [SLICE01](21-slicer-upgrades-and-calibration-changes.md#slice01-bridge-flow-cliff-check): compute r\*, compare bridge flow in the preview | bridge fan, speed, material |
| Tops rough over internal bridges after a bridge change | internal bridge fan and speed follow the external ones (−1, 150 %) | that layer's fan and speed in the G-code ([Internal Bridges](06-cooling-and-retraction.md#internal-bridges-follow-the-external-ones)) | top-surface flow |
| A line at one height on every object on the plate | one long or high-fan layer (often a slow bridge); a pause; a chamber or fan change; the base lifting | that layer's time and fan in the G-code; Tinman's long-layer warning ([Bridge Evidence](06-cooling-and-retraction.md#keep-bridge-evidence-separate-from-normal-cooling)) | bridge settings one by one |
| Curling overhang edge | cooling, speed, temperature | wall order | shrinkage |
| Curl on a moderate overhang despite a high overhang fan | edge warming between passes: the overhang fan runs only on overhang paths | part fan held constant on a cut model; airflow ([Overhang Fan](06-cooling-and-retraction.md#the-overhang-fan-runs-only-on-overhang-paths)) | the overhang fan value |
| Part or Benchy knocked off mid-print at an overhang or bridge height, first layer intact | nozzle strike on a curled overhang: too little overhang fan (fan-off materials too), a duct leak, low Z hop | film the release layer; fan per layer in the G-code ([Knocked Loose?](01-foundations.md#lost-adhesion-or-knocked-loose)); a [Cut Benchy](24-benchy-inspection-and-measurement.md#cut-benchy-test-a-fix-on-the-defect-band-only) | bed and chamber temperature |
| Steep overhangs print faster than mild ones | overhang speed fields in reverse order (ported PrusaSlicer values, stock CORE One presets) | the four fields, falling from 10 % to 75 % ([Overhang Speeds](14-speed-tab.md#check-the-order-of-the-four-overhang-speeds)) | cooling |
| Support left inside holes, pockets or bearing seats | blocker placed on the route, not on the overhang the support feeds | [SUP01](15-support-tab.md#sup01-support-in-cavity-audit) | support Z distance, density |
| "Conflicts of G-code paths … layer 0" with tree support | tree first layers reaching neighbours or their brims | Arrange auto spacing (Preview 7 and later), or spacing above brim plus tree reach ([Tree Supports](15-support-tab.md#tree-supports)) | support style |
| Uniform proportional XY error | material shrinkage | larger artifact, both axes | contour offset |
| Same external offset at many sizes | contour compensation | PA and flow | material scale |
| Walls thick at every size, and spans scaled too | shrinkage and a contour offset together | fit both terms over DIMS01's spans ([Proportional and Constant](07-dimensional-accuracy.md#proportional-and-constant-together)) | shrinkage alone |
| A frame scale near 100 % makes VAL01's base too large | dense base shrinking less than thin frames; flare in the base readings | VAL01 at 100 %; three-reading means above the first layer ([Frame Correction](07-dimensional-accuracy.md#a-small-frame-correction-that-did-not-hold)) | contour compensation |
| Undersized holes only, worst on small holes | hole compensation, polyholes, wall count | [HOLE01](07-dimensional-accuracy.md#hole01-four-hole-bars); seam, orientation | one hole value for every size; global XY scale |
| Round bosses and pins small while frames are on size | round outside features printing small | [BOSS01](07-dimensional-accuracy.md#boss01-round-boss-sizes), seam-free readings; a design allowance | shrinkage, contour compensation |
| Bottom layers too wide | elephant foot, Z, bed heat | initial-layer flow | whole-part scale |
| Base flared over several layers | one-layer elephant-foot value too small for the flare's height | [FOOT01](07-dimensional-accuracy.md#foot01-elephant-foot-blocks): tapered compensation | whole-part scale |
| Benchy bottom lettering merged while the base is on size | elephant-foot compensation spread over several layers | compensation amount and layer count in the G-code ([Benchy Features](24-benchy-inspection-and-measurement.md#official-feature-checks)) | first-layer flow (check that it is active) |
| X and Y differ | mechanics, squareness, airflow; a lifted or warped large frame | refit without the largest frame; axis motion, orientation ([X and Y Disagree](07-dimensional-accuracy.md#x-and-y-disagree)) | one shared shrink value |
| Z error grows with height | Z motion or Z material scale | thermal/mechanical repeatability | XY compensation |
| Parts off size after annealing | anneal shrinkage | [ANNEAL01](07-dimensional-accuracy.md#anneal01-annealed-twin-profile) | the as-printed profile |
| Multi-filament print ignores shrinkage | filaments on the plate (support included) with different shrinkage values | Tinman's notice; the emitted spans ([Settings in Tinman](07-dimensional-accuracy.md#where-the-settings-live-in-tinman)) | the shrinkage value itself |
| Only first layer fails | Z offset, bed preparation | plate temperature, mesh | global flow |
| Part lifts off a brim that stays on the plate | brim never touched the part (brim gap plus elephant-foot compensation) | [BRIM01](17-others-tab.md#brim01-layer-1-brim-contact-check) check A | adhesive, bed temperature |
| Brim inside holes or on neighbouring pieces | inner brim, or a brim wider than the gap between pieces | [BRIM01](17-others-tab.md#brim01-layer-1-brim-contact-check) check B; outer-only brim or wider spacing | hole compensation |
| Probe gate stops the print | rising or scattered readings: material on the nozzle tip; a steady offset across wipes: probe model or plate changed | the pattern over several attempts ([Probe Gate](01-foundations.md#read-a-probe-gate-across-attempts)) | Z offset |
| Blobs dropped on a full-bed first layer | material collecting on the nozzle; printed toolhead parts softening near the heater | nozzle, sock, toolhead parts ([If a Check Fails](01-foundations.md#if-a-check-fails)) | Z offset, flow |
| Gloss band at speed change | flow/temperature/cooling transition | MVS, acceleration | random seam |
| Bands only on some layers, following layer time, colour or feature count | outer wall slowed by minimum layer time into a textured speed band | outer-wall speed per layer against a VFA result; Don't slow down outer walls ([Layer-Time Bands](08-seams-and-surfaces.md#bands-that-follow-layer-time), [Motion](19-motion-diagnostics.md#minimum-layer-time-can-move-a-wall-into-the-textured-band)) | flow ratio, temperature, PA |
| Repeating horizontal bands | Z mechanics, thermal cycles | spool drag, layer timing | hole compensation |
| Extruder clicks | MVS, temperature, clog, path drag | tension, nozzle, spool | PA cosmetic tuning |
| A thin, tall part goes soft, strings or tapers near its top | layers too quick to cool: the slowdown reached its lowest speed | time per layer at the top; print several at once ([Cooling](06-cooling-and-retraction.md)) | retraction, flow |
| Good small print, bad large print | chamber, warp, long-flow demand | heat soak, MVS | retraction tower |
| Good calibration, bad real part | test not representative | actual speeds, widths, cooling | arbitrary multiplier |
| Defect on a long production part that no coupon reproduces | the real part's layer times, tool changes or paths | [BAND01](24-benchy-inspection-and-measurement.md#band01-production-part-band-ab): print only the defect band, A against B | the `TUNED` profile before B passes |
| The same VAL01 check fails twice | a limit not written for this setup; values only in overrides; a process limit (walls, nozzle, layer height) | [The Stop Rule](09-validation.md#the-stop-rule): accept and record, or change the process | a new series of custom test plates |
| TUNED preset loses values after promotion, or is offered for every printer | saved as a child (`inherits`); saved from a project copy; empty **Compatible printers** after a project round trip | the preset file; reload and reslice VAL01 ([Promote](09-validation.md#name-version-and-promote), [Warning Signs](20-profile-integrity-and-experimental-resets.md#warning-signs-of-a-false-baseline)) | the tuned values, the name |
| Calibration ramp printed flat or at one value | a calibration project saved before the builds after Preview 9, then reopened ([Profiles, Sync, and Preservation](23-application-and-project-help.md#profiles-sync-and-preservation)); before Preview 8, a test that changed a different filament | regenerate from the menu; which filament was open for editing | the profile's MVS or PA |
| Max flowrate spiral thin or glossy in its first loop | first loop ramps up from zero flow (fixed in Tinman Preview 9 and OrcaSlicer 2.5.2) | the first sustained defect higher up ([Read the Ramp](03-volumetric-flow.md#read-the-ramp)) | the MVS |
| Flow coupons do not match their labels | coupons printed from a different slot than the edited filament | the slot the test notification names (Preview 8 and later) or every coupon's slot (older builds); YOLO adds, Pass tests multiply | the flow ratio |
| Every flow coupon looks the same | flow already in the useful range | top pattern, speed, line width | flow ratio (keep it) |
| No strings at any retraction length | short travels and slow pillars | a seam or real part with long travels | retraction to 0 |
| PA reading changes partway up a tower | chamber fans, vent or heater changing state | chamber state, start G-code | PA from that tower |
| A temperature tower loses a trend an earlier tower showed | nozzle damage after a crash | the same G-code on a new nozzle ([Lost Trend](02-conditioning-and-temperature.md#when-a-tower-loses-a-trend-it-showed-before)) | the roll, the temperature |
| Lines printed in a plate corner before the part; first layer at an unexpected PA or flow | printer-side calibration | the printer's own calibration setting ([Printer-Side Calibration](25-running-tinman-calibrations.md#printer-side-calibration)) | slicer PA or flow |
| First layers at the printer's temperature or PA, not the filament's, when only filament 1 prints | filament start G-code and PA written before `T0` (fixed in Tinman Preview 9 and OrcaSlicer 2.5.3); firmware that acts on `T` | [SLICE02](21-slicer-upgrades-and-calibration-changes.md#slice02-t-order-check) | the filament's temperature or PA |
| Prusa printer stops with an Attention screen as a PA Pattern starts | the pattern's 116-character `EXCLUDE_OBJECT_DEFINE` line (fixed in Tinman Preview 9) | the Tinman build; confirm on the printer ([Known Issues](25-running-tinman-calibrations.md#known-issues-in-current-builds)) | PA test settings |
| Repeatable probe, first layer still too thick | plastic on the nozzle tip, soft bed, wrong plate model | caliper the first layer; nozzle wipe | flow or temperature |
| Flow ratio result outside about 0.90–1.05 | first layer, Z offset, filament diameter | extruder calibration, nozzle size | accepting the value |
| Whiskers only on tiny features | nozzle size versus feature size | smaller nozzle | more retraction |
| Bed hotter than the filament asks | another filament on the plate sets the bed | bed formula, support material | adhesion settings |
| Purge or tower changed with no setting changed (multi-material) | flush multiplier reset to 1 by viewing a G-code file (fixed in Tinman Preview 9 and OrcaSlicer 2.5.3) | the multiplier in **Flushing volumes** ([Multimaterial Tab](16-multimaterial-tab.md)) | the flush volumes |
| "Move out of range" or a crash at the tower on layer 1, on plate 2 or later | a Type 1 tower's wipe sent toward plate 1 | the tower's distance from the bed edge; the Tinman build ([Where the Tower Stands](16-multimaterial-tab.md#where-the-tower-stands)) | bed size, printer limits |
| One colour or part missing from a multi-tool print, no runout alarm | that head is empty although the printer lists a filament for it | the feeder itself; the first tower lines of every tool ([Where the Tower Stands](16-multimaterial-tab.md#where-the-tower-stands)) | flow, temperature |
| Lines starved from one tool and fat from another | widths written in mm for one nozzle size, printed by several | nozzle size of each tool; **Widths made for nozzle** ([Mixed Nozzle Sizes](16-multimaterial-tab.md#mixed-nozzle-sizes)) | flow ratio |
| The right profile, but the wrong plastic comes out | the feeder slot was chosen by colour, or the screen's material is out of date | the slot rows in the send window; the spool itself ([Material Slots](23-application-and-project-help.md#material-slots-at-send-time)) | temperature |
| Several different feed, sensor or load errors on the first jobs after a high-temperature material | the old material still plugs the nozzle; it doesn't melt at the new temperature | purge at the old material's temperature ([Loading](22-filament-and-printer-settings.md#loading-unloading-and-multimaterial)) | sensors, feeder settings |
| The job sits at the start for hours with nothing wrong | a chamber wait set above what the chamber can reach | the chamber's highest steady temperature ([Chamber Wait](22-filament-and-printer-settings.md#a-chamber-wait-the-printer-cannot-reach)) | bed or nozzle temperature |
| Tool-change park or retraction differs between two slices of one project | session state after an edit (Tinman before Preview 7) | diff the tool-change blocks; slice from a reopened project ([Tool Lifecycle](20-profile-integrity-and-experimental-resets.md#audit-the-whole-tool-lifecycle)) | the filament's retraction |
| Chamber-heater fault at the start after copying a filament | chamber wait (`M191`) written before the printer's start macro | the filament's chamber control; start-macro order ([Chamber Temperatures](22-filament-and-printer-settings.md#nozzle-bed-and-chamber-temperatures)) | the chamber target |
| A new material gets the wrong probe temperature or loading behaviour | printer macros that branch on `filament_type` | type tests in the start, tool-change and end G-code ([Firmware and G-code](22-filament-and-printer-settings.md#firmware-and-g-code)) | nozzle or bed temperature |
| PrusaSlicer tower or ramp prints one value in every band | MVS of another material slot or a non-zero print-level MVS; layer G-code missing (sequential printing, or removed by the Temperature Tower plugin) | the preview's volumetric flow or temperature legend; the band commands in the G-code ([Running the Guide's Tests in PrusaSlicer](27-prusaslicer.md#running-the-guides-tests-in-prusaslicer)) | the filament values |
| PrusaSlicer PA change has no effect | 3.0 alpha PA setting overrides the start G-code, or is Disabled; 2.9.8 edit made in the wrong printer or nozzle branch; firmware automatic calibration | the last `M572`/`M900`/`SET_PRESSURE_ADVANCE` before the first extrusion ([Pressure Advance in PrusaSlicer](27-prusaslicer.md#pressure-advance-in-prusaslicer)) | the PA value |
| Sizes off by about the shrinkage after moving a preset between PrusaSlicer and Tinman | shrinkage notation (PrusaSlicer types the amount shrunk, Tinman the size after cooling) | the emitted span of a known feature ([Shrinkage Notation](27-prusaslicer.md#shrinkage-notation)) | axis steps, flow ratio |
| Lines too thick or thin after porting a PrusaSlicer preset | % width base differs by version (2.x layer height, 3.0 nozzle diameter) | line widths in mm in the G-code ([Checks After Porting a Preset](27-prusaslicer.md#checks-after-porting-a-preset)) | flow ratio |

## Triage Order

When several symptoms appear together:

1. Stop for unsafe motion, thermal faults, collisions, or severe adhesion loss.
2. Check filament dryness and nozzle condition.
3. Confirm the physical tool/nozzle, machine baseline, resolved profiles, and
   final G-code agree.
4. Determine whether the defect is global, feature-specific, speed-dependent,
   directional, layer-dependent, or localized to a seam.
5. Run the smallest test that isolates the leading cause.
6. Preserve the rejected result and change only one causal variable.

## Useful Classifications

- **Global:** appears on every face and feature.
- **Directional:** depends on X/Y face or fan direction.
- **Rate-dependent:** begins at higher speed or flow.
- **Thermal:** changes with layer time, chamber state, or height.
- **Transition-localized:** appears at corners, starts, stops, or seams.
- **Bottom-only:** first-layer/Z/bed interaction.
- **Geometry-specific:** holes, bridges, overhangs, or top surfaces only.
- **Identity-dependent:** appears after a tool, nozzle, firmware, slicer, or
  profile change and resists ordinary one-variable tuning.

This classification often identifies the correct settings family before a
single value is changed.
