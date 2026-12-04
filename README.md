# 256 × 16 SRAM in GPDK045

A 4,096 bit single port SRAM designed at the transistor level in Cadence's generic 45 nm kit. Everything is full custom: the bitcell, row decoder, sense amps, write path, control logic, and the top level layout and routing. All numbers below are from the extracted layout (flat RC extraction), not the schematic.

![Top level layout](img/layout_top.png)

The macro is 111.3 × 44.8 µm. The two 64 × 32 arrays are on the left and right with the row decoder between them. Column I/O, control and the pins are along the bottom.

A full resolution render of the layout is in [img/layout_full.png](img/layout_full.png) (7000 px wide, zoom in to see individual cells).

## Results

Measured at 1.0 V, 70 °C, typical devices. FO4 at this corner is 34 ps.

| | Spec | This design |
|---|---|---|
| Cycle time | 24 FO4 | 24 FO4 (816 ps), same for read and write |
| Power, 50/50 read/write with worst case data | 2.0 mW | 1.985 mW |
| Total area | 12.0 M λ² | 9.85 M λ² (4,986 µm²) |
| Bitcell area | 1,600 λ² | 1,304 λ² (1.50 × 0.44 µm) |
| Cell area efficiency | > 50 % | 54.2 % |
| Clock to output | 3 FO4 | about 73 ps (2.1 FO4) |
| Slow / stopped clock | must work | passes at 50 µs per half cycle |
| Corners | 1.0 V / 70 °C, 1.1 V / 27 °C, 1.2 V / 0 °C | all pass |
| DRC / LVS | clean | clean |

GPDK045 is a teaching kit, so none of this was fabricated. These are post layout simulation results.

## Architecture

![Top level schematic](img/schematic_top.png)

- 64 rows × 64 columns with a 4:1 column mux, so there are 16 sense amps and 16 write drivers for 64 columns.
- The array is split in two halves with the row decoder in the middle. Every row has a word line driver on each side, so each driver only has 32 cells on it.
- Row decode is two 3 to 8 predecoders into 64 row gates. The word line enable only gates one of the predecoders, which means it drives 8 gates and not 64.
- StrongARM sense amp with an SR latch after it. The SR latch is also used as the master stage of the output register, so each output bit only needs one extra latch.
- Control is clock based. Word line enable, sense enable, write enable and precharge are all generated from the clock and delayed copies of it. There is no replica bitline.
- All inputs and outputs are registered. All 42 pins are on the bottom edge at a 4.4 µm pitch.

![Read path](img/read_path.png)

## Interface

| Pin | Direction | Description |
|---|---|---|
| A<7:0> | in | Address. A<7:2> picks the row, A<1:0> picks the column |
| D_input<15:0> | in | Write data |
| RD, WR | in | Read and write request. Both low is a no op |
| CLK, CLK_B | in | Clock and its complement |
| D_output<15:0> | out | Read data |
| VDD, VSS | supply | 1.0 V nominal |

All inputs are captured on the rising edge of CLK. Read data is valid shortly after the next rising edge and holds until the next read.

## Column I/O

Each of the 16 column I/O cells has the read and write column muxes, the sense amp and SR latch, the write driver, the data input flop and the output latch. The cell is 6.15 × 5.85 µm, and sits under four bitcell columns.

![Column I/O schematic](img/schematic_column_io.png)

<p>
<img src="img/layout_column_io.png" width="48%" alt="Column I/O layout">
<img src="img/column_io_blocks.png" width="48%" alt="Column I/O block arrangement">
</p>

The sense amp is a standard StrongARM latch. It has no static current and resolves the bitline split to full swing. The design target was at least 100 mV at its inputs when it fires. From the mismatch parameters in the device models the input offset sigma works out to roughly 10 to 12 mV, so 100 mV is about 8 sigma.

<img src="img/schematic_sense_amp.png" width="620" alt="StrongARM sense amplifier schematic">

## Read timing

A read takes one cycle and the data comes out right after the next rising edge. Times are in ps after the clock edge.

| Event | Time |
|---|---|
| Inputs flopped, precharge turns off | 0 |
| Word line enable | 207 |
| Word line on | 423 |
| Sense enable | 555 |
| Sense amp result latched | 744 |
| Next clock edge | 816 |
| Data valid at the output | 816 + 73 |

So the bitlines get 132 ps to develop, and by the time the sense amp fires they are 137 mV apart (102 mV at the sense amp inputs, after the column mux). The latched result is ready 72 ps before the next clock edge. The worst read has about 47 ps of slack at the output check.

These three captures are the worst case read: every address bit flips, the output bit flips, and the bit being read is the one farthest from the decoder.

Decode (clock, address, delayed clock, word line enable, word line):

![Decode waveform](img/read_decode_waveform.png)

Sensing (word line, bitlines, sense amp inputs, sense enable):

![Sensing waveform](img/read_sensing_waveform.png)

Output (sense enable, sense amp output, clock, data out):

![Output waveform](img/read_output_waveform.png)

As a sanity check on the bitline numbers: 31 µA of cell current for 132 ps into 13.8 fF would give about 0.30 V, which is twice what the simulation shows. The difference is mostly the keeper (it pushes back about 4.5 µA while the bitline is high) and the fact that the word line is still ramping for the first 40 ps or so. Including those gets the estimate down to about 0.17 V. The rest is charge sharing with the sense amp input nodes when the column mux turns on.

## Write timing

A write uses the same decode path as a read. The write driver pulls one bitline of the selected column low before the word line opens, and holds it until after the word line has closed.

![Write waveform](img/write_waveform.png)

| Event | Time (ps after the clock edge) |
|---|---|
| Write enable on, bitline starts to fall | 363 |
| Word line on | 425 |
| Cell flips | 656 to 680 |
| Word line off | 745 |
| Write enable off (45 ps into the next cycle) | 861 |
| Precharge on, bitline pulled back to VDD | 934 |

## Control

The control block makes four signals from the clock: word line enable (WLEN), sense enable (SE), write enable (WE) and the bitline reset. The logic for each one is written on the schematic.

![Control output logic](img/schematic_control_outputs.png)

![Control timing](img/control_timing.png)

The orderings that have to hold, and how much margin each one has:

| | Margin |
|---|---|
| Precharge off before the word line rises | 69 ps |
| Bitline development time before SE | 132 ps |
| SA result latched before the next clock edge | 72 ps |
| WE on before the word line (write) | 59 ps |
| WE still on after the word line turns off (write) | 116 ps |
| Address settled before WLEN opens the predecoder | 82 ps |

The word line is held on until the clock falls, and SE is timed from that same falling edge. This matters for the slow clock requirement. An earlier version turned the word line off sooner to save bitline power. At a long clock period the keepers then pulled both bitlines back up before SE fired and every read failed. Holding the word line fixed that and cost nothing at the target clock.

The same read with a 100 µs clock period (50 µs per half cycle). The word line comes on 416 ps after the clock rises and stays on for the whole high phase, and SE fires 160 ps after the clock falls:

![Read with a slow clock](img/slow_clock_read_waveform.png)

## Getting the extracted layout to work

The schematic passed. The first full extraction did not. Read data was coming out a cycle late.

The cause was the control delay chains. They were minimum size inverters, and once they had real wire on them they ran 1.7 to 2 times slower than in schematic. The word line moved 197 ps later, SE only moved 106 ps later, and the sense amp ended up firing with about 50 mV of split.

What fixed it:

- shortening the delay chains to get the bitline development time back
- doubling the NAND gates in the SR latch, which pulled the falling output edge in by about 21 ps
- faster address flops (clock to Q went from 203 ps to 142 ps), which took the predecoder race margin from 28 ps to 82 ps and left room to move the word line earlier
- placing each control gate right next to whatever it drives

Each change was tried on the extracted netlist first and only then made in layout.

## Power

The first complete layout came in at 2.24 mW against a 2.0 mW limit.

| Change | Saved |
|---|---|
| Weaker bitline keepers (they were fighting every read) | about 7 % |
| One row of address flops in place of two | 4.3 % |
| Smaller precharge and equalize devices, done in steps | about 2 %, then another 0.035 mW |

That got it to 1.985 mW. After each precharge step the same column test (a read right after a write on the same bitlines) was rerun, because that is the first thing a weak precharge breaks.

By mode it is 1.96 mW for reads, 2.04 mW for writes and 0.36 µW with the clock stopped.

Rough breakdown from net capacitance and switching activity:

| | mW |
|---|---|
| Bitlines and precharge | 0.63 |
| Column I/O (sense amps, latches, write drivers, data flops) | 0.31 |
| Control and enable buses | 0.25 |
| Decoder and word lines | 0.18 |
| Address flops, output wiring, leakage | 0.18 |

This is a hand estimate and only adds up to about 1.55 mW. The remainder is spread across smaller nets.

## Bitcell

<img src="img/layout_bitcell.png" width="640" alt="Bitcell layout">

6T cell, 1.50 × 0.44 µm. VDD, VSS and word line contacts are shared with the neighboring cells.

| | |
|---|---|
| Read SNM | 210 mV |
| Read current | 31.2 µA |
| Write trip point | 0.27 V |
| Bitline leakage | 24 pA per cell |

All from the extracted cell at 1.0 V, 70 °C. Read SNM is the side of the largest square that fits in the smaller lobe of the butterfly curve, with the word line and both bitlines at VDD.

<img src="img/snm_butterfly.png" width="560" alt="Read SNM butterfly curve">

## Layout

![Floorplan](img/floorplan_blocks.png)

The floorplan is T shaped. With the decoder in the middle, each word line is half as long as it would be with the decoder at one side, and both ends of the 16 bit word see the word line at about the same time.

| Block | Area (µm²) |
|---|---|
| Bitcells, 4,096 of them | 2,703 |
| Array including edge taps | 2,828 |
| Column I/O row | ~560 |
| Row decoder | 438 |
| Bitline reset row | ~290 |
| Predecoder, column select, control, flops | ~300 |
| Pin routing strip | 150 |
| Total bounding box | 4,986 |

Close up of the middle of the bottom edge, rendered from the GDS: the foot of the row decoder, the predecoder, column select, control core and address flops, with the column I/O rows on either side.

![Layout detail](img/layout_detail.png)

Row decoder (64 rows, a NAND2 and two word line drivers per row) and predecoder:

<p>
<img src="img/layout_row_decoder.png" width="26%" alt="Row decoder layout">
<img src="img/layout_predecoder.png" width="70%" alt="Predecoder layout">
</p>

Control core:

![Control core layout](img/layout_control_core.png)

Address flops and one bitline reset cell (precharge, equalizer and keepers):

<p>
<img src="img/layout_address_flops.png" width="66%" alt="Address flop layout">
<img src="img/layout_bitline_reset.png" width="22%" alt="Bitline reset cell layout">
</p>

## Long wires

![Long wires](img/long_wires.png)

| Net | Layer | Length | Extracted C |
|---|---|---|---|
| Word line (one side) | M2 | ~51 µm | 26.6 fF |
| Bitline | M3 | ~33 µm | 13.8 fF |
| Precharge bus (one side) | M4 | ~50 µm | 83 to 97 fF |
| SE / WE buses (one side) | M6 | ~54 µm | ~23 fF |
| Predecode lines | M3 | up to 32 µm | 40 to 47 fF |
| WLEN | M5 | ~12 µm | ~27 fF |
| Address lines | M6 | ~22 µm | ~12 fF |

Before the full layout existed the wires were modeled by hand, first as lumped caps from planned lengths and later with each block extracted on its own and only the wires between blocks estimated. Most of those estimates ended up within about 15 % of the routed values. The bitline was the one that was off: 8.4 fF estimated, 13.8 fF extracted, mostly from coupling to the supply straps next to it. Final results all use a flat extraction of the whole macro.

## Verification

Everything was run on the extracted layout. Inputs are driven with realistic slews, every output has a load on it, and each read is checked automatically.

The whole worst case run, 34 cycles of writes and reads at the 816 ps clock:

![Worst case vector, whole run](img/worst_case_vector_overview.png)

| Test | What it is for | Result |
|---|---|---|
| Functional, 1.0 V / 70 °C, 816 ps clock | boundary addresses, checkerboard data, overwrites, address isolation | 34 / 34 reads |
| Functional, 1.1 V / 27 °C, 576 ps clock | same vector | 34 / 34 reads |
| Functional, 1.2 V / 0 °C, 480 ps clock | same vector | 34 / 34 reads |
| Worst case | every address and data bit toggles on every access, also used for power | 16 / 16 reads |
| Same column | read right after a write on the same bitlines | 5 / 5 reads |
| Back to back reads | opposite data on consecutive reads | pass |
| Long clock period | 50 µs per half cycle | 8 / 8 reads |

## Some of the tradeoffs

64 × 64 was not the first plan. It started as 128 × 32 with a 2:1 mux. Going to 64 rows roughly halves the bitline capacitance, and bitline development is the slowest part of the read. 32 rows with an 8:1 mux would halve it again but doubles the word line and the mux load on each sense amp.

Timing SE from the clock means there is no replica column to design and match, and checking timing at each corner is simple. The downside is that the read can never finish earlier than the clock lets it. A self timed version was estimated to save around 0.05 mW and would have needed a new control block and output stage, so it was not worth it.

A full flop on the output was too slow for the 3 FO4 window (110 ps vs 86 ps in schematic). Since the SR latch already holds its value while the clock is high, using it as the master and adding one latch was faster and saved 8 transistors per bit.

## Files

| File | What it is |
|---|---|
| `sram_top.gds` | The full layout of the macro (top cell `TOP_SRAM_INT`), all hierarchy included |
| `sram_top.lyp` | Layer colors for viewing the GDS in KLayout |
| `TOP_SRAM_INT.cdl` | CDL netlist of the top schematic |

To look at the layout, install [KLayout](https://www.klayout.de) and run `klayout sram_top.gds -l sram_top.lyp`, or open the GDS and then use File > Load Layer Properties. The layers are labeled by their GDS numbers.

## Tools

Cadence Virtuoso, Assura (DRC, LVS, QRC), Spectre X, ADE Maestro, GPDK045.
