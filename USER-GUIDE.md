# HW Simulator — User Guide

[Download the latest release](https://github.com/chriz74x/arcade-pcb-hardware-simulator/releases/latest) · [Hands-on experiments](EXPERIMENTS.md) · [Project README](README.md)

The boards are reconstructed from publicly available schematics. Full correspondence with the original hardware is not guaranteed. Behaviour and fault experiments may differ from a real board.

## 1. Start the simulator

1. Extract the entire ZIP or copy both **HW Simulator.app** and **roms** from the disk image to the same writable folder. Keep **roms** beside the app or **HW Simulator.exe**.
2. Open **HW Simulator**. If a warning appears on first launch:

   - **macOS:** If the app is blocked, click **Done**, then go to **System Settings > Privacy & Security > Open Anyway**.
   - **Windows:** If SmartScreen appears, click **More info > Run anyway**.

   The selector lists each game, its PCBs and the status of its ROM set.

3. Click **Open ROM folder**. Place your own archive in the folder, still zipped. Only the set for the game you want to run is required.

   | Game | Archive |
   | --- | --- |
   | Psychic 5 and Psychic 5 - Toyocom | `psychic5.zip` (World version, ten files at the archive root) |
   | Ghosts'n Goblins | `gng.zip` or `gngb.zip` (complete gngb set) |
   | Pac-Man | `pacman.zip` (Midway, ten files) |

4. Click **Recheck ROMs**. If a board is unavailable, check the message beside it and replace the missing or incorrect set.
5. Click **Start** beside the game. Close and reopen the application to choose another board.

Original game ROMs are not included.

For the Midway board, check that `pacman.zip` contains all ten files. The four program ROMs are `pacman.6e`, `pacman.6f`, `pacman.6h` and `pacman.6j`. The two graphics ROMs are `pacman.5e` and `pacman.5f`. The four PROMs are `82s123.7f`, `82s126.4a`, `82s126.1m` and `82s126.3m`.

The selector checks `roms` beside the application first. If that folder is missing or cannot be used, it opens the system folder instead. Each game is checked separately, so a set already installed in the system folder still works when the local folder is empty or contains only other games.

**Open ROM folder** opens the location shown. If the games use different folders, the game using the system folder has its own **Open ROM folder** button.

If macOS launches the app from a temporary location, the original adjacent folder may be out of reach. Quit, move the app in Finder to a writable folder with `roms` beside it, and reopen it. You can also use the system folder shown in the selector.

| System | System ROM folder |
| --- | --- |
| macOS | `~/Library/Application Support/HW Simulator/roms` |
| Windows | `%LOCALAPPDATA%\HW Simulator\roms` |

All four machine entries start running with **Realtime** selected and all domains in **FAST**. Click **Run** or press **Space** to pause or resume the board. When the search field has focus, Space enters a space in your query. To reset it, hold and release **HOLD RESET** while running. The button reads **RESET HELD** until you release it.

Both Psychic 5 variants open at 270 degrees and can be rotated to 90 degrees. Ghosts'n Goblins opens at 180 degrees and can be rotated to 0 degrees. Pac-Man opens at 0 degrees and can be rotated to 180 degrees.

For **Psychic 5 - Toyocom**, open **Physical PCB → VIDEO PCB** and click a Toyocom package to inspect its discrete circuit. Use **`< PCB`** to return. The [Toyocom circuit guide](README-Toyocom.md) explains the three modules and identifies their ICs.

## 2. Simulator interface

![Normal layout with VIDEO PCB, arcade screen and EPROM selected](images/guide/psychic5-board.png)

- **Top:** execution modes, simulated time, run/reset and timing. On Psychic 5 and Ghosts'n Goblins the eight domains are CLOCK, CPU, FG (foreground), BG (background), SPRITE, MIXER, INPUT and AUDIO. Pac-Man uses CLOCK, CPU, VIDEO, SPRITE, INPUT and AUDIO.
- **Left:** board selection, component selection, search and domain filters.
- **Centre:** arcade monitor, cabinet controls, DIP switches and a digital Probe trace.
- **Right:** Inspect, where a part's package, pins, actions and internal logic can be examined.

Click **About** at the top of Inspect for the game title, simulator version, credits and schematic sources. Click **Close** to return.

A PCB is a printed circuit board. An IC (integrated circuit) is a chip with numbered metal terminals, called pins or legs. A **net** is an electrical connection joining terminals; one or more outputs can drive it, and inputs read its state. Pins marked NC have no original board connection. A bus is a group of related signals, such as the address or data lines of a memory chip.

| Mark | Colour | Meaning |
| --- | --- | --- |
| H | Red | High (logic 1). |
| L | Blue | Low (logic 0). An active-low signal can be asserted at L. |
| P | Yellow | Observed signal transition. |
| Z | Gray | Floating or high impedance. No active drive; the connection may still be physically present. |
| Contention | Amber / yellow outline | Conflicting drivers. Signal Flow also marks multiple active drivers in amber, even when they agree; no unique direction is assumed. |
| Selected / Probe | Cyan accents or marked outline | Selection, traced path or attached probe, depending on context. |
| Fault | Marker or badge | A physical intervention is present. The pin actions and active-interventions list identify it. |

An isolated output can still have an internal H/L drive. It cannot deliver that drive to the disconnected PCB track. A floating **input** may be interpreted by its IC as 0 or 1.

## 3. Arcade controls and DIP switches

| Key | Function |
| --- | --- |
| Arrow keys | Player 1 directions |
| Z / X | Player 1 buttons 1 / 2 (Psychic 5 and Ghosts'n Goblins) |
| 5 / 6 | Coin 1 / 2 |
| 1 / 2 | Player 1 / 2 Start |
| 9 | Service |
| W / S / A / D | Player 2 up / down / left / right (Ghosts'n Goblins and Pac-Man cocktail inputs) |
| T | Pac-Man Test |
| F / G | Player 2 buttons 1 / 2 (Ghosts'n Goblins) |

Select **Controls (P1/P2)** below the monitor. Psychic 5 and Ghosts'n Goblins have **COIN1**, **COIN2**, **SERVICE**, **P1_START** and **P2_START**. Psychic 5 also has **TEST** and an on-screen **Button 3**. Ghosts'n Goblins shows **SPARE** and **N/C** in their place. Direction, action and Start mouse buttons are momentary: release the mouse, or move off the button, to release that contact. Click outside the component search field to re-enable keyboard shortcuts.

On Pac-Man, wait for the startup tests to finish, press **5** for Coin 1 and **1** for Start 1. Use the arrow keys. There are no action buttons. The upright cabinet shares the main joystick between turns. W/A/S/D operate the separate cocktail contacts. **9** is Service. Hold **T** for Test, or use the on-screen **Test** switch and turn it off afterwards.

### Board volume

With the monitor embedded, use the slider below the picture. When the monitor is detached, use **Detached monitor tools** below the PCB in the **main window**. The slider adjusts the circuit potentiometer in PIN, FAST and mixed modes. Switching modes or resetting the board preserves the setting.

| Board | Control | Initial position |
| --- | --- | --- |
| Psychic 5 | RV1, 1 kΩ | 75% |
| Ghosts'n Goblins | VR1, 10 kΩ | 50% |
| Pac-Man | R91, 10 kΩ | 80% |

### DIP switch banks

![Psychic 5 with DIP1 and DIP2 below the monitor and decoded settings in Inspect](images/guide/psychic5-dip.png)

1. Click **DIP1 / DIP2** below the monitor, or **DIP1** on Pac-Man.
2. Each bank has eight numbered switches. ON closes the contact (up); OFF opens it (down).
3. The Inspect panel tells you which combination is selected. Change a single switch at a time.
4. On Psychic 5, DIP1 switch 3 ON disables **demo sound** in attract mode. Switch it back OFF to restore the normal setting.
5. Reset or restart the game if a setting is only read at startup.

Inspect decodes the available options for the selected board.

### Pac-Man DIP1 (UD9)

![UD9 default selection with switch 2 on and Set FD, Received FD](images/pacman/dip.png)

The eight switches below the picture operate UD9. Select UD9 on the board and open **Controls (P1/P2)** to inspect its sixteen terminals. ON closes a contact to ground. **Set** is the active-low setting. **Received** combines signals sampled at several receivers and can lag a change until the circuit advances. A switch on the package connects terminal *n* to terminal *17 − n*.

Read each pair in the order shown in Inspect, higher switch number first. For example, SW2 ON and SW1 OFF gives one credit per coin.

| Pair position | SW2 / SW1 — Coinage | SW4 / SW3 — Lives | SW6 / SW5 — Bonus |
| --- | --- | --- | --- |
| OFF / OFF | 2 coins / 1 credit | 5 | None |
| OFF / ON | 1 coin / 2 credits | 3 | 20,000 |
| ON / OFF | 1 coin / 1 credit | 2 | 15,000 |
| ON / ON | Free play | 1 | 10,000 |

- **7 — Rack test** asks the game to clear racks for testing. Leave it OFF for normal play.
- **8 — Freeze** asserts `/WAIT` at UB6 pin 24 and inhibits watchdog counting. The CPU waits while the raster continues. Switch it OFF to resume. **Pause** stops simulated time as well.
- To restore the starting setting (`FD`), turn only switch 2 ON. Cabinet selection uses J2.R separately.

## 4. Component inspection

In Ghosts'n Goblins, `A.` identifies the CPU PCB and `B.` the VIDEO PCB. Select **85606-A-2** and type `A.1F` or `1F` in the search box. Both find the same IC. On **85606-B-2**, use the full reference, for example `B.4A`.

- On Pac-Man, choose **Midway**. Search for `UB6` for the CPU or `UF7` for the colour PROM.
- On Psychic 5, pick **CPU PCB** or **VIDEO PCB**.
- **Board:** logical placement. Tiles are coloured by domain.
- **List:** compact list. Use **Find component / net** to search, e.g. `V_Upos_5F`, `U7` or `V.CLK6M`. On Psychic 5, a prefix of `C_` means CPU PCB and `V_` means VIDEO PCB.
- **Physical PCB:** placement from photographs or KiCad data. Scroll or use + / - to zoom, drag to pan, and press **Fit** to reset the camera.
- With the monitor docked, click **Expand** to use the centre column for the board. Click **Fit UI** to bring back the monitor and controls. **Fit** changes the camera only.

![Psychic 5 CPU PCB expanded into the centre column, with Fit UI above and unplaced parts below](images/guide/psychic5-physical.png)

*Colours identify the hardware domains.*

On Pac-Man the KiCad reproduction supplies reference positions, origins and pad IDs where available. **Body inferred** marks an estimated package outline. The separate **INFERRED refs, sites and pads** strip contains estimated locations. Use the placement note before matching a virtual terminal to a real PCB. A logical link in Signal Flow gives connectivity, not the physical route of the copper.

On the photographic layouts, move the pointer over a package, away from its pins, to read the placement note. **Tentative** means a likely match to the photograph. **Verified** means the part has been identified at that site. Neither confirms electrical continuity. **Unverified** counts provisional matches. Parts without photo coordinates appear under **UNPLACED**.

Click a component. In **Inspect**, the DIP drawing displays the notch, package number, pin functions and states. Select **Logic** to see functional units where a supported internal logic map exists. For complex parts, such as Z80s, EPROMs and YM2203s, the diagram groups pins by function.

### Cabinet edge connectors

Select **C_JAMMA1** in Psychic 5, **A.EDGE** in Ghosts'n Goblins or **J2** in Pac-Man and open **Inspect** to see the contact labels, functions and nets.

#### Psychic 5

| Contact | Function | Net |
|---|---|---|
| 1 | GND | GND |
| 2 | GND | GND |
| 3 | +5 V | VCC |
| 4 | +5 V | VCC |
| 5 | -5 V | — |
| 6 | +12 V | +12V |
| 8 | COUNTER1 | C.JAMMA_COIN1 |
| 9 | LOCKOUT1 | GND |
| 10 | SP+ | C.SP+ |
| 11 | NC | — |
| 12 | VIDEO-R | C.RGB_RED |
| 13 | VIDEO-B | C.RGB_BLUE |
| 14 | VIDEO-GND | GND |
| 15 | TEST | C.JAMMA_TEST |
| 16 | COIN1 | C.JAMMA_COIN1 |
| 17 | P1-START | C.JAMMA_P1_START |
| 18 | P1-UP | C.JAMMA_P1_UP |
| 19 | P1-DOWN | C.JAMMA_P1_DOWN |
| 20 | P1-LEFT | C.JAMMA_P1_LEFT |
| 21 | P1-RIGHT | C.JAMMA_P1_RIGHT |
| 22 | P1-BUTTON1 | C.JAMMA_P1_BUTTON1 |
| 23 | P1-BUTTON2 | C.JAMMA_P1_BUTTON2 |
| 24 | P1-BUTTON3 | C.JAMMA_P1_BUTTON3 |
| 25 | NC | — |
| 26 | NC | — |
| 27 | GND | GND |
| 28 | GND | GND |
| A | GND | GND |
| B | GND | GND |
| C | +5 V | VCC |
| D | +5 V | VCC |
| E | -5 V | — |
| F | +12 V | +12V |
| J | COUNTER2 | C.JAMMA_COIN2 |
| K | LOCKOUT2 | GND |
| L | SP- | C.SP- |
| M | NC | — |
| N | VIDEO-G | C.RGB_GREEN |
| P | VIDEO-SYNC | C./CSYNC |
| R | SERVICE | C.JAMMA_SERVICE |
| S | TILT | — |
| T | COIN2 | C.JAMMA_COIN2 |
| U | P2-START | C.JAMMA_P2_START |
| V | P2-UP | C.JAMMA_P2_UP |
| W | P2-DOWN | C.JAMMA_P2_DOWN |
| X | P2-LEFT | C.JAMMA_P2_LEFT |
| Y | P2-RIGHT | C.JAMMA_P2_RIGHT |
| Z | P2-BUTTON1 | C.JAMMA_P2_BUTTON1 |
| a | P2-BUTTON2 | C.JAMMA_P2_BUTTON2 |
| b | P2-BUTTON3 | C.JAMMA_P2_BUTTON3 |
| c | NC | — |
| d | NC | — |
| e | GND | GND |
| f | GND | GND |

#### Ghosts'n Goblins

| Contact | Function | Net |
|---|---|---|
| 5 | R | VIDEO_R |
| 6 | B | VIDEO_B |
| 9 | 1P SHOT2 | CTRL0 |
| 10 | 1P SHOT1 | CTRL1 |
| 11 | 1P UP | CTRL4 |
| 12 | 1P DOWN | CTRL5 |
| 13 | 1P LEFT | CTRL6 |
| 14 | 1P RIGHT | CTRL7 |
| 15 | GND | GND |
| 16 | 1P SELECT | CTRL13 |
| 17 | D4 | CTRL19 |
| 18 | COIN1 | CTRL17 |
| 19 | GND | GND |
| 22 | Counter +12 V | A4_12V |
| 23 | COUNTER 1 | COUNTER1_OUT |
| 24 | Speaker + | SP_PLUS |
| 25 | +12 V | A4_12V |
| 26 | GND (12 V) | GND |
| E | G | VIDEO_G |
| F | CMP SYNC | VIDEO_CSYNC |
| K | 2P SHOT2 | CTRL2 |
| L | 2P SHOT1 | CTRL3 |
| M | 2P UP | CTRL8 |
| N | 2P DOWN | CTRL9 |
| P | 2P LEFT | CTRL10 |
| R | 2P RIGHT | CTRL11 |
| S | GND | GND |
| T | 2P SELECT | CTRL12 |
| U | D5 | CTRL18 |
| V | COIN2 | CTRL16 |
| W | GND | GND |
| Z | Counter +12 V | A4_12V |
| a | COUNTER 2 | COUNTER2_OUT |
| b | Speaker - | SP_MINUS |
| c | +12 V | A4_12V |
| d | GND (12 V) | GND |

#### Pac-Man — Midway J2

Use the letter or number printed on the contact. J2 has two rows of 22 contacts. For a first check, follow **J** to the Coin 1 receiver at UE8 pin 12 and compare the idle level with the level after pressing **5**.

| J2 contacts | Function in the simulator |
| --- | --- |
| N, M, 11, 14 | P1 up, left, right, down |
| 12, P, 13, V | Cocktail up, left, right, down |
| J, 8 | Coin 1, Coin 2 |
| L, 10 | Start 1, Start 2 |
| 9, K, R | Service, Test, cabinet selection |
| T, 16, U | Red, green, blue through the output resistors |
| 17 | Composite sync through R36 |
| F, H | Differential speaker output from UA11 |

## 5. Execution modes

| Mode | When to use it |
| --- | --- |
| FAST | Playing the game or reaching the desired screen at normal speed. Internal pin snapshots can be incomplete or stale. |
| PIN | Inspecting live terminal states and fault injection. Can be substantially slower on a busy board. |

Leave **Realtime** selected to target normal game speed. To control how far the simulation advances per screen update, clear **Realtime**, adjust **Ticks / refresh** with the arrows and enable **Run**. A smaller value slows the game down. The value is a tick budget, not a frame rate. In Signal Flow the toolbar shows **Signal Flow timing**. Run and Realtime indicate the current state. Use the time controls in section 8. Leaving Signal Flow restores your ordinary Run, Realtime and tick settings.

In Ghosts'n Goblins, you can select PIN separately for FG, BG, SPRITE, MIXER, INPUT or AUDIO. Shared signals can bring other domains into PIN too. Selecting CLOCK or CPU in PIN runs the entire board in PIN.

In Pac-Man, start in FAST, pause, then select **PIN** for CPU and inspect UB6. The board keeps its current tick. While the game is running, the switch may remain pending briefly. Keep the game running to observe transitions. Select **FAST** again to resume accelerated execution. No reset is needed.

Read the effective buttons. Blue means PIN and green means FAST. In a mixed configuration neither global button is highlighted. **Board**, **List** and **Physical PCB** keep PIN colours and dim FAST parts. Dimmed parts are still selectable. The normal colours return in all-PIN or all-FAST. Search and manual filters still apply.

On Pac-Man a probe or intervention can keep one or more domains in PIN. The others can continue in FAST. A shared signal can bring several domains into PIN. Wait for the mode change to finish before reading a pin. Disconnect the probe and repair outstanding interventions to release their constraints. Manual PIN choices remain in effect.

In Signal Flow, click a PCB pad to observe its signal directly from all FAST, even while paused. **Follow Signal** and **Signal Activity** automatically activate the PIN domains needed for the selected terminal. You can inspect the current level without advancing time or attaching a probe. Run or step to see changes. **Use PIN** is an explicit choice that persists when you leave Signal Flow. Closing the view releases automatic requests while preserving manual settings, faults and probes. **Live PIN** applies to the selected signal. Individual endpoints marked **(FAST)** can still show old values. If you see **PIN pending: step or run**, advance time before reading the signal.

A physical intervention automatically brings its affected domain(s) into PIN. A component or net may be shared by multiple domains. **Return to FAST** (in Signal Flow or the applicable Logic controls) requests accelerated execution. If a fault prevents that request the UI reports `PIN active: fault present`.

After an experiment, repair the intervention first, then return affected domains to FAST. For a clock trace, keep CLOCK in PIN while observing it. If clock animation stops in FAST, select PIN again and advance time.

## 6. Pin actions and fault injection

In the normal Inspect view, click a numbered DIP or Logic terminal to open **Pin actions**. In the Signal Flow PCB map, a direct pin click traces the net without opening the popup; in that workspace's right-hand DIP or Logic tab, a pin click both selects/traces the connected signal and opens Pin actions.

Click **Close** or click outside **Pin actions** to close the window. An outside click leaves the control underneath untouched.

![Two inverter units with an unrelated pin intervention](images/guide/native/unused-pin.webp)

*One unused output is forced low while the clock output remains connected. You can inspect pin 2 while Follow Signal continues to trace pin 12.*

![5F EPROM with a jumper from A5 to VCC](images/guide/native/jumper.webp)

*The package and active-intervention list identify the jumper endpoints.*

| Action | Simulated physical effect |
| --- | --- |
| Lift | Isolate the package leg from its original board connection. |
| To GND | Force a low logic state. |
| To VCC | Force a high logic state. |
| Jumper A / Jumper B | Select the two endpoints of a virtual wire. Choose A first, then B on another terminal. |
| Cut trace / Mend trace | Open or restore the selected terminal's board branch. Other pads remain connected. |
| Open link / Restore link | Disconnect or reconnect a supported two-terminal link without lifting either leg. |
| Remove component / Refit component | Disconnect or reconnect the entire component model. |
| Repair pin | Remove interventions on that terminal, including a jumper touching it. |
| Repair component | Restore the selected part and its interventions. It does not remove unrelated faults elsewhere. |
| Remove jumper | Remove the installed bench wire. Cancel jumper A abandons an unfinished first endpoint. |

On Psychic 5, select **CPU PCB**, find `C_R11` and click **Open link** in Inspect. The same button becomes **Restore link**. Click it to reconnect the resistor. Ghosts'n Goblins does not offer this action.

To force **only the isolated leg**, use **Lift** first, then **To GND** or **To VCC**. If the leg is still seated, the connected net can be affected, including other chips. The two force levels are mutually exclusive. One jumper can be installed at a time. A jumper between two seated pins may join their nets.

Click outside **Pin actions** to close it. Select **Probe** explicitly to attach the probe to a terminal. Moving a probe, closing the popup and changing views all preserve faults. For example, **To GND** on seated UF7 pin 3 removes the D2 contribution to red. **Repair pin** restores that connection. **Repair all** clears outstanding interventions across the board.

Use these tests **only in the simulator**. Do not copy virtual shorts or direct connections to a powered physical PCB.

## 7. Logic probe

1. Click a terminal in **DIP** or **Logic** to open **Pin actions**.
2. Click **Probe**. The simulator automatically switches the required domains to PIN. The Probe panel in the normal layout displays the part reference, pin number and function.
3. Watch the short sampled digital history. The pin marker and active intervention/probe list identify which pin is connected.
4. For a slow manual input, compare its current H/L state as well as the trace. The history is finite and a slow button press may fall outside the visible history.
5. To stop observing, use **Unprobe** on the observed terminal or **Disconnect probe** in the active list. Disconnecting restores your requested modes wherever possible. Domains you selected manually for PIN or that still need PIN because of a fault stay in PIN. Choosing **Probe** on another terminal moves the probe and updates the required domains.

![Probe close-ups of COIN1 input in two states](images/guide/native/coin-probe.webp)

*COIN1 input: idle high and held low using To GND.*

The probe displays sampled logic states; transitions between samples may be missed. Experiment 1 demonstrates an active-low cabinet input; experiments 2–4 show what an intact or broken clock looks like.

## 8. Signal Flow

![Pac-Man Signal Flow with the scope recording UB6 pin 6](images/pacman/flow.png)

Connect **Probe** in Pin actions to display the oscilloscope below the map. The trace stays visible while you switch between **Signal**, **DIP** and **Logic** or detach the monitor. Tracing a net on the map leaves the probe where you connected it.

1. Click **Signal Flow** in the left panel. Choose the PCB again if necessary.
2. Select **Trace Net / Logic State** and **Signal**. Zoom with the wheel and drag to pan. Click a package and choose a pin from the list, or click a pin directly on the board. Use **Choose pin** to start a new selection.
3. Read the net name and the lists of drivers, inputs and connectors. A triangle marks a driver and a square marks an input. A floating net or one with competing drivers has no single direction. Use the domain buttons to dim unrelated parts and **All** to show them again.
4. Select **Slow motion** or use **Clock step** for a single step. Both activate the required PIN domains automatically. The coloured paths show connections. A highlighted path alone does not mean that the signal is changing.
5. Click **Signal Activity** to count changes over a sample interval. On Psychic 5, select **VIDEO PCB**, `V_U38` pin 9 (`Q2`). The 6 MHz clock changes twice per cycle.

![Psychic 5 Signal Activity on V.CLK6M](images/guide/psychic5-activity.png)

*V.CLK6M. Look for 12 transitions per microsecond at 6 MHz. Pulses between samples may be missed.*

For **Bus view**, select an address or data pin. Try `V_Upos_5F` pin 5 (`A5`) on Psychic 5 or `A.11L` pin 8 (`A0`) on Ghosts'n Goblins. Click a bit to inspect its net. An X in the hexadecimal value indicates an unresolved digit.

![Psychic 5 Bus view with bit 5 selected in the 15-bit foreground ROM address bus](images/guide/psychic5-bus.png)

### From one PCB to the other

1. On Ghosts'n Goblins, select **85606-A-2** and **Trace Net / Logic State**. Choose `A.3D` pin 11 (`/Y4`).
2. In **Signal**, find `/OKOUT`. The output drives the clock input of `B.14D` on the video board. Under **Passive / connector**, both halves of the connector appear.

![Ghosts'n Goblins — A.3D pin 11 and both CN1.B contacts on /OKOUT](images/guide/gng-cross.png)

3. Click the **B.CN1.B pin 20** row. The map changes to **85606-B-2**. The arrow on a connector row names its mate's board. The part reference at the start of the row tells you which board the click will select.
4. Select **B.14D pin 11** to inspect `CLK`, or **A.CN1.B pin 20** to go back to the CPU board.

![Ghosts'n Goblins — B.CN1.B pin 20 selected on 85606-B-2 with B.14D listed as the input](images/guide/gng-other.png)

*The connector is selected on the video board. FAST snapshot / mixed warns that some displayed levels may be stale.*

On Psychic 5, return to `V_U38` pin 9. Find `V_CN1` pin 20 and click **C_CN1 pin 31** to cross to the CPU PCB. The same connection is labelled `V.CLK6M` on the video side and `C.CLK6M0` on the CPU side.

### Time controls

| Control | Effect |
| --- | --- |
| Real time | Target normal emulated speed. PIN may run more slowly. **Space** switches between Pause and Real time in this view. |
| Slow motion | 120 ticks on Psychic 5 or 24 on Ghosts'n Goblins (1 µs), 256 ticks on Pac-Man (about 6.94 µs) per refresh. Observed domains and CLOCK are normally put in PIN unless explicitly overridden. |
| Pause | Stop advancing simulated time for inspection. |
| Clock step | Pause and advance to the next oscillator edge on Psychic 5 or by one tick on Ghosts'n Goblins or Pac-Man. |

## 9. Follow Signal and Component Logic View

**Trace Net / Logic State** shows one electrical connection. **Follow Signal** continues through supported chips, from input to output or back towards the source.

1. On Psychic 5, choose **VIDEO PCB** in Signal Flow. Select `V_U38` pin 9 and click **Follow Signal**.
2. Select **Downstream** and set **Depth** to 2. Depth counts package stages, from 1 to 8. Dashed cyan lines show dependencies, S1 and S2 identify successive stages and T marks a terminal.
3. Click **Logic**. The second flip-flop is outlined in cyan. Compare its outputs with its feedback input. Switch to **DIP** for the package pin numbers or **Signal** for the list of stages.
4. To follow the sources instead, click **Upstream**. To change the starting point, click a connected terminal in **Logic** or **DIP** and close **Pin actions** without applying a fault.

![Psychic 5 — Downstream from V_U38 pin 9 at depth 2 with the second flip-flop selected](images/guide/psychic5-logic.png)

### Following a gate in Ghosts'n Goblins

1. Select **85606-A-2**, then `A.4L` pin 4 (`2A`) on `HS_N`.
2. Click **Follow Signal**, **Downstream** and set **Depth** to 2. Open **Signal**.
3. Read **Stage 1**. The path crosses the second AND gate from pin 4 (`2A`) to pin 6 (`2Y`). **Stage 2** ends at `A.R40.1`, marked **Boundary**. This tells you where tracing stops, not whether the resistor is open.
4. Click **Logic** to locate the gate. Select pin 6, close the popup and choose **Upstream** to trace the inputs feeding the output.

![Ghosts'n Goblins — Follow Signal from A.4L pin 4 through pin 6 to A.R40.1](images/guide/gng-follow.png)

![Logic view of the second U38 flip-flop before and after a D2 fault](images/guide/native/divider.webp)

*Compare the original feedback input with the isolated input held at GND. The detailed explanation is in [experiment 4](EXPERIMENTS.md#4-follow-a-clock-through-a-flip-flop).*

High-impedance/isolated branches and unsupported complex ICs can end the path. Dashed lines show logical dependencies; animated pulses indicate observed PIN transitions.

## 10. Detachable monitor

- Click **Detach monitor** next to the rotation controls. On macOS and Windows the monitor opens in a native separate window that can be moved and resized.
- In Signal Flow, detaching frees the right column for DIP and Logic.
- Click **Attach monitor** in the main window, **Attach** in the detached window, or close the detached window to dock it again.
- Click **Signal Flow** again to return to the ordinary workspace.

## Hands-on experiments

[Open the illustrated experiments](EXPERIMENTS.md) for practical circuit inspection and fault injection.
