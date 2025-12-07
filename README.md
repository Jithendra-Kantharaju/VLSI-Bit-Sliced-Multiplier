# 8-bit Serial/Parallel Array Multiplier (ASIC Design)

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Tools](https://img.shields.io/badge/Tools-Cadence%20Virtuoso%20%7C%20Spectre%20%7C%20Calibre-blue)
![Process](https://img.shields.io/badge/Process-AMI%200.5%C2%B5m%20(C5N)-green)

## 📌 Project Overview
This project involves the custom VLSI design and layout of an **8x8 Array Multiplier** implemented in the AMI 0.5µm CMOS process. [cite_start]The design features a bit-sliced architecture using **Carry Save Adders (CSA)** for efficient partial product reduction and includes a full **Padframe** integration for chip fabrication readiness.

[cite_start]The system uses **Serial-In Parallel-Out (SIPO)** registers for inputs and **Parallel-In Serial-Out (PISO)** registers for outputs to minimize pin count, adhering to the "TinyChip" pad constraints [cite: 3909-3910].

## 🚀 Key Features
* **Architecture:** Array Multiplier using Carry Save Adders (CSA) logic to forward carries diagonally.
* [cite_start]**Input Stage:** Two 8-bit Shift Registers (SIPO) to load `X` and `Y` operands serially.
* [cite_start]**Output Stage:** 16-bit Shift Register (PISO) with selector logic to serialize the parallel product.
* **Custom Cells:**
    * [cite_start]Full Adder & Full Adder with AND Gate (Bit-slices) [cite: 3571-3572].
    * [cite_start]D-Flip Flops & 2:1 Multiplexers[cite: 3574].
    * High-drive buffers for clock distribution.
* **Integration:** Fully integrated into the MOSIS TinyChip Padframe with ESD protection.

## 🛠️ Technology & Tools
* [cite_start]**Layout & Schematic:** Cadence Virtuoso Layout Suite L/XL[cite: 3595].
* [cite_start]**Simulation:** Cadence Spectre (Transient Analysis)[cite: 3926].
* [cite_start]**Verification:** Mentor Graphics Calibre (DRC/LVS/PEX)[cite: 3955].
* **Process Node:** AMI C5N (0.5µm).

## 📸 Design Gallery

### 1. Core Layout
*Custom layout of the 8x8 multiplier core featuring the repeating bit-sliced array.*
![Core Layout](assets/8x8_layout.jpg)

### 2. Full Chip Integration
*Final ASIC layout integrated with the Padframe, including VDD, GND, and I/O pads.*
![Padframe Layout](assets/8x8_padframe.jpg)

### 3. Simulation Results (Transient Analysis)
*Waveform verification of the 8-bit input registers and Full Adder logic.*
> *Note: Detailed simulation waveforms available in the design report.*

## 📂 Repository Structure
```text
├── assets/              # Layout screenshots and diagrams
├── docs/                # Design reports and project specifications
├── src/                 # Cadence OpenAccess database libraries (compressed)
└── README.md            # Project documentation