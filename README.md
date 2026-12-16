# Fabrication and Electrical Characterization of Resistive Random-Access Memory (RRAM)

[![Institution - IIT Jodhpur](https://img.shields.io/badge/Institution-IIT_Jodhpur-003366?style=flat&logo=academia)](https://www.iitj.ac.in)
[![Department - Electrical Engineering](https://img.shields.io/badge/Department-Electrical_Engineering-darkblue?style=flat)](https://ee.iitj.ac.in)
![Device - Ag/CuxO/FTO RRAM](https://img.shields.io/badge/Device-Ag%2FCuxO%2FFTO%20RRAM-orange?style=flat)
![Deposition - RF Sputtering & Thermal PVD](https://img.shields.io/badge/Deposition-RF%20Sputtering%20%26%20Thermal%20PVD-teal?style=flat)
![Instrumentation - Keithley 2634B SMU](https://img.shields.io/badge/Instrumentation-Keithley%202634B%20SMU-purple?style=flat)
![Status - Completed](https://img.shields.io/badge/Status-Completed-success?style=flat)

> **Author:** Shrey Painuli (M25EET007)  
> **Course:** Microsystems Fabrication Technology  
> **Course Instructor:** Prof. Mahesh Kumar  
> **Department:** Department of Electrical Engineering, Indian Institute of Technology (IIT) Jodhpur  

---

## ⚡ Project Overview

This repository documents the end-to-end cleanroom microfabrication, physical thin-film deposition, and comprehensive electrical & neuromorphic characterization of **Resistive Random-Access Memory (RRAM)** devices.

As conventional charge-storage memory (Flash) approaches fundamental quantum-mechanical scaling limits below 10 nm, RRAM emerges as a leading next-generation non-volatile memory (NVM) and neuromorphic computing candidate offering low-power operation, multi-level analog programmability, and seamless back-end-of-line (BEOL) CMOS integration. The fabricated device uses a **Metal–Insulator–Metal (MIM)** capacitor-like thin-film crossbar stack:
- **Bottom Electrode:** Commercial transparent conductive **Fluorine-doped Tin Oxide (`FTO`, SnO<sub>2</sub>:F)** on float glass (R<sub>s</sub> ≈ 10–15 Ω/sq)
- **Active Switching Layer:** RF magnetron-sputtered **copper oxide (Cu<sub>x</sub>O, ~50 nm)** deposited at ambient temperature
- **Top Contact Pads:** Thermally evaporated **Silver (`Ag`, ~100 nm)** circular micro-pads (~300 µm diameter) patterned via mechanical shadow masking

Electrical measurements conducted on a **Keithley 2634B System SourceMeter (SMU)** confirm repeatable bipolar resistive switching (V<sub>SET</sub> ≈ +2.2 to +2.5 V, V<sub>RESET</sub> ≈ −1.5 to −2.5 V), a pinched hysteresis loop strictly passing through (0 V, 0 A), an ON/OFF resistance ratio of **~46.0** at V<sub>read</sub> = 0.2 V (expanding above 10<sup>2</sup>–10<sup>3</sup> over broader bias ranges), and smooth analog synaptic modulation across **10+ pulse endurance cycles**.

<p align="center">
  <img src="assets/rram_fabrication_workflow.png" alt="Ag/CuxO/FTO RRAM Microfabrication & Characterization Workflow" width="100%"/>
</p>

---

## 🧪 1. Substrate Cleaning & Device Architecture

Substrate surface purity directly governs oxide nucleation density, interfacial trap states, and dielectric breakdown uniformity. Commercial `FTO`-coated float glass slides were degreased via a sequential **4-stage ultrasonic solvent cleaning protocol** prior to vacuum loading to eliminate organic films, adsorbed moisture, and particulate pinholes.

| Stage | Chemical Solvent | Bath Temp. | Duration | Governing Physical & Chemical Rationale |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Acetone** (CH<sub>3</sub>COCH<sub>3</sub>) | Ambient (25°C) | 10 min | Aggressive dissolution of synthetic grease, waxes, and organic handling films |
| **2** | **Isopropanol (IPA)** | Ambient (25°C) | 10 min | Stripping of residual acetone stains; displaces fine non-polar residues |
| **3** | **Deionized (DI) Water** | Ambient (25°C) | Cascade | High-resistivity ionic rinse (18.2 MΩ·cm) removing chemical solvent traces |
| **4** | **Filtered N<sub>2</sub> Gas** | Ambient (25°C) | Blow dry | Complete moisture displacement and particle-free inert dehydration |

<p align="center">
  <img src="assets/fig1_fabricated_specimen.jpg" alt="Fabricated Ag/CuxO/FTO-glass RRAM devices in cleanroom petri dish" width="540"/><br/>
  <em>Batch of fabricated Ag/Cu<sub>x</sub>O/FTO-glass RRAM chips in cleanroom petri dish storage, showing shadow-masked circular Ag top electrode arrays</em>
</p>

---

## 🟣 2. Thin-Film Deposition: RF Sputtering & Shadow-Mask PVD

### RF Magnetron Sputtering of the Cu<sub>x</sub>O Switching Layer
Radio-frequency (`13.56 MHz`) magnetron sputtering was selected to deposit the ~50 nm transition-metal-oxide switching film. Applying an RF alternating field prevents positive charge buildup on semi-insulating oxide targets while sustaining a dense pink-violet Argon plasma discharge.

<p align="center">
  <img src="assets/fig3a_sputtering_plasma.png" alt="Multi-port high-vacuum RF sputtering chamber displaying pink-violet argon plasma discharge" width="560"/><br/>
  <em>Multi-port high-vacuum RF sputtering chamber displaying stable pink-violet Argon plasma discharge during Cu<sub>x</sub>O deposition</em>
</p>

| Process Parameter | Recorded Laboratory Value | Equipment Specification & Physical Role |
| :--- | :--- | :--- |
| **Deposition Technique** | RF Magnetron Sputtering (`13.56 MHz`) | Prevents target dielectric charging; sustains stable plasma discharge |
| **Target Material** | High-Purity Copper Oxide (CuO / Cu<sub>2</sub>O) | Supplies copper and oxygen atomic species for sub-stoichiometric film |
| **Sputtering RF Power** | `80 W` (Operating window: `80–100 W`) | Controls Ar<sup>+</sup> ion bombardment energy, sputter yield, and rate |
| **Working Gas & Flow** | Pure Argon (Ar) @ `40 sccm` | Inert sputter gas sustaining dense glow discharge without oxidation |
| **Vacuum Pressures** | Base `< 2 × 10⁻⁵ mbar` \| Work `2.0 × 10⁻² mbar` (`~15 mTorr`) | Turbomolecular base vacuum; maintains mean free path & film uniformity |
| **Deposition Duration** | `34 minutes` | Yields nominal film thickness of **~50 nm** (calibrated rate ≈ 1.47 nm/min) |
| **Substrate Temperature** | Ambient / Unheated (`~25°C`) | Preserves disordered nanocrystalline defect matrix essential for filamentation |

### Top Electrode Formation by Thermal Evaporation (Shadow Masking)
Discrete circular **Silver (`Ag`, ~100 nm)** top contact pads were deposited via thermal evaporation PVD (`< 1 × 10⁻⁵ mbar` base pressure) from a resistive tungsten boat through a clamped precision mechanical shadow mask (`~300 µm` aperture diameter). Shadow masking eliminates wet chemical etching, photoresist spin-coating, alkaline developers, and organic strippers that could corrode or contaminate the moisture-sensitive 50 nm oxide layer.

---

## 🔬 3. Parallel Study: CVD of 2D Chalcogenides (TiS<sub>2</sub> on PtSi)

In parallel with room-temperature sputtered oxides, the lab studied atomically layered **titanium disulphide (TiS<sub>2</sub>)** grown by Chemical Vapour Deposition (CVD) on catalytic platinum silicide (PtSi) substrates between `400°C` and `500°C`:

```
TiCl4 (g)  +  2 H2S (g)   ───►   TiS2 (s)  +  4 HCl (g) ↑
```

| Technological Metric | RF Magnetron Sputtered Oxide (Cu<sub>x</sub>O) | CVD Layered 2D Chalcogenide (TiS<sub>2</sub>) |
| :--- | :--- | :--- |
| **Deposition Nature** | Physical momentum ejection (Ar<sup>+</sup> ion collision) | Thermally driven heterogeneous surface chemical reaction |
| **Substrate Temperature** | Ambient / Room temperature (`~25°C`) | Elevated thermal activation (`400°C – 500°C`) |
| **Film Morphology** | Amorphous to fine nanocrystalline grain boundaries | Layered two-dimensional van der Waals crystal planes |
| **Switching Driving Force** | Oxygen vacancy (V<sub>O</sub><sup>++</sup>) percolation filamentation | Intercalation / vacancy migration along van der Waals gaps |
| **BEOL Thermal Budget** | **Excellent** (`< 100°C`; fully CMOS compatible) | Moderate (requires thermal optimization for BEOL integration) |
| **Dynamic ON/OFF Ratio** | High (`> 10² – 10³`; distinct digital memory states) | Moderate to high (excellent analog neuromorphic plasticity) |

---

## 🎯 4. Electrical Characterization Setup (Keithley 2634B SMU)

Current–voltage (`I–V`) and pulse measurements were conducted on a manual micro-probe station paired with a dual-channel **Keithley 2634B System SourceMeter (SMU)** controlled via **Keithley KickStart**. Under stereo-microscopy, Probe 1 contacted a circular `Ag` top pad while Probe 2 landed on the exposed peripheral edge of the `FTO` bottom electrode.

| (a) Micro-Probe Station Contacting Ag / FTO | (b) KickStart Dual Sweep (`-4 V` to `+3 V`) | (c) KickStart Negative Quadrant (`0 V` to `-4 V`) |
| :---: | :---: | :---: |
| <img src="assets/fig6a_probing_station.jpg" width="265"/> | <img src="assets/fig6b_kickstart_settings.jpg" width="265"/> | <img src="assets/fig6c_kickstart_neg_settings.jpg" width="265"/> |
| *Tungsten micro-probes on Ag dot & FTO edge* | *`7.007 mV` step, 1000 pts, `0.1 A` compliance* | *Negative reset sweep (`-4.004 mV` step)* |

* **Programmed Dual-Sweep Profile:** `0 V ➔ +3 V ➔ 0 V ➔ -4 V ➔ 0 V` (`7.007 mV` step size, `1000` sweep points / `1999` calculated points)
* **Compliance Protection:** I<sub>comp</sub> = `0.1 A` (`100 mA`) enforced during positive bias sweeps to prevent destructive thermal runaway during filament formation

---

## 📊 5. Bipolar Resistive Switching & Quantitative Memory Window

### Semi-Log |I|–V Dynamics & Pinched Hysteresis Loop
Starting in the pristine High Resistance State (HRS) with sub-microampere leakage (`< 1 µA`), a sharp current surge occurs at V<sub>SET</sub> ≈ `+2.2 V to +2.5 V`, switching the cell into the Low Resistance State (LRS). Reversing polarity maintains high conduction until V<sub>RESET</sub> ≈ `−1.5 V to −2.5 V`, restoring the HRS. On a linear scale, the curve exhibits a classic **pinched hysteresis loop** passing strictly through `(0 V, 0 A)`, confirming pure memristive filament dynamics rather than capacitive displacement current.

| (a) Bipolar Switching Curve (Semi-Log Scale) | (b) Pinched Hysteresis Loop (Linear Scale) |
| :---: | :---: |
| <img src="assets/fig7a_semilog_iv_curve.jpg" width="400"/> | <img src="assets/fig7b_linear_hysteresis_loop.jpg" width="400"/> |
| *Distinct SET (`HRS → LRS` near `+2.3 V`) & RESET (`LRS → HRS` near `−2.0 V`)* | *Pinched hysteresis loop crossing strictly through `(0 V, 0 A)`* |

### Quantitative Readout at V<sub>read</sub> = 0.2 V & Multi-Cycle Stability
High-resolution cursor extraction at a non-disturbing readout bias (V<sub>read</sub> = `197.1972 mV` ≈ `0.2 V`) quantifies the sensing window, while consecutive sweep overlays confirm tight cycle-to-cycle repeatability:

| (a) Zoomed Readout at V<sub>read</sub> = 0.2 V | (b) Multi-Cycle Hysteresis Overlay |
| :---: | :---: |
| <img src="assets/fig8a_zoomed_readout.jpg" width="400"/> | <img src="assets/fig8b_multicycle_overlay.jpg" width="400"/> |
| *LRS (`2.060024 mA`, `95.7 Ω`) vs. HRS (`44.77667 µA`, `4.40 kΩ`)* | *Consecutive multi-cycle overlay confirming robust stability* |

* **Low Resistance State (LRS):** I<sub>LRS</sub> = `2.060024 mA` ──► **R<sub>LRS</sub> ≈ 95.7 Ω**
* **High Resistance State (HRS):** I<sub>HRS</sub> = `44.77667 µA` ──► **R<sub>HRS</sub> ≈ 4.40 kΩ**
* **Memory ON/OFF Window Ratio:** `ON/OFF` = I<sub>LRS</sub> / I<sub>HRS</sub> ≈ **46.0** at `0.2 V` (expanding above **10<sup>2</sup>–10<sup>3</sup>** over broader bias ranges such as `±1.5 V`)
* **Physical Switching Mechanism:** Under positive top-electrode bias, oxygen ions (O<sup>2−</sup>) drift toward the anode, leaving behind a percolating oxygen-vacancy (V<sub>O</sub><sup>++</sup>) conductive filament across the 50 nm Cu<sub>x</sub>O matrix (**SET**). Reversed bias and localized Joule heating drive O<sup>2−</sup> ions back into the constriction to recombine with vacancies and rupture the filament (**RESET**).

---

## 🧠 6. Neuromorphic Synaptic Plasticity & Pulse Endurance

To evaluate electronic synapse suitability for neuromorphic hardware, pulse-train characterization was performed on the Keithley 2634B. Positive voltage pulse trains (`0 s` to `1 s`) induce gradual **Long-Term Potentiation (LTP)** from `~1.5 mA` to `3.2 mA`, while negative pulse trains (`1 s` to `2 s`) trigger progressive **Long-Term Depression (LTD)** down toward `~0.5 mA`. Continuous pulsing over **10+ consecutive full cycles** across a `20 s` operational window maintains peak currents around `~3.8 mA` with negligible state drift.

| (a) Synaptic Potentiation & Depression Pulses | (b) Multi-Cycle Pulse Endurance Cycling |
| :---: | :---: |
| <img src="assets/fig9_pulse_potentiation_depression.jpg" width="400"/> | <img src="assets/fig10_pulse_endurance.jpg" width="400"/> |
| *Gradual analog conductance modulation (`1.5 mA → 3.2 mA` LTP / `→ 0.5 mA` LTD)* | *`10+` consecutive potentiation/depression cycles over a `20 s` window* |

---

## 📋 7. Comprehensive Performance Summary

| Device / Operating Parameter | Measured Experimental Value | Significance & Physical Governing Regime |
| :--- | :--- | :--- |
| **Electrode Material / Stack** | `Ag (~100 nm) / CuxO (~50 nm) / FTO Glass` | MIM crossbar geometry with transparent conductive bottom contact |
| **Active Switching Thickness** | `~50 nm` (RF Sputtered, `34 min`, `40 sccm Ar`) | Nanoscale oxide barrier optimizing low switching voltage & high field |
| **Readout Bias (V<sub>read</sub>)** | `0.2 V` (`197.1972 mV` cursor verified) | Non-destructive read bias preserving stored filament state |
| **LRS Current / Resistance** | `2.060 mA` \| R<sub>LRS</sub> ≈ `95.7 Ω` | Highly conductive percolating oxygen-vacancy metallic filament |
| **HRS Current / Resistance** | `44.78 µA` \| R<sub>HRS</sub> ≈ `4.40 kΩ` | Reset state with ruptured dielectric gap blocking carrier flow |
| **ON/OFF Ratio (@ `0.2 V`)** | **≈ 46.0** (Peak dynamic window `> 10² – 10³`) | Clear distinguishability between logic states `'1'` and `'0'` |
| **Set / Reset Thresholds** | V<sub>SET</sub> ≈ `+2.2 to +2.5 V` \| V<sub>RESET</sub> ≈ `−1.5 to −2.5 V` | Symmetric, well-controlled bipolar switching thresholds |
| **Neuromorphic Synaptic Range** | `1.5 mA → 3.2 mA` (LTP) / `3.2 mA → 0.5 mA` (LTD) | Multi-state analog weight modulation for in-memory computing |
| **Pulse Endurance Cyclability** | `> 10+` consecutive pulse trains (`20 s` window) | Robust cyclability without dielectric breakdown or state fatigue |

---

## 📚 References

1. J. J. Yang et al., *"Memristive devices for computing,"* Nature Nanotechnology, vol. 8, pp. 13–24, 2013.
2. S. S. S. P. et al., *"Low power deposition of polycrystalline CuxO film by RF magnetron sputtering,"* Journal of Alloys and Compounds, 2015.
3. D. S. Jeong et al., *"Emerging memories: resistive switching mechanisms and current status,"* Reports on Progress in Physics, vol. 75, 2012.
