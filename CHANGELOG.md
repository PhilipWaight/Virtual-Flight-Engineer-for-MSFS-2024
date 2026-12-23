# Virtual Flight Engineer - Changelog

All notable changes to this project will be documented in this file.

## V3.4.0 - 2026-12-20

### Added

- Checklist workflow extended:
    - timeouts on checklist formulae with conditions waiting pilot input
    - suspend formula rule will pause the checklist waiting for input
    - reminders on pending items
    - checklist complete status depends on completed checkpoints
    - checklist locked check to prevent inadvertent trigger in the air
    - `Readme` has workflow diagram to explain
- Floating banner labels 
    - display checkpoint status when minimised operation showing just the menu bar
    - allow use with hotkey triggers and minimal VFE footprint
- Menu Bar layouts now have 
    - `set layout size` to retain the width and height defined by user
    - `set layout size and pos` retains size and screen position
- New Menu Bar item `Run Checklist with Checkpoint View` 
    - Drops the `action source` and `reference var` lists for normal usage

    
### Changed

- Improved `var type` setting to inferred types if missing - from action variable
- Progress messages show on `InfoBar` popup label on the Menu Bar, allowing progress message group to be collapsed for normal use
- Clicking a variable in the `Reference Var` list shows metadata in the progress log including var type.
- Next checklist popup reminder

## V3.3.0 - 2026-11-09

### Added

- **Cross-check formula evaluation added**
    - New `VERIFY` action supports check of a simconnect variable in a formula evaluator. 
    - eg ``VERIFY | ENG OIL PRESSURE:1 | oil_pressure_green`` waits for engine RPM at idle or above and checks oil pressure in green psi range
    - `ACTION:CROSSCHECK_ONLY` action interprets all remaining actions in the current checklist as *verify* types. `ACTION:CROSSCHECK_OFF` turns this mode off for the current checklist.
    - Provides unit conversion and formula evaluation
    - See `templates\aviation_evaluators.json` for examples of usage. Manually add to this file in an editor or use the `Edit Checklist Rules` button. 
    - `Calculator` **🖩** icon above actions source list displays a function list. Selecting appends the selected cross-check formula name to the action string in place of the `override value` part:
        - `VERIFY  |  B:HANDLING_FLAPS  | c172_takeoff_flaps`
    converts flaps as a percentage to degrees and checks for the value in range 0 to 10°
- **`Edit Checklist Rules` 🔧 button and dialog**
    - Add or change formulae.
    - Dynamic JSON syntax check during edit with warnings.
- **Switch Set by formula evaluation added**
    - Existing `CUSTOM_VAR` action supports setting variables using formulae for conversions and conditionals as described for VERIFY
    - eg "CUSTOM_VAR | flaps=20, | flaps_10to30_to_16k"
- **Import Preset Events**
    - **MobiFlight** aircraft events, variable settings are available for a range of aircraft under MIT license through the ``FSUIPC7\events.txt`` file.
    - This file is imported and parsed as X type reference vars via the `Import Preset Events for Aircraft` button and dialog. 
    - Note: There may be multiple sources for the current aircraft . Select and Export JSON to create the current aircraft file in the templates folder. eg. "aircraft_presets_c172sp_g1000_passengers.json"
    - Each entry is loaded to `filtered_presets.json` on startup and has the following content:
        ```
        "C_172_AP_ALT": {
        "default_unit": "Number",
        "is_visible": true,
        "is_writable": true,
        "company": "Microsoft",
        "airframe": "Cessna 172",
        "system": "Autopilot",
        "rpn_evaluator": "(>K:AP_ALT_HOLD)"
        ```
    - In VFE, the variable C_172_AP_ALT will load with action (>K:AP_ALT_HOLD) 
    - ⚠️ The filter used in the import dialog should match the current aircraft. No checks are made during export and import due to no standard naming conventions
        
        
- **Cockpit View Set by keyboard or controller hotkeys**
    - Defined by MSFS / Chase Plane etc. to set view for subsequent checkpoints.
- **Embedded Checklists** Useful productivity action for repeated combinations of checkpoints
- **`Lookup Existing Checkpoint` 🔍 Dialog**
    - Find an existing checkpoint in all lists for this aircraft and insert into this list.
    - Edit new checkpoint with `Configure Custom Mapping` ✏️ dialog.

- **Verify Control Change**
    - Verify step added to control setting, checking the value after command string has been applied.
    - Verify result shown as `Checkpoint` complete `tick`, pending `timer` 🧭 icon or failed `X`, Failed means a mismatch between requested and read value. Compound RPN scripts, having no single target value show as  `-`.
    - `Pending` items are checked on every telemetry cycle until the condition is met and the item may be run, or the next checklist is run and the item is cancelled
- **Hotkey Control Qualifier**
    - `Shift`, `Ctrl` and `Alt` keys may be held while clicking a game control to extend the available combinations.

### Fixed

- Previous aircraft framework load without MSFS running was failing. Fixed and last aircraft save to `config\config.json` confirmed.

## V3.2.1 - 2026-09-16

### Added

- **Default Start Previous Aircraft**
    - Loads all previous aircraft settings without MSFS connection
    - Allows editing
    
- **Lookup Existing Checkpoint Button**
    - Displays a list of all checkpoints with a filter 
    - Adds selected checkpoint to the end of the current checklist
    - Essential productivity option
    
- **Completed C172 Checklists to Take-Off Phase**
    - New `ACTION:MSG_PROMPT` action will leave a prompt on the left screen edge for 30 secs after the end of the checklist. Provides a reminder of run-up sequence, as an example.
    - Message and prompt conventions: Introduction as `Pilot, ..` indicates a pilot action; `I have..` or other, indicates VFE has performed the item.

### Changed

- Improved menu page layout. 
- Added Change log and readme to menu
- Improved action item edit dialog to allow `var`, `switch type` and `value` to be changed.
- Removed `Reference Var` appended values where none have been read or none is appropriate
- Fixed the `Attach selected action to variable` sometimes attaching to wrong item in list.
- If a `Ctrl` key is held while selecting a controller hotkey, The key association will be displayed in the progress log, but not launched.

## V3.2.0 - 2026-09-05

### Added

- **Menu Bar** and user interface improvements
    - `Status`, `Checklist`, `BuildView`, `Flight Plan` and `Settings` layouts
    - Simplified main checklist build view by moving settings and flight plan to other pages and telemetry to status and flight plan pages
    - Collapse to menu bar option for minimum footprint on MSFS
    - Improved settings page 
        - Settings saved to config\config.json 
        - Interface scale added
    - Progress log box replicated on multiple pages
    - Uses generic multi-view widget updater for status display, buttons status, panels and checklists
    
- Improved connection monitoring and aircraft change detection using telemetry

## V3.1.0 - 2026-08-16

### Added
- Recommended Windows `volume mixer` settings for MSFS, VFE, to allow switch clicks to be heard
    - VirtualFE.exe 50% (source of voice)
    - MSFS.exe 100% (Settings:engines 30-50%; cockpit sounds-100%)
- MSFS var type support improved:
    - Clicking an `ordered var` item displays the var type in
    a header list.
    - Change the assigned var type with confirmation, for the rare situation where an aircraft type is mis-assigned, especially `A:simvar` with `L:var`.
    - A changed var type is made persistent by auto save to the aircraft config under `custom_var_map`
    - Context help button alongside var type list contains a definition of each var with usage notes.
- Inline message text `ACTION:MSG` supports basic `markdown` including `backtick` highlighting
- Checks for MSFS and Simconnect active before running checklists
- Adding new checklist provides option to add to all panels
    - A new empty checklist is added to each defined panel
    - Recommended procedure is to add all panels to current aircraft first followed by checklists which may be added to current or all panels
    - Hotkeys are defined against Panel and Checklist and must be defined for each instance required.
- `Show on top` application global setting added
- `Select Interface Scale` global setting added. Switches font between 10, 12 and 14 pt size
- `Voice announce checklist`  added to announce and complete the checklist. Replaces manual user message as a needed indicator that hotkey triggered checklist is running.
- `Shift-ESC` interrupt trigger added to VFE checklist support, consistent with flight plan interrupt

### Changed

- Ok button removed from ACTION:MSG dialogues. Display time of inline message is 10 secs or at the next msg request.
- Disabled UI during checklist operations
- UI layout minor changes to support UI scaling option
    - global settings now in grid
    - button text or icons more consistent

### Fixed

- `Float` action numeric overide now supported.
- Ordered var and action list boxes got out of alignment on dynamic display of horizontal scroll in either box. Fixed.
- INS flight plan load regression fixed.
- MSFS pop-out windows could be identified as the main window, affecting message displays. Fixed.
- Fixed a number of reported exceptions compiling checklists.



## V3.0.2 - 2026-08-05

### Added
- AviationTextNormalizer class to expand shorthand labels into complete words for clear voice synthesis
- Built a starting aviation text list from simvar definitions
- Synchronised (scroll and select) `actions list` item, `actions reference` item and `scanned var` item from selected `ordered var`
- Complete Pre-flight, before start and Cold start on battery checklists, including prompting pilot for actions.
- Scanner var list items now copyable to alow paste directly to `Custom Action Value` field.

### Changed

### Fixed
- `Custom Action Field` decimal value entry was treating '.' as a delimiter
- Prepended `CUSTOM.. | ` and `ACTION.. |` in the `Custom Action Value` field as happens with a paste of an assigned value for editing, was not trimmed as a duplicate
- Fixed a regression in the CIVA INS flight plan load 
causing it to fail to load a flight plan.

