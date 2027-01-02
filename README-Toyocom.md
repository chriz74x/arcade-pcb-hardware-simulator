# Psychic 5 Hybrid

[HW Simulator](README.md) · [User guide](USER-GUIDE.md)

The original Jaleco Psychic 5 video board uses one Toyocom N-8633-S for video timing and two N-8633-V modules for the foreground and background. This variant keeps the Jaleco board and replaces only those modules. All three replacement circuits were reconstructed from the physical Psychic 5 bootleg video PCB shown below.

[![Component side of the bootleg video PCB with timing in blue, foreground in amber and background in green](images/toyocom/board.jpg)](images/toyocom/board.jpg)

## Reading the photographs

Click any photograph to open it at full size. The labels **5.2**, **7.8**, **O1**, **O2**, **RAM1**, **RAM2** and the other position labels in the tables are reference designators assigned for this reconstruction. They were added to the photographs. The IC column lists the chip type for each position. O1 and O2 identify the two sideways chips in the timing circuit.

Inside each package, Physical PCB shows the relative positions of the chips on the bootleg. Photographs and continuity checks establish part of the wiring. Some connections are inferred, including connections based on [Sehyeon Kim (Raki)’s Psychic 5 FPGA core](https://github.com/ika-musume/ikacore_Psychic5) (GPL v2 or later).

## Inspecting a circuit

Choose **Psychic 5 - Toyocom** and open **Physical PCB → VIDEO PCB**. Click the centre of a Toyocom package to see its chips. Select a chip to inspect it or click a pin to open **Pin actions**. Choose **Probe** to follow a signal. Use **`< PCB`** to return to the main video board.

For example, the foreground tile code travels from RAM1 through registers **5.3** and **5.2**. Pin 5 of **5.2** drives address bit A5 of the graphics EPROM at **5F**. Follow this net in **Signal Flow** to compare the register output with the EPROM input.

## Circuit guide and IC legend

<details>
<summary><strong>N-8633-S · Video timing · 14 ICs</strong></summary>

The horizontal counters track the pixel position within a line. The vertical counters track the line within a frame. The XOR gates adjust the count signals for screen orientation. The 74LS245 at 4.6 and the 74LS374 at 3.6 put horizontal and vertical counts on the shared bus at different times.

[![Timing circuit with both counter chains, the two sideways ICs O1 and O2, and the horizontal and vertical bus interfaces](images/toyocom/timing.jpg)](images/toyocom/timing.jpg)

| Photo reference | IC | Role in the reconstructed circuit |
|---|---|---|
| 3.1 | 74LS08 | Horizontal gating |
| 3.2 | 74LS74 | H/V divide by two |
| 3.3 | 74LS161 | Vertical high counter |
| 3.4 | 74LS86 | Vertical XOR |
| 3.5 | 74LS86 | Vertical XOR |
| 3.6 | 74LS374 | V bus register |
| 4.1 | 74LS04 | Timing inverter |
| 4.2 | 74LS161 | Horizontal high counter |
| 4.3 | 74LS86 | Horizontal XOR |
| 4.4 | 74LS161 | Horizontal low counter |
| 4.5 | 74LS86 | Horizontal XOR |
| 4.6 | 74LS245 | H bus driver |
| O1 | 74LS32 | Horizontal OR |
| O2 | 74LS161 | Vertical low counter |

</details>

<details>
<summary><strong>N-8633-V · Foreground · 9 ICs</strong></summary>

The foreground circuit reads the tile code and its attributes from 2 KiB of SRAM. The code selects the graphic for a character or title tile. The 74LS373 latch at 5.4 passes the attribute bits while enabled and holds them when the enable goes low. These bits supply extra graphics address bits, palette selection and flip controls.

[![Foreground circuit with SRAM, tile registers, attribute latch, timing logic and CPU data transceiver](images/toyocom/foreground.jpg)](images/toyocom/foreground.jpg)

| Photo reference | IC | Role in the reconstructed circuit |
|---|---|---|
| 5.2 | 74LS273 | Tile output register |
| 5.3 | 74LS273 | Tile fetch register |
| 5.4 | 74LS373 | Transparent attribute latch |
| 5.5 | 74LS273 | Attribute fetch register |
| 5.6 | 74LS174 | Palette and delayed flip |
| 5.7 | 74LS74 | End of tile pipeline |
| 5.8 | 74LS161 | Tile phase counter |
| 5.10 | 74LS245 | CPU data transceiver |
| RAM1 | TC5517 | Tile SRAM |

</details>

<details>
<summary><strong>N-8633-V · Background · 9 ICs</strong></summary>

The background circuit uses 8 KiB of SRAM for the scrolling playfield. The 74LS161 at 7.8 times the tile fetches. Pin 12 of the attribute latch at 7.4 supplies the signal that selects between the two graphics EPROMs marked 7 and 8 on the bootleg. Both EPROMs sit outside the highlighted circuit.

[![Background circuit with the 8 KiB SRAM and eight logic ICs beside graphics EPROMs 7 and 8](images/toyocom/background.jpg)](images/toyocom/background.jpg)

| Photo reference | IC | Role in the reconstructed circuit |
|---|---|---|
| 7.2 | 74LS273 | Tile output register |
| 7.3 | 74LS273 | Tile fetch register |
| 7.4 | 74LS373 | Transparent attribute latch |
| 7.5 | 74LS273 | Attribute fetch register |
| 7.6 | 74LS174 | Palette and delayed flip |
| 7.7 | 74LS74 | End of tile pipeline |
| 7.8 | 74LS161 | Tile phase counter |
| 7.10 | 74LS245 | CPU data transceiver |
| RAM2 | CDM6264 | Tile SRAM |

</details>
