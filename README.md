# Virtual Flight Engineer - Checklist Automation for MSFS 2024

**Version 3.4.0, Dec 20, 2026**

See `CHANGELOG.MD` for latest release information

**VirtualFE** is a Python-based external client application and VS2022 C++ wasm bridge module for **MSFS 2024**, 
providing a checklist building platform and automated checklist execution for native and addon aircraft in MSFS.

Use VirtualFE :
- to assist with training or refresh on an aircraft in each phase of flight
- as a co-pilot for standard operation cross-checks
- to relieve pilot workload in classic aircraft with multiple unautomated systems
- to support full checklists, often overlooked for expediency 
 
Support POH procedures in detail without resort to reading and remembering detailed items. eg C172 Oil pressure in green range after start; C172 Normal take-off full rich mixture or lean above 3000 ft item.

See **[tutorial videos](https://www.youtube.com/playlist?list=PLSkQkNS9pCjA)** providing checklist development and test process and completed checklist operation.

Explanation of Reverse Polish Notation syntax as used in MSFS 2024, variable (preset) calculations and simple or compound control assignments,  may be found here **[MSFS 2024 RPN](https://docs.flightsimulator.com/msfs2024/html/6_Programming_APIs/Reverse_Polish_Notation.htm)**

**Background**
- Version 1 introduced flight plan load for the CIVA INS in DC Designs Concorde using mouse-macro automation. 
- Version 2 uses Simconnect and a `WASM bridge` module to load the flight plan.
    - Phased flight plan load with INS switch and dial setting and custom coordinate formatting. 
    - Flight plan tracking using telemetry warns of pending new load.
- Version 3 extends the Verison 2 architecture to provide generic checklist or single control automation for native MSFS aircraft and addons.
- Version 3.2 overhaul of user interface with PyQt-Fluent interface features for command bar, menu icons and settings. Improved detection of MSFS flight status.
- Version 3.3 extensive additions to actions for productivity, ease-of-use and functionality improvements.

Example of **[pre-start and startup checklists](https://youtu.be/A8BlytfsXlk)**

## ✈️ Version 3.4 Features

- A checklist might comprise a single switch setting or multiple checkpoints 
across multiple panels. Checklist items are `variable`-`action` pairs in two synchronised adjacent list boxes:
    - Action `Verify` type which checks a variable or switch and confirms, fails or starts a cycle of evaluation
        - Formula type eg wait for and verify pilot action with voice confirm: `VERIFY | A:GENERAL ENG THROTTLE LEVER POSITION:1 | throttle_cracked`
    - Action `Set` type which changes a variable or switch. Following instances for a C172:
        - Simple type eg `B:FUEL_PUMP_1_Set` - `2-WAY SWITCH:OFF`
        - Complex type eg for an axis: `B:FUEL_MIXTURE_CUTOFF` - `CUSTOM_VAR | FUEL_MIXTURE_1_Set | 0`
        - Compound type eg RPN expression for a pair of switches set simultaneeously: `B:BATTERY_ALTERNATOR ON` - `CUSTOM_RPN | 1 (> B:ELECTRICAL_BATTERY_1_Set) 1 (> B:ELECTRICAL_ALTERNATOR_1_Set)`
        - Formula type eg  `Set flaps 10`-`CUSTOM_VAR | flaps=10, | flaps_10to30`
    - Standard cockpit controls referenced by name and common positions :
        - 2-way switch, 3-way switch, dial, rotary, rocker, button, ignition
        - on, off, up, down, open, center, auto, closed, left, right etc
        - override value for uncommon types


- Application architecture components:
    - Client application
        - Theme, UI scale, layout options
        - Command bar as minimal footprint view or minimised to system tray
        - Layout views for build and run saved with user selected size and position
        - Collapsible layout groups
        - Lists for panels, systems, checklists, checkpoints, reference vars and actions
        - Slide in labels on minimal view or time stamped log for detailed view of progress
        - Settings page
        - Checklist workflow manager provides granular state management of each step and the checklist as a whole
        - Threaded telemetry, USB inputs, workflow
    - Simconnect MSFS communication layer
    - WASM bridge module providing var scanning and RPN simple and compound string execute
    - VFEtray.exe system tray app supporting mouse-macro automation, flight plan dialogue display. Allows client app show and hide.


- Run checklists 
    - from the UI or via game controller or keyboard hotkey triggers.
    - during flight using hotkeys with the app minimised or with a minimal footprint showing just command bar on top of the game window.
- Build checklists utilizing
    - 🔧 Edit of formula and associated rules in the source JSON file with immediate syntax verification
    - a `Show selected switch` button which flips a switch on and off to confirm the target. 
    - a `Test Current Checklist` button which will run the checklist with a message box inserted before each step to allow confirmation of sequence and function.
    - clone and edit lists
    - 🔍 Search all items to quickly insert existing checkpoint for modification
    - 📋 Formula lookup to load a formula as a new checkpoint
    - ✏️ Edit dialogue displays the variable, switch type and action
    - offline editing available without action confirm.
- `Aviation Formulae` built from rule types:
    - `display_name` for message and voice
    - `description` for explanation of formula details
    - `condition` logical expression to assess formula relevance with silent skip (eg high altitude takeoff, mixture lean action)
    - `suspend_wait_for` logical expression referencing multiple `simvars` and suspending the checklist until telemetry cycle evaluation of true or until timeout. Fails checklist or continues
    - `wait_for` expression allowing checklist to continue with evaluation on each telemetry cycle
    - `reference_var` to define the primary variable for calculation use
    - `formula` to apply to the raw reference values
    - `range_check` to check the formula calculation and build confirmed or failed output strings

- `Cockpit view` set action
    - keyboard or controller hotkeys, as defined by MSFS / Chase Plane etc. to set view for subsequent checkpoints. 
    - double click `Action Source` list item `ACTION:VIEW_HOTKEY` to display a controller/keyboard capture dialog for easy assignment.
- `Embedded checklists` action 
    - group repeated checkpoints as a standard checklist
    - reference name with `ACTION:CHECKLIST` and compile time embedding
    
- Aircraft type aware
    - Panel, checklist, variable and action saved to aircraft type backup for sharing / Restore
    - detects aircraft change in MSFS and switches panel, presets and scans `Lvars` and `Simvars`
    - allows rule set to be assigned to specific aircraft or all

- Global keyboard, controller monitoring
    - listens for device connection, limited Xbox controller support
    - hotkey capture and assign to checklist
    - runtime monitoring and checklist trigger with application visible or minimised
    - keyboard interrupt of checklist
    - convenient controller button identification mode
    
- Support for Simconnect Variables and Key Events

- Custom message configurable options
    - text only in a frameless box shown in the top left corner of the MSFS window; 
    - voice and text using the standard Windows `Speech` and `Voice` support; 
    - Voice support only
    - Pop up labels over the command bar
    - Detailed time-stamped collapsible progress log group

- Custom RPN support including complex strings with embedded L:, B: and H: vars. RPN expressions are compiled and sent to the WASM bridge for processing.
    - RPN compilation features compund RPN setter expression conversion to an evaluator. In expression 1. below, battery and alternator switches are set off. 
    - In the 2nd expression, `_Set` qualifer and equivalent are removed. Evaluated left to right, each component checked for correct values and the result of all returned as a logical (1 for success)
    1. 0 (> B:ELECTRICAL_BATTERY_1_Set) 0 (> B:ELECTRICAL_ALTERNATOR_1_Set)
    2. ✅ (B:ELECTRICAL_BATTERY_1) 0 == (B:ELECTRICAL_ALTERNATOR_1) 0 == &&

- Version 3.0 has been tested with the Asobo C172SP, Black Square TBM 850 and DC Designs Concorde to confirm native and addon MSFS 2024, and 2020-ported aircraft use.
- Some C172SP, DC Designs Concorde and Black Square TBM 850 checklists packaged in the release


## ⚠️ Notes and Warnings
  
1.  Target Focus: Output is targeted specifically at the MSFS process. If MSFS is not running the `system status` will change and automation operations suspended. Whilst Simconnect use does not require window focus, inline messaging during the checklist does. 

2. VirtualFE.exe runs "on top" of other applications to facilitate checklist definition by default, but may be reduced to the menu bar or minimised during flight. Menu Bar provides a minimal ribbon for operations, message display and quick restore of specific VFE layouts. Settings page provides options.

3. The ⚡ `Show Selected Switch` is a set and restore position function. This works reliably for 2-way, toggle and 3-way switches, `Verify` formula types , RPN expressions for `switch and restore` or announce. Some cases may not restore.
    
4. The project is released in executable format.

5. The MSFS checklist environment is not accessible through APIs. All markeplace aircraft have encrypted asset files. Addon aircraft purchased externally may have accessible XML files for checklists to allow item names to be copy-pasted into VFE. Presets are available for import. Checklists are usually built by reference to the `EFB` checklist or online `POH`.

6. Checklist development may require use of the MSFS developer, `Behaviours - Ctrl-G` mode to identify event, var and RPN expressions for use in the checklist. In some aircraft, documentation or intuitive var naming can bypass this step.

7. `B: vars` and `Simvars` can be executed through rpn strings, custom vars, simple switch types (eg `2-WAY SWITCH:ON`) to verify or set values and are scanned for current values either on-demand (L:, B: vars) or at a regular refresh telemetry cycle (Simvars).

9. Simconnect RPN strings (type stringV) of length 256 are supported in v3.4. This should cover most requirements. The `Black Square TBM 850` **crash bar down** has a stacked rpn string of less than 256, but the **up** has more than 256. There is a Roadmap item to extend this in version 3.50 .
This **[tutorial video](https://youtu.be/_zIwTEh_x1A)** illustrates editing compound RPN strings in the TBM 850

10. Shared aircraft framework files include the original assigned `hotkeys`. These displayed strings will be inactive if the same device is not present. Update with a connected controller. (a connected device scan on aircraft change prompts for `hotkey` registry item deletion if not present). Hotkeys assigned to checklists are saved

11. `Restore Current Aircraft` expects to find `..._backup.json` in the APPDATA folder. It will check the `templates` app sub-folder if a backup file is not found in APPDATA. A subsequent save will output to APPDATA. 

12. Aircraft variants (`Configure` on aircraft select page or add-on aircraft panel options) will change the aircraft name and switch availabilty. Developing switches on the base variant is a good strategy. Changing variant will not trigger a default aircraft check or change in VFE, so you can launch the default aircraft, start VFE and leave this configuration for any other subsequent chosen variant, with support for shared switches. Restart VFE to change to the current variant configuration. 

13. Use `Backup Current Aircraft` and rename the created backup file to match the variant eg `aircraft_panels_C172SP_G1000_Passengers_backup.json` renamed to `aircraft_panels_C172SP_IFD_Passengers_Skis_backup.json`. **Also edit the 2nd line of the json file to the same name!** Start a flight with the variant in MSFS, restart VFE and click `Restore Current Aircraft`.



## Development

This project was developed through a collaborative process between the author and Google Gemini. 
- Role: Gemini assisted in advising on specific architectures for IPC, system tray app methods, developing specific functions, and optimizing logic.
- Oversight: All AI-generated code was manually reviewed and tested to ensure it meets project needs.


## Terminology
    

## 🛠️ Requirements

- Local MSFS 2024 Installation
- Controllers or keyboard for `hotkey` assignment
- Configured cockpit views trigered by `hotkey`


## 🚀 Installation & Setup

1. **Download** this release zip file and extract to an application folder of your choice.

2. **Dependencies** The release package is self-contained.
   
3. **Copy** the `vfe-bridge-module` folder to your MSFS 2024 community folder. 

4. **Configure** `Windows Time & Language -> Speech` to choose a default voice and volume for co-pilot checklist and checkpoint messages. Speech rate is configured to slightly faster than default.

5. **Optionally** 
    - Edit the `simvar_filter.json` file in the `templates` folder to allow or remove variables from the reference var list box in VFE, The default file contains entries unrelated to cockpit use. The strings will filter by a partial match on the simvar name. eg Remove all ATC variables by adding "ATC" to the list.
    Note: any manual editing of json files must strictly follow the delimiter and related syntax.
    Remove or rename simvar_filter.json to load all scanned variables.
    ```
    [
    "interactive ",
    "ORNITHOPTER",
    "MARSHALLER",
    "LIQUID DROPPING",
    "LIGHT AMBIENT",
    "JETWAY ", ...
    ```
6. **Optionally**
    - Click the *Import Preset Events for Aircraft* button to allow named events (provided by MobiFlight, see `CHANGELOG.md`) to be filtered, exported and loaded for the current aircraft.
    - eg toggle Autopilot in C172
    ```
    "C_172_AP": {
    "default_unit": "Number",
    "is_visible": true,
    "is_writable": true,
    "company": "Microsoft",
    "airframe": "Cessna 172",
    "system": "Autopilot",
    "rpn_evaluator": "(A:AUTOPILOT DISENGAGED, Bool) ! if{ (>K:AP_MASTER) (A:AUTOPILOT MASTER, Bool) if{ (A:AUTOPILOT FLIGHT DIRECTOR ACTIVE, Bool) ! if{ 1 (>K:TOGGLE_FLIGHT_DIRECTOR) } } (A:AUTOPILOT MASTER, bool) ! if{ (H:Generic_Autopilot_Manual_Off) } }"
    ```

7. Launch MSFS and once past the `Start` page, launch `VirtualFE.exe`. On first
use, select the `C172SP_G1000_Passengers` aircraft to see checklists in action:
    - Start a flight with the C172.
    - Wait for VFE to detect the aircraft
    - Select `Restore Current Aircraft`
    - `Main Panel` will appear in the panels list.
    - Click this panel to load the checklists

8. Edit formula to support aircraft and scenarios requiring conditional exeution and evaluated formula. Use native `Edit Formulae` button or an editor of your choice. Covers complex checks such as:
    - prop rpm condition, followed by magneto checks with RPM drop.
    - controls free and pilot movement detected
    - Example formula included in C172 takeoff checklist:
        - Waits for airspeed, vertical speed and ground clearamce 
        - Calls for flaps retract

```
    "climb_airspeed_flaps_up": {
      "display_name":       "VERIFY: 60 to 80knots - raise flaps",
      "description":        "At 60 knots, positive rate, obstacle clearance 400 ft, flaps up",
      "reference_var":      "Airspeed Indicated",
      "suspend_wait_for":   "{Airspeed Indicated} > 60 and {vertical speed} > 300 and {indicated altitude} - {ground altitude} > 400",
      "formula":            "RAW_RESULT",
      "range_check":        "'60kts,positive rate,400ft clearance, flaps retract' if RESULT > 60 else ''"
    },
```

## 💡 Application Context Help and Videos

VFE user interface contains Help buttons which display a dialogue describing the attached list box or section of the interface. There are links to related videos in the content.

`youtube` playlists provide a series of short references:
-  **[Introducing Virtual Flight Engineer](https://www.youtube.com/playlist?list=PLSde41Ft0Vro)**
- **[Virtual Flight Engineer version 3.0 Usage Videos](https://www.youtube.com/playlist?list=PLSde41Ft0Vro)**



## 💡 Checklist Workflow


```mermaid
---
config:
  layout: elk
  flowchart:
    curve: stepAfter
---
%%stepBefore linear
%%    linkStyle default interpolate linear

flowchart TD

    CheckpointTest[Checkpoint Test] --> Start
    BuildTest[Checklist Test] --> Start
    Hotkey[Hotkey Trigger] --> Start
    UIClick[Checklist Run] --> Start
    
    Start([Start Checklist\nWorkflow]):::ok --> Compile

    %% subgraph waitRow [" "]
    %%    direction LR
    %% end
    %% style waitRow fill:none,stroke:none

    Compile[Compile Checklist Payload\nRefresh Lvars\nReload Rules\nExpand Embedded] --> NextStep[Load next\npayload item]
    Compile --> |Formula or \nVarType Error| ChecklistFail([Checklist Fail]):::fail
    %%Compile --> |Expand Embedded\nChecklist| Compile
    NextStep --> Mode{Step Type?}
    %% ChecklistFail ~~~ Compile

    %% 1. Immediate
    Mode -->|Immediate| RunImm[Run Action Checkpoint]
    RunImm --> | MSFS\nCockpit Control | ImmResult{WASM\nSimconnect\n action & check :\n Succeeded ?}
    ImmResult -->|Yes| SetOk[status = succeed]:::ok
    ImmResult -->|No-\nMessage\nVoice| SetFail[status = fail]:::fail
    ImmResult --> |Yes| MSFS

    %% 2. Test and suspend
    Mode -->|Verify - Suspend| TestSusp[Run Verify Checkpoint\nWASM Simconnect]
    TestSusp -->|Pilot Action\n Completed| SetOk
    %%TestSusp --> ImmResult
    TestSusp -->|Needs pilot action| WaitSusp[status = pending<br/>Pause Checklist + timeout\nTelemetry Cycle check]:::pending
    WaitSusp -->|Pilot action\n completes| SetOk
    WaitSusp -->|Timeout expires| CheckFail[status = critical Checkpoint\nFail]:::fail
    %%WaitSusp -->|Telemetry\n Cycle| TestSusp
    WaitSusp --> Reminder0[Reminder]:::msfsaction
    TestSusp ~~~ WaitSusp
 
    %% 3. VFE or MSFS payload item
    Mode -->|Environment\n Payload Action| MSFS[MSFS or VFE\ncockpit view / msg /\n speech / delay]:::msfsaction
    MSFS --> SetOk[status = succeed]:::ok

    %% 4. Test and continue (non-blocking)
    Mode -->|Verify - Continue| TestCont[Run Verify Checkpoint\nWASM Simconnect]
    %%TestCont --> |Immediate Check | ImmResult
    TestCont -->|Pass| SetOk
    TestCont -->|Fail:\nNeeds\n pilot\n action| WatchCont[status = pending\n- 30sec timer eval loop\n- then eval active until<br> checklist end]:::pending
    WatchCont -.->|Main loop continues| MoreSteps
    WatchCont -->|Pilot action\n completed| SetOk
    WatchCont -->|Checklist End| SetFail
    WatchCont -->|Telemetry \nCycle\nEval Check| TestCont
    WatchCont -.-> |Reminder| MSFS
    %%WatchCont --> Reminder[Reminder]:::msfsaction
 

    %% Step aggregation

    SetOk --> MoreSteps{More\npayload\nitems?}
    SetFail --> MoreSteps
    CheckFail --> WfFail
    MoreSteps -->|Yes| NextStep
    MoreSteps -->|No| AnyPending{Suspend\n pending?}
    AnyPending -->|Yes| WaitSusp
    AnyPending -->|No| AllOk{All succeed?}
    AllOk --->|Yes| WfOk([Checklist:\n COMPLETED]):::ok    
    AllOk -->|No:\nSelect Item\n'⚡Run Item..'| WfMan([ChecklistFailed Items\n MANUAL COMPLETION]):::ok
    AllOk --->|No\nPending Open\nSteps Failed| WfFail([CHECKLIST:\n FAIL]):::fail
    AnyPending ~~~ WfMan
    AllOk ~~~ WfOk

    classDef ok fill:#14532d,stroke:#22c55e,stroke-width:2px,color:#dcfce7
    classDef msfsaction fill:#663399,stroke:#22c55e,stroke-width:2px,color:#dcfce7
    classDef pending fill:#78350f,stroke:#f59e0b,stroke-width:2px,color:#fef3c7
    classDef fail fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#fee2e2
```

	
## 📁 Project Folder Structure

**Client Application Folder**
```    
virtualFE_app_folder/
├── README.md
├── vfe_systray.exe
├── VirtualFE.exe
├── VirtualFE.log               [logger file]
├── VirtualFE_output.log        [stdout file]
├── VirtualFE_errors.log        [stderr file]
├── templates/
│   ├── aircraft_panels_C172SP_G1000_Passengers_backup.json
│   ├── aircraft_panels_DCDesigns_Concorde_backup.json
│   ├── simvars.json
│   └── simvar_filter.json
├── vfe-bridge-module/
│   ├── layout.json
│   ├── manifest.json
│   └── Modules/
│       ├── VFE-bridge-module.wasm
│       └── wasm.xml
└──  videos/
     └── Numbered 1-8 checklist development and test videos

```

**.. APPDATA \ Roaming \ MSFSvirtualFE Folder**

```    
MSFSvirtualFE/
├── settings.json           [application presistent settings]
├── aircraft_panels.json    [all aircraft framework data]
├── engine_debug.log        [VFE_tray.exe log file]
└── aircraft_panels_{aircraft name}.json
```
    
    
## 🚀 Roadmap
- [X] Extend to handle generic checklist named panel automation.
- [ ] Allow checklist trigger to run all panels in sequence registered with the same trigger. Version 3.4.0 limited to one checklist and one panel.
- [ ] Develop an online shared aircraft checklist facility
- [ ] Support aircraft variants transparently (rather then backup, copy, rename, restore strategy)
- [ ] Add more usage videos
- [X] Improved syncing of lists: Ordered Var -> Actions List Item -> Reference Switch
- [X] Shift+Esc interrupt of checklist
- [X] Interface text font scale in settings
- [ ] Develop templates for additional aircraft
- [ ] Extend Simconnect rpn string support to 512
- [X] Support aircraft change without restart
- [X] Popout lookup and edit dialogues for var and action lists
- [X] Scan B: vars and Simvars values on startup
- [X] Load user-selected control presets from MobiFlight events.txt
- [ ] Non-marketplace aircraft checklist XML scan and optional load of name and item names


## ⚖️ License

All rights reserved.


