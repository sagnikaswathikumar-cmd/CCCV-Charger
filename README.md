# CCCV-Charger
The CCCV charger is a single-cell Li-ion charger built from a voltage reference, op-amps and a pass transistor. It takes 5 V from USB-C, fast-charges at about 500 mA, holds the cell at 4.20 V, and charges a deeply discharged cell gently (about 100 mA) before switching to full current. A soft-start removes the current spike at power-up.

<img width="495" height="441" alt="image" src="https://github.com/user-attachments/assets/3928e1f5-477a-4216-8439-27d7252bd59f" />

# How to read the numbers in this README 
Each number in this file is either:
1. (simulated): read from an LTspice run in this repository.
2. (calculated): worked out from equations or from the Python script in analysis/.
3. (chosen): a design choice that was not simulated.

# Why build this instead of using a charger IC?
Using a charger IC would hide the interesting part. Building the control loops from op-amps, a reference and a pass transistor meant working through the problems a charger IC solves for you like setting a precise 4.20 V limit, measuring current through a 0.1 ohm resistor, handing control between two loops, keeping both loops stable, and surviving component tolerances and heat.

# Specifications
- Input: 5 V from USB-C (5.1 kohm resistors on CC1 and CC2), through a Schottky diode that blocks reverse current.
- Cell: single-cell Li-ion, designed around 1000 mAh. Other capacities mean changing a few resistor values.
- Final voltage: 4.200 V, set with a 10 kohm multi-turn trimmer.
- Fast-charge current: about 500 mA (0.5C). Simulated: 0.5046 A.
- Precharge: about 100 mA while the cell is below about 3.0 V.
- Soft-start: the current setting ramps up over about 20 ms.
- PCB: 2 layers, USB-C input, JST-PH battery connector, test points on key nets.

# How it works
The charger is basically two feedback loops sharing one pass transistor. A TL431 provides a 2.495 V reference. One loop divides the cell voltage down and compares it with that reference to hold the cell at 4.20 V. The other measures the charge current across a 0.1 ohm resistor, amplifies it by 10.1, and compares it with a level derived from the same reference, which sets about 504 mA. Two diodes pick whichever loop wants less current, so the handover from constant current to constant voltage happens on its own. That signal drives a small N-MOSFET, which controls a P-MOSFET acting as an adjustable valve between the 5 V USB supply and the cell. A few extra pieces round it out: a soft-start capacitor on the current reference, a comparator that drops the current to about 100 mA while the cell is below about 3 V, 22 nF compensation capacitors that keep both loops stable, and a Schottky diode that stops the cell leaking back into the USB port.

# Schematic
<img width="661" height="316" alt="image" src="https://github.com/user-attachments/assets/cc7c2a19-13d6-4aad-8c29-f0681156f1e9" />

# Reference designators. 
The LTspice files use descriptive names and KiCad uses numbered references:
- Rs = R6, Rf = R7, Rg = R8, Rin = R13, Rd3 = R14, Rt1 = R15, Rt2 = R16, Rhys = R17, Rpre = R18.
- Csoft = C3, Cv = C4, Ci = C5, Cout = C2.
- Simulated D1 and D2 (control diodes) = D2 and D3. The input diode is D1.
- Sense amp = U2A, voltage error amp = U2B, current error amp = U3A, precharge comparator = U3B.

# Simulation (LTspice 24.1.9)

Setup:
The cell is modelled as a 3 F capacitor in series with 0.1 ohm. A real 1000 mAh cell would be about 3000 F, so this model compresses time by a factor of 1000 and the time axes in the plots are compressed to match. It is a stand-in for charge behaviour, not a real cell model. Op-amps are LTspice's generic UniversalOpAmp models and the MOSFETs are level-1 models.

1. Charge curve (simulated)
Charge curve

<img width="929" height="220" alt="image" src="https://github.com/user-attachments/assets/93076608-c7a6-42f4-b839-08d77a3494fc" />

Precharge at about 100 mA until the cell reaches about 3.0 V (about 14 s on the compressed axis).
Constant current at 0.50455 A (average over the window), until the cell reaches 4.2 V (about 21 s).
Constant voltage at 4.2001 V with the current tapering smoothly towards zero.
Final cell voltage: 4.20013 V.

2. Start-up current (simulated)
Start-up spike

<img width="924" height="222" alt="image" src="https://github.com/user-attachments/assets/a4ae24eb-aa72-4a16-9ef6-15536caf04f8" />

Without soft-start, the first charge showed a short current spike of about 1.72 A before settling at 0.5 A.

3. Component tolerances
LTspice sweep, full circuit, 30 random builds per case (simulated). The values were read with the plot cursor.

<img width="721" height="172" alt="image" src="https://github.com/user-attachments/assets/a5a9998f-acdf-4500-8614-8dbb02f3e1c0" />

Case A (all resistors 1%, reference 1%): final voltage 4.1421 to 4.2574 V; charge current 492.1 to 517.3 mA.
Case B (resistors 1%, reference 0.5%): final voltage 4.1622 to 4.2374 V; charge current 494.5 to 517.4 mA.
Case C (divider R4 and R5 at 0.1%, other resistors 1%, reference 0.5%): final voltage 4.1782 to 4.2216 V; charge current 494.7 to 517.4 mA.

4. Tolerance sweep
Python Monte Carlo of the circuit equations, 100,000 builds per case, uniform tolerances, random seed 1 (calculated). See analysis/tol_mc.py.

<img width="442" height="205" alt="image" src="https://github.com/user-attachments/assets/ee9f353c-6b30-451d-bc5c-bfab6ef680ee" />

Case A: final voltage 4.1255 to 4.2758 V (spread 150 mV); current 482.5 to 528.4 mA.
Case B: final voltage 4.1466 to 4.2538 V (spread 107 mV); current 483.7 to 525.5 mA.
Case C: final voltage 4.1760 to 4.2244 V (spread 48 mV); current 483.4 to 526.1 mA.
The equations reproduce the simulated nominal point (4.2001 V, about 504 mA).

5. Loop stability (simulated)
The loop was broken at Q3's gate, which draws no current, with an AC source in series. The loop gain is -V(ctrl)/V(qg). For this test the cell is replaced by a fixed DC source: 3.8 V for the constant-current loop and 4.18 V for the constant-voltage loop.

<img width="809" height="191" alt="image" src="https://github.com/user-attachments/assets/03bc61b1-a9dd-43cf-9202-99c444634e10" />

Constant-current loop, default 10 MHz op-amps, C4 = C5 = 10 nF: crossover 29.76 kHz, phase margin 67.6 degrees.
Constant-current loop, 1 MHz op-amps (realistic), C4 = C5 = 10 nF: crossover 28.22 kHz, phase margin 52.9 degrees. This is marginal.
Constant-current loop, 1 MHz op-amps, C4 = C5 = 22 nF: crossover 14.64 kHz, phase margin about 70 degrees.
Constant-voltage loop, 1 MHz op-amps, C4 = C5 = 22 nF: crossover 190.7 Hz, phase margin about 90 degrees.
Loop gain, constant-current loop

Decision: C4 = C5 = 22 nF, because 10 nF left only about 53 degrees with realistic 1 MHz op-amps.

6. Fault and edge cases (simulated)
- Empty cell (0 V): charged at about 100 mA (the precharge level). The cell terminal starts near 20 mV (the drop across the cell and sense resistances) and rises as the model cell fills. The pass transistor dissipates about 0.47 W.
- Output short, with a 4.5 mV offset on the sense amplifier: current limited to about 55 mA and terminal voltage about 6 mV. Without the offset the limit would be about 100 mA, the same as the empty-cell case. For comparison, a 0.5 A short would dissipate about 2.3 W in the pass transistor. This is calculated.
- No cell connected: the output overshoots above the 4.2 V target (to about the supply voltage in the simulation) and then decays slowly. See the limitations.

# Heat
From the simulated power plot, the pass transistor dissipates up to about 0.8 W at the start of the 500 mA phase and about 0.2 to 0.25 W during precharge. This is why the design uses a SOT-223 transistor with a copper pour on its drain tab.

# PCB (KiCad)
- 2-layer board with a ground pour on the bottom layer.
- Power path laid out in a line from the USB-C connector through D1 and Q1 to the battery connector.
- Q1 (SOT-223) sits on a copper pour on its drain (bat) tab for heat.
- The sense resistor R6 has separate thin traces to the sense amplifier so the 50 mV measurement does not share the charge-current path.
- 100 nF decoupling capacitors right at each op-amp's supply pins.
 
<img width="460" height="438" alt="image" src="https://github.com/user-attachments/assets/de6258f0-57c7-44ab-91e8-b3e59d0b05db" />
<img width="502" height="460" alt="image" src="https://github.com/user-attachments/assets/24cda8eb-9319-41be-bdb8-d515e54855ce" />

# Bill of materials (key parts)
- U1: TL431, SOT-23, 2.495 V reference. R3: 1 kohm bias.
- U2, U3: TLV9002 dual rail-to-rail op-amps (two packages, four amplifiers).
- Q1: P-channel MOSFET, SOT-223, 20 to 30 V, Rds(on) under about 0.2 ohm at 4.5 V gate drive. 
- Q2, Q3: 2N7002.
- D1: Schottky, SS14 (40 V, 1 A). D2, D3: 1N4148W.
- R6: 0.1 ohm, 1%, 1206 (sense). R7: 91 kohm. R8: 10 kohm. R9: 39 kohm. R10: 10 kohm.
- R4: 64.9 kohm, 0.1%, in series with RV1, a 10 kohm multi-turn trimmer (for example Bourns 3296W-1-103LF). R5: 100 kohm, 0.1%.
- R11, R12, R13, R15: 10 kohm. R14: 1 kohm. R16: 24 kohm. R17: 1 Mohm. R18: 2 kohm. R1, R2: 5.1 kohm.
- C1, C2: 10 uF. C3: 1 uF. C4, C5: 22 nF. C6, C7: 100 nF.
- J1: USB-C, 16-pin. J2: JST-PH, 2-pin.
All values were chosen from the simulations except where noted. The exact parts (TLV9002, TL431, Q1) were chosen but not simulated with manufacturer models.

# Limitations and known gaps
- Not built or measured. All results are from simulation and calculation.
- Generic models. The simulation uses generic op-amp and MOSFET models and an ideal 2.495 V source in place of the real TL431. Real parts will differ.
- Model cell. The 3 F capacitor model is not a real cell, and the time axes are compressed.
- Trimmer failure mode. RV1 sits in the upper leg of the divider. If its wiper lost contact, the final voltage would rise to about 4.36 V, which is too high. A safer version would put the trimmer in the lower leg.
- No-cell overshoot. With no cell attached, the output overshoots 4.2 V in simulation.
- No end-of-charge detection, thermistor cut-off or status LEDs.
- No protection. There is no fuse, ESD or reverse-polarity protection, and no cell protection. Use a cell with its own protection board.
- Input headroom. The pass transistor needs voltage headroom, so a low USB voltage (for example from a long cable) could prevent a full charge. This was not characterised.
- Linear regulation. Efficiency is low and the pass transistor gets hot (see Heat above).
- Tolerance model. The Python analysis ignores temperature, reference drift and amplifier offset.

# Repository layout
- schematic/: KiCad schematic and a PDF export
- pcb/: KiCad PCB, plus fabrication outputs if exported
- simulation/: LTspice files (04_precharge.asc is the main charger; 05_tests.asc adds the input diode; 05b_tolerance.asc is the tolerance sweep; 06_loopgain.asc is the stability test)
- analysis/: tol_mc.py (Python tolerance analysis)
- docs/: images and FROZEN_VALUES.txt (the final component values and why they were chosen)

# Lisence
**Python code** (`analysis/`): MIT Licence. See `LICENSE`.

**Hardware design files** (KiCad schematic and PCB, LTspice files): CERN Open Hardware Licence Version 2, Permissive (CERN-OHL-P-2.0). See `LICENSE-HARDWARE`.
