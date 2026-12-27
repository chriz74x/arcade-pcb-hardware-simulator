# HW Simulator v2.0

A hardware-level simulator of the original Jaleco Psychic 5 (1987) and Capcom Ghosts'n Goblins (1985) arcade boards, designed as an interactive virtual electronics laboratory and diagnostic bench.

The boards are reconstructed from publicly available schematics. Full correspondence with the original hardware is not guaranteed. Behaviour and fault experiments may differ from a real board.

## Download

[Download the latest release](https://github.com/chriz74x/arcade-pcb-hardware-simulator/releases/latest)

## Documentation

- [Illustrated User Guide](USER-GUIDE.md) — installation, simulator controls and circuit inspection.
- [Hands-on Hardware Experiments](EXPERIMENTS.md) — 21 illustrated experiments covering signal tracing, fault injection and circuit behaviour.

## What's new in v2.0

- **Ghosts'n Goblins:** inspect the Capcom 85606 CPU and VIDEO PCBs and follow the signals between them.
- **Board selector:** choose either game at startup. Open the ROM folder and recheck the archives without leaving the selector.
- **PIN mode:** the interface continues to respond to controls while the simulator advances the circuit in short intervals.
- **Realtime:** both boards start running with Realtime selected. The monitor opens at 270 degrees for Psychic 5 and 180 degrees for Ghosts'n Goblins.

## Signal tracing and inspection

<a href="images/v1.2-signal-flow.webp"><img src="images/v1.2-signal-flow.webp" alt="Psychic 5 HW Simulator v1.2 - Signal Flow, Component Logic View and detached arcade monitor" width="1000"></a>

*Downstream signal tracing from the 74LS74 clock divider on the VIDEO PCB, with Component Logic View and a detached arcade monitor running in slow motion.*

- **Signal Flow:** interactive signal tracing across the CPU and VIDEO PCBs, including cross-board connections.
- **Signal Activity:** display of observed signal transitions in PIN mode.
- **Follow Signal:** upstream and downstream tracing with configurable depth from 1 to 8 component stages.
- **Component Logic View:** internal logic gates and functional blocks with live terminal states and synchronised signal tracing.
- **Interactive pin actions:** fault injection, probes and repair directly from DIP and Logic views.
- **Timing controls:** real-time execution, slow motion, pause and clock stepping.
- **Detachable monitor:** separate native arcade monitor window on macOS and Windows.

Signal Flow traces connections between components across both PCBs and highlights signal activity in PIN mode.

## Simulation architecture

Two complementary execution modes:

- **PIN:** digital simulation at component and terminal level, including logic states, floating signals, bus contention and signal propagation.
- **FAST:** optimised functional simulation for real-time execution. Internal pin states can be incomplete or out of date.

The eight hardware domains — CLOCK, CPU, FG, BG, SPRITE, MIXER, INPUT and AUDIO — can be switched independently between PIN and FAST. Introducing a physical intervention automatically switches the affected domains to PIN.

## Features

- Native application for macOS and Windows.
- Independent PIN and FAST execution domains.
- Interactive CPU and VIDEO PCBs, with logical layout, photographic placement and component list views.
- IC package, pinout and internal logic inspection.
- Live terminal states, signal tracing, bus inspection and sampled digital logic probes.
- Pin lifting, trace cutting, virtual jumpers and forced logic levels through GND and VCC.
- Component removal, refit and repair.
- Original program execution on two Z80s in Psychic 5 and an MC6809 and a Z80 in Ghosts'n Goblins.
- Foreground, background, sprite and video mixer simulation.
- Dual YM2203 FM and SSG audio simulation.
- JAMMA arcade controls and interactive DIP switch configuration.

## Simulator interface

<a href="images/v1.0-video-inspect.webp"><img src="images/v1.0-video-inspect.webp" alt="Psychic 5 HW Simulator v1.0 - VIDEO PCB and foreground EPROM inspection" width="800"></a>

*VIDEO PCB logical layout, arcade monitor, domain controls and inspection of the 27256 foreground EPROM at position 5F.*

<a href="images/v1.0-cpu-dip.webp"><img src="images/v1.0-cpu-dip.webp" alt="Psychic 5 HW Simulator v1.0 - CPU PCB and DIP switch configuration" width="800"></a>

*CPU PCB logical layout, arcade monitor, DIP switch banks and decoded switch configurations.*

<a href="images/v1.0-physical-pcb.webp"><img src="images/v1.0-physical-pcb.webp" alt="Psychic 5 HW Simulator v1.0 - Physical CPU PCB placement" width="800"></a>

*Physical CPU PCB view, based on board photographs. Components without an assigned physical position appear in the unmapped area.*

## Project origin and hardware fault reproduction

I started this project to investigate a graphical fault on a Psychic 5 bootleg PCB in my collection.

Lifting the A5 address pin (pin 5) of the foreground graphics EPROM at position 5F and connecting it to VCC (pin 28) in the simulator reproduces the characteristic repeated and corrupted foreground text visible on the physical PCB.

<a href="images/a5-preliminary-diagnosis.png"><img src="images/a5-preliminary-diagnosis.png" alt="Preliminary A5 diagnostics - MAME comparison and photograph of the real faulty PCB" width="900"></a>

*Diagnostic comparison in MAME: normal output, VRAM A1 forced low, foreground EPROM A5 forced high and the faulty bootleg PCB output (right).*

The matching corruption is consistent with a stuck-high condition on the foreground EPROM A5 address line. Electrical measurements on the physical PCB are still required to confirm the cause.

## Installation

1. Extract the entire ZIP or copy both **HW Simulator.app** and **roms** from the disk image to the same writable folder. Keep **roms** beside the app or **HW Simulator.exe**.
2. Open **HW Simulator**. If a warning appears on first launch, proceed only if you trust the download.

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

The selector checks `roms` beside the application first. If that folder is missing or cannot be used, it opens the system folder instead. Each game is checked separately, so a set already installed in the system folder still works when the local folder is empty or contains only the other game.

**Open ROM folder** opens the location shown. If the games use different folders, the game using the system folder has its own **Open ROM folder** button. See the [User Guide](USER-GUIDE.md) for the system paths.

Original game ROMs are not included.

## Keyboard controls

| Key | Function |
| --- | --- |
| Arrow keys | Player 1 movement |
| Z | Player 1 button 1 |
| X | Player 1 button 2 |
| 1 | Player 1 Start |
| 2 | Player 2 Start |
| 5 | Coin 1 |
| 6 | Coin 2 |
| 9 | Service |
| W / S / A / D | Player 2 up / down / left / right (Ghosts'n Goblins) |
| F / G | Player 2 buttons 1 / 2 (Ghosts'n Goblins) |

Arcade controls and DIP switches are also accessible from the graphical interface.

## Credits

- **Development:** [@chrzx74](https://x.com/chrzx74) (X)
- **Psychic 5 schematics and FPGA Verilog reference:** @RCAVictorCo ([ika-musume](https://github.com/ika-musume))
- **Ghosts'n Goblins board reference:** [Capcom 85606](https://honchoc64.com/gng/)
- **MC6809 non-E:** HW Simulator generic CPU model
- **Pin-level simulation engine:** Salvatore Sanfilippo / antirez
- **Z80 CPU core:** Andre Weissflog / floooh
- **Graphics, window management and audio:** Sokol
- **Graphical user interface:** Nuklear
- **FM synthesis reference:** ymfm / Aaron Giles

Psychic 5 was originally developed and released by Jaleco in 1987. Ghosts'n Goblins was developed and published by Capcom in 1985.

## Distribution and licenses

HW Simulator is distributed as precompiled binaries. Third-party software retains its respective licenses. Full license notices are included in the distribution packages.

This is an independent hardware simulation, preservation and educational project, not affiliated with or endorsed by Jaleco or Capcom.
