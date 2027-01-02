# HW Simulator v2.5.2

Explore the arcade boards behind Jaleco Psychic 5 (1987), Capcom Ghosts'n Goblins (1985) and Midway Pac-Man (1980). Trace signals between chips, introduce electrical faults and see how they affect the picture, sound and gameplay.

## What's new in v2.5.2

Realtime simulation now runs at a consistent speed across monitor refresh rates, including when moving the window between displays.

## What's new in v2.5.1

- **Follow Signal** makes it easier to distinguish electrical connections between pins from logical dependencies inside each chip.
- A **legend below the PCB** explains the lines, arrows and markers in each Signal Flow mode.

## What's new in v2.5.0

**Psychic 5 Hybrid** is an experimental variant of the original Jaleco Psychic 5 board. It replaces three Toyocom modules on the video board with discrete circuits reconstructed from a physical Psychic 5 bootleg PCB. The replacements take over video timing from one N-8633-S and the foreground (FG) and background (BG) layers from two N-8633-V modules.

| Original Toyocom module | Reconstructed circuit |
|---|---|
| N-8633-S · Video timing | 14 ICs generate and distribute the horizontal and vertical timing signals. |
| N-8633-V · Foreground (FG) | 9 ICs fetch tile codes and attributes for the foreground, including text and title graphics. |
| N-8633-V · Background (BG) | 9 ICs fetch tile codes and attributes for the scrolling playfield. |

Choose **Psychic 5 - Toyocom** to try the variant or **Psychic 5** for the original board. Both use the same World ROM set, `psychic5.zip`.

Open **Physical PCB → VIDEO PCB** and click a Toyocom package to inspect its ICs and pins. Use **`< PCB`** to return to the video board. The [Toyocom circuit guide](README-Toyocom.md) explains the three circuits and identifies all 32 ICs in annotated photographs.

## Download

See [GitHub Releases](https://github.com/chriz74x/arcade-pcb-hardware-simulator/releases) for published macOS and Windows builds. Supply your own [ROM sets](#installation). If you are upgrading, keep your existing `roms` folder.

## What's new in v2.4.0

- **Workspace** — All three boards share the same controls. Signal Flow expands the PCB so you can follow a path while keeping the game and signal readings in view.
- **Signal Flow** — Click a pin on the PCB. Use **Trace Net** to see its connections, **Signal Activity** to count transitions, **Bus View** to read data or addresses, and **Follow Signal** to trace the logic upstream or downstream.
- **Logic probe** — Connect the probe from the Signal panel to see the waveform while you inspect the circuit.
- **Updates** — Open **About** to check for a new release or turn automatic checks on or off. When a new version is available, you can read the release notes and download it from the app.

[Full release notes](https://github.com/chriz74x/arcade-pcb-hardware-simulator/releases/tag/v2.4.0)

## Documentation

- [Illustrated User Guide](USER-GUIDE.md) — installation, simulator controls and circuit inspection.
- [Hands-on Hardware Experiments](EXPERIMENTS.md) — 31 illustrated experiments covering signal tracing, fault injection and circuit behaviour.

## What's new in v2.3.1

Shorter component and pin tooltips hide stale FAST readings. About lists simulator, board and library credits separately.

## What's new in v2.3

- **Pac-Man** joins the workbench. Play a game, pause it and inspect the Midway logic board without resetting the Z80. Try the [ten Pac-Man experiments](EXPERIMENTS.md#pac-man).
- **Volume** adjusts the board potentiometer below the monitor. Use RV1 on Psychic 5, VR1 on Ghosts'n Goblins and R91 on Pac-Man.
- **Mixed modes** are visible in Board, List and Physical PCB. Components in PIN keep their domain colours. FAST components dim and remain selectable.
- **Signal Flow** now shows the oscilloscope when you connect a probe. Keep the trace in sight while switching between Signal, DIP and Logic.

### Pac-Man on the bench

<a href="images/pacman/physical.png"><img src="images/pacman/physical.png" alt="Pac-Man in play with the Midway Physical PCB and Z80 package at UB6" width="1000"></a>

*Pac-Man PCB with the Z80 selected. The layout follows the KiCad reproduction. The **INFERRED** strip groups components with estimated positions.*

| Domain | What to follow |
| --- | --- |
| CLOCK | Oscillator, dividers and raster timing |
| CPU | Z80, address decoding and memory transactions |
| VIDEO | Character data, colour lookup and RGB outputs |
| SPRITE | Moving characters, counters and line memory |
| INPUT | Cabinet controls, DIP switches and Freeze |
| AUDIO | Wavetable circuit, R91 and the LM1877 amplifier |

<a href="images/pacman/flow.png"><img src="images/pacman/flow.png" alt="UB6 pin 6 in Signal Flow, with the clock trace below the board and Logic at right" width="1000"></a>

*Pin 6 of UB6 carries the CPU clock. The probe records transitions while Logic shows the other Z80 terminals. Select a pin and choose **Probe** to connect it.*

## What's new in v2.2

You can inspect the cabinet edge connector on Psychic 5 and Ghosts'n Goblins. Zoom in on the physical PCB to read the contact labels, then click a contact to open **Pin actions**. Click outside the popup to close it.

## What's new in v2.1

In Ghosts'n Goblins, you can select PIN separately for FG, BG, SPRITE, MIXER, INPUT or AUDIO. Shared signals can bring other domains into PIN too. Selecting CLOCK or CPU in PIN runs the entire board in PIN.

## Features

- Native application for macOS and Windows.
- **Board selector:** choose a game at startup. Open the ROM folder and recheck the archives without leaving the selector.
- **PIN mode:** inspect live pin states and use the controls while the circuit runs.
- **Realtime:** all three games start running with Realtime selected. The monitor opens at 270 degrees for Psychic 5, 180 degrees for Ghosts'n Goblins and 0 degrees for Pac-Man.
- Explore paired CPU and VIDEO PCBs or a single Midway logic board in Board, Physical PCB and List.
- Inspect address and data buses and use the logic probe to follow a pin over time.
- **Pin actions:** select a pin in DIP or Logic to lift it, cut a trace, add a jumper or force a level with GND or VCC.
- Component removal, refit and repair.
- Original program execution on two Z80s in Psychic 5, an MC6809 and a Z80 in Ghosts'n Goblins, and one Z80 in Pac-Man.
- Foreground, background, sprite and video mixer simulation.
- Dual YM2203 FM and SSG audio on Psychic 5 and Ghosts'n Goblins, and wavetable sound on Pac-Man.
- JAMMA and Midway cabinet controls and interactive DIP switch configuration.

## Signal tracing and inspection

<a href="images/guide/psychic5-logic.png"><img src="images/guide/psychic5-logic.png" alt="Psychic 5 — Follow Signal and the two flip-flops in V_U38" width="1000"></a>

*Downstream signal tracing from the 74LS74 clock divider on the VIDEO PCB, with the second flip-flop selected in Logic.*

- **Signal Flow:** trace a net on one board or across mating CPU and VIDEO connectors.
- **Signal Activity:** display of observed signal transitions in PIN mode.
- **Follow Signal:** click a PCB pad to trace a signal upstream or downstream through 1–8 stages. The required domains switch to PIN automatically.
- **Component Logic View:** internal logic gates and functional blocks with live terminal states and synchronised signal tracing.
- **Timing controls:** real-time execution, slow motion, pause and clock stepping.
- **Detachable monitor:** separate native arcade monitor window on macOS and Windows.

## Simulation architecture

Two complementary execution modes:

- **PIN:** digital simulation at component and terminal level, including logic states, floating signals, bus contention and signal propagation.
- **FAST:** optimised functional simulation for real-time execution. Internal pin states can be incomplete or out of date.

Choose PIN or FAST for each domain. Probes and faults automatically activate PIN where needed. Faults persist until you repair them, even if you move or disconnect the probe.

## Simulator interface

<a href="images/guide/psychic5-board.png"><img src="images/guide/psychic5-board.png" alt="Psychic 5 — VIDEO PCB and foreground EPROM at 5F" width="800"></a>

*VIDEO PCB logical layout, arcade monitor, domain controls and inspection of the 27256 foreground EPROM at position 5F.*

<a href="images/guide/psychic5-dip.png"><img src="images/guide/psychic5-dip.png" alt="Psychic 5 — CPU PCB and DIP switch settings" width="800"></a>

*CPU PCB logical layout, arcade monitor, DIP switch banks and decoded switch configurations.*

<a href="images/guide/psychic5-physical.png"><img src="images/guide/psychic5-physical.png" alt="Psychic 5 — expanded CPU PCB layout" width="800"></a>

*Physical CPU PCB view, based on board photographs. Components without an assigned physical position appear in the UNPLACED area.*

<a href="images/guide/gng-board.png"><img src="images/guide/gng-board.png" alt="Ghosts'n Goblins — 85606-B-2 and the 74LS273 at B.6A" width="800"></a>

*Ghosts'n Goblins. The video board is selected on the left. Inspect shows the eight data inputs and outputs of B.6A.*

## Project origin and hardware fault reproduction

I started this project to investigate a graphical fault on a Psychic 5 bootleg PCB in my collection.

Lifting the A5 address pin (pin 5) of the foreground graphics EPROM at position 5F and connecting it to VCC (pin 28) in the simulator reproduces the characteristic repeated and corrupted foreground text visible on the physical PCB.

<a href="images/a5-preliminary-diagnosis.png"><img src="images/a5-preliminary-diagnosis.png" alt="Preliminary A5 diagnostics - MAME comparison and photograph of the real faulty PCB" width="900"></a>

*Diagnostic comparison in MAME: normal output, VRAM A1 forced low, foreground EPROM A5 forced high and the faulty bootleg PCB output (right).*

The matching corruption is consistent with a stuck-high condition on the foreground EPROM A5 address line. Electrical measurements on the physical PCB are still required to confirm the cause.

## Installation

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
   | Pac-Man | `pacman.zip` (Midway, ten files) |

4. Click **Recheck ROMs**. If a board is unavailable, check the message beside it and replace the missing or incorrect set.
5. Click **Start** beside the game. Close and reopen the application to choose another board.

The selector checks `roms` beside the application first. If that folder is missing or cannot be used, it opens the system folder instead. Each game is checked separately, so a set already installed in the system folder still works when the local folder is empty or contains only other games.

**Open ROM folder** opens the location shown. If the games use different folders, the game using the system folder has its own **Open ROM folder** button. See the [User Guide](USER-GUIDE.md) for the system paths.

Original game ROMs are not included.

## Keyboard controls

| Key | Function |
| --- | --- |
| Arrow keys | Player 1 movement |
| Z | Player 1 button 1 (Psychic 5 and Ghosts'n Goblins) |
| X | Player 1 button 2 (Psychic 5 and Ghosts'n Goblins) |
| 1 | Player 1 Start |
| 2 | Player 2 Start |
| 5 | Coin 1 |
| 6 | Coin 2 |
| 9 | Service |
| W / S / A / D | Player 2 up / down / left / right (Ghosts'n Goblins and Pac-Man cocktail inputs) |
| T | Pac-Man Test |
| F / G | Player 2 buttons 1 / 2 (Ghosts'n Goblins) |

For Pac-Man, press **5**, then **1** and use the arrow keys. The upright cabinet uses the same joystick for both turns.

Arcade controls and DIP switches are also accessible from the graphical interface.

## Credits

- **Development:** [@chrzx74](https://x.com/chrzx74) (X)
- **Psychic 5 schematics and FPGA Verilog reference:** @RCAVictorCo ([ika-musume](https://github.com/ika-musume))
- **Ghosts'n Goblins board reference:** [Capcom 85606](https://honchoc64.com/gng/)
- **Pac-Man schematic and PCB:** [Midway Pacman by joncco](https://github.com/joncco/midway-pacman/tree/f522bfb2f52a735452e34cec9f3ad7fdb26f4f79), a KiCad reproduction of the Midway design credited to Robert Yarosh. The derived netlist and placement data retain [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Adaptations include net IDs, pad mapping, population choices, inferred sites, SOUND_ON and custom 284 wiring.
- **MC6809 non-E:** HW Simulator generic CPU model
- **Pin-level simulation engine:** Salvatore Sanfilippo / antirez
- **Z80 CPU core:** Andre Weissflog / floooh
- **Graphics, window management and audio:** Sokol
- **Graphical user interface:** Nuklear
- **FM synthesis reference:** ymfm / Aaron Giles

Psychic 5 was originally developed and released by Jaleco in 1987. Ghosts'n Goblins was developed and published by Capcom in 1985. Namco developed Pac-Man. This simulation follows the Midway board.

## Distribution and licenses

HW Simulator is distributed as precompiled binaries. Third-party software retains its respective licenses. Full license notices are included in the distribution packages.

This is an independent hardware simulation, preservation and educational project, not affiliated with or endorsed by Jaleco, Capcom, Namco or Midway.
