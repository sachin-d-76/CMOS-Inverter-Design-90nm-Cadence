# CMOS Inverter Analog Layout Design & Verification Using 90nm Technology

## Project Overview

This repository documents the design, simulation, physical layout implementation, and verification of a CMOS Inverter using 90nm CMOS technology (GPDK090) in Cadence Virtuoso.

The project follows the custom CMOS IC design flow, starting from transistor-level schematic development and symbol creation to testbench development, transient and DC analysis, physical layout implementation, Design Rule Check (DRC), Layout Versus Schematic (LVS) verification, and parasitic extraction using Cadence Quantus.

The objective of this project is to understand the complete custom IC design process and gain practical experience in CMOS circuit design, analog layout implementation, and physical verification.

## 📌 Design Specifications & Project Details

| Parameter | Specification |
|---|---|
| Design | CMOS Inverter |
| Technology Node | 90nm CMOS |
| Technology Library | GPDK090 |
| Circuit Type | CMOS Logic Inverter |
| Transistors | PMOS and NMOS |
| Schematic Tool | Cadence Virtuoso |
| Simulation Tool | Cadence ADE |
| Layout Tool | Virtuoso Layout Suite XL |
| Physical Verification | DRC and LVS |
| Parasitic Extraction | Cadence Quantus |
| Simulation Analysis | Transient and DC Analysis |

## 🛠️ Tools & Technologies

- **Cadence Virtuoso:** Schematic and symbol design.
- **Cadence ADE:** Transient and DC simulation.
- **Virtuoso Layout Suite XL:** Physical layout implementation.
- **DRC:** Design rule verification.
- **LVS:** Schematic and layout comparison.
- **Cadence Quantus:** Parasitic extraction.
- **Technology:** 90nm CMOS (GPDK090).

## 📁 Repository Directory Structure

```text
CMOS-Inverter-Design-90nm-Cadence/
│
├── README.md
│
├── 01_cmos_schematic.png
├── 02_cmos_symbol.png
├── 03_testbench_schematic.png
├── 04_simulation_waveforms.png
├── 05_cmos_layout_initial.png
├── 06_cmos_layout_final.png
├── 07_drc_zero_errors.png
├── 08_lvs_verification.png
├── 09_lvs_match.png
└── 10_quantus_extraction.png
```

## ⚙️ Step-by-Step CMOS Design Flow

### Step 1: CMOS Inverter Schematic Design

Designed a CMOS inverter using PMOS and NMOS transistors in Cadence Virtuoso.

- Connected the PMOS and NMOS transistors to form a CMOS inverter.
- Connected the common gate terminals as the input.
- Connected the common drain terminals as the output.
- Established VDD and VSS supply connections.

### Step 2: Symbol Creation

Created a symbol for the CMOS inverter from the schematic.

- Defined input and output pins.
- Added VDD and VSS terminals.
- Created a symbol representation for testbench integration.

### Step 3: Testbench Development

Developed a testbench to verify the functionality of the CMOS inverter.

- Connected the inverter symbol.
- Applied an input pulse voltage.
- Provided the required power supply.
- Connected the output for simulation observation.

### Step 4: Transient and DC Analysis

Performed circuit simulations using Cadence ADE.

**Transient Analysis:**

- Applied a pulse input signal.
- Observed input and output voltage waveforms.
- Verified the switching and inverting behaviour of the CMOS inverter.

**DC Analysis:**

- Performed DC voltage sweep analysis.
- Observed the voltage transfer characteristics (VTC).
- Analysed the relationship between input and output voltages.

### Step 5: Analog Layout Design

Implemented the CMOS inverter physical layout using Virtuoso Layout Suite XL.

- Placed PMOS and NMOS transistors.
- Implemented the required layout connections.
- Established input, output, VDD, and VSS connections.
- Completed the physical layout implementation.

### Step 6: Design Rule Check (DRC)

Performed DRC verification to check whether the physical layout satisfies the technology design rules.

**DRC Result: 0 Errors**

The verification confirmed that no DRC errors were reported in the completed layout.

### Step 7: Layout Versus Schematic (LVS)

Performed LVS verification to compare the physical layout against the original schematic.

**LVS Result: Schematic and Layout Match**

Verification summary:

- Net mismatches: 0
- Device mismatches: 0
- Pin mismatches: 0
- Parameter mismatches: 0

The LVS results confirmed that the layout matches the schematic.

### Step 8: Parasitic Extraction Using Cadence Quantus

Performed parasitic extraction using Cadence Quantus.

- Executed the Quantus extraction run.
- Completed the extraction process successfully.
- Generated the parasitic extraction output.

## 🖼️ Project Implementation & Verification Gallery

The repository includes 10 screenshots documenting the complete CMOS Inverter design and verification process using Cadence Virtuoso.

The screenshots cover:

1. CMOS Inverter schematic design.
2. CMOS Inverter symbol creation.
3. Testbench development.
4. Transient and DC simulation waveforms.
5. Initial analog layout implementation.
6. Completed CMOS Inverter layout.
7. DRC verification with 0 errors.
8. LVS verification.
9. Schematic and layout matching results.
10. Parasitic extraction using Cadence Quantus.

These screenshots provide a visual reference for each stage of the project, from schematic design to final layout verification and parasitic extraction.

## 📊 Physical Verification Summary

| Verification Stage | Result |
|---|---|
| Schematic Design | Completed |
| Transient Analysis | Completed |
| DC Analysis | Completed |
| Analog Layout | Completed |
| DRC | 0 Errors |
| LVS | Schematic and Layout Match |
| Net Mismatches | 0 |
| Device Mismatches | 0 |
| Pin Mismatches | 0 |
| Parameter Mismatches | 0 |
| Quantus Extraction | Completed Successfully |

## 🎯 Key Learning Outcomes

- Understanding CMOS inverter transistor-level design.
- Practical experience with Cadence Virtuoso.
- Schematic and symbol development.
- Testbench creation and circuit simulation.
- Transient and DC analysis.
- CMOS analog layout implementation.
- Design Rule Check (DRC).
- Layout Versus Schematic (LVS) verification.
- Parasitic extraction using Cadence Quantus.
- Understanding the custom IC design flow.

## Conclusion

This project provided practical experience in the complete CMOS inverter design and analog layout verification flow using Cadence Virtuoso and 90nm CMOS technology.

From schematic development and circuit simulation to physical layout implementation, DRC, LVS, and parasitic extraction, the project helped strengthen my understanding of custom IC design and analog layout fundamentals.

**Project Domain:** VLSI Design | Analog Layout | CMOS Circuit Design | Custom IC Design
