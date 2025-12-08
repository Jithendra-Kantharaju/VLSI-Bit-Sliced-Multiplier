# 8-bit Serial/Parallel Array Multiplier (ASIC Design)

![Status](https://img.shields.io/badge/Status-Prototype_Verified-blue)
![Process](https://img.shields.io/badge/Process-AMI_0.5µm_CMOS-green)
![Tools](https://img.shields.io/badge/Tools-Cadence_Virtuoso_%7C_Spectre-orange)

## 📌 Project Overview
This project involves the full custom VLSI design of an **8x8 Array Multiplier** implemented in the AMI 0.5µm CMOS process. [cite_start]The design features a high-performance bit-sliced architecture using **Carry Save Adders (CSA)** to minimize critical path delay. [cite_start]The final core is integrated into a standard MOSIS TinyChip Padframe for fabrication readiness[cite: 2063].

* **Course:** CDA 4213/CIS 6930 CMOS VLSI Design
* **Technology:** AMI 0.5µm (C5N)
* [cite_start]**Design Effort:** ~30 Hours 

## 🚀 Key Features
* [cite_start]**Bit-Sliced Architecture:** Utilizes a modular design with repeating Full Adder and AND-gate bit slices for scalability[cite: 3726].
* [cite_start]**Carry Save Logic:** Implements Carry Save Adders (CSA) to forward carries diagonally to the next row, significantly reducing propagation delay compared to ripple carry designs.
* **optimized I/O:**
    * [cite_start]**Input:** Two **8-bit Serial-In Parallel-Out (SIPO)** shift registers load operands `A` and `B` serially over 8 clock cycles[cite: 4066].
    * [cite_start]**Output:** A **16-bit Parallel-In Serial-Out (PISO)** shift register uses 2:1 MUX logic to serialize the final product for readout[cite: 4067].
* [cite_start]**Padframe Integration:** Fully integrated layout with VDD, GND, Clock, and I/O pads protected by ESD structures[cite: 2064].

## 📸 Design Gallery

### 1. Full Chip Layout (Padframe Integration)
*Final ASIC layout showing the core multiplier connected to the I/O padframe.*
![Padframe Layout](assets/8x8_padframe.jpg)

### 2. Multiplier Core Layout
*The dense 8x8 multiplier array surrounded by shift register control logic.*
![Core Layout](assets/8x8_layout.jpg)

### 3. Bit-Slice Components
*Custom layouts for the fundamental building blocks.*
<p float="left">
  <img src="assets/Full_Adder_with_AND_Gate.jpg" width="30%" />
  <img src="assets/Full_Adder.jpg" width="30%" /> 
  <img src="assets/And_Gate.jpg" width="30%" />
</p>
<p float="left">
  <img src="assets/2-input_MUX.jpg" width="30%" />
  <img src="assets/8-bit_Shift_Register.jpg" width="60%" />
</p>

## 🛠️ Components Designed
| Component | Type | Description |
|-----------|------|-------------|
| **Full Adder** | Custom Cell | [cite_start]28-transistor CMOS mirror adder implementation[cite: 3728]. |
| **Full Adder w/ AND** | Bit-Slice | [cite_start]Core arithmetic unit for the array multiplier[cite: 3729]. |
| **2:1 MUX** | Custom Cell | [cite_start]Transmission gate-based multiplexer for output serialization[cite: 3731]. |
| **8-bit Register** | Macro Block | [cite_start]SIPO register constructed from cascaded D-Flip Flops[cite: 3732]. |
| **16-bit Register** | Macro Block | [cite_start]PISO register for capturing the 16-bit product[cite: 3733]. |

## 📂 Repository Structure
```text
├── assets/              # Layout screenshots and simulation waveforms
├── docs/                # Design reports and project specifications
├── src/                 # Cadence OpenAccess database libraries (compressed)
└── README.md            # Project documentation