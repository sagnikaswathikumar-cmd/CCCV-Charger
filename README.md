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

# Reference designators. The LTspice files use descriptive names and KiCad uses numbered references:

- Rs = R6, Rf = R7, Rg = R8, Rin = R13, Rd3 = R14, Rt1 = R15, Rt2 = R16, Rhys = R17, Rpre = R18.
- Csoft = C3, Cv = C4, Ci = C5, Cout = C2.
- Simulated D1 and D2 (control diodes) = D2 and D3. The input diode is D1.
- Sense amp = U2A, voltage error amp = U2B, current error amp = U3A, precharge comparator = U3B.

# Simulation (LTspice 24.1.9)

Setup:
The cell is modelled as a 3 F capacitor in series with 0.1 ohm. A real 1000 mAh cell would be about 3000 F, so this model compresses time by a factor of 1000 and the time axes in the plots are compressed to match. It is a stand-in for charge behaviour, not a real cell model. Op-amps are LTspice's generic UniversalOpAmp models and the MOSFETs are level-1 models.

1. Charge curve (simulated)
Charge curve



Precharge at about 100 mA until the cell reaches about 3.0 V (about 14 s on the compressed axis).
Constant current at 0.50455 A (average over the window), until the cell reaches 4.2 V (about 21 s).
Constant voltage at 4.2001 V with the current tapering smoothly towards zero.
Final cell voltage: 4.20013 V.
