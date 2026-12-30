# HW Simulator — Hands-on experiments

[User guide](USER-GUIDE.md) · [Project README](README.md) · [Download](https://github.com/chriz74x/arcade-pcb-hardware-simulator/releases/latest)

Explore the hardware by following signals, manipulating individual pins and introducing faults.

The boards are reconstructed from publicly available schematics. Full correspondence with the original hardware is not guaranteed. Behaviour and fault experiments may differ from a real board.

[Pac-Man](#pac-man) · [Ghosts'n Goblins](#ghostsn-goblins) · [Psychic 5](#psychic-5)

## Pac-Man

Start **Pac-Man** with the Midway set. These are **simulator-only** experiments. Never short pins or apply these connections to a powered arcade board.

Use **Midway** and **Find component / net** to locate a part. The simulator calls the Z80 at 6B `UB6`. The same convention turns 1H into `UH1`. Check the part type and net as well as the reference when comparing different drawings.

Click the numbered terminal in **DIP** or **Logic** to open **Pin actions**. Choose **Probe** explicitly to attach the oscilloscope. Click outside the popup to close it. For a wire, select **Jumper A** on the first pin, close the popup and select **Jumper B** on the second. Leave both legs seated unless an experiment calls for **Lift**.

For the moving-character tests, press **5**, then **1**. Move left when READY disappears. Pause with **Run** while Pac-Man is below the ghost pen. Apply the intervention, resume and allow a few simulated frames for the image to update. PIN can run much slower than real time. Remove the fault and disconnect any probe before starting another test.

### 1. Follow the Z80 clock

1. Find **UB6** and choose **pin 6** (CLK), then **Probe**.
2. Open **Signal Flow**. Choose **Logic** to locate CLK in the control group. Switch to **Signal** to trace the source of the same net.
3. Select **Use PIN** if needed, then **Slow motion**. Pause after collecting a few cycles. Use **Clock step** to follow an edge.

![Clock waveform below the Midway board and the selected CLK terminal in Logic](images/pacman/flow.png)

**Look for** a regular train of pulses. The clock still runs when the processor waits. The trace holds its last samples when you pause the simulator.

The 18.432 MHz master divided by six gives the Z80 a 3.072 MHz clock. A full cycle spans 12 simulator ticks. Count from one rising edge to the next, rather than counting both transitions as cycles.

**Restore** with **Unprobe**, leave Signal Flow and return to FAST and normal running.

### 2. Freeze the game without stopping the video circuit

1. Start a game and leave **Run** on. Select **DIP1** and turn **8** ON. Leave **7** OFF.
2. Look at **UB6 pin 24** in PIN. Probe it, then move the probe to **UB6 pin 6**. Finally check the horizontal timing at **US2 pin 2**.
3. Leave the switch on long enough to see the simulated frame count advance.

![DIP1 and the decoded UD9 settings before enabling Freeze](images/pacman/dip.png)

**Look for** a stationary game with an active clock and continuing video scan. The picture above shows the normal setting. With Freeze on, `/WAIT` is low. The processor waits and the watchdog counter is inhibited. A simulator pause would also stop the clock trace.

**Restore** by switching **8** OFF. Play should resume in place. Disconnect the probe and restore FAST.

### 3. Make Pac-Man and the ghosts invisible

1. Find **UH1** (74LS174). Select **pin 14** and choose **Lift**.
2. Let Pac-Man travel along a row of dots. Watch the score and the end of the row.

![UH1 with pin 14 lifted and D5 floating](images/pacman/pin-lift.png)

| Before | UH1 pin 14 lifted |
| --- | --- |
| ![Moving characters visible](images/pacman/normal.png) | ![Empty pen and missing moving characters with the maze intact](images/pacman/hidden.png) |

**Look for** dots disappearing along an apparently empty corridor. The maze, score and spare lives remain visible. The game still knows where the moving characters are.

The lifted D5 input loses its connection to **UE3 pin 8**. Compare the isolated leg with the source in Signal Flow. The [Pac-Man repair log](https://www.mikesarcade.com/arcade/pacfix.html) describes a broken track between 3E and 1H. Lifting the receiver isolates the same input in this experiment.

**Restore** with **Repair pin** on UH1.14. Resume and check that all moving characters return.

### 4. Duplicate half of a moving sprite

1. Locate **UH2** (74LS86). Connect **pin 6** to **pin 7** with a jumper.
2. Compare the red ghost and Pac-Man with the spare lives below the maze. Change direction to see how the repeated half changes.

![UH2 with a jumper between pins 6 and 7](images/pacman/pin-half.png)

| Before | UH2 pins 6–7 |
| --- | --- |
| ![Normal red ghost and Pac-Man](images/pacman/normal.png) | ![Repeated ghost halves and a half-width yellow figure](images/pacman/half.png) |

Pin 7 grounds the XOR output on pin 6. The sprite path repeatedly selects the same half. The static life icons use a different path. The [hardware report](https://www.mikesarcade.com/arcade/pacfix.html) describes two right halves. The ghosts show that pattern here. The left-facing Pac-Man in this capture repeats the other half.

**Restore** with **Remove jumper**. Check the moving characters again.

### 5. Investigate sprite RAM addressing

1. On **UE1** (74LS161), apply **To VCC** to **pin 12** with the leg seated. Watch a ghost move.
2. Choose **Repair pin** and confirm the normal image.
3. Repeat on **UE2 pin 11**. Compare a character below the middle of the screen with one already in the upper half.

| UE1 pin 12 · To VCC | UE2 pin 11 · To VCC |
| --- | --- |
| ![UE1 pin 12 · To VCC](images/pacman/pin-ra2.png) | ![UE2 pin 11 · To VCC](images/pacman/pin-ra7.png) |

| Normal | UE1.12 high — RA2 | UE2.11 high — RA7 |
| --- | --- | --- |
| ![Normal sprite positions](images/pacman/normal.png) | ![Four-pixel bands through the characters](images/pacman/ra2.png) | ![Pac-Man appears above the ghost pen](images/pacman/ra7.png) |

The two counters address the sprite line memory. Holding RA2 high aliases addresses four positions apart. The rotated picture shows horizontal bands. RA7 pairs addresses 128 positions apart. In the example Pac-Man moves up by 128 pixels while the red ghost stays in place.

The [Pac-Man and Ms. Pac-Man repair log](https://www.mikesarcade.com/arcade/repairs/mspacman.html) associates an upper-half restriction with 1E pin 12. In the simulator, **UE1 pin 12** produces bands. **UE2 pin 11** reproduces the upper-half restriction. This comparison alone cannot establish the cause on the original board.

**Restore** with **Repair pin** on UE2.11. Verify that sprites can cross the centre normally.

### 6. Generate 1, 2, 4, 8 and 16 coloured bars

Find **UC2** (93415 RAM). Connect **pin 15** to **one** address pin in the table. Count the bars, then click **Remove jumper**. Let the normal image return before fitting the next wire.

| UC2 jumper | Pin connections | Display |
| --- | --- | --- |
| 15–9 · RA7 | ![UC2 pins 15 and 9 connected](images/pacman/pin-bars-9.png) | ![1 bar](images/pacman/bars-1.png) |
| 15–10 · RA6 | ![UC2 pins 15 and 10 connected](images/pacman/pin-bars-10.png) | ![2 bars](images/pacman/bars-2.png) |
| 15–11 · RA5 | ![UC2 pins 15 and 11 connected](images/pacman/pin-bars-11.png) | ![4 bars](images/pacman/bars-4.png) |
| 15–12 · RA4 | ![UC2 pins 15 and 12 connected](images/pacman/pin-bars-12.png) | ![8 bars](images/pacman/bars-8.png) |
| 15–13 · RA3 | ![UC2 pins 15 and 13 connected](images/pacman/pin-bars-13.png) | ![16 bars](images/pacman/bars-16.png) |

Pin 15 is the data input. Connecting it to successive counter bits doubles the repetition rate at each step. The [troubleshooting chart](https://www.mikesarcade.com/arcade/pactrouble.html) describes yellow bars. The simulator shows the same number of bars in ochre.

**Restore** by removing the last jumper. Confirm that no band covers the maze.

### 7. Double the game speed with a single jumper

1. Start with **US2 pin 12** (128V) as **Jumper A** and **US3 pin 16** (VCC) as **Jumper B**.
2. Compare the tunnels and the ghost pen on the two sides. Probe **UM5 pin 6** to inspect the VBLANK level. The oscilloscope shows up to 512 samples at a time. A single trace cannot span a full vertical period or show the spacing between successive VBLANK events.

| Jumper A · US2 pin 12 | Jumper B · US3 pin 16 |
| --- | --- |
| ![Jumper A · US2 pin 12](images/pacman/pin-double-a.png) | ![Jumper B · US3 pin 16](images/pacman/pin-double-b.png) |

| Normal | US2.12 connected to US3.16 |
| --- | --- |
| ![Normal maze](images/pacman/normal.png) | ![Left side of the maze repeated on the right](images/pacman/double.png) |

The left half repeats. The [repair log](https://www.mikesarcade.com/arcade/repairs/mspacman.html) describes a solder bridge and faster gameplay and sound. The simulator produces two VBLANK events per 264 lines, spaced 128 and 136 lines apart. The game and sound updates occur twice as often. The master crystal still runs at the same frequency. Judge speed against **simulated time** because PIN execution can slow down the host.

**Restore** with **Remove jumper** and disconnect the probe. Check the full maze and normal cadence. Reset if the game needs to restart.

### 8. Interrupt vertical synchronisation

1. In **Signal Flow**, locate **US2 pin 11** (Q3, active-low vertical sync). Probe the pin before grounding it. The 512-sample trace covers only part of a vertical period. A steady high trace can simply mean the pulse fell outside that window.
2. Apply **To GND** to the seated terminal. Trace the sync output through **R36** to **J2 contact 17**.
3. Watch the game display and listen for continuing activity.

![US2 pin 11 selected in Logic before grounding the output](images/pacman/sync.png)

**US2 pin 11 tied to GND**

![US2 pin 11 tied to GND](images/pacman/pin-sync.png)

The [hardware chart](https://www.mikesarcade.com/arcade/pactrouble.html) reports loss of monitor sync. Here the vertical signal stays low and the monitor receives no further composite sync edges. The simulated monitor holds its last complete picture. A physical CRT may roll or lose lock. Unlike Freeze, the game can continue behind the stationary picture.

**Restore** with **Repair pin** on US2.11. Disconnect the probe, resume and let the monitor acquire sync again.

### 9. Investigate the sound generation circuit

1. Set **R91** to 80%. Enable **Test** and press **Down** to hear the reference sound. Release Down.
2. Find **UN1** (4066). On **pin 3** select **Cut trace** to interrupt the branch to **R2**. Press Down again.
3. Compare with another direction. For a second check, try the same cut during an intermission.

![UN1 and the four analogue switches in the package view](images/pacman/sound.png)

**Trace cut at UN1 pin 3**

![Trace cut at UN1 pin 3](images/pacman/pin-sound.png)

The Down sound disappears. During the intermission the mix changes while sound remains present. The switch routes one contribution through R2 into the summing circuit. Cutting the branch leaves the other contributions available.

The [real repair](https://obscureproductknowledge.com/arcade/pac-man-ms-pac-man/repairs/pac-man-intermission-sound-1m-broken-trace/) identifies 1M and also involved replacing the 4066. The device connected to R2 in this layout is **UN1**. This experiment isolates the broken connection alone.

**Restore** with **Mend trace** on UN1.3. Repeat Down, then turn Test off and reset if necessary.

### 10. Diagnose a silent audio amplifier

1. Set R91 to 80% and start a game. Pick a passage with sound, such as a run of dots.
2. Select **UA11** (LM1877) and **Lift** its input at **pin 6**.
3. Listen again. Move R91 and check whether any sound returns. Follow the input back to **C46** and locate the two speaker contacts **J2.F** and **J2.H**.

![UA11 input at pin 6 and the two amplifier outputs at pins 2 and 13](images/pacman/amp.png)

**UA11 pin 6 lifted**

![UA11 pin 6 lifted](images/pacman/pin-amp.png)

The game picture continues but the output goes silent. R91 is upstream of the break. The functional amplifier takes its input through C46 and drives the speaker pair from pins 2 and 13. The digital probe shows connectivity and logic levels. It cannot measure an analogue audio voltage.

**Restore** by returning R91 to 80% and selecting **Repair pin** on UA11.6. Collect more dots and check that sound returns.

## Ghosts'n Goblins

Select **Ghosts'n Goblins** at startup. The CPU PCB is **A** and the VIDEO PCB is **B**. Use **Find component / net** to locate the IC, then open **Inspect** and select **DIP**.

For the first eight experiments, let the demonstration reach the graveyard. Pause with **Run** while the knight and a zombie are on screen. Apply one fault at a time and resume briefly. For experiment 9, pause as soon as the board starts and lift the clock output before the title appears.

### 1. Vertical stripes in the background

**Setup:** VIDEO PCB, pause at the start of the graveyard demonstration.

1. Find **B.4A**, a 74LS194.
2. Click **Remove component**.
3. Resume with **Run**. Compare the sky, the trees and the lettering.

![B.4A in Inspect, component removed](images/gng/b4a-inspect.png)

| Normal | Fault |
| --- | --- |
| ![Normal display before the B.4A experiment](images/gng/b4a-normal.png) | ![Vertical stripes in the background at B.4A](images/gng/b4a-fault.png) |

Alternating grey and black columns fill the sky. The title and the figures remain visible.

The shift register loads `B_X0` to `B_X3` and shifts the background data under the control of `B_S6M`. Removing it disconnects the outputs on `B_XQA0` and `B_XQD0`.

**Restore:** click **Refit component** on B.4A. Resume for a few frames.

![Display after repairing B.4A](images/gng/b4a-restored.png)

### 2. Background tiles turned upside down

**Setup:** VIDEO PCB, pause at the start of the graveyard demonstration.

1. Find **B.6A**, a 74LS273.
2. Select **pin 15 (Q5)** and click **Lift**.
3. Resume with **Run**. Look at the grass, the tree branches and the edges of the gravestones.

![B.6A in Inspect, pin 15 (Q5) lifted](images/gng/b6a-inspect.png)

| Normal | Fault |
| --- | --- |
| ![Normal display before the B.6A experiment](images/gng/b6a-normal.png) | ![Background tiles turned upside down at B.6A](images/gng/b6a-fault.png) |

The grass is broken into strips. Pieces of the trees and gravestones appear upside down inside the background tiles.

Pin 15 carries `B_SVFLIP`, the vertical flip attribute latched from `B_DF5`. It selects the order in which the rows of a tile are read.

**Restore:** click **Repair component** on B.6A. Resume for a few frames.

![Display after repairing B.6A](images/gng/b6a-restored.png)

### 3. A second copy of the background

**Setup:** VIDEO PCB, pause at the start of the graveyard demonstration.

1. Find **B.10D**, a 74LS273.
2. Select **pin 19 (Q7)** and click **Lift**.
3. Resume with **Run**. Compare the ground above and below the title.

![B.10D in Inspect, pin 19 (Q7) lifted](images/gng/b10d-inspect.png)

| Normal | Fault |
| --- | --- |
| ![Normal display before the B.10D experiment](images/gng/b10d-normal.png) | ![A second copy of the background at B.10D](images/gng/b10d-fault.png) |

The same strip of grass, trees and gravestones appears twice. There is still only one knight.

The register samples `B_V128F` on pin 18. Pin 19 supplies `B_VL7`, the high bit of the background line number. With that output disconnected, rows 128 lines apart can select the same scenery.

**Restore:** click **Repair component** on B.10D. Resume for a few frames.

![Display after repairing B.10D](images/gng/b10d-restored.png)

### 4. Missing sprites

**Setup:** VIDEO PCB, pause at the start of the graveyard demonstration.

1. Find **B.11E**, a 2114 SRAM memory chip.
2. Click **Remove component**.
3. Resume with **Run**. Watch the knight, the zombie and the pot on the right.

![B.11E in Inspect, component removed](images/gng/b11e-inspect.png)

| Normal | Fault |
| --- | --- |
| ![Normal display before the B.11E experiment](images/gng/b11e-normal.png) | ![Missing sprites at B.11E](images/gng/b11e-fault.png) |

The figures and the pot disappear. The trees, fence and title remain visible.

This RAM stores four bits of object data. Its data pins connect to `DE0` through `DE3`, with writes controlled by `OWE`. Removing the RAM interrupts that part of the sprite data path.

**Restore:** click **Refit component** on B.11E. Resume for a few frames.

![Display after repairing B.11E](images/gng/b11e-restored.png)

### 5. Alternate lines missing from sprites

**Setup:** VIDEO PCB, pause at the start of the graveyard demonstration.

1. Find **B.7L**, a 74LS257.
2. Click **Remove component**.
3. Resume with **Run**. Compare the outlines of the knight and the zombie with the grass behind them.

![B.7L in Inspect, component removed](images/gng/b7l-inspect.png)

| Normal | Fault |
| --- | --- |
| ![Normal display before the B.7L experiment](images/gng/b7l-normal.png) | ![Alternate lines missing from sprites at B.7L](images/gng/b7l-fault.png) |

The figures and the pot are drawn in thin horizontal strips. The ground remains continuous.

The multiplexer selects between the line data `LQ20`–`LQ23` and the colour inputs `COL0`–`COL3`. Removing it disconnects the four outputs `LINE20`–`LINE23` from one of the sprite line paths.

**Restore:** click **Refit component** on B.7L. Resume for a few frames.

![Display after repairing B.7L](images/gng/b7l-restored.png)

### 6. Scenery behind the sprites

**Setup:** CPU PCB, pause at the start of the graveyard demonstration.

1. Find **A.1F**, a 74LS20.
2. Select **pin 6 (Y)** and click **Lift**.
3. Resume with **Run**. Look at the trees, the fence and the ground around the figures.

![A.1F in Inspect, pin 6 (Y) lifted](images/gng/a1f-inspect.png)

| Normal | Fault |
| --- | --- |
| ![Normal display before the A.1F experiment](images/gng/a1f-normal.png) | ![Scenery behind the sprites at A.1F](images/gng/a1f-fault.png) |

The trees, fence and much of the ground disappear. The knight, the zombie and a gravestone remain visible against black.

The four inputs `OBJA` to `OBJD` feed a NAND gate. Pin 6 supplies `OBJ_TRANS` to the mixer, which uses it to show the scenery through transparent sprite pixels.

**Restore:** click **Repair component** on A.1F. Resume for a few frames.

![Display after repairing A.1F](images/gng/a1f-restored.png)

### 7. Repeated strips of the picture

**Setup:** CPU PCB, pause at the start of the graveyard demonstration.

1. Find **A.1L**, a 74LS161.
2. Select **pin 11 (QD)** and click **Lift**.
3. Resume with **Run**. Compare the timer, the title and the ground.

![A.1L in Inspect, pin 11 (QD) lifted](images/gng/a1l-inspect.png)

| Normal | Fault |
| --- | --- |
| ![Normal display before the A.1L experiment](images/gng/a1l-normal.png) | ![Repeated strips of the picture at A.1L](images/gng/a1l-fault.png) |

Parts of the timer and title repeat vertically. Narrow horizontal strips of the ground repeat across the lower part of the picture.

Pin 11 supplies `V16` from the vertical counter. Disconnecting this bit affects the selection of lines 16 rows apart.

**Restore:** click **Repair component** on A.1L. Resume for a few frames.

![Display after repairing A.1L](images/gng/a1l-restored.png)

### 8. The blue channel

**Setup:** CPU PCB, pause at the start of the graveyard demonstration.

1. Find **A.8C**, a 74HCT367.
2. Click **Remove component**.
3. Resume with **Run**. Compare the blue lettering and the knight’s armour with the sky and grass.

![A.8C in Inspect, component removed](images/gng/a8c-inspect.png)

| Normal | Fault |
| --- | --- |
| ![Normal display before the A.8C experiment](images/gng/a8c-normal.png) | ![The blue channel at A.8C](images/gng/a8c-fault.png) |

Blue disappears. The white lettering turns yellow and the red parts of the title remain red.

The four buffers connect `B0`–`B3` to `BOUT0`–`BOUT3`. Removing the package disconnects all four blue outputs.

**Restore:** click **Refit component** on A.8C. Resume for a few frames.

![Display after repairing A.8C](images/gng/a8c-restored.png)

### 9. Interrupt the 6 MHz clock

**Setup:** CPU PCB, pause as soon as the board starts, before the title appears.

1. Find **A.1J**, a 74HCT367.
2. Select **pin 7 (3Y)** and click **Lift**.
3. Resume with **Run**. Watch the monitor during start-up.

![A.1J in Inspect, pin 7 (3Y) lifted](images/gng/a1j-inspect.png)

| Normal | Fault |
| --- | --- |
| ![Normal display before the A.1J experiment](images/gng/a1j-normal.png) | ![Interrupt the 6 MHz clock at A.1J](images/gng/a1j-fault.png) |

The normal title screen does not appear. The monitor stays grey with a thin black strip at the top.

Pin 6 receives `X6M`. Pin 7 drives the buffered `6M` clock. Lifting the output interrupts that clock even if the package leg still shows a logic level.

**Restore:** click **Repair component** on A.1J. Resume and allow the board to start.

![Display after repairing A.1J](images/gng/a1j-restored.png)

## Psychic 5

**Before starting:** launch the simulator with the World ROM set, reach attract mode and clear any active interventions. Restore the board after each experiment. Use Slow motion for PIN-intensive operations and reset the game if necessary. Perform these experiments only in the simulator, never on a powered real PCB.

**Component references:** `V_` identifies the VIDEO PCB and `C_` the CPU PCB. Use the search box to locate components by their full reference. In Signal Flow, zoom in on a package or select a component and choose a pin in Signal. Components not assigned a physical position appear in the unmapped lane.

## Choose an experiment

| Topic | What to observe |
| --- | --- |
| [1. COIN1 input](#1-an-active-low-input-coin1) | Active-low input and disconnected buffer output |
| [2. Unused inverter pin](#2-a-fault-that-does-not-affect-a-circuit) | Fault confined to an unused output |
| [3. Clock interruption](#3-interrupt-and-restore-the-clock) | Live clock path, Lift and repair |
| [4. Clock divider](#4-follow-a-clock-through-a-flip-flop) | Follow Signal, D flip-flop and feedback |
| [5. Cut trace](#5-break-one-branch-without-stopping-its-source) | Isolation of a receiving branch |
| [6. Foreground EPROM](#6-a-faulty-eprom-address-reproduce-the-characteristic-foreground-corruption) | Stuck-high and stuck-low A5, virtual jumper |
| [7. Address bus and activity](#7-read-a-bus-not-just-one-bit) | Hexadecimal bus values and signal activity |
| [8. Inter-board connectors](#8-follow-a-signal-between-two-physical-pcbs) | Connections between the CPU and VIDEO PCBs |
| [9. Contention](#9-two-outputs-sharing-a-wire-contention) | Multiple drivers and electrical conflicts |
| [10. Red colour mixer](#10-remove-and-refit-the-red-channel-component) | Component removal and refit |
| [11. DIP switches](#11-dip-switch-inputs-and-the-game-settings) | Game settings and active-low inputs |
| [12. Sound command latch](#12-interrupt-the-sound-command-latch-clock) | Command strobe and isolated clock fault |

## 1. An active-low input: COIN1

**Setup:** normal UI, CPU PCB, INPUT in PIN, Run enabled. Leave the other domains in FAST.

1. Find **C_U7**, a 74LS367 buffer (CPU PCB, position 1K).
2. In DIP or Logic, select **pin 14 (6A)**, net `C.FLT1_OUT3`. Attach **Probe** to inspect the signal.
3. Observe the pin with COIN1 released. Hold COIN1 (or key 5 with the search box unfocused), then release it.
4. Observe the transition from H to L and back to H. Insert a coin to register a credit.

![COIN1 input released, pressed and released again](images/guide/coin-active-low.svg)

![U7 pin 14 and Probe panel: idle high versus forced low](images/guide/native/coin-probe.webp)

*The right-hand image shows the input held low using To GND. Probe identifies the merged network as C.JAMMA_COIN1. Use Repair pin and Unprobe before continuing.*

The coin contact connects an input held high by a pull-up to GND. U7 buffers the signal onto the CPU data bus when enabled. Pin 13 (6Y) is the buffer output and can be Z when the CPU is not reading the input port; pin 14 is the input to monitor.

### Now disconnect the buffer output

1. Reset the game and return to attract mode with no credits. Keep INPUT in PIN.
2. Select **C_U7 pin 13 (6Y)** and click **Lift**.
3. Insert a coin and release it. Observe that the game remains in attract mode without registering the credit.
4. Click **Repair pin** and insert another coin.

| Normal: coin accepted | Output lifted: credit not accepted |
| --- | --- |
| ![Normal credit screen](images/guide/credit_normal.png) | ![Attract screen with lifted U7.13](images/guide/credit_lift.png) |

An input can change state even when its connection to the CPU data bus is interrupted.

**Restore:** repair pin 13, detach the probe and set INPUT to FAST.

## 2. A fault that does not affect a circuit

**Setup:** Signal Flow, VIDEO PCB. Select **V_U47 pin 12 (6Y)**, net `V.CLK12M`. Choose Follow Signal, Downstream, Depth 2 or 3, Slow motion and Use PIN. Keep CLOCK in PIN.

1. In the DIP view, find **V_U47 pin 2 (1Y)**. V_U47 is a 74HC04 containing six independent inverters.
2. Click pin 2, choose **Lift**, then **To GND**. This output is not connected on the PCB (NC).
3. Close Pin actions and observe the clock path from pin 12.
4. Notice that the clock continues to propagate.

![U47 inverter 1 and inverter 6](images/guide/native/unused-pin.webp)

*Pin 2 is isolated and held at GND; pin 12 continues to drive V.CLK12M.*

![Clock path with unused output grounded](images/guide/native/unused-pin-flow.webp)

Pin 2 belongs to inverter 1, whereas pin 12 belongs to inverter 6. Grounding the isolated, unused output does not interrupt the clock circuit.

**Restore:** repair pin 2. Keep the clock path selected for experiment 3.

## 3. Interrupt and restore the clock

**Setup:** continue from experiment 2 with **V_U47 pin 12** selected.

1. Select V_U47 pin 12 in the DIP tab. Click **Lift** and close Pin actions.
2. Observe the interruption of the clock path. The detached output can still toggle between H and L.
3. Select **V_U38 pin 11 (CK2)**, the receiving clock input. It is now undriven. The divider output **V_U38 pin 9 (Q2)** stops toggling.
4. Repair V_U47 pin 12 and advance time with CLOCK still in PIN. Observe the clock and divider output again.
5. Switch CLOCK to FAST for comparison. Switch back to PIN and advance time to resume live signal observation.

![Connected clock and U47.12 output gate](images/guide/native/clock-normal.webp)

![Lifted pin 12 and interrupted clock network](images/guide/native/clock-lift.webp)

![Clock network after restoring pin 12](images/guide/native/clock-repaired.webp)

![12 MHz and 6 MHz terminal traces under different fault conditions](images/guide/clock-measurement.svg)

*H/L transitions sampled over 1 µs at 120 MHz (8.33 ns per tick). Z indicates an undriven receiver.*

| Condition (1 µs) | U47.12 output | U38.11 input | U38.9 output |
| --- | ---: | ---: | ---: |
| Normal | 24 | 24 | 12 |
| Unused U47.2 grounded | 24 | 24 | 12 |
| U47.12 lifted | 24 | 0 | 0 |
| Repaired | 24 | 24 | 12 |

The oscillator continues to drive its own output after the leg is lifted, but the PCB track no longer receives the signal. Without clock edges at U38.11, the divider stops toggling.

**Restore:** repair pin 12 and keep CLOCK in PIN for experiment 4.

## 4. Follow a clock through a flip-flop

**Setup:** repaired board; Signal Flow, VIDEO PCB, Follow Signal, Slow motion.

1. Select U47 pin 12, Downstream, Depth 1. Locate **V_U38**, a 74LS74 at position 6A.
2. Select V_U38 and open the **Logic** tab. Its second D flip-flop uses pin 11 (CK2), pin 12 (D2), pin 9 (Q2) and pin 8 (/Q2).
3. Select pin 9 and close Pin actions without applying an intervention. Follow Signal now starts from `V.CLK6M`.
4. Compare Upstream and Downstream. Use Upstream to trace potential signal sources and dependencies, or Downstream to trace the receiving circuits.
5. Increase Depth from 1 to 2, 4 and 8 to explore successive circuit stages.

![Clock-divider schematic](images/guide/clock-divider.svg)

![U38.9 in Logic view with Downstream depth 2](images/guide/psychic5-logic.png)

Pin 8 feeds pin 12 through `V.DIV_D`. On each rising clock edge, Q2 takes the previous value of /Q2 and toggles. This divides the 12 MHz input clock by two, producing a 6 MHz output.

### Optional: stop the divider without cutting its clock

Select **pin 12 (D2)**, click **Lift**, then **To GND**. The clock input remains connected, but D is held at 0. Q2 remains low after a rising clock edge because the feedback path is interrupted.

![Second flip-flop before and after interrupting the D2 feedback](images/guide/native/divider.webp)

Use Clock step to inspect the logic one oscillator edge at a time. Static dependency lines represent possible signal paths; they do not indicate that every path is switching. Use Signal Activity to observe sampled transitions.

**Restore:** repair pin 12 if modified. Return to Real time and FAST when finished.

## 5. Break one branch without stopping its source

1. Start with a working clock and CLOCK in PIN. Trace **V_U47 pin 12**.
2. In V_U38's DIP view, apply **Cut trace** to **pin 11 (CK2)**.
3. Observe U47.12: the output remains connected to its original net and continues toggling. The receiving branch to U38.11 is isolated (Z), and U38.9 stops toggling.
4. Use **Mend trace** or **Repair pin** on U38.11 to restore the branch.

![U38 second flip-flop with its CK2 branch cut](images/guide/native/cut-trace.webp)

![Clock signals with the receiving branch cut and restored](images/guide/cut-trace-measurement.svg)

Cut trace isolates the selected PCB connection while leaving the source connected to its net. Use **Trace Net / Logic State** to see which pins remain connected.

**Restore:** repair pin 11 and return CLOCK to FAST when finished.

## 6. A faulty EPROM address: reproduce the characteristic foreground corruption

**Setup:** VIDEO PCB, Board/List/Physical PCB workspace; Run and Real time enabled. Start at the golden title logo, if possible, with all domains in FAST.

1. Find **V_Upos_5F**, a 27256 foreground EPROM at position **5F**. Select **pin 5 (A5)**.
2. Click **Lift**, then **To VCC**. The isolated address pin is held high, and FG automatically switches to PIN.
3. Let a few frames advance and observe the foreground logo or text.
4. Keep Lift active and switch from To VCC to **To GND**. Compare the resulting corruption.
5. Click **Repair pin** and advance a few frames to restore the graphics.

![Foreground logo with A5 connected and forced high](images/guide/native/fg-normal-high.webp)

![Foreground with A5 forced low and after Repair pin](images/guide/native/fg-low-repaired.webp)

![Address selection with A5 stuck high or low](images/guide/address-bit.svg)

A5 represents bit 5 of the address, with a value of 32 (0x20). Holding it high or low makes addresses differing only in that bit access the same memory location. Incorrect graphics bytes produce repeated or garbled patterns.

### Equivalent test using a jumper

1. Restore the original circuit. Lift V_Upos_5F pin 5 and select **Jumper A** on that pin.
2. Select pin 28 (VCC) on the same component and choose **Jumper B**. The isolated A5 leg is now held high.
3. Observe the corruption. Remove the jumper and repair pin 5.
4. Repeat with Jumper B on pin 14 (GND) to hold A5 low.

![EPROM jumper from A5 to VCC](images/guide/native/jumper.webp)

**Restore:** remove the jumper, repair pin 5 and return FG to FAST.

## 7. Read a bus, not just one bit

1. Restore the board. Open Signal Flow, VIDEO PCB, and select the 5F EPROM's connected pin 5 (A5).
2. Choose **Bus view**, then **Use PIN** and Slow motion. The `V.FG_ROM_A` address bus contains 15 bits (A0–A14). Inspect the individual bit states and the combined hexadecimal address.
3. Pause the simulation to read a stable address. Use Clock step or Slow motion to see it change.
4. Select another bit in the panel to inspect its corresponding net.
5. Observe the affected hexadecimal digit as X if a bit is floating or contended. When switching to FAST, the panel identifies the value as a FAST snapshot.

![Foreground address bus displaying $1FFC](images/guide/native/bus.webp)

The address changes as the graphics hardware reads the EPROM. If an EPROM leg is lifted, select an intact endpoint to inspect the original PCB bus rather than the isolated leg.

### Signal Activity

With the board repaired and Slow motion active, choose **Signal Activity**. Select the foreground A5 line, then U47.12 and U38.9. Enable PIN for the corresponding domains, including CLOCK when observing the clocks. Wait for a new sample after each selection.

![Signal Activity for A5, 12 MHz, 6 MHz and FAST/mixed snapshots](images/guide/native/activity.webp)

For a periodic square wave with sufficient sampling, two edges correspond to one cycle. The 12 MHz and 6 MHz clocks therefore produce 24 and 12 transitions per microsecond, respectively. Signal Activity counts observed transitions; a finite sampling interval can miss edges or changes outside the interval.

**Restore:** resume Real time and return the observed domains to FAST.

## 8. Follow a signal between two physical PCBs

1. In Signal Flow, VIDEO PCB, select **V_U38 pin 9** (`V.CLK6M`) in Trace Net or Follow Signal.
2. Find **V_CN1 pin 20** in the endpoint list or on the board. Follow its corresponding CPU PCB connection: **C_CN1 pin 31**, net `C.CLK6M0`.
3. Switch to CPU PCB, select C_CN1 pin 31 and inspect the connection. Use PIN to observe its live state.
4. Return to VIDEO PCB. Explore another connection on the same clock network, from **V_CN2 pin 49** to **C_CN2 pin 2** (`C.CLK6M1`).

![VIDEO PCB view of CN2.49 and the clock network](images/guide/native/connector-video.webp)

![CPU PCB view of the same selected clock network](images/guide/native/connector-cpu.webp)

Board-local net names and physical pin numbers can differ across a connector. Follow the paired terminals to trace the signal between the two PCBs.

## 9. Two outputs sharing a wire: contention

**Setup:** repaired board, VIDEO PCB, CLOCK in PIN, Signal Flow.

1. Pause the simulation. Select **V_U38**, the 74LS74 clock divider. Choose **Jumper A** on pin **8 (/Q2)** and **Jumper B** on pin **9 (Q2)**. Leave both legs connected.
2. Advance briefly using Slow motion or Clock step. The two outputs normally have complementary states. Connecting their nets can cause contention.
3. Inspect the amber indication and the two jumper endpoints. Use the terminal states to distinguish multiple drivers from an electrical conflict.
4. Remove the jumper and inspect the separate nets again.

![Q2 and /Q2 jumper endpoints and amber markings](images/guide/native/contention.webp)

![Amber net overlay after linking the divider outputs](images/guide/native/contention-board.webp)

The amber marker shows a logic conflict when the two outputs drive opposite levels.

**Restore:** remove the jumper, clear any remaining intervention and return CLOCK to FAST. Reset if necessary.

## 10. Remove and refit the red channel component

1. Start at the title screen with all domains in FAST. Select VIDEO PCB and locate **V_HIC_MIX_R** (red mixer, M67636).
2. Click **Remove component**. The affected domain switches to PIN. Let a few frames advance.
3. Observe the loss of the red contribution to the video output.
4. Click **Refit component** or **Repair component** and wait for the display to refresh.

![Normal monitor and monitor after removing the red mixer](images/guide/native/red-mixer.webp)

![Recovered colour after refitting the red mixer](images/guide/red_repaired.png)

| Red channel | Digital output range |
| --- | --- |
| Normal | 0–255 |
| Mixer removed | 0 |
| Mixer refitted | 0–255 |

Video colours combine red, green and blue contributions. Removing a component in the final red mixer chain alters the colour composition without changing the address lines of the graphics memories.

**Restore:** refit V_HIC_MIX_R and return MIXER to FAST.

## 11. DIP switch inputs and the game settings

1. Open the **DIP1 / DIP2** tab and note the current settings.
2. Set DIP1 switch 3 ON and inspect the Demo sound option. This controls sound during attract mode.
3. Select **CPU PCB**, **C_U10** (74LS245), pin **16 (B2)**, net `C.DIP1_3`. Enable INPUT PIN and compare the electrical input in the two switch positions.
4. Return DIP1 switch 3 to its original position. Reset the game or return to attract mode if necessary.

![DIP1 and DIP2 switch banks](images/guide/native/dip-banks.webp)

![Decoded DIP switch settings](images/guide/native/dip-settings.webp)

| DIP1 switch 3 | C_U10 pin 16 |
| --- | --- |
| OFF | H |
| ON | L |

The switch closes a connection to GND when set to ON. The CPU reads the resulting active-low bit through an input port.

**Restore:** restore the original DIP configuration and return INPUT to FAST.

## 12. Interrupt the sound command latch clock

1. With the board repaired, reach attract mode, insert a coin and prepare to start the game. Select **CPU PCB**, **C_U18** (74LS374, position 2H), the sound command latch. Select **pin 11 (CLK)**, net `C./SOUNDLATCH_LD`.
2. Enable AUDIO PIN and attach **Probe**. Observe the pin while starting the game. Use Slow motion or Signal Activity to inspect the command strobes.
3. Return to the same starting state. On pin 11, click **Lift**, then **To GND** to hold the isolated clock input low.
4. Start the game again. Observe that the latch clock no longer receives rising edges, and check the effect on sound.
5. Repair pin 11 and resume the game.

![U18 sound latch: normal and pin 11 lifted and grounded](images/guide/native/sound-latch.webp)

| Latch clock | H/L transitions in the first 0.25 s after P1_START |
| --- | ---: |
| Normal | 26 |
| Isolated and grounded | 0 |

The 74LS374 captures a data word on a clock edge. Holding CLK low prevents new sound commands from reaching the latch. This does not necessarily stop sounds already playing or other clocks in the audio subsystem.

**Restore:** repair pin 11, detach the probe and return AUDIO to FAST. Reset if necessary.

## Troubleshooting

| Observation | Check |
| --- | --- |
| No animated flow | Check the selected signal, enable PIN for the relevant domains and advance simulation time. A static level may be correct. |
| Flow pauses after changing FAST/PIN | Re-enable PIN for the observed domains, including CLOCK if needed, and advance time. |
| No unique arrows | Inspect whether the net is undriven, a supply connection or driven by multiple outputs. |
| DIP/Logic pin state differs from the PCB net after Lift | The package leg and PCB track are disconnected. Inspect an intact endpoint to read the PCB net. |
| Game remains stuck after a clock fault | Repair the fault first, then reset if necessary. |
| No credit after repair | Reinsert a coin with the search box unfocused and the game running. |
| Cannot return to FAST | Identify and repair active physical faults before changing execution mode. |
| Small parts are difficult to select | Zoom in or select the component first, then choose a numbered terminal in Signal, DIP or Logic. |
| Simulation runs slowly | Use PIN for short signal-level experiments and return to FAST to play. |

Use the simulator to explore fault symptoms and their possible causes. Confirm the cause of faults on a physical PCB with appropriate electrical measurements.
