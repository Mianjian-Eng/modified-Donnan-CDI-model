# Modified Donnan (mD) Model Simulation

This repository contains a Python implementation of the **Modified Donnan (mD) Model** for simulating capacitive deionization (CDI) processes using microporous carbon electrodes.

## Overview
Unlike the standard Gouy-Chapman-Stern (GCS) model which assumes planar surfaces, the **mD model** is designed for **micropores (< 2nm)** where the electrical double layers (EDL) overlap.

This simulation accounts for:
1.  **EDL Overlap:** Constant potential inside the micropore ($\phi_d$).
2.  **Chemical Attraction ($\mu_{att}$):** The non-electrostatic affinity of the carbon surface for ions.
3.  **Stern Layer:** The potential drop due to the finite size of ions.

## Mathematical Framework
The model solves the potential distribution by balancing the electrode potential with the Donnan and Stern potential drops:

1.  **Potential Balance:**
    $$V_{cell}/2 = \Delta \phi_{Stern} + \Delta \phi_{Donnan}$$

2.  **Ion Concentration in Micropores:**
    The concentration inside the pore ($c_{pore}$) is modified by the chemical attraction term ($\mu_{att}$):
    $$c_{pore} = c_{bulk} \cdot \exp\left(-\frac{zF\phi_d}{RT} + \mu_{att}\right)$$

3.  **Charge Density:**
    $$\sigma = -2 F c_{bulk} \sinh\left(\frac{zF\phi_d}{RT}\right)$$

## Features
* **Non-linear Solver:** Uses `scipy.optimize.fsolve` to calculate the Donnan potential at each voltage step.
* **Dual-Axis Visualization:** Plots **Volumetric Charge Density** and **Salt Adsorption Capacity** simultaneously.
* **Parameter Sensitivity:** Allows easy adjustment of $\mu_{att}$ and $C_{Stern}$ to fit experimental data.

## Requirements
To run the simulation, install the dependencies:
```bash
pip install -r requirements.txt
