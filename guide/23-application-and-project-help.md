# Application and Project Help

> **At a glance**
> - **Decide:** how to save, sync, import and move profiles safely, and what an AI assistant may do in Tinman
> - **Test:** a backup before every import, sync or update; the preset files again after any test session
> - **Keep:** recoverable copies of every tuned profile

Application preferences govern the workspace. They do not qualify a filament
tune. Keep machine-specific settings in the appropriate machine, filament, and
process profiles and follow the [tuning order](../README.md#start-here).

## Profiles, Sync, and Preservation

Back up user profiles and projects before migration. Distinguish account sync,
printer inventory sync, and the effective profiles embedded in a project.
Receiving a spool color or material name does not verify its tuned values.
After sync or import, recheck the selected physical machine, nozzle, process,
filament, tool/slot assignments, and resolved settings.

Preserve other active slicer sessions and isolated print workspaces. The
[profile integrity chapter](20-profile-integrity-and-experimental-resets.md)
explains why a new instance or copied data directory is not proof of freshness.

**Project copies of presets.** A project keeps its own copies of the presets it
was saved with; a reopened project shows an edited filament as
`<name>(<project>.3mf)`, and the G-code names that copy. Tinman Preview 7 fixed
four traps around them:

- closing such a project no longer puts the printer's default filament into
  its slots (PR 66);
- saving a project copy into the library keeps the source preset's compatible
  printers and filament ID (PR 68);
- adding or removing a filament no longer resets the open project's presets,
  slot assignments and unsaved edits (PR 82);
- slot colours are kept when a slot's filament changes (PR 77).

Files saved on older builds can still carry the results; see
[Warning Signs of a False Baseline](20-profile-integrity-and-experimental-resets.md#warning-signs-of-a-false-baseline).

**Project backups.** Since Preview 8, Tinman keeps backups of unsaved projects
in the data folder (`project_backups`). Answering **No** when it offers to
restore one moves the backup to `discarded`, where the newest five are kept,
instead of deleting it. **Help > Show Project Backups Folder** opens the
folder.

## Import and Export

STL and ordinary mesh exports primarily carry geometry. A 3MF can contain only
geometry or a complete slicer project, depending on its producer. Importing a
project may replace presets, plate state, modifiers, or assignments. Verify
what was actually imported before slicing.

STEP conversion tessellates surfaces into printable geometry. Inspect curvature,
small features, scale, orientation, and conversion resolution. OBJ color data
is distinct from printable material/tool assignments.

**PrusaSlicer 3 projects** (Tinman Preview 8). Tinman opens each object with
its parts, modifiers, negative volumes, support blockers and enforcers, names,
variable layer height and layer ranges; the per-object, per-part and per-range
settings whose keys map to Tinman's (for example `perimeters` becomes
`wall_loops`); painting (colour, support, seam, fuzzy skin); and each bed as
its own plate with that bed's custom G-code. It does **not** load the
project's printer, print or filament presets, settings that differ per nozzle
(such as speeds), unknown keys, or percentages for settings Tinman takes only
in millimetres. A PrusaSlicer project therefore brings the geometry and the
object choices, not the tune: select your tuned printer, process and filament,
and check the object settings before slicing. To port a PrusaSlicer profile,
see [Porting a Profile](20-profile-integrity-and-experimental-resets.md#porting-a-profile-to-another-printer-or-material).

**Cut and Replace can drop paint.** **Cut** and **Replace 3D file** keep
multi-material and other painting only when **Preferences > Experimental >
Keep painted feature after mesh change** is on; it is off by default and
marked slow. With it off, a cut painted part sliced with no colour at all, and
Replace copied the paint by triangle number, which scrambled it. In the same
run Replace also reset the object's filament to another slot (a PLA on that
printer) (CORE One+ INDX, 2026-11-23). To print only a height band of a
painted part, sink the part into the bed and add a negative box above the
band instead of cutting it, as
[BAND01](24-benchy-inspection-and-measurement.md#band01-production-part-band-ab)
does; then check the object's Z and filament before slicing.

Save the source project and audited executable output. Ordinary saved
calibration projects may not retain their runtime sweep on reopening; see
[calibration changes](21-slicer-upgrades-and-calibration-changes.md).

**A calibration test's schedule is saved since the builds after Preview 9**
(PR 147). A temperature tower saved as a project and reopened on an older build
sliced at one temperature, 270 °C from bottom to top, with no warning. A project
saved before the fix stays that way: make the test again from the menu.

## Transferring or Discarding Changes

Transferring changes carries edited values into another preset; discarding
returns to saved values. Review the changed fields and destination scope first.
Save a named candidate when the values represent a real experiment. Do not
transfer another machine's tune just because its material name matches.

Tinman Preview 7 fixed four faults in this dialog (PR 54):

- switching away from a user-named printer of a catalog machine no longer
  shows the dialog with no rows;
- Discard takes one click on macOS;
- re-selecting the printer that is already selected no longer reloads its
  remembered process and filaments from disk. Older builds did, and dropped
  project edits, such as support off, without asking;
- discarding filament-only edits no longer switches the process to "Default
  Setting" when the project's printer is a detached copy.

On older builds, check the process name and the project's edits after a
Discard or a printer re-selection.

Quitting also goes through this dialog, and once saved a calibration test's
values with no dialog seen (K2 Plus, 2026-12-06; cause open, and since
Preview 7 Tinman logs the dialog's answer, PR 81). After quitting a session
that ran tests, confirm that your saved preset files did not change (see the
[Promotion Gate](20-profile-integrity-and-experimental-resets.md#promotion-gate)).

## Display and Editing Preferences

Language, theme, units, view layout, and visibility modes change presentation.
Advanced or developer mode exposes additional controls without establishing
that those controls should be changed. Inspect units and the option tooltip;
zero may mean automatic, inherited, or disabled depending on the setting.

Three Tinman aids help while tuning. None of them changes a profile.

- **Starred settings** (Preview 8). Hover over a settings line in the process,
  filament or printer tab and click the star in its left margin. Starred lines
  appear on a **Starred** page at the front of the tab, grouped by the page
  they come from, and edit there exactly as on their own page. Star the values
  a tune changes (MVS, PA, flow ratio, temperatures, fans). Stars are kept in
  the app's settings, not in presets or projects, so they don't travel with a
  profile. Object, part and plate settings and custom G-code boxes can't be
  starred.
- **Typing in a preset list** (Preview 8). With a printer, filament or process
  list open, typing keeps only the presets whose names contain every word you
  typed, in any order ("tuned pctg r7"). Backspace edits, Escape clears and
  then closes, the arrow keys and Enter choose. It works in the sidebar, the
  settings tabs and the Unsaved Changes compare lists. Still read the full name
  before slicing (the [identity gate](20-profile-integrity-and-experimental-resets.md#preflight-identity-gate)).
  Since Preview 7, searching the settings for "bridge speed" finds the
  speed tab's Bridge row (External and Internal).
- **The preview legend remembers what it hides** (Preview 8). Feature types,
  travel, retraction, wipe, seams and filament changes you hide in the
  legend stay hidden in the next session. Before judging seams or travels in
  the preview, check that the legend shows them.

## Network and Device Preferences

Select the intended device and verify its saved identity, address, and transport.
Treat status, camera, file upload, and print start as separate channels. A
working camera is not proof that an uploaded job targets the correct printer.
Use manufacturer documentation for model-specific hardware/service faults.

Since Preview 8, Tinman stops an upload to PrusaLink, PrusaConnect, OctoPrint
or Moonraker that has moved no data for 2 minutes, and says so; a slow upload
that keeps moving is never stopped. A failed upload can leave a partial file
on the printer: don't start it (see
[Isolate Concurrent Slicer Sessions](20-profile-integrity-and-experimental-resets.md#isolate-concurrent-slicer-sessions)).
Preview 9 also stops waiting when a printer has received the whole file but sends
no reply for 5 minutes (PR 138). The file may still be on the printer, or already
printing, so look at the printer before you send again.
Since Preview 7, Tinman's update check offers Tinman's own releases; it is
skipped in stealth mode.

### Material Slots at Send Time

A printer with a filament feeder or several heads has to know which slot holds
the job's material. Get it wrong and a perfect profile prints in the wrong
plastic: an ABS job on a K2 Plus was sent to a slot picked by *colour*, not the
one its start code named, and had to be cancelled (2026-12-16). Builds after Preview 9 ask or show it in
the **Upload and Print** window:

| Printer | Who chooses | What the window does |
| --- | --- | --- |
| Creality K2 with CFS (PRs 149, 155) | you, in Tinman | one row for each filament on the plate; defaults to a loaded slot of the same *material*, then the closest colour. No match: the row stays empty and **Upload and Print** is off |
| Qidi with a Box (PR 153) | you, in Tinman; or the printer, if its start code sends the material | a slot for each tool, saved on the printer before the print starts; or the slot the printer will pick, for information |
| Snapmaker U1 (PR 158) | you, in Tinman | a head for each filament, by material and then colour; the map is read back before the print starts |
| Prusa over PrusaLink (PR 156) | you, by hand | nothing to sync: PrusaLink reports only the active tool's material |

- **The printer's screen is the source of truth.** Enter the material you loaded
  there, and use the same type name in the filament profile.
- **Names must match, not resemble.** `PCTG` is not `PETG`, `PPA` is not `PA`, and
  `PAKV` is not `PA` (PR 157).
- **A listed slot is not a loaded slot.** Look at the spool; see the empty-head
  case in [Where the Tower Stands](16-multimaterial-tab.md#where-the-tower-stands).

**A saved sliced file can't be printed from Tinman.** A `.gcode.3mf` keeps the
G-code but not the models, and Tinman sends only plates it has sliced. Older
builds ignored the click; builds after Preview 9 say so (PR 163). Open the
project, slice it again, compare the G-code, and send that. The same project now
slices to the same G-code each time (PR 146); before, a second slice in one
session could change speeds slightly around walls that curl.

Keep credentials private. Guide links and diagnostic records should contain
setting identifiers and public documentation, never access codes or tokens.

## AI Assistant Control

Since Preview 7, Tinman can let an AI assistant on the same computer drive it
without taking over the screen. The assistant opens projects, selects and
reads presets, slices, exports and runs tests through a local control
connection.

- **Off by default.** **Preferences > General > Allow AI assistants to control
  Tinman** turns it on. The control connection is local to the computer.
- **Printing is a second switch.** Sending a job to a printer also needs
  **Allow AI assistants to send jobs to printers**, which only you can turn
  on. It does not cover printers that use the Bambu print dialog or printer
  agents.
- **More it can do after Preview 9.** Add a support blocker, enforcer, modifier
  or negative part at a given place and size (PR 144); move the prime tower when
  it arranges (PR 161); and see path conflicts and nozzle-size warnings in the
  slice report (PRs 162 and 169). Before those, a tower drawn over a part was
  missing from its report.
- **Tests use the same code.** The assistant's calibration tool runs the
  **Calibration** menu tests and the **Tuning Guide tests** through the same
  code as the menu, so the
  [safe recipe](25-running-tinman-calibrations.md#the-safe-recipe), its traps
  and its fixes apply unchanged. The rule that
  [test values never reach a release](09-validation.md#name-version-and-promote)
  covers an assistant's preset saves too.
- **Where a value comes from.** Since Preview 8 the assistant can read each
  setting with its source: a system, user or project preset, an unsaved edit,
  a tool variant, or an object, part or range override. That is the same trace
  as **Help > Profile Overview**, and a quick answer to "is this value saved,
  an unsaved edit, or an override?". Connection secrets read "(hidden)".

The assistant's work is still a tuning experiment: hold the same identity gate,
one change per print, and the same G-code review as for work done by hand.
