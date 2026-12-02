# D Flip-Flop: CMOS vs Pseudo-NMOS

This is my project on designing a D flip-flop in two logic styles, full CMOS and pseudo-NMOS, and comparing them in simulation. I did it in Cadence Virtuoso using the gpdk090 (90 nm) library.

So far I have finished the schematics and the transient simulations. I haven't done the layout yet, so there is no DRC/LVS or post-layout data in this repo.

## What I was trying to find out

How much does the logic style change the flip-flop's delay, output rise/fall time and power? I expected CMOS to win on power and pseudo-NMOS to win on transistor count, and I wanted to see by how much.

## Setup

- Tool: Cadence Virtuoso (schematic editor, ADE, Visualization & Analysis XL)
- Technology: gpdk090, 90 nm
- Supply: 1.2 V
- All transistors: W = 120 nm, L = 100 nm
- Clock: 20 ns period (50 MHz), 50% duty cycle
- Simulation: transient, 0 to 100 ns
- Load capacitance: Ideal Values

## The two designs

**CMOS DFF.** 32 transistors (16 PMOS, 16 NMOS). It takes CLK, CLKbar, D and Dbar as inputs and gives Q and Qbar. It is falling-edge triggered.

| Symbol | Schematic |
|---|---|
| ![CMOS symbol](images/cmos_symbol.png) | ![CMOS schematic](images/cmos_schematic.png) |

**Pseudo-NMOS DFF.** 24 transistors (16 NMOS, 8 PMOS). Same pins as the CMOS one. The PMOS devices are always-on loads and the NMOS network does the pulling down. It is rising-edge triggered.

| Symbol | Schematic |
|---|---|
| ![NMOS symbol](images/nmos_symbol.png) | ![NMOS schematic](images/nmos_schematic.png) |

Because the two flip-flops trigger on different edges, I measured each one from its own active clock edge to the change at Q.

## Waveforms

CMOS:

![CMOS waveform](images/cmos_waveform.png)

Q updates on every falling clock edge, and D changes well away from the active edges.

Pseudo-NMOS:

![NMOS waveform](images/nmos_waveform.png)

D changes close to the 80 ns rising edge, so that capture is not valid. The 20, 40 and 60 ns edges are the valid ones.

## Results

| | CMOS | Pseudo-NMOS |
|---|---|---|
| Clock-to-Q delay | 78.52 ps | 80.48 ps |
| Q rise time | 72.78 ps | 238.4 ps |
| Q fall time | 30.25 ps | 188.9 ps |
| Average power | 2.523 µW | 186.0 µW |
| Transistors | 32 | 24 |
| Output low level (read off the waveform, roughly) | 0 V | 0.4 V |
| Output high level (roughly) | 1.2 V | 1.1 to 1.15 V |

All the pseudo-NMOS numbers were taken from the valid rising edges (20, 40 and 60 ns), not the 80 ns one. The screenshots of each measurement are in `images/measurements/`.

## What I noticed

The biggest difference is power. The CMOS flip-flop uses about 74 times less (2.5 µW against 186 µW). That makes sense, since in pseudo-NMOS the PMOS load keeps fighting the NMOS pull-down whenever the output is low, so there is a constant current path. CMOS has almost none.

The clock-to-Q delay turned out nearly the same, around 79 and 80 ps. But the pseudo-NMOS output edges are much slower, with a rise time of 238 ps against 73 ps and a fall time of 189 ps against 30 ps.

The pseudo-NMOS output also doesn't go all the way to 0 V. It sits at about 0.4 V when low, which eats into the noise margin. This is the usual downside of ratioed logic.

Pseudo-NMOS needs 8 fewer transistors (24 against 32), so it is the more compact option on paper. The trade-off is higher static power, a weaker low level and slower output edges. Which style fits better depends on whether area or power matters more. The actual area saving can only be confirmed after layout.

## Conclusion

Both flip-flops work as expected in simulation. CMOS gave full-swing outputs and about 74 times lower power, with almost the same clock-to-Q delay. Pseudo-NMOS gave a smaller transistor count, at the cost of static power and a low level of about 0.4 V. This matches the usual behaviour of the two logic styles.

## Limitations

- Pre-layout simulation only, so no wire or device parasitics.
- Only the typical corner and a single supply voltage.
- I haven't measured setup time, hold time or maximum clock frequency.
- In the pseudo-NMOS testbench D changes too close to the 80 ns rising edge, so I left that edge out of the analysis. I plan to rerun it with D moved away from the edge.

## What's next

- Draw the layout of both flip-flops
- DRC and LVS
- Extract parasitics and rerun the simulations
- Setup/hold and corner simulations

## Running it

1. Open the library in Virtuoso with the gpdk090 PDK set up.
2. Open the testbench for the flip-flop you want.
3. In ADE, run a transient analysis for 100 ns at VDD = 1.2 V.
4. Use the Calculator for delay, rise time, fall time and average power.

## Author

Gudupuru Siva Sri Harsha Vardhan, https://github.com/SivaGudupuru
