# Psychic 5 Hybrid

[HW Simulator](README.md) · [User guide](USER-GUIDE.md)

The original Jaleco Psychic 5 video board uses one Toyocom N-8633-S for video timing and two N-8633-V modules for the foreground and background. This variant keeps the Jaleco board and replaces only those modules. All three replacement circuits were reconstructed from the physical Psychic 5 bootleg video PCB shown below.

[![Component side of the bootleg video PCB with timing in blue, foreground in amber and background in green](images/toyocom/board.jpg)](images/toyocom/board.jpg)

## Reading the photographs

The labels **5.2**, **7.8**, **O1**, **O2**, **RAM1**, **RAM2** and the other position labels in the tables are reference designators assigned for this reconstruction. They were added to the photographs. The IC column lists the chip type for each position. O1 and O2 identify the two sideways chips in the timing circuit.

Inside each package, Physical PCB shows the relative positions of the chips on the bootleg. Photographs and continuity checks establish part of the wiring. Some connections are inferred, including connections based on [Sehyeon Kim (Raki)’s Psychic 5 FPGA core](https://github.com/ika-musume/ikacore_Psychic5) (GPL v2 or later).

## Inspecting a circuit

Choose **Psychic 5 - Toyocom** and open **Physical PCB → VIDEO PCB**. Click the centre of a Toyocom package to see its chips. Select a chip to inspect it or click a pin to open **Pin actions**. Choose **Probe** to follow a signal. Use **`< PCB`** to return to the main video board.

For example, the foreground tile code travels from RAM1 through registers **5.3** and **5.2**. Pin 5 of **5.2** drives address bit A5 of the graphics EPROM at **5F**. Follow this net in **Signal Flow** to compare the register output with the EPROM input.

## Circuit guide and IC legend

Expand a circuit by clicking its title or thumbnail. Click the larger photograph to open it at full size.

<details>
<summary><img src="images/toyocom/timing-thumb.jpg" width="96" height="96" align="middle" alt=""> <strong>N-8633-S · Video timing · 14 ICs</strong></summary>

The horizontal counters track the pixel position within a line. The vertical counters track the line within a frame. The XOR gates adjust the count signals for screen orientation. The 74LS245 at 4.6 and the 74LS374 at 3.6 put horizontal and vertical counts on the shared bus at different times.

<table>
<thead>
<tr><th scope="col">Circuit photograph</th><th scope="col">Ref.</th><th scope="col">IC</th><th scope="col">Role</th></tr>
</thead>
<tbody>
<tr>
<td rowspan="14" valign="top">
<a href="images/toyocom/timing.jpg"><img src="images/toyocom/timing.jpg" width="390" alt="Timing circuit with both counter chains, the two sideways ICs O1 and O2, and the horizontal and vertical bus interfaces"></a>
</td>
<th scope="row">3.1</th><td><code>74LS08</code></td><td>Horizontal gating</td>
</tr>
<tr>
<th scope="row">3.2</th><td><code>74LS74</code></td><td>H/V divide by two</td>
</tr>
<tr>
<th scope="row">3.3</th><td><code>74LS161</code></td><td>Vertical high counter</td>
</tr>
<tr>
<th scope="row">3.4</th><td><code>74LS86</code></td><td>Vertical XOR</td>
</tr>
<tr>
<th scope="row">3.5</th><td><code>74LS86</code></td><td>Vertical XOR</td>
</tr>
<tr>
<th scope="row">3.6</th><td><code>74LS374</code></td><td>V bus register</td>
</tr>
<tr>
<th scope="row">4.1</th><td><code>74LS04</code></td><td>Timing inverter</td>
</tr>
<tr>
<th scope="row">4.2</th><td><code>74LS161</code></td><td>Horizontal high counter</td>
</tr>
<tr>
<th scope="row">4.3</th><td><code>74LS86</code></td><td>Horizontal XOR</td>
</tr>
<tr>
<th scope="row">4.4</th><td><code>74LS161</code></td><td>Horizontal low counter</td>
</tr>
<tr>
<th scope="row">4.5</th><td><code>74LS86</code></td><td>Horizontal XOR</td>
</tr>
<tr>
<th scope="row">4.6</th><td><code>74LS245</code></td><td>H bus driver</td>
</tr>
<tr>
<th scope="row">O1</th><td><code>74LS32</code></td><td>Horizontal OR</td>
</tr>
<tr>
<th scope="row">O2</th><td><code>74LS161</code></td><td>Vertical low counter</td>
</tr>
</tbody>
</table>

</details>

<details>
<summary><img src="images/toyocom/foreground-thumb.jpg" width="96" height="96" align="middle" alt=""> <strong>N-8633-V · Foreground · 9 ICs</strong></summary>

The foreground circuit reads the tile code and its attributes from 2 KiB of SRAM. The code selects the graphic for a character or title tile. The 74LS373 latch at 5.4 passes the attribute bits while enabled and holds them when the enable goes low. These bits supply extra graphics address bits, palette selection and flip controls.

<table>
<thead>
<tr><th scope="col">Circuit photograph</th><th scope="col">Ref.</th><th scope="col">IC</th><th scope="col">Role</th></tr>
</thead>
<tbody>
<tr>
<td rowspan="9" valign="top">
<a href="images/toyocom/foreground.jpg"><img src="images/toyocom/foreground.jpg" width="390" alt="Foreground circuit with SRAM, tile registers, attribute latch, timing logic and CPU data transceiver"></a>
</td>
<th scope="row">5.2</th><td><code>74LS273</code></td><td>Tile output register</td>
</tr>
<tr>
<th scope="row">5.3</th><td><code>74LS273</code></td><td>Tile fetch register</td>
</tr>
<tr>
<th scope="row">5.4</th><td><code>74LS373</code></td><td>Transparent attribute latch</td>
</tr>
<tr>
<th scope="row">5.5</th><td><code>74LS273</code></td><td>Attribute fetch register</td>
</tr>
<tr>
<th scope="row">5.6</th><td><code>74LS174</code></td><td>Palette and delayed flip</td>
</tr>
<tr>
<th scope="row">5.7</th><td><code>74LS74</code></td><td>End of tile pipeline</td>
</tr>
<tr>
<th scope="row">5.8</th><td><code>74LS161</code></td><td>Tile phase counter</td>
</tr>
<tr>
<th scope="row">5.10</th><td><code>74LS245</code></td><td>CPU data transceiver</td>
</tr>
<tr>
<th scope="row">RAM1</th><td><code>TC5517</code></td><td>Tile SRAM</td>
</tr>
</tbody>
</table>

</details>

<details>
<summary><img src="images/toyocom/background-thumb.jpg" width="96" height="96" align="middle" alt=""> <strong>N-8633-V · Background · 9 ICs</strong></summary>

The background circuit uses 8 KiB of SRAM for the scrolling playfield. The 74LS161 at 7.8 times the tile fetches. Pin 12 of the attribute latch at 7.4 supplies the signal that selects between the two graphics EPROMs marked 7 and 8 on the bootleg. Both EPROMs sit outside the highlighted circuit.

<table>
<thead>
<tr><th scope="col">Circuit photograph</th><th scope="col">Ref.</th><th scope="col">IC</th><th scope="col">Role</th></tr>
</thead>
<tbody>
<tr>
<td rowspan="9" valign="top">
<a href="images/toyocom/background.jpg"><img src="images/toyocom/background.jpg" width="390" alt="Background circuit with the 8 KiB SRAM and eight logic ICs beside graphics EPROMs 7 and 8"></a>
</td>
<th scope="row">7.2</th><td><code>74LS273</code></td><td>Tile output register</td>
</tr>
<tr>
<th scope="row">7.3</th><td><code>74LS273</code></td><td>Tile fetch register</td>
</tr>
<tr>
<th scope="row">7.4</th><td><code>74LS373</code></td><td>Transparent attribute latch</td>
</tr>
<tr>
<th scope="row">7.5</th><td><code>74LS273</code></td><td>Attribute fetch register</td>
</tr>
<tr>
<th scope="row">7.6</th><td><code>74LS174</code></td><td>Palette and delayed flip</td>
</tr>
<tr>
<th scope="row">7.7</th><td><code>74LS74</code></td><td>End of tile pipeline</td>
</tr>
<tr>
<th scope="row">7.8</th><td><code>74LS161</code></td><td>Tile phase counter</td>
</tr>
<tr>
<th scope="row">7.10</th><td><code>74LS245</code></td><td>CPU data transceiver</td>
</tr>
<tr>
<th scope="row">RAM2</th><td><code>CDM6264</code></td><td>Tile SRAM</td>
</tr>
</tbody>
</table>

</details>
