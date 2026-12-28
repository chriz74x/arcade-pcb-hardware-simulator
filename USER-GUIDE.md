# HW Simulator — User Guide

For the v2.1 interface.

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
   | Psychic 5 | `psychic5.zip` (World version, ten files at the archive root) |
   | Ghosts'n Goblins | `gng.zip` or `gngb.zip` (complete gngb set) |

4. Click **Recheck ROMs**. If a board is unavailable, check the message beside it and replace the missing or incorrect set.
5. Click **Start** beside the game. Close and reopen the application to choose another board.

Original game ROMs are not included.

The selector checks `roms` beside the application first. If that folder is missing or cannot be used, it opens the system folder instead. Each game is checked separately, so a set already installed in the system folder still works when the local folder is empty or contains only the other game.

**Open ROM folder** opens the location shown. If the games use different folders, the game using the system folder has its own **Open ROM folder** button.

If macOS launches the app from a temporary location, the original adjacent folder may be out of reach. Quit, move the app in Finder to a writable folder with `roms` beside it, and reopen it. You can also use the system folder shown in the selector.

| System | System ROM folder |
| --- | --- |
| macOS | `~/Library/Application Support/HW Simulator/roms` |
| Windows | `%LOCALAPPDATA%\HW Simulator\roms` |

Both boards start running with **Realtime** selected and all eight domains in **FAST**. **Run** pauses or resumes the board. To reset it, hold and release **HOLD RESET** while running. The button reads **RESET HELD** until you release it.

Psychic 5 opens at 270 degrees and can be rotated to 90 degrees. Ghosts'n Goblins opens at 180 degrees and can be rotated to 0 degrees.

## 2. Simulator interface

![Normal layout with VIDEO PCB, arcade screen and EPROM selected](images/guide/psychic5-board.png)

- **Top:** execution modes, simulated time, run/reset and timing. The eight domains are CLOCK, CPU, FG (foreground), BG (background), SPRITE, MIXER, INPUT and AUDIO.
- **Left:** board selection, component selection, search and domain filters.
- **Centre:** arcade monitor, JAMMA controls, DIP switches and a digital Probe trace.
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
| Z / X | Player 1 buttons 1 / 2 |
| 5 / 6 | Coin 1 / 2 |
| 1 / 2 | Player 1 / 2 Start |
| 9 | Service |
| W / S / A / D | Player 2 up / down / left / right (Ghosts'n Goblins) |
| F / G | Player 2 buttons 1 / 2 (Ghosts'n Goblins) |

Select **Controls (P1/P2)** below the monitor. Both games have **COIN1**, **COIN2**, **SERVICE**, **P1_START** and **P2_START**. Psychic 5 also has **TEST** and an on-screen **Button 3**. Ghosts'n Goblins shows **SPARE** and **N/C** in their place. Direction, action and Start mouse buttons are momentary: release the mouse, or move off the button, to release that contact. Click outside the component search field to re-enable keyboard shortcuts.

### DIP switch banks

![Psychic 5 with DIP1 and DIP2 below the monitor and decoded settings in Inspect](images/guide/psychic5-dip.png)

1. Click **DIP1 / DIP2** below the monitor.
2. Each bank has eight numbered switches. ON closes the contact (up); OFF opens it (down).
3. The Inspect panel tells you which combination is selected. Change a single switch at a time.
4. On Psychic 5, DIP1 switch 3 ON disables **demo sound** in attract mode. Switch it back OFF to restore the normal setting.
5. Reset or restart the game if a setting is only read at startup.

The settings table in Inspect is the reference for lives, difficulty, cabinet, flip screen, coinage and other options.

## 4. Component inspection

In Ghosts'n Goblins, `A.` identifies the CPU PCB and `B.` the VIDEO PCB. Select **85606-A-2** and type `A.1F` or `1F` in the search box. Both find the same IC. On **85606-B-2**, use the full reference, for example `B.4A`.

- On Psychic 5, pick **CPU PCB** or **VIDEO PCB**.
- **Board:** logical placement. Tiles are coloured by domain.
- **List:** compact list. Use **Find component / net** to search, e.g. `V_Upos_5F`, `U7` or `V.CLK6M`. On Psychic 5, a prefix of `C_` means CPU PCB and `V_` means VIDEO PCB.
- **Physical PCB:** photographic placement. Scroll or use + / - to zoom, drag to pan, and press **Fit** to reset the camera.
- With the monitor docked, click **Expand** to use the centre column for the board. Click **Fit UI** to bring back the monitor and controls. **Fit** changes the camera only.

![Psychic 5 CPU PCB expanded into the centre column, with Fit UI above and unplaced parts below](images/guide/psychic5-physical.png)

*Colours identify the hardware domains.*

Move the pointer over a package, away from its pins, to read the placement note. **Tentative** means a likely match to the photograph. **Verified** means the part has been identified at that site. Neither confirms electrical continuity. **Unverified** counts provisional matches. Parts without photo coordinates appear under **UNPLACED**.

Click a component. In **Inspect**, the DIP drawing displays the notch, package number, pin functions and states. Select **Logic** to see functional units where a supported internal logic map exists. For complex parts, such as Z80s, EPROMs and YM2203s, the diagram groups pins by function.

## 5. Execution modes

| Mode | When to use it |
| --- | --- |
| FAST | Playing the game or reaching the desired screen at normal speed. Internal pin snapshots can be incomplete or stale. |
| PIN | Inspecting live terminal states and fault injection. Can be substantially slower on a busy board. |

Leave **Realtime** selected to target normal game speed. To control how far the simulation advances per screen update, clear **Realtime**, adjust **Ticks / refresh** with the arrows and enable **Run**. A smaller value slows the game down. The value is a tick budget, not a frame rate. In Signal Flow this field reads **Signal Flow timing**. Use the time controls in section 8 instead.

In Ghosts'n Goblins, you can switch FG, BG, SPRITE, MIXER, INPUT or AUDIO to PIN and leave the other domains in FAST. Selecting CLOCK or CPU in PIN runs the whole board in PIN.

For live inspection, select the relevant domain's **PIN** button. In Signal Flow, **Use PIN** requests PIN for the observed network and its applicable domains. **Live PIN** applies to the selected signal. Individual endpoints marked **(FAST)** can still show old values. If you see **PIN pending: step or run**, advance time before reading the signal.

A physical intervention automatically brings its affected domain(s) into PIN. A component or net may be shared by multiple domains. **Return to FAST** (in Signal Flow or the applicable Logic controls) requests accelerated execution. If a fault prevents that request the UI reports `PIN active: fault present`.

After an experiment, repair the intervention first, then return affected domains to FAST. For a clock trace, keep CLOCK in PIN while observing it. If clock animation stops in FAST, select PIN again and advance time.

## 6. Pin actions and fault injection

In the normal Inspect view, click a numbered DIP or Logic terminal to open **Pin actions**. In the Signal Flow PCB map, a direct pin click traces the net without opening the popup; in that workspace's right-hand DIP or Logic tab, a pin click both selects/traces the connected signal and opens Pin actions.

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

Use these tests **only in the simulator**. Do not copy virtual shorts or direct connections to a powered physical PCB.

## 7. Logic probe

1. Enable PIN for the observed domain.
2. Open Pin actions on a pin and click **Probe**. The Probe panel in the normal layout displays the part reference, pin number and function.
3. Watch the short sampled digital history. The pin marker and active intervention/probe list identify which pin is connected.
4. For a slow manual input, compare its current H/L state as well as the trace. The history is finite and a slow button press may fall outside the visible history.
5. To stop observing, use **Unprobe** on the observed terminal; attaching to another pin changes the selected probe.

![Probe close-ups of COIN1 input in two states](images/guide/native/coin-probe.webp)

*COIN1 input: idle high and held low using To GND.*

The probe displays sampled logic states; transitions between samples may be missed. Experiment 1 demonstrates an active-low cabinet input; experiments 2–4 show what an intact or broken clock looks like.

## 8. Signal Flow

1. Click **Signal Flow** in the left panel. Choose the PCB again if necessary.
2. Select **Trace Net / Logic State** and **Signal**. Zoom with the wheel and drag to pan. Click a package and choose a pin from the list, or click a pin directly on the board. Use **Choose pin** to start a new selection.
3. Read the net name and the lists of drivers, inputs and connectors. A triangle marks a driver and a square marks an input. A floating net or one with competing drivers has no single direction. Use the domain buttons to dim unrelated parts and **All** to show them again.
4. Click **Use PIN** and select **Slow motion**. The coloured paths show connections. A highlighted path alone does not mean that the signal is changing.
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
| Real time | Target normal emulated speed. PIN may run more slowly. |
| Slow motion | 1 microsecond per UI refresh (120 ticks on Psychic 5, 24 on Ghosts'n Goblins); observed domains and CLOCK are normally put in PIN unless explicitly overridden. |
| Pause | Stop advancing simulated time for inspection. |
| Clock step | Pause and advance to the next oscillator edge on Psychic 5 or by one tick on Ghosts'n Goblins. |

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
